# Quarkus Dev Services Configuration Reference

Use this file for the switches that turn Dev Services on or off, per-service overrides, Compose Dev Services settings, Dev UI and Dev MCP access, and live reload. Service-specific settings beyond the common keys belong to the owning module.

All Dev Services and Compose keys are build-time keys. Set them in `application.properties` or the build environment. A packaged production application ignores them.

## High-value properties

### Global switches

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.devservices.enabled` | `true` | Disable every Dev Service, including Compose Dev Services (build time) |
| `quarkus.devservices.timeout` | - | Raise the startup timeout for a container (build time) |
| `quarkus.devservices.launch-on-shared-network` | `false` | Attach Dev Services to a shared network (build time) |

### Per-service common keys

Every Dev Service follows the same pattern: `quarkus.<extension>.devservices.<key>`. Datasource keys below also exist for named datasources as `quarkus.datasource."name".devservices.<key>`.

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.datasource.devservices.enabled` | - | Turn off the default datasource Dev Service. A configured connection URL also disables it (build time) |
| `quarkus.datasource.devservices.image-name` | - | Pin the container image or pick a variant (build time) |
| `quarkus.datasource.devservices.port` | - | Fix the host port instead of a random one (build time) |
| `quarkus.datasource.devservices.reuse` | `true` | Keep the container after the run. The container stays only if `testcontainers.reuse.enable=true` is set in `~/.testcontainers.properties` (build time) |
| `quarkus.datasource.devservices.show-logs` | `false` | Show database container logs in the console (build time) |
| `quarkus.datasource.devservices.init-script-path` | - | Run classpath SQL scripts on the new database. Container databases only (build time) |
| `quarkus.datasource.devservices.init-privileged-script-path` | - | Run classpath SQL scripts as the privileged user, where the database has one (build time) |
| `quarkus.datasource.devservices.volumes."host-path"` | - | Map a host path or `classpath:` resource into the container. Container databases only (build time) |
| `quarkus.datasource.devservices.container-env."NAME"` | - | Pass an environment variable to the container (build time) |
| `quarkus.datasource.devservices.container-properties."key"` | - | Database-specific container setting, for example `TC_MY_CNF` on MariaDB or MySQL (build time) |
| `quarkus.datasource.devservices.properties."key"` | - | Extra parameter added to the connection URL (build time) |
| `quarkus.datasource.devservices.db-name` | - | Override the database name, where the service supports it (build time) |
| `quarkus.datasource.devservices.username` | - | Override the username, where the service supports it (build time) |
| `quarkus.datasource.devservices.password` | - | Override the password, where the service supports it (build time) |

Messaging, cache, and search services add sharing keys:

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.kafka.devservices.shared` | `true` | Attach to a running container that has the same `service-name` label. Dev mode only (build time) |
| `quarkus.kafka.devservices.service-name` | `kafka` | Separate shared instances from each other. Redis, MongoDB, and the others use the same keys under their own prefix (build time) |
| `quarkus.kafka.devservices.provider` | `upstream-kafka-native` | Choose the Kafka image. Options are listed under [Kafka provider](#kafka-provider) (build time) |
| `quarkus.kafka.devservices.image-name` | - | Pin the Kafka image for the chosen provider (build time) |

Database Dev Services have no `shared` or `service-name` key.

#### Kafka provider

`quarkus.kafka.devservices.provider` accepts these values, default first:

- `upstream-kafka-native` (default)
- `upstream-kafka`
- `redpanda`
- `strimzi`

`kafka-native` is deprecated.

Keycloak and OIDC keys. The image, realm, users, and roles are in [../security-oidc/configuration.md](../security-oidc/configuration.md#dev-services):

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.keycloak.devservices.enabled` | `true` | Disable the Keycloak Dev Service (build time) |
| `quarkus.oidc.devservices.enabled` | Enabled when no Docker or Podman is available | Use the standalone OIDC Dev Service instead of Keycloak (build time) |

