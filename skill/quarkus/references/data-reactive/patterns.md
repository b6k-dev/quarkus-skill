# Quarkus Reactive Data Patterns

Use this file for task-shaped workflows that combine reactive persistence APIs with Quarkus features.

## Pattern: Expose reactive Panache over Quarkus REST

When to use:

- A REST resource performs entity CRUD with reactive Panache.
- A list endpoint returns pages, a small view of each row, and the total count.

```java
import java.net.URI;
import java.util.List;

import jakarta.ws.rs.BadRequestException;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.core.Response;

import org.jboss.resteasy.reactive.RestQuery;

import io.quarkus.hibernate.reactive.panache.PanacheQuery;
import io.quarkus.hibernate.reactive.panache.common.WithTransaction;
import io.quarkus.panache.common.Page;
import io.quarkus.panache.common.Sort;
import io.quarkus.runtime.annotations.RegisterForReflection;
import io.smallrye.mutiny.Uni;

@Path("/people")
public class PersonResource {

    public record PersonInput(String name) {
    }

    @RegisterForReflection
    public record PersonView(Long id, String name) {
    }

    public record PersonPage(List<PersonView> items, long total) {
    }

    @GET
    public Uni<PersonPage> list(@RestQuery int page) {
        if (page < 0 || page > 10_000) {
            throw new BadRequestException();
        }
        PanacheQuery<PersonView> query = Person.findAll(Sort.by("name").and("id"))
                .project(PersonView.class)
                .page(Page.of(page, 25));
        return query.list()
                .chain(items -> query.count()
                        .map(total -> new PersonPage(items, total)));
    }

    @POST
    @WithTransaction
    public Uni<Response> create(PersonInput input) {
        Person person = new Person();
        person.name = input.name();
        return person.persist()
                .map(ignored -> Response.created(URI.create("/people/" + person.id)).build());
    }
}
```

