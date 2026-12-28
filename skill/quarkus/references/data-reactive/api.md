# Quarkus Reactive Data API Reference

Use this file for the runtime APIs of Hibernate Reactive, reactive Panache, and the reactive SQL clients, with short, copy-ready examples.

## Dependencies

Add Hibernate Reactive or reactive Panache, then one reactive client for the database:

| Database | Client extension | Parameter placeholders |
|----------|------------------|------------------------|
| PostgreSQL or CockroachDB | `quarkus-reactive-pg-client` | `$1`, `$2`, ... |
| MySQL or MariaDB | `quarkus-reactive-mysql-client` | `?` |
| Microsoft SQL Server | `quarkus-reactive-mssql-client` | `@p1, @p2, ...` |
| IBM Db2 | `quarkus-reactive-db2-client` | `?` |
| Oracle | `quarkus-reactive-oracle-client` | `?` |

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-hibernate-reactive-panache</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-reactive-pg-client</artifactId>
</dependency>
```

Replace `quarkus-hibernate-reactive-panache` with `quarkus-hibernate-reactive` when you use `Mutiny.SessionFactory` directly. A direct SQL client application needs only the client extension. Hibernate Reactive with Panache brings Hibernate Reactive with it.

## Hibernate Reactive sessions

Hibernate Reactive uses `org.hibernate.reactive.mutiny.Mutiny.SessionFactory`, `Mutiny.Session`, and `Mutiny.StatelessSession`. A `Mutiny.SessionFactory` is created from the Quarkus datasource configuration when the Hibernate Reactive extension is present. Do not configure Hibernate Reactive with `persistence.xml`; it is not supported.

```java
import java.util.List;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import org.hibernate.reactive.mutiny.Mutiny;

import io.smallrye.mutiny.Uni;

@ApplicationScoped
public class GiftService {

    @Inject
    Mutiny.SessionFactory sessionFactory;

    public Uni<Gift> create(String name) {
        Gift gift = new Gift();
        gift.name = name;
        return sessionFactory.withTransaction(session ->
                session.persist(gift).map(ignored -> gift));
    }

    public Uni<List<Gift>> list() {
        return sessionFactory.withSession(session ->
                session.createQuery("from Gift order by name", Gift.class).getResultList());
    }
}
```

`Mutiny.SessionFactory` methods:

- `withSession(Function<Session, Uni<T>>)` opens a session, runs the continuation, and closes it when the `Uni` completes.
- `withTransaction(Function<Session, Uni<T>>)` also wraps the work in a transaction, flushing at commit, committing on success, and rolling back on failure or cancellation.
- `openSession()`, `createSession()`, `openStatelessSession()`, `withStatelessSession(...)`, and `withStatelessTransaction(...)` cover manual and stateless session lifecycles.
- `getCurrentSession()` returns the session bound to the current isolated Vert.x context when one exists.
- The overloads with a leading `String` take a tenant id for multitenancy, for example `withSession(tenantId, session -> ...)`. `withTransaction` and `withStatelessTransaction` take a `BiFunction` in their tenant overloads: `withTransaction(tenantId, (session, tx) -> ...)`. For a named persistence unit, inject its factory with `@PersistenceUnit("name")`.

`Mutiny.Session` exposes `find`, `persist`, `persistAll`, `remove`, `removeAll`, `merge`, `refresh`, `lock`, `flush`, `fetch`, `unproxy`, `contains`, `createQuery`, `createNamedQuery`, and `withTransaction`. Query methods return `Uni` results; use the query object to set parameters, paging, or lock modes.

### Declarative transactions with @Transactional

Standard `jakarta.transaction.Transactional` works with Hibernate Reactive when the method injects `Mutiny.Session` or `Mutiny.StatelessSession` and returns `Uni`.

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.transaction.Transactional;

import org.hibernate.reactive.mutiny.Mutiny;

import io.smallrye.mutiny.Uni;

@ApplicationScoped
public class GiftWriter {

    @Inject
    Mutiny.Session session;

    @Transactional
    public Uni<Gift> create(String name) {
        Gift gift = new Gift();
        gift.name = name;
        return session.persist(gift).map(ignored -> gift);
    }
}
```

The interceptor lazily opens a session when first accessed, begins a transaction, commits when the `Uni` completes, rolls back on failure or cancellation, and closes the session. Reactive declarative transactions are local only: they do not use `TransactionManager`, do not support XA or multiple datasources, and ignore transaction manager timeout settings. Only `TxType.REQUIRED` and methods that return `Uni` are supported. On the event loop, a `@Transactional` method that returns `void` does not run at all, and nothing is logged. Choose either `@Transactional` or the Panache annotations for the whole application. A `@Transactional` method that calls a `@WithTransaction` method, or the reverse, fails with `UnsupportedOperationException`.

