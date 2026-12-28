# Quarkus Observability Logging API Reference

Use this file for runtime logging APIs and short, copy-ready examples.

## `org.jboss.logging.Logger`

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import org.jboss.logging.Logger;

@ApplicationScoped
class BillingService {
    @Inject
    Logger log;

    void charge(String accountId) {
        log.infov("Charging account {0}", accountId);
    }
}
```

- Quarkus routes JBoss Logging through JBoss Log Manager.
- Use parameterized logging to avoid unnecessary string building.

## Injected logger names

```java
import io.quarkus.arc.log.LoggerName;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import org.jboss.logging.Logger;

@ApplicationScoped
class ReportService {
    @Inject
    Logger log; // logger named after ReportService

    @Inject
    @LoggerName("reports.audit")
    Logger auditLog;
}
```

- Injection works only in CDI beans.
- `@LoggerName` sets the logger category. `@Inject` is optional on a field that has `@LoggerName`.

## `io.quarkus.logging.Log`

```java
import io.quarkus.logging.Log;

class ImportJob {
    void run() {
        Log.debug("Starting import");
        Log.info("Import finished");
    }
}
```

- Handy static facade for application code.
- Use it only in application classes. Quarkus rewrites the calls at build time; extension code uses `org.jboss.logging.Logger.getLogger(String)`.
- Prefer one style consistently in a codebase.

## MDC for request correlation

```java
import io.quarkus.logging.Log;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.jboss.logmanager.MDC;

import java.util.UUID;

@Path("/orders")
public class OrderResource {
    @GET
    public String get() {
        MDC.put("request.id", UUID.randomUUID().toString());
        MDC.put("tenant", "acme");
        try {
            Log.info("Order request received");
            return "ok";
        } finally {
            MDC.remove("request.id");
            MDC.remove("tenant");
        }
    }
}
```

```properties
quarkus.log.console.format=%d{HH:mm:ss} %-5p request.id=%X{request.id} tenant=%X{tenant} [%c{2.}] (%t) %s%n
```

- MDC values also reach code that runs after a `Uni` from a REST client, in `ManagedExecutor` tasks, and in `vertx.executeBlocking()`.
- Use `%X{key}` for a single value or `%X` for the full MDC map.
- Remove only your own keys. `MDC.clear()` also removes the `traceId` and `spanId` of the current request.

## Custom logging filter

```java
import io.quarkus.logging.LoggingFilter;
import org.eclipse.microprofile.config.inject.ConfigProperty;

import java.util.logging.Filter;
import java.util.logging.LogRecord;

@LoggingFilter(name = "health-filter")
public final class HealthFilter implements Filter {
    private final String suppressedPath;

    public HealthFilter(@ConfigProperty(name = "logging.health.path") String suppressedPath) {
        this.suppressedPath = suppressedPath;
    }

    @Override
    public boolean isLoggable(LogRecord record) {
        return !record.getMessage().contains(suppressedPath);
    }
}
```

```properties
logging.health.path=/q/health
quarkus.log.console.filter=health-filter
```

- The class must implement `java.util.logging.Filter`; otherwise the build fails.
- `@LoggingFilter` makes the class a singleton bean, so constructor injection works as shown. Do not add `@ApplicationScoped`: the last log lines of a shutdown then fail with `WRITE_FAILURE`.

## Named handlers for category-specific output

Named handler and category settings are in [patterns.md](./patterns.md#pattern-send-one-category-to-a-dedicated-file).

- Category config applies recursively to subcategories.
- Set `use-parent-handlers=false` when you want isolation instead of duplication.

## Structured JSON logging

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-logging-json</artifactId>
</dependency>
```

```properties
quarkus.log.console.json.log-format=ecs
quarkus.log.console.json.additional-field."service".value=orders
```

- JSON formatting is handler-specific (`console`, `file`, `syslog`, `socket`).
- When JSON formatting takes over a handler, the normal text `format` pattern is ignored for that handler.
- With the extension present, console JSON is on in every profile. See [configuration.md](./configuration.md) for the per-profile switch.

## Custom JSON fields

```java
import io.quarkus.logging.json.runtime.JsonFormatter.JsonLogGenerator;
import io.quarkus.logging.json.runtime.JsonProvider;
import jakarta.enterprise.context.ApplicationScoped;
import org.jboss.logmanager.ExtLogRecord;

@ApplicationScoped
public class RequestIdJsonField implements JsonProvider {
    @Override
    public void writeTo(JsonLogGenerator generator, ExtLogRecord record) throws Exception {
        String requestId = record.getMdc("requestId");
        if (requestId != null) {
            generator.add("requestId", requestId);
        }
    }
}
```

- Called once per log record with the JSON handler's generator.
- Read MDC with `getMdc(...)`. `ExtLogRecord` has no `getMDC`.
- Keys listed in `excluded-keys` are still removed when a provider writes them.

## OpenTelemetry log export bridge

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-opentelemetry</artifactId>
</dependency>
```

- `quarkus.otel.logs.enabled` is build-time.
- `quarkus.otel.logs.handler.enabled` controls the runtime bridge from Quarkus logging into OTel log records.
- Settings and an export example are in [configuration.md](./configuration.md) and [patterns.md](./patterns.md#pattern-export-logs-through-opentelemetry).

## Trace ID correlation in regular logs

- `traceId` and `spanId` MDC keys come from Quarkus tracing. Add them to the text pattern as shown in [patterns.md](./patterns.md#pattern-correlate-logs-with-traces-without-switching-to-otel-logs).
- Use this when you want correlation in ordinary logs without switching fully to OpenTelemetry log export.

## Other logging APIs

Add adapters only when a library is not already handled by a Quarkus extension.

```xml
<dependency>
    <groupId>org.jboss.slf4j</groupId>
    <artifactId>slf4j-jboss-logmanager</artifactId>
</dependency>
```

```xml
<dependency>
    <groupId>org.jboss.logmanager</groupId>
    <artifactId>log4j2-jboss-logmanager</artifactId>
</dependency>
```

- Do not bring an alternate logging backend into a Quarkus app unless you know the integration consequences.
