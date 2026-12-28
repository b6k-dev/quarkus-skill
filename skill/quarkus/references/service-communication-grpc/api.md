# Quarkus gRPC API Reference

Use this file for generated gRPC types, service annotations, injected clients, and compact call examples.

## Common extension

Add Quarkus gRPC support:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-grpc</artifactId>
</dependency>
```

Quarkus generates gRPC classes automatically from `.proto` files in `src/main/proto` during the normal build.

## Proto-first contract

Define the service and messages first:

```proto
syntax = "proto3";

option java_multiple_files = true;
option java_package = "org.acme.orders";

package orders;

service OrderQuery {
    rpc GetOrder (GetOrderRequest) returns (OrderReply) {}
    rpc WatchOrders (WatchOrdersRequest) returns (stream OrderReply) {}
}

message GetOrderRequest {
    string id = 1;
}

message WatchOrdersRequest {
    string customer_id = 1;
}

message OrderReply {
    string id = 1;
    string status = 2;
    int64 total_cents = 3;
}
```

Do not enable `java_generic_services`; Quarkus code generation expects the modern generated service model.

## Generated types you use most

From a service named `OrderQuery`, Quarkus commonly generates:

- `org.acme.orders.OrderQuery` - Mutiny service interface for implementation and injection
- `org.acme.orders.MutinyOrderQueryGrpc.MutinyOrderQueryStub` - Mutiny client stub
- `org.acme.orders.OrderQueryGrpc.OrderQueryBlockingStub` - blocking client stub
- `org.acme.orders.OrderQueryGrpc.OrderQueryImplBase` - base class for `StreamObserver` style implementation
- `org.acme.orders.MutinyOrderQueryGrpc.OrderQueryImplBase` - Mutiny base class, an alternative to implementing `OrderQuery`
- Message classes such as `GetOrderRequest` and `OrderReply`

## Implement a service with `@GrpcService`

Prefer the generated Mutiny service interface:

```java
import io.quarkus.grpc.GrpcService;
import io.smallrye.mutiny.Multi;
import io.smallrye.mutiny.Uni;
import org.acme.orders.GetOrderRequest;
import org.acme.orders.OrderQuery;
import org.acme.orders.OrderReply;
import org.acme.orders.WatchOrdersRequest;

@GrpcService
public class OrderQueryService implements OrderQuery {
    @Override
    public Uni<OrderReply> getOrder(GetOrderRequest request) {
        return Uni.createFrom().item(() ->
                OrderReply.newBuilder()
                        .setId(request.getId())
                        .setStatus("READY")
                        .setTotalCents(2599)
                        .build());
    }

    @Override
    public Multi<OrderReply> watchOrders(WatchOrdersRequest request) {
        throw new UnsupportedOperationException();
    }
}
```

- `@GrpcService` beans are automatically exposed as gRPC services and should not add extra CDI qualifiers.
- Service beans are `@Singleton` scoped; the request context is active during each call.
- The interface has no default methods, so write all of them. An `UnsupportedOperationException` thrown directly, as in `watchOrders`, gives the client `UNIMPLEMENTED`. In a failed `Uni`, it gives `UNKNOWN`. Fail with `StatusRuntimeException` to choose another code.

## Blocking work inside a service

Service methods run on the event loop by default. Mark truly blocking work explicitly:

```java
import io.smallrye.common.annotation.Blocking;

@Override
@Blocking
public Uni<OrderReply> getOrder(GetOrderRequest request) {
    // repository is your own blocking data access bean; map is your DTO mapping method
    Order order = repository.findById(request.getId());
    return Uni.createFrom().item(() -> map(order));
}
```

Use `@Blocking` for JDBC, filesystem, or remote clients that block the calling thread. For virtual threads, see [../concurrency/README.md](../concurrency/README.md).

## Inject a client with `@GrpcClient`

Inject the generated service interface when you want a Mutiny-friendly boundary:

```java
import io.quarkus.grpc.GrpcClient;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;
import org.acme.orders.GetOrderRequest;
import org.acme.orders.OrderQuery;

@ApplicationScoped
public class ShippingGateway {
    @GrpcClient("orders")
    OrderQuery orders;

    public Uni<String> fetchStatus(String id) {
        return orders.getOrder(GetOrderRequest.newBuilder().setId(id).build())
                .onItem().transform(reply -> reply.getStatus());
    }
}
```

If `@GrpcClient` has no value, Quarkus uses the field name as the client name. The name selects the `quarkus.grpc.clients.<name>.*` properties.

## Use generated stubs directly

Inject a blocking stub at imperative edges only:

```java
@GrpcClient("orders")
OrderQueryGrpc.OrderQueryBlockingStub orders;

