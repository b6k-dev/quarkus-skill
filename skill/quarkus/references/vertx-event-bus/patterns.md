# Quarkus Vert.x Event Bus Usage Patterns

Use these patterns for local asynchronous messaging workflows. For the individual calls, see [api.md](./api.md).

## Pattern: Keep an HTTP Handler Non-Blocking While a Worker Does the Work

When to use:

- A REST endpoint delegates blocking work to a consumer and waits for the reply.

Example:

```java
import io.quarkus.vertx.ConsumeEvent;
import io.smallrye.common.annotation.Blocking;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
class ReportWorker {
    @Inject
    ReportRenderer reportRenderer;

    @ConsumeEvent("reports")
    @Blocking
    String render(String reportId) {
        return reportRenderer.render(reportId);
    }
}
```

The endpoint sends `bus.<String>request("reports", id)` and maps the reply body, as shown in [api.md](./api.md#inject-and-use-the-eventbus). `@Blocking` runs the render on a worker thread, so the event loop stays free.

## Pattern: Fan Out One Notification to Local Listeners

When to use:

- One event should reach several local listeners, and each listener handles its own failures.

Example:

```java
import io.quarkus.vertx.ConsumeEvent;
import io.smallrye.common.annotation.Blocking;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

record Notice(String text) {
}

@ApplicationScoped
class EmailListener {
    @Inject
    EmailSender mailer;

    @ConsumeEvent("notifications")
    @Blocking
    void send(Notice notice) {
        mailer.send(notice);
    }
}

@ApplicationScoped
class AuditListener {
    @Inject
    AuditTrail audit;

    @ConsumeEvent("notifications")
    @Blocking
    void record(Notice notice) {
        audit.record(notice);
    }
}
```

The publisher calls `bus.publish("notifications", notice)`. Both listeners receive the notice. `@Blocking` is needed because sending mail and writing to a database block the thread. A listener that throws does not return the failure to the publisher, so handle errors inside each listener.

Use `publish` for fan-out. Use `send` when only one listener should handle each message.

## Pattern: Bound the Wait for a Reply

When to use:

- The caller must not wait the default 30 seconds for a consumer that may be slow or stuck.

Example:

```java
import io.vertx.core.eventbus.DeliveryOptions;
import io.vertx.mutiny.core.eventbus.EventBus;
import io.vertx.mutiny.core.eventbus.Message;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
class PriceClient {
    @Inject
    EventBus bus;

    Uni<String> price(String sku) {
        return bus.<String>request("prices", sku, new DeliveryOptions().setSendTimeout(500))
                .onItem().transform(Message::body);
    }
}
```

The `setSendTimeout` value is in milliseconds. A reply that arrives later fails the `Uni` with a `ReplyException` of type `TIMEOUT`.

## See Also

- [api.md](./api.md) - Consumer, `EventBus`, and `DeliveryOptions` calls used above
- [gotchas.md](./gotchas.md) - Delivery surprises and failure reporting
- [../signals/patterns.md](../signals/patterns.md) - Typed request-reply chains inside one process
