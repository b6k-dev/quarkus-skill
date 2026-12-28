# Quarkus Messaging API Reference

Use this file for Reactive Messaging APIs and compact, copy-ready examples.

## Dependencies

Add one connector extension per broker. All artifacts are managed by the Quarkus BOM:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-messaging-amqp</artifactId>
</dependency>
```

| Broker | Artifact | Connector name |
|--------|----------|----------------|
| AMQP 1.0 | `quarkus-messaging-amqp` | `smallrye-amqp` |
| RabbitMQ (AMQP 0-9-1, preview) | `quarkus-messaging-rabbitmq` | `smallrye-rabbitmq` |
| Apache Pulsar | `quarkus-messaging-pulsar` | `smallrye-pulsar` |
| MQTT (preview) | `quarkus-messaging-mqtt` | `smallrye-mqtt` |

Each connector brings `quarkus-messaging`. Add that artifact alone when the application uses only internal channels.

For tests without a broker, add the in-memory connector with `test` scope:

```xml
<dependency>
    <groupId>io.smallrye.reactive</groupId>
    <artifactId>smallrye-reactive-messaging-in-memory</artifactId>
    <scope>test</scope>
</dependency>
```

The test examples in [patterns.md](./patterns.md) also use Awaitility (`await()`). Add it with `test` scope. The BOM sets the version:

```xml
<dependency>
    <groupId>org.awaitility</groupId>
    <artifactId>awaitility</artifactId>
    <scope>test</scope>
</dependency>
```

## Core channel annotations

The examples in this section use these imports:

```java
import jakarta.enterprise.context.ApplicationScoped;
import io.quarkus.logging.Log;
import io.smallrye.mutiny.Multi;
import org.eclipse.microprofile.reactive.messaging.Incoming;
import org.eclipse.microprofile.reactive.messaging.Outgoing;
```

Transform a payload from one channel to another:

```java
@ApplicationScoped
class PriceProcessor {
    @Incoming("prices-in")
    @Outgoing("prices-out")
    String normalize(String payload) {
        return payload.trim().toUpperCase();
    }
}
```

Consume only:

```java
@ApplicationScoped
class AuditConsumer {
    @Incoming("audit")
    void onMessage(String payload) {
        Log.infof("audit: %s", payload);
    }
}
```

Produce only. The method is called to generate the stream:

```java
@ApplicationScoped
class SeedProducer {
    @Outgoing("seed")
    Multi<String> seed() {
        return Multi.createFrom().items("a", "b", "c");
    }
}
```

Do not call `@Incoming` or `@Outgoing` methods from user code. Quarkus invokes them.

## Imperative publishing with `@Channel`

Send from REST endpoints, scheduled jobs, or other imperative code:

```java
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import java.util.concurrent.CompletionStage;
import org.eclipse.microprofile.reactive.messaging.Channel;
import org.eclipse.microprofile.reactive.messaging.Emitter;

@Path("/orders")
@ApplicationScoped
class OrderResource {
    @Channel("orders-out")
    Emitter<OrderPlaced> emitter;

    @POST
    public CompletionStage<Void> create(OrderPlaced order) {
        return emitter.send(order);
    }
}
```

`Emitter` buffers messages sent to the channel. Use `MutinyEmitter<T>` (`io.smallrye.reactive.messaging.MutinyEmitter`) for `sendAndAwait` and other Mutiny methods.

`@OnOverflow` sets what happens when the consumer or the broker is slower than the sender:

```java
import io.smallrye.reactive.messaging.MutinyEmitter;
import org.eclipse.microprofile.reactive.messaging.Channel;
import org.eclipse.microprofile.reactive.messaging.OnOverflow;

