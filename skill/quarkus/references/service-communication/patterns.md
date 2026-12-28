# Service Communication Usage Patterns

Use these patterns to choose the simplest transport that fits the service boundary.

## Pattern: Call a standard HTTP service with a typed client

When to use:

- The downstream system already exposes a REST or HTTP API.
- You care about URLs, headers, status codes, and JSON payloads.

Route to `../service-communication-rest/patterns.md`.

## Pattern: Use gRPC for internal strongly typed RPC

When to use:

- Producer and consumer are internal services under coordinated control.
- Shared `.proto` files and streaming are acceptable or desirable.

Route to `../service-communication-grpc/patterns.md`.

## Pattern: Do not use synchronous RPC for integration events

When to use:

- The caller should not wait for the downstream side effect to finish.
- Retries, replay, consumer scaling, or buffer tolerance matter.

Example:

```java
import jakarta.enterprise.context.ApplicationScoped;
import java.util.concurrent.CompletionStage;
import org.eclipse.microprofile.reactive.messaging.Channel;
import org.eclipse.microprofile.reactive.messaging.Emitter;

@ApplicationScoped
class OrderService {
    @Channel("orders-out")
    Emitter<OrderPlaced> emitter;

    CompletionStage<Void> submit(OrderPlaced order) {
        return emitter.send(order);
    }
}
```

The stage completes when the broker has the message, and fails when it could not be sent. Do not ignore it.

Route to `../messaging/README.md` instead of forcing REST or gRPC into an eventing role.

## Pattern: Undo work across services with a saga (LRA)

When to use:

- One business action spans several services, and completed steps must be undone if a later step fails.
- Each service can undo its own work later, for example by releasing a reservation or refunding a payment.

When an event is enough, use the outbox pattern in [../messaging/patterns.md](../messaging/patterns.md#pattern-publish-events-atomically-with-an-outbox) instead.

Add `quarkus-narayana-lra`, `quarkus-rest-jackson`, and `quarkus-rest-client-jackson` to each service. A coordinator, which is a separate process, tracks the participants and calls them back. In dev and test mode, Dev Services start one as long as its URL is not set:

```properties
%prod.quarkus.lra.coordinator-url=http://lra-coordinator.example.com:50000/lra-coordinator
%prod.quarkus.rest-client.inventory.url=http://inventory.example.com
```

The order service starts the saga. `InventoryClient` is a `@RegisterRestClient(configKey = "inventory")` interface with the method `reserve()`; the client passes the LRA header on by itself. The maps stand for database tables:

```java
import static org.eclipse.microprofile.lra.annotation.ws.rs.LRA.LRA_HTTP_CONTEXT_HEADER;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.ws.rs.HeaderParam;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.PUT;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.core.Response;
import java.net.URI;
import java.time.temporal.ChronoUnit;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import org.eclipse.microprofile.lra.annotation.Compensate;
import org.eclipse.microprofile.lra.annotation.Complete;
import org.eclipse.microprofile.lra.annotation.ParticipantStatus;
import org.eclipse.microprofile.lra.annotation.ws.rs.LRA;
import org.eclipse.microprofile.rest.client.inject.RestClient;
import org.jboss.resteasy.reactive.RestQuery;

@Path("/orders")
@ApplicationScoped
public class OrderResource {
    private final Map<URI, String> orders = new ConcurrentHashMap<>();

    @Inject
    @RestClient
    InventoryClient inventory;

    @POST
    @LRA(value = LRA.Type.REQUIRES_NEW, timeLimit = 1, timeUnit = ChronoUnit.MINUTES)
    public Response place(@HeaderParam(LRA_HTTP_CONTEXT_HEADER) URI lraId, @RestQuery int amount) {
        orders.put(lraId, "PENDING");
        try {
            inventory.reserve();
        } catch (RuntimeException e) {
            return Response.status(Response.Status.CONFLICT).build();
        }
        if (amount > 100) {
            return Response.status(Response.Status.PAYMENT_REQUIRED).build();
        }
        return Response.ok().build();
    }

    @PUT
    @Path("/complete")
    @Complete
    public Response complete(@HeaderParam(LRA_HTTP_CONTEXT_HEADER) URI lraId) {
        orders.put(lraId, "PLACED");
        return Response.ok(ParticipantStatus.Completed.name()).build();
    }

    @PUT
    @Path("/compensate")
    @Compensate
    public Response compensate(@HeaderParam(LRA_HTTP_CONTEXT_HEADER) URI lraId) {
        orders.put(lraId, "CANCELLED");
        return Response.ok(ParticipantStatus.Compensated.name()).build();
    }
}
```

The inventory service joins the saga (same imports, plus `java.util.HashSet` and `java.util.Set`):

```java
@Path("/inventory")
@ApplicationScoped
public class InventoryResource {
    private final Set<URI> reserved = new HashSet<>();
    private int stock = 2;

    @POST
    @LRA(value = LRA.Type.MANDATORY, end = false, cancelOnFamily = {})
    public synchronized Response reserve(@HeaderParam(LRA_HTTP_CONTEXT_HEADER) URI lraId) {
        if (stock == 0) {
            return Response.status(Response.Status.CONFLICT).build();
        }
        stock--;
        reserved.add(lraId);
        return Response.noContent().build();
    }

    @PUT
    @Path("/complete")
    @Complete
    public synchronized Response complete(@HeaderParam(LRA_HTTP_CONTEXT_HEADER) URI lraId) {
        reserved.remove(lraId);
        return Response.ok(ParticipantStatus.Completed.name()).build();
    }

    @PUT
    @Path("/compensate")
    @Compensate
    public synchronized Response compensate(@HeaderParam(LRA_HTTP_CONTEXT_HEADER) URI lraId) {
        if (reserved.remove(lraId)) {
            stock++;
        }
        return Response.ok(ParticipantStatus.Compensated.name()).build();
    }
}
```

- The coordinator calls `@Complete` on every participant when the LRA closes, and `@Compensate` when it is cancelled. It repeats a callback that fails, so both must be idempotent.
- `end = false`: without it, the LRA closes as soon as `reserve` returns, and nothing can be undone later.
- `cancelOnFamily = {}`: without it, a 4xx or 5xx from `reserve` cancels the LRA at once. With it, only the caller decides.
- In `place`, a response with 4xx or 5xx cancels the LRA. An exception that no exception mapper handles does not, and the exceptions of the REST client are such a case. Catch them as shown, or add a mapper.
- `timeLimit` is the safety net: the coordinator cancels an LRA that is still open after that time, for example because the service crashed.
- The coordinator calls back at the address of the original request. Behind a proxy or in Kubernetes, set `quarkus.lra.base-uri` to an address that the coordinator can reach. Otherwise the LRA never finishes.
- A class with an `@LRA` method needs a `@Compensate` or `@AfterLRA` method, or the build fails.

## Pattern: Keep transport details at the boundary

When to use:

- A service layer should stay focused on domain logic rather than transport mechanics.

Example:

```java
@ApplicationScoped
class ShippingService {
    private final InventoryGateway inventory;

    ShippingService(InventoryGateway inventory) {
        this.inventory = inventory;
    }
}
```

Hide REST clients or gRPC stubs behind a small gateway or adapter when the rest of the code should not care about transport choice.

## See Also

- [../messaging/README.md](../messaging/README.md) - Outbox pattern and broker channels
