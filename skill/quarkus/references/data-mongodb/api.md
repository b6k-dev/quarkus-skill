# Quarkus MongoDB API Reference

Use this file for the MongoDB client, reactive client, POJO mapping, and MongoDB with Panache runtime APIs.

## Dependencies

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-mongodb-client</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-mongodb-panache</artifactId>
</dependency>
```

- `quarkus-mongodb-client` provides both `MongoClient` and `ReactiveMongoClient`. `quarkus-mongodb-panache` depends on it.
- Liquibase support: `io.quarkus:quarkus-liquibase-mongodb`. Versions come from the Quarkus BOM.

## Blocking client

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import com.mongodb.client.MongoClient;
import com.mongodb.client.MongoCollection;
import org.bson.Document;

@ApplicationScoped
public class FruitStore {

    @Inject
    MongoClient mongoClient;

    public void add(String name) {
        MongoCollection<Document> fruits = mongoClient.getDatabase("fruit").getCollection("fruit");
        fruits.insertOne(new Document("name", name));
    }
}
```

## POJO mapping on a typed collection

```java
MongoCollection<Fruit> fruits = mongoClient.getDatabase("fruit").getCollection("fruit", Fruit.class);
fruits.insertOne(new Fruit("apple"));
```

Quarkus registers the POJO codec automatically. The class needs a no-argument constructor, and public fields or getters with setters. Records work too. A property with a getter but no setter is stored, but it is `null` after reading. See [Mapping annotations](#mapping-annotations) for other shapes.

## Reactive client

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import java.util.List;
import io.quarkus.mongodb.reactive.ReactiveMongoClient;
import io.quarkus.mongodb.reactive.ReactiveMongoCollection;
import io.smallrye.mutiny.Uni;
import org.bson.Document;

@ApplicationScoped
public class ReactiveFruitStore {

    @Inject
    ReactiveMongoClient mongoClient;

    public Uni<List<Document>> list() {
        ReactiveMongoCollection<Document> fruits = mongoClient.getDatabase("fruit").getCollection("fruit");
        return fruits.find().collect().asList();
    }

    public Uni<Void> add(String name) {
        return mongoClient.getDatabase("fruit").getCollection("fruit")
                .insertOne(new Document("name", name))
                .replaceWithVoid();
    }
}
```

## Named clients

```properties
%prod.quarkus.mongodb.connection-string=mongodb://mongo1:27017
%prod.quarkus.mongodb.inventory.connection-string=mongodb://mongo2:27017
```

```java
import com.mongodb.client.MongoClient;
import io.quarkus.mongodb.MongoClientName;
import jakarta.inject.Inject;

@Inject
@MongoClientName("inventory")
MongoClient inventoryClient;
```

`@MongoClientName` works on `MongoClient` and `ReactiveMongoClient`. Client properties are listed in [configuration.md](./configuration.md#high-value-properties).

## Client customization

```java
import jakarta.enterprise.context.ApplicationScoped;
import com.mongodb.MongoClientSettings;
import io.quarkus.mongodb.runtime.MongoClientCustomizer;

@ApplicationScoped
public class OrdersClientCustomizer implements MongoClientCustomizer {

    @Override
    public MongoClientSettings.Builder customize(MongoClientSettings.Builder builder) {
        return builder.applicationName("orders");
    }
}
```

- The bean needs a CDI scope such as `@ApplicationScoped` or `@Dependent`. A class without a scope annotation is ignored.
- Add `@MongoClientName("name")` to target a named client. Without it, the default client is targeted.
- At most one customizer may target each client. Two fail at build time.

## Panache active record: `PanacheMongoEntity`

```java
import java.time.LocalDate;
import java.util.List;
import io.quarkus.mongodb.panache.PanacheMongoEntity;
import io.quarkus.mongodb.panache.common.MongoEntity;

@MongoEntity(collection = "persons")
public class Person extends PanacheMongoEntity {
    public String name;
    public LocalDate birth;
    public Status status;

    public static Person findByName(String name) {
        return find("name", name).firstResult();
    }

    public static List<Person> findAlive() {
        return list("status", Status.Alive);
    }
}

enum Status { Alive, Dead }
```

- `PanacheMongoEntity` adds `public ObjectId id`, populated by the driver on `persist()`.
- Without `@MongoEntity`, the collection is the simple class name (`Person`).
- Fields are public. Panache rewrites field access to getters and setters when you define them.

### Common operations

| Call | Behavior |
|------|----------|
| `person.persist()` | Inserts the entity |
| `person.update()` | Writes the current field values. Required after you change a field |
| `person.persistOrUpdate()` | Upserts in one query |
| `person.delete()` | Deletes the document |
| `Person.findById(ObjectId)` | Returns the entity or `null` |
| `Person.findByIdOptional(ObjectId)` | Returns `Optional<Person>` |
| `Person.findByIds(List<ObjectId>)` | Returns `List<Person>` |
| `Person.listAll()`, `Person.streamAll()` | All documents. `listAll` loads everything into memory |
| `Person.list("status", Status.Alive)` | PanacheQL query returning a list |
| `Person.count()`, `Person.count("status", Status.Alive)` | Counts |
| `Person.deleteById(id)`, `Person.deleteAll()` | Deletes by ID or everything |
| `Person.update("name", "Mortal").where("status", Status.Alive)` | Multi-document update, returns `long` |

## Custom ID: `PanacheMongoEntityBase`

```java
import org.bson.codecs.pojo.annotations.BsonId;
import io.quarkus.mongodb.panache.PanacheMongoEntityBase;
import io.quarkus.mongodb.panache.common.MongoEntity;

@MongoEntity(collection = "products")
public class Product extends PanacheMongoEntityBase {

    @BsonId
    public String sku;

    public String name;
}
```

With a custom ID you assign the value yourself.

## Repository pattern: `PanacheMongoRepository`

```java
import jakarta.enterprise.context.ApplicationScoped;
import java.util.List;
import io.quarkus.mongodb.panache.PanacheMongoRepository;

@ApplicationScoped
public class PersonRepository implements PanacheMongoRepository<Person> {

    public Person findByName(String name) {
        return find("name", name).firstResult();
    }

    public List<Person> findAlive() {
        return list("status", Status.Alive);
    }
}
```

- The repository has the same operations as the active record. Inject it instead of calling static methods.
- The entity can be a plain POJO with `public ObjectId id;` instead of extending a Panache class. Use `PanacheMongoRepositoryBase<Entity, Id>` with a custom ID type.

## PanacheQL and native queries

| Form | Expands to |
|------|------------|
| `find("name", name)` | `{"name": ?1}` |
| `find("name = ?1 and status = ?2", name, status)` | `{"$and": [{"name": ?1}, {"status": ?2}]}` |
| `find("amount > ?1 and amount < ?2", 10, 30)` | `{"$and": [{"amount": {"$gt": ?1}}, {"amount": {"$lt": ?2}}]}` |
| `find("name = :name", Map.of("name", name))` | Same, with a named parameter |
| `find("{'lastname': ?1}", name)` | Native query, passed through as-is |

Operators: `and`, `or`, `=`, `>`, `>=`, `<`, `<=`, `!=`, `is null`, `is not null`, `in`, and `like`. `and` binds stronger than `or`; use parentheses to change that: `(name = ?1 or name = ?2) and amount > ?3`.

- `like` maps to MongoDB `$regex`. Its pattern is a regular expression, not SQL `LIKE`.
- PanacheQL uses Java field names. Native queries use the stored document field names. See [Mapping annotations](#mapping-annotations).

## Paging, ranges, and sorting

```java
import io.quarkus.mongodb.panache.PanacheQuery;
import io.quarkus.panache.common.Page;
import io.quarkus.panache.common.Sort;

PanacheQuery<Person> alive = Person.find("status", Status.Alive).page(Page.ofSize(25));
List<Person> firstPage = alive.list();
List<Person> secondPage = alive.nextPage().list();
int pages = alive.pageCount();

List<Person> sorted = Person.list("status", Sort.by("name").and("birth"), Status.Alive);
```

- `PanacheQuery` also has `range(int start, int end)`, `count()`, `firstResult()`, and `singleResult()`.
- A query uses either pages or a range. Page methods on a range query throw `UnsupportedOperationException`.

## Projections: `@ProjectionFor`

```java
import java.util.List;
import io.quarkus.mongodb.panache.PanacheQuery;
import io.quarkus.mongodb.panache.common.ProjectionFor;

@ProjectionFor(Person.class)
public class PersonName {
    public String name;
}

List<PersonName> names = Person.find("status", Status.Alive)
        .project(PersonName.class)
        .list();
```

- Annotate the projection class with `@ProjectionFor` and the entity class. Without it, fields that have `@BsonProperty` in the entity stay `null`, without an error.
- MongoDB loads only the listed fields. The ID is always returned.
- Projections work with PanacheQL and native queries.

## Reactive entity: `ReactivePanacheMongoEntity`

```java
import io.quarkus.mongodb.panache.reactive.ReactivePanacheMongoEntity;
import io.smallrye.mutiny.Uni;
import java.util.List;

public class ReactivePerson extends ReactivePanacheMongoEntity {
    public String name;

    public static Uni<List<ReactivePerson>> findByName(String name) {
        return list("name", name);
    }
}
```

- Instance methods return `Uni`: `persist()`, `update()`, `persistOrUpdate()`, `delete()`. Static methods return `Uni`, and `stream` methods return `Multi`.
- `ReactivePanacheMongoRepository<Entity>` provides the same methods for the repository pattern.

## Mapping annotations

| Annotation | Use |
|------------|-----|
| `@MongoEntity(collection, database, clientName, readPreference)` | Overrides the collection, database, client, or read preference. Defaults: simple class name, the configured database, and the default client |
| `@BsonProperty("name")` | Stored document field name |
| `@BsonId` | Marks the ID field when you do not use `PanacheMongoEntity` |
| `@BsonIgnore` | Excludes a field or accessor from the document |
| `@BsonCreator` | Uses a constructor when no no-argument constructor exists (Kotlin data classes) |
| `@BsonDiscriminator` | Stores several subtypes in one collection with a discriminator field |

The database is chosen in this order: `@MongoEntity(database=...)`, then a `MongoDatabaseResolver` that returns a value, then `quarkus.mongodb.database`.

## Multi-database resolution

```java
import jakarta.enterprise.context.RequestScoped;
import jakarta.inject.Inject;
import io.quarkus.mongodb.panache.common.MongoDatabaseResolver;
import org.eclipse.microprofile.jwt.JsonWebToken;

@RequestScoped
public class TenantDatabaseResolver implements MongoDatabaseResolver {

    @Inject
    JsonWebToken jwt;

    @Override
    public String resolve() {
        return jwt.getClaim("tenant");
    }
}
```

The resolver reads the tenant from a claim in the authenticated token. `JsonWebToken` needs `quarkus-oidc` or `quarkus-smallrye-jwt`. A resolver that reads a header lets the client choose the tenant. The application must then check that the authenticated user belongs to that tenant. A request without the claim gets `null`, so Panache uses `quarkus.mongodb.database`. See [patterns.md](./patterns.md#pattern-per-tenant-databases) for the setup.

## Imperative transactions

- `@Transactional` on a method starts a MongoDB transaction. See [patterns.md](./patterns.md#pattern-transactional-write-across-two-collections) for an example.
- Panache operations inside it join that transaction. If the method fails, they are rolled back.
- Quarkus commits after the JTA transaction has completed. A failed commit is only logged, so the caller does not see it. See [patterns.md](./patterns.md#pattern-transaction-that-reports-a-failed-commit) for the alternative.
- `io.quarkus.mongodb.panache.Panache.getSession()` returns the driver `ClientSession` inside the transaction and `null` outside it. Pass it to driver calls that must join the transaction.

## Reactive transactions

```java
import io.quarkus.mongodb.panache.common.reactive.Panache;
import io.smallrye.mutiny.Uni;

public Uni<Void> addPerson(ReactivePerson person) {
    return Panache.withTransaction(() -> person.persist().replaceWithVoid());
}
```

`Panache.withTransaction` commits when the returned `Uni` succeeds and aborts on failure. This support is experimental.

## Liquibase factory

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import io.quarkus.liquibase.mongodb.LiquibaseMongodbFactory;
import liquibase.Liquibase;
import liquibase.exception.LiquibaseException;

@ApplicationScoped
public class MigrationService {

    @Inject
    LiquibaseMongodbFactory factory;

    public void migrate() throws LiquibaseException {
        try (Liquibase liquibase = factory.createLiquibase()) {
            liquibase.update(factory.createContexts(), factory.createLabels());
        }
    }
}
```

For a named client, inject the factory with `@LiquibaseMongodbClient("name")`. Startup migration is in [configuration.md](./configuration.md#liquibase).

## See Also

- [../data-panache/README.md](../data-panache/README.md) - relational Panache, same programming model
- [../data-migrations/README.md](../data-migrations/README.md) - SQL migrations and general Liquibase concepts
