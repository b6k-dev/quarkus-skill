# Quarkus Fault Tolerance Patterns

Use this file for task-shaped fault tolerance recipes. For annotation attributes see [api.md](./api.md). For property keys see [configuration.md](./configuration.md).

## Pattern: Retry with a per-attempt timeout and a final fallback

When to use:

- A remote call is occasionally slow or fails, and a default answer is acceptable after the last attempt.

Example:

```java
import org.eclipse.microprofile.faulttolerance.Fallback;
import org.eclipse.microprofile.faulttolerance.Retry;
import org.eclipse.microprofile.faulttolerance.Timeout;

@Retry(maxRetries = 2, delay = 100, jitter = 50)
@Timeout(500)
@Fallback(fallbackMethod = "cachedPrice")
public String fetchPrice(String sku) {
    return priceClient.get(sku);
}

public String cachedPrice(String sku) {
    return "unknown";
}
```

Chain: `Fallback` > `Retry` > `Timeout` > method. Each attempt has a 500 ms limit, the retry waits 50 to 150 ms between attempts, and the fallback runs once after the last attempt. See the order in [api.md](./api.md#strategy-order).

## Pattern: Fail fast on a broken dependency

When to use:

- Callers should not wait on a dependency that is known to be down. They get a default answer instead.

Example:

```java
import java.time.temporal.ChronoUnit;
import io.smallrye.faulttolerance.api.CircuitBreakerName;
import org.eclipse.microprofile.faulttolerance.CircuitBreaker;
import org.eclipse.microprofile.faulttolerance.Fallback;

@CircuitBreaker(requestVolumeThreshold = 4, failureRatio = 0.5, delay = 30, delayUnit = ChronoUnit.SECONDS)
@CircuitBreakerName("inventory")
@Fallback(fallbackMethod = "stockUnknown")
public int stock(String sku) {
    return inventoryClient.stock(sku);
}

public int stockUnknown(String sku) {
    return -1;
}
```

Once the breaker is open, the method body does not run and the fallback answers every call until the breaker closes again.

## Pattern: Reset a breaker between tests

When to use:

- Tests that open a breaker must not leave it open for the next test. The breaker state belongs to the application, not to the test method.

Example, for the `stock` method above:

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import io.quarkus.test.junit.QuarkusTest;
import io.smallrye.faulttolerance.api.CircuitBreakerMaintenance;
import io.smallrye.faulttolerance.api.CircuitBreakerState;
import jakarta.inject.Inject;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.Test;

@QuarkusTest
class InventoryServiceTest {

    @Inject
    InventoryService service;

    @AfterEach
    void closeBreaker() {
        CircuitBreakerMaintenance.get().reset("inventory");
    }

    @Test
    void opensAfterFourFailures() {
        for (int i = 0; i < 4; i++) {
            service.stock("sku-1");
        }

        assertEquals(
                CircuitBreakerState.OPEN,
                CircuitBreakerMaintenance.get().currentState("inventory"));
    }
}
```

The name is the value of `@CircuitBreakerName`. The fallback hides the exceptions, so the loop needs no `assertThrows`.

## Pattern: Retry a transactional write

When to use:

- Concurrent requests update the same row, and a conflict should be retried with fresh data.

Put `@Transactional` on a method of another bean, and call it from the `@Retry` method. Each attempt then reads the row again in its own transaction. With both annotations on one method, one transaction spans all attempts. A conflict at commit is then never retried, and after a failed SQL statement every further attempt fails too (see [gotchas.md](./gotchas.md#transactions)).

Example:

```java
import io.quarkus.hibernate.orm.panache.PanacheEntityBase;
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Version;

@Entity
public class Stock extends PanacheEntityBase {

    @Id
    public String sku;

    public int amount;

    @Version
    public long version;
}
```

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.persistence.OptimisticLockException;
import jakarta.transaction.Transactional;
import org.eclipse.microprofile.faulttolerance.Retry;

@ApplicationScoped
public class StockWriter {

    @Transactional
    public void take(String sku, int amount) {
        Stock stock = Stock.findById(sku);
        stock.amount -= amount;
    }
}

@ApplicationScoped
public class StockService {

    @Inject
    StockWriter writer;

    @Retry(maxRetries = 3, delay = 50, jitter = 25, retryOn = OptimisticLockException.class)
    public void take(String sku, int amount) {
        writer.take(sku, amount);
    }
}
```

The conflict appears at commit, as a `RollbackException` whose cause is an `OptimisticLockException`. `retryOn` also matches causes, so the retry runs. The entity needs `quarkus-hibernate-orm-panache`; see [../data-panache/README.md](../data-panache/README.md).

## Pattern: Retry only transient failures

When to use:

- Network errors can be retried, but invalid input must fail at once.

Example:

```java
import java.io.IOException;
import org.eclipse.microprofile.faulttolerance.Retry;

@Retry(maxRetries = 3, retryOn = IOException.class, abortOn = IllegalArgumentException.class)
public String fetchPrice(String sku) {
    return priceClient.get(sku);
}
```

`retryOn` limits the retries to the listed exceptions. `abortOn` stops the retries for the listed exceptions even when they match `retryOn`. Both match the cause chain of the thrown exception.

## Pattern: Limit concurrent calls to a scarce resource

When to use:

- A call uses a limited resource such as a connection or a license, and callers should be rejected rather than queued.

Example:

```java
import org.eclipse.microprofile.faulttolerance.Bulkhead;

@Bulkhead(4)
public String render(String reportId) {
    return reportRenderer.render(reportId);
}
```

Synchronous callers beyond four concurrent calls get a `BulkheadException` at once. Use `RateLimit` instead when the limit is calls per time window.

## Pattern: Count invocations in a test

When to use:

- A test checks how many times a retried or guarded method ran.

Mock the dependency that the method calls, and verify the number of calls. The bean under test stays real, so its fault tolerance annotations apply.

Example:

```java
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.times;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import io.quarkus.test.InjectMock;
import io.quarkus.test.junit.QuarkusTest;
import jakarta.inject.Inject;
import org.eclipse.microprofile.rest.client.inject.RestClient;
import org.junit.jupiter.api.Test;

@QuarkusTest
class PriceServiceTest {

    @InjectMock
    @RestClient
    PriceClient client;

    @Inject
    PriceService service;

    @Test
    void retriesTwice() {
        String sku = "sku-1";
        when(client.get(sku)).thenThrow(new IllegalStateException("down"));

        assertThrows(IllegalStateException.class, () -> service.price(sku));

        verify(client, times(3)).get(sku);
    }
}
```

`service.price` has `@Retry(maxRetries = 2)` and no fallback, so the client is called three times. `@InjectMock` needs `quarkus-junit-mockito`; see [../testing/README.md](../testing/README.md).

## See Also

- [../testing/README.md](../testing/README.md) - `@QuarkusTest` setup and test resources
- [../service-communication-rest/README.md](../service-communication-rest/README.md) - REST client calls that are wrapped in these strategies
- [../data-panache/README.md](../data-panache/README.md) - Entities with Panache, used in the transactional write pattern
