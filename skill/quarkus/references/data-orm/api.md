# Quarkus Data ORM API Reference

Use this file for plain Hibernate ORM runtime APIs with short, copy-ready examples.

## Extension entry point

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-hibernate-orm</artifactId>
</dependency>

<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-jdbc-postgresql</artifactId>
</dependency>
```

Quarkus creates the ORM setup from the datasource plus the Hibernate ORM extension; `persistence.xml` is usually unnecessary.

## Minimal entity

```java
import java.util.ArrayList;
import java.util.List;

import jakarta.persistence.ElementCollection;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.Id;

@Entity
public class Fruit {
    @Id
    @GeneratedValue
    public Long id;

    public String name;

    public int stock;

    @ElementCollection
    public List<String> tags = new ArrayList<>();
}
```

Use normal Jakarta Persistence annotations. Quarkus enhances entities at build time; the enhancement is automatic.

Generated ids come from a sequence named after the table with the suffix `_SEQ` (for example `Fruit_SEQ`) that increments by 50. Hibernate reserves ids in blocks, so expect gaps. A hand-written migration must create this sequence:

```sql
CREATE SEQUENCE Fruit_SEQ START WITH 1 INCREMENT BY 50;
```

## Inject `EntityManager`

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.persistence.EntityManager;
import jakarta.transaction.Transactional;

@ApplicationScoped
public class FruitService {
    @Inject
    EntityManager em;

    @Transactional
    public void create(String name) {
        Fruit fruit = new Fruit();
        fruit.name = name;
        em.persist(fruit);
    }
}
```

## Inject `Session`

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.transaction.Transactional;
import org.hibernate.Session;

@ApplicationScoped
public class InventoryService {
    @Inject
    Session session;

    @Transactional
    public void rename(Long id, String name) {
        Fruit fruit = session.find(Fruit.class, id);
        fruit.name = name;
    }
}
```

Use `Session` when you want Hibernate-native APIs; otherwise `EntityManager` is fine.

## Transaction boundaries

```java
import jakarta.transaction.Transactional;

@Transactional
public void updateStock(Long id, int stock) {
    Fruit fruit = em.find(Fruit.class, id);
    fruit.stock = stock;
}
```

- Writes must run inside a `@Transactional` method. `persist` outside a transaction throws `jakarta.persistence.TransactionRequiredException`. A changed field of a loaded entity is not saved outside a transaction, and there is no error.
- Managed entities are flushed on commit and before a query in the same transaction. A query after `persist` sees the new row.
- `@Transactional` rolls back on unchecked exceptions and commits when a checked exception leaves the method. Use `@Transactional(rollbackOn = Exception.class)` to roll back on checked exceptions too.
- A transaction boundary is usually best at the application edge: REST resource, messaging consumer, or service entry method.
- Entities are detached after the transaction ends. Lazy associations that were not loaded inside it cannot be loaded later (see Lazy loading below).

## Reads without a transaction

When no transaction is active but a request scope is, the injected `EntityManager` and `Session` work for reads. The session is opened for the request and closed when the request ends.

```java
import jakarta.inject.Inject;
import jakarta.persistence.EntityManager;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.PathParam;

@Path("/fruits")
public class FruitResource {
    @Inject
    EntityManager em;

    @GET
    @Path("{id}")
    public Fruit get(@PathParam("id") long id) {
        return em.find(Fruit.class, id);
    }
}
```

Outside a request scope, or with `quarkus.hibernate-orm.request-scoped.enabled=false`, reads without a transaction fail with `ContextNotActiveException`.

## Lazy loading

Lazy associations are loaded only while their session is open. An entity returned from a `@Transactional` method is detached when the method returns.

```java
import java.util.List;

import jakarta.persistence.EntityManager;
import jakarta.transaction.Transactional;

@Transactional
public FruitView view(Long id) {
    Fruit fruit = em.find(Fruit.class, id);
    return new FruitView(fruit.id, fruit.name, List.copyOf(fruit.tags));
}

public record FruitView(Long id, String name, List<String> tags) {
}
```

- Touch the collection inside the transactional method, or return a view object as above.
- Returning the entity itself from a `@Transactional` method and serializing it in REST fails with `LazyInitializationException` when a lazy collection is not loaded.
- Reads inside a request scope can serialize lazy collections, because the session stays open for the request.

## Optimistic locking

```java
import jakarta.persistence.Version;

@Entity
public class Fruit {
    @Id
    @GeneratedValue
    public Long id;

    @Version
    public long version;
}
```

Hibernate compares the version on every update. If another transaction changed the row first, the update fails, but the caller sees a different exception in each case:

| Case | Exception outside the `@Transactional` method |
|------|-----------------------------------------------|
| `merge` of a detached entity with an old `version` | `jakarta.persistence.OptimisticLockException` |
| A loaded entity is changed, and the conflict shows at commit | `io.quarkus.arc.ArcUndeclaredThrowableException`, with `RollbackException` and then `OptimisticLockException` as causes. A method that declares `throws Exception` throws the `RollbackException` directly |

In Java code, call `em.flush()` as the last statement of the method to get `OptimisticLockException` directly in both cases. For REST endpoints, this mapper covers both cases:

```java
import io.quarkus.arc.ArcUndeclaredThrowableException;
import jakarta.persistence.OptimisticLockException;
import jakarta.transaction.RollbackException;
import jakarta.ws.rs.core.Response;
import org.jboss.resteasy.reactive.server.ExceptionUnwrapStrategy;
import org.jboss.resteasy.reactive.server.ServerExceptionMapper;
import org.jboss.resteasy.reactive.server.UnwrapException;

