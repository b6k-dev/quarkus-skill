# Observability Shared Concerns

Use this file for the few observability topics that cut across logging, health, metrics, and tracing.

## Management interface

Use the management interface when operational endpoints should not share the main listener, host, port, or security policy.

High-value properties:

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.management.enabled` | `false` | Operational endpoints should move off the main HTTP listener (build time) |
| `quarkus.management.host` | dev/test `localhost`, prod `0.0.0.0` | The management listener must bind differently |
| `quarkus.management.port` | `9000` | Operations traffic needs a dedicated port |
| `quarkus.management.root-path` | `/q` | Management endpoints need a different base path (build time) |
| `quarkus.management.tls-configuration-name` | - | Management traffic needs separate TLS policy |

Rules that matter:

- `quarkus.management.enabled` is build-time sensitive.
- `quarkus.http.root-path` does not control management routes.
- The management interface serves either HTTP or HTTPS, not both. Set `tls-configuration-name` to switch it to HTTPS.
- Health and metrics modules contain the signal-specific placement details after the listener is enabled.

## OTLP as shared egress

When telemetry leaves the service, prefer a single OTLP path where practical.

Common properties:

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.otel.exporter.otlp.endpoint` | `http://localhost:4317/` | OpenTelemetry signals should go to a collector. Local LGTM Dev Services sets it automatically |
| `quarkus.otel.exporter.otlp.protocol` | `grpc` | OTLP must use `grpc` or `http/protobuf` |
| `quarkus.micrometer.export.otlp.url` | not set unless configured or auto-wired | Micrometer OTLP registry should export to a collector |

`quarkus.micrometer.export.otlp.url` is defined by the Quarkiverse Micrometer OTLP registry, which is not in the Quarkus BOM. Local LGTM Dev Services sets it when that registry is on the classpath.

Use `observability-tracing` for tracing-specific OTLP details and `observability-metrics` for Micrometer bridge/export details.

## Local LGTM Dev Services

Use local LGTM Dev Services when you want disposable dashboards and a collector during development or tests.

Dependency:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-observability-devservices-lgtm</artifactId>
    <scope>provided</scope>
</dependency>
```

Useful properties:

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.observability.enabled` | `true` | Dev Services-based observability should be disabled (build time) |
| `quarkus.observability.enabled-in-tests` | `false` | The LGTM container should also start in test mode (build time) |
| `quarkus.observability.dev-resources` | `false` | You want dev resources instead of full Dev Services behavior (build time) |
| `quarkus.observability.lgtm.grafana-port` | random host port | Grafana should use a stable local port |
| `quarkus.observability.lgtm.otel-grpc-port` | random host port | OTLP gRPC should use a stable local port |
| `quarkus.observability.lgtm.otel-http-port` | random host port | OTLP HTTP should use a stable local port |
| `quarkus.observability.lgtm.otlp-protocol` | `http/protobuf` | The OTLP protocol the app should use (`grpc` or `http/protobuf`) |

Guidelines:

- Keep LGTM dependencies out of production runtime artifacts.
- Prefer random ports unless humans or scripts need stable endpoints.
- Keep local-stack settings in dev or test profiles.
- The Micrometer OTLP registry (`io.quarkiverse.micrometer.registry:quarkus-micrometer-registry-otlp`) is not in the Quarkus BOM. Add it with an explicit version.

## Info endpoint

Use the info endpoint to expose build, git, Java, and OS metadata over HTTP.

Dependency:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-info</artifactId>
</dependency>
```

The endpoint is `/q/info`. With the management interface enabled it moves to the management port, like the health endpoints.

All `quarkus.info.*` properties are build time. Rebuild after changing them.

Properties:

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.info.enabled` | `true` | The info endpoint should be off |
| `quarkus.info.path` | `info` | The info endpoint needs another path |
| `quarkus.info.git.enabled` | `true` | Git details should be left out |
| `quarkus.info.git.mode` | `standard` | `full` adds the remote URL, tags, commit message, author and committer details, and the abbreviated commit ID |
| `quarkus.info.build.enabled` | `true` | Build details should be left out |
| `quarkus.info.build.quarkus-version` | `true` | The Quarkus version should be left out |
| `quarkus.info.build."property-key"` | - | Extra key-value pairs belong in the `build` section |
| `quarkus.info.os.enabled` | `true` | OS details should be left out |
| `quarkus.info.java.enabled` | `true` | Java details should be left out |

Rules that matter:

- The `git` section is omitted when the project is not in a Git repository.
- Use `quarkus.info.build.*` for values that do not change at runtime. Do not put secrets there.

## Java Flight Recorder

Use JFR when you need profiling data and request-level events from the JVM. Dependency:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-jfr</artifactId>
</dependency>
```

Properties (all run time, default `true`):

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.jfr.enabled` | `true` | All Quarkus JFR events should be off |
| `quarkus.jfr.rest.enabled` | `true` | REST events should be off |
| `quarkus.jfr.runtime.enabled` | `true` | Runtime, application, and extension events should be off |

Rules that matter:

- A REST period event for each request is recorded by default (category `Quarkus`). The REST start and end events (`quarkus.RestStart`, `quarkus.RestEnd`) are disabled by default; enable them with a custom `.jfc` file.
- Create a settings file that enables the start and end events, start recording with it, then read Quarkus events by category:

```shell
jfr configure --input default.jfc +quarkus.RestStart#enabled=true +quarkus.RestEnd#enabled=true --output custom-rest.jfc
./mvnw quarkus:dev -Djvm.args="-XX:StartFlightRecording=name=quarkus,settings=./custom-rest.jfc,dumponexit=true,filename=myrecording.jfr"
jfr print --categories quarkus myrecording.jfr
```

- Without a settings file, drop `settings=...` to use the JDK default.
- With the OpenTelemetry extension, JFR events carry the OpenTelemetry trace and span IDs. Without it, Quarkus generates a trace ID per request.
- Native executables need `quarkus.native.monitoring=jfr` at build time.

## Common mistakes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `/q/health` or `/q/metrics` still uses the main app port | The management interface is not enabled | Set `quarkus.management.enabled=true` and rebuild if needed |
| Production points at a local collector | Dev-only LGTM or OTLP config leaked into shared properties | Move local settings into `%dev` or `%test` profiles |
| Grafana URL changes every run | LGTM uses random ports by default | Read startup logs or pin ports only when stability is needed |
| Packaged artifacts include Testcontainers libraries | LGTM dependency is not `provided` | Mark the dependency with `provided` scope |
