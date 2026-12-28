# Quarkus CDI Events API Reference

Use this file for CDI event APIs and compact, copy-ready examples.

## Fire a local domain event

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Event;
import jakarta.inject.Inject;
import jakarta.transaction.Transactional;

record OrderPlaced(String id) {
}

@ApplicationScoped
class Orders {
    @Inject
    Event<OrderPlaced> orderPlaced;

    @Transactional
    void place(String id) {
        orderPlaced.fire(new OrderPlaced(id));
    }
}
```

`fire()` returns after every synchronous observer has run. An exception thrown by an `IN_PROGRESS` observer propagates to the caller of `fire()`. Transactional observers behave differently, see [Transactional observers](#transactional-observers).

## Observe synchronously

```java
import jakarta.annotation.Priority;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;

@ApplicationScoped
class AuditLog {
    void onOrder(@Observes @Priority(1) OrderPlaced event) {
    }
}
```

- Observers run in the thread that calls `fire()`.
- `@Priority` on the event parameter orders the observers of an event. Lower values run first, and the default is `2500`. On the method, the annotation has no effect.
- `fire()` does not notify `@ObservesAsync` observers.

## Observe asynchronously

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Event;
import jakarta.enterprise.event.ObservesAsync;
import jakarta.inject.Inject;
import java.util.concurrent.CompletionStage;

@ApplicationScoped
class Notifications {
    void onOrder(@ObservesAsync OrderPlaced event) {
    }
}

@ApplicationScoped
class OrderNotifier {
    @Inject
    Event<OrderPlaced> orderPlaced;

    CompletionStage<OrderPlaced> notifyAsync(String id) {
        return orderPlaced.fireAsync(new OrderPlaced(id));
    }
}
```

- `fireAsync()` notifies only `@ObservesAsync` observers, on a worker thread. The returned `CompletionStage` completes after all of them have run.
- An exception in one async observer does not stop the others. The stage completes exceptionally with `CompletionException`. With one failure, its cause is that exception. With several, the cause is `null` and every failure is in `getSuppressed()`.
- Two events fired one after the other are handled in parallel, and the second can finish first. Do not rely on their order.
- Quarkus logs each async failure at ERROR by default.
- An async observer fired during an authenticated request sees the caller's `SecurityIdentity`. A `@RequestScoped` bean in the observer is a new instance, not the one the caller used.
- Return `void`. A `Uni` returned by an `@ObservesAsync` method is never subscribed, so its work does not run. Subscribe to the `Uni` inside the method instead.
- `@ObservesAsync` is still in-process. It is async dispatch, not messaging with durability.

## Transactional observers

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;
import jakarta.enterprise.event.TransactionPhase;

@ApplicationScoped
class AuditLog {
    void onOrder(@Observes(during = TransactionPhase.AFTER_SUCCESS) OrderPlaced event) {
    }
}
```

| Phase | Notified |
|-------|----------|
| `IN_PROGRESS` | At `fire()`, inside the transaction. Default |
| `BEFORE_COMPLETION` | During the before-completion phase of the transaction |
| `AFTER_SUCCESS` | After a successful commit |
| `AFTER_FAILURE` | After rollback |
| `AFTER_COMPLETION` | After completion, whatever the outcome |

- An exception from an `IN_PROGRESS` observer propagates to the caller of `fire()`. If the caller's transactional method lets it escape, the transaction rolls back.
- An exception from a `BEFORE_COMPLETION`, `AFTER_SUCCESS`, `AFTER_FAILURE`, or `AFTER_COMPLETION` observer does not reach the caller and does not change the outcome. Quarkus logs it at ERROR.
- Without an active transaction, transactional observers run when the event is fired, including `AFTER_SUCCESS` and `AFTER_FAILURE`. An exception from any of them propagates to the caller of `fire()`, and the observers after it do not run.
- Use `AFTER_SUCCESS` for side effects that must happen only after a successful commit.

## See Also

- [../vertx-event-bus/api.md](../vertx-event-bus/api.md) - Address-based delivery with request-reply
- [../signals/api.md](../signals/api.md) - Typed receivers, request-reply, and qualifiers
