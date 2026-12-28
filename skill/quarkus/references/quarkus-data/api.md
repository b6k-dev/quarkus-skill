# Quarkus Data Hibernate API Reference

Use this file for the entity base types, repository methods, metamodel, pagination, and REST parameters of Quarkus Data Hibernate.

## Dependencies

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-data-hibernate</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-jdbc-postgresql</artifactId>
</dependency>
```

The annotation processor is required. Without it the repository interfaces get no implementation, and the `Cat_` metamodel is not generated. Add it to `maven-compiler-plugin` in `<build><plugins>`:

```xml
<plugin>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <annotationProcessorPathsUseDepMgmt>true</annotationProcessorPathsUseDepMgmt>
        <annotationProcessorPaths>
            <path>
                <groupId>io.quarkus</groupId>
                <artifactId>quarkus-data-processor</artifactId>
            </path>
        </annotationProcessorPaths>
    </configuration>
</plugin>
```

Gradle:

```gradle
implementation("io.quarkus:quarkus-data-hibernate")
implementation("io.quarkus:quarkus-jdbc-postgresql")

annotationProcessor enforcedPlatform("${quarkusPlatformGroupId}:${quarkusPlatformArtifactId}:${quarkusPlatformVersion}")
annotationProcessor 'io.quarkus:quarkus-data-processor'
```

`jakarta.data:jakarta.data-api` is a compile-time dependency of `quarkus-data-hibernate`. You do not need to declare it for `jakarta.data.*` imports.

## Entity base types

| Base type | Session | ID | Repository supertype |
|-----------|---------|----|----------------------|
| `ManagedEntity` | Managed (`Session`), blocking | `Long` generated | `ManagedRepository<E>` |
| `RecordEntity` | Stateless (`StatelessSession`), blocking | `Long` generated | `RecordRepository<E>` |
| `ManagedEntity.Reactive` | Managed, reactive | `Long` generated | `ManagedRepository.Reactive<E>` |
| `RecordEntity.Reactive` | Stateless, reactive | `Long` generated | `RecordRepository.Reactive<E>` |

`ManagedEntity` and `RecordEntity` extend `WithId.AutoLong`. `WithId.AutoString` (`String` id) and `WithId.AutoUUID` (`UUID` id) generate the value with `@UuidGenerator`. They add no `persist()` or `insert()` methods to the entity, so use a repository that extends `ManagedRepository.CustomId<E, String>` (or `RecordRepository.CustomId`) for those calls.

For a fully custom ID, implement `ManagedEntity.CustomId` (or `RecordEntity.CustomId`) and declare the repository as `ManagedRepository.CustomId<E, ID>`. You set the ID yourself:

```java
import io.quarkus.data.hibernate.ManagedEntity;
import io.quarkus.data.hibernate.ManagedRepository;
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import org.hibernate.annotations.processing.Find;

@Entity
public class CatWithId implements ManagedEntity.CustomId {
    @Id
    public String id;
    public String name;

    public interface Repo extends ManagedRepository.CustomId<CatWithId, String> {
        @Find
        CatWithId findByName(String name);
    }
}
```

## Entities

```java
import io.quarkus.data.hibernate.ManagedEntity;
import jakarta.persistence.Entity;

import java.time.LocalDate;

@Entity
public class Cat extends ManagedEntity {
    public String name;
    public LocalDate birth;
    public Breed breed;

    public enum Breed { CUTE, HAIRLESS }
}
```

Fields are `public`. No getters or setters are needed.

## Repositories and query methods

Nest the repository interface in the entity. It is injectable and also reachable as `Cat_.repo()`.

```java
import io.quarkus.data.hibernate.ManagedEntity;
import io.quarkus.data.hibernate.ManagedRepository;
import jakarta.persistence.Entity;
import org.hibernate.annotations.processing.Find;
import org.hibernate.annotations.processing.HQL;

import java.time.LocalDate;
import java.util.List;

@Entity
public class Cat extends ManagedEntity {
    public String name;
    public LocalDate birth;
    public Breed breed;

    public enum Breed { CUTE, HAIRLESS }

    public interface Repo extends ManagedRepository<Cat> {
        @Find
        Cat findByName(String name);

        @HQL("where breed = CUTE")
        List<Cat> findCute();

        @HQL("delete from Cat where name = :name")
        long deleteByName(String name);
    }
}
```

- `@Find`: the query is built from the parameters. Each parameter name must match an entity field (`no matching field named 'nme'` is a build error). The method name does not select the field.
- `@HQL`: HQL, checked at build time (`Could not interpret path expression 'nam'` is a build error). Named parameters (`:name`) bind to method parameters with the same name.
- Return types: `E`, `Optional<E>`, `List<E>`, or `int` and `long` for `update` and `delete` queries.
- A method that returns `E` throws `NoResultException` when no row matches. Return `Optional<E>` when a row may be missing. Both throw `NonUniqueResultException` when several rows match.

Injection:

```java
import jakarta.inject.Inject;