@UnwrapException(value = { ArcUndeclaredThrowableException.class, RollbackException.class },
        strategy = ExceptionUnwrapStrategy.UNWRAP_IF_NO_EXACT_MATCH)
class ConflictMapper {
    @ServerExceptionMapper
    Response conflict(OptimisticLockException e) {
        return Response.status(Response.Status.CONFLICT).build();
    }
}
```

Without a mapper, the client gets status 500. Keep `@UnwrapException`: a mapper for `Exception` or `Throwable`, such as the one in `quarkus-http-problem`, would otherwise handle the wrapped exception and return 500.

To block other writers instead, lock the row until the transaction ends: `em.find(Fruit.class, id, LockModeType.PESSIMISTIC_WRITE)`.

## Bytecode enhancement

Quarkus enhances entities at build time. Lazy basic attributes (`@Basic(fetch = FetchType.LAZY)`) are not loaded until they are read. Use `EntityManagerFactory.getPersistenceUnitUtil().isLoaded(entity, "attribute")` to check.

Do not call `clone()` on entities: the enhancement adds fields that the clone copies.

## Basic persistence operations

```java
@Transactional
public void basicOperations() {
    Fruit fruit = new Fruit();
    fruit.name = "Apple";
    em.persist(fruit);

    Fruit byId = em.find(Fruit.class, fruit.id);

    em.remove(byId);
}
```

## Bulk work with `StatelessSession`

`org.hibernate.StatelessSession` can be injected like `Session`. It keeps no entities in memory and does no dirty checking or cascading, so every write is an explicit call:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.transaction.Transactional;
import java.util.List;
import org.hibernate.StatelessSession;

@ApplicationScoped
public class FruitImport {
    @Inject
    StatelessSession session;

    @Transactional
    public void importAll(List<Fruit> fruits) {
        for (Fruit fruit : fruits) {
            session.insert(fruit);
        }
    }
}
```

- Reads use `session.get(Fruit.class, id)`. `update` and `delete` take a detached entity.
- With `@GeneratedValue`, `insert` always generates the ID. An ID that you set before is overwritten.
- Keep `@Transactional` on the method. Without a transaction a stateless write does not fail: each one is saved at once, and the first rows stay when a later one fails.

## Basic query examples

```java
List<Fruit> fruits = em.createQuery(
        "select f from Fruit f order by f.name", Fruit.class)
    .getResultList();

Fruit fruit = em.createQuery(
        "select f from Fruit f where f.name = :name", Fruit.class)
    .setParameter("name", "Apple")
    .getSingleResult();
```

Typed queries keep the result shape explicit and are usually easier to maintain.

## JSON columns

```java
import java.util.Map;

import org.hibernate.annotations.JdbcTypeCode;
import org.hibernate.type.SqlTypes;

@JdbcTypeCode(SqlTypes.JSON)
public Map<String, String> attributes;
```

With Jackson on the classpath (`quarkus-rest-jackson`), startup fails for a JSON column under the default `quarkus.hibernate-orm.mapping.format.global=fail`, even without any customization. Pick one fix:

- No custom `ObjectMapper`: set `quarkus.hibernate-orm.mapping.format.global=ignore` (see [configuration.md](./configuration.md)).
- Custom JSON handling: register a `FormatMapper` with both qualifiers. Without them the bean is ignored and startup still fails.

```java
import org.hibernate.type.descriptor.WrapperOptions;
import org.hibernate.type.descriptor.java.JavaType;
import org.hibernate.type.format.FormatMapper;

import com.fasterxml.jackson.databind.ObjectMapper;

import io.quarkus.hibernate.orm.JsonFormat;
import io.quarkus.hibernate.orm.PersistenceUnitExtension;
import jakarta.enterprise.context.ApplicationScoped;

@JsonFormat
@PersistenceUnitExtension
@ApplicationScoped
public class JsonColumnMapper implements FormatMapper {
    private final ObjectMapper mapper = new ObjectMapper();

    @Override
    public <T> T fromString(CharSequence charSequence, JavaType<T> javaType, WrapperOptions options) {
        try {
            return mapper.readValue(charSequence.toString(), mapper.constructType(javaType.getJavaType()));
        } catch (Exception e) {
            throw new IllegalStateException(e);
        }
    }

    @Override
    public <T> String toString(T value, JavaType<T> javaType, WrapperOptions options) {
        try {
            return mapper.writeValueAsString(value);
        } catch (Exception e) {
            throw new IllegalStateException(e);
        }
    }
}
```

Import `io.quarkus.hibernate.orm.JsonFormat`, not the Jackson annotation with the same name.

## Entity validation

Bean Validation constraints on entities are checked on lifecycle events and applied to the DDL by default. See [../validation/README.md](../validation/README.md).

## Seed data with `import.sql`

Place `import.sql` in `src/main/resources/`:

```sql
insert into Fruit(id, name, stock) values (1, 'Apple', 10);
insert into Fruit(id, name, stock) values (2, 'Pear', 4);
alter sequence Fruit_SEQ restart with 3;
```

Restart the sequence above the highest ID of the seed rows. Otherwise, Hibernate gives the IDs 1 and 2 to the first entities that the application persists, and the inserts fail with a duplicate key.

- Hibernate runs the script when it creates the schema. With `drop-and-create` the seed rows load; with `none` the script is skipped.
- In `dev` and `test`, Quarkus loads `/import.sql` by default when present.
- Every statement must end with a semicolon, including the last one. A missing semicolon stops startup. Statements may span several lines.
- Override the file or list several with commas: `quarkus.hibernate-orm.sql-load-script=import.sql,import-extra.sql`.
- Disable SQL loading with `quarkus.hibernate-orm.sql-load-script=no-file`.

## See Also

- [../validation/README.md](../validation/README.md) - Bean Validation constraints and their error responses
