# Quarkus Fault Tolerance API Reference

Use this file for the fault tolerance annotations, their exceptions, the strategy order, and the programmatic `Guard` API.

## Dependencies

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-smallrye-fault-tolerance</artifactId>
</dependency>
```

Packages:

- `org.eclipse.microprofile.faulttolerance`: `Retry`, `Timeout`, `CircuitBreaker`, `Fallback`, `Bulkhead`, `Asynchronous`
- `io.smallrye.faulttolerance.api`: `RateLimit`, `ApplyGuard`, `BeforeRetry`, `CircuitBreakerName`, `CircuitBreakerMaintenance`, `CircuitBreakerState`, `ExponentialBackoff`, `FibonacciBackoff`, `CustomBackoff`, `CustomBackoffStrategy`, `AsynchronousNonBlocking`, `Guard`, `RateLimitException`, `RetryWhen`

## Strategy order

When one method has several strategies, they apply in this order, outermost first:

`Fallback` > `Retry` > `CircuitBreaker` > `RateLimit` > `Timeout` > `Bulkhead` > method body

Source order does not matter. Consequences:

- A `@Fallback` runs once, after the last retry.
- Each retry attempt passes through the breaker and the rate limit. An open breaker rejects the retries.
- A `@Timeout` applies to each attempt, not to the whole retry loop.
- `@Retry` and `@Transactional` on one method: the transaction is outer, so all attempts share it. See [Retry a transactional write](./patterns.md#pattern-retry-a-transactional-write).
- `@Fallback` and `@CacheResult` on one method: the cache is outer, so it stores the fallback value. Put `@CacheResult` on a method of another bean that this method calls.

## Retry

```java
import org.eclipse.microprofile.faulttolerance.Retry;

@Retry(maxRetries = 2, delay = 200, jitter = 50)
public String fetchPrice(String sku) {
    return priceClient.get(sku);
}
```

- `maxRetries` counts retries. Total invocations are `maxRetries + 1`.
- Without attributes, `@Retry` allows 3 retries (4 invocations).
- `delay` and `jitter` are in milliseconds unless `delayUnit` and `jitterDelayUnit` are set. Each wait is a random time between `delay - jitter` and `delay + jitter`, but never below 0.
- The defaults are `delay = 0` and `jitter = 200`. Set both: `delay = 100` alone waits between 0 and 300 ms.
- `retryOn` lists the exceptions to retry. `abortOn` lists the exceptions that stop retrying at once. `abortOn` takes precedence.
- `@RetryWhen(exception = X.class)` next to `@Retry` retries only when the `Predicate<Throwable>` class `X` accepts the exception, for example only for status `401`. Leave out `retryOn` and `abortOn` then. `result` does the same for return values. See the example in [../security-oidc-client/patterns.md](../security-oidc-client/patterns.md#pattern-refresh-the-token-after-a-downstream-401-for-one-rest-client).
- Exception matching walks the cause chain in the default Quarkus mode. `new RuntimeException("wrapper", new IllegalArgumentException())` with `abortOn = IllegalArgumentException.class` runs once. `quarkus.fault-tolerance.mp-compatibility` switches to the strict MicroProfile rules (see [configuration.md](./configuration.md)).
- Calls from one method of an `@ApplicationScoped` bean to another method of the same bean are retried too. `this.alwaysFails()` gives the same retries as an injected call.

Backoff: `@ExponentialBackoff`, `@FibonacciBackoff`, and `@CustomBackoff` change the delay between retries. They need `@Retry` on the same method. Without `@Retry`, the application fails at build time with `DefinitionException: Backoff annotation ... but @Retry is missing`.

```java
import io.smallrye.faulttolerance.api.ExponentialBackoff;
import java.time.temporal.ChronoUnit;

@Retry(maxRetries = 4, delay = 100, jitter = 20)
@ExponentialBackoff(factor = 2, maxDelay = 2, maxDelayUnit = ChronoUnit.SECONDS)
public String fetchPrice(String sku) {
    return priceClient.get(sku);
}
```

The waits are about 100, 200, 400, and 800 ms, each plus or minus `jitter`. With `@FibonacciBackoff` they are about 100, 200, 300, and 500 ms.

`@CustomBackoff(value)` takes a class that implements `CustomBackoffStrategy`, whose `nextDelayInMillis(Throwable)` returns the delay.

## Timeout

```java
import org.eclipse.microprofile.faulttolerance.Timeout;
import java.time.temporal.ChronoUnit;