Observability keys, owned by [../observability/README.md](../observability/README.md):

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.observability.enabled` | `true` | Disable the Grafana LGTM Dev Service in dev mode (build time) |
| `quarkus.observability.enabled-in-tests` | `false` | Start the LGTM container during tests (build time) |

### Compose Dev Services

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.compose.devservices.enabled` | `true` | Disable only Compose Dev Services (build time) |
| `quarkus.compose.devservices.files` | - | Use specific Compose files, relative to the project root. Unset means auto-discovery in the root (build time) |
| `quarkus.compose.devservices.project-name` | - | Fix the project name, for example to discover services started elsewhere (build time) |
| `quarkus.compose.devservices.profiles` | - | Activate Compose profiles (build time) |
| `quarkus.compose.devservices.start-services` | `true` | `false` only discovers services that are already running (build time) |
| `quarkus.compose.devservices.stop-services` | `true` | `false` leaves the services running after the application stops (build time) |
| `quarkus.compose.devservices.stop-timeout` | `1S` | Grace period before a forced stop (build time) |
| `quarkus.compose.devservices.startup-timeout` | `60s` | Global maximum for all readiness waits (build time) |
| `quarkus.compose.devservices.reuse-project-for-tests` | `false` | Let tests use the dev-mode project instead of a fresh one (build time) |
| `quarkus.compose.devservices.remove-volumes` | `true` | `false` keeps volumes on `compose down` (build time) |
| `quarkus.compose.devservices.remove-images` | - | `all` or `local` to remove images on `compose down` (build time) |
| `quarkus.compose.devservices.follow-container-logs` | `false` | Tail container logs in the console (build time) |
| `quarkus.compose.devservices.build` | - | Force (`true`) or skip (`false`) image builds before start (build time) |
| `quarkus.compose.devservices.env-variables."NAME"` | - | Environment variable for every `compose` run (build time) |
| `quarkus.compose.devservices.options` | - | Extra options for the `compose` command (build time) |
| `quarkus.compose.devservices.scale."service"` | - | Number of instances for a service (build time) |

### Dev UI and Dev MCP

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.dev-mcp.enabled` | Stored choice, off by default | Turn the Dev MCP server on or off for this run; overrides `~/.quarkus/dev-mcp.properties` (run time) |
| `quarkus.dev-ui.hosts` | - | Accept more host names for Dev UI and Dev MCP (build time). Also set `quarkus.http.host-validation.allowed-hosts`; see [Other host names](#other-host-names) |
| `quarkus.http.host-validation.allowed-hosts` | - | Accept more host names for HTTP requests (run time). Include `localhost` when you set it |
| `quarkus.dev-ui.context-root` | - | Serve Dev UI under a context root, for remote environments or online IDEs (build time) |
| `quarkus.dev-ui.cors.enabled` | `true` | Turn the Dev UI CORS filter off (build time) |
| `quarkus.datasource.dev-ui.allow-sql` | `false` | Allow SQL statements in the Dev UI datasource page (build time) |
| `quarkus.hibernate-orm.dev-ui.allow-hql` | `false` | Allow HQL statements in the Dev UI Hibernate page (build time) |
| `quarkus.datasource.dev-ui.enabled` | `true` | Hide the Dev UI datasource page (build time) |

#### Other host names

By default, Dev UI and Dev MCP accept only `localhost` and `127.0.0.1`. Reach them through another host name, such as a container, a proxy, or a remote IDE, with both settings:

```properties
%dev.quarkus.http.host-validation.allowed-hosts=localhost,dev-box.example.test
%dev.quarkus.dev-ui.hosts=dev-box.example.test
```

Setting only `quarkus.dev-ui.hosts` gives HTTP 400 for that host name. Setting only `quarkus.http.host-validation.allowed-hosts` gives HTTP 403 from Dev UI.

### Live reload

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.live-reload.instrumentation` | `false` | Allow reloads without a full restart for class changes that JVM instrumentation supports (build time) |
| `quarkus.live-reload.watched-resources` | - | Watch extra resource files that trigger a reload (build time) |
| `quarkus.live-reload.url` | - | Target of remote dev. Remote dev setup is in [../tooling/README.md](../tooling/README.md) (build time) |
| `quarkus.live-reload.password` | - | Shared secret for remote dev (build time) |

## Typical setups

Turn off every Dev Service and use an external PostgreSQL in dev:

```properties
quarkus.devservices.enabled=false
quarkus.datasource.db-kind=postgresql
%dev.quarkus.datasource.jdbc.url=jdbc:postgresql://localhost:5432/app
%dev.quarkus.datasource.username=${DB_USER}
%dev.quarkus.datasource.password=${DB_PASSWORD}
```

Keep Dev Services in dev and test, and use a real database in production:

```properties
quarkus.datasource.db-kind=postgresql
%prod.quarkus.datasource.jdbc.url=${DB_URL}
%prod.quarkus.datasource.username=${DB_USER}
%prod.quarkus.datasource.password=${DB_PASSWORD}
```

Use a fixed PostgreSQL port in dev and test:

```properties
quarkus.datasource.devservices.port=5432
```

Use a specific Compose file for dev, and a different one for tests:

```properties
%dev.quarkus.compose.devservices.files=src/main/docker/dev-compose.yml
%test.quarkus.compose.devservices.files=src/test/resources/test-compose.yml
```

Keep Compose services running after the application stops, so the next run can discover them:

```properties
quarkus.compose.devservices.stop-services=false
```

## See Also

- [../configuration/README.md](../configuration/README.md) - Profiles and build-time vs runtime properties
- [../data-datasources/README.md](../data-datasources/README.md) - Datasource connection settings and database Dev Services
- [../security-oidc/README.md](../security-oidc/README.md) - Keycloak realm, users, and roles
- [../observability/README.md](../observability/README.md) - The Grafana LGTM stack for logs, metrics, and traces
- [../tooling/README.md](../tooling/README.md) - Dev mode and remote dev
