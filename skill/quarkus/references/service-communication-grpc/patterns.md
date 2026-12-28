# Quarkus gRPC Usage Patterns

Use these patterns for repeatable gRPC contract, client, and testing workflows. Java examples for services, clients, and interceptors are in [api.md](./api.md).

## Pattern: Start proto-first

When to use:

- Two services are owned together or share a versioned contract artifact.
- You want generated request, response, and client types instead of handwritten DTOs.

Example:

```proto
syntax = "proto3";

option java_multiple_files = true;
option java_package = "org.acme.inventory";

package inventory;

service InventoryQuery {
    rpc GetStock (GetStockRequest) returns (StockReply) {}
}

message GetStockRequest {
    string sku = 1;
}

message StockReply {
    string sku = 1;
    int32 available = 2;
}
```

Keep domain entities out of the `.proto` contract; design transport messages explicitly for cross-service use.

## Pattern: Use unary RPC by default

When to use:

- One request produces one result.
- The call should be easy to reason about, retry, and observe.

Example:

```proto
rpc ReserveStock (ReserveStockRequest) returns (ReserveStockReply) {}
```

Start with unary RPC unless you have a real incremental stream on at least one side. Streaming shapes are in [api.md](./api.md#streaming-shapes).

## Pattern: Use streaming only for incremental work

When to use:

- The server produces multiple results over time.
- The client needs to upload many items progressively.

Example:

```java
import io.smallrye.mutiny.Multi;

@Override
public Multi<PriceTick> watchPrices(WatchPricesRequest request) {
    return marketFeed.stream(request.getSymbol())
            .onItem().transform(this::toReply);
}
```

Streaming adds lifecycle and back-pressure complexity, so use it for genuinely streamed data rather than as a default transport style. To send the same live events to several clients, build the `Multi` as in [../concurrency/patterns.md](../concurrency/patterns.md#pattern-send-live-events-to-many-subscribers).

## Pattern: Map domain models to proto messages at the edge

When to use:

- Your domain model does not match the transport model exactly.
- You want the protobuf contract to remain stable while internals evolve.

Example:

```java
private StockReply toReply(Stock stock) {
    return StockReply.newBuilder()
            .setSku(stock.sku())
            .setAvailable(stock.available())
            .build();
}
```

Avoid returning persistence entities, Panache models, or internal enums directly across the RPC boundary.

## Pattern: Wrap a client in a gateway bean

When to use:

- One Quarkus service depends on another internal gRPC service.
- The rest of the application should not depend on generated types.

Inject the client into an `@ApplicationScoped` bean and expose domain-typed methods. The injection example is in [api.md](./api.md#inject-a-client-with-grpcclient). Keep generated stubs out of the rest of the application.

## Pattern: Propagate tenant or auth metadata

When to use:

- Every call to a dependency needs the same metadata headers.
- The header logic should stay outside feature code.

Use a global client interceptor (`@GlobalInterceptor`) for every call, or `@RegisterClientInterceptor` on one injection point. The complete interceptor class is in [api.md](./api.md#interceptors). Use `GrpcClientUtils.attachHeaders` only for a one-off call path.

## Pattern: Map domain exceptions to gRPC status

When to use:

- Service-layer exceptions should reach the caller with a specific status code, such as `NOT_FOUND`.

Implement `ExceptionHandlerProvider` as a CDI bean. The complete provider is in [api.md](./api.md#exception-handling). Unmapped exceptions are converted by `ExceptionHandlerProvider.toStatusException`, which gives `UNKNOWN` for generic errors.

## Pattern: Run gRPC next to REST on one port

When to use:

- A service exposes REST endpoints and gRPC on the same listener.
- Clients or proxies allow one port only.

Example:

```properties
quarkus.grpc.server.use-separate-server=false
quarkus.http.port=8080
```

Use `quarkus.http.*` for TLS and listener settings in this mode (see [configuration.md](./configuration.md#tls-server-configuration)).

## Pattern: Require a role for a service method

When to use:

- Only callers with a certain role may call a gRPC method.

Run gRPC on the HTTP server, and add an authentication mechanism, for example `quarkus-oidc` for bearer tokens:

```properties
quarkus.grpc.server.use-separate-server=false
```

```java
import io.quarkus.grpc.GrpcService;
import io.smallrye.mutiny.Multi;
import io.smallrye.mutiny.Uni;
import jakarta.annotation.security.RolesAllowed;
import org.acme.orders.GetOrderRequest;
import org.acme.orders.OrderQuery;
import org.acme.orders.OrderReply;
import org.acme.orders.WatchOrdersRequest;

@GrpcService
@RolesAllowed("orders-read")
public class OrderQueryService implements OrderQuery {
    @Override
    public Uni<OrderReply> getOrder(GetOrderRequest request) {
        return Uni.createFrom().item(OrderReply.newBuilder().setId(request.getId()).build());
    }

    @Override
    @RolesAllowed("orders-admin")
    public Multi<OrderReply> watchOrders(WatchOrdersRequest request) {
        return Multi.createFrom().item(OrderReply.newBuilder().setId("A-1").build());
    }
}
```

The client sends the credentials as metadata:

```java
import io.grpc.Metadata;
import io.quarkus.grpc.GrpcClientUtils;

Metadata headers = new Metadata();
headers.put(Metadata.Key.of("authorization", Metadata.ASCII_STRING_MARSHALLER), "Bearer " + accessToken);
OrderQuery authorized = GrpcClientUtils.attachHeaders(orders, headers);
```

- Invalid credentials give `UNAUTHENTICATED`. A missing role gives `PERMISSION_DENIED`, and so does a call without credentials.
- With the default separate gRPC server, Quarkus ignores the credentials, so every call to a secured method gives `PERMISSION_DENIED`. Only custom `GrpcSecurityMechanism` beans work there.
- An injected `SecurityIdentity` returns the caller.
- In tests, `@TestSecurity(user = "alice", roles = "orders-read")` replaces the credentials (see [../security-testing/README.md](../security-testing/README.md)).

## Pattern: Run blocking code in a service method

When to use:

- A gRPC method calls JDBC, a filesystem API, or another blocking client.

Use `@Blocking` on the method, as shown in [api.md](./api.md#blocking-work-inside-a-service). With Java 21 or later, `@RunOnVirtualThread` runs the method on a virtual thread instead:

```java
import io.smallrye.common.annotation.RunOnVirtualThread;
import io.smallrye.mutiny.Uni;

@Override
@RunOnVirtualThread
public Uni<StockReply> getStock(GetStockRequest request) {
    Stock stock = repository.findBySku(request.getSku());
    return Uni.createFrom().item(() -> toReply(stock));
}
```

Both annotations also work on methods that receive a stream (a `Multi` parameter). The items arrive only after the method returns, so build a pipeline on the parameter and return it. A method that waits for the items itself, for example with `await()`, never gets one. Virtual thread behavior is covered in [../concurrency/README.md](../concurrency/README.md).

## Pattern: Test a gRPC service with `@QuarkusTest`

When to use:

- You want to verify generated stubs, service registration, and configuration together.

Example:

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import io.quarkus.grpc.GrpcClient;
import io.quarkus.test.junit.QuarkusTest;
import org.acme.inventory.GetStockRequest;
import org.acme.inventory.InventoryQuery;
import org.acme.inventory.StockReply;
import org.junit.jupiter.api.Test;

@QuarkusTest
class InventoryQueryTest {
    @GrpcClient
    InventoryQuery inventory;

    @Test
    void shouldReturnStock() {
        GetStockRequest request = GetStockRequest.newBuilder().setSku("A-1").build();

        StockReply reply = inventory.getStock(request)
                .await().indefinitely();

        assertEquals(12, reply.getAvailable());
    }
}
```

The client needs no host or port in tests. Without `quarkus.grpc.clients.inventory.test-port`, it connects to the port of the running test server, which is `quarkus.grpc.server.test-port` (`9001`) for the separate server.

## Pattern: Mock a gRPC client in a test

When to use:

- A test needs a fixed response from a dependency without starting it.

Only the Mutiny client can be mocked. Channels and blocking stubs cannot.

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;

import io.quarkus.grpc.GrpcClient;
import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.InjectMock;
import io.smallrye.mutiny.Uni;
import org.acme.inventory.GetStockRequest;
import org.acme.inventory.InventoryQuery;
import org.acme.inventory.StockReply;
import org.junit.jupiter.api.Test;

@QuarkusTest
class InventoryGatewayTest {
    @InjectMock
    @GrpcClient("inventory")
    InventoryQuery inventory;

    @Test
    void shouldUseMockedStock() {
        when(inventory.getStock(any(GetStockRequest.class)))
                .thenReturn(Uni.createFrom().item(StockReply.newBuilder().setAvailable(3).build()));

        StockReply reply = inventory.getStock(GetStockRequest.newBuilder().setSku("A-1").build())
                .await().indefinitely();

        assertEquals(3, reply.getAvailable());
    }
}
```

## Pattern: Replace a remote service with a fake in tests

When to use:

- The test should run the real client with its deadline, status handling, and interceptors. A mock skips all of that.

Put an implementation of the generated interface into `src/test/java`:

```java
import io.grpc.Status;
import io.quarkus.grpc.GrpcService;
import io.smallrye.mutiny.Uni;
import java.time.Duration;
import org.acme.inventory.GetStockRequest;
import org.acme.inventory.InventoryQuery;
import org.acme.inventory.StockReply;

@GrpcService
public class FakeInventory implements InventoryQuery {
    @Override
    public Uni<StockReply> getStock(GetStockRequest request) {
        return switch (request.getSku()) {
            case "missing" -> Uni.createFrom().failure(Status.NOT_FOUND.asRuntimeException());
            case "slow" -> Uni.createFrom().item(StockReply.getDefaultInstance())
                    .onItem().delayIt().by(Duration.ofSeconds(5));
            default -> Uni.createFrom().item(StockReply.newBuilder().setAvailable(3).build());
        };
    }
}
```

The test starts a gRPC server for this service, and the client `inventory` connects to it as long as `quarkus.grpc.clients.inventory.test-port` is not set.

## See Also

- [../service-communication/README.md](../service-communication/README.md) - Choosing gRPC, REST, or messaging before writing a contract
- [../security-core/README.md](../security-core/README.md) - Authorization and identity mechanisms
- [../security-testing/README.md](../security-testing/README.md) - Test identities for secured methods
- [../concurrency/README.md](../concurrency/README.md) - Event loop, worker, and virtual thread execution