String status = orders.getOrder(GetOrderRequest.newBuilder().setId(id).build()).getStatus();
```

You can also inject `MutinyOrderQueryGrpc.MutinyOrderQueryStub` or `io.grpc.Channel` when you need lower-level stub customization.

## Streaming shapes

Unary request, unary response:

```proto
rpc GetOrder (GetOrderRequest) returns (OrderReply) {}
```

Server streaming:

```java
import io.smallrye.mutiny.Multi;

@Override
public Multi<OrderReply> watchOrders(WatchOrdersRequest request) {
    return orderEvents.streamForCustomer(request.getCustomerId())
            .onItem().transform(this::map);
}
```

Client streaming:

```proto
rpc ImportOrders (stream ImportOrderRequest) returns (ImportSummary) {}
```

```java
import io.smallrye.mutiny.Multi;
import io.smallrye.mutiny.Uni;

@Override
public Uni<ImportSummary> importOrders(Multi<ImportOrderRequest> request) {
    return request
            .onItem().transform(this::toCommand)
            .collect().asList()
            .onItem().transform(this::runImport);
}
```

Bidirectional streaming:

```proto
rpc SyncOrders (stream SyncRequest) returns (stream SyncReply) {}
```

```java
@Override
public Multi<SyncReply> syncOrders(Multi<SyncRequest> request) {
    return request.onItem().transform(this::handleSync);
}
```

## `StreamObserver` style implementation

For code written against the standard gRPC Java API, `@GrpcService` can extend `OrderQueryGrpc.OrderQueryImplBase` and override `getOrder(request, StreamObserver<OrderReply>)`. Prefer Mutiny for new code; `StreamObserver` is mainly an interop escape hatch.

## Deadlines

Set a client-wide deadline in configuration when every call to a dependency should fail fast:

```properties
quarkus.grpc.clients.orders.deadline=2s
```

The deadline applies to every call made through that client. It is not a per-call timeout. For one call, use a Mutiny timeout:

```java
import java.time.Duration;

return orders.getOrder(request)
        .ifNoItem().after(Duration.ofSeconds(2)).fail();
```

## Metadata

Attach headers to a client when auth, tenant, or trace values must go on one call path:

```java
import io.grpc.Metadata;
import io.quarkus.grpc.GrpcClientUtils;

Metadata headers = new Metadata();
headers.put(Metadata.Key.of("tenant-id", Metadata.ASCII_STRING_MARSHALLER), tenantId);

OrderQuery withHeaders = GrpcClientUtils.attachHeaders(orders, headers);
return withHeaders.getOrder(request);
```

`GrpcClientUtils.attachHeaders` works with generated stubs and Mutiny clients. It throws `IllegalArgumentException` for other types, such as `io.grpc.Channel`. It returns a new client and leaves the injected one unchanged. For headers on every call, use a client interceptor instead.

## Interceptors

Server interceptor applied to every service (`@GlobalInterceptor`):

```java
import io.grpc.Metadata;
import io.grpc.ServerCall;
import io.grpc.ServerCallHandler;
import io.grpc.ServerInterceptor;
import io.quarkus.grpc.GlobalInterceptor;
import io.quarkus.logging.Log;
import jakarta.enterprise.context.ApplicationScoped;

@GlobalInterceptor
@ApplicationScoped
public class AuditInterceptor implements ServerInterceptor {
    @Override
    public <ReqT, RespT> ServerCall.Listener<ReqT> interceptCall(ServerCall<ReqT, RespT> call, Metadata headers,
            ServerCallHandler<ReqT, RespT> next) {
        Log.infof("gRPC call %s", call.getMethodDescriptor().getFullMethodName());
        return next.startCall(call, headers);
    }
}
```

Apply a server interceptor to one service with `@RegisterInterceptor(AuditInterceptor.class)` on the `@GrpcService` class.

Client interceptor applied to every injected client. Remove `@GlobalInterceptor` and add `@RegisterClientInterceptor(TenantHeaderInterceptor.class)` on an injection point to apply it to one client only:

```java
import io.grpc.CallOptions;
import io.grpc.Channel;
import io.grpc.ClientCall;
import io.grpc.ClientInterceptor;
import io.grpc.ForwardingClientCall;
import io.grpc.Metadata;
import io.grpc.MethodDescriptor;
import io.quarkus.grpc.GlobalInterceptor;
import jakarta.enterprise.context.ApplicationScoped;
import org.eclipse.microprofile.config.inject.ConfigProperty;

@GlobalInterceptor
@ApplicationScoped
public class TenantHeaderInterceptor implements ClientInterceptor {