@Inject
Cat.Repo repo;
```

## Jakarta Data repositories

Put `jakarta.data.repository.Repository` on an interface that extends `CrudRepository`. The entity can be a plain `@Entity` class without a base type:

```java
import jakarta.data.repository.CrudRepository;
import jakarta.data.repository.Find;
import jakarta.data.repository.Query;
import jakarta.data.repository.Repository;

import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;

@Repository
public interface InvoiceRepository extends CrudRepository<Invoice, Long> {
    @Find
    Optional<Invoice> findByNumber(String number);

    @Query("where total > ?1 order by total")
    List<Invoice> above(BigDecimal total);
}
```

- `CrudRepository` brings `insert`, `update`, `save`, `delete`, and `findById`. The repository is stateless, so a changed field is written only by `update` or `save`.
- `@Find` and `@Query` work the same way as `@Find` and `@HQL` above. `@Query` takes Jakarta Data Query Language (JD-QL).
- Without `@Repository`, the build fails with `repository must be backed by a 'StatelessSession'`.

The same annotations work in a repository that extends `RecordRepository`:

```java
import io.quarkus.data.hibernate.RecordEntity;
import io.quarkus.data.hibernate.RecordRepository;
import jakarta.data.repository.Find;
import jakarta.data.repository.Query;
import jakarta.persistence.Entity;

import java.util.List;

@Entity
public class Dog extends RecordEntity {
    public String name;
    public int weight;

    public interface Repo extends RecordRepository<Dog> {
        @Find
        Dog findByName(String name);

        @Query("where weight > 5")
        List<Dog> heavy();
    }
}
```

The two kinds of repositories throw different exceptions:

| Problem | `@Repository` with `CrudRepository` | `RecordRepository` |
|---------|-------------------------------------|--------------------|
| No row, and the method returns `E` | `EmptyResultException` | `NoResultException` |
| Several rows, and the method returns one entity | `NonUniqueResultException` | `NonUniqueResultException` |
| `insert` violates a constraint, including `NOT NULL` | `EntityExistsException` | `org.hibernate.exception.ConstraintViolationException` |
| `update` of a deleted row, or of a changed row with `@Version` | `OptimisticLockingFailureException` | `org.hibernate.StaleObjectStateException` |

The exceptions of `@Repository` are in `jakarta.data.exceptions`. `NoResultException` and `NonUniqueResultException` of `RecordRepository` are in `jakarta.persistence`.

## Several persistence units

- `@Repository(dataStore = "audit")` binds a repository to the unit `audit`. The annotation also works on a nested `ManagedRepository` or `RecordRepository`. Without it, the repository uses the default unit.
- Only one unit can have entities that extend `ManagedEntity`, and only one can have entities that extend `RecordEntity`. In the other units, use plain entities, or implement `RecordEntity.CustomId` and declare the `@Id` field yourself.
- How entities get into a unit is in [../data-orm-advanced/api.md](../data-orm-advanced/api.md#attaching-entities-to-a-unit).

## Security on repository methods

Add `quarkus-security` to the dependencies. Put a security annotation on a `@Find` method, or on the repository interface:

```java
import io.quarkus.data.hibernate.ManagedEntity;
import io.quarkus.data.hibernate.ManagedRepository;
import jakarta.annotation.security.RolesAllowed;
import jakarta.persistence.Entity;
import org.hibernate.annotations.processing.Find;

import java.util.List;

@Entity
public class Cat extends ManagedEntity {
    public String name;

