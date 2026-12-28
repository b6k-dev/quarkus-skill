# Quarkus Data Migrations Usage Patterns

Use these patterns for repeatable Flyway and Liquibase workflows in Quarkus.

## Pattern: Start local development with Dev Services and Flyway

When to use:

- You want a disposable local database and schema managed from SQL migrations.

Setup:

```properties
quarkus.datasource.db-kind=postgresql
quarkus.flyway.migrate-at-start=true
%dev.quarkus.flyway.clean-at-start=true
```

Workflow:

1. Add `quarkus-flyway` and the JDBC driver extension.
2. Create `src/main/resources/db/migration/V1__init.sql`. For entities with a generated id, the script must also create the sequence that Hibernate reads (see [../data-orm/gotchas.md](../data-orm/gotchas.md#sequences)).
3. Run `quarkus dev`.
4. Let Dev Services start the database container and Flyway apply the scripts.

Why this works well:

- You get reproducible schema bootstrapping without hand-managed local SQL.
- In dev mode Quarkus automatically restarts when an existing Flyway migration script changes; with `%dev.quarkus.flyway.clean-at-start=true` the modified migration runs again.

For Liquibase, use `quarkus.liquibase.migrate-at-start=true`, `%dev.quarkus.liquibase.clean-at-start=true`, and a change log at `src/main/resources/db/changeLog.xml`.

## Pattern: Transition from Hibernate-generated schema to Flyway

When to use:

- Early development used Hibernate schema generation and you now need durable migrations.

Recommended handoff:

1. Keep Hibernate schema generation only long enough to stabilize the first model.
2. In dev mode, open the Dev UI Flyway pane, click `Datasources`, then `Create Initial Migration` to generate `V1.0.0__{appname}.sql` from the Hibernate schema.
3. Review the script and the generated settings: `baseline-on-migrate`, `migrate-at-start`, and `%dev`/`%test` `clean-at-start`. The script must cover every entity: once a migration file exists, Quarkus no longer creates the tables from the entities in Dev Services databases.
4. For later entity changes, use `Generate Migration File` in the Flyway pane to create a draft migration, then review it before committing.
5. Move production-facing environments to `quarkus.hibernate-orm.schema-management.strategy=none` or `validate`.

Reasoning:

- Hibernate is convenient for exploration.
- Flyway is the safer long-term source of truth for shared environments.

For Liquibase, author changeSets for the same initial schema and enable `quarkus.liquibase.migrate-at-start=true`.

## Pattern: Additive schema evolution with versioned SQL

When to use:

- You are shipping a normal schema change to an existing application.

Example:

`V2__add_registered_at_column.sql`

```sql
ALTER TABLE person ADD COLUMN registered_at TIMESTAMP;
UPDATE person SET registered_at = CURRENT_TIMESTAMP WHERE registered_at IS NULL;
ALTER TABLE person ALTER COLUMN registered_at SET NOT NULL;
```

Workflow:

1. Create a new `V...__description.sql` file.
2. Make the change additive first when possible.
3. Backfill data explicitly if the new constraint depends on it.
4. Run the app or tests against a fresh database and an upgraded database.
5. Commit the new migration without changing older files.

Prefer forward-only migrations. If a change is risky, split it into multiple smaller versions.

For Liquibase, add a new changeSet with a new `id` and `author` instead of editing an applied changeSet, and keep changes forward-only.

## Pattern: Select Liquibase changeSets per environment

When to use:

- ChangeSets should run only in selected environments or releases.

Example:

```properties
%dev.quarkus.liquibase.contexts=dev
%test.quarkus.liquibase.contexts=test
%prod.quarkus.liquibase.labels=release
```

Guidelines:

- Configure values per profile instead of editing changeSet filters for each environment.
- When you run Liquibase from code, pass the factory-created contexts and labels; otherwise the filters above are ignored. See [./api.md](./api.md).

## Pattern: Organize multiple datasource migrations

When to use:

- Separate datasources own separate schemas and lifecycle.

Example layout:

```text
src/main/resources/
  db/default/V1__init.sql
  db/users/V1__init.sql
  db/inventory/V1__init.sql
```

Example config:

```properties
quarkus.flyway.locations=db/default
quarkus.flyway.users.locations=db/users
quarkus.flyway.inventory.locations=db/inventory

quarkus.flyway.migrate-at-start=true
quarkus.flyway.users.migrate-at-start=true
quarkus.flyway.inventory.migrate-at-start=true
```

Liquibase equivalent:

```properties
quarkus.liquibase.change-log=db/default/changeLog.xml
quarkus.liquibase.users.change-log=db/users/changeLog.xml
quarkus.liquibase.inventory.change-log=db/inventory/changeLog.xml

quarkus.liquibase.migrate-at-start=true
quarkus.liquibase.users.migrate-at-start=true
quarkus.liquibase.inventory.migrate-at-start=true
```

Guidelines:

- Keep each datasource's migrations in a distinct directory tree.
- Do not mix unrelated schemas into one history table.
- Use `@FlywayDataSource("name")` or `@LiquibaseDataSource("name")` for datasource-specific injection.

## Pattern: Run migrations outside normal application startup

When to use:

- Production has multiple replicas or strict rollout control.

Recommended rollout:

1. Package the same migration scripts or change logs with the application artifact.
2. Run Flyway or Liquibase once in a controlled startup phase, such as a Kubernetes init job or a dedicated deployment step.
3. Start application replicas with schema already updated.
4. Keep application startup compatible with the migrated schema version.

Quarkus note:

- Generated Kubernetes manifests can externalize Flyway or Liquibase work into an init `Job`.
- If your platform already runs migrations separately, disable the generated init tasks and keep one source of execution. See [configuration.md](./configuration.md#kubernetes-init-job-note).

## Pattern: Validate migration history in CI

When to use:

- You want early detection of missing, renamed, or invalid migration scripts.

Example profile:

```properties
%test.quarkus.flyway.migrate-at-start=true
%test.quarkus.flyway.validate-at-start=true

%test.quarkus.liquibase.migrate-at-start=true
```

What to verify:

- Fresh schema creation from all migrations
- Upgrade path from a representative older version
- No checksum drift in already-applied migrations or changeSets

## See Also

- [./configuration.md](./configuration.md) - Property combinations used by these workflows
- [./gotchas.md](./gotchas.md) - Safety limits around baseline, clean, validation, and reactive access
- [../data-orm/README.md](../data-orm/README.md) - ORM-side context for transitioning Hibernate schema management to managed migrations
