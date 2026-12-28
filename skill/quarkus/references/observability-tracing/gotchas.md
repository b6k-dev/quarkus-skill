# Quarkus Observability Tracing Gotchas

Common tracing pitfalls, symptoms, and fixes.

## Export and collector issues

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Spans never reach the backend | Collector endpoint, protocol, or port does not match Quarkus defaults | Verify `quarkus.otel.exporter.otlp.endpoint`, and use `4317` for `grpc` or `4318` for `http/protobuf` |
| No telemetry leaves the app even though requests are traced | OTLP exporter disabled with `quarkus.otel.exporter.otlp.enabled=false` or traces exporter set to `none` | Re-enable OTLP export or use an appropriate traces exporter (build time) |
| Short-lived jobs lose final spans | The final flush of spans waits only a quarter of `quarkus.otel.experimental.shutdown-wait-time`, so 500 ms with the default of `2S`. A killed process does not flush at all | Raise `shutdown-wait-time` and let the application shut down normally, or use `quarkus.otel.simple=true` (build time) |
| Tests read no spans right after a request | The server span ends after the response is sent, so the read can run first | Poll the exporter until the span appears (see [patterns.md](./patterns.md)). `quarkus.otel.simple=true` only exports each span when it ends |
| `quarkus.otel.simple=true` has no effect and spans arrive late | Another `SpanProcessor` bean exists, for example `EndUserSpanProcessor` with `quarkus.otel.traces.eusp.enabled=true` | Wait for spans in tests, or remove the other `SpanProcessor` bean |

## Span shape and sampling

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| HTTP requests show duplicate nested spans | `@WithSpan` was added to a JAX-RS method that is already auto-instrumented | Remove `@WithSpan` from the endpoint and keep manual spans in CDI service methods |
| `/q` endpoints are missing from traces | Non-application URIs are suppressed by default | Set `quarkus.otel.traces.suppress-non-application-uris=false` when you need diagnostics for `/q` |
| Specific paths still generate spans after suppression config | `quarkus.http.root-path` was not included in the configured URI patterns | Configure suppressed URIs using the final served path |
| Suppressing `ping` does not suppress `/hello/ping` | Entries match the full path only | List the full path, for example `/hello/ping` |
| `/internal/*` still traces `/internal` | A trailing `/*` matches subpaths only | Add `/internal` as its own entry |
| Manual child spans of a request disappear after suppression | The request span is suppressed, so its children are not sampled either | Do not suppress an endpoint whose child spans you need; reduce volume with the sampler ratio instead |
| Sampler type change is ignored | `quarkus.otel.traces.sampler` is build time | Rebuild after changing it. A restart of the packaged application is not enough. `sampler.arg` and the URI lists apply at runtime |
| Spans of one kind are missing, for example all HTTP server spans | The matching `quarkus.otel.instrument.*` property is `false`. `vertx-http` controls the HTTP server spans, not `rest` | Set it to `true` again. `grpc`, `messaging`, and `rest` are build time and need a rebuild. The `vertx-*` properties apply at runtime |

## Propagation and instrumentation

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Downstream service starts a new trace instead of joining the caller trace | Headers or message metadata are not propagated | Use built-in Quarkus client/messaging instrumentation or inject/extract context manually with propagators |
| Startup fails with `Unrecognized value for otel.propagators: b3` | The library of the propagator is missing | Add `io.opentelemetry:opentelemetry-extension-trace-propagators` (b3, b3multi, jaeger, ottrace) or `io.opentelemetry.contrib:opentelemetry-aws-xray-propagator` (xray, not BOM-managed: declare a version), then rebuild |
| JDBC calls are not visible in traces | Datasource telemetry wrapper is off by default | Set `quarkus.datasource.jdbc.telemetry=true` (build time) for the default datasource, or `quarkus.datasource."<name>".jdbc.telemetry=true` for a named one |

## Migration from OpenTracing

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Build fails with unsatisfied dependency for `io.opentracing.Tracer` | Project now uses `quarkus-opentelemetry` but code still injects the legacy tracer | Replace injection with OpenTelemetry APIs or create a temporary shim tracer from `OpenTelemetry` |
| Error status is missing on spans after migration | `setTag("error", true)` has no OpenTelemetry meaning | Use `span.setStatus(StatusCode.ERROR)` and `span.recordException(e)` |

## Security-related enrichment

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| End-user attributes never appear on spans | `quarkus.otel.traces.eusp.enabled` is off (build time), `quarkus-security` is missing, or authentication has not completed before the span is created | Enable the feature, add `quarkus-security`, and create spans after authentication; enable proactive authentication with `quarkus.http.auth.proactive=true`. Not supported with a custom Jakarta REST `SecurityContext` |
| Security events are not visible in traces | Security event export is disabled | Set `quarkus.otel.security-events.enabled=true` (build time) |
