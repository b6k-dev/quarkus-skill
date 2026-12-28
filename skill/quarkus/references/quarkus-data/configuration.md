# Quarkus Data Hibernate Configuration Reference

Use this file for the datasource and schema settings that matter with Quarkus Data Hibernate.

## Key point

The extension adds no configuration properties of its own. Entities, repositories, and sessions use the datasource and Hibernate ORM settings of `quarkus-hibernate-orm`.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.datasource.db-kind` | - | Selecting the database family (build time) |
| `quarkus.datasource.jdbc.url` | - | Pointing the blocking session at the database |
| `quarkus.datasource.username` | - | Database user |
| `quarkus.datasource.password` | - | Database password, from an environment variable or a secret |
| `quarkus.hibernate-orm.schema-management.strategy` | `none` | Creating or checking tables at startup (`none`, `create`, `drop-and-create`, `drop`, `update`, `validate`) |

Reactive sessions use `quarkus.datasource.reactive.url`. See [../data-reactive/README.md](../data-reactive/README.md).

## Production datasource

Keep connection settings under `%prod.`. Without the profile, a URL or credential in `application.properties` switches off Dev Services in dev mode and tests.

```properties
quarkus.datasource.db-kind=postgresql

%prod.quarkus.datasource.jdbc.url=${DB_URL}
%prod.quarkus.datasource.username=${DB_USERNAME}
%prod.quarkus.datasource.password=${DB_PASSWORD}
%prod.quarkus.hibernate-orm.schema-management.strategy=validate
```

`validate` makes Hibernate check the existing schema against the entity mappings at startup. Use a migration tool for the schema itself; see [../data-migrations/README.md](../data-migrations/README.md).

## In-memory H2 for tests

```properties
%test.quarkus.datasource.db-kind=h2
%test.quarkus.datasource.jdbc.url=jdbc:h2:mem:test;DB_CLOSE_DELAY=-1
%test.quarkus.hibernate-orm.schema-management.strategy=drop-and-create
```

Add `quarkus-jdbc-h2` to the test classpath. Without the schema setting, `none` leaves the tables uncreated.

## See Also

- [../data-orm/README.md](../data-orm/README.md) - Schema and session settings shared with plain Hibernate ORM
- [../data-datasources/README.md](../data-datasources/README.md) - Pools, named datasources, and Dev Services for databases
- [../data-migrations/README.md](../data-migrations/README.md) - Versioned schema changes instead of startup schema management
- [../data-reactive/README.md](../data-reactive/README.md) - Reactive datasource URLs and pools