    public interface Repo extends ManagedRepository<Cat> {
        @RolesAllowed("admin")
        @Find
        List<Cat> findByName(String name);
    }
}
```

A Jakarta REST method that calls `findByName` returns 401 to an anonymous caller, 403 to a caller without the `admin` role, and 200 to a caller with it. The annotation does not cover inherited methods such as `findById`. On a repository with a security annotation, `findById` fails with HTTP 500, so use a `@Find` method there. See [../security-core/README.md](../security-core/README.md) for identity setup.

## Repository operations

Methods inherited from `ManagedRepository<E>`. The stateless `RecordRepository<E>` offers the same query methods, with `insert(E)`, `update(E)`, `delete(E)`, and `upsert(E)` in place of `persist`.

| Method | Use |
|--------|-----|
| `persist(E)`, `delete(E)`, `isPersistent(E)` | Entity operations on a managed instance |
| `findById(ID)`, `findByIdOptional(ID)`, `deleteById(ID)` | By primary key |
| `listAll()`, `streamAll()`, `count()`, `deleteAll()` | Whole table |
| `findAll()` | Returns a query object for `.sort(...)` and `.pages()` |
| `find(String, Object...)`, `list(...)`, `count(...)`, `delete(...)` | Panache query language, see below |
| `flush()`, `getSession()` | Session access |

Entity instance methods: `persist()`, `persistAndFlush()`, `delete()`, `isPersistent()`. Stateless entities: `insert()`, `update()`, `upsert()`, `delete()`.

To insert several rows, pass a collection to the stateless repository: `insert(Iterable<E>)` or `insert(Stream<E>)`.

## Non-type-safe queries

Use the query strings when no finder method fits. The shorthand forms come from the Panache query language:

```java
Cat tom = repo.find(Cat_.NAME, "Tom").singleResult();
List<Cat> cute = repo.list("breed = ?1", Cat.Breed.CUTE);
long hairless = repo.count("breed = ?1", Cat.Breed.HAIRLESS);
List<Cat> byField = repo.list(Cat_.BREED, Cat.Breed.CUTE);
```

`find(...)` returns a query that accepts `.sort(...)`, `.pages()`, `.list()`, `.singleResult()`, and `.stream()`. The `list(...)`, `listAll()`, `stream(...)`, and `streamAll()` shortcuts take no sort argument.

## Metamodel

The processor generates `Cat_` next to `Cat`.

- `Cat_.repo()` returns the same repository as injecting `Cat.Repo`.
- `Cat_.NAME`, `Cat_.BREED`, and the other fields are attribute names for type-safe query shorthands.
- `Cat_.repo().deleteAll()` runs with the same transaction rules as any repository write.

## Pagination and sorting

```java
import jakarta.data.Order;
import jakarta.data.Sort;
import jakarta.data.page.PageRequest;

List<Cat> page = repo.findAll()
        .pages().request(PageRequest.ofPage(2, 2, true))
        .sort(Order.by(Sort.asc("name")))
        .list();
```

- `PageRequest.ofPage(page, size, requestTotal)`: `page` is 1-based.
- `sort` goes on the query returned by `findAll()` or `find(...)`, before `.list()`.
- `Sort.asc("name")` and `Sort.desc("birth")` sort one field. `Order.by(...)` combines several.

## REST parameters

When `quarkus-rest-jackson` is on the classpath, these types bind from query parameters on Jakarta REST methods:

| Parameter type | Query parameters | Defaults |
|----------------|------------------|----------|
| `PageRequest` | `page`, `size`, `requestTotal` | `page=1`, `size=10`, `requestTotal=true` |
| `Order<T>` | `sort`, repeatable | `Order.by()` (no sort) |
| `Sort<T>` | `sort`, one value | `null` |
| `Limit` | `limit`, `startAt`, `endAt` | `null`; `startAt=1` |
| `Direction` | `direction` (`ASC` or `DESC`) | `null` |

- A `sort` value prefixed with `-` sorts descending: `sort=name&sort=-birth`.
- Invalid numbers such as `page=0` or `size=0` are answered with `400`. The binding does not limit `size` and does not check the `sort` fields, so check both yourself. See [patterns.md](./patterns.md#pattern-paginated-sorted-rest-list).
- Only offset paging binds. Query parameters build the `PageRequest` with `ofPage`, so cursor modes are not available from query parameters.

A method that returns `jakarta.data.page.Page<T>` is serialized as an object, not as a list:

```json
{"content":[...],"hasNext":true,"hasPrevious":true,"totalElements":5,"totalPages":3}
```

`totalElements` and `totalPages` appear only when the `PageRequest` has `requestTotal=true`.

## Transactions and flush

- A managed write such as `persist()` needs an active transaction. Put `@Transactional` (`jakarta.transaction.Transactional`) on the method. A call outside one throws `jakarta.persistence.TransactionRequiredException`.
- A managed entity is flushed at commit: a field change in a `@Transactional` method is written without `update()`.
- A stateless entity is not tracked. Call `update()` after changing a field, or the change is lost.
- A stateless write outside a transaction does not fail. It is saved at once, and it stays when the next statement fails. Put `@Transactional` on every method that writes.
- A stateless `update()` on a deleted row fails. With a `@Version` field, it also fails on a row that another writer changed. The exceptions are in [Jakarta Data repositories](#jakarta-data-repositories).
- Without `@Version`, a stateless `update()` on a row that another writer changed overwrites that change. See [gotchas.md](./gotchas.md).

## See Also

- [../data-panache/README.md](../data-panache/README.md) - Classic Panache APIs with other imports
- [../data-orm/README.md](../data-orm/README.md) - Entities, sessions, and transactions underneath
- [../data-orm-advanced/README.md](../data-orm-advanced/README.md) - Several persistence units and multitenancy
- [../data-reactive/README.md](../data-reactive/README.md) - Reactive variants in depth
- [../security-core/README.md](../security-core/README.md) - Security annotations and permission checks
