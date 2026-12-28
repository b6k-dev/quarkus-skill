# Quarkus Reactive Data Configuration Reference

Use this file for reactive datasource URLs, pool settings, persistence unit switches, and Dev Services behavior for Hibernate Reactive and reactive SQL clients.

## Key point

Hibernate Reactive and reactive SQL clients share the `quarkus.datasource.*` configuration model. Use `quarkus.datasource.reactive.*` for the reactive connection URL and pool, and `quarkus.hibernate-orm.*` for shared mapping and persistence unit settings. Reactive pools are separate from JDBC connection pools.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.datasource.db-kind` | - | Selecting the database family (build time) |
| `quarkus.datasource.reactive.url` | - | Pointing the reactive client at the database; list syntax configures multiple hosts |
| `quarkus.datasource.username` | - | Providing database credentials |
| `quarkus.datasource.password` | - | Providing database credentials |
| `quarkus.datasource.reactive.max-size` | `20` | Tuning the maximum reactive pool size |
| `quarkus.datasource.reactive.idle-timeout` | `no timeout` | Closing idle connections after a period |
| `quarkus.datasource.reactive.max-lifetime` | `no timeout` | Recycling connections, for example with time-limited credentials |
| `quarkus.datasource.reactive.cache-prepared-statements` | `true for PostgreSQL/MySQL/MariaDB/Db2, false otherwise` | Disabling client-side prepared statement caching when it causes issues |
| `quarkus.datasource.reactive.reconnect-attempts` | `0` | Retrying initial pool connections |
| `quarkus.datasource.reactive.reconnect-interval` | `1S` | Setting the delay between connection retries |
| `quarkus.datasource.reactive.postgresql.pipelining-limit` | - | Limiting PostgreSQL pipelining; the Vert.x default is 256 commands |
| `quarkus.datasource.reactive.mysql.pipelining-limit` | - | Enabling MySQL pipelining; the Vert.x default of 1 disables it |
| `quarkus.datasource.reactive.postgresql.ssl-mode` | `disable` | Requiring or verifying PostgreSQL TLS |
| `quarkus.datasource.reactive.mysql.ssl-mode` | `disabled` | Requiring or verifying MySQL TLS |
| `quarkus.datasource.reactive.postgresql.use-layer7-proxy` | `false` | Working behind a level 7 proxy that breaks prepared statement session affinity |
| `quarkus.datasource.reactive.shared` | `false` | Sharing one pool between datasources |
| `quarkus.datasource.active` | Unset; the pool is active when `reactive.url` is set | Deactivating a datasource at runtime; `false` also deactivates the JDBC pool of the same name |
| `quarkus.datasource.health.enabled` | `true` | Controlling datasource health checks when SmallRye Health is present (build time) |
| `quarkus.datasource.metrics.enabled` | `false` | Publishing datasource metrics when a metrics extension is present (build time) |
| `quarkus.hibernate-orm.jdbc.enabled` | inferred from JDBC datasource availability | Disabling the blocking Hibernate ORM instance for a persistence unit (build time) |
| `quarkus.hibernate-orm.reactive.enabled` | inferred from reactive datasource availability | Disabling the reactive Hibernate Reactive instance for a persistence unit (build time) |
| `quarkus.hibernate-orm.schema-management.strategy` | `none` | Creating, updating, or recreating schema in development and tests; Dev Services overrides this to `drop-and-create` when no other schema manager is present |

## Named persistence units

Named units use the same keys under `quarkus.hibernate-orm."<name>".*` and `quarkus.datasource."<name>".*`. Each unit points at its datasource and declares its entity packages:

```properties
quarkus.hibernate-orm.packages=com.acme.orders

quarkus.datasource."users".db-kind=postgresql
%prod.quarkus.datasource."users".reactive.url=postgresql://db.example.com:5432/users
%prod.quarkus.datasource."users".username=users
%prod.quarkus.datasource."users".password=${USERS_DB_PASSWORD}
quarkus.hibernate-orm."users".datasource=users
quarkus.hibernate-orm."users".packages=com.acme.users
```

- Once a named unit declares packages, the default unit needs `quarkus.hibernate-orm.packages` too. Otherwise it is not created, and the build fails when code injects its session.
- A package includes its subpackages. `com.acme` for one unit and `com.acme.users` for another would put the same Panache entity into both, which fails the build.

## Minimal Hibernate Reactive setup

```properties
quarkus.datasource.db-kind=postgresql

%prod.quarkus.datasource.reactive.url=postgresql://db.example.com:5432/app
%prod.quarkus.datasource.username=app
%prod.quarkus.datasource.password=${DB_PASSWORD}
```

Keep connection settings under `%prod.` when Dev Services should supply the database in dev and test modes. Dev Services start automatically for dev and test unless connection configuration is set explicitly. Hibernate Reactive uses the reactive URL, not `quarkus.datasource.jdbc.url`.

## Reactive URL formats

| Database | URL scheme and shape |
|----------|----------------------|
| PostgreSQL | `postgresql://host:5432/database` or `postgres://host:5432/database` |
| MySQL or MariaDB | `mysql://host:3306/database` |
| Microsoft SQL Server | `sqlserver://host:1433/database` |
| IBM Db2 | `db2://host:50000/database` |
| Oracle | `oracle:thin:@host:1521/service` (EZConnect) or `oracle:thin:@alias` (TNS) |

