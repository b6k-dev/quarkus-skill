# Quarkus Health API Reference

Use this file for runtime health endpoints, health check types, group annotations, and Health UI behavior.

## Extension entry point

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-smallrye-health</artifactId>
</dependency>
```

The extension exposes health endpoints immediately, even before you add custom checks.

## Default endpoints

- Aggregate: `/q/health`
- Liveness: `/q/health/live`
- Readiness: `/q/health/ready`
- Startup: `/q/health/started`
- Wellness: `/q/health/well`
- Group root: `/q/health/group`
- Health UI: `/q/health-ui/` in dev and test by default

When the management interface is enabled, these paths move under the management server unless `quarkus.smallrye-health.management.enabled=false`. A DOWN result returns HTTP 503.

## Liveness check

Use `@Liveness` for a check that reports a state a restart repairs. The signature is the same as the readiness example below. See [Restart when a background poller stops](./patterns.md#pattern-restart-when-a-background-poller-stops) for an example.

Keep liveness checks free of calls to databases, brokers, and remote services, unless a failure should trigger a restart.

## Readiness check

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import org.eclipse.microprofile.health.HealthCheck;
import org.eclipse.microprofile.health.HealthCheckResponse;
import org.eclipse.microprofile.health.Readiness;

@Readiness
@ApplicationScoped
public class DownstreamReadinessCheck implements HealthCheck {

    @Inject
    OrdersClient client; // your client bean with a cheap ping()

    @Override
    public HealthCheckResponse call() {
        try {
            client.ping();
            return HealthCheckResponse.up("orders-api");
        } catch (Exception e) {
            return HealthCheckResponse.named("orders-api")
                    .down()
                    .withData("reason", "unreachable")
                    .build();
        }
    }
}
```

Prefer a cheap dependency signal such as a ping, pool state, or cached status over a full business transaction.

Report a stable reason code in `withData`, not the exception message. Exception messages can contain hosts, paths, or credentials.

