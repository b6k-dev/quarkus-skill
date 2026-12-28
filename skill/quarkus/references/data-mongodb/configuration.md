# Quarkus MongoDB Configuration Reference

Use this file for connection, credential, TLS, Dev Services, observability, and Liquibase MongoDB properties.

## High-value properties

Default client properties use `quarkus.mongodb.<property>`. A named client uses `quarkus.mongodb.<client-name>.<property>`.

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.mongodb.connection-string` | - | Main way to set hosts, options, and replica set members. Env var: `QUARKUS_MONGODB_CONNECTION_STRING` |
| `quarkus.mongodb.hosts` | `127.0.0.1:27017` | Server list when no connection string is used. Setting it or `connection-string` disables Dev Services |
| `quarkus.mongodb.database` | - | Database for Panache entities that have no `@MongoEntity(database=...)` and no resolver. Required by Panache otherwise |
| `quarkus.mongodb.credentials.username` | - | Login user. Env var: `QUARKUS_MONGODB_CREDENTIALS_USERNAME` |
| `quarkus.mongodb.credentials.password` | - | Login password. Set it from an env var or secret, not in the file. Env var: `QUARKUS_MONGODB_CREDENTIALS_PASSWORD` |
| `quarkus.mongodb.credentials.auth-mechanism` | - | Forces an auth mechanism. Default lets the driver pick the most secure one for the server |
| `quarkus.mongodb.tls` | `false` | Connect with TLS using the default TLS settings |
| `quarkus.mongodb.tls-configuration-name` | - | Use a named TLS registry configuration `quarkus.tls.<name>.*`. Enables TLS |
| `quarkus.mongodb.max-pool-size` | - | Upper bound of pooled connections |
| `quarkus.mongodb.server-selection-timeout` | - | How long an operation waits for a usable server |
| `quarkus.mongodb.read-preference` | - | `primary`, `primaryPreferred`, `secondary`, `secondaryPreferred`, or `nearest` |
| `quarkus.mongodb.write-concern.w` | - | Write acknowledgement, such as `majority` |
| `quarkus.mongodb.health.enabled` | `true` | Publishes the readiness check when `quarkus-smallrye-health` is present (build time) |
| `quarkus.mongodb.health.database` | `admin` | Database used by the readiness check (run time) |
| `quarkus.mongodb.metrics.enabled` | `false` | Publishes connection pool metrics when a metrics extension is present (build time) |
| `quarkus.mongodb.tracing.enabled` | `false` | Sends driver command spans when `quarkus-opentelemetry` is present (build time) |
| `quarkus.mongodb.tracing.command-detail-level` | `off` | `off`, `sanitized`, or `full`. `full` can expose data in traces (run time) |
| `quarkus.mongodb.devservices.enabled` | - | Explicitly enables or disables Dev Services (build time) |
| `quarkus.mongodb.devservices.shared` | `true` | Reuses a running container labelled with the service name in dev mode (build time) |
| `quarkus.mongodb.devservices.service-name` | `mongodb` | Label value for shared containers (build time) |
| `quarkus.mongodb.devservices.image-name` | set by Quarkus | Tests need the MongoDB version of production (build time) |
| `quarkus.mongodb.active` | `true` | Set `false` to disable a client at run time. Also valid for named clients (`quarkus.mongodb.<name>.active`) |

## Connection and credentials

Set the connection in the production profile. In dev mode and tests, Dev Services then provide the server, also for named clients:

```properties
%prod.quarkus.mongodb.connection-string=mongodb://mongo1:27017,mongo2:27017/?replicaSet=rs0
quarkus.mongodb.database=fruits
```

- Transactions need a replica set. A single standalone server rejects them.
- `connection-string` accepts the standard MongoDB URI syntax, including options such as `replicaSet`.
- Panache ignores a database name in the path of the connection string. Set `quarkus.mongodb.database`.

Credentials from environment variables:

```properties
%prod.quarkus.mongodb.connection-string=mongodb://mongo.example.com:27017
%prod.quarkus.mongodb.credentials.username=${MONGODB_USER}
%prod.quarkus.mongodb.credentials.password=${MONGODB_PASSWORD}
quarkus.mongodb.database=fruits
```

Named clients:

```properties
%prod.quarkus.mongodb.users.connection-string=mongodb://mongo2:27017
quarkus.mongodb.users.database=userdb
%prod.quarkus.mongodb.inventory.connection-string=mongodb://mongo3:27017
quarkus.mongodb.inventory.database=invdb
```

A named client is inactive only when its `active` property is `false`. Without `connection-string` or `hosts` it stays active, and `hosts` falls back to `127.0.0.1:27017`.

## TLS

```properties
quarkus.tls.mongo.trust-store.pem.certs=certa.pem,certb.pem
quarkus.mongodb.tls-configuration-name=mongo
```

To accept certificates whose hostnames do not match, set hostname verification in the TLS registry entry:

```properties
quarkus.tls.mongo.hostname-verification-algorithm=NONE
quarkus.mongodb.tls-configuration-name=mongo
```

`quarkus.mongodb.tls-insecure` is deprecated. Use the TLS registry setting above.

## SRV record resolution

Quarkus resolves `mongodb+srv://` URLs with its own DNS client, because JNDI is disabled by default. If that client cannot resolve the SRV records in your network, switch back to the JNDI lookup of the driver:

```properties
quarkus.naming.enable-jndi=true
quarkus.class-loading.removed-resources."io.quarkus\:quarkus-mongodb-client"=META-INF/services/com.mongodb.spi.dns.DnsClientProvider
```

## Dev Services

```properties
quarkus.mongodb.devservices.enabled=false
```

Dev Services starts a single-node replica set when neither `connection-string` nor `hosts` is set. Keep production settings in a profile so dev mode does not change them:

```properties
%prod.quarkus.mongodb.connection-string=${MONGODB_URL}
```

Shared container settings:

```properties
quarkus.mongodb.devservices.shared=false
quarkus.mongodb.devservices.service-name=fruits-mongodb
```

## Health, metrics, and tracing

```properties
quarkus.mongodb.metrics.enabled=true
quarkus.mongodb.tracing.enabled=true
quarkus.mongodb.tracing.command-detail-level=sanitized
```

- Health needs `quarkus-smallrye-health`. Metrics need a metrics extension such as `quarkus-micrometer`. Tracing needs `quarkus-opentelemetry`.
- `full` detail includes document contents in spans. Use it only in development.
- Build-time properties in this group need a rebuild to change.

For the endpoints and signal setup, see [../observability-health/README.md](../observability-health/README.md), [../observability-metrics/README.md](../observability-metrics/README.md), and [../observability-tracing/README.md](../observability-tracing/README.md).

## Liquibase

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.liquibase-mongodb.migrate-at-start` | `false` | Run changelogs when the application starts (run time) |
| `quarkus.liquibase-mongodb.change-log` | `db/changeLog.xml` | Changelog path on the classpath (build time) |
| `quarkus.liquibase-mongodb.validate-on-migrate` | `true` | Runs `validate()` before `update()`. Only used when `migrate-at-start` is `true` (run time) |
| `quarkus.liquibase-mongodb.clean-at-start` | `false` | Calls `dropAll()` at startup before any migration. Destructive (run time) |
| `quarkus.liquibase-mongodb.contexts` | - | Changesets to run by context (run time) |
| `quarkus.liquibase-mongodb.labels` | - | Changesets to run by label (run time) |
| `quarkus.liquibase-mongodb.mongo-client-name` | - | Named MongoDB client to migrate. Default is the default client (run time) |
| `quarkus.liquibase-mongodb.enabled` | `true` | Disables the extension (run time) |

```properties
quarkus.mongodb.database=fruits
quarkus.liquibase-mongodb.migrate-at-start=true
```

Multiple clients use the same prefix as the MongoDB client:

```properties
quarkus.liquibase-mongodb.users.change-log=db/users.xml
quarkus.liquibase-mongodb.users.migrate-at-start=true
quarkus.mongodb.users.database=users

quarkus.liquibase-mongodb.inventory.change-log=db/inventory.xml
quarkus.liquibase-mongodb.inventory.migrate-at-start=true
quarkus.mongodb.inventory.database=inventory
```

A named Liquibase entry migrates nothing unless its `change-log` is set. Startup still succeeds, so check the collections.

Liquibase migrates the database named by `quarkus.mongodb.database`, or by `quarkus.mongodb.<name>.database` for a named client. Without that property, it uses the database in the path of the connection string.

On Kubernetes, the generated manifests include an init Job that runs the migration. Disable it with `quarkus.kubernetes.init-task-defaults.enabled=false`. See [../kubernetes/README.md](../kubernetes/README.md).

## See Also

- [../dev-services/README.md](../dev-services/README.md) - Dev Services behavior shared by all extensions
- [../configuration/README.md](../configuration/README.md) - profiles, config sources, and secrets
- [../observability-health/README.md](../observability-health/README.md) - Health endpoints and checks
- [../observability-metrics/README.md](../observability-metrics/README.md) - Metrics registries and endpoints
- [../observability-tracing/README.md](../observability-tracing/README.md) - Trace export and sampling
- [../kubernetes/README.md](../kubernetes/README.md) - Init Jobs in the generated manifests
