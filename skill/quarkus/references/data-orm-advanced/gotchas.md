# Advanced ORM Gotchas

Common advanced Hibernate ORM pitfalls, symptoms, and fixes in Quarkus.
These usually appear only after moving beyond the default single-unit setup.

## Persistence unit activation

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| App fails at startup after adding `quarkus.hibernate-orm."name".active=false` | Code still statically injects `Session` or `EntityManager` from that inactive unit | Replace direct injection with `InjectableInstance<T>` or a producer that selects the active unit |
| `InjectableInstance.isResolvable()` returns `true` for an inactive unit, and `getActive()` throws `UnsatisfiedResolutionException` | An inactive unit is still a bean, but it is not active | Check `getHandle().getBean().isActive()` before `getActive()` |
| `getActive()` on `@Any InjectableInstance<Session>` throws `AmbiguousResolutionException` | Two or more units are active | Qualify the unit with `@PersistenceUnit("name")` |
| Startup fails with `Unable to find datasource 'users' for persistence unit 'users': Bean is not active` | Only the datasource is inactive. The unit has entities, so it is still active | Set `quarkus.hibernate-orm."users".active=false` too |
| Another extension still crashes startup when a unit is disabled | An extension consuming that persistence unit remains enabled | Deactivate or reconfigure the dependent extension too |

## Offline startup

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Startup fails with "must be unset or set to `none`" | `database.start-offline=true` with a schema strategy other than `none`, such as `drop-and-create` | Set `quarkus.hibernate-orm.schema-management.strategy=none` for every unit that starts offline |
| Queries fail with `Table "..." not found` after an offline start | Offline startup with `schema-management.strategy=none` does not create tables | Run Flyway or another migration tool before the app serves traffic |

## Multiple persistence units

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Build fails with `Packages must be configured for persistence unit '...'` | `packages` is set on one unit, so package-level `@PersistenceUnit` annotations are ignored and a named unit has no `packages` | Set `packages` on every named unit, or use package-level annotations and no `packages` property |
| Build logs `Could not find a suitable persistence unit for model classes/packages`. Then `EntityManager` is an `Unsatisfied dependency`, or queries fail with `UnknownEntityException` | A named unit exists, and the default unit has no packages | Set `quarkus.hibernate-orm.packages` for the default unit |
| Shared embeddables or mapped superclasses behave inconsistently | Dependent model types were not attached to the same unit as the entity using them | Keep related model packages attached consistently |
| Panache model cannot be reused across multiple units | Panache entities are limited to one persistence unit | Use traditional Hibernate ORM entities for multi-unit reuse |

## Multitenancy

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `relation "..." does not exist` for one SCHEMA tenant, while the first tenant works | Flyway migrates only the first schema in `quarkus.flyway.schemas` | Run Flyway once per tenant schema, see [patterns.md](./patterns.md#pattern-schema-multitenancy-with-flyway-managed-schemas) |
| `relation "..." does not exist` for a tenant that nobody created | The resolver passes an unknown tenant id to Hibernate | Compare the id with the known tenants, and answer `400` or `404` |
| Users see data of another tenant from a `@CacheResult` method | The cache key contains only the method parameters | Pass the tenant id as a parameter of the cached method |
| A user can read data of another tenant with a crafted path | The resolver takes the tenant from `request().path()`, the raw path | Take the tenant from the signed-in user, see [api.md](./api.md#tenant-resolution) |
| Scheduled job fails with `ForbiddenException` or reads the wrong tenant | No user is signed in, so the resolver has no tenant | See [patterns.md](./patterns.md#pattern-run-a-job-for-every-tenant) |
| Database multitenancy behaves unpredictably across tenants | Datasources behind one persistence unit do not share vendor/version characteristics | Keep the same DB vendor/version family or split into separate persistence units |
| Request fails with `NullPointerException` in the tenant resolver | `CurrentVertxRequest.getCurrent()` returns `null` when the resolver runs without an HTTP request, for example in a test, scheduled job, or async observer | Check for `null` in `resolveTenantId()` and return the default tenant id |
| `HibernateException`: "no tenant identifier specified" | Code runs on a plain thread with no request context, so the resolver is not called | Run the code inside an `@ActivateRequestContext` method |
| Request fails with `IllegalStateException` saying `resolveTenantId()` returned a null value | `resolveTenantId()` returned `null`, which Hibernate rejects | Return a non-null tenant id, falling back to `getDefaultTenantId()` |

## Caching and XML configuration

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Cached data goes stale across pods or after external writes | Quarkus second-level cache is local, not cluster-synchronized | Cache only immutable or stale-tolerant data; keep expectations explicit |
| Cache tuning property does not apply | Region name with dots was not quoted | Quote region names, for example `cache."org.acme.Country".*` |
| Build fails with `A legacy persistence.xml file is present in the classpath`, or runtime settings of the unit have no effect | `persistence.xml` and `quarkus.hibernate-orm.*` properties are used together | Use one approach only, or set `quarkus.hibernate-orm.persistence-xml.ignore=true` |
| Unexpected mappings appear from `META-INF/orm.xml` | Quarkus auto-loads that file when present | Set `quarkus.hibernate-orm.mapping-files=no-file` or manage mappings explicitly |
| Memory grows with every transaction, and `@PreDestroy` of a `@Dependent` interceptor runs only at shutdown | CDI keeps every instance until shutdown when the interceptor has a `@PreDestroy` method, or injects an `Instance` or a `@Dependent` bean with `@PreDestroy` | Remove these from the interceptor, or use the default application scope |

## Quarkus and native-image limits

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| JMX statistics or management beans disappear in native builds | JMX support is disabled in GraalVM native mode | Use Micrometer or other supported metrics paths instead |
| The native executable fails with `This build of Hibernate ORM doesn't support 'thread' value` | `hibernate.current_session_context_class=thread` works only on the JVM | Inject `Session` or `EntityManager` instead of calling `getCurrentSession()` |
| JNDI-based ORM wiring from legacy apps fails | Quarkus disables JNDI-based integration for Hibernate ORM | Inject datasources and transaction components directly |

## See Also

- [../dependency-injection/README.md](../dependency-injection/README.md) - CDI lookup and producer patterns for inactive beans
- [../data-migrations/README.md](../data-migrations/README.md) - Schema ownership when multitenancy disables normal ORM generation
