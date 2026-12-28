# Quarkus Service Communication REST Testing Reference

Use this file for outbound REST client tests that need HTTP-level verification with WireMock, or a mocked client bean.

## Why WireMock fits this module

WireMock tests the real REST client boundary without calling the real service. Stub exact paths, methods, headers, query params, and payloads, and return the status codes and bodies the downstream would return. Use it when mock-bean tests are too shallow and end-to-end tests are too heavy.

## Pattern: Start WireMock through a Quarkus test resource

When to use:

- The REST client base URL should point at a dynamic local stub server during tests.

Example:

```java
import com.github.tomakehurst.wiremock.WireMockServer;
import io.quarkus.test.common.QuarkusTestResourceLifecycleManager;
import java.util.Map;

import static com.github.tomakehurst.wiremock.core.WireMockConfiguration.options;

public class CustomerApiWireMock implements QuarkusTestResourceLifecycleManager {
    private static WireMockServer current;
    private WireMockServer wireMock;

    public static WireMockServer server() {
        return current;
    }

    @Override
    public Map<String, String> start() {
        wireMock = new WireMockServer(options().dynamicPort());
        wireMock.start();
        current = wireMock;

        return Map.of(
                "quarkus.rest-client.customer-api.url",
                wireMock.baseUrl(),
                "quarkus.rest-client.inventory-api.url",
                wireMock.baseUrl());
    }

    @Override
    public void stop() {
        if (wireMock != null) {
            wireMock.stop();
        }
        current = null;
    }
}
```

- Return the URL of every client that the test calls. A client without a URL fails with `IllegalArgumentException` on its first call.
- Use a `configKey` on the REST client so the test resource can override one stable property.
- Stubs and recorded requests survive between tests. Call `CustomerApiWireMock.server().resetAll()` in a `@BeforeEach` method.

## Pattern: Exercise the real client from a `@QuarkusTest`

When to use:

- You want Quarkus to boot the real REST client bean and serialization layer.

Example:

```java
import io.quarkus.test.common.QuarkusTestResource;
import io.quarkus.test.junit.QuarkusTest;
import jakarta.inject.Inject;
import org.eclipse.microprofile.rest.client.inject.RestClient;
import org.junit.jupiter.api.Test;

import static com.github.tomakehurst.wiremock.client.WireMock.*;
import static org.junit.jupiter.api.Assertions.assertEquals;

@QuarkusTest
@QuarkusTestResource(CustomerApiWireMock.class)
class CustomerClientTest {
    @Inject
    @RestClient
    CustomerClient customers;

    @Test
    void getsCustomerFromStub() {
        String customerId = "42";
        String customerPath = "/customers/42";

        CustomerApiWireMock.server().stubFor(get(urlEqualTo(customerPath))
                .willReturn(okJson("""
                        {"id":"42","name":"Ada"}
                        """)));

        CustomerView customer = customers.get(customerId);

        assertEquals("Ada", customer.name());
        CustomerApiWireMock.server().verify(getRequestedFor(urlEqualTo(customerPath)));
    }
}
```

Assert both the returned domain value and the HTTP interaction that produced it.

## Pattern: Cover the four high-value downstream outcomes

A practical set of scenarios worth keeping together for a REST client is:

- HTTP success with a success payload.
- HTTP success with a payload that still represents business failure.
- HTTP auth or permission failure such as `401` or `403`.
- Slow downstream behavior that should trigger a timeout path.

## Pattern: Stub a business failure hidden inside `200 OK`

When to use:

- The downstream service returns `200` even when the operation-level result is unsuccessful.

Example:

```java
CustomerApiWireMock.server().stubFor(post(urlEqualTo("/messages"))
        .willReturn(okJson("""
                {"status":"FAILED","reason":"INSUFFICIENT_CREDIT"}
                """)));
```

Use this to test the code that inspects the body. Not every failure has a non-2xx status.

## Pattern: Stub authorization failures

When to use:

- The client must attach auth or tenant headers correctly.

Example:

```java
CustomerApiWireMock.server().stubFor(get(urlPathEqualTo("/reports/daily"))
        .withHeader("Authorization", matching("Bearer .+"))
        .willReturn(okJson("""
                {"status":"READY"}
                """)));
```

Add a negative test too:

```java
CustomerApiWireMock.server().stubFor(get(urlPathEqualTo("/reports/daily"))
        .atPriority(10)
        .willReturn(aResponse().withStatus(401)));
```

This keeps header propagation and error mapping under test at the real HTTP boundary.

## Pattern: Simulate timeouts

When to use:

- You need to prove the read timeout of a client.

Example:

```java
CustomerApiWireMock.server().stubFor(get(urlEqualTo("/inventory/42"))
        .willReturn(aResponse()
                .withFixedDelay(3000)
                .withStatus(200)
                .withHeader("Content-Type", "application/json")
                .withBody("""
                        {"id":"42"}
                        """)));
```

Pair this with a short test timeout in milliseconds:

```properties
%test.quarkus.rest-client.inventory-api.read-timeout=500
```

Use direct client tests to validate timeout behavior at the HTTP boundary. To verify retry, circuit breaker, or fallback behavior, call the CDI service method that wraps the client.

## Pattern: Mock the client bean

When to use:

- The code under test only needs a canned client answer, and the HTTP contract is covered elsewhere.

Add the test dependency (managed by the Quarkus BOM):

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-junit-mockito</artifactId>
    <scope>test</scope>
</dependency>
```

Example:

```java
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.Mockito.when;

import io.quarkus.test.InjectMock;
import io.quarkus.test.junit.QuarkusTest;
import jakarta.inject.Inject;
import org.eclipse.microprofile.rest.client.inject.RestClient;
import org.junit.jupiter.api.Test;

@QuarkusTest
class PricingServiceTest {
    @InjectMock
    @RestClient
    InventoryClient inventory;

    @Inject
    PricingService pricing;

    @Test
    void usesMockedAvailability() {
        ItemAvailability available = new ItemAvailability(true);
        when(inventory.get()).thenReturn(available);

        ItemAvailability result = pricing.availability();

        assertTrue(result.inStock());
    }
}
```

- `@InjectMock` with `@RestClient` replaces the bean for the test class. `QuarkusMock.installMockForType(mock, InventoryClient.class, RestClient.LITERAL)` installs a hand-written implementation instead.
- Mocks are not applied under `@QuarkusIntegrationTest`. A mocked client also skips serialization and headers; keep a WireMock test for those.

## Pattern: Separate client tests from service tests

Use two layers of tests:

- Mock-bean tests for pure service logic around the client.
- WireMock-backed Quarkus tests for the real HTTP client contract.

Do not replace one with the other. They answer different questions.

## Dependency hint

WireMock is not managed by the Quarkus BOM. Define `wiremock.version` in your build, for example `3.13.3`:

```xml
<dependency>
    <groupId>org.wiremock</groupId>
    <artifactId>wiremock</artifactId>
    <version>${wiremock.version}</version>
    <scope>test</scope>
</dependency>
```

For general Quarkus test setup, see [../testing/README.md](../testing/README.md).

## See Also

- [../testing/README.md](../testing/README.md) - Test structure, mocks, and test resources
