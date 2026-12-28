# Quarkus Data Migrations API Reference

Use this file for Flyway and Liquibase entry points and short, copy-ready examples.

## Extension entry points

For Flyway:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-flyway</artifactId>
</dependency>

<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-jdbc-postgresql</artifactId>
</dependency>
```

For Liquibase:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-liquibase</artifactId>
</dependency>

<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-jdbc-postgresql</artifactId>
</dependency>
```

Flyway needs its own module per database, except for in-memory and file databases such as H2 or SQLite:

- PostgreSQL, MySQL, SQL Server, Oracle, and Db2: the Quarkus JDBC extension adds the module when `quarkus-flyway` is present.
- MariaDB: add `org.flywaydb:flyway-mysql`. The Quarkus BOM manages the version.
- Other databases: add the module of the group `org.flywaydb`, and declare a version that matches `flyway-core`: `flyway-database-hsqldb`, `flyway-database-informix`, `flyway-database-redshift`, `flyway-database-saphana`, `flyway-database-snowflake`, `flyway-database-sybasease`, `flyway-firebird`, `flyway-gcp-bigquery`, `flyway-gcp-spanner`, `flyway-singlestore`

Liquibase needs only the extension and the JDBC driver extension.

## Default migration location

Place Flyway migrations in:

```text
src/main/resources/db/migration
```

Quarkus scans `db/migration` by default. Unprefixed locations or locations starting with `classpath:` point to classpath packages and may contain SQL and Java migrations; `filesystem:` locations point to a filesystem directory and may contain only SQL migrations.

## Versioned SQL naming

Flyway versioned SQL migrations use this structure:

```text
V1__create_tables.sql
V1.1__add_status_column.sql
V20260310_1200__backfill_reference_data.sql
```

Pattern:

```text
<prefix><version><separator><description><suffix>
```

Default pieces:

- Prefix: `V`
- Separator: `__`
- Suffix: `.sql`

Repeatable migrations use `R__description.sql`.

## Liquibase change log location and format

Place the root change log in:

```text
src/main/resources/db/changeLog.xml
```

`quarkus.liquibase.change-log` defaults to `db/changeLog.xml`. XML, YAML, JSON, and SQL change log formats are supported. All change log files included by the root change log are scanned.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<databaseChangeLog
    xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog https://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-latest.xsd">

    <changeSet id="1" author="app">
        <createTable tableName="person">
            <column name="id" type="BIGINT">
                <constraints primaryKey="true" nullable="false"/>
            </column>
        </createTable>
    </changeSet>
</databaseChangeLog>
```

## Minimal setup with Flyway

```properties
quarkus.datasource.db-kind=postgresql
quarkus.flyway.migrate-at-start=true

%prod.quarkus.datasource.jdbc.url=jdbc:postgresql://db.example.com:5432/app
%prod.quarkus.datasource.username=app
%prod.quarkus.datasource.password=${DB_PASSWORD}
```

With `V1__init.sql` in `db/migration`, Quarkus runs Flyway during startup. In dev mode and tests, Dev Services starts the database, because the URL is set only for `%prod`.

## Minimal setup with Liquibase

```properties
quarkus.datasource.db-kind=postgresql
quarkus.liquibase.migrate-at-start=true
```

With a change log in `db/changeLog.xml`, Quarkus runs Liquibase during startup. The connection settings are the same as for Flyway.

## Inject `Flyway`

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import org.flywaydb.core.Flyway;

@ApplicationScoped
public class MigrationService {
    @Inject
    Flyway flyway;

    public String currentVersion() {
        return flyway.info().current().getVersion().toString();
    }
}
```

Inject the default datasource Flyway instance with plain `@Inject Flyway`.

## Inject `LiquibaseFactory`

```java
import java.util.List;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import io.quarkus.liquibase.LiquibaseFactory;
import liquibase.Liquibase;
import liquibase.changelog.ChangeSetStatus;

@ApplicationScoped
public class LiquibaseService {
    @Inject
    LiquibaseFactory liquibaseFactory;

    public List<ChangeSetStatus> statuses() throws Exception {
        try (Liquibase liquibase = liquibaseFactory.createLiquibase()) {
            return liquibase.getChangeSetStatuses(
                liquibaseFactory.createContexts(),
                liquibaseFactory.createLabels());
        }
    }
}
```

