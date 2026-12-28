# Quarkus Data ORM Gotchas

Common Hibernate ORM pitfalls, symptoms, and fixes.

## Transactions and write paths

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `TransactionRequiredException` from `persist`, `remove`, or `flush` | Write method is not inside a transaction | Put the write path behind a CDI method annotated with `@Transactional` |
| A changed field of a loaded entity is not saved, and there is no error | The entity was loaded and changed outside a transaction, for example in a REST method | Add `@Transactional` to the method that loads and changes it |
| Data from a failed method is still saved | The method threw a checked exception, which `@Transactional` commits by default | Throw an unchecked exception, or configure `rollbackOn` on `@Transactional` |
| ORM behavior feels inconsistent across layers | Transaction boundary is buried deep or split awkwardly | Put transactional boundaries at clear entry methods such as REST or service methods |

## Lazy loading and sessions

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `LazyInitializationException` after a `@Transactional` method returns | A lazy collection was not loaded inside the transaction | Load it inside the method, or return a view object built there (see `FruitView` in [api.md](./api.md)) |
| REST response fails with HTTP 500 and `LazyInitializationException` | The entity returned from a `@Transactional` method is serialized with an unloaded lazy collection | Return a view object from the transactional method |
| Reads without a transaction fail with `ContextNotActiveException` | `quarkus.hibernate-orm.request-scoped.enabled=false`, so only transactional sessions are available | Wrap the read in `@Transactional`, or re-enable the request-scoped sessions |

## Concurrency

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `OptimisticLockException` on commit or merge | The entity was updated by another transaction after it was loaded | Retry the operation with fresh data, or [map the exception to status 409](./api.md#optimistic-locking) |
| `catch (OptimisticLockException e)` does not catch the conflict | The conflict shows at commit, after the method body, and arrives wrapped in `ArcUndeclaredThrowableException` | Call `em.flush()` at the end of the `@Transactional` method (see [api.md](./api.md#optimistic-locking)) |

## Configuration clashes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Build fails with `A legacy persistence.xml file is present in the classpath`, or runtime settings such as `schema-management.strategy` have no effect | A `persistence.xml` is on the classpath, possibly in a dependency. It replaces the `quarkus.hibernate-orm.*` properties | Pick one configuration style; set `quarkus.hibernate-orm.persistence-xml.ignore=true` to ignore the file |
| SQL is worse than expected or startup fails on version checks | `db-version` is missing, too low, or higher than a real target DB | Set `quarkus.datasource.db-version` to the lowest version among the databases that the application connects to |
| Application fails at startup with "uses Quarkus' main formatting facilities for JSON columns" | An entity has a JSON column, Jackson is on the classpath, and the default `mapping.format.global=fail` rejects the default Jackson settings (for example `write-dates-as-timestamps=false`) | Set `quarkus.hibernate-orm.mapping.format.global=ignore`, or register a `@JsonFormat` `FormatMapper` (see [api.md](./api.md#json-columns)) |

## Schema strategy mistakes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Tables are missing in tests | The schema strategy is `none` by default; Dev Services set `drop-and-create` only when they manage the datasource and no migration tool does | Set `%test.quarkus.hibernate-orm.schema-management.strategy=drop-and-create`, or let Dev Services manage the datasource |
| Local dev data disappears after reload | `drop-and-create` rebuilds the schema each startup | Use it only for disposable dev/test data, or switch to `update`/`none` |
| `syntax error at or near "User"`, or `column u1_0.id does not exist` | The entity (`User`, `Order`) or a field (`limit`) has the name of an SQL keyword. When Hibernate creates the schema, the log shows only a warning at startup | Choose another name, for example `@Table(name = "app_user")` or `@Column(name = "max_items")` |
| Production schema changes unexpectedly | `drop-and-create` or `update` leaked into non-dev profiles | Keep these values under `%dev`, `%dev-with-data`, or `%test` and leave production on the default `none` |

## `import.sql` surprises

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Startup fails with "Import script SQL statements must terminate with a ';' char" | A statement in an import script has no `;` at its end, including the last one | Terminate every SQL statement with `;` |
| The first `persist` calls fail with a duplicate key, although the IDs are generated | The seed rows of `import.sql` or a migration have fixed IDs, but the sequence still starts at 1 | Add `alter sequence Fruit_SEQ restart with <highest ID + 1>;` after the inserts |
| Seed rows are missing with `schema-management.strategy=none` | Hibernate runs import scripts only when it creates the schema, as with `drop-and-create` | Use `drop-and-create` for disposable dev/test data; load production data through migrations (see [../data-migrations/README.md](../data-migrations/README.md)) |
| Demo/test data does not load in production | Quarkus defaults `sql-load-script` to `no-file` outside `dev` and `test` | Set the property explicitly if production loading is intentional, or keep the safer default |

## Sequences

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Inserts fail with `relation "app_user_seq" does not exist` | The migration created the id as `BIGSERIAL` or another identity column, but `@GeneratedValue` without a strategy, also in `PanacheEntity`, reads a sequence | Create the sequence in the migration: `CREATE SEQUENCE app_user_SEQ START WITH 1 INCREMENT BY 50;`. Or map the id yourself with `@GeneratedValue(strategy = GenerationType.IDENTITY)`, which switches off JDBC batching for inserts |
| `Unique index or primary key violation` (or `duplicate key value violates unique constraint`) on the 51st insert into a new table | The sequence was created with `INCREMENT BY 1`, for example by a hand-written Flyway migration, but Hibernate allocates ids in blocks of 50 | Create the sequence with `INCREMENT BY 50`, as Hibernate's own DDL does (see [../data-migrations/README.md](../data-migrations/README.md)) |

To find both mistakes when the tests start, let Hibernate check the migrated schema: `%test.quarkus.hibernate-orm.schema-management.strategy=validate`.

## Batching and fetching

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| One `INSERT` statement per entity during a bulk write | `quarkus.hibernate-orm.jdbc.statement-batch-size` is not set | Set it, see [configuration.md](./configuration.md) |

## Dialect and environment assumptions

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Custom dialect setting adds confusion for a normal PostgreSQL/MySQL setup | `quarkus.hibernate-orm.dialect` was copied from generic Hibernate examples unnecessarily | Remove the override and let Quarkus infer the dialect from the datasource |
| Dev profile works but production startup policy is unsafe | Dev-oriented schema or seed settings were not profile-scoped | Keep destructive settings under `%dev` or `%test` and review `%prod` explicitly |

## See Also

- [../data-migrations/README.md](../data-migrations/README.md) - Flyway and Liquibase for production schemas and data
