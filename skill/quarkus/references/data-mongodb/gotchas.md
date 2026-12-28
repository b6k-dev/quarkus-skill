# Quarkus MongoDB Gotchas

Symptoms and causes for MongoDB clients, Panache, transactions, and Liquibase.

## Startup and configuration

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `IllegalArgumentException` saying the database attribute or the `quarkus.mongodb.database` property is not set, on the first Panache call | No database is set for the entity or the default client | Set `quarkus.mongodb.database`, or `@MongoEntity(database=...)` on the entity, or a resolver that returns a value |
| Dev Services does not start, and the app connects to the configured server | `quarkus.mongodb.connection-string` or `quarkus.mongodb.hosts` is set, in any source | Remove the property for dev, or move it to a `%prod.` profile |
| Startup fails because an injected named client is inactive | `quarkus.mongodb.<name>.active` is `false`. A plain `@Inject` cannot resolve an inactive client | Set `active` to `true`. To use the client only sometimes, inject `InjectableInstance<MongoClient>` with `@MongoClientName`, and check `listActive()` before use. `getActive()` throws when the client is inactive |
| `mongodb+srv://` URL fails to resolve SRV records | The built-in DNS client cannot reach the resolver | Use the JNDI fallback in [configuration.md](./configuration.md#srv-record-resolution) |
| No MongoDB health check at `/q/health/ready` | `quarkus-smallrye-health` is not on the classpath, or `health.enabled=false` | Add the health extension, or leave the default `true` |
| Connection metrics are missing | `quarkus.mongodb.metrics.enabled` is `false` (default), or no metrics extension is present | Set the property and add `quarkus-micrometer`. It is a build-time property |
| Traces contain no MongoDB spans | `quarkus.mongodb.tracing.enabled` is `false` (default), or `quarkus-opentelemetry` is missing | Enable tracing (build time) and add the OpenTelemetry extension |
| MongoDB spans do not show the command | `quarkus.mongodb.tracing.command-detail-level` is `off` by default | Set it to `sanitized`. The command then appears in `db.query.text` with types instead of values |
| Traces show document values | `command-detail-level=full` | Use `sanitized` or `off` outside development |

## Entities and mapping

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `CodecConfigurationException` for an entity class | The class has no no-argument constructor, or a property has a type without a codec | Add the constructor or use `@BsonCreator`. Change the type, or exclude the property with `@BsonIgnore` |
| `CodecConfigurationException` with `Unable to get value for property` | The entity class is not `public`, so the codec cannot read its fields | Declare the class `public` |
| A field is `null` after reading, but the value is stored | The property has a getter but no setter | Add a setter, make the field public, or use a record |
| `CodecConfigurationException` when saving a `ZonedDateTime` field | The POJO codec has no codec for `ZonedDateTime` | Store an `Instant` or a `LocalDateTime` instead |
| `IllegalStateException: This method is normally automatically overridden in subclasses` for an entity from another jar | Panache entities need bytecode enhancement from the Quarkus build, and the library jar is not indexed | Add an empty `META-INF/beans.xml` to the library jar |
| Changes to an entity are not stored | There is no dirty tracking. Panache only writes on `update()` | Call `update()` after changing fields |
| `findById` returns `null` for an ID from a path parameter | The raw `String` does not match the `ObjectId` key | Declare the parameter as `ObjectId` |
| HTTP 500 with `state should be: hexString has 24 characters` | The path parameter is a `String`, and `new ObjectId(id)` fails for a malformed ID | Declare the parameter as `ObjectId`. A malformed ID is then answered with `404` |
| Native build fails with "Can't find a codec for class" | The class is not registered for reflection | Annotate it with `@RegisterForReflection` |
| Client-side field-level encryption does not work in native mode | It is not supported in native mode | Run that build in JVM mode |

## Queries and projections

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `like` matches nothing that the SQL pattern would match | `like` maps to MongoDB `$regex`, so the pattern is a regular expression | Write a regex, not an SQL `%` pattern |
| Native query returns nothing for a renamed field | Native queries use the stored name from `@BsonProperty`, not the Java field name | Use the stored name in native queries, or the Java name in PanacheQL |
| A field of a projection is `null`, and the log says `No replacement map found for ...` | The projection class has no `@ProjectionFor(Entity.class)`, so the `@BsonProperty` names of the entity are unknown | Add the annotation |
| Memory grows on a large collection | `listAll()`, `list()`, or `stream()` loads the whole result | Use `find(...)` with `page(...)` or `range(...)` |
| `UnsupportedOperationException` on paging methods | The query was switched to a range | Use `page(...)` again, or stay with ranges |

## Transactions

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| A failed write is not rolled back | Panache calls run outside a `@Transactional` method, so no session is used | Put `@Transactional` on the method that calls Panache |
| A `@Transactional` method succeeds, but its documents are missing. The log shows `ARJUNA016029` with `afterCompletion - failed` | Quarkus commits the MongoDB transaction after the JTA transaction has completed, so a failed commit is only logged | Use the driver transaction in [patterns.md](./patterns.md#pattern-transaction-that-reports-a-failed-commit) |
| Error 112 `WriteConflict` in parallel requests | Two transactions change the same document, or both are the first to write to a new collection. MongoDB does not let the second one wait | Repeat the whole transaction, see [patterns.md](./patterns.md#pattern-transactional-write-across-two-collections). Create collections [at startup](./patterns.md#pattern-liquibase-changelog-at-startup) |
| Transactions fail against a standalone MongoDB | Transactions need a replica set | Use a replica set. Dev Services already starts a single-node replica set |
| `IllegalStateException` "No current Vertx context found" from `Panache.withTransaction` | The call runs on a thread without a Vert.x context | Call it from a reactive method that Quarkus REST invokes, as in [patterns.md](./patterns.md#pattern-reactive-transaction-in-a-rest-endpoint) |
| `Panache.getSession()` returns `null` | The call is outside an active JTA transaction | Call it inside a `@Transactional` method |

## Multi-database and tenancy

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Tenant data lands in the default database | `@MongoEntity(database=...)` is set, and it overrides the resolver | Remove the `database` attribute from tenant-scoped entities |
| One tenant reads another tenant's documents | The tenant comes from a request header that the client controls | Take the tenant from a token claim, or check that the user belongs to the tenant first. See [patterns.md](./patterns.md#pattern-per-tenant-databases) |

## Testing

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Stubbed static method on an entity is ignored | `PanacheMock.mock(Entity.class)` was not called in the test | Call it before stubbing |
| `Mockito.verify` on an entity does not see the static call | Mockito cannot check a static mock | Use `PanacheMock.verify(Entity.class)` |
| `@InjectMock` on a repository fails with `quarkus-junit-mockito dependency is not present` | The annotation comes with `quarkus-junit`, the mocks do not | Add `io.quarkus:quarkus-junit-mockito` with test scope |

## Liquibase

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Collections and indexes are not created at startup | `migrate-at-start` is `false` (default) | Set `quarkus.liquibase-mongodb.migrate-at-start=true` or call `update()` through the factory |
| Liquibase fails without a database name | Neither the connection string nor `quarkus.mongodb.database` names a database | Add the database name to one of them |
| Named client is not migrated | Its `change-log` is not set | Set `quarkus.liquibase-mongodb.<client>.change-log` |
| Startup migration drops data | `clean-at-start=true` calls `dropAll()` first | Leave it `false` outside development |

## See Also

- [../data-panache/gotchas.md](../data-panache/gotchas.md) - relational Panache pitfalls, which differ in several places
- [../data-migrations/gotchas.md](../data-migrations/gotchas.md) - SQL migration pitfalls