### Calling thread

Hibernate Reactive and reactive Panache need an event loop thread. REST endpoints and `@Scheduled` methods that return `Uni` run on one. `@Blocking` and `@RunOnVirtualThread` methods, REST endpoints with a plain return type, and `void` jobs do not. From such code, call the reactive service through `VertxContextSupport`, which waits for the result:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import io.quarkus.scheduler.Scheduled;
import io.quarkus.vertx.VertxContextSupport;

@ApplicationScoped
public class GiftJob {

    @Inject
    GiftWriter writer;

    @Scheduled(every = "1h")
    void addGift() throws Throwable {
        Gift gift = VertxContextSupport.subscribeAndAwait(() -> writer.create("Ball"));
    }
}
```

The call also works in `StartupEvent` observers and plain `@Test` methods. On an event loop thread it throws `IllegalStateException`.

### Lazy associations

Direct access to an uninitialized lazy collection or association in reactive code fails with `LazyInitializationException`. Fetch it explicitly inside the session, or use a fetch join or DTO projection.

```java
import org.hibernate.reactive.mutiny.Mutiny;

import io.smallrye.mutiny.Uni;

public Uni<Gift> findWithTags(Long id) {
    return sessionFactory.withSession(session ->
            session.find(Gift.class, id)
                    .call(gift -> Mutiny.fetch(gift.tags)));
}
```

`session.fetch(gift.tags)` is equivalent to `Mutiny.fetch(gift.tags)`. Use fetch joins in HQL when you do not need a separate fetch step.

## Reactive Panache

Reactive Panache lives in `io.quarkus.hibernate.reactive.panache` and `io.quarkus.hibernate.reactive.panache.common`. Its methods return `Uni`; there are no reactive stream methods on `PanacheQuery`.

### Entities and repositories

```java
import jakarta.persistence.Entity;

import io.quarkus.hibernate.reactive.panache.PanacheEntity;
import io.smallrye.mutiny.Uni;

@Entity
public class Person extends PanacheEntity {
    public String name;

    public static Uni<Person> findByName(String name) {
        return find("name", name).firstResult();
    }

    public static Uni<Long> deleteStefs() {
        return delete("name", "Stef");
    }
}
```

```java
import jakarta.enterprise.context.ApplicationScoped;

import io.quarkus.hibernate.reactive.panache.PanacheRepository;
import io.smallrye.mutiny.Uni;

@ApplicationScoped
public class PersonRepository implements PanacheRepository<Person> {

    public Uni<Person> findByName(String name) {
        return find("name", name).firstResult();
    }
}
```

- Extend `PanacheEntity` for the active-record pattern with a generated `Long id`. Extend `PanacheEntityBase` for custom IDs or generated accessors without a built-in ID.
- Implement `PanacheRepository<T>` for a repository; `PanacheRepositoryBase<T, ID>` supports custom ID types. Repository entities can be plain Jakarta Persistence entities.
- Public fields are rewritten to generated getters and setters. Custom accessors on the entity are used by the rewrite.
- Entities defined in external JARs must be indexed and enhanced; add an empty `META-INF/beans.xml` to that JAR.
- Multiple persistence units are supported. Panache chooses the persistence unit from the entity mapping, and annotations accept a persistence unit name.

### CRUD operations

Entity operations are static; repository operations have the same names on the injected repository instance.

| Operation | Entity result | Repository result |
|-----------|---------------|-------------------|
| `persist()` | `Uni<T>` on an instance; `Uni<Void>` for static `persist(...)` | `Uni<Entity>` |
| `persistAndFlush()` | `Uni<T>` | `Uni<Entity>` |
| `findById(id)` | `Uni<T>` | `Uni<Entity>` |
| `listAll()`, `list(query, params...)` | `Uni<List<T>>` | `Uni<List<Entity>>` |
| `count(...)` | `Uni<Long>` | `Uni<Long>` |
| `deleteAll()`, `delete(query, params...)` | `Uni<Long>` | `Uni<Long>` |
| `deleteById(id)` | `Uni<Boolean>` | `Uni<Boolean>` |
| `update(query, params...)` | `Uni<Integer>` | `Uni<Integer>` |
| `delete()` on an entity instance | `Uni<Void>` | `Uni<Void>` with `delete(entity)` |

Mutating operations and multi-query workflows need an active transaction. Hibernate Reactive flushes pending changes at transaction end or before a query. Call `persistAndFlush()` or `flush()` when you need immediate constraint or optimistic locking feedback; the transaction still has to commit.

### Sessions and transactions for Panache

Use one of these styles consistently across the application:

- `@WithTransaction` from `io.quarkus.hibernate.reactive.panache.common` runs a `Uni`-returning CDI method in a session and transaction. `@WithTransaction("users")` selects a named persistence unit; `@WithTransaction(stateless = true)` uses a stateless session.
- `@WithSession` runs the method in a session without a transaction. It accepts a persistence unit name with `@WithSession("users")` and also has `stateless = true`. `@WithSessionOnDemand` opens the session only if an operation needs it and has no attributes.
- Panache entity and repository operations always expect a stateful session. Under `stateless = true`, inject `Mutiny.StatelessSession` (qualified with `@PersistenceUnit("users")` for a named unit) and call its methods directly; calling Panache operations fails with `IllegalStateException`.
- `Panache.withSession(Supplier<Uni<T>>)`, `Panache.withTransaction(Supplier<Uni<T>>)`, and their `(String, Supplier)` overloads are the programmatic equivalents. `Panache.getSession()`, `Panache.executeUpdate(...)`, `Panache.flush()`, and `Panache.currentTransaction()` access the current context.
- In a Quarkus REST resource method annotated with an HTTP method, Hibernate Reactive Panache opens a session on demand. Writes still need `@WithTransaction`: without it, `persist()` succeeds and the row is lost without an error.

Method-level Panache annotations on methods that do not return `Uni` fail validation at build time. A class-level annotation ignores non-`Uni` methods.

### Queries, paging, projections, and locking

`find(...)` returns `PanacheQuery<T>` with `list()`, `firstResult()`, `singleResult()`, `count()`, `page(...)`, `nextPage()`, `previousPage()`, `firstPage()`, `lastPage()`, `hasNextPage()`, `hasPreviousPage()`, `pageCount()`, `range(...)`, `project(...)`, `filter(...)`, `withHint(...)`, and `withLock(...)`. Only `lastPage()`, `hasNextPage()`, `pageCount()`, `count()`, `list()`, `firstResult()`, and `singleResult()` return `Uni`; `hasPreviousPage()` returns `boolean`, and methods such as `page(...)`, `range(...)`, and `nextPage()` return the query itself.

```java
import io.quarkus.hibernate.reactive.panache.PanacheQuery;
import io.quarkus.panache.common.Page;

