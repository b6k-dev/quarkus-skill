# Quarkus Signals API Reference

Use this file for signal emission, qualifiers, receiver methods, and the SPI, with compact examples.

## Dependency

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-signals</artifactId>
</dependency>
```

## Emit with an injected `Signal`

```java
import io.quarkus.signals.Signal;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

public record OrderPlaced(String orderId) {
}

@ApplicationScoped
public class Checkout {

    @Inject
    Signal<OrderPlaced> orderPlaced;

    void place(String orderId) {
        orderPlaced.publish(new OrderPlaced(orderId));
    }
}
```

`Signal.create(OrderPlaced.class)` creates an instance without CDI injection. `Signal.create(new TypeLiteral<List<OrderPlaced>>() {})` covers parameterized types.

## Emission modes

```java
import io.smallrye.mutiny.Uni;

orderPlaced.publish(event);                                 // all matching receivers
orderPlaced.send(event);                                    // one matching receiver, round robin
String reply = orderPlaced.request(event, String.class);    // one receiver with a String response
Uni<Void> all = orderPlaced.reactive().publish(event);      // lazy, completes when receivers finish
```

| Call | Receivers | Returns | Receiver failure |
|------|-----------|---------|------------------|
| `publish(s)` | All matching | `void`, may return before blocking receivers finish | Logged at WARN, not thrown |
| `send(s)` | One, round robin | `void` | Logged at WARN, not thrown |
| `request(s, R.class)` | One whose response type matches `R` | The response, or `null` when nothing matches | Thrown on the calling thread. A checked exception arrives wrapped in `CompletionException`, with the checked exception as its cause |
| `reactive().publish(s)`, `reactive().send(s)` | As above | `Uni<Void>`, lazy | In the `Uni`. `publish` always reports a `CompositeException`, also when only one receiver failed |
| `reactive().request(s, R.class)` | One | `Uni<R>`, lazy; `null` item when nothing matches | In the `Uni` |

`Uni` results are lazy: each subscription emits the signal again.

`request(s, R.class)` waits for the receiver without a time limit. Set a limit with the reactive form:

```java
import java.time.Duration;

String reply = orderPlaced.reactive().request(event, String.class)
        .ifNoItem().after(Duration.ofSeconds(1)).recoverWithItem("unknown")
        .await().indefinitely();
```

When nothing matches, the result is still `null`, not `"unknown"`.

## Qualifiers

Define a qualifier with an `AnnotationLiteral` so code can build an instance:

```java
import jakarta.enterprise.util.AnnotationLiteral;
import jakarta.inject.Qualifier;
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Qualifier
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.PARAMETER, ElementType.FIELD, ElementType.METHOD, ElementType.TYPE})
public @interface Urgent {

    final class Literal extends AnnotationLiteral<Urgent> implements Urgent {
        public static final Literal INSTANCE = new Literal();
    }
}
```

How the emitter's qualifiers decide which receivers run:

| Emitter | Qualifiers on the signal | Receivers reached |
|---------|--------------------------|-------------------|
| `@Inject Signal<T>` | `@Default` | Receivers without qualifiers, `@Any` receivers |
| `@Inject @Urgent Signal<T>` | `@Urgent` only | `@Urgent` receivers, `@Any` receivers. Not default receivers |
| `@Inject Signal<T> s`, then `s.select(Urgent.Literal.INSTANCE)` | `@Default` and `@Urgent` | Default receivers, `@Urgent` receivers, `@Any` receivers |
| `Signal.create(T.class)` | None, behaves like `@Default` | Default receivers, `@Any` receivers |
| `Signal.create(T.class, Urgent.Literal.INSTANCE)` | `@Urgent` only | `@Urgent` receivers, `@Any` receivers |

`select` keeps the qualifiers of the injection point. Use an injection point with `@Urgent` or `Signal.create` with explicit qualifiers when default receivers must not run.

## Receiver methods

```java
import io.quarkus.signals.Receives;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Any;

@ApplicationScoped
public class OrderHandlers {

    void audit(@Receives OrderPlaced order) {
    }

    void escalate(@Receives @Urgent OrderPlaced order) {
    }

    void everything(@Receives @Any OrderPlaced order) {
    }

