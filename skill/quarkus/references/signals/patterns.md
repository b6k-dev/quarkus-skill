# Quarkus Signals Usage Patterns

Use these patterns for request-reply chains, runtime receivers, and tests that wait for receivers.

## Pattern: Chain Request-Reply Stages

When to use:

- A stage must call the next stage and return its result to the original caller.

Example:

```java
import io.quarkus.signals.Receives;
import io.quarkus.signals.Signal;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

public record Stage1(String id) {
}

public record Stage2(String id) {
}

@ApplicationScoped
public class Pipeline {

    @Inject
    Signal<Stage2> stage2;

    public Uni<String> first(@Receives Stage1 stage) {
        return stage2.reactive().request(new Stage2(stage.id()), String.class)
                .onItem().transform(response -> "pipe:" + response);
    }

    public String second(@Receives Stage2 stage) {
        return "two-" + stage.id();
    }
}
```

The caller starts the chain with `stage1.request(new Stage1("x"), String.class)` and receives `pipe:two-x`. The first stage returns a `Uni`, so it runs on the event loop. The second stage returns a plain `String`, so it runs on a worker thread.

Use `request` only when the caller needs the answer. A `request` with no matching receiver returns `null`, so a missing stage fails silently; check the result.

## Pattern: Register Receivers at Runtime

When to use:

- A feature flag or tenant decides at startup or at request time whether a listener is active.

Example:

```java
import io.quarkus.signals.Receivers;
import io.quarkus.signals.Receivers.Registration;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import org.jboss.logging.Logger;

@ApplicationScoped
public class FeatureListeners {

    private static final Logger LOG = Logger.getLogger(FeatureListeners.class);

    @Inject
    Receivers receivers;

    Registration enable(String tenant) {
        return receivers.newReceiver(OrderPlaced.class)
                .notify(ctx -> handle(tenant, ctx.signal()));
    }

    void disable(Registration registration) {
        registration.unregister();
    }

    void handle(String tenant, OrderPlaced order) {
        LOG.infof("Tenant %s received order %s", tenant, order.orderId());
    }
}
```

Runtime receivers run in the `BLOCKING` model unless you set another one. Keep the `Registration` to unregister later. A signal emitted after `unregister()` does not reach the receiver.

## Pattern: Wait for Receivers in Tests

When to use:

- A `@QuarkusTest` asserts on state that a receiver writes.

`publish()` can return before a blocking receiver has run, so an assertion right after it can fail. Wait on the reactive variant instead:

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import io.quarkus.signals.Receives;
import io.quarkus.signals.Signal;
import io.quarkus.test.junit.QuarkusTest;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;
import org.junit.jupiter.api.Test;

record OrderPlaced(String orderId) {
}

@QuarkusTest
class OrderSignalTest {

    @Inject
    Signal<OrderPlaced> orderPlaced;

    @Inject
    AuditLog auditLog;

    @Test
    void auditReceiverRunsBeforeAssertion() {
        OrderPlaced event = new OrderPlaced("o-1");

        orderPlaced.reactive().publish(event).await().indefinitely();

        assertEquals(
                List.of("o-1"),
                auditLog.recorded(),
                "audit receiver should record the order");
    }
}

@ApplicationScoped
class AuditLog {

    private final List<String> recorded = new CopyOnWriteArrayList<>();

    void record(@Receives OrderPlaced order) {
        recorded.add(order.orderId());
    }

    List<String> recorded() {
        return List.copyOf(recorded);
    }
}
```

`await().indefinitely()` returns after every matching receiver completes. When a receiver fails, the test fails with a `CompositeException` that holds the failures of all receivers.

## See Also

- [api.md](./api.md) - Emission modes, qualifiers, and the execution model
- [gotchas.md](./gotchas.md) - Silent failures and null responses
- [../testing/README.md](../testing/README.md) - Quarkus test setup and profiles
