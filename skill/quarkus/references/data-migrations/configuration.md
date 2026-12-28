# Quarkus Data Migrations Configuration Reference

Use this file for high-value Flyway and Liquibase settings in Quarkus.

## High-value Flyway properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.flyway.enabled` | `true` | Flyway should be disabled during the build; Flyway beans are not created (build time) |
| `quarkus.flyway.active` | datasource active flag | Flyway should be skipped for a specific datasource at runtime |
| `quarkus.flyway.migrate-at-start` | `false` | The app should apply pending migrations during startup |
| `quarkus.flyway.validate-at-start` | `false` | Startup should fail fast when migration history does not match scripts |
| `quarkus.flyway.validate-on-migrate` | `true` | Validation should run as part of each migration |
| `quarkus.flyway.repair-at-start` | `false` | History metadata must be repaired before migrate runs |
| `quarkus.flyway.baseline-on-migrate` | `false` | You are onboarding an existing non-empty schema into Flyway |
| `quarkus.flyway.baseline-at-start` | `false` | Startup should run baseline automatically; works even on an empty schema |
| `quarkus.flyway.baseline-version` | - | The initial baseline version should be explicit for an existing schema |
| `quarkus.flyway.baseline-description` | - | The baseline row should use an explicit label |
| `quarkus.flyway.locations` | `db/migration` | Migrations live in custom classpath packages or `filesystem:` directories (build time) |
| `quarkus.flyway.schemas` | - | Flyway should manage one or more explicit schemas |
| `quarkus.flyway.table` | - | The schema history table needs a custom name (Flyway default is `flyway_schema_history`) |
| `quarkus.flyway.out-of-order` | `false` | Out-of-order migrations are deliberately allowed |
| `quarkus.flyway.clean-at-start` | `false` | Dev/test should rebuild schema from migrations on every restart |
| `quarkus.flyway.clean-disabled` | `false` | Clean operations must be blocked for safety |
| `quarkus.flyway.ignore-missing-migrations` | `false` | History entries absent from configured locations should be ignored instead of failing validation |
| `quarkus.flyway.ignore-future-migrations` | `false` | History entries newer than configured migrations should be ignored instead of failing validation |

## High-value Liquibase properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.liquibase.enabled` | `true` | Liquibase should be disabled entirely at runtime |
| `quarkus.liquibase.migrate-at-start` | `false` | Pending changeSets should run during startup |
| `quarkus.liquibase.validate-on-migrate` | `true` | Applied changeSets should be validated when migrating (only used when `migrate-at-start` is true) |
| `quarkus.liquibase.clean-at-start` | `false` | Dev/test should drop and rebuild schema on restart |
| `quarkus.liquibase.change-log` | `db/changeLog.xml` | The root change log lives elsewhere (build time) |
| `quarkus.liquibase.search-path` | - | Change logs are resolved from a filesystem search path (build time) |
| `quarkus.liquibase.contexts` | - | Only changeSets matching these contexts should run |
| `quarkus.liquibase.labels` | - | Only changeSets matching these label expressions should run |
| `quarkus.liquibase.database-change-log-table-name` | `DATABASECHANGELOG` | The history table needs a custom name |
| `quarkus.liquibase.database-change-log-lock-table-name` | `DATABASECHANGELOGLOCK` | The lock table needs a custom name |
| `quarkus.liquibase.default-schema-name` | - | Liquibase should use an explicit default schema |
| `quarkus.liquibase.liquibase-schema-name` | - | Liquibase tables should live in a specific schema |
| `quarkus.liquibase.username` | - | Migration should connect with a different username |
| `quarkus.liquibase.password` | - | Migration should connect with a different password |
| `quarkus.liquibase.secure-parsing` | `true` | Secure parsing should be relaxed for trusted change logs |
| `quarkus.liquibase.change-log-parameters."parameter-name"` | - | Change logs should read external parameters |

## Automatic startup migration

```properties
quarkus.flyway.migrate-at-start=true
quarkus.flyway.validate-at-start=true
```

This is the simplest Quarkus-first setup for local development and many small services. For Liquibase, `quarkus.liquibase.migrate-at-start=true` is enough, because it validates applied changeSets by default. For Flyway, `quarkus.flyway.connect-retries` sets how many times a failed connection is retried, and `connect-retries-interval` defaults to 120 seconds.

## Baseline existing schemas (Flyway)

```properties
quarkus.flyway.migrate-at-start=true
quarkus.flyway.baseline-on-migrate=true
quarkus.flyway.baseline-version=1.0.0
quarkus.flyway.baseline-description=Initial production baseline
```

- `baseline-on-migrate` takes effect only while migrations run, so it needs `migrate-at-start=true` or a call to `flyway.migrate()`. On a non-empty schema without a history table it marks everything up to `baseline-version` as applied and then runs the newer scripts. It is ignored when the history table exists or the schema is empty.
- `quarkus.flyway.baseline-at-start=true` is a separate step that writes only the baseline at startup, also on an empty schema. It runs no migrations and is ignored when the history table exists.

## Repair and validation on startup (Flyway)

```properties
quarkus.flyway.repair-at-start=true
quarkus.flyway.validate-at-start=true
```

Use `repair-at-start` sparingly. It is a recovery tool, not a normal steady-state setting. `quarkus.flyway.validate-at-start.clean-on-validation-error=true` cleans the schema when startup validation fails; keep it out of production.

## Custom locations and schemas

```properties
quarkus.flyway.locations=db/migration,db/common
quarkus.flyway.schemas=app,app_audit
quarkus.flyway.table=app_flyway_history
```

When `schemas` is set, the first schema becomes the default managed schema and holds the history table. `quarkus.flyway.create-schemas` defaults to `true`, so Flyway creates missing schemas listed in `schemas`.

