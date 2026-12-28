# Quarkus Reactive Data Gotchas

Use this file when reactive persistence fails at runtime or behaves unexpectedly.

## Sessions and transactions

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| A write returns success but the row is not in the database | `persist()` ran without a transaction, in the session that Quarkus REST opens on demand | Add `@WithTransaction` to the method |
| `IllegalStateException: No current Mutiny.Session found` | A Panache operation runs outside a reactive session, or the annotation opened a session for another persistence unit than the one of the entity | Annotate the CDI method with `@WithSession`, `@WithSessionOnDemand`, or `@WithTransaction`, use `Panache.withSession` or `Panache.withTransaction`, or use `@Transactional` with an injected `Mutiny.Session`. For a named unit, write `@WithTransaction("users")` |
| `UnsupportedOperationException: Calling a method annotated with @WithTransaction from a method annotated with @Transactional is not supported` (or the reverse) | A `@Transactional` method calls a Panache-annotated method, or the reverse | Choose one transaction style and use it consistently across the application; do not nest them |
| `UnsupportedOperationException: @Transactional on Reactive methods supports only Transactional.TxType.REQUIRED` | The annotation requests another `TxType` | Use `TxType.REQUIRED`, the default |
| `ClassCastException: class ...UniCreateFromDeferredSupplier cannot be cast to class ...` on a reactive `@Transactional` method | The method does not return `Uni`, but for example `Multi`, `CompletionStage`, or a plain type | Return `Uni` |
| A `@Transactional` method is called, but its body never runs, and nothing is logged | The method returns `void` and is called on the event loop | Return `Uni<Void>`, and make it part of the pipeline of the caller |
| `No current Mutiny.Session found`, although the method has `@Transactional`, or `HR000068: This method should exclusively be invoked from a Vert.x EventLoop thread` | The caller runs on a worker or virtual thread: a `@Blocking` endpoint, an endpoint with a plain return type, or a `void` job | Return `Uni` from the caller and remove `@Blocking`, or call the method through `VertxContextSupport` (see [api.md](./api.md#calling-thread)) |
| Same transaction appears in unrelated reactive pipelines | Declarative `@Transactional`, `@WithTransaction`, `@WithSession`, or `@WithSessionOnDemand` methods are combined with `Uni.combine()` or `Uni.join()` | Do not combine declaratively transactional methods; run independent work in separate explicit sessions or one explicit transaction |
| Blocking worker code cannot see or participate in the reactive transaction | Reactive transactions exist only inside the reactive pipeline | Keep transactional work in the reactive pipeline; do not expect worker-thread code to join |
| `IllegalStateException: No current Vertx context found`, or with `@Transactional` a `NullPointerException` with `"context" is null` | The caller has no Vert.x context, for example a `StartupEvent` observer or a plain `@Test` method | Call the method through `VertxContextSupport` (see [api.md](./api.md#calling-thread)); in tests use `@RunOnVertxContext` |
| `HR000069: Detected use of the reactive Session from a different Thread` or interleaved results | One stateful session is shared across threads or parallel pipelines | Open one session per reactive pipeline on its event loop; do not share a session between threads; use separate sessions or connections for parallel work |
| `IllegalStateException: There is already a stateless session opened for this persistence unit` | A Panache entity or repository operation runs inside `@WithTransaction(stateless = true)` or `@WithSession(stateless = true)` | Call the injected `Mutiny.StatelessSession` directly, or use a stateful transaction for Panache operations |
| `LazyInitializationException: HR000056: Collection cannot be initialized` | A lazy collection or association is read directly without being fetched | Use `Mutiny.fetch(collection)`, `session.fetch(...)`, a fetch join, or a DTO projection |
| Build fails with `Panache entities do not support being attached to several persistence units` | The packages of two units overlap; a package includes its subpackages | Give each unit separate packages (see [configuration.md](./configuration.md#named-persistence-units)) |
| Startup fails complaining about `persistence.xml` | Hibernate Reactive cannot be configured through `persistence.xml` | Remove `persistence.xml` and configure `application.properties` |

## Hibernate ORM and Hibernate Reactive

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Blocking Hibernate ORM starts even though only Hibernate Reactive is wanted | A JDBC driver is present and `jdbc.enabled` is inferred from the available JDBC datasource | Set `quarkus.hibernate-orm.jdbc.enabled=false` |
| A persistence unit has no reactive stack | No reactive datasource is available, or `reactive.enabled` was disabled | Configure `quarkus.datasource.reactive.url` for that unit and leave `quarkus.hibernate-orm.reactive.enabled` enabled |
| Entity changes are invisible when switching between blocking and reactive code | Hibernate ORM and Hibernate Reactive do not share a persistence context | Use one stack per method, commit before switching, and reload entities on the other side |

## Reactive Panache queries

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `UnsupportedOperationException` on paging methods after `range(...)` | Ranges and pages are mutually exclusive on `PanacheQuery` | Use either `range(...)` or `page(...)` consistently |
| Projection fails to instantiate the DTO or complains about missing attributes | Parameter names were not compiled, the wrong constructor was chosen, or a referenced relation needs an explicit path | Compile with `-parameters`, annotate the selected constructor with `@ProjectedConstructor`, use `@ProjectedFieldName`, and add `@RegisterForReflection` |
| Projected query fails when it also contains `select new` | HQL `select new` and `.project(...)` cannot be combined | Use one projection mechanism |
| `IllegalStateException` with `did you forget to annotate your entity with @Entity?`, although the entity has the annotation | The entity is in an external JAR that Quarkus does not index | Add an empty `META-INF/beans.xml` to that JAR |
| Named query is not found | The name does not use the `#` prefix or is not declared on an entity or superclass | Call `find("#Name", ...)` and declare `@NamedQuery` on the entity class or its superclass |

## Reactive SQL clients

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| SQL syntax error at a query parameter | Wrong placeholder syntax for the database | Use `$1`, `$2` for PostgreSQL; `?` for MySQL, MariaDB, Db2, and Oracle; `@p1, @p2` for SQL Server |
| Only the first result of a batch is inspected | Batch results are a `RowSet` chain and later results require `next()` | Loop through `rows.next()` until it returns `null` |
| Enabling pipelining has no effect on MySQL | The Vert.x MySQL client defaults to a pipelining limit of 1, which disables it | Set `quarkus.datasource.reactive.mysql.pipelining-limit` above 1; PostgreSQL pipelines up to 256 by default |
| `ERROR: unnamed prepared statement does not exist (26000)` behind a load balancer | A level 7 proxy breaks session affinity for prepared statements | Set `quarkus.datasource.reactive.postgresql.use-layer7-proxy=true` |
| Unix socket connection fails | Native transport is not enabled or the socket URL shape is wrong | Enable native transport; for PostgreSQL use the directory and port, for MySQL use the full `host` socket path |
| Injection of a named pool is unsatisfied | The injection point lacks the matching `@ReactiveDataSource` qualifier or the named datasource is not configured | Add `@ReactiveDataSource("name")` and configure `quarkus.datasource."name".reactive.url` |

## Tests

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Panache or session calls in a test fail with context or session errors | The test method is not running on a Vert.x context | Add `@RunOnVertxContext` (or `@TestReactiveTransaction`) and use a `UniAsserter` parameter. The SQL client `Pool` does not need this |
| Data written by one test appears in another | Committed changes persist across tests; `@WithTransaction` commits its changes by default | Annotate rollback tests with `@TestReactiveTransaction` or clean up data in the asserter |
| Assertions run before the asynchronous work completes | The test blocks or asserts outside the `UniAsserter` chain | Use `asserter.execute`, `asserter.assertThat`, or `asserter.assertEquals` |

## See Also

- [api.md](./api.md) - API rules behind these failures
- [testing.md](./testing.md) - Correct reactive test setup