    private static final Metadata.Key<String> TENANT = Metadata.Key.of("tenant-id", Metadata.ASCII_STRING_MARSHALLER);

    @ConfigProperty(name = "app.tenant-id")
    String tenantId;

    @Override
    public <ReqT, RespT> ClientCall<ReqT, RespT> interceptCall(MethodDescriptor<ReqT, RespT> method,
            CallOptions options, Channel next) {
        return new ForwardingClientCall.SimpleForwardingClientCall<>(next.newCall(method, options)) {
            @Override
            public void start(ClientCall.Listener<RespT> responseListener, Metadata headers) {
                headers.put(TENANT, tenantId);
                super.start(responseListener, headers);
            }
        };
    }
}
```

```java
import io.quarkus.grpc.GrpcClient;
import io.quarkus.grpc.RegisterClientInterceptor;

@GrpcClient("orders")
@RegisterClientInterceptor(TenantHeaderInterceptor.class)
OrderQuery orders;
```

Every injection point of this client then needs the annotation. If other beans use the client without the interceptor, inject it here under its own name, such as `@GrpcClient("orders-tenant")` with its own `quarkus.grpc.clients.orders-tenant.*` settings. Otherwise the build fails with `Ambiguous dependencies`.

Global interceptors run before service-specific ones. Implement `jakarta.enterprise.inject.spi.Prioritized` to order interceptors; the highest value runs first, and the default is `0`.

## Exception handling

Implement `ExceptionHandlerProvider` as a CDI bean to map exceptions to gRPC statuses. `transform` maps the exception; `createHandler` is abstract, so the provider must return a handler:

```java
import io.grpc.Metadata;
import io.grpc.ServerCall;
import io.grpc.Status;
import io.grpc.StatusRuntimeException;
import io.quarkus.grpc.ExceptionHandler;
import io.quarkus.grpc.ExceptionHandlerProvider;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class OrderExceptionHandlerProvider implements ExceptionHandlerProvider {

    @Override
    public <ReqT, RespT> ExceptionHandler<ReqT, RespT> createHandler(ServerCall.Listener<ReqT> listener,
            ServerCall<ReqT, RespT> call, Metadata metadata) {
        return new ExceptionHandler<>(listener, call, metadata) {
            @Override
            protected void handleException(Throwable t, ServerCall<ReqT, RespT> serverCall, Metadata trailers) {
                serverCall.close(ExceptionHandlerProvider.toStatus(t),
                        ExceptionHandlerProvider.toTrailers(t).orElse(trailers));
            }
        };
    }

    @Override
    public Throwable transform(Throwable t) {
        if (t instanceof OrderNotFoundException e) {
            return new StatusRuntimeException(Status.NOT_FOUND.withDescription(e.getMessage()));
        }
        return ExceptionHandlerProvider.toStatusException(t, false);
    }
}
```

## Customize the Netty server

`ServerBuilderCustomizer` runs before the Quarkus server settings are applied. On the default separate server the builder is a `VertxServerBuilder`. Declaring `NettyServerBuilder` as the type parameter fails at startup with `ClassCastException`, so reach the Netty builder through `nettyBuilder()`:

```java
import io.quarkus.grpc.api.ServerBuilderCustomizer;
import io.quarkus.grpc.runtime.config.GrpcServerConfiguration;
import io.vertx.grpc.VertxServerBuilder;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class FlowWindowCustomizer implements ServerBuilderCustomizer<VertxServerBuilder> {
    @Override
    public void customize(GrpcServerConfiguration config, VertxServerBuilder builder) {
        builder.nettyBuilder().initialFlowControlWindow(1024 * 1024);
    }
}
```

With `quarkus.grpc.server.use-separate-server=false`, Quarkus never calls the `VertxServerBuilder` overload. It calls `customize(GrpcServerConfiguration, GrpcServerOptions)` instead. That object exposes only `setMaxMessageSize`, which `quarkus.grpc.server.max-inbound-message-size` already sets. Set the flow window only on the separate server.

## Reflection and health

- gRPC reflection is enabled in dev mode and lets tools such as `grpcurl` inspect services. Outside dev mode, set `quarkus.grpc.server.enable-reflection-service=true`.
- Quarkus exposes the standard `grpc.health.v1` health service for implemented services.
- With SmallRye Health (`quarkus-smallrye-health`), `/q/health/ready` includes a `gRPC Server` check that lists each service.

## See Also

- [../service-communication/README.md](../service-communication/README.md) - Choosing REST, gRPC, or messaging
- [../concurrency/README.md](../concurrency/README.md) - Event loop, worker, and virtual thread execution for service methods