PanacheQuery<Person> query = Person.find("name", "Stef")
        .page(Page.ofSize(25));

Uni<java.util.List<Person>> firstPage = query.list();
Uni<java.util.List<Person>> secondPage = query.nextPage().list();
Uni<Integer> pageCount = query.pageCount();
```

- Ranges and pages are mutually exclusive. Calling page-dependent methods after `range(...)` throws `UnsupportedOperationException`.
- Pass parameters by 1-based index (`?1`) or by name with a `Map` or `Parameters`. `Sort` and `Page` come from `io.quarkus.panache.common`.
- Named queries are referenced with a leading `#`, for example `find("#Person.getByName", name)`. `@NamedQuery` declarations belong on entities or their superclasses.
- `project(Dto.class)` uses constructor projection. Compile with parameter names (`-parameters` or `<maven.compiler.parameters>true</maven.compiler.parameters>`) and add `@RegisterForReflection` on the DTO for native builds. Without an HQL `select` clause, mark the intended constructor with `@ProjectedConstructor` when the DTO has several, and `@ProjectedFieldName("owner.name")` or an HQL expression such as `@ProjectedFieldName("SUM(weight)")` for referenced fields or aggregates. Use `@NestedProjectedClass` for embedded, `@ManyToOne`, or `@OneToOne` nested DTOs, not collections. A query with an HQL `select` clause can choose among constructors by parameter types, but do not combine `select new` with `project(...)`.
- Locking uses `findById(id, LockModeType.PESSIMISTIC_WRITE)` or `find(...).withLock(LockModeType.PESSIMISTIC_WRITE)` inside a transaction.

## Reactive SQL clients

Inject `io.vertx.mutiny.sqlclient.Pool` for the default datasource, and add `@ReactiveDataSource("name")` for a named one. Database-specific types such as `PgPool` are deprecated.

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import io.quarkus.reactive.datasource.ReactiveDataSource;
import io.vertx.mutiny.sqlclient.Pool;

@ApplicationScoped
public class Clients {

    @Inject
    Pool defaultPool;

    @Inject
    @ReactiveDataSource("additional")
    Pool additionalPool;
}
```

### Prepared queries and row mapping

Use `query` for static SQL and `preparedQuery` with `Tuple` parameters for user input. PostgreSQL uses `$1`, `$2`, ...; MySQL, MariaDB, Db2, and Oracle use `?`; SQL Server uses `@p1, @p2, ...`

```java
import java.util.List;

