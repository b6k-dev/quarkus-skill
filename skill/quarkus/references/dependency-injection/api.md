# Quarkus Dependency Injection API Reference (CDI / ArC)

Use this file for DI-focused APIs with compact, copy-ready examples.

Add `io.quarkus:quarkus-arc` when CDI is not pulled in by another extension.

## Core model

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@ApplicationScoped
class GreetingService {
    String hello(String name) { return "Hello " + name; }
}

@Path("/hello")
class GreetingResource {
    private final GreetingService service;

    GreetingResource(GreetingService service) { this.service = service; }

    @GET
    public String hello() { return service.hello("quarkus"); }
}
```

## Bean discovery

Class beans need a bean-defining annotation:

```java
@ApplicationScoped
class InventoryService {}
```

Producer and observer methods are discovered even if their declaring class has no scope; such a class is treated as `@Dependent`:

```java
import java.time.Clock;
import jakarta.enterprise.event.Observes;
import jakarta.enterprise.inject.Produces;
import io.quarkus.runtime.StartupEvent;

class DiscoverySupport {
    @Produces
    Clock clock() { return Clock.systemUTC(); }
    void onStart(@Observes StartupEvent event) {}
}
```

Dependencies are scanned when they contain `META-INF/beans.xml` (content ignored), `META-INF/jandex.idx`, or are named by `quarkus.index-dependency`. Index a dependency explicitly when needed:

```properties
quarkus.index-dependency.acme.group-id=org.acme
quarkus.index-dependency.acme.artifact-id=acme-api
```

Omitting `artifact-id` indexes all dependencies of the given `group-id`. Exclusions are covered in `configuration.md`.

## Injection API

Constructor + field + initializer method injection:

```java
import jakarta.inject.Inject;

@ApplicationScoped
class CheckoutService {
    @Inject
    InventoryService inventory;
    private final PricingService pricing;

    CheckoutService(PricingService pricing) { this.pricing = pricing; }

    @Inject
    void init(AuditService audit) { audit.register("checkout"); }
}
```

`@Inject` is optional on the single constructor and on a field that declares at least one qualifier; it is required on initializer methods.

Programmatic lookup:

```java
import jakarta.enterprise.inject.Instance;

@ApplicationScoped
class StrategySelector {
    @Inject
    Instance<PaymentStrategy> strategies;
}
```

`Instance<T>` extends `Iterable` and avoids ambiguous resolution. Each `get()` creates a new instance for a `@Dependent` bean unless `@WithCaching` is used. Destroy it after use, for example with `getHandle()` in a `try` statement (see [gotchas.md](./gotchas.md#programmatic-lookup-pitfalls)).

## Qualifiers

Custom qualifier for multiple implementations:

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import jakarta.inject.Qualifier;

@Qualifier
@Retention(RetentionPolicy.RUNTIME)
@Target({ ElementType.TYPE, ElementType.FIELD, ElementType.PARAMETER, ElementType.METHOD })
@interface Fast {}
interface SearchService {}

@Fast
@ApplicationScoped
class FastSearchService implements SearchService {}
@ApplicationScoped
class SearchResource {
    @Inject
    @Fast
    SearchService searchService;
}
```

Internal string-based selection with `@Identifier`:

```java
import io.smallrye.common.annotation.Identifier;
import jakarta.enterprise.inject.Produces;

class PaymentProducers {
    @Produces
    @Identifier("stripe")
    PaymentClient stripe() {
        return new StripeClient();
    }
}
@ApplicationScoped class BillingService {
    @Inject
    @Identifier("stripe")
    PaymentClient client;
}
```

Prefer `@Identifier` over `@Named` for internal wiring; a bean whose only qualifier is `@Named` also gets `@Default`, which can cause ambiguity.

## Scopes

```java
import jakarta.enterprise.context.Dependent;
import jakarta.enterprise.context.RequestScoped;
import jakarta.inject.Singleton;

@ApplicationScoped class AppCache {}
@RequestScoped class RequestContext {}
@Dependent class IdGenerator {}
@Singleton class GlobalCounter {}
```

- `@ApplicationScoped` beans are created lazily, on first method invocation through a client proxy; never read or write their fields directly.
- `@Singleton` beans have no client proxy and are instantiated when injected; stick with `@ApplicationScoped` by default unless you have a good reason to use `@Singleton` (for example, avoiding proxy overhead).
- `@ConversationScoped` is not supported. `@SessionScoped` requires the `quarkus-undertow` extension.

