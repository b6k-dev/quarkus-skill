# Quarkus Observability Metrics Configuration Reference

Use this file for high-value Micrometer, export, management, and bridge-related configuration keys.

## Rules that matter first

- Default to Micrometer properties first; reach for direct OpenTelemetry metrics properties only when you intentionally use OpenTelemetry-native metrics.
- Binder switches, registry and export toggles, export paths, and `quarkus.management.enabled` are build time. Rebuild packaged applications after changing them. The HTTP match, ignore, suppress, and cap keys are runtime.
- Metrics endpoints are relative to the non-application root by default; use an absolute path when you need an exact public URL.
- The Micrometer-to-OpenTelemetry bridge makes OpenTelemetry exporter properties relevant even though the application still uses Micrometer APIs.

## Core Micrometer activation and binder control

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.micrometer.enabled` | `true` | Micrometer metrics must be disabled entirely (build time) |
| `quarkus.micrometer.registry-enabled-default` | `true` | Discovered registries should not auto-activate by default (build time) |
| `quarkus.micrometer.binder-enabled-default` | `true` | Automatic binders should be off unless each is enabled explicitly. Set `false`, then enable binders one by one (build time) |
| `quarkus.micrometer.binder.enable-all` | `false` | You need to enable every binder regardless of its switch (build time) |
| `quarkus.micrometer.binder.http-server.enabled` | - | Inbound HTTP metrics should be explicitly enabled or disabled (build time) |
| `quarkus.micrometer.binder.http-client.enabled` | - | Outbound HTTP client metrics should be explicitly enabled or disabled (build time) |
| `quarkus.micrometer.binder.jvm` | - | JVM metrics should be explicitly enabled or disabled (build time) |
| `quarkus.micrometer.binder.system` | - | System metrics should be explicitly enabled or disabled (build time) |
| `quarkus.micrometer.binder.vertx.enabled` | - | Vert.x metrics should be explicitly enabled or disabled (build time) |
| `quarkus.micrometer.binder.netty.enabled` | - | Netty allocator metrics should be explicitly enabled or disabled (build time) |
| `quarkus.micrometer.binder.messaging.enabled` | - | Reactive Messaging metrics should be explicitly enabled or disabled (build time) |
| `quarkus.micrometer.binder.virtual-threads.enabled` | - | Virtual thread metrics should be explicitly enabled or disabled. On by default on Java 21+ (build time) |

An unset binder switch is on when `quarkus.micrometer.binder-enabled-default` is `true` (its default) and the technology is present. HTTP server metrics also need an HTTP server extension, and Vert.x metrics need the Vert.x metrics options on the classpath. Setting the switch explicitly overrides both.

## Export endpoints and management placement

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.management.enabled` | `false` | Metrics should move to a separate management interface (build time) |
| `quarkus.micrometer.export.prometheus.enabled` | - | Prometheus export should be explicitly enabled or disabled (build time). Unset means on when the Prometheus registry is on the classpath and `registry-enabled-default` is `true` |
| `quarkus.micrometer.export.prometheus.path` | `metrics` | The Prometheus endpoint should move from `/q/metrics` or use an absolute path (build time) |
| `quarkus.micrometer.export.prometheus.default-registry` | `true` | You need to provide your own Prometheus registry instead of the default one (build time) |
| `quarkus.micrometer.export.json.enabled` | `false` | JSON metrics output is needed for debugging or integration (build time) |
| `quarkus.micrometer.export.json.path` | `metrics` | JSON metrics should live at a custom path (build time) |
| `quarkus.micrometer.export.prometheus."configuration-property-name"` | - | Backend-specific Prometheus registry settings must be passed through |

When management is enabled and paths stay relative, they resolve under the management root instead of the main app interface.

## HTTP label and cardinality control

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.micrometer.binder.http-server.match-patterns` | - | Path parameters need a stable custom `uri` tag template. Without it, the server still templates `/item/123` to `/item/{id}` where it can |
| `quarkus.micrometer.binder.http-server.ignore-patterns` | - | Specific inbound paths should not produce metrics |
| `quarkus.micrometer.binder.http-server.suppress-non-application-uris` | `true` | `/q` endpoints should be included or excluded intentionally |
| `quarkus.micrometer.binder.http-server.suppress4xx-errors` | `false` | Unmatched client-side errors are causing URI cardinality noise |
| `quarkus.micrometer.binder.http-server.max-uri-tags` | `100` | The application needs a tighter or looser cap on unique inbound URI tags |
| `quarkus.micrometer.binder.http-client.match-patterns` | - | Client request URIs need stable custom label templates |
| `quarkus.micrometer.binder.http-client.ignore-patterns` | - | Specific outbound calls should not produce metrics |
| `quarkus.micrometer.binder.http-client.suppress4xx-errors` | `false` | Unmatched client-side outbound errors are causing URI tag growth |
| `quarkus.micrometer.binder.http-client.max-uri-tags` | `100` | The application needs a tighter or looser cap on unique outbound URI tags |
| `quarkus.micrometer.binder.http.additional-methods` | - | Custom HTTP methods such as `PROPFIND` show as `UNKNOWN` and must be listed, up to 32 methods (build time) |

Avoid deprecated Vert.x HTTP binder path controls; prefer the `http-server.*` properties.

## Micrometer to OpenTelemetry bridge and direct OTel metrics

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.otel.metrics.enabled` | `false` | Direct OpenTelemetry metrics must be enabled. The bridge turns it on unless you set `false` (build time) |
| `quarkus.otel.metrics.exporter` | `cdi` | Metrics exporter selection must be changed (build time) |
| `quarkus.otel.metric.export.interval` | `60S` | Export cadence should be shorter for debugging or faster feedback |
| `quarkus.otel.exporter.otlp.endpoint` | `http://localhost:4317/` | All OTLP signals should share one endpoint |
| `quarkus.otel.exporter.otlp.metrics.endpoint` | `http://localhost:4317/` | Metrics should go to a metrics-specific OTLP endpoint |
| `quarkus.otel.exporter.otlp.headers` | - | Shared OTLP auth or custom headers are required |
| `quarkus.otel.exporter.otlp.metrics.headers` | - | Metrics-only OTLP headers are required |
| `quarkus.otel.exporter.otlp.protocol` | `grpc` | OTLP transport must switch to `http/protobuf` or be made explicit |
| `quarkus.otel.instrument.jvm-metrics` | `true` | Direct OpenTelemetry JVM auto-metrics should be disabled to avoid overlap. The bridge already defaults this to `false` |
| `quarkus.otel.instrument.http-server-metrics` | `true` | Direct OpenTelemetry HTTP server auto-metrics should be disabled to avoid overlap. The bridge already defaults this to `false` |

For the Micrometer-to-OpenTelemetry bridge, Micrometer remains the API surface while OpenTelemetry exporter properties control delivery.

## See Also

- [Patterns](./patterns.md) - repeatable metrics configuration workflows.
