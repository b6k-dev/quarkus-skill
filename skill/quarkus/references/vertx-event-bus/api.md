# Quarkus Vert.x Event Bus API Reference

Use this file for event-bus APIs and compact, copy-ready examples.

## Extension

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-vertx</artifactId>
</dependency>
```

## Declarative consumers with `@ConsumeEvent`

```java
import io.quarkus.vertx.ConsumeEvent;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
class GreetingService {
    @ConsumeEvent("greeting")
    String greet(String name) {
        return "Hello " + name;
    }
}
```

Without a value, the address is the fully qualified class name of the bean. Nested classes use the binary name, for example `org.acme.Outer$GreetingService`.

## Inject and use the `EventBus`

```java
import io.smallrye.mutiny.Uni;
import io.vertx.mutiny.core.eventbus.EventBus;
import io.vertx.mutiny.core.eventbus.Message;
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.PathParam;
import jakarta.ws.rs.Produces;
import jakarta.ws.rs.core.MediaType;

@Path("/bus")
public class GreetingResource {
    @Inject
    EventBus bus;

    @GET
    @Path("/{name}")
    @Produces(MediaType.TEXT_PLAIN)
    public Uni<String> greet(@PathParam("name") String name) {
        return bus.<String>request("greeting", name)
                .onItem().transform(Message::body);
    }
}
```

Core sending styles:

```java
import io.smallrye.mutiny.Uni;
import io.vertx.mutiny.core.eventbus.EventBus;
import io.vertx.mutiny.core.eventbus.Message;

void sendStyles(EventBus bus, Job job, Notice notice) {
    bus.send("jobs", job);
    bus.publish("notifications", notice);
    Uni<Message<String>> reply = bus.<String>request("greeting", "quarkus");
}
```

- `send` -> one consumer receives the message. Several consumers on one address share messages round robin.
- `publish` -> every consumer on the address receives the message. Order between consumers is not defined.
- `request` -> one consumer replies. Use `requestAndAwait` to block, or `requestAndForget` to send without a reply.
- `request` with no consumer on the address fails at once with `ReplyException` of type `NO_HANDLERS`. It does not wait for a timeout.

`request` waits 30 seconds for a reply. Set another timeout with `DeliveryOptions`:

```java
import io.smallrye.mutiny.Uni;
import io.vertx.core.eventbus.DeliveryOptions;
import io.vertx.mutiny.core.eventbus.EventBus;
import io.vertx.mutiny.core.eventbus.Message;

Uni<Message<String>> reply(EventBus bus, String name) {
    return bus.<String>request("greeting", name, new DeliveryOptions().setSendTimeout(2000));
}
```

## Consume the full message

Use Vert.x `Message<T>` when you need headers, address, or manual reply access:

```java
import io.quarkus.vertx.ConsumeEvent;
import io.vertx.mutiny.core.eventbus.Message;

@ConsumeEvent("jobs")
void consume(Message<Job> message) {
    Job job = message.body();
}
```

## Async and blocking consumers

Async handlers can return `Uni<T>` or `CompletionStage<T>`. They run on the event loop:

```java
import io.quarkus.vertx.ConsumeEvent;
import io.smallrye.mutiny.Uni;

@ConsumeEvent("greeting")
Uni<String> greetAsync(String name) {
    return Uni.createFrom().item(() -> name.toUpperCase());
}
```

Blocking handlers run on a worker thread. Use `@Blocking` (from `io.smallrye.common.annotation`):

```java
import io.quarkus.vertx.ConsumeEvent;
import io.smallrye.common.annotation.Blocking;

@ConsumeEvent("reports")
@Blocking
void generateReport(String id) {
}
```

Equivalent annotation attribute. Either one makes the consumer blocking, so set only one:

```java
@ConsumeEvent(value = "reports", blocking = true)
void generateReport(String id) {
}
```

## Virtual-thread consumers

```java
import io.quarkus.vertx.ConsumeEvent;
import io.smallrye.common.annotation.RunOnVirtualThread;

@ConsumeEvent("imports")
@RunOnVirtualThread
void importBatch(String payload) {
}
```

Use a `void` or plain return type for simple blocking code. The annotation also works with a `Uni` return type: the method body and the `Uni` items run on a virtual thread, and the reply goes out when the `Uni` completes.

## Consumer failures

- A consumer that throws during `request` makes the caller receive `io.vertx.core.eventbus.ReplyException`. Its `failureCode()` equals `ConsumeEvent.FAILURE_CODE`, and its message holds the exception text.
- A consumer that throws during `publish` or `send` returns nothing to the sender. The exception goes to the Vert.x exception handler, which logs it at ERROR as `Uncaught exception received by Vert.x`.

## Config-driven addresses

```java
import io.quarkus.vertx.ConsumeEvent;

@ConsumeEvent("${app.events.greeting-address:greeting}")
String greet(String name) {
    return name.toUpperCase();
}
```

A placeholder without a default fails startup. Give it a default or set the property.

## Codecs

Inside one application you rarely need a codec:

- Primitive wrappers, `String`, `Void`, `JsonObject`, `JsonArray`, and `Buffer` work everywhere.
- A concrete class, such as a record, that is the parameter or return type of a `@ConsumeEvent` method gets a local codec at build time. It passes the same object, not a copy, so keep the payload immutable.

A consumer with `local = false`, which receives messages from other cluster nodes, needs an explicit codec for such a class. Otherwise the build fails:

```java
import io.quarkus.vertx.ConsumeEvent;
import io.vertx.core.buffer.Buffer;
import io.vertx.core.eventbus.MessageCodec;
import jakarta.enterprise.context.ApplicationScoped;
import java.nio.charset.StandardCharsets;

record PersonName(String value) {
}

public class PersonNameCodec implements MessageCodec<PersonName, PersonName> {
    @Override
    public void encodeToWire(Buffer buffer, PersonName name) {
        byte[] bytes = name.value().getBytes(StandardCharsets.UTF_8);
        buffer.appendInt(bytes.length).appendBytes(bytes);
    }

    @Override
    public PersonName decodeFromWire(int position, Buffer buffer) {
        int length = buffer.getInt(position);
        return new PersonName(buffer.getString(position + 4, position + 4 + length));
    }

    @Override
    public PersonName transform(PersonName name) {
        return name;
    }

    @Override
    public String name() {
        return PersonNameCodec.class.getName();
    }

    @Override
    public byte systemCodecID() {
        return -1;
    }
}

@ApplicationScoped
class ClusterGreeter {
    @ConsumeEvent(value = "greeting", local = false, codec = PersonNameCodec.class)
    String greet(PersonName name) {
        return "Hello " + name.value();
    }
}
```

- `transform` handles local delivery. The `Wire` methods handle messages between nodes.
- Quarkus registers the codec for its type, so senders in the same application call `bus.request("greeting", new PersonName("quarkus"))` without naming it.
- An application that only sends must register it: `bus.registerDefaultCodec(PersonName.class, new PersonNameCodec())` on `io.vertx.core.eventbus.EventBus`.

## See Also

- [../signals/api.md](../signals/api.md) - Typed in-process receivers without string addresses
- [../cdi-events/api.md](../cdi-events/api.md) - Synchronous CDI observers