Multiple PostgreSQL or MySQL hosts can be supplied as a comma-separated list or with indexed properties. The pool uses round-robin load balancing when it establishes connections.

```properties
%prod.quarkus.datasource.reactive.url=postgresql://host1:5432/app,postgresql://host2:5432/app
```

## Reactive SQL client with a named datasource

```properties
quarkus.datasource.db-kind=postgresql
%prod.quarkus.datasource.reactive.url=postgresql://db.example.com:5432/app
%prod.quarkus.datasource.username=app
%prod.quarkus.datasource.password=${DB_PASSWORD}

quarkus.datasource."reporting".db-kind=postgresql
%prod.quarkus.datasource."reporting".reactive.url=postgresql://db.example.com:5432/reporting
%prod.quarkus.datasource."reporting".username=reporter
%prod.quarkus.datasource."reporting".password=${REPORTING_DB_PASSWORD}
```

Inject the default client without a qualifier and a named client with `@ReactiveDataSource("reporting")`.

## Pool tuning and pipelining

```properties
quarkus.datasource.reactive.max-size=40
quarkus.datasource.reactive.idle-timeout=10M
quarkus.datasource.reactive.max-lifetime=60M
```

PostgreSQL pipelines up to 256 commands per connection by default. For MySQL, pipelining is off until you set a limit above 1, for example `quarkus.datasource.reactive.mysql.pipelining-limit=256`.

## Unix domain sockets

Only PostgreSQL and MariaDB/MySQL support Unix domain sockets, and native transport must be enabled.

```properties
%prod.quarkus.datasource.reactive.url=postgresql://:5432/app?host=/var/run/postgresql
```

```properties
%prod.quarkus.datasource.reactive.url=mysql:///app?host=/var/run/mysqld/mysqld.sock
```

For PostgreSQL, the path is the socket directory and the port is the port in the `.s.PGSQL.<port>` file name. For MySQL, pass the full socket path as the `host` query parameter.

## Hibernate ORM and Hibernate Reactive together

Add the JDBC driver and Hibernate ORM extensions alongside Hibernate Reactive and the reactive driver, then configure both URLs:

```properties
quarkus.datasource.db-kind=postgresql
%prod.quarkus.datasource.username=app
%prod.quarkus.datasource.password=${DB_PASSWORD}
%prod.quarkus.datasource.reactive.url=postgresql://db.example.com:5432/app
%prod.quarkus.datasource.jdbc.url=jdbc:postgresql://db.example.com:5432/app
```

When a JDBC driver is present but only Hibernate Reactive should start, disable the blocking ORM instance:

```properties
quarkus.hibernate-orm.jdbc.enabled=false
```

When a reactive client is present but only blocking Hibernate ORM should start, disable the reactive instance:

```properties
quarkus.hibernate-orm.reactive.enabled=false
```

For named persistence units, use `quarkus.hibernate-orm."<name>".jdbc.enabled` and `quarkus.hibernate-orm."<name>".reactive.enabled`.

## TLS

The reactive client does not use TLS by default. Set `ssl-mode` under the database key (`quarkus.datasource.reactive.postgresql.ssl-mode` or `quarkus.datasource.reactive.mysql.ssl-mode`).

- `prefer` falls back to plain text without an error when the server refuses TLS. Use `require`, `verify-ca`, or `verify-full` to fail instead.
- `require` still needs a trusted certificate, or `quarkus.datasource.reactive.trust-all=true`. Otherwise the handshake fails.
- `verify-ca` checks the certificate chain but accepts a host name that does not match the certificate.
- `verify-full` also checks the host name. It needs `hostname-verification-algorithm=HTTPS`, otherwise startup fails.

Recommended for production, with the CA certificate in PEM format:

```properties
%prod.quarkus.datasource.reactive.url=postgresql://db.example.com:5432/app
%prod.quarkus.datasource.reactive.postgresql.ssl-mode=verify-full
%prod.quarkus.datasource.reactive.hostname-verification-algorithm=HTTPS
%prod.quarkus.datasource.reactive.trust-certificate-pem.certs=/etc/app/certs/db-ca.pem
```

## Driver options without a Quarkus property

Use `quarkus.datasource.reactive.additional-properties."<property-key>"` for driver properties that have no Quarkus configuration property. For arbitrary pool wiring in code, implement the database-specific `*PoolCreator` bean described in [api.md](./api.md#custom-pool-creation).

## See Also

- [api.md](./api.md) - Reactive APIs and custom pool creation
- [patterns.md](./patterns.md) - Configuration combined with working code
- [../data-datasources/README.md](../data-datasources/README.md) - Common datasource properties, credentials providers, and JDBC pools
- [../data-orm/configuration.md](../data-orm/configuration.md) - Shared Hibernate ORM configuration
