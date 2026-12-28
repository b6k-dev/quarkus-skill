# Quarkus Data Panache Configuration Reference

Use this file for the Hibernate ORM and datasource settings that matter most to Panache.

## Key point

Panache does not introduce a separate configuration model for normal runtime use. It uses the same datasource and Hibernate ORM settings as standard Quarkus ORM. See [../data-orm/configuration.md](../data-orm/configuration.md) for the full Hibernate ORM options.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.datasource.db-kind` | - | Selecting the database family (build time) |
| `quarkus.datasource.jdbc.url` | - | Pointing the ORM layer at the database |
| `quarkus.datasource.username` | - | Providing DB credentials |
| `quarkus.datasource.password` | - | Providing DB credentials |
| `quarkus.hibernate-orm.schema-management.strategy` | `none` | Creating, updating, or recreating schema during development/tests. Dev Services usually set `drop-and-create`, see [data-orm](../data-orm/configuration.md#schema-management-strategy) |
| `quarkus.hibernate-orm.schema-management.create-schemas` | `false` | Auto-creating database schemas when supported |
| `quarkus.hibernate-orm.jdbc.statement-batch-size` | - | Sending inserts, updates, and deletes in batches. Unset means one statement per change (build time) |
| `quarkus.hibernate-orm.log.sql` | `false` | Inspecting generated SQL from Panache operations |
| `quarkus.hibernate-orm.sql-load-script` | `import.sql` in dev and test modes, `no-file` otherwise | Loading seed data that Panache queries can use immediately (build time) |

## Minimal setup

```properties
quarkus.datasource.db-kind=postgresql

%prod.quarkus.datasource.jdbc.url=jdbc:postgresql://db.internal:5432/app
%prod.quarkus.datasource.username=app
%prod.quarkus.datasource.password=${DB_PASSWORD}
```

Keep connection settings under `%prod.` so that Dev Services can provide the database in dev and test modes.

## Helpful development settings

```properties
%dev.quarkus.hibernate-orm.log.sql=true
%dev.quarkus.hibernate-orm.schema-management.strategy=drop-and-create
```

Use `drop-and-create` only for disposable environments. Do not set `drop-and-create` or `update` under `%prod.`; manage production schemas with a migration tool such as [Flyway or Liquibase](../data-migrations/README.md).

## See Also

- [../data-orm/configuration.md](../data-orm/configuration.md) - Base Hibernate ORM settings that Panache inherits directly
- [../data-datasources/README.md](../data-datasources/README.md) - Datasource, pool, and JTA transaction configuration
- [../data-migrations/README.md](../data-migrations/README.md) - Flyway and Liquibase for production schemas
