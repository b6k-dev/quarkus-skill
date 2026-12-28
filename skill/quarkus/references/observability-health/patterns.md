# Quarkus Health Usage Patterns

Use these patterns for repeatable SmallRye Health and probe-design workflows. For the check signatures, see [api.md](./api.md).

## Pattern: Add health endpoints to an existing app

When to use:

- You want Kubernetes-style probes without building a custom endpoint.

Command:

```bash
quarkus extension add smallrye-health
```

Verify with `/q/health`, `/q/health/live`, and `/q/health/ready`.

## Pattern: Restart when a background poller stops

When to use:

- A background job, such as a poller thread, can hang while the JVM keeps running. A restart repairs this.

Example:

```java
import java.time.Duration;
import java.time.Instant;
import jakarta.enterprise.context.ApplicationScoped;
import org.eclipse.microprofile.health.HealthCheck;
import org.eclipse.microprofile.health.HealthCheckResponse;
import org.eclipse.microprofile.health.Liveness;

@Liveness
@ApplicationScoped
public class PollerLivenessCheck implements HealthCheck {

    private static final Duration MAX_SILENCE = Duration.ofMinutes(5);

    private volatile Instant lastRun = Instant.now();

    // The poller calls this after each successful run.
    public void markRun() {
        lastRun = Instant.now();
    }

    @Override
    public HealthCheckResponse call() {
        boolean alive = Duration.between(lastRun, Instant.now()).compareTo(MAX_SILENCE) < 0;
        return HealthCheckResponse.named("poller")
                .status(alive)
                .build();
    }
}
```

The health annotations are CDI qualifiers. The poller must inject the check with the same annotation: `@Inject @Liveness PollerLivenessCheck check`. Without it, the build fails with an unsatisfied dependency.

Do not check databases or brokers in liveness. Restarting does not fix a dependency outage. Use readiness for that.

## Pattern: Take an instance out of traffic when a dependency is down

When to use:

- Traffic should stop when a required dependency is unavailable.

Put a cheap check for the dependency in readiness. Report a stable reason code on failure. See [Readiness check](./api.md#readiness-check) for the code.

Do not return stack traces, exception messages, or credentials in the response.

## Pattern: Delay traffic during bootstrap with startup

When to use:

- Application startup includes migrations, cache warmup, model loading, or other one-time initialization.

Add a `@Startup` check that reports UP when bootstrap finishes. See [Startup check](./api.md#startup-check).

Use startup to protect bootstrap only. Readiness should still represent steady-state dependency health afterward.

## Pattern: Split checks into operator-friendly groups

When to use:

- Platform automation needs one dependency slice and humans need another.

Annotate the checks with `@HealthGroup` or `@HealthGroups`. See [Group a check](./api.md#group-a-check) and [Multiple groups for one check](./api.md#multiple-groups-for-one-check).

Each group appears under `/q/health/group/<group-name>`, for example `/q/health/group/core`.

## Pattern: Keep extension health checks and add custom coverage

When to use:

- Built-in datasource or messaging checks cover only part of the readiness story.

Leave `quarkus.smallrye-health.extensions.enabled` at its default `true`. Add custom checks for app-level prerequisites such as schema version, remote API reachability, or cache priming instead of replacing extension checks blindly. If one extension check is noisy, disable only that check (see `configuration.md`).

## Pattern: Package Health UI in production intentionally

When to use:

- Operators need a browser view for non-production-like support environments.

Example:

```properties
quarkus.smallrye-health.ui.always-include=true
quarkus.smallrye-health.ui.root-path=ops/health-ui
```

Treat UI access as an operational surface; secure it and avoid exposing it on a public interface.

## Pattern: Move probes to the management interface

When to use:

- Health endpoints should not share the app listener, path space, or security posture.

Example:

```properties
quarkus.management.enabled=true
```

Rebuild after changing `quarkus.management.enabled`. Health endpoints then move to `quarkus.management.port` (default `9000`). In tests they use `quarkus.management.test-port` (default `9001`).

See `configuration.md` for the host and port settings.

## Pattern: Keep health on the app server even when management is enabled

When to use:

- You want a management server for other endpoints but probes must remain on the main app port.

Example:

```properties
quarkus.management.enabled=true
quarkus.smallrye-health.management.enabled=false
```

Use this only when your platform expects probes on the main server.