During shutdown, a built-in readiness check named `Graceful Shutdown` reports DOWN. The server keeps answering only during the shutdown delay. Set `quarkus.shutdown.delay-enabled=true` at build time and `quarkus.shutdown.delay` at run time. The delay does not run in dev mode. See [graceful shutdown](../dependency-injection/configuration.md#graceful-shutdown).

## Startup check

```java
import jakarta.enterprise.context.ApplicationScoped;
import org.eclipse.microprofile.health.HealthCheck;
import org.eclipse.microprofile.health.HealthCheckResponse;
import org.eclipse.microprofile.health.Startup;

@Startup
@ApplicationScoped
public class BootstrapHealthCheck implements HealthCheck {

    private volatile boolean initializationComplete;

    // Call this when bootstrap finishes.
    public void markComplete() {
        initializationComplete = true;
    }

    @Override
    public HealthCheckResponse call() {
        return initializationComplete
                ? HealthCheckResponse.up("bootstrap")
                : HealthCheckResponse.down("bootstrap");
    }
}
```

Import `org.eclipse.microprofile.health.Startup`, not `io.quarkus.runtime.Startup`.

The health annotations are CDI qualifiers. To call `markComplete()` from another bean, inject the check with `@Inject @Startup BootstrapHealthCheck check`.

## Group a check

```java
import io.smallrye.health.api.HealthGroup;
import jakarta.enterprise.context.ApplicationScoped;
import org.eclipse.microprofile.health.HealthCheck;
import org.eclipse.microprofile.health.HealthCheckResponse;
import org.eclipse.microprofile.health.Readiness;

@Readiness
@HealthGroup("dependencies")
@ApplicationScoped
public class BrokerReadinessCheck implements HealthCheck {
    @Override
    public HealthCheckResponse call() {
        return HealthCheckResponse.up("broker");
    }
}
```

Grouped checks are exposed under `/q/health/group/<group-name>` by default.

## Multiple groups for one check

```java
import io.smallrye.health.api.HealthGroup;
import io.smallrye.health.api.HealthGroups;
import jakarta.enterprise.context.ApplicationScoped;
import org.eclipse.microprofile.health.HealthCheck;
import org.eclipse.microprofile.health.HealthCheckResponse;
import org.eclipse.microprofile.health.Readiness;

@Readiness
@HealthGroups({
    @HealthGroup("core"),
    @HealthGroup("dependencies")
})
@ApplicationScoped
public class SharedDependencyCheck implements HealthCheck {
    @Override
    public HealthCheckResponse call() {
        return HealthCheckResponse.up("shared-dependency");
    }
}
```

Use groups when different platforms or operators need different readiness slices.

## Reactive check

```java
import io.smallrye.health.api.AsyncHealthCheck;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import org.eclipse.microprofile.health.HealthCheckResponse;
import org.eclipse.microprofile.health.Readiness;

@Readiness
@ApplicationScoped
public class ReactiveDependencyCheck implements AsyncHealthCheck {

    @Inject
    OrdersClient client; // your client bean with a reactive ping()

    @Override
    public Uni<HealthCheckResponse> call() {
        return client.ping()
                .map(ignored -> HealthCheckResponse.up("reactive-dependency"))
                .onFailure().recoverWithItem(error -> HealthCheckResponse.named("reactive-dependency")
                        .down()
                        .withData("reason", "unreachable")
                        .build());
    }
}
```

`onFailure().recoverWithItem(...)` turns a failed `Uni` into a DOWN response.

Use this when the dependency API is already reactive; do not wrap slow blocking code just to make the probe look reactive.

## Observe health state changes

```java
import io.smallrye.health.event.SmallRyeHealthStatusChangeEvent;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;
import jakarta.inject.Inject;
import org.eclipse.microprofile.health.Readiness;

@ApplicationScoped
public class HealthEvents {

    @Inject
    AuditService auditService; // your bean that records health changes

    void onReadinessChange(@Observes @Readiness SmallRyeHealthStatusChangeEvent event) {
        auditService.record(event.health().getStatus());
    }
}
```

- The event type is `io.smallrye.health.event.SmallRyeHealthStatusChangeEvent` (experimental). `health()` and `timestamp()` are always set. `healthType()` is set only for per-type events. It is null for the overall event.
- Use `@Readiness`, `@Liveness`, `@Startup`, or `@Wellness` for one type, and `@Default` (`jakarta.enterprise.inject.Default`) for the overall status. An observer without a qualifier receives both, so it runs more than once for one change.
- Events fire only when a status changes. The first evaluation of a type that is UP does not fire.
- Nothing is evaluated on a timer. Events fire while a health endpoint, or `SmallRyeHealthReporter`, evaluates checks.
- Keep observers non-blocking because they may run on the event loop.

## Extension health checks

Many Quarkus extensions contribute health checks automatically. Common examples include datasource and messaging integrations.

- These checks usually participate in readiness.
- They appear in `/q/health` and the specific type endpoint they belong to.
- They can all be turned off at build time with `quarkus.smallrye-health.extensions.enabled=false`.
- A single check can be disabled by its class name. See `configuration.md`.

Prefer selective replacement over blanket disabling; otherwise you can hide real dependency failures.

## Programmatic registration

Inject a type-qualified `HealthRegistry` to add a check at runtime. Use `@Readiness`, `@Liveness`, `@Startup`, or `@Wellness` for the type:

```java
import io.smallrye.health.api.HealthRegistry;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;
import jakarta.inject.Inject;
import io.quarkus.runtime.StartupEvent;
import org.eclipse.microprofile.health.HealthCheckResponse;
import org.eclipse.microprofile.health.Readiness;

@ApplicationScoped
public class ReadinessRegistration {

    @Inject
    @Readiness
    HealthRegistry registry;

    void onStart(@Observes StartupEvent event) {
        registry.register("programmatic", () -> HealthCheckResponse.up("programmatic"));
    }
}
```

- A check registered this way has the id given to `register`. Remove it with `remove(id)`.
- `SmallRyeHealthReporter` (`io.smallrye.health.SmallRyeHealthReporter`) is an application-scoped bean. Its `getHealthAsync()`, `getReadinessAsync()`, and `getHealthGroupAsync(name)` methods return the same aggregated result as the endpoints.

## Response shape

- A check adds its details with `withData(key, value)`. Keep values to stable reason codes.
- A DOWN response has HTTP 503 and the type `application/json`. With `quarkus.smallrye-health.include-problem-details=true` (build time), the type is `application/problem+json`.
- Top-level extra properties come from `quarkus.smallrye-health.additional.property."name"` (see `configuration.md`).

## Health UI

Health UI ships with the extension and is enabled in dev and test by default.

- Default path: `/q/health-ui/`
- Intended for quick inspection, not for probe consumers
- Can be packaged in production with configuration

Use `configuration.md` for path and inclusion settings.

## See Also

- [../dependency-injection/README.md](../dependency-injection/README.md) - Graceful shutdown and lifecycle events