Inject `LiquibaseFactory` for the default datasource. Create `Liquibase` from it and close it with try-with-resources. If `quarkus.liquibase.migrate-at-start=true`, the update has already run by the time you use the factory.

## Run migrations programmatically

```java
void migrateNow() {
    flyway.migrate();
}
```

Use this when migration timing is controlled by application logic instead of `migrate-at-start`.

For Liquibase, pass the factory-created contexts and labels so `quarkus.liquibase.contexts` and `quarkus.liquibase.labels` apply:

```java
void migrateNow() throws Exception {
    try (Liquibase liquibase = liquibaseFactory.createLiquibase()) {
        liquibase.update(
            liquibaseFactory.createContexts(),
            liquibaseFactory.createLabels());
    }
}
```

## Repair programmatically

```java
void repairHistory() {
    flyway.repair();
}
```

`repair()` is useful after failed migrations on databases without transactional DDL. Quarkus can also run it at startup with `quarkus.flyway.repair-at-start=true`.

## Validate and manage Liquibase programmatically

```java
void validateAndMigrate() throws Exception {
    try (Liquibase liquibase = liquibaseFactory.createLiquibase()) {
        liquibase.validate();
        liquibase.update(
            liquibaseFactory.createContexts(),
            liquibaseFactory.createLabels());
    }
}
```

Liquibase also exposes `dropAll()` for disposable environments and `getChangeSetStatuses(contexts, labels)` for changeSet state.

## Inspect migration state

```java
import org.flywaydb.core.api.MigrationInfo;

MigrationInfo current = flyway.info().current();
MigrationInfo[] pending = flyway.info().pending();
```

Use `info()` to report current version, pending scripts, and validation state. For Liquibase, `getChangeSetStatuses(...)` returns applied and pending changeSets; see the `LiquibaseFactory` example above.

## Named datasource injection

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import io.quarkus.flyway.FlywayDataSource;
import org.flywaydb.core.Flyway;

@ApplicationScoped
class MultiDatasourceMigrations {
    @Inject
    @FlywayDataSource("inventory")
    Flyway inventoryFlyway;
}
```

For Liquibase, inject `LiquibaseFactory` with `@LiquibaseDataSource`:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import io.quarkus.liquibase.LiquibaseDataSource;
import io.quarkus.liquibase.LiquibaseFactory;

@ApplicationScoped
class MultiDatasourceLiquibase {
    @Inject
    @LiquibaseDataSource("inventory")
    LiquibaseFactory inventoryLiquibase;
}
```

Both extensions also expose named beans (`@Named("flyway_inventory")` and `@Named("liquibase_users")`), but the qualifier annotations are clearer.

## Customize Flyway configuration

```java
import jakarta.inject.Singleton;
import io.quarkus.flyway.FlywayConfigurationCustomizer;
import org.flywaydb.core.api.configuration.FluentConfiguration;

@Singleton
public class MigrationCustomizer implements FlywayConfigurationCustomizer {
    @Override
    public void customize(FluentConfiguration configuration) {
        configuration.connectRetries(10);
    }
}
```

Register Flyway lifecycle callbacks by class name with `quarkus.flyway.callbacks` (build time), and use a customizer when Quarkus does not expose the exact Flyway option you need.

## Customizer for a named datasource

```java
import jakarta.inject.Singleton;
import io.quarkus.flyway.FlywayConfigurationCustomizer;
import io.quarkus.flyway.FlywayDataSource;
import org.flywaydb.core.api.configuration.FluentConfiguration;

@Singleton
@FlywayDataSource("users")
public class UsersFlywayCustomizer implements FlywayConfigurationCustomizer {
    @Override
    public void customize(FluentConfiguration configuration) {
        configuration.defaultSchema("users_app");
    }
}
```

## See Also

- [./configuration.md](./configuration.md) - Startup, baseline, validation, and datasource-scoped properties
- [./patterns.md](./patterns.md) - Dev workflow, Hibernate handoff, and rollout patterns
- [./gotchas.md](./gotchas.md) - Common failure modes before editing history or baselines
