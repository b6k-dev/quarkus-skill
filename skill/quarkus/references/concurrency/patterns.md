# Quarkus Concurrency Patterns

Use this file for task-shaped recipes. Method and annotation details are in [api.md](./api.md).

## Pattern: Call a blocking library from an endpoint

When to use:

- A JDBC driver, legacy SDK, or file read is called from a REST endpoint.

Example:

```java
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.PathParam;

@Path("/invoices")
public class InvoiceResource {

    private final LegacyInvoiceClient legacy;

    public InvoiceResource(LegacyInvoiceClient legacy) {
        this.legacy = legacy;
    }

    @GET
    @Path("/{id}")
    public String find(@PathParam("id") String id) {
        return legacy.fetchInvoice(id);
    }
}
```

- The plain return type puts the method on a worker thread. It needs no annotation.
- If the method must return `Uni`, add `@Blocking`. Without it, the method runs on the event loop, and the blocking call stalls it.
- Use `@RunOnVirtualThread` instead when you run on Java 21+ and the calls mostly wait for I/O. See [Blocking code on a virtual thread](#pattern-blocking-code-on-a-virtual-thread).

## Pattern: Blocking step inside a reactive chain

When to use:

- The endpoint returns `Uni` for everything else, and one step must call blocking code.

Example:

```java
import io.smallrye.mutiny.Uni;
import io.smallrye.mutiny.infrastructure.Infrastructure;
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.PathParam;

@Path("/reports")
public class ReportResource {

    @Inject
    LegacyRenderer legacyRenderer;

    @GET
    @Path("/{id}")
    public Uni<String> render(@PathParam("id") String id) {
        return Uni.createFrom().item(id)
                .emitOn(Infrastructure.getDefaultExecutor())
                .map(legacyRenderer::render);
    }
}
```

- `emitOn` moves only the steps after it to the worker pool. The steps before it stay on the event loop.
- Alternative: `vertx.executeBlocking(() -> legacyRenderer.render(id))` on the Mutiny `Vertx` returns a `Uni` with the same effect (see `api.md`).

## Pattern: Blocking code on a virtual thread

When to use:

- Java 21 or later.
- The method is simple blocking code, and it waits on a reactive client.
- The method must not return `Uni` or be `@NonBlocking`.

Example:

```java
import io.smallrye.common.annotation.RunOnVirtualThread;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.PathParam;
import java.time.Duration;

@Path("/prices")
public class PriceResource {

    private final PriceClient prices;

    public PriceResource(PriceClient prices) {
        this.prices = prices;
    }

    @GET
    @Path("/{symbol}")
    @RunOnVirtualThread
    public double latest(@PathParam("symbol") String symbol) {
        return prices.latest(symbol).await().atMost(Duration.ofSeconds(2));
    }
}
```

`PriceClient.latest` returns `Uni<Double>`. `await()` parks the virtual thread, so the carrier thread keeps running other work. The `atMost` timeout applies to the wait.

## Pattern: Blocking event bus consumer

When to use:

- A `@ConsumeEvent` handler calls blocking code, and the sender waits for the reply.

Example:

```java
import io.quarkus.vertx.ConsumeEvent;
import io.smallrye.common.annotation.Blocking;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class ReportConsumer {

    private final LegacyRenderer renderer;

    public ReportConsumer(LegacyRenderer renderer) {
        this.renderer = renderer;
    }

    @ConsumeEvent("reports.render")
    @Blocking
    public String render(String reportId) {
        return renderer.render(reportId);
    }
}
```

- Without `@Blocking`, a `String` consumer runs on the event loop (`vert.x-eventloop-thread-N`).
- Event bus addressing and the sender side are in `vertx-event-bus`.

## Pattern: Send live events to many subscribers

When to use:

- Every client of a Server-Sent Events endpoint, a GraphQL subscription, or a gRPC stream should get events as they happen.

Example:

```java
import io.smallrye.mutiny.Multi;
import io.smallrye.mutiny.operators.multi.processors.BroadcastProcessor;
import io.smallrye.mutiny.operators.multi.processors.SerializedProcessor;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class PriceFeed {

    private final BroadcastProcessor<Price> prices = BroadcastProcessor.create();
    private final SerializedProcessor<Price, Price> publisher = prices.serialized();

    public void publish(Price price) {
        publisher.onNext(price);
    }

    public Multi<Price> stream() {
        return prices.onOverflow().buffer(256);
    }
}
```

- Publish through `serialized()`. Parallel calls of `onNext` on the `BroadcastProcessor` itself are not safe: subscribers miss events or get one twice.
- Keep the overflow buffer. Without it, a client that is still busy with one event when the next one comes loses its stream.
- When the buffer of a slow client is full, only the stream of that client ends. If only the newest value counts, use `onOverflow().dropPreviousItems()` instead: slow clients skip values and stay connected.
- Subscribers get only events that are published after they connected, and only from the same application instance. With several instances, first send the event to all of them, for example with [Redis pub/sub](../data-redis/api.md).
- If the events already arrive in a messaging channel, inject it as a `Multi`. It serves many subscribers without this class (see [../messaging/api.md](../messaging/api.md#inject-channel-streams)).

## See Also

- [api.md](./api.md) - Thread selection rules and Mutiny calls used here
- [gotchas.md](./gotchas.md) - What happens when a pattern is applied to the wrong thread
- [../web-rest/README.md](../web-rest/README.md) - Endpoint signatures and Server-Sent Events
- [../web-graphql/README.md](../web-graphql/README.md) - GraphQL subscriptions
- [../service-communication-grpc/README.md](../service-communication-grpc/README.md) - gRPC streams
- [../messaging/README.md](../messaging/README.md) - Channels as event streams
- [../data-redis/README.md](../data-redis/README.md) - Pub/sub between application instances
- [../service-communication-rest/README.md](../service-communication-rest/README.md) - REST client calls used in the virtual thread pattern
