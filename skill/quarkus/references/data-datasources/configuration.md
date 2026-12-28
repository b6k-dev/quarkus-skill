# Quarkus Datasources and Transactions Configuration Reference

Use this file for high-value datasource, connection pool, Dev Services, and transaction-manager properties.

Every datasource property also has a named form: insert the datasource name after `quarkus.datasource.`, for example `quarkus.datasource.users.jdbc.max-size`. Global properties such as `quarkus.datasource.health.enabled` have no named form.

## High-value properties

### Datasource

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.datasource.db-kind` | - | Multiple drivers are present, or a named datasource needs a build-time property (build time) |
| `quarkus.datasource.db-version` | - | Pin the target database version for extensions such as Hibernate ORM (build time) |
| `quarkus.datasource.jdbc.url` | - | Connect the JDBC pool to an explicit database URL |
| `quarkus.datasource.username` | - | Database username |
| `quarkus.datasource.password` | - | Database password |
| `quarkus.datasource.credentials-provider` | - | Fetch credentials from a provider by name |
| `quarkus.datasource.credentials-provider-name` | - | Select one of several `CredentialsProvider` beans by its `@Named` value |
| `quarkus.datasource.active` | `true` if the URL is set, `false` otherwise | Activate or deactivate a datasource at runtime |
| `quarkus.datasource.jdbc` | `true` | Create or disable a JDBC datasource (build time) |
| `quarkus.datasource.reactive` | `true` | Create or disable a reactive datasource (build time) |
| `quarkus.datasource.jdbc.driver` | - | Set the driver class explicitly with `db-kind=other` (build time) |
| `quarkus.datasource.jdbc.transactions` | `enabled` | Enable XA or disable Narayana integration (build time) |
| `quarkus.datasource.jdbc.read-only` | - | Create connections with `Connection.setReadOnly(true)` for a read replica pool |

### JDBC pool, validation, and timeouts

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.datasource.jdbc.min-size` | `0` | Keep a minimum number of idle connections |
| `quarkus.datasource.jdbc.max-size` | `50` | Cap the pool size. Keep `max-size` times the number of instances below the connection limit of the server |
| `quarkus.datasource.jdbc.initial-size` | - | Open connections eagerly at startup instead of lazily |
| `quarkus.datasource.jdbc.acquisition-timeout` | `5S` | Bound how long a caller waits for a pooled connection |
| `quarkus.datasource.jdbc.login-timeout` | - | Bound connection establishment |
| `quarkus.datasource.jdbc.read-timeout` | - | Bound socket read operations |
| `quarkus.datasource.jdbc.network-timeout` | - | Bound any pending JDBC request on a connection |
| `quarkus.datasource.jdbc.idle-removal-interval` | `5M` | Remove idle connections periodically |
| `quarkus.datasource.jdbc.max-lifetime` | - | Recycle connections, including before time-limited credentials expire |
| `quarkus.datasource.jdbc.background-validation-interval` | `2M` | Validate idle connections in the background; `0` disables it |
| `quarkus.datasource.jdbc.foreground-validation-interval` | - | Validate connections idle longer than this interval |
| `quarkus.datasource.jdbc.validate-on-borrow` | `false` | Validate every connection acquisition regardless of idle time |
| `quarkus.datasource.jdbc.additional-jdbc-properties."property-key"` | - | Pass extra driver-specific properties when creating connections |
| `quarkus.datasource.jdbc.validation-query-sql` | - | Use a SQL validation query instead of the driver default validator |
| `quarkus.datasource.jdbc.validation-query-timeout` | - | Timeout for the validation query |
| `quarkus.datasource.jdbc.new-connection-sql` | - | Run SQL when a connection is first used |
| `quarkus.datasource.jdbc.transaction-isolation-level` | - | Set the JDBC transaction isolation level |
| `quarkus.datasource.jdbc.leak-detection-interval` | - | Report connections held longer than the interval |
| `quarkus.datasource.jdbc.extended-leak-report` | `false` | Add troubleshooting details to leak reports |
| `quarkus.datasource.jdbc.detect-statement-leaks` | `true` | Report connections that return with unclosed statements |
| `quarkus.datasource.jdbc.pooling-enabled` | `true` | Disable Agroal pooling when an external pool manages connections |
| `quarkus.datasource.jdbc.flush-on-close` | `false` | Flush a connection when it returns to the pool |
| `quarkus.datasource.jdbc.transaction-requirement` | - | Require an active transaction when acquiring a connection |
| `quarkus.datasource.jdbc.multiple-acquisition` | - | Warn or fail when a thread acquires a second connection while holding one |
| `quarkus.datasource.jdbc.enable-keep-alive` | - | Ask the driver to keep idle connections alive |
| `quarkus.datasource.jdbc.enable-recovery` | `true` | Override XA recovery registration for one datasource |

