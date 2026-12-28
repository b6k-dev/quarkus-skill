# Quarkus Data Hibernate Gotchas

Symptom tables for Quarkus Data Hibernate. Entity and repository shapes are in [api.md](./api.md).

## Imports and mixed APIs

Quarkus Data Hibernate uses the `io.quarkus.data.hibernate` package. Classic Panache uses `io.quarkus.hibernate.orm.panache`, and reactive Panache uses `io.quarkus.hibernate.reactive.panache`. These names are easy to mix up, so check the import first.

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `cannot find symbol` on `ManagedEntity`, `ManagedRepository`, or `RecordRepository` | Import from the classic `io.quarkus.hibernate.orm.panache` package, or no `quarkus-data-hibernate` dependency | Import from `io.quarkus.data.hibernate` and add `quarkus-data-hibernate` |
| `cannot find symbol` on `PanacheEntity` or `PanacheRepository` after switching to this module | Classic types come from `quarkus-hibernate-orm-panache`, which this module does not add | Add that dependency, or move the entity to `ManagedEntity` |
| Wrong `@Find` annotation resolved | `@Find` exists in `org.hibernate.annotations.processing` and in `jakarta.data.repository` | Import the one that matches the query style: `@HQL` pairs with Hibernate's `@Find`, `@Query` pairs with Jakarta Data's `@Find` |
| `cannot find symbol` on `@HQL` or `@Query` | Annotation imported from the other family | `@HQL` is `org.hibernate.annotations.processing.HQL`; `@Query` is `jakarta.data.repository.Query` |

## Build and generated code

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `cannot find symbol: variable Cat_` | The annotation processor is not configured, so the metamodel is not generated | Add `quarkus-data-processor` to `annotationProcessorPaths` (Maven) or `annotationProcessor` (Gradle) |
| `UnsatisfiedResolutionException: Unsatisfied dependency for type Cat$Repo` at build | Same: the repository implementation is not generated | Same fix as above |
| `no matching field named 'nme' in entity class` | An `@Find` parameter name does not match an entity field. The method name does not matter | Rename the parameter to the field name |
| `Could not interpret path expression 'nam'` | `@HQL` or `@Query` refers to a field that does not exist | Fix the field name in the query |
| `Panache entities do not support being attached to several persistence units`, for `ManagedEntity` or `RecordEntity` itself | Entities in two units extend the same base type | Extend it in one unit only, see [api.md](./api.md#several-persistence-units) |
| `Unknown entity type` from a repository, although the entity exists | The entity is in a named unit, and the repository uses the default unit | Add `@Repository(dataStore = "<unit>")` |
| `repository must be backed by a 'StatelessSession'` | A repository extends only a `jakarta.data.repository` interface, such as `CrudRepository`, and has no `@Repository` annotation | Add `@jakarta.data.repository.Repository`, or extend `RecordRepository<E>`, see [api.md](./api.md#jakarta-data-repositories) |

## Transactions and flush

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `jakarta.persistence.TransactionRequiredException` on `persist()` or `delete()` | Managed write outside a transaction | Put `@Transactional` on the service method that makes the call |
| `No active transaction for update or delete query` on a `delete` finder method | HQL delete called outside a transaction | Same fix |
| Field change on a `RecordEntity` is not in the database | Stateless entities are not dirty-checked | Call `update()` on the entity or the repository |
| The first of several stateless writes is in the database, although the method failed | There was no transaction. Each stateless write was saved on its own, without an error | Put `@Transactional` on the method |
| `StaleObjectStateException`, or `OptimisticLockingFailureException` from a Jakarta Data repository, on `update()` | Another writer deleted the row, or changed it and the entity has a `@Version` | Treat it as a conflict: answer `409`, or reload the row and retry |
| An exception mapper for `StaleObjectStateException` or `ConstraintViolationException` is not called | A `@Repository` interface with `CrudRepository` throws the types of `jakarta.data.exceptions` | Map those types, see [api.md](./api.md#jakarta-data-repositories) |
| `jakarta.data.exceptions.EntityExistsException`, although no such row exists | The repository throws it for every violated constraint, including `NOT NULL` and foreign keys | Look at the cause, an `org.hibernate.exception.ConstraintViolationException` |
| Another writer's change is overwritten, no error | A stateless `update()` without `@Version` writes all fields of the stale copy | Add `@Version public int version;` to the entity. A stale `update()` then fails |

## Finder methods

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `NoResultException` or `EmptyResultException` from a finder method, often as HTTP 500 | The method returns the entity type, and no row matches | Return `Optional<E>`, and map an empty result to `404` |
| `NonUniqueResultException` from a finder method | Several rows match, and the method returns one entity or an `Optional` | Return `List<E>`, or add a unique constraint for the field |

## Security on repositories

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| HTTP 500: `Your repository class ... was not properly detected and assigned an entity type`, from `findById` | A security annotation on the repository makes `findById` (an inherited method) fail. Without the annotation `findById` works | Use a `@Find` method on the secured repository, or keep `findById` on an unsecured repository |

## Pagination and REST parameters

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| HTTP 500 with `Could not interpret path expression` for a list request | The client sent a `sort` field that the entity does not have | Compare the sort fields with a fixed set and answer `400`, see [patterns.md](./patterns.md#pattern-paginated-sorted-rest-list) |
| `totalElements` and `totalPages` missing from the JSON | `requestTotal=false` in the query string or `PageRequest.ofPage(page, size, false)` | Send `requestTotal=true`, or use the default |
| Results come back in no defined order from `list(...)`, `listAll()`, or `stream(...)` | Shortcut methods take no sort argument | Call `findAll()` or `find(...)`, then `.sort(...)`, then `.list()` |
| `cursor` or `next` paging is not available from query parameters | Query-parameter binding builds offset pages only | Use `page` and `size` |