## Lifecycle callbacks

```java
import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;

@ApplicationScoped
class WarmupService {
    @PostConstruct
    void init() {}
    @PreDestroy
    void shutdown() {}
}
```

Keep callbacks free of side effects and avoid calling other beans from them.

## Startup and shutdown lifecycle

`StartupEvent` fires after `@Initialized(ApplicationScoped.class)`; `ShutdownEvent` fires before `@Destroyed(ApplicationScoped.class)`. In native builds `@Initialized(ApplicationScoped.class)` fires during the build, while `StartupEvent` fires when the native image runs; prefer `StartupEvent`. Events also fire between dev-mode redeployments, and observers can inject beans.

```java
import io.quarkus.runtime.ShutdownEvent;
import jakarta.enterprise.event.Observes;

@ApplicationScoped
class AppLifecycleBean {
    void onStart(@Observes StartupEvent event) {}
    void onStop(@Observes ShutdownEvent event) {}
}
```

`@Startup`, `@Shutdown`, and `@ShutdownDelayInitiated` declare the same behavior with annotations:

```java
import io.quarkus.runtime.Shutdown;
import io.quarkus.runtime.ShutdownDelayInitiated;
import io.quarkus.runtime.Startup;

@ApplicationScoped
class LifecycleBean {
    @Startup
    void init() {}
    @Shutdown
    void stop() {}
    @ShutdownDelayInitiated
    void beforeDelay() {}
}
```

- `@Startup` works on a bean class, producer method or field, and a non-producer, non-static, no-args method. A class with `@Startup` and no scope gets `@ApplicationScoped` automatically.
- `@Startup`, `@Shutdown`, and `@ShutdownDelayInitiated` methods must be non-private, non-static, and declare no arguments.
- Annotated methods are equivalent to observing `StartupEvent`, `ShutdownEvent`, and `ShutdownDelayInitiatedEvent`. The `value` attribute on `@Startup`, `@Shutdown`, and `@ShutdownDelayInitiated` sets the generated observer priority; smaller values run first.
- `@Dependent` beans are destroyed immediately after the startup or shutdown call.
- A `@Startup` method returning `Uni<Void>` is subscribed to and awaited on a non-blocking thread; this requires a Vert.x extension.
- `@ShutdownDelayInitiated` methods run only with `quarkus.shutdown.delay-enabled=true`. The delay starts after they return, so a slow method prolongs the shutdown.

Shutdown is initiated when the main thread returns. Call `Quarkus.waitForExit()` from the main thread to keep a custom main running, or call `Quarkus.asyncExit()` from another thread to request shutdown. `LaunchMode.current()` (or an injected `LaunchMode`) returns the current launch mode, for example `NORMAL`, `DEVELOPMENT`, or `TEST`. See `configuration.md` for graceful shutdown properties and `../command-mode/README.md` for main methods.

## Producers

```java
import java.net.http.HttpClient;
import java.time.Duration;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Produces;
import org.eclipse.microprofile.config.inject.ConfigProperty;

@ApplicationScoped
class ClientProducer {
    @Produces
    @ApplicationScoped
    HttpClient httpClient(@ConfigProperty(name = "remote.timeout-ms", defaultValue = "2000") int timeoutMs) {
        return HttpClient.newBuilder()
                .connectTimeout(Duration.ofMillis(timeoutMs))
                .build();
    }
}
```

## Interceptors

```java
import jakarta.annotation.Priority;
import jakarta.interceptor.AroundInvoke;
import jakarta.interceptor.Interceptor;
import jakarta.interceptor.InterceptorBinding;
import jakarta.interceptor.InvocationContext;

@InterceptorBinding
@Retention(RetentionPolicy.RUNTIME)
@Target({ ElementType.TYPE, ElementType.METHOD })
@interface Logged {}

@Logged
@Priority(Interceptor.Priority.APPLICATION)
@Interceptor
class LoggingInterceptor {
    @AroundInvoke
    Object log(InvocationContext ctx) throws Exception { return ctx.proceed(); }
}
@Logged
@ApplicationScoped
class BillingService {
    void bill() {}
}
```