import io.smallrye.mutiny.Uni;
import io.vertx.mutiny.sqlclient.Pool;
import io.vertx.mutiny.sqlclient.Row;
import io.vertx.mutiny.sqlclient.RowIterator;
import io.vertx.mutiny.sqlclient.RowSet;
import io.vertx.mutiny.sqlclient.Tuple;

public Uni<Fruit> findFruit(Pool pool, long id) {
    return pool.preparedQuery("SELECT id, name FROM fruit WHERE id = $1")
            .execute(Tuple.of(id))
            .map(rows -> {
                RowIterator<Row> iterator = rows.iterator();
                if (!iterator.hasNext()) {
                    return null;
                }
                Row row = iterator.next();
                return new Fruit(row.getLong("id"), row.getString("name"));
            });
}

public Uni<List<Fruit>> listFruits(Pool pool) {
    return pool.query("SELECT id, name FROM fruit ORDER BY name")
            .execute()
            .map(rows -> rows.stream()
                    .map(row -> new Fruit(row.getLong("id"), row.getString("name")))
                    .toList());
}
```

`PreparedQuery<RowSet<Row>>` has `execute(Tuple)` and `executeBatch(Iterable<Tuple>)`. A `RowSet` exposes `rowCount()`, `iterator()`, `stream()`, `toMulti()`, and `next()`; use `Row` getters such as `getLong`, `getString`, `getInteger`, and `getBoolean`. Batch execution returns a linked `RowSet` chain starting at the first result; call `next()` until it returns `null` to inspect later results.

### Transactions

`Pool.withTransaction(Function<SqlConnection, Uni<T>>)` acquires a connection, begins a transaction, commits on success, rolls back on failure, and returns the connection to the pool. For manual control use `SqlConnection.begin()` returning `Uni<Transaction>`, followed by `Transaction.commit()` or `Transaction.rollback()`.

```java
import io.smallrye.mutiny.Uni;

public Uni<Void> insertTwo(Pool pool, Tuple first, Tuple second) {
    return pool.withTransaction(connection ->
            Uni.combine().all().unis(
                    connection.preparedQuery("INSERT INTO fruit (name) VALUES ($1)")
                            .execute(first),
                    connection.preparedQuery("INSERT INTO fruit (name) VALUES ($1)")
                            .execute(second))
                    .discardItems());
}
```

### Pipelining and connections

Pipeline commands on one connection with `Pool.withConnection(...)` and `Uni.combine()`. Subscribing to the combined `Uni` operations sends them on the same connection without waiting for each response. The PostgreSQL driver pipelines up to 256 commands by default; the MySQL driver defaults to a limit of 1, which disables pipelining until `pipelining-limit` is raised.

### Custom pool creation

Implement the database-specific pool creator bean (`PgPoolCreator`, `MySQLPoolCreator`, `MSSQLPoolCreator`, `DB2PoolCreator`, or `OraclePoolCreator`) to change connection or pool options in code. Qualify the bean with `@ReactiveDataSource("name")` to customize a named datasource.

```java
import jakarta.inject.Singleton;

import io.quarkus.reactive.pg.client.PgPoolCreator;
import io.vertx.pgclient.PgConnectOptions;
import io.vertx.sqlclient.Pool;
import io.vertx.sqlclient.PoolOptions;

@Singleton
public class CustomPgPoolCreator implements PgPoolCreator {

    @Override
    public Pool create(Input input) {
        PgConnectOptions connectOptions = input.pgConnectOptionsList().get(0);
        PoolOptions poolOptions = new PoolOptions(input.poolOptions()).setMaxSize(50);
        return Pool.pool(input.vertx(), connectOptions, poolOptions);
    }
}
```

`Input` exposes `vertx()`, `poolOptions()`, and `pgConnectOptionsList()`.

## Hibernate ORM and Hibernate Reactive together

Hibernate ORM and Hibernate Reactive can coexist in one application. Add both extensions and the JDBC and reactive client drivers. The blocking and reactive stacks do not share a persistence context; use one stack in a given method and commit before switching.

`quarkus.hibernate-orm.jdbc.enabled` and `quarkus.hibernate-orm.reactive.enabled` explicitly enable or disable each stack per persistence unit. Both default to inference from the available datasource. Set `quarkus.hibernate-orm.jdbc.enabled=false` when a JDBC driver is present but you want only Hibernate Reactive; set `quarkus.hibernate-orm.reactive.enabled=false` to disable reactive bootstrap for a persistence unit.

## See Also

- [configuration.md](./configuration.md) - URL formats, pool settings, and persistence unit switches
- [patterns.md](./patterns.md) - End-to-end recipes for REST, projections, SQL, and transactions
- [gotchas.md](./gotchas.md) - Failure modes and fixes
- [testing.md](./testing.md) - Reactive test setup and assertions
