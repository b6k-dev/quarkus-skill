# Quarkus Observability Tracing Configuration Reference

Use this file for high-value tracing, OTLP export, propagation, and instrumentation settings.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.otel.enabled` | `true` | You need to disable the OpenTelemetry extension at build time (build time) |
| `quarkus.otel.traces.enabled` | `true` | Tracing should be disabled while keeping the extension present (build time) |
| `quarkus.otel.exporter.otlp.enabled` | `true` | Context propagation should remain but OTLP export must be turned off (build time) |
| `quarkus.otel.traces.exporter` | `cdi` | Span export should be turned off with `none`. The default `cdi` uses the OTLP exporter, or a `SpanExporter` bean of the application if there is one (build time) |
| `quarkus.otel.exporter.otlp.endpoint` | `http://localhost:4317/` | All telemetry should go to one collector endpoint |
| `quarkus.otel.exporter.otlp.traces.endpoint` | `http://localhost:4317/` | Traces should go to a dedicated collector endpoint |
| `quarkus.otel.exporter.otlp.protocol` | `grpc` | Collector requires `http/protobuf` instead of gRPC. Change the endpoint port to `4318` too |
| `quarkus.otel.exporter.otlp.headers` | - | OTLP requests need auth or tenant headers |
| `quarkus.otel.exporter.otlp.compression` | - | Export payload size should be reduced (`gzip`) |
| `quarkus.otel.exporter.otlp.timeout` | `10s` | Slow collectors need a larger export timeout |
| `quarkus.otel.simple` | `false` | Serverless or short-lived processes should export spans immediately (build time). Ignored when the application has another `SpanProcessor` bean, for example with `quarkus.otel.traces.eusp.enabled=true` |
| `quarkus.otel.traces.sampler` | `parentbased_always_on` | Trace volume should be reduced or disabled (build time) |
| `quarkus.otel.traces.sampler.arg` | `1.0d` | Ratio-based sampler needs a ratio from `0.0` to `1.0` |
| `quarkus.otel.propagators` | `tracecontext,baggage` | You must interoperate with B3, Jaeger, or another propagation format (build time) |
| `quarkus.otel.traces.suppress-non-application-uris` | `true` | You need `/q` endpoints traced for diagnostics |
| `quarkus.otel.traces.suppress-application-uris` | - | Specific application paths should not generate spans |
| `quarkus.otel.traces.include-static-resources` | `false` | Static resource requests should be traced |
| `quarkus.otel.instrument.vertx-http` | `true` | HTTP server spans should be toggled |
| `quarkus.otel.instrument.rest` | `true` | `code.function.name` and recorded exceptions should be left out of HTTP server spans (build time). The spans themselves stay |
| `quarkus.otel.instrument.resteasy-client` | `true` | RESTEasy Classic client tracing should be toggled (build time) |
| `quarkus.otel.instrument.grpc` | `true` | gRPC tracing should be toggled (build time) |
| `quarkus.otel.instrument.messaging` | `true` | Messaging tracing should be toggled (build time) |
| `quarkus.datasource.jdbc.telemetry` | `false` | JDBC spans should be emitted for the default datasource (build time) |
| `quarkus.otel.traces.eusp.enabled` | `false` | End-user identity attributes should be added to spans (build time). Needs `quarkus-security`; adds `enduser.id` and `enduser.role` |
| `quarkus.otel.security-events.enabled` | `false` | Quarkus security events should be emitted as span events (build time) |
| `quarkus.otel.sdk.disabled` | `false` | The OpenTelemetry SDK should be switched off at runtime without a rebuild |
| `quarkus.application.name` | artifact id | Service name should be stable across deployments |
| `quarkus.otel.resource.attributes` | - | Resource metadata like environment or namespace should be attached |

## Baseline OTLP setup

```properties
quarkus.application.name=checkout
quarkus.otel.exporter.otlp.headers=authorization=Bearer ${OTLP_TOKEN}
```

The endpoint is the default `http://localhost:4317/`. Set it only when the collector runs elsewhere.

## Switch to OTLP HTTP/protobuf

```properties
quarkus.otel.exporter.otlp.protocol=http/protobuf
quarkus.otel.exporter.otlp.endpoint=http://localhost:4318
```

If you change protocol, also change the port from `4317` to `4318`.

## Reduce trace volume

```properties
# build time
quarkus.otel.traces.sampler=traceidratio
# runtime
quarkus.otel.traces.sampler.arg=0.1
quarkus.otel.traces.suppress-application-uris=/health,/internal/*
```

Entries are full paths. `/internal/*` suppresses the subpaths of `/internal`, not `/internal` itself. See [gotchas.md](./gotchas.md).

## Propagation compatibility

```properties
quarkus.otel.propagators=tracecontext,baggage,b3
```

Extra propagators need a dependency: `io.opentelemetry:opentelemetry-extension-trace-propagators` for `b3`, `b3multi`, `jaeger`, and `ottrace`; `io.opentelemetry.contrib:opentelemetry-aws-xray-propagator` for `xray`, which is not managed by the Quarkus BOM, so declare its version. Without the library, the application does not start.

## Trace correlation in logs

```properties
quarkus.log.console.format=%d{HH:mm:ss} %-5p traceId=%X{traceId}, parentId=%X{parentId}, spanId=%X{spanId}, sampled=%X{sampled} [%c{2.}] (%t) %s%e%n
quarkus.http.access-log.pattern="...traceId=%{X,traceId} spanId=%{X,spanId}"
```