@Timeout(value = 2, unit = ChronoUnit.SECONDS)
public String fetchPrice(String sku) {
    return priceClient.get(sku);
}
```

- Without `unit`, `value` is in milliseconds.
- The call throws `org.eclipse.microprofile.faulttolerance.exceptions.TimeoutException`.
- A synchronous method runs on the calling thread, and a timeout only interrupts that thread. A call that ignores the interrupt, such as a busy loop or a blocking socket read, runs to its end. The caller gets the `TimeoutException` only after that. Set a timeout in the client library too, for example on the REST client or the JDBC driver.

## CircuitBreaker

```java
import java.time.temporal.ChronoUnit;
import org.eclipse.microprofile.faulttolerance.CircuitBreaker;
import io.smallrye.faulttolerance.api.CircuitBreakerName;

@CircuitBreaker(requestVolumeThreshold = 4, failureRatio = 0.5, delay = 30, delayUnit = ChronoUnit.SECONDS, successThreshold = 2)
@CircuitBreakerName("inventory")
public String stock(String sku) {
    return inventoryClient.get(sku);
}
```

- The breaker opens when the ratio of failures in the last `requestVolumeThreshold` calls reaches `failureRatio`. It never opens before that many calls were made.
- While open, calls throw `org.eclipse.microprofile.faulttolerance.exceptions.CircuitBreakerOpenException` and the method body does not run.
- After `delay`, the state is `HALF_OPEN`. `successThreshold` successful calls in a row close the breaker, and one failure opens it again.
- The breaker state lives in the application, not in the test method. A later test method sees the state left by an earlier one.
- Without `@CircuitBreakerName`, the breaker gets a generated name, and its state cannot be read.

Read or reset the state:

```java
import io.smallrye.faulttolerance.api.CircuitBreakerMaintenance;
import io.smallrye.faulttolerance.api.CircuitBreakerState;

CircuitBreakerState state = CircuitBreakerMaintenance.get().currentState("inventory");
CircuitBreakerMaintenance.get().reset("inventory");
```

`reset` closes the breaker.

## Fallback

```java
import org.eclipse.microprofile.faulttolerance.Fallback;

@Fallback(fallbackMethod = "cachedPrice")
public String fetchPrice(String sku) {
    return priceClient.get(sku);
}

public String cachedPrice(String sku) {
    return "unknown";
}
```

- The fallback method is in the same class. It has the same parameter list and the same return type (`Uni` for `Uni`).
- The fallback method can be `private`.
- The fallback method can take one extra parameter of type `Throwable` after the original parameters. It receives the exception that caused the fallback.
- The fallback runs after the other strategies have given up. It also answers when the breaker is open.
- `applyOn` limits which exceptions trigger the fallback, and `skipOn` excludes exceptions. `value` takes a `FallbackHandler` class instead of a method name.

## Bulkhead

```java
import org.eclipse.microprofile.faulttolerance.Bulkhead;

@Bulkhead(5)
public String fetchPrice(String sku) {
    return priceClient.get(sku);
}
```

- `value` is the maximum number of concurrent calls. The default is 10.
- A synchronous call beyond the limit is rejected at once with `org.eclipse.microprofile.faulttolerance.exceptions.BulkheadException`.
- `waitingTaskQueue` (default 10) is the number of asynchronous calls that can wait, such as calls of a method that returns `Uni`. When the queue is full, further calls are rejected too. Synchronous calls are never queued.

## RateLimit

```java
import java.time.temporal.ChronoUnit;
import io.smallrye.faulttolerance.api.RateLimit;

