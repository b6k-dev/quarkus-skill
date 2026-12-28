# Quarkus Service Communication REST Usage Patterns

Use these patterns for repeatable outbound HTTP integration workflows.

## Pattern: Define a typed downstream client

When to use:

- One service calls another service with a stable HTTP contract.
- You want config-driven base URLs and typed payload mapping.

Example:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.PathParam;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;
import org.eclipse.microprofile.rest.client.inject.RestClient;

@Path("/customers")
@RegisterRestClient(configKey = "customer-api")
public interface CustomerClient {
    @GET
    @Path("/{id}")
    CustomerView get(@PathParam("id") String id);
}

@ApplicationScoped
public class CustomerGateway {
    @Inject
    @RestClient
    CustomerClient customers;

    public CustomerView load(String id) {
        return customers.get(id);
    }
}
```

Keep the interface free of business logic. The gateway maps `CustomerView` to what the service layer needs.

## Pattern: Forward caller headers

When to use:

- The downstream service needs the caller's identity or a request ID from the incoming request.

Example:

```java
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.rest.client.annotation.RegisterClientHeaders;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@Path("/reports")
@RegisterRestClient(configKey = "report-api")
@RegisterClientHeaders
public interface ReportClient {
    @GET
    @Path("/summary")
    ReportSummary summary();
}
```

```properties
org.eclipse.microprofile.rest.client.propagateHeaders=Authorization,X-Request-Id
```

- The listed headers are copied from the incoming HTTP request onto the outgoing call. The factory reads the current request, so headers are copied only for calls made while handling a request.
- Headers the service creates itself (a new trace ID per call) belong to `@ClientHeaderParam`. See [api.md](./api.md#headers-on-every-call).
- If the service must obtain its own access token, use [../security-oidc-client/README.md](../security-oidc-client/README.md) instead of forwarding the incoming one.

## Pattern: Discover the service with Stork

When to use:

- The downstream has several instances and you want Stork to pick one per call.

Example:

```java
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Produces;
import jakarta.ws.rs.core.MediaType;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@RegisterRestClient(baseUri = "stork://my-service")
public interface MyService {
    @GET
    @Produces(MediaType.TEXT_PLAIN)
    String get();
}
```

Inject it with `@RestClient` like any other client. The `my-service` name must match the `quarkus.stork.my-service.*` properties. See [configuration.md](./configuration.md#service-discovery-with-stork).

## Pattern: Compose non-blocking downstream calls

When to use:

- The request flow is already reactive.
- You need to combine multiple remote calls without blocking threads.

Example:

```java
import io.smallrye.mutiny.Uni;

public Uni<OrderView> loadOrder(String id) {
    return orders.get(id)
            .onItem().transformToUni(order -> shipments.get(order.shipmentId())
                    .map(shipment -> new OrderView(order, shipment)));
}
```

Keep the full chain reactive. Avoid `.await().indefinitely()` in request paths.

## Pattern: Relay a downstream event stream

When to use:

- A downstream service publishes Server-Sent Events and this service must forward the payloads.

Example:

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import io.smallrye.mutiny.Multi;
import io.smallrye.mutiny.unchecked.Unchecked;
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.core.MediaType;
import org.eclipse.microprofile.rest.client.inject.RestClient;
import org.jboss.resteasy.reactive.RestStreamElementType;

@Path("/price-feed")
public class PriceRelayResource {
    @Inject
    @RestClient
    PriceStreamClient upstream;

    @Inject
    ObjectMapper mapper;

    @GET
    @RestStreamElementType(MediaType.APPLICATION_JSON)
    public Multi<Price> prices() {
        return upstream.stream()
                .map(Unchecked.function(json -> mapper.readValue(json, Price.class)));
    }
}
```

- `PriceStreamClient` is the interface from [api.md](./api.md#streaming-and-server-sent-events). Its filter drops keep-alive comments.
- To forward the payload unchanged, return `Multi<String>` and leave out `map`.
- Each browser connection opens its own connection to the downstream service. To share one, see [../concurrency/patterns.md](../concurrency/patterns.md#pattern-send-live-events-to-many-subscribers).

## Pattern: Put resilience on the business method

When to use:

- A downstream dependency is important but can fail transiently.

Put retry, timeout, circuit breaker and fallback annotations on the service method that makes the business decision, not on every client method. The annotations belong to MicroProfile Fault Tolerance; see [../fault-tolerance/README.md](../fault-tolerance/README.md).

## See Also

- [../service-communication/patterns.md](../service-communication/patterns.md) - Choosing REST, gRPC or messaging
- [../web-rest/README.md](../web-rest/README.md) - Server endpoints that call these clients
- [../security-oidc-client/README.md](../security-oidc-client/README.md) - Access tokens for outgoing calls
- [../fault-tolerance/README.md](../fault-tolerance/README.md) - Retries, timeouts, circuit breakers, and fallbacks
