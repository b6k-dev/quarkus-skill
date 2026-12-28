# Quarkus Dependency Injection Configuration Reference (ArC)

Use this file for ArC configuration and bean discovery tuning.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.arc.remove-unused-beans` | `all` | You need to tune bean removal: `all`/`true` removes all unused beans, `none`/`false` disables removal, `fwk`/`framework` keeps unused application beans but still removes unused non-application beans (build time) |
| `quarkus.arc.unremovable-types` | - | Programmatic lookup or framework integration causes false-positive removals (build time) |
| `quarkus.arc.exclude-types` | - | A discovered type should not become a bean/observer (build time) |
| `quarkus.arc.exclude-dependency."dependency-name".*` | - | An entire dependency should be excluded from discovery (build time) |
| `quarkus.arc.selected-alternatives` | - | Select alternatives globally through config (build time) |
| `quarkus.arc.strict-compatibility` | `false` | You need behavior closer to the CDI specification (build time) |
| `quarkus.arc.transform-unproxyable-classes` | `true` | Final/unproxyable class transformations should be controlled (build time) |
| `quarkus.arc.transform-private-injected-fields` | `true` | Private injected fields should be transformed to package-private for reflection-free injection; `false` keeps them private with a reflection fallback (build time) |
| `quarkus.arc.fail-on-intercepted-private-method` | `true` | Private intercepted methods should fail build vs warn (build time) |
| `quarkus.arc.detect-unused-false-positives` | `true` | Programmatic lookup of wrongly removed beans should be detected at runtime; `false` disables the check to save memory (build time) |
| `quarkus.arc.detect-wrong-annotations` | `true` | Likely annotation mistakes such as `jakarta.ejb.Singleton` or a scoped local, anonymous, or non-static inner class should fail the build (build time) |
| `quarkus.arc.auto-inject-fields` | `true` | Auto-adding `@Inject` to fields with known annotations should be disabled (build time) |
| `quarkus.arc.auto-producer-methods` | `true` | Auto-detection of producer methods should be disabled (build time) |
| `quarkus.arc.dev-mode.monitoring-enabled` | `false` | You want method/event monitoring in Dev UI (build time) |
| `quarkus.arc.dev-mode.generate-dependency-graphs` | `auto` | You need explicit dependency graph behavior in dev mode (build time) |
| `quarkus.arc.test.disable-application-lifecycle-observers` | `false` | Startup/shutdown observers should not run during tests (build time) |
| `quarkus.arc.context-propagation.enabled` | `true` | CDI context propagation with SmallRye Context Propagation must be toggled (build time) |
| `quarkus.shutdown.timeout` | - | Wait for running requests to finish before shutdown; only HTTP currently supports graceful shutdown, and it is disabled when unset |
| `quarkus.shutdown.delay-enabled` | `false` | Enable the shutdown delay so readiness reports down (when a readiness health probe exists) before shutdown starts (build time) |
| `quarkus.shutdown.delay` | - | Delay between shutdown request and shutdown; requires `quarkus.shutdown.delay-enabled=true` |

## Bean discovery and indexing

If a dependency is not being discovered as expected, add indexing hints:

```properties
quarkus.index-dependency.acme.group-id=org.acme
quarkus.index-dependency.acme.artifact-id=acme-api
```

Use excludes when discovery pulls in incompatible beans:

```properties
quarkus.arc.exclude-types=org.acme.LegacyBean,org.acme.internal.*,BadBean
quarkus.arc.exclude-dependency.legacy.group-id=org.acme
quarkus.arc.exclude-dependency.legacy.artifact-id=legacy-services
```

## Unused bean removal tuning

Default behavior removes beans considered unused at build time.

Common controls:

```properties
quarkus.arc.remove-unused-beans=all
quarkus.arc.unremovable-types=org.acme.ImportantBean,org.acme.plugin.**
```

Use `none` to disable removal completely if diagnosis is still in progress.

## Strict mode

Enable stricter CDI compatibility checks:

```properties
quarkus.arc.strict-compatibility=true
```

When moving toward strict behavior, also review:

- `quarkus.arc.transform-unproxyable-classes`
- `quarkus.arc.remove-unused-beans`

## Dev mode diagnostics settings

ArC diagnostics and monitoring:

```properties
quarkus.arc.dev-mode.monitoring-enabled=true
quarkus.arc.dev-mode.generate-dependency-graphs=auto
```

Useful logging categories:

```properties
quarkus.log.category."io.quarkus.arc.processor".level=DEBUG
quarkus.log.category."io.quarkus.arc.requestContext".min-level=TRACE
quarkus.log.category."io.quarkus.arc.requestContext".level=TRACE
```

## Graceful shutdown

Graceful shutdown is disabled by default. Set `quarkus.shutdown.timeout` to wait for running requests before shutdown; only extensions that support it, currently HTTP, participate:

```properties
quarkus.shutdown.timeout=10s
```

The shutdown delay lets the application keep serving requests while a readiness probe reports down (when readiness health is present), giving infrastructure time to stop routing traffic. Enable it at build time and set the delay at runtime:

```properties
quarkus.shutdown.delay-enabled=true
quarkus.shutdown.delay=5s
```

For pre-shutdown hooks, see `@ShutdownDelayInitiated` in `api.md`.

## Pattern syntax for type lists

Properties such as `selected-alternatives`, `exclude-types`, and `unremovable-types` accept:

- Fully qualified class names (`org.acme.Foo`)
- Simple class names (`Foo`)
- Package match (`org.acme.*`)
- Package prefix match (`org.acme.**`)