@RateLimit(value = 50, window = 1, windowUnit = ChronoUnit.MINUTES)
public String fetchPrice(String sku) {
    return priceClient.get(sku);
}
```

- At most `value` calls per `window`. Further calls throw `io.smallrye.faulttolerance.api.RateLimitException`.
- `minSpacing` sets the minimum time between two calls. `type` selects the window: `fixed` (default), `rolling`, or `smooth`.
- The rate limit counts calls over time. It does not limit concurrent calls. Use `@Bulkhead` for that.

## Uni and CompletionStage

A method that returns `Uni` or `CompletionStage` gets asynchronous fault tolerance. `@Asynchronous` is not needed:

```java
import io.smallrye.mutiny.Uni;
import org.eclipse.microprofile.faulttolerance.Fallback;
import org.eclipse.microprofile.faulttolerance.Retry;

@Retry(maxRetries = 2)
@Fallback(fallbackMethod = "fallbackPrice")
public Uni<String> price(String sku) {
    return reactivePriceClient.get(sku);
}

public Uni<String> fallbackPrice(String sku) {
    return Uni.createFrom().item("unknown");
}
```

Every retry calls the method again, so the method body needs no `Uni.createFrom().deferred(...)`. The retries, the timeout, and the fallback react to the result of the `Uni`, not to the return of the method.

## Asynchronous

- `@Asynchronous` (MicroProfile) runs the method body on an executor thread, such as `executor-thread-1`, while the caller keeps its own thread. The method returns `CompletionStage` or `Future`.
- `@AsynchronousNonBlocking` runs the body on the calling thread. A method that returns at once does not start a worker thread.
- A method that returns `Uni` needs neither annotation. Its body runs on the calling thread, and the `Uni` supplier runs on the subscribing thread.

## REST client interfaces

Fault tolerance annotations work on methods of a `@RegisterRestClient` interface. A `default` method of the interface can be the fallback.

```java
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.faulttolerance.Fallback;
import org.eclipse.microprofile.faulttolerance.Retry;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@RegisterRestClient(configKey = "price-api")
@Path("/prices")
public interface PriceClient {

    @GET
    @Retry(maxRetries = 2, delay = 200, jitter = 50)
    @Fallback(fallbackMethod = "unknown")
    String price();

    default String unknown() {
        return "unknown";
    }
}
```

With `maxRetries = 2`, the client sends up to three requests.

## Programmatic Guard

Build a guard from the builder and call it directly:

```java
import io.smallrye.faulttolerance.api.Guard;

Guard guard = Guard.create().withRetry().maxRetries(2).done().build();
String price = guard.call(() -> priceClient.get(sku), String.class);
```

`call` throws `Exception`. `get(Supplier, Class)` does not declare a checked exception.

Declarative use of a guard: produce it in a CDI bean with an `@Identifier` and refer to it with `@ApplyGuard`:

```java
import io.smallrye.common.annotation.Identifier;
import io.smallrye.faulttolerance.api.ApplyGuard;
import io.smallrye.faulttolerance.api.Guard;
import jakarta.enterprise.inject.Produces;
import jakarta.inject.Singleton;
import java.time.temporal.ChronoUnit;

@Produces
@Singleton
@Identifier("priceGuard")
Guard priceGuard() {
    return Guard.create()
            .withCircuitBreaker().requestVolumeThreshold(4).delay(30, ChronoUnit.SECONDS).done()
            .build();
}

@ApplyGuard("priceGuard")
public String fetchPrice(String sku) {
    return priceClient.get(sku);
}
```

`@ApplyGuard` looks up the guard on every call, so the scope of the producer matters:

- Use `@Singleton`, or a producer field that is `static final`.
- Without a scope, every call gets a new guard. A circuit breaker, bulkhead, or rate limit in it never keeps its state.
- `@ApplicationScoped` fails with `FaultToleranceException: Configured Guard '...' is not created by the Guard API`.

Configure the guard with `quarkus.fault-tolerance."priceGuard".*`. The keys are applied only when the first use goes through `@ApplyGuard`, so do not call the same guard from code as well.

## See Also

- [configuration.md](./configuration.md) - Per-method and global property keys
- [gotchas.md](./gotchas.md) - Symptoms when counts, exceptions, or breakers differ from expectations
- [../service-communication-rest/README.md](../service-communication-rest/README.md) - REST client interfaces that call out to other services
- [../concurrency/README.md](../concurrency/README.md) - Threads that `@Asynchronous` and `Uni` use
