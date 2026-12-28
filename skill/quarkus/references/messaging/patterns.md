# Quarkus Messaging Usage Patterns

Use these patterns for repeatable broker-backed messaging workflows.

## Pattern: Bridge HTTP to a Broker with an Emitter

When to use:

- A REST endpoint accepts a request and publishes an event.

Example:

```java
import io.smallrye.reactive.messaging.MutinyEmitter;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.core.Response;
import org.eclipse.microprofile.reactive.messaging.Channel;

@Path("/orders")
@ApplicationScoped
class OrderResource {
    @Channel("orders-out")
    MutinyEmitter<OrderPlaced> emitter;

    @POST
    public Response create(OrderPlaced order) {
        emitter.sendAndAwait(order);
        return Response.accepted().build();
    }
}
```

`sendAndAwait` blocks the calling thread until the message is acknowledged, which for a broker channel means that the broker has it. For a non-blocking endpoint, return the `CompletionStage` from `emitter.send(...)` instead (see [api.md](./api.md#imperative-publishing-with-channel)). Keep the endpoint thin and move broker routing into configuration.

## Pattern: Use Internal Channels Only When You Need Channel Semantics In One Service

When to use:

- The event stays in one application, but you specifically want channel composition, stream wiring, or back-pressure.

Example:

```java
import io.quarkus.logging.Log;
import jakarta.enterprise.context.ApplicationScoped;
import org.eclipse.microprofile.reactive.messaging.Channel;
import org.eclipse.microprofile.reactive.messaging.Emitter;
import org.eclipse.microprofile.reactive.messaging.Incoming;

@ApplicationScoped
class CommandGateway {
    @Channel("internal-orders")
    Emitter<OrderPlaced> emitter;

    void submit(OrderPlaced order) {
        emitter.send(order);
    }
}

@ApplicationScoped
class OrderProjector {
    @Incoming("internal-orders")
    void project(OrderPlaced order) {
        Log.infof("projecting order %s", order.id());
    }
}
```

Every internal channel needs a producer and a consumer in the application. If you do not need channel semantics, plain CDI events are usually simpler (see [../cdi-events/README.md](../cdi-events/README.md)). For request/reply or event-loop dispatch, use [../vertx-event-bus/README.md](../vertx-event-bus/README.md).

## Pattern: Move Blocking Work Off the Event Loop

When to use:

- A consumer writes to a database, calls a blocking SDK, or performs filesystem work.

Example:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.persistence.EntityManager;
import jakarta.transaction.Transactional;
import org.eclipse.microprofile.reactive.messaging.Incoming;

@ApplicationScoped
class InvoiceConsumer {
    @Inject
    EntityManager em;

    @Incoming("invoices")
    @Transactional
    void persist(Invoice invoice) {
        em.persist(invoice);
    }
}
```

`@Transactional` implies blocking execution, so the handler runs on a worker thread without `@Blocking`. The example needs `quarkus-hibernate-orm`, which brings the JTA transaction manager for `@Transactional`. Use `@RunOnVirtualThread` on Java 21 or later when you want each message on its own virtual thread. Such handlers do not keep message order. For thread pools and the execution model, see [../concurrency/README.md](../concurrency/README.md).

## Pattern: Test Without a Broker Using `InMemoryConnector`

When to use:

- You want fast JVM tests for channel logic without Docker or Dev Services.

Resource that switches the channels to in-memory:

```java
import io.quarkus.test.common.QuarkusTestResourceLifecycleManager;
import io.smallrye.reactive.messaging.memory.InMemoryConnector;
import java.util.HashMap;
import java.util.Map;

public class MessagingTestResource implements QuarkusTestResourceLifecycleManager {
    @Override
    public Map<String, String> start() {
        Map<String, String> env = new HashMap<>();
        env.putAll(InMemoryConnector.switchIncomingChannelsToInMemory("orders-in"));
        env.putAll(InMemoryConnector.switchOutgoingChannelsToInMemory("orders-out"));
        return env;
    }

    @Override
    public void stop() {
        InMemoryConnector.clear();
    }
}
```

Test that uses the resource:

```java
import static org.awaitility.Awaitility.await;
import static org.junit.jupiter.api.Assertions.assertEquals;

import io.quarkus.test.common.QuarkusTestResource;
import io.quarkus.test.junit.QuarkusTest;
import io.smallrye.reactive.messaging.memory.InMemoryConnector;
import io.smallrye.reactive.messaging.memory.InMemorySink;
import io.smallrye.reactive.messaging.memory.InMemorySource;
import jakarta.inject.Inject;
import java.util.List;
import org.eclipse.microprofile.reactive.messaging.Message;
import org.eclipse.microprofile.reactive.messaging.spi.Connector;
import org.junit.jupiter.api.Test;

@QuarkusTest
@QuarkusTestResource(MessagingTestResource.class)
class OrderFlowTest {
    @Inject
    @Connector("smallrye-in-memory")
    InMemoryConnector connector;

    @Test
    void forwardsUpperCasedOrders() {
        InMemorySource<String> ordersIn = connector.source("orders-in");
        InMemorySink<String> ordersOut = connector.sink("orders-out");
        ordersOut.clear();

        ordersIn.send("pending");

        await().untilAsserted(() -> assertEquals(
                List.of("PENDING"), ordersOut.received().stream().map(Message::getPayload).toList(),
                "order was not upper-cased"));
    }
}
```

Tests share the application, and a sink keeps the messages of all of them, so clear it at the start of each test. Compare the whole list. `received().get(0)` ends the wait with an `IndexOutOfBoundsException` when no message has arrived yet.

This test needs the in-memory and Awaitility dependencies (see [api.md](./api.md#dependencies)). The application needs a processor for the test to have a result, for example `@Incoming("orders-in") @Outgoing("orders-out") String toUpper(String order)`. Connector metadata is absent from in-memory messages. For connector-specific metadata, serialization, or native coverage, use Dev Services with a real broker (see [configuration.md](./configuration.md#dev-services)). Test setup in general is in [../testing/README.md](../testing/README.md).

## Pattern: Publish Events Atomically with an Outbox

When to use:

- A business write and an integration event must commit together, so that no event is lost when the broker is down.

Example:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.persistence.EntityManager;
import jakarta.transaction.Transactional;

@ApplicationScoped
class UserService {
    @Inject
    EntityManager em;

    @Transactional
    void register(String username) {
        em.persist(new UserAccount(username));
        em.persist(new OutboxEvent("user-registered", username));
    }
}
```

The `@Transactional` method commits the user row and the outbox row together. `UserAccount` and `OutboxEvent` are entities. `OutboxEvent` has a generated `id`, a `type`, and a `payload`. A scheduled job sends the rows and deletes each one after the broker has acknowledged it. Besides the connector, the example needs `quarkus-hibernate-orm`, a JDBC driver, and `quarkus-scheduler`:

```java
import java.util.List;
import io.quarkus.logging.Log;
import io.quarkus.scheduler.Scheduled;
import io.smallrye.reactive.messaging.MutinyEmitter;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.persistence.EntityManager;
import jakarta.persistence.LockModeType;
import jakarta.transaction.Transactional;
import org.eclipse.microprofile.reactive.messaging.Channel;

@ApplicationScoped
class OutboxRelay {
    @Inject
    EntityManager em;

    @Channel("user-events")
    MutinyEmitter<String> events;

    @Scheduled(every = "1s", delayed = "5s", concurrentExecution = Scheduled.ConcurrentExecution.SKIP)
    @Transactional
    void sendPending() {
        List<OutboxEvent> pending = em.createQuery("from OutboxEvent order by id", OutboxEvent.class)
                .setMaxResults(50)
                .setLockMode(LockModeType.PESSIMISTIC_WRITE)
                .getResultList();
        for (OutboxEvent event : pending) {
            try {
                events.sendAndAwait(event.payload);
            } catch (RuntimeException e) {
                Log.errorf(e, "Outbox event %d was not sent", event.id);
                return;
            }
            em.remove(event);
        }
    }
}
```

- The lock makes other application instances wait, so two instances do not send the same row.
- When a send fails, the job stops at this event and keeps the order. The events before it are committed as sent, and the next run starts with the failed one.
- An event can still be sent twice, for example when the instance stops before the commit, so consumers must tolerate duplicates.
- An event that the broker never accepts, for example because it is too large, blocks all later ones. Alert on the log message, and limit the payload size when you write the row.
- `delayed` gives the channel time to start. Without it, the first run can fail with `SRMSG00019`.
- While the broker is down, the readiness check of the channel fails, and Kubernetes stops all requests to the application. With an outbox the application can continue, so turn that check off: `quarkus.messaging.health.user-events.readiness.enabled=false`.
- At shutdown, wait for the job as shown in [../scheduling/patterns.md](../scheduling/patterns.md#let-a-running-job-finish-at-shutdown).

## See Also

- [../cdi-events/README.md](../cdi-events/README.md) - Events inside one application
- [../vertx-event-bus/README.md](../vertx-event-bus/README.md) - Request and reply between beans
- [../concurrency/README.md](../concurrency/README.md) - Blocking, reactive, and virtual-thread execution
- [../testing/README.md](../testing/README.md) - Test structure, profiles, and test resources
- [../scheduling/README.md](../scheduling/README.md) - Jobs that finish before the shutdown