### Health, metrics, tracing, and Dev Services

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.datasource.health.enabled` | `true` | Disable the datasource readiness health check globally (build time) |
| `quarkus.datasource.health-exclude` | `false` | Exclude one datasource from the health check (build time) |
| `quarkus.datasource.metrics.enabled` | `false` | Publish Agroal metrics when a metrics extension is present (build time) |
| `quarkus.datasource.jdbc.metrics.enabled` | - | Enable internal metrics collection for one datasource or override the global setting (build time) |
| `quarkus.datasource.jdbc.telemetry` | `false` | Enable OpenTelemetry JDBC tracing (build time) |
| `quarkus.datasource.jdbc.telemetry.trace-connection` | `false` | Also trace `getConnection()` calls |
| `quarkus.datasource.devservices.enabled` | - | Disable the Dev Service for one datasource (build time) |
| `quarkus.datasource.devservices.image-name` | - | Override the database container image (build time) |
| `quarkus.datasource.devservices.container-env."environment-variable-name"` | - | Pass environment variables to the container (build time) |
| `quarkus.datasource.devservices.container-properties."property-key"` | - | Pass database-specific container configuration properties (build time) |
| `quarkus.datasource.devservices.properties."property-key"` | - | Add properties to the Dev Service database connection URL (build time) |
| `quarkus.datasource.devservices.port` | - | Bind the database container to a fixed port (build time) |
| `quarkus.datasource.devservices.db-name` | - | Override the Dev Service database name (build time) |
| `quarkus.datasource.devservices.username` | - | Override the Dev Service username (build time) |
| `quarkus.datasource.devservices.password` | - | Override the Dev Service password (build time) |
| `quarkus.datasource.devservices.init-script-path` | - | Apply classpath SQL scripts to a container database (build time) |
| `quarkus.datasource.devservices.show-logs` | `false` | Forward database container logs to the application logger (build time) |
| `quarkus.datasource.devservices.volumes."host-path"` | - | Mount host or `classpath:` paths into the container (build time) |
| `quarkus.datasource.devservices.reuse` | `true` | Control cross-run container reuse; requires `testcontainers.reuse.enable=true` (build time) |
| `quarkus.devservices.enabled` | `true` | Disable all Dev Services globally (build time) |

### Transaction manager

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.transaction-manager.default-transaction-timeout` | `60S` | Change the timeout for all transactions |
| `quarkus.transaction-manager.node-name` | `quarkus` | Set a stable unique node ID for XA recovery (maximum 28 bytes) |
| `quarkus.transaction-manager.shorten-node-name-if-necessary` | `false` | Shorten node names longer than 28 bytes by hashing |
| `quarkus.transaction-manager.enable-recovery` | `true` if XA datasources are configured, `false` otherwise | Force recovery on or off regardless of detected XA resources |
| `quarkus.transaction-manager.object-store.type` | `file-system` | Store transaction logs in a JDBC datasource instead of files |
| `quarkus.transaction-manager.object-store.directory` | `ObjectStore` | Choose the file-system object store directory |
| `quarkus.transaction-manager.object-store.datasource` | - | Choose a datasource for a JDBC object store; unset uses the default datasource |
| `quarkus.transaction-manager.object-store.create-table` | `false` | Create the transaction log table during initial setup |
| `quarkus.transaction-manager.object-store.drop-table` | `false` | Drop the transaction log table at startup |
| `quarkus.transaction-manager.object-store.table-prefix` | `quarkus_` | Change the prefix of transaction log tables |
| `quarkus.transaction-manager.reaper.check-period` | `120S` | Change how often the reaper scans for timed-out transactions |
| `quarkus.transaction-manager.reaper.cancel-wait-period` | `500MS` | Give a cancel worker longer before the reaper interrupts it |
| `quarkus.transaction-manager.reaper.cancel-fail-wait-period` | `500MS` | Give an interrupted cancel worker longer before declaring a zombie |
| `quarkus.transaction-manager.reaper.zombie-max` | `8` | Change when the reaper escalates zombie logging to ERROR |

## Typical configurations

### Single JDBC datasource

```properties
quarkus.datasource.db-kind=postgresql
quarkus.datasource.jdbc.max-size=16
%prod.quarkus.datasource.jdbc.url=jdbc:postgresql://db.internal:5432/app
%prod.quarkus.datasource.username=app
%prod.quarkus.datasource.password=${DB_PASSWORD}
```

The `%prod.` prefix keeps Dev Services active in dev and test mode. `db-kind` is a build-time property and has no prefix.

### Named datasources

```properties
quarkus.datasource.db-kind=postgresql
%prod.quarkus.datasource.jdbc.url=jdbc:postgresql://db.internal:5432/app
%prod.quarkus.datasource.username=app
%prod.quarkus.datasource.password=${DB_PASSWORD}

quarkus.datasource.users.db-kind=mysql
quarkus.datasource.users.jdbc.max-size=10
%prod.quarkus.datasource.users.jdbc.url=jdbc:mysql://users-db.internal:3306/users
%prod.quarkus.datasource.users.username=app
%prod.quarkus.datasource.users.password=${USERS_DB_PASSWORD}
```

Dev Services start one database per datasource.

### Read-only replica pool

```properties
quarkus.datasource.replica.db-kind=postgresql
quarkus.datasource.replica.jdbc.read-only=true
%prod.quarkus.datasource.replica.jdbc.url=jdbc:postgresql://replica.internal:5432/app
```

### Credentials provider

```properties
quarkus.datasource.db-kind=postgresql
%prod.quarkus.datasource.credentials-provider=custom
%prod.quarkus.datasource.jdbc.url=jdbc:postgresql://db.internal:5432/app
```

Add `quarkus.datasource.credentials-provider-name=my-credentials-provider` when the provider bean is `@Named("my-credentials-provider")` and multiple providers exist. For the Vault extension, the credentials provider bean name is `vault-credentials-provider`.

### Leak detection

```properties
quarkus.datasource.jdbc.leak-detection-interval=30s
quarkus.datasource.jdbc.extended-leak-report=true
quarkus.log.category."io.agroal.pool".level=INFO
```

The log level is required, because Quarkus sets this category to `WARN`. The extended report shows where the connection was acquired. Set `DEBUG` to also see `JDBC resources leaked`, the report about open statements.

### Database Dev Services disabled

```properties
quarkus.datasource.devservices.enabled=false
```

### Transaction timeout

```properties
quarkus.transaction-manager.default-transaction-timeout=30s
```

### Transaction reaper tuning

```properties
quarkus.transaction-manager.reaper.cancel-wait-period=30s
quarkus.transaction-manager.reaper.cancel-fail-wait-period=30s
```
