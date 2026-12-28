# Quarkus MongoDB Patterns

Use this file for task-shaped MongoDB recipes. Entity and repository definitions live in [api.md](./api.md) and are not repeated here.

## Pattern: Expose a repository as a REST resource

When to use:

- A JAX-RS resource reads and writes documents through a repository.
- IDs come from the URL, so they must become `ObjectId` values.

Example (uses `PersonRepository` and `Person` from [api.md](./api.md#repository-pattern-panachemongorepository)):

```java
import java.net.URI;
import java.time.LocalDate;
import java.util.List;
import jakarta.inject.Inject;
import jakarta.ws.rs.Consumes;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.NotFoundException;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.PathParam;
import jakarta.ws.rs.Produces;
import jakarta.ws.rs.core.MediaType;
import jakarta.ws.rs.core.Response;
import org.bson.types.ObjectId;

@Path("/persons")
@Produces(MediaType.APPLICATION_JSON)
@Consumes(MediaType.APPLICATION_JSON)
public class PersonResource {

    public record PersonInput(String name, LocalDate birth) {
    }

    @Inject
    PersonRepository persons;

    @GET
    public List<Person> list() {
        return persons.listAll();
    }

    @GET
    @Path("/{id}")
    public Person get(@PathParam("id") ObjectId id) {
        Person person = persons.findById(id);
        if (person == null) {
            throw new NotFoundException();
        }
        return person;
    }

    @POST
    public Response create(PersonInput input) {
        Person person = new Person();
        person.name = input.name();
        person.birth = input.birth();
        person.status = Status.Alive;
        persons.persist(person);
        return Response.created(URI.create("/persons/" + person.id.toHexString())).build();
    }
}
```

- Declare the path parameter as `ObjectId`. A malformed ID is then answered with `404`. A `String` never matches an `ObjectId` key, and `new ObjectId(id)` in the method answers a malformed ID with `500`.
- The input record lists the fields that a client may set. With the entity as the request body, a client could also set `id` and `status`.
- Jackson and JSON-B serialize `ObjectId` as a string once `quarkus-rest-jackson` or the JSON-B extension is present.

## Pattern: Paged listing with a projection

When to use:

- A collection is too large for `list()`.
- The response needs only a few fields.

```java
import java.util.List;
import jakarta.enterprise.context.ApplicationScoped;
import io.quarkus.panache.common.Page;
import io.quarkus.panache.common.Sort;

@ApplicationScoped
public class PersonQueries {

    public List<PersonName> sortedPage(int pageIndex, int pageSize) {
        return Person.findAll(Sort.by("name"))
                .page(Page.of(pageIndex, Math.min(pageSize, 100)))
                .project(PersonName.class)
                .list();
    }
}
```

- The limit keeps a client from reading the whole collection with one large `pageSize`.
- `pageIndex` is zero-based. `Page.of` throws `IllegalArgumentException` for a negative value, so check query parameters in the resource, as in [../data-panache/patterns.md](../data-panache/patterns.md#pattern-paging-with-a-limit-and-a-sort-allowlist).
- `PersonName` is the `@ProjectionFor` class from [api.md](./api.md#projections-projectionfor).
- To filter as well, use `Person.find("status", Sort.by("name"), Status.Alive)` and then page the result.

## Pattern: Reactive CRUD endpoint

When to use:

- The endpoint runs on the event loop and returns `Uni` values.
- The entity extends `ReactivePanacheMongoEntity` (see [api.md](./api.md#reactive-entity-reactivepanachemongoentity)).

```java
import java.net.URI;
import java.util.List;
import jakarta.ws.rs.Consumes;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.Produces;
import jakarta.ws.rs.core.MediaType;
import jakarta.ws.rs.core.Response;
import io.smallrye.mutiny.Uni;

@Path("/reactive-persons")
@Produces(MediaType.APPLICATION_JSON)
@Consumes(MediaType.APPLICATION_JSON)
public class ReactivePersonResource {

    public record PersonInput(String name) {
    }

    @GET
    public Uni<List<ReactivePerson>> list() {
        return ReactivePerson.listAll();
    }

    @POST
    public Uni<Response> create(PersonInput input) {
        ReactivePerson person = new ReactivePerson();
        person.name = input.name();
        return person.<ReactivePerson>persist()
                .map(saved -> Response.created(URI.create("/reactive-persons/" + saved.id.toHexString())).build());
    }
}
```

- Write `person.<ReactivePerson>persist()` with the explicit type argument. Without it, the chained `saved` has only the base type and `saved.id` does not compile.

## Pattern: Transactional write across two collections

When to use:

- Two Panache writes must commit or roll back together.
- The method is imperative and runs on a replica set.

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.transaction.Transactional;
import org.bson.types.ObjectId;

@ApplicationScoped
public class PersonService {

    @Inject
    PersonRepository persons;

    @Transactional
    public void rename(ObjectId id, String newName) {
        Person person = persons.findById(id);
        person.name = newName;
        persons.update(person);

        AuditEntry entry = new AuditEntry();
        entry.message = "renamed " + id;
        entry.persist();

        if (newName.isBlank()) {
            throw new IllegalArgumentException("name must not be blank");
        }
    }
}
```

```java
import io.quarkus.mongodb.panache.PanacheMongoEntity;

public class AuditEntry extends PanacheMongoEntity {
    public String message;
}
```

- The entity class must be `public`. The MongoDB codec cannot read a package-private class.
- The `IllegalArgumentException` is a runtime exception, so JTA rolls back both writes.
- Validate input before the first write when you can. The example throws late only to show the rollback.
- A second transaction that changes the same document does not wait. It fails at once with a `MongoCommandException` that names `WriteConflict`. Repeat the whole transaction as in [../fault-tolerance/patterns.md](../fault-tolerance/patterns.md#pattern-retry-a-transactional-write), with `retryOn = MongoCommandException.class`.
- Quarkus commits the MongoDB transaction after the JTA transaction has completed. If this commit fails, the error is only logged, and the caller sees success. For data that must not get lost, use the next pattern.

## Pattern: Transaction that reports a failed commit

When to use:

- The caller must know whether the data was stored.
- Many requests change the same documents.

```java
import com.mongodb.client.ClientSession;
import com.mongodb.client.MongoClient;
import com.mongodb.client.model.Filters;
import com.mongodb.client.model.Updates;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import org.bson.types.ObjectId;

@ApplicationScoped
public class PersonRenamer {

    @Inject
    MongoClient client;

    @Inject
    PersonRepository persons;

    public void rename(ObjectId id, String newName) {
        try (ClientSession session = client.startSession()) {
            session.withTransaction(() -> {
                persons.mongoCollection()
                        .updateOne(session, Filters.eq("_id", id), Updates.set("name", newName));

                AuditEntry entry = new AuditEntry();
                entry.message = "renamed " + id;
                AuditEntry.<AuditEntry>mongoCollection().insertOne(session, entry);
                return null;
            });
        }
    }
}
```

- `withTransaction` repeats the function after a write conflict, for up to two minutes. It throws when the function or the commit fails.
- Pass `session` to every call. A call without it runs outside the transaction, and so do Panache methods such as `persist()`.
- Do not add `@Transactional`. The function can run several times, so keep other side effects out of it.

## Pattern: Reactive transaction in a REST endpoint

When to use:

- A reactive endpoint writes one or more documents in a MongoDB transaction.

```java
import java.net.URI;
import java.time.Duration;
import com.mongodb.MongoException;
import jakarta.ws.rs.Consumes;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.core.MediaType;
import jakarta.ws.rs.core.Response;
import io.quarkus.mongodb.panache.common.reactive.Panache;
import io.smallrye.mutiny.CompositeException;
import io.smallrye.mutiny.Uni;

@Path("/reactive-persons/transactional")
@Consumes(MediaType.APPLICATION_JSON)
public class TransactionalPersonResource {

    public record PersonInput(String name) {
    }

    @POST
    public Uni<Response> create(PersonInput input) {
        return Panache.<ReactivePerson>withTransaction(() -> {
            ReactivePerson person = new ReactivePerson();
            person.name = input.name();
            return person.<ReactivePerson>persist();
        })
                .onFailure(TransactionalPersonResource::isConflict)
                .retry().withBackOff(Duration.ofMillis(20), Duration.ofMillis(200)).atMost(10)
                .map(saved -> Response.created(URI.create("/reactive-persons/" + saved.id.toHexString())).build());
    }

    private static boolean isConflict(Throwable failure) {
        Throwable cause = failure instanceof CompositeException ? failure.getCause() : failure;
        return cause instanceof MongoException error
                && error.hasErrorLabel(MongoException.TRANSIENT_TRANSACTION_ERROR_LABEL);
    }
}
```

- Reactive transactions are experimental.
- Parallel transactions fail with a write conflict when they change the same document, or when they are the first to write to a new collection. The retry repeats the whole transaction. A conflict at commit arrives as a `CompositeException`.
- Run it on a replica set. Dev Services already starts a single-node replica set.

## Pattern: Entity on a named client

When to use:

- One entity lives in a second MongoDB cluster.

```properties
%prod.quarkus.mongodb.connection-string=mongodb://mongo1:27017
%prod.quarkus.mongodb.inventory.connection-string=mongodb://mongo3:27017
quarkus.mongodb.database=app
```

```java
import io.quarkus.mongodb.panache.PanacheMongoEntity;
import io.quarkus.mongodb.panache.common.MongoEntity;

@MongoEntity(clientName = "inventory", database = "inventory", collection = "products")
public class Product extends PanacheMongoEntity {
    public String sku;
    public int quantity;
}
```

- `clientName` selects the client for this entity's Panache operations. The client can also be injected elsewhere with `@MongoClientName`.
- Panache operations for `Product` go to the `inventory` client, and `database` overrides the database for that entity only.

## Pattern: Per-tenant databases

When to use:

- Each tenant has its own MongoDB database on the same server.

```properties
%prod.quarkus.mongodb.connection-string=mongodb://mongo:27017
quarkus.mongodb.database=tenant_default
```

- The resolver from [api.md](./api.md#multi-database-resolution) picks the database for each request. Panache uses `tenant_default` when the resolver returns `null` or a blank value.
- Do not set `@MongoEntity(database=...)` on tenant-scoped entities. The annotation wins over the resolver.
- All tenants share one connection. Each tenant needs its own database name.
- Take the tenant from a token claim, not from a header such as `X-Tenant`. A resolver that reads a header lets the client choose the tenant, so one tenant can reach another tenant's documents. The application must check that the authenticated user belongs to that tenant.

## Pattern: Liquibase changelog at startup

When to use:

- The collections, indexes, or seed documents must exist before the application serves traffic.

Changelog at `src/main/resources/db/changeLog.xml`:

```xml
<?xml version="1.1" encoding="UTF-8" standalone="no"?>
<databaseChangeLog
        xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:ext="http://www.liquibase.org/xml/ns/dbchangelog-ext"
        xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog https://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-latest.xsd
        http://www.liquibase.org/xml/ns/dbchangelog-ext https://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-ext.xsd">

    <changeSet id="1" author="app">
        <ext:createCollection collectionName="Fruit"/>

        <ext:createIndex collectionName="Fruit">
            <ext:keys>{color: 1}</ext:keys>
            <ext:options>{name: "colorIdx"}</ext:options>
        </ext:createIndex>

        <ext:insertOne collectionName="Fruit">
            <ext:document>{"name":"orange", "color": "orange"}</ext:document>
        </ext:insertOne>
    </changeSet>

</databaseChangeLog>
```

```properties
quarkus.mongodb.database=fruits
quarkus.liquibase-mongodb.migrate-at-start=true
```

- For a unique index, add `unique: true` to the options: `{name: "codeIdx", unique: true}`.
- Changesets are applied once and recorded in the database. Add a new changeSet for each change instead of editing an applied one.
- Liquibase uses the database from `quarkus.mongodb.database`.

## See Also

- [../data-panache/patterns.md](../data-panache/patterns.md) - Checks for page, size, and sort parameters
- [../fault-tolerance/patterns.md](../fault-tolerance/patterns.md) - Retry of a whole transaction
- [../data-migrations/README.md](../data-migrations/README.md) - SQL migrations and the general Liquibase model
- [../testing/README.md](../testing/README.md) - `@QuarkusTest` setup and test resources
