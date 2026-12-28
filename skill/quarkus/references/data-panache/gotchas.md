# Quarkus Data Panache Gotchas

Common Panache pitfalls, symptoms, and fixes.

## Transactions and writes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `persist()`, `delete()`, or `update()` throws `TransactionRequiredException`: `Transaction is not active` | Write operation runs outside a transaction | Put `@Transactional` on the endpoint or service method |
| `EntityExistsException: Detached entity passed to persist` | The entity already has a generated ID, for example from a JSON request body | Accept a request record without an ID, and create the entity in the method |
| Data appears changed in memory but not yet in SQL | Hibernate flush is deferred until commit or before a query | Use `flush()` or `persistAndFlush()` only when early feedback is required |
| A previously loaded entity still has the old value after `update()`, or remains after `delete()` | Bulk HQL mutations bypass the persistence context | Clear the persistence context after the bulk operation, or refresh an updated entity. See [api.md](./api.md#common-crud-helpers). |
| A `@Version` attribute does not change after `update(...)` | A plain bulk update does not touch the version column | Write `update versioned ...` in the HQL |
| Commit fails with an optimistic locking conflict | Another transaction changed the row first | See [data-orm optimistic locking](../data-orm/api.md#optimistic-locking) |

## Streams and query loading

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `streamAll()` throws `ContextNotActiveException` in a plain thread | No request context and no transaction is active | Annotate the CDI bean method that runs the stream with `@ActivateRequestContext`. See [api.md](./api.md#streams). |
| Large table causes memory pressure | `listAll()` or broad `list()` loads too much data | Switch to `find()` with paging or a projection |

## Results and REST status codes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| REST endpoint returns 500 for a missing row | `singleResult()` throws `NoResultException`, which has no mapping | Use `findByIdOptional(id)` or `singleResultOptional()` with `orElseThrow(NotFoundException::new)`. See [api.md](./api.md#missing-and-duplicate-results). |
| REST endpoint returns 500 for a sort name from the client | `Sort` does not check attribute names | Check the sort name against an allowlist. See [patterns.md](./patterns.md#pattern-paging-with-a-limit-and-a-sort-allowlist). |
| REST endpoint returns 500 for a page size of 0 or a negative index | `Page` throws `IllegalArgumentException` | Validate the index and clamp the size before `page(...)` |

## Entities in REST responses

A REST method keeps its request context open while the entity is written to the response. Two problems follow:

- Lazy associations load during serialization, with extra queries for each entity.
- A bidirectional association never ends: the JSON repeats the cycle until serialization fails. The client still gets status 200, with a truncated body.

Return a DTO or a projection instead. See [api.md](./api.md#projections).

## Entity enhancement and field access

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Reading an entity field returns a transformed value or writing it runs custom logic | Panache rewrites public field access to getter/setter calls | Account for custom accessors on direct field reads and writes. See [api.md](./api.md#entity-field-access-and-bytecode-enhancement). |
| `IllegalStateException` with `did you forget to annotate your entity with @Entity?`, although the entity has the annotation | The entity is in an external JAR that Quarkus does not index | Add an empty `META-INF/beans.xml` to that JAR |

## Persistence-unit and model boundaries

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Entity does not work with multiple persistence units the way expected | A Panache entity can belong to only one persistence unit | Split the model per unit or drop to lower-level ORM patterns where needed |

## Projection pitfalls

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `project(Class)` selects the wrong constructor or fails unexpectedly | DTO has multiple constructors and none is explicitly marked | Use a single constructor, or annotate the intended one with `@ProjectedConstructor` |
| Projection fails with a message about parameter names | Compiler does not retain parameter names | Set `maven.compiler.parameters` to `true`, as described in [api.md](./api.md#projections) |
| `SemanticException: Could not interpret path expression 'ownerName'` | A constructor parameter of the DTO has no entity field with this name | Rename the parameter, or annotate it with `@ProjectedFieldName("owner.name")` |
| `SemanticException: Missing constructor for type '...'` with a nested DTO | The class of the nested DTO is not marked, so Panache selects the entity for this parameter | Annotate the class of the nested DTO with `@NestedProjectedClass` |
| Projection works on the JVM, but the native executable throws `ArrayIndexOutOfBoundsException` | DTO is not retained for reflection | Add `@RegisterForReflection` to the projection class |

## Query shorthand pitfalls

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Simplified query does something unexpected | Shorthand expansion differs from the intended HQL | Use full HQL when the short form is no longer obvious |
| A search returns every row for a value that contains quotes or `or` | User input is concatenated into the query string | Bind the input as a parameter. See [api.md](./api.md#simplified-queries). |
| Paging helpers fail after using `range()` | Page and range state are mutually exclusive on one query | Call `page(...)` to clear the range, or stay with one navigation style |

## See Also

- [../data-orm/README.md](../data-orm/README.md) - Optimistic locking, sessions, and fetching