@Channel("prices")
@OnOverflow(value = OnOverflow.Strategy.BUFFER, bufferSize = 500)
MutinyEmitter<Double> prices;
```

| Strategy | When the consumer or the broker is too slow |
|----------|---------------------------------------------|
| `BUFFER` (default) | Messages wait in the buffer. `bufferSize` sets its size (default 128). When it is full, `send` fails with `SRMSG00034: Insufficient downstream requests to emit item` |
| `UNBOUNDED_BUFFER` | Messages wait in a buffer that grows without a limit |
| `THROW_EXCEPTION` | `send` fails at once with `SRMSG00034` |
| `DROP`, `LATEST`, `NONE` | Messages are lost without an error. `LATEST` keeps the newest one. For a lost message, the result of `send` never completes, so an endpoint that returns it hangs |
| `FAIL` | The first overflow ends the channel. All later sends fail with `SRMSG00028`, until the application restarts |

`Emitter.send(payload)` throws the exception. `MutinyEmitter.send(payload)` returns a failed `Uni`. `sendAndForget` only logs it.

## Inject channel streams

Inject a channel as a stream, for example to send its messages to browsers as Server-Sent Events:

```java
import io.smallrye.mutiny.Multi;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.core.MediaType;
import org.eclipse.microprofile.reactive.messaging.Channel;
import org.jboss.resteasy.reactive.RestStreamElementType;

@Path("/prices")
class PriceStreamResource {
    @Channel("prices")
    Multi<Double> prices;

    @GET
    @RestStreamElementType(MediaType.APPLICATION_JSON)
    public Multi<Double> stream() {
        return prices;
    }
}
```

- Many clients can connect at the same time. Each one gets the messages that arrive while it is connected.
- With `Multi<T>`, a message is acknowledged before your code gets the payload. If your code then fails, the message is not delivered again. Use an `@Incoming` method for work that must not be lost.
- With `Multi<Message<T>>` you acknowledge each message yourself. `Publisher<T>` (`org.reactivestreams.Publisher` or `java.util.concurrent.Flow.Publisher`) is accepted too.
- With several application instances, a Kafka consumer group delivers each message to only one of them. To reach the clients of every instance, set `mp.messaging.incoming.prices.group.id=${quarkus.uuid}`, which gives each instance its own group.

## Messages and metadata

Prefer payload signatures. Use `Message<T>` when you need the envelope, for example to read metadata or ack manually:

```java
import org.eclipse.microprofile.reactive.messaging.Message;

@Incoming("orders-in")
@Outgoing("orders-out")
Message<String> process(Message<String> message) {
    return message.withPayload(message.getPayload().toUpperCase());
}
```

Connector metadata is injected by type after the payload parameter. This example uses the AMQP connector. Messages from in-memory channels carry no connector metadata:

```java
import io.smallrye.reactive.messaging.amqp.IncomingAmqpMetadata;

@Incoming("orders-in")
void audit(String payload, IncomingAmqpMetadata metadata) {
    Log.infof("%s subject=%s", payload, metadata.getSubject());
}
```

## Fan-out and fan-in

Dispatch each message to every consumer of an outgoing channel:

```java
import io.smallrye.reactive.messaging.annotations.Broadcast;

@Incoming("raw")
@Outgoing("enriched")
@Broadcast
String enrich(String payload) {
    return payload.toUpperCase();
}
```

`@Broadcast` takes the number of subscribers to wait for. The default `0` dispatches immediately.

To send one message to selected outgoing channels, declare several `@Outgoing` channels on the method and return `io.smallrye.reactive.messaging.Targeted`, for example `Targeted.of("out1", payload1, "out2", payload2)`.

Allow several producers into one incoming channel:

```java
import io.smallrye.reactive.messaging.annotations.Merge;