    String confirm(@Receives OrderPlaced order) {
        return "confirmed-" + order.orderId();
    }
}
```

- A receiver method is a non-private, non-static method on a bean with exactly one `@Receives` parameter. That parameter's type is the signal type.
- Other parameters are injected as beans, as with observer methods.
- A class with receiver methods receives `@Singleton` when it has no other scope.
- A receiver without qualifiers matches only signals that carry `@Default`.
- Only receivers with a non-void return type answer `request()`. A receiver's return type must be assignable to the requested type, or the receiver is skipped.
- `Uni<T>` and `CompletionStage<T>` return values are unwrapped into the response.

### Execution model

Resolved in this order: method annotation, class annotation, return type.

| Annotation (`io.smallrye.common.annotation`) | Model | Thread |
|-----------------------------------------------|-------|--------|
| `@RunOnVirtualThread` | `VIRTUAL_THREAD` | Virtual thread |
| `@Blocking` | `BLOCKING` | Worker thread |
| `@NonBlocking` | `NON_BLOCKING` | Event loop |
| None, return type is `Uni` or `CompletionStage` | `NON_BLOCKING` | Event loop |
| None, any other return type including `void` | `BLOCKING` | Worker thread |

Each receiver invocation gets its own CDI request context. With Vert.x present, it also runs on its own duplicated context, so context-local data is not shared between invocations.

### Metadata and `SignalContext`

```java
import io.quarkus.signals.SignalContext;
import io.quarkus.signals.Receives;

void trace(@Receives SignalContext<OrderPlaced> ctx) {
    String traceId = (String) ctx.metadata().get("traceId");
    SignalContext.EmissionType type = ctx.emissionType();
}
```

Attach metadata to one emission. The call returns a new `Signal` and leaves the original unchanged. Values must not be null.

```java
orderPlaced.withMetadata("traceId", "t-1").publish(new OrderPlaced("o-1"));
```

`withReplacedMetadata(Map)` replaces the whole map.

## Runtime receivers

```java
import io.quarkus.signals.Receivers;
import io.quarkus.signals.Receivers.Registration;
import io.smallrye.mutiny.Uni;
import jakarta.inject.Inject;

@Inject
Receivers receivers;

Registration audit = receivers.newReceiver(OrderPlaced.class)
        .setQualifiers(Urgent.Literal.INSTANCE)
        .notify(ctx -> handle(ctx.signal()));

Registration lookup = receivers.newReceiver(OrderPlaced.class)
        .setExecutionModel(Receivers.ExecutionModel.NON_BLOCKING)
        .notify(String.class, ctx -> Uni.createFrom().item("ok-" + ctx.signal().orderId()));

audit.unregister();
```

- A `Consumer` callback (`notify(ctx -> ...)`) returns `Registration`. A `Function` callback needs the response class first: `notify(String.class, ctx -> Uni)`.
- Runtime receivers default to `BLOCKING`. Set `NON_BLOCKING` for `Uni` callbacks that should stay on the event loop.
- `setQualifiers` replaces the receiver's qualifiers. The `audit` receiver above gets only `@Urgent` signals, not default ones.
- `Receivers.ExecutionModel` is nested. Its values are `BLOCKING`, `VIRTUAL_THREAD`, and `NON_BLOCKING`.

## SPI: metadata enricher

```java
import io.quarkus.signals.spi.SignalMetadataEnricher;
import io.smallrye.common.annotation.Identifier;
import jakarta.inject.Singleton;
import java.util.UUID;

@Identifier("correlation-id")
@Singleton
public class CorrelationIdEnricher implements SignalMetadataEnricher {

    @Override
    public void enrich(SignalMetadataEnricher.EnrichmentContext context) {
        context.putMetadata("correlationId", UUID.randomUUID().toString());
    }
}
```

- Runs once per emission, synchronously on the emitting thread, before any receiver.
- `putMetadata` throws `IllegalArgumentException` when the key already exists, including a key set by the emitter.

## SPI: receiver interceptor

```java
import io.quarkus.signals.spi.ReceiverInterceptor;
import io.smallrye.common.annotation.Identifier;
import io.smallrye.mutiny.Uni;
import jakarta.inject.Singleton;
import org.jboss.logging.Logger;

@Identifier("failure-log")
@Singleton
public class FailureLogInterceptor implements ReceiverInterceptor {

    private static final Logger LOG = Logger.getLogger(FailureLogInterceptor.class);

    @Override
    public Uni<Object> intercept(ReceiverInterceptor.InterceptionContext context) {
        return context.proceed()
                .onFailure().invoke(e -> LOG.warnf(e, "Receiver failed for %s", context.signalContext().signalType()));
    }
}
```

- Called once per matching receiver for `publish`. It must call `proceed()` to reach the receiver, and it may transform the result or skip the receiver.
- Order SPI components with `@RelativeOrder(before = "other-id")` or `after`, referencing `@Identifier` values. Cycles fail the build.

## See Also

- [../cdi-events/api.md](../cdi-events/api.md) - Synchronous CDI events and transaction phases
- [../vertx-event-bus/api.md](../vertx-event-bus/api.md) - Address-based request-reply and publish