- `@Priority` enables the interceptor; smaller priority values run first. Interceptor instances are dependent objects of each intercepted bean.
- Class-level bindings apply to all business methods and to the constructor for `@AroundConstruct` interceptors.
- Intercepted self-invocation is supported in Quarkus.
- Non-private static methods can be intercepted with method-level bindings; `InvocationContext.getTarget()` is `null`.
- For decorators, `@Lock`, and `InterceptionProxy`, see `patterns.md`.

## Quarkus-specific CDI APIs

Default and conditional wiring:

```java
import java.time.Clock;
import jakarta.enterprise.context.Dependent;
import jakarta.enterprise.inject.Produces;
import io.quarkus.arc.DefaultBean;
import io.quarkus.arc.profile.IfBuildProfile;

@Dependent
class ClockProducers {
    @Produces @IfBuildProfile("prod")
    Clock realClock() { return Clock.systemUTC(); }
    @Produces @DefaultBean
    Clock fallbackClock() { return Clock.systemDefaultZone(); }
}
```

- `@DefaultBean` backs off when another bean with the same types and qualifiers exists; `@Priority` orders multiple default beans (default `0`).
- `@IfBuildProfile`/`@UnlessBuildProfile` select beans by build-time profile; `@IfBuildProperty`/`@UnlessBuildProperty` select by build-time property. All declared conditions must match, they can be placed on stereotypes, and runtime values have no effect.

Property-based programmatic lookup:

```java
import io.quarkus.arc.lookup.LookupIfProperty;

interface Service {
    String name();
}

@LookupIfProperty(name = "service.foo.enabled", stringValue = "true")
@ApplicationScoped
class ServiceFoo implements Service {
    public String name() { return "foo"; }
}
```

`@LookupIfProperty` and `@LookupUnlessProperty` are repeatable and narrow which beans `Instance<T>` can obtain; all conditions must match.

Lookup enhancements:

```java
import java.util.Formatter;
import java.util.List;
import io.quarkus.arc.All;
import io.quarkus.arc.WithCaching;

interface Handler {}

@ApplicationScoped
class HandlerRunner {
    @Inject @All
    List<Handler> handlers;
    @Inject @WithCaching
    Instance<Formatter> formatter;
}
```

- `@All List<T>` is immutable and sorted by priority, highest first. If `@All` is the only qualifier, `@Any` is implied. Use `List<InstanceHandle<T>>` with a concrete type for bean metadata. With a wildcard, as in `List<InstanceHandle<?>>`, the list is empty, without an error.
- `@WithCaching` caches the first `Instance.get()` result even for `@Dependent` beans; inject `InjectableInstance` to call `clearCache()`.
- Beans only looked up via `CDI.current()` or `Arc.container()` are not detected as used; mark them `@Unremovable` (class, producer method or field) or list them in `quarkus.arc.unremovable-types`.

Request context outside an HTTP request:

```java
import jakarta.enterprise.context.control.ActivateRequestContext;

@ApplicationScoped
class BatchJob {
    @ActivateRequestContext
    void run() {}
}
```

Access to a `@RequestScoped` bean without an active request context throws `ContextNotActiveException`. Use `@ActivateRequestContext` on methods that need such beans in these places:

- `QuarkusApplication.run`
- threads and executors that you create yourself
- observers of `@Initialized(ApplicationScoped.class)`

Quarkus activates the context itself for REST requests, `StartupEvent` and other event observers, `@Startup` and `@Scheduled` methods, and `@QuarkusTest` methods. `ManagedExecutor` passes on the context of the caller.

Method-level interceptor control:

```java
import io.quarkus.arc.NoClassInterceptors;

@Logged
@ApplicationScoped
class ReportService {
    void export() {}
    @NoClassInterceptors
    void exportWithoutClassInterceptors() {}
}
```

`@NoClassInterceptors` on a method or constructor ignores all class-level interceptor bindings for that method or constructor.

## Dev mode diagnostics endpoints

```bash
quarkus dev
curl http://localhost:8080/q/arc
curl http://localhost:8080/q/arc/beans
curl "http://localhost:8080/q/arc/beans?scope=ApplicationScoped"
curl http://localhost:8080/q/arc/removed-beans
curl http://localhost:8080/q/arc/observers
```
