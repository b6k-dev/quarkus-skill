# Quarkus Health Configuration Reference

Use this file for high-value SmallRye Health and management-interface configuration keys.

## Rules that matter first

- `quarkus.management.enabled` is build-time; rebuild packaged apps after changing it.
- Health endpoints live on the main HTTP server by default and move to the management server when both the management interface and `quarkus.smallrye-health.management.enabled` are enabled.
- Relative health paths resolve under the non-application root on the main server, and under `quarkus.management.root-path` on the management server.
- Path settings, `enabled`, `extensions.enabled`, and Health UI packaging are build time. Changing them at runtime has no effect.
- Health UI is packaged only in dev and test by default; production inclusion requires `quarkus.smallrye-health.ui.always-include=true`.
- Prefer leaving extension checks enabled unless you intentionally replace them.

## Core health endpoints

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.smallrye-health.enabled` | `true` | All health endpoints must be disabled entirely (build time) |
| `quarkus.smallrye-health.root-path` | `health` | The aggregate health root should use a custom path (build time) |
| `quarkus.smallrye-health.liveness-path` | `live` | The liveness sub-path should be renamed (build time) |
| `quarkus.smallrye-health.readiness-path` | `ready` | The readiness sub-path should be renamed (build time) |
| `quarkus.smallrye-health.startup-path` | `started` | The startup sub-path should be renamed (build time) |
| `quarkus.smallrye-health.wellness-path` | `well` | The wellness sub-path should be renamed (build time) |
| `quarkus.smallrye-health.group-path` | `group` | Group endpoints should use a custom segment (build time) |
| `quarkus.smallrye-health.default-health-group` | - | Ungrouped checks should appear in a default named group (build time) |

## Behavior and payload shaping

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.smallrye-health.extensions.enabled` | `true` | Extension-provided checks should be disabled globally (build time) |
| `quarkus.smallrye-health.check."check-classname".enabled` | - | One specific check should be disabled. Set `false`. A check without an entry is enabled |
| `quarkus.smallrye-health.additional.property."property-name"` | - | Extra top-level JSON metadata should be returned with every response |
| `quarkus.smallrye-health.include-problem-details` | `false` | DOWN responses should use RFC 9457 Problem Details style (build time) |
| `quarkus.smallrye-health.max-group-registries-count` | `100` (library default) | More or fewer custom health group registries are needed (build time) |
| `quarkus.smallrye-health.openapi.included` | `false` | Liveness and readiness endpoints should appear in generated OpenAPI (build time) |

Avoid putting secrets or verbose diagnostics into health payloads.

## Health UI

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.smallrye-health.ui.enabled` | `true` | Included Health UI should still be switchable on or off |
| `quarkus.smallrye-health.ui.root-path` | `health-ui` | Health UI should live at a custom path (build time) |
| `quarkus.smallrye-health.ui.always-include` | `false` | Health UI must be packaged in production (build time) |

Deprecated keys to avoid: `quarkus.smallrye-health.ui.enable` (use `ui.enabled`) and `quarkus.smallrye-health.context-propagation`.

## Management placement

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.management.enabled` | `false` | Health endpoints should move to a separate server and port (build time) |
| `quarkus.smallrye-health.management.enabled` | `true` | Management is enabled but health should stay off the management server (build time) |
| `quarkus.management.root-path` | `/q` | Management endpoints need a different shared root (build time) |
| `quarkus.management.host` | dev/test `localhost`, prod `0.0.0.0` | The management server should bind to a specific interface |
| `quarkus.management.port` | `9000` | The management server should listen on a custom port |
| `quarkus.management.test-port` | `9001` | Tests should use a different management port |
| `quarkus.management.tls-configuration-name` | - | The management server should use a named TLS configuration |
| `quarkus.management.auth.enabled` | `false` (follows `quarkus.management.auth.basic`) | Policies on the management interface should apply. Alone, it protects nothing (see [web-http](../web-http/patterns.md#pattern-expose-custom-management-endpoints)) (build time) |

If `quarkus.smallrye-health.root-path` starts with `/`, it becomes absolute and ignores the management root path.

## Typical setups

Disable one extension check and keep the rest. The key is the fully qualified class name of the check bean. This example turns off the datasource check:

```properties
quarkus.smallrye-health.check."io.quarkus.agroal.runtime.health.DataSourceHealthCheck".enabled=false
```

## See Also

- [Patterns](./patterns.md) - repeatable health probe and management-interface workflows.
- [API](./api.md) - health check types, groups, and events.
