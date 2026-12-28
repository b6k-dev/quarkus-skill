# Quarkus Dependency Injection Gotchas (CDI / ArC)

Common CDI/ArC pitfalls, symptoms, and fixes.

## Injection Resolution Pitfalls

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `UnsatisfiedResolutionException` | No bean matches required type/qualifiers | Add a bean-defining scope, correct qualifiers, or verify discovery/indexing |
| `AmbiguousResolutionException` | Multiple beans match the same injection point | Add a qualifier, select alternatives, or use `Instance<T>` |
| Injection unexpectedly ambiguous with `@Named` | A bean whose only qualifier is `@Named` also gets `@Default`, colliding with unqualified beans | Prefer `@Identifier` for internal string-based selection |
| `ContextNotActiveException` for a `@RequestScoped` bean | No active request context, for example in `QuarkusApplication.run` or on a thread that you created yourself | Annotate the method with `@ActivateRequestContext` |

## Scope and Lifecycle Pitfalls

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `@ApplicationScoped` bean not created at startup | Normal scopes are lazy by default | Observe `StartupEvent` or use `@Startup` |
| Stateful `@ApplicationScoped` bean behaves inconsistently | Shared bean accessed concurrently without protection | Make state thread-safe or use `@Lock` |
| Unexpected behavior when accessing injected bean fields directly | Normal-scoped beans are client proxies | Invoke methods; do not rely on direct field reads/writes |
| `@Startup` or `@Shutdown` method is not called | Annotated method is private, static, or declares arguments | Make the method non-private, non-static, and argument-free |
| `@ShutdownDelayInitiated` method does not run | Shutdown delay is not enabled | Set `quarkus.shutdown.delay-enabled=true` (build time) |
| `@Startup` reactive method fails | Method returns `Uni<Void>` without the Vert.x extension (`quarkus-vertx`) present | Add `quarkus-vertx`, or use a blocking `void` startup method |
| Startup bean state is lost immediately | Bean is `@Dependent`; dependent instances are destroyed right after the startup call | Use `@ApplicationScoped` or another non-dependent scope |

## Build-Time and Native Pitfalls

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Native image grows or fails due to reflection | Private injection points, observer/producer methods and fields, disposers, or interceptor methods force reflective access | Use package-private constructor/fields/methods where possible |
| Bean available in code but missing at runtime | Bean removed as unused during build, or only looked up via `CDI.current()` or `Arc.container()` | Mark bean unremovable (`@Unremovable` or `quarkus.arc.unremovable-types`) |
| Build fails on intercepted private method | Interceptor binding on private method and fail-on-private enabled | Make method non-private or adjust `quarkus.arc.fail-on-intercepted-private-method` |
| Build fails on `jakarta.ejb.Singleton` or a scoped inner class | Confusing `jakarta.ejb.Singleton` with `jakarta.inject.Singleton`, or annotating a local, anonymous, or non-static inner class with a scope (or declaring a producer/observer/binding there) | Use `jakarta.inject.Singleton` or move the class to top level |

## Discovery and Integration Pitfalls

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Third-party beans are not discovered | Dependency not indexed and no `beans.xml` | Add Jandex index or configure `quarkus.index-dependency.*` |
| Third-party beans break startup | Problematic beans discovered automatically | Exclude with `quarkus.arc.exclude-types` or `quarkus.arc.exclude-dependency.*` |
| CDI Portable Extension does not work | Portable extensions are not supported in Quarkus build-time model | Replace with Quarkus extension/build-step approach |

## Programmatic Lookup Pitfalls

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Memory grows with each `Instance.get()` of a `@Dependent` bean | Each `get()` creates a new object. The `Instance` keeps it until shutdown when the bean, or a `@Dependent` bean injected into it, has a `@PreDestroy` method | Use `try (Instance.Handle<T> handle = instance.getHandle())`, or call `instance.destroy(object)` after use. To reuse one object, annotate the `Instance` with `@WithCaching` |
| Closing an `Instance.Handle` does not destroy a normal-scoped bean | In default mode, `close()` only delegates to `destroy()` for `@Dependent` beans or when the handle does not represent a CDI contextual object; strict mode always delegates | Let the bean's context destroy it; strict mode changes `close()` behavior |
| Build fails on `@Inject @All List<?>` | A wildcard or type variable is not a legal `@All List<>` type parameter | Use a concrete element type |

## Dev Mode Debugging Pitfalls

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `/q/arc/*` endpoints unavailable | Not running in dev mode | Run with `quarkus dev` / `./mvnw quarkus:dev` / `./gradlew quarkusDev` |
| It is unclear why a bean was removed or injected | The build does not log these decisions by default | Open `/q/arc/beans` and `/q/arc/removed-beans` in dev mode, or enable the DEBUG logs of the ArC processor (see [configuration.md](./configuration.md)) |
