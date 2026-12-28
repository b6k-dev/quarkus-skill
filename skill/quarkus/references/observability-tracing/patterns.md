# Quarkus Observability Tracing Usage Patterns

Use these patterns for repeatable tracing setup, propagation, and migration workflows.

## Pattern: Bootstrap OTLP tracing in a service

When to use:

- You are enabling Quarkus-native tracing for a service.

Command:

```bash
quarkus create app com.acme:checkout --extension='rest,opentelemetry' --no-code
```

Configuration:

```properties
quarkus.application.name=checkout
```

Quarkus REST endpoints are traced automatically once the extension is present.

## Pattern: Add a business child span inside an already traced request

When to use:

- Automatic HTTP or messaging spans exist, but one internal step needs its own timing and attributes.

Steps:

1. Move the step into a public method of a CDI bean.
2. Annotate the method with `@WithSpan("<name>")` and the relevant parameters with `@SpanAttribute`. See [api.md](./api.md) for the example.
3. Do not put `@WithSpan` on the JAX-RS resource method; it is already traced.

## Pattern: Control trace volume without removing instrumentation

When to use:

- Production traffic is too noisy or too expensive to export in full.

Configuration:

```properties
# build time
quarkus.otel.traces.sampler=traceidratio
# runtime
quarkus.otel.traces.sampler.arg=0.2
quarkus.otel.traces.suppress-application-uris=/internal/*,/status
```

Use the sampler ratio for global volume control and URI suppression for known low-value endpoints. The sampler type needs a rebuild; the ratio and the URI list do not.

## Pattern: Propagate traces across custom or brokered boundaries

When to use:

- Work continues in another service, message, or client library that does not propagate trace headers automatically.

Steps:

1. For Quarkus Messaging, outgoing messages carry the current context already. Attach `TracingMetadata.withCurrent(...)` only for a context captured earlier. See [api.md](./api.md).
2. For HTTP or other transports, inject the context into the headers with the `TextMapPropagator`, then `extract` it on the receiving side. See [api.md](./api.md).
3. Check that the receiver's spans share the trace ID of the sender.

## Pattern: Assert spans in tests

When to use:

- A test must check that a request or a service method produces the expected spans.

Dependency (test scope, version managed by the Quarkus BOM):

```xml
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-sdk-testing</artifactId>
    <scope>test</scope>
</dependency>
```

Producer in test sources, so the application exports into memory:

```java
import io.opentelemetry.sdk.testing.exporter.InMemorySpanExporter;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Produces;
import jakarta.inject.Singleton;

@ApplicationScoped
public class ExporterProducer {
    @Produces
    @Singleton
    InMemorySpanExporter inMemorySpanExporter() {
        return InMemorySpanExporter.create();
    }
}
```

Test:

```java
import static io.restassured.RestAssured.given;
import static org.junit.jupiter.api.Assertions.assertTrue;

import io.opentelemetry.sdk.testing.exporter.InMemorySpanExporter;
import io.opentelemetry.sdk.trace.data.SpanData;
import io.quarkus.test.junit.QuarkusTest;
import jakarta.inject.Inject;
import java.util.List;
import org.junit.jupiter.api.Test;

@QuarkusTest
class HelloTracingTest {

    @Inject
    InMemorySpanExporter exporter;

    @Test
    void serverSpanIsExported() throws InterruptedException {
        String path = "/hello";
        String spanName = "GET /hello";

        exporter.reset();
        given().when().get(path).then().statusCode(200);

        List<String> names = awaitSpanNames(spanName);

        assertTrue(
                names.contains(spanName),
                "server span missing: " + names);
    }

    private List<String> awaitSpanNames(String spanName) throws InterruptedException {
        List<String> names = List.of();
        for (int attempt = 0; attempt < 100; attempt++) {
            names = exporter.getFinishedSpanItems().stream()
                    .map(SpanData::getName)
                    .toList();
            if (names.contains(spanName)) {
                break;
            }
            Thread.sleep(50);
        }
        return names;
    }
}
```

The test also needs `io.quarkus:quarkus-junit` and `io.rest-assured:rest-assured` in test scope. Set `quarkus.otel.simple=true` in test configuration. The server span ends after the response is sent, so the test polls the exporter until the span appears.

## Pattern: Migrate from OpenTracing in one pass

When to use:

- The app uses the legacy OpenTracing extension or properties and you want the default OpenTelemetry model.

Steps:

1. Remove `quarkus-smallrye-opentracing` and add `quarkus-opentelemetry`. The legacy artifact is not managed by the Quarkus BOM, so it has no version unless you pin one.
2. Remove the `quarkus.jaeger.*` properties.
3. Migrate common settings: `service-name` -> `quarkus.application.name`, `endpoint` -> `quarkus.otel.exporter.otlp.traces.endpoint` (OTLP port `4317` for gRPC or `4318` for `http/protobuf`, not the Jaeger port), sampler settings -> `quarkus.otel.traces.sampler*`, propagation -> `quarkus.otel.propagators`.
4. Replace `io.opentracing.Tracer` with `io.opentelemetry.api.trace.Tracer` and `@Traced` with `@WithSpan`, only on non-automatic spans.
5. Replace `setTag("error", true)` with `setStatus(StatusCode.ERROR)` and `recordException(e)`.

If the codebase has many manual instrumentation points, use the shim pattern below while you convert call sites.

## Pattern: Keep legacy OpenTracing code working during staged migration

When to use:

- Manual instrumentation is widespread and cannot be rewritten in one change.

Steps:

1. Add the shim next to `quarkus-opentelemetry`. Its version is managed by the Quarkus BOM:

   ```xml
   <dependency>
       <groupId>io.opentelemetry</groupId>
       <artifactId>opentelemetry-opentracing-shim</artifactId>
   </dependency>
   ```

2. Create the bridge tracer from the injected `OpenTelemetry`, as shown in [api.md](./api.md).
3. Convert call sites to the OpenTelemetry API one by one, then remove the shim.

## See Also

- [../observability-logging/README.md](../observability-logging/README.md) - Log lines with `traceId` and `spanId`
