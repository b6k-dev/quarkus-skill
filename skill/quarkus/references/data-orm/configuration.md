# Quarkus Data ORM Configuration Reference

Use this file for high-value Hibernate ORM settings that matter in standard Quarkus applications.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.hibernate-orm.schema-management.strategy` | `none` | You need Quarkus/Hibernate to create, update, validate, or ignore schema changes; Dev Services set `drop-and-create` when they manage the datasource |
| `quarkus.hibernate-orm.sql-load-script` | `import.sql` in `dev`/`test`, `no-file` otherwise (build time) | Seed SQL should load automatically or be disabled explicitly |
| `quarkus.datasource.db-version` | - | Hibernate should target the actual database version for better SQL (build time) |
| `quarkus.hibernate-orm.dialect` | selected automatically for supported databases | You use an unsupported database or need a non-default dialect (build time) |
| `quarkus.hibernate-orm.database.version-check.enabled` | `false` when `start-offline` is `true`, otherwise `true` | Startup should skip version validation because DB reachability is limited |
| `quarkus.hibernate-orm.database.start-offline` | `false` | The database is not reachable at startup; see [../data-orm-advanced/README.md](../data-orm-advanced/README.md) |
| `quarkus.hibernate-orm.persistence-xml.ignore` | `false` | A stray `persistence.xml` is on the classpath and Quarkus config should win (build time) |
| `quarkus.hibernate-orm.fetch.batch-size` | `16` | Lazy collections and entities should load in batches of IDs instead of one query each (build time) |
| `quarkus.hibernate-orm.jdbc.statement-batch-size` | - | Inserts, updates, and deletes should be sent to the database in batches (build time) |
| `quarkus.hibernate-orm.request-scoped.enabled` | `true` | Reads without a transaction must fail instead of using a request-scoped session |
| `quarkus.hibernate-orm.mapping.format.global` | `fail` | Entities have JSON or XML columns (build time) |
| `quarkus.hibernate-orm.mapping.timezone.default-storage` | `default` | `OffsetDateTime` and `ZonedDateTime` storage must change (build time) |
| `quarkus.hibernate-orm.physical-naming-strategy` | - | Table and column names must follow a rule such as `snake_case`, see [Table and column names](#table-and-column-names) (build time) |
| `quarkus.hibernate-orm.log.sql` | `false` | SQL statements should be logged, for example in dev (run time) |
| `quarkus.hibernate-orm.log.bind-parameters` | `false` | Bind values should appear in the SQL log; not for production (build time) |
| `quarkus.hibernate-orm.statistics` | - | Hibernate collects statistics, for example statement counts in tests (build time) |
| `quarkus.hibernate-orm.validation.mode` | `auto` | Bean Validation constraints must be checked or applied to DDL differently (build time) |

## Schema management strategy

```properties
%dev.quarkus.hibernate-orm.schema-management.strategy=drop-and-create
%dev-with-data.quarkus.hibernate-orm.schema-management.strategy=update
```

Values: `none`, `create`, `drop-and-create`, `drop`, `update`, `validate`.

- `drop-and-create` - rebuild schema on startup; best for clean dev loops.
- `update` - best-effort schema update; acceptable for development, not production.
- `validate` - verify schema matches mappings without changing it.
- `none` - no schema action; the default outside Dev Services.

Dev Services set `drop-and-create` only when all of these are true:

- The app sets no schema-management strategy and no `quarkus.datasource.username`.
- `quarkus.hibernate-orm.database.start-offline` is not `true`.
- No migration tool manages the datasource, that is, there is no Flyway migration file and no Liquibase extension.

Set `drop-and-create` in `%test` as well when tests use an explicit `quarkus.datasource.jdbc.url`, because Dev Services are not used then and the default is `none`.

## Table and column names

By default, Hibernate uses the class and field names. On PostgreSQL, `CustomerOrder.createdAt` becomes `customerorder.createdat`. For a schema with names such as `customer_order.created_at`, set the strategy once instead of `@Column` on every field:

```properties
quarkus.hibernate-orm.physical-naming-strategy=org.hibernate.boot.model.naming.PhysicalNamingStrategySnakeCaseImpl
```

It also applies to names in `@Table`, `@Column`, and `@JoinColumn`.

## SQL seed loading

```properties
%dev.quarkus.hibernate-orm.sql-load-script=import-dev.sql
```

The default is `import.sql` in `dev` and `test` and `no-file` otherwise. Pass a comma-separated list to load several files in order.

## Database version

```properties
quarkus.datasource.db-kind=postgresql
quarkus.datasource.db-version=16.3
```

Set `quarkus.datasource.db-version` to the lowest database version the application will connect to. Startup fails when the database is older than the configured version. Without it, the dialect targets the minimum supported version of the database.

## Explicit dialect only when needed

```properties
quarkus.datasource.db-kind=postgresql
quarkus.hibernate-orm.dialect=Cockroach
quarkus.datasource.db-version=25.1
```

For mainstream supported databases, let Quarkus infer the dialect. Set `quarkus.hibernate-orm.dialect` only for unsupported databases or intentional overrides.

## JSON and XML columns

```properties
quarkus.hibernate-orm.mapping.format.global=ignore
```

Without this, startup fails for a JSON column when Jackson is on the classpath and no `@JsonFormat` `FormatMapper` is registered, even with default Jackson settings. An XML column fails the same way without an `@XmlFormat` mapper. `ignore` keeps Hibernate's own format handling; a custom mapper replaces it. See [api.md](./api.md#json-columns).

## Batching and fetching

```properties
quarkus.hibernate-orm.jdbc.statement-batch-size=20
quarkus.hibernate-orm.fetch.batch-size=50
```

Batching applies to statements of the same kind that Hibernate sends in one flush. `fetch.batch-size` controls how many lazy collections or proxies load in one query.

## Important default behavior

- Dialect is usually inferred from the datasource.
- ORM configuration is usually done in `application.properties`, not `persistence.xml`.
- Do not mix `persistence.xml` with `quarkus.hibernate-orm.*` properties. A build-time property stops the build, and runtime properties such as `schema-management.strategy` are ignored with only an INFO message.

Keep the explicit configuration surface small: set schema strategy, SQL loading, and database version first, then add dialect overrides only for real edge cases. Production defaults are `none` for the schema and `no-file` for SQL loading; leave them unchanged, and use `drop-and-create` or `update` only in `dev` and `test`.

## See Also

- [../data-orm-advanced/README.md](../data-orm-advanced/README.md) - Several persistence units, multitenancy, and offline startup
