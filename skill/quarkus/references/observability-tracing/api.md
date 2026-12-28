# Quarkus Observability Tracing API Reference

Use this file for runtime tracing APIs with short, copy-ready examples.

## Extension entry point

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-opentelemetry</artifactId>
</dependency>
```

Tracing is on by default once the extension is present.

## Automatic server span

```java
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/hello")
public class GreetingResource {
    @GET
    public String hello() {
        return "hello";
    }
}
```

Requests to supported HTTP endpoints are traced automatically; no tracing annotation is required. The server span is named after the method and route, for example `GET /hello`.

## Create a span on a CDI method

```java
import io.opentelemetry.instrumentation.annotations.SpanAttribute;
import io.opentelemetry.instrumentation.annotations.WithSpan;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class CheckoutService {
    @WithSpan("checkout.calculate")
    public void calculate(@SpanAttribute("cart.id") String cartId) {
    }
}
```

Use `@WithSpan` on internal CDI methods, not on already-instrumented JAX-RS endpoints. Inside a request, the span is an INTERNAL child of the request span. A call from another method of the same bean also creates the span.

## Add attributes to the current span

```java
import io.opentelemetry.instrumentation.annotations.AddingSpanAttributes;
import io.opentelemetry.instrumentation.annotations.SpanAttribute;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class TenantContext {
    @AddingSpanAttributes
    public void enrich(@SpanAttribute("tenant.id") String tenantId) {
    }
}
```

This creates no span. The parameters are added to the span that is current when the method runs.

## Inject tracing primitives

```java
import io.opentelemetry.api.OpenTelemetry;
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.Tracer;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class TraceSupport {
    @Inject
    OpenTelemetry openTelemetry;

    @Inject
    Tracer tracer;

    Span current() {
        return Span.current();
    }
}
```

Common CDI injections are `OpenTelemetry`, `Tracer`, `Span`, and `Baggage`.

## Manual child span

```java
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.StatusCode;
import io.opentelemetry.api.trace.Tracer;
import io.opentelemetry.context.Scope;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class PaymentService {
    private final Tracer tracer;

    PaymentService(Tracer tracer) {
        this.tracer = tracer;
    }

    String charge() {
        Span span = tracer.spanBuilder("payment.charge").startSpan();
        try (Scope ignored = span.makeCurrent()) {
            span.setAttribute("payment.provider", "stripe");
            return "ok";
        } catch (RuntimeException e) {
            span.setStatus(StatusCode.ERROR);
            span.recordException(e);
            throw e;
        } finally {
            span.end();
        }
    }
}
```

Always end spans and make the span current around the work being measured. A package-private constructor works with a single constructor.

## Manual propagation with custom carriers

```java
import io.opentelemetry.api.OpenTelemetry;
import io.opentelemetry.context.Context;
import io.opentelemetry.context.propagation.TextMapSetter;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import java.util.HashMap;
import java.util.Map;

@ApplicationScoped
public class HeaderPropagation {
    private static final TextMapSetter<Map<String, String>> SETTER = Map::put;

    @Inject
    OpenTelemetry openTelemetry;

    Map<String, String> headers() {
        Map<String, String> carrier = new HashMap<>();
        openTelemetry.getPropagators().getTextMapPropagator()
                .inject(Context.current(), carrier, SETTER);
        return carrier;
    }
}
```

Use this only when the client or transport does not already propagate trace context. The receiver rebuilds the context with `extract` and a matching getter.

## Mutiny pipeline span

```java
import static io.quarkus.opentelemetry.runtime.tracing.mutiny.MutinyTracingHelper.wrapWithSpan;

import io.opentelemetry.api.trace.Tracer;
import io.opentelemetry.context.Context;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import java.util.Optional;

@ApplicationScoped
public class ReactiveWork {
    @Inject
    Tracer tracer;

    Uni<String> traced() {
        Context context = Context.current();
        return Uni.createFrom().item("hello")
                .chain(item -> wrapWithSpan(tracer, Optional.of(context), "pipeline.step",
                        Uni.createFrom().item(item + " world")));
    }
}
```

Capture `Context.current()` before the pipeline runs. Use `chain` (or `onItem().transformToUni(...)`) to return a `Uni`; `Uni` itself has no `transformToUni` method.

## Messaging propagation

```java
import io.opentelemetry.context.Context;
import io.smallrye.reactive.messaging.TracingMetadata;
import org.eclipse.microprofile.reactive.messaging.Message;
import org.eclipse.microprofile.reactive.messaging.Metadata;

Message<String> outgoing(String payload) {
    return Message.of(payload,
            Metadata.of(TracingMetadata.withCurrent(Context.current())));
}
```

Quarkus Messaging already adds the current context to outgoing messages, so a plain `Emitter.send` inside a span keeps the trace. Set the metadata yourself only to pass a context captured earlier. The consumer span joins the producer's trace ID; `withPrevious` is for the incoming side.

## OpenTracing shim during migration

```java
import io.opentelemetry.api.OpenTelemetry;
import io.opentelemetry.opentracingshim.OpenTracingShim;
import io.opentracing.Tracer;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class LegacyBridge {
    @Inject
    OpenTelemetry openTelemetry;

    Tracer legacyTracer() {
        return OpenTracingShim.createTracerShim(openTelemetry);
    }
}
```

Requires `io.opentelemetry:opentelemetry-opentracing-shim` (see [patterns.md](./patterns.md)). Prefer native OpenTelemetry APIs for new code.
