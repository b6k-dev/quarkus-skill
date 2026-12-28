# Quarkus Observability Logging Settings Reference

Use this file for high-value Quarkus logging properties, especially level control, handlers, structured output, and OTel log export touchpoints.

## High-value logging configuration keys

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.log.level` | `INFO` | You need to set the root logger level |
| `quarkus.log.min-level` | `DEBUG` | You need runtime `TRACE` or other low-level logs compiled in (build time) |
| `quarkus.log.category."<category>".level` | `inherit` | One package or subsystem needs a different level |
| `quarkus.log.category."<category>".min-level` | `inherit` | A category must allow runtime logs below `DEBUG` (build time) |
| `quarkus.log.category."<category>".handlers` | - | A category should write to named handlers |
| `quarkus.log.category."<category>".use-parent-handlers` | `true` | Category output should not also flow to root handlers |
| `quarkus.log.handlers` | - | Extra named handlers should attach to the root logger |
| `quarkus.log.console.enabled` | `true` | Console output must be disabled or re-enabled |
| `quarkus.log.console.level` | `ALL` | Console should be quieter than the root logger |
| `quarkus.log.console.format` | text pattern | Human-readable console layout must change |
| `quarkus.log.console.async.enabled` | `false` | Console logging should be asynchronous |
| `quarkus.log.file.enabled` | `false` | Logs must also be written to a local file |
| `quarkus.log.file.path` | `quarkus.log` | File output needs a known path |
| `quarkus.log.file.level` | `ALL` | File output should use a different threshold |
| `quarkus.log.file.rotation.max-file-size` | `10M` | Rotated file size needs tuning |
| `quarkus.log.file.rotation.max-backup-index` | `5` | Retained file count needs tuning |
| `quarkus.log.file.rotation.file-suffix` | - | Rotation should be time-based or compressed |
| `quarkus.log.syslog.enabled` | `false` | Logs should be shipped to a syslog endpoint |
| `quarkus.log.syslog.endpoint` | `localhost:514` | Syslog target host and port must be configured |
| `quarkus.log.syslog.app-name` | - | Syslog records need an application name |
| `quarkus.log.socket.enabled` | `false` | Logs should be shipped to a raw socket endpoint such as Logstash |
| `quarkus.log.socket.endpoint` | `localhost:4560` | Socket shipping target must be configured |

## Structured JSON logging keys (`quarkus-logging-json`)

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.log.console.json.enabled` | `true` (with the extension) | Console output must switch between JSON and text per profile |
| `quarkus.log.console.json.log-format` | `default` | Output should follow `default`, `ecs`, or `gcp` schema |
| `quarkus.log.console.json.pretty-print` | `false` | Humans inspect the JSON directly and downstream tooling tolerates formatting |
| `quarkus.log.console.json.exception-output-type` | `detailed` | Stack traces should be flattened or changed |
| `quarkus.log.console.json.print-details` | `false` | Caller class/file/method/line should be included |
| `quarkus.log.console.json.key-overrides` | - | Default JSON field names must change |
| `quarkus.log.console.json.excluded-keys` | - | Specific JSON fields should be omitted |
| `quarkus.log.console.json.additional-field."<name>".value` | required | Static metadata should be added to every record |
| `quarkus.log.console.json.mdc.flat-fields` | `false` | MDC entries should be root-level fields, for example for Elasticsearch or OpenSearch queries |
| `quarkus.log.file.json.enabled` | `true` (with the extension) | File logs should be JSON (the file handler must also be enabled) |
| `quarkus.log.syslog.json.enabled` | `true` (with the extension) | Syslog payloads should be JSON (the syslog handler must also be enabled) |
| `quarkus.log.socket.json.enabled` | `true` (with the extension) | Socket-shipped payloads should be JSON (the socket handler must also be enabled) |
| `quarkus.log.socket.json.log-format` | `default` | Socket payloads should use ECS or another supported schema |

Notes:

- JSON formatting replaces normal text formatting for the selected handler.
- A named handler uses the JSON settings of the default handler of its type, so it also writes JSON by default. Its own settings (`quarkus.log.handler.<type>.<name>.json.*`) count only when `json.enabled` is set on it. `false` switches it to text.
- `ecs` is the usual choice for Elastic-oriented pipelines.
- `gcp` can flatten trace correlation fields for Google Cloud logging expectations.

## OpenTelemetry log touchpoint keys

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.otel.logs.enabled` | `false` | Quarkus logs should also be emitted as OpenTelemetry log records (build time) |
| `quarkus.otel.logs.handler.enabled` | `true` | The Quarkus-to-OTel log bridge must be disabled at runtime |
| `quarkus.otel.logs.level` | `ALL` | Only logs at or above a threshold should be exported to OTel |
| `quarkus.otel.logs.exporter` | `cdi` | Logs should go to the console with `logging`, which needs `io.opentelemetry:opentelemetry-exporter-logging` on the classpath (startup fails without it), or stop with `none` (build time) |
| `quarkus.otel.exporter.otlp.logs.endpoint` | `http://localhost:4317/` | Logs should be sent to a non-default OTLP endpoint |
| `quarkus.otel.exporter.otlp.logs.headers` | - | OTLP log export needs auth or custom headers |
| `quarkus.otel.exporter.otlp.logs.protocol` | `grpc` | OTLP logs should use `http/protobuf` instead of gRPC |
| `quarkus.otel.blrp.schedule.delay` | `1S` | Batch log record export cadence needs tuning |
| `quarkus.otel.blrp.max.queue.size` | `2048` | Export queue size needs tuning |
| `quarkus.otel.blrp.max.export.batch.size` | `512` | Batch size needs tuning |
| `quarkus.otel.blrp.export.timeout` | `30S` | Export timeout needs tuning |
| `quarkus.application.name` | artifact id | Exported logs should carry an explicit service name (build time) |

Recipes that combine these keys (levels per category, dev text and prod JSON, socket shipping, trace IDs in text logs) are in [patterns.md](./patterns.md).