For Liquibase, set the root change log and schema explicitly:

```properties
quarkus.liquibase.change-log=db/changelogs/root.xml
quarkus.liquibase.default-schema-name=app
quarkus.liquibase.liquibase-schema-name=app_liquibase
```

`default-schema-name` overrides the connection's default schema; `liquibase-schema-name` places the `DATABASECHANGELOG` and lock tables in a specific schema.

## Liquibase contexts and labels

```properties
quarkus.liquibase.contexts=dev,test
quarkus.liquibase.labels=schema-v2
```

Both lists are case-sensitive; labels are expressions. Only matching changeSets execute. Programmatic calls must pass `liquibaseFactory.createContexts()` and `createLabels()`; see [./api.md](./api.md).

## Named datasource configuration

Flyway keys follow the datasource name:

```properties
quarkus.datasource.users.db-kind=postgresql
%prod.quarkus.datasource.users.jdbc.url=jdbc:postgresql://db.example.com:5432/users
%prod.quarkus.datasource.users.username=users
%prod.quarkus.datasource.users.password=${USERS_DB_PASSWORD}

quarkus.flyway.users.locations=db/users
quarkus.flyway.users.migrate-at-start=true
quarkus.flyway.users.schemas=users_app
```

Liquibase uses the same datasource-name prefix:

```properties
quarkus.liquibase.users.change-log=db/users.xml
quarkus.liquibase.users.migrate-at-start=true
quarkus.liquibase.users.default-schema-name=users_app
```

The general shape is `quarkus.flyway.<datasource-name>.<property>` for Flyway and `quarkus.liquibase.<datasource-name>.<property>` for Liquibase.

Without configuration, both tools are set up for every datasource using the default settings. Flyway defaults `quarkus.flyway.active` to the datasource's active flag; set `quarkus.flyway.<name>.active=false` to skip Flyway for one datasource at runtime. `quarkus.liquibase.enabled=false` disables Liquibase globally; `quarkus.flyway.enabled=false` disables Flyway at build time.

## Separate credentials and externalized settings

Both tools use the datasource connection and credentials by default. Override them when migrations run as a dedicated user. Keep the settings in the production profile, because the Dev Services database does not have this user:

```properties
# Flyway
%prod.quarkus.flyway.jdbc-url=jdbc:postgresql://db.example.com:5432/app
%prod.quarkus.flyway.username=app_migrator
%prod.quarkus.flyway.password=${DB_MIGRATION_PASSWORD}

# Liquibase
%prod.quarkus.liquibase.username=app_migrator
%prod.quarkus.liquibase.password=${DB_MIGRATION_PASSWORD}
```

Flyway uses the datasource URL unless `quarkus.flyway.jdbc-url` is set. With a `jdbc-url` you must also set `quarkus.flyway.username` and `quarkus.flyway.password`, otherwise startup fails. Liquibase overrides only the datasource username and password. Both accept standard Quarkus configuration expressions or environment variables such as `QUARKUS_FLYWAY_PASSWORD` and `QUARKUS_LIQUIBASE_PASSWORD`; see [../configuration/README.md](../configuration/README.md) for secret sources.

Use `quarkus.flyway.placeholders."placeholder-key"` and `quarkus.liquibase.change-log-parameters."parameter-name"` to pass environment-specific values into SQL or change logs. Liquibase `secure-parsing` defaults to `true`; leave it enabled unless trusted change logs are rejected.

## Dev/test cleanup profile

```properties
%dev.quarkus.flyway.clean-at-start=true
%test.quarkus.flyway.clean-at-start=true
%prod.quarkus.flyway.clean-at-start=false

%dev.quarkus.liquibase.clean-at-start=true
%test.quarkus.liquibase.clean-at-start=true
%prod.quarkus.liquibase.clean-at-start=false
```

Use profiles so destructive cleanup never leaks into production.

## Reactive datasource note

Flyway and Liquibase use JDBC internally. If the application otherwise uses reactive SQL clients, configure the same datasource for JDBC as well and include both the JDBC driver extension needed by the migration tool and the reactive client extension.

## Native image notes

Both extensions discover classpath migrations and change logs at build time, register those resources (including included change log files), and register needed reflective classes for native images. Keep Flyway SQL or Java migrations and Liquibase change logs under `src/main/resources`. Flyway `filesystem:` locations are read from the runtime filesystem and are not embedded; Liquibase native images read change logs only from embedded classpath resources, so avoid `search-path` and keep change logs under `src/main/resources`.

## Kubernetes init-job note

When generating Kubernetes or OpenShift manifests, Quarkus can externalize Flyway or Liquibase startup into an initialization `Job` and a wait init container, so every replica does not run migrations itself. Disable the default behavior globally only when your rollout process already handles migrations elsewhere:

```properties
quarkus.kubernetes.init-task-defaults.enabled=false
quarkus.openshift.init-task-defaults.enabled=false

# Disable one task instead
quarkus.kubernetes.init-tasks.flyway.enabled=false
quarkus.kubernetes.init-tasks.liquibase.enabled=false
```

Do not change `quarkus.kubernetes.name` while init tasks are in use. The Pods would wait for a Job that does not exist. For this and for the generated resources, see [../kubernetes/patterns.md](../kubernetes/patterns.md#pattern-run-a-database-migration-before-the-rollout).

## See Also

- [./api.md](./api.md) - Dependency setup, `Flyway` and `LiquibaseFactory` injection, and customizers
- [./patterns.md](./patterns.md) - Practical configuration combinations by environment
- [../configuration/README.md](../configuration/README.md) - Profiles and deployment-specific property organization
- [../kubernetes/README.md](../kubernetes/README.md) - Init Jobs that run a migration before a rollout
