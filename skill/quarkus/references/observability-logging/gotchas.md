# Quarkus Observability Logging Gotchas

Common logging pitfalls, symptoms, and fixes.

## Levels and category matching

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `TRACE` logs of a category never appear | Only the runtime level was lowered. The build removes everything below `min-level`, and its default is `DEBUG` | Set `quarkus.log.category."...".min-level=TRACE` at build time |
| Runtime `quarkus.log.level=TRACE` has no effect and a WARN says the level was "promoted" | `quarkus.log.min-level` (build time, default `DEBUG`) is higher than the runtime level | Set `quarkus.log.min-level=TRACE` at build time as well; the WARN names the property to set |
| Category override seems ignored | Category name is wrong or missing required quotes in config | Use the exact logger category and quote it: `quarkus.log.category."org.hibernate".level=DEBUG` |
| `INFO` messages of a library never appear, even with a lower root level | Some extensions set a higher level for noisy categories, for example `WARN` for `org.apache.kafka.clients` and `io.agroal.pool`, and `OFF` for the exporters of OpenTelemetry | Set the level of the category yourself: `quarkus.log.category."org.apache.kafka.clients".level=INFO` |
| Changing one category also changes child packages | Category config applies recursively | Add a more specific subcategory override when needed |

## Handler attachment and duplication

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Same message appears twice | Category handler is attached but parent handlers are still enabled | Set `quarkus.log.category."...".use-parent-handlers=false` when isolating output |
| Named handler never writes anything | Handler was defined but never attached to root or a category | Add it to `quarkus.log.handlers` or `quarkus.log.category."...".handlers` |
| File logging is configured but no file is created | File handler is disabled | Set `quarkus.log.file.enabled=true` or enable the named file handler |
| Log file is renamed or rotated on every start | Rotation on boot is on by default | Set `quarkus.log.file.rotation.rotate-on-boot=false` |
| Logs missing or logging config ignored in `@QuarkusTest` | `java.util.logging.manager` is not set to the JBoss LogManager early in the test JVM | Set the system property `java.util.logging.manager=org.jboss.logmanager.LogManager` in the Surefire `systemPropertyVariables` |

## Structured JSON output

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Console `format` pattern changes have no effect | JSON logging extension owns that handler formatting | Change `quarkus.log.<handler>.json.*` properties instead of `quarkus.log.<handler>.format` |
| Console output became JSON after adding `quarkus-logging-json`, including dev and test | The extension turns JSON on for the console in every profile by default | Set `%dev.quarkus.log.console.json.enabled=false` and `%test.quarkus.log.console.json.enabled=false` |
| JSON settings of a named handler have no effect, for example `json.additional-field` or `json.pretty-print` | They count only when `json.enabled` is set on the same handler. Without it, the handler uses the settings of the default handler of its type, such as `quarkus.log.file.json.*` | Set `quarkus.log.handler.file.<name>.json.enabled=true` (same pattern for `console`, `syslog`, and `socket`) |
| Downstream parser rejects the payload | Pretty printing or record delimiters do not match consumer expectations | Keep pretty printing off unless the receiver explicitly supports it |
| Elasticsearch field mapping errors appear | Dynamic fields from message parameters or MDC vary in type | Keep structured fields stable, or normalize/index them as text/keyword downstream |

## MDC and correlation

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| MDC key is missing from output | Text pattern does not reference `%X{key}` or `%X`; in JSON output, `mdc` is in `excluded-keys` | Add `%X{key}` to the text pattern, or remove `mdc` from `excluded-keys` |
| Context from one request leaks into another | MDC entries are not removed after use | Remove the keys in a `finally` block |
| `traceId` is empty in log lines after your own code ran | `MDC.clear()` removed all keys, also those of OpenTelemetry | Call `MDC.remove(key)` for your own keys |
| MDC values appear under `mdc` and the log aggregator cannot query them as top-level fields | JSON output nests MDC by default | Set `quarkus.log.console.json.mdc.flat-fields=true` (same pattern for `file`, `syslog`, `socket`) |
| Trace IDs are missing from logs | Tracing is not enabled, or the log format does not render MDC trace fields | Enable tracing/correlation path and include `%X{traceId}` / `%X{spanId}` in the pattern |

## Filters and custom JSON fields

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Build fails with `'@io.quarkus.logging.LoggingFilter' can only be used on classes that implement 'java.util.logging.Filter'` | The class does not implement the interface | Implement `java.util.logging.Filter` |
| `LogManager error of type WRITE_FAILURE` with `ArC container not initialized` at shutdown | The filter class is `@ApplicationScoped` and injects something, such as a `@ConfigProperty`. The last log lines come after the CDI container is closed | Remove the scope annotation. `@LoggingFilter` already makes the class a singleton |
| Custom JSON field never appears | The `JsonProvider` is neither a CDI bean nor listed in `META-INF/services/io.quarkus.logging.json.runtime.JsonProvider`, or its key is in `excluded-keys` | Make it an `@ApplicationScoped` bean, and remove its key from `excluded-keys` |

## Centralized shipping

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Logs still go to console after enabling socket or syslog | Console handler remains enabled by design | Disable console if needed, or keep it intentionally for local diagnostics |
| Socket or syslog shipping produces nothing | Handler is disabled or endpoint is wrong | Verify `quarkus.log.socket.enabled` / `quarkus.log.syslog.enabled` and the target endpoint |
| Multiline stack traces are split unexpectedly in downstream tooling | Receiver format does not preserve multiline events well | Prefer JSON shipping with formatted exception fields when the pipeline supports it |

## OpenTelemetry logging

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| No OTel logs are exported | `quarkus.otel.logs.enabled` is false | Enable `quarkus.otel.logs.enabled=true` and rebuild if required |
| Startup fails with `otel.logs.exporter set to "logging" but opentelemetry-exporter-logging not found on classpath` | The `logging` exporter needs an extra jar | Add `io.opentelemetry:opentelemetry-exporter-logging`, or remove `logging` from `quarkus.otel.logs.exporter` |
| OTel logs stop while normal Quarkus logs continue | OTel handler bridge is disabled at runtime | Check `quarkus.otel.logs.handler.enabled` |
| Log export endpoint changes do nothing | Wrong signal-specific OTLP property or wrong protocol/port pairing | Use `quarkus.otel.exporter.otlp.logs.*` and align `grpc` with `4317` or `http/protobuf` with `4318` |
| OTel log properties change between Quarkus versions | OpenTelemetry logging is a preview feature | Check the migration guide before an upgrade. Use the normal log handlers when no collector is required |