- The read needs no annotation, because Quarkus REST opens a session on demand. Outside a resource, add `@WithSession`. Every write needs `@WithTransaction`.
- Without the check, a negative or very large `page` is answered with `500`.
- Run the two queries with `chain`, not with `Uni.combine()`: a session does not support parallel operations.
- Sort by a unique column last. Otherwise, rows with the same name can appear on two pages or on none.
- `project` selects only the columns of the record. It matches constructor parameters by name. For columns from relations or aggregates, see [api.md](./api.md#queries-paging-projections-and-locking).

## Pattern: Use a named persistence unit or a stateless session

When to use:

- Panache entities map to a named persistence unit instead of the default.
- A bulk import or read does not need change tracking and can use `Mutiny.StatelessSession`.

Assign the entity packages to the unit as shown in [configuration.md](./configuration.md#named-persistence-units). Panache then finds the unit of each entity by itself, but the annotations must name it:

```java
import jakarta.enterprise.context.ApplicationScoped;

import io.quarkus.hibernate.reactive.panache.common.WithSession;
import io.quarkus.hibernate.reactive.panache.common.WithTransaction;
import io.smallrye.mutiny.Uni;

// Account is a PanacheEntity in com.acme.users
@ApplicationScoped
public class AccountService {

    @WithTransaction("users")
    public Uni<Account> create(String email) {
        Account account = new Account();
        account.email = email;
        return account.persist();
    }

    @WithSession("users")
    public Uni<Long> count() {
        return Account.count();
    }
}
```

For stateless work, inject a `Mutiny.StatelessSession` and reuse it inside `@WithTransaction(stateless = true)`:

```java
import java.util.List;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import org.hibernate.reactive.mutiny.Mutiny;

import io.quarkus.hibernate.reactive.panache.common.WithTransaction;
import io.smallrye.mutiny.Uni;

@ApplicationScoped
public class ImportService {

    @Inject
    Mutiny.StatelessSession session;

    @WithTransaction(stateless = true)
    public Uni<Integer> importPeople(List<Person> people) {
        return session.insertAll(people.toArray())
                .replaceWith(people.size());
    }
}
```

`@WithTransaction` and `@WithSession` accept a persistence unit name and a `stateless` flag; `@WithSessionOnDemand` has no attributes. Stateless sessions do not keep a persistence context. Panache entity and repository operations require a stateful session and fail inside a stateless transaction. Mixing managed and stateless sessions in one transaction is limited: the stateful session is not aware of stateless changes, which can conflict with or be overwritten by stateful writes.

## Pattern: Insert, update, and delete with a reactive SQL client

When to use:

- You need direct SQL without Hibernate mapping.
- You want explicit control over returning generated keys and affected row counts.

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import io.smallrye.mutiny.Uni;
import io.vertx.mutiny.sqlclient.Pool;
import io.vertx.mutiny.sqlclient.Tuple;

@ApplicationScoped
public class FruitStore {

    @Inject
    Pool pool;

    public Uni<Long> insert(String name) {
        return pool.preparedQuery("INSERT INTO fruit (name) VALUES ($1) RETURNING id")
                .execute(Tuple.of(name))
                .map(rows -> rows.iterator().next().getLong("id"));
    }

    public Uni<Integer> rename(long id, String name) {
        return pool.preparedQuery("UPDATE fruit SET name = $1 WHERE id = $2")
                .execute(Tuple.of(name, id))
                .map(rows -> rows.rowCount());
    }

    public Uni<Boolean> delete(long id) {
        return pool.preparedQuery("DELETE FROM fruit WHERE id = $1")
                .execute(Tuple.of(id))
                .map(rows -> rows.rowCount() == 1);
    }
}
```

Match placeholders to the database: `$1` for PostgreSQL, `?` for MySQL, MariaDB, Db2, and Oracle, and `@p1, @p2` for SQL Server. Map each row with typed `Row` getters inside the mapper.

## Pattern: Batch inserts and pipeline independent reads

When to use:

- Many rows are inserted with the same statement.
- Several independent queries can use one connection without waiting for round trips.

```java
import java.util.List;

import io.smallrye.mutiny.Uni;
import io.vertx.mutiny.sqlclient.Pool;
import io.vertx.mutiny.sqlclient.PreparedQuery;
import io.vertx.mutiny.sqlclient.Row;
import io.vertx.mutiny.sqlclient.RowSet;
import io.vertx.mutiny.sqlclient.Tuple;

public Uni<Integer> insertAll(Pool pool, List<String> names) {
    PreparedQuery<RowSet<Row>> query = pool.preparedQuery("INSERT INTO fruit (name) VALUES ($1)");
    List<Tuple> tuples = names.stream().map(Tuple::of).toList();
    return query.executeBatch(tuples)
            .map(rows -> {
                int total = 0;
                RowSet<Row> current = rows;
                while (current != null) {
                    total += current.rowCount();
                    current = current.next();
                }
                return total;
            });
}
```

```java
import io.smallrye.mutiny.Uni;
import io.vertx.mutiny.sqlclient.Pool;

public Uni<String> featuredFruitAndVegetable(Pool pool) {
    return pool.withConnection(connection -> {
        Uni<String> fruit = connection.preparedQuery("SELECT name FROM fruit WHERE featured = true")
                .execute()
                .map(rows -> rows.iterator().next().getString("name"));
        Uni<String> vegetable = connection.preparedQuery("SELECT name FROM vegetable WHERE featured = true")
                .execute()
                .map(rows -> rows.iterator().next().getString("name"));
        return Uni.combine().all().unis(fruit, vegetable)
                .with((first, second) -> first + " and " + second);
    });
}
```

In `featuredFruitAndVegetable`, a query without a result fails with `NoSuchElementException`. If the row can be missing, check `rows.iterator().hasNext()` first.

`executeBatch` returns a `RowSet` whose `next()` links to each statement result. Pipelining sends independent commands on one connection; use `pool.withTransaction` when the commands must be atomic, and sequence dependent commands with `chain` rather than combining them.

## Pattern: Initialize schema on startup with a SQL client

When to use:

- A development or test database needs tables before requests arrive.
- No ORM schema generation or migration extension is used.

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;
import jakarta.inject.Inject;

import io.quarkus.arc.profile.UnlessBuildProfile;
import io.quarkus.runtime.StartupEvent;
import io.vertx.mutiny.sqlclient.Pool;

@ApplicationScoped
@UnlessBuildProfile("prod")
public class SchemaInit {

    @Inject
    Pool pool;

    void onStart(@Observes StartupEvent event) {
        pool.query("CREATE TABLE IF NOT EXISTS fruit (id SERIAL PRIMARY KEY, name TEXT NOT NULL)")
                .execute()
                .await().indefinitely();
    }
}
```

Startup observers run synchronously, so block on the `Uni` with `await().indefinitely()` before startup completes. `@UnlessBuildProfile("prod")` leaves the bean out of the production build. Use Flyway or Liquibase there (see [../data-migrations/README.md](../data-migrations/README.md)). When a second observer inserts test data, order the two with `@Priority` on the event parameter: `void onStart(@Observes @Priority(1) StartupEvent event)` runs first.

## See Also

- [api.md](./api.md) - Exact method signatures and API rules
- [configuration.md](./configuration.md) - Datasource URLs, pool settings, and named clients
- [gotchas.md](./gotchas.md) - Common failure modes behind these patterns
- [testing.md](./testing.md) - Testing the workflows above
- [../data-migrations/README.md](../data-migrations/README.md) - Flyway and Liquibase for production schemas
