# Quarkus Data ORM Usage Patterns

Use these patterns for repeatable plain Hibernate ORM workflows in Quarkus. Runtime examples are in [api.md](./api.md); properties are in [configuration.md](./configuration.md).

## Pattern: Transactional service behind a REST resource

When to use:

- A REST endpoint writes data and returns a view of it.

Approach:

1. Put the write in a `@Transactional` method of an `@ApplicationScoped` service. See `FruitService` in [api.md](./api.md).
2. Build the response inside that method (see `FruitView` in [api.md](./api.md)), so lazy collections are loaded before the transaction ends.
3. Keep reads that need no consistency guarantees outside a transaction; they run in the request-scoped session.

## Pattern: Dev mode with `drop-and-create` plus `import.sql`

When to use:

- You want live reload to rebuild schema and repopulate fixtures after entity changes.

Configuration:

```properties
%dev.quarkus.hibernate-orm.schema-management.strategy=drop-and-create
```

Put the fixture statements in `src/main/resources/import.sql` (see [api.md](./api.md)). Dev Services already set `drop-and-create` when they manage the datasource, so this line is only needed when the dev datasource has an explicit URL.

## Pattern: Work against real data with `update` or `none`

When to use:

- You need a copy of production-like data while still iterating on entities.

Configuration:

```properties
%dev-with-data.quarkus.hibernate-orm.schema-management.strategy=update
%dev-with-data.quarkus.hibernate-orm.sql-load-script=no-file
```

Start dev mode with the profile:

```bash
quarkus dev -Dquarkus.profile=dev-with-data
```

Use `update` only as a development convenience. If you need full control over schema changes, use `none` and manage the schema separately.

## Pattern: Hand off schema management to Flyway

When to use:

- Early development used Hibernate schema generation, but environments now need reviewed migrations.

Approach:

1. Use Hibernate ORM schema generation during early development.
2. Generate or author an initial Flyway migration from the current schema. Keep the sequence as `INCREMENT BY 50`, as Hibernate creates it; otherwise inserts fail (see [gotchas.md](./gotchas.md#sequences)).
3. Keep the schema strategy at `none` (the default outside Dev Services) so Hibernate does not change the schema.
4. Let Flyway own future schema changes.

The Dev UI can create the first Flyway migration from the Hibernate-generated schema. The generated script still needs review. See [../data-migrations/README.md](../data-migrations/README.md).

## Pattern: Bulk insert with batching

When to use:

- A job inserts many rows in one transaction.

Approach:

1. Set `quarkus.hibernate-orm.jdbc.statement-batch-size` (see [configuration.md](./configuration.md)). Without it, each insert is a separate statement.
2. Call `persist` in a loop inside one `@Transactional` method. Ids come from the sequence in blocks, so no extra query runs per row.
3. For many thousands of rows, call `em.flush()` and `em.clear()` every few hundred rows, or use a `StatelessSession` (see [api.md](./api.md#bulk-work-with-statelesssession)). Otherwise the session keeps every entity in memory until the commit.

```java
import java.util.List;

import jakarta.transaction.Transactional;

@Transactional
public void importFruits(List<String> names) {
    for (String name : names) {
        Fruit fruit = new Fruit();
        fruit.name = name;
        em.persist(fruit);
    }
}
```

## See Also

- [../data-migrations/README.md](../data-migrations/README.md) - Flyway and Liquibase setup and scripts