@Incoming("merged")
@Merge
void consume(String payload) {
    Log.infof("merged: %s", payload);
}
```

`@Merge` defaults to `Merge.Mode.MERGE`. The other modes are `ONE` (use only the first source) and `CONCAT` (run the sources one after another).

## Stream processing signatures

Operate on the whole stream when per-message methods are too limiting:

```java
@Incoming("source")
@Outgoing("sink")
Multi<String> process(Multi<String> input) {
    return input.map(String::toUpperCase);
}
```

## Execution control

Quarkus picks the execution model from the method signature. Override it with annotations:

```java
import io.smallrye.common.annotation.NonBlocking;
import io.smallrye.common.annotation.RunOnVirtualThread;
import io.smallrye.reactive.messaging.annotations.Blocking;
import io.smallrye.mutiny.Uni;

@Incoming("jobs")
@Blocking
void runBlocking(Job job) {
    Log.infof("running %s", job); // replace with a blocking JDBC or SDK call
}

@Incoming("events")
@NonBlocking
Uni<Void> runAsync(Event event) {
    return Uni.createFrom().voidItem();
}

@Incoming("imports")
@RunOnVirtualThread
void importBatch(Batch batch) {
    client.importBatch(batch); // blocking call on a virtual thread
}
```

- `@Blocking` runs on the default worker pool and keeps message order (`ordered = true` is the default). `@Blocking(ordered = false)` runs executions concurrently.
- `@Blocking("pool-name")` selects a named worker pool.
- `@RunOnVirtualThread` requires Java 21 or later. Quarkus creates a virtual thread per message and does not preserve order.
- `@Transactional` implies blocking execution.

## Pausable channels

Pause and resume an incoming channel at runtime. Enable it first with `pausable=true` (see [configuration.md](./configuration.md)):

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import io.smallrye.reactive.messaging.ChannelRegistry;

@ApplicationScoped
class ChannelController {
    @Inject
    ChannelRegistry registry;

    void pause() {
        registry.getPausable("orders").pause();
    }

    void resume() {
        registry.getPausable("orders").resume();
    }
}
```

`PausableChannel` also offers `isPaused()`.

## Broker connector quick reference

| Connector | Destination attribute | Default `failure-strategy` | Inbound metadata | Outbound metadata |
|-----------|-----------------------|----------------------------|------------------|-------------------|
| `smallrye-amqp` | `address` (channel name if unset) | `fail` | `IncomingAmqpMetadata` | `OutgoingAmqpMetadata` |
| `smallrye-rabbitmq` | incoming `queue.name`, outgoing `exchange.name` (channel name if unset) | `reject` | `IncomingRabbitMQMetadata` | `OutgoingRabbitMQMetadata` |
| `smallrye-pulsar` | `topic` (channel name if unset) | `nack` | `PulsarIncomingMessageMetadata` | `PulsarOutgoingMessageMetadata` |

Attach outbound metadata to a message with `Message.addMetadata(...)`:

```java
import io.smallrye.reactive.messaging.rabbitmq.OutgoingRabbitMQMetadata;
import org.eclipse.microprofile.reactive.messaging.Message;

@Incoming("orders-in")
@Outgoing("orders-rabbit")
Message<String> route(Message<String> incoming) {
    OutgoingRabbitMQMetadata metadata = OutgoingRabbitMQMetadata.builder()
            .withRoutingKey("urgent")
            .withHeader("source", "orders")
            .build();
    return incoming.addMetadata(metadata);
}
```

Acknowledgement: a message is acknowledged to the broker after successful processing, and nacked on failure. A nack applies the channel's `failure-strategy` (see [configuration.md](./configuration.md)). Outgoing acknowledgement depends on the connector: Pulsar waits for the broker write (`waitForWriteCompletion`, default `true`), and an AMQP outgoing message is acknowledged when the broker acknowledges it. `auto-acknowledgement` is an incoming-only AMQP attribute (default `false`) and has no effect on outgoing channels.

## See Also

- [../messaging-kafka/README.md](../messaging-kafka/README.md) - Kafka connector, serializers, and Kafka Streams
- [../cdi-events/README.md](../cdi-events/README.md) - in-process CDI events
- [../concurrency/README.md](../concurrency/README.md) - live events that do not come from a channel
