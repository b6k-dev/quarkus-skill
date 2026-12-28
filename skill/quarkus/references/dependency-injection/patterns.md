# Quarkus Dependency Injection Usage Patterns (CDI / ArC)

Use these patterns for repeatable dependency injection and lifecycle workflows.

## Pattern: Default Service Wiring with Constructor Injection

When to use:

- Standard service-to-service wiring with required dependencies.

Example:

```java
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
class OrderService {
    private final PaymentClient paymentClient;

    OrderService(PaymentClient paymentClient) {
        this.paymentClient = paymentClient;
    }
}
```

With a single constructor, Quarkus injects dependencies without an explicit `@Inject`.

## Pattern: Multiple Implementations with Type-Safe Qualifiers

When to use:

- More than one bean implements the same interface.

Example:

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Qualifier;

@Qualifier
@Retention(RetentionPolicy.RUNTIME)
@Target({ ElementType.TYPE, ElementType.FIELD, ElementType.PARAMETER, ElementType.METHOD })
@interface Fast {}

interface SearchEngine {}

@Fast
@ApplicationScoped
class FastSearch implements SearchEngine {}

@ApplicationScoped
class SearchResource {
    private final SearchEngine searchEngine;

    SearchResource(@Fast SearchEngine searchEngine) {
        this.searchEngine = searchEngine;
    }
}
```

Prefer `@Identifier("...")` over `@Named("...")` for internal selection.

## Pattern: Eager Startup Initialization

When to use:

- Warm-up, cache priming, startup validation, or one-time boot tasks.

Example:

```java
import io.quarkus.runtime.Startup;
import jakarta.annotation.PostConstruct;
import jakarta.enterprise.context.ApplicationScoped;

@Startup
@ApplicationScoped
class Warmup {
    @PostConstruct
    void init() {
        // warm caches, validate configuration
    }
}
```

`@Startup` also works on a producer method or field, or on a non-private, non-static, non-producer no-args method; a class with `@Startup` and no scope gets `@ApplicationScoped` automatically. Without `@Startup`, observing `StartupEvent` (see `api.md`) also forces eager creation.

## Pattern: Run Cleanup on Shutdown

When to use:

- Flush buffers, close clients, or perform ordered cleanup during shutdown or a shutdown delay.

Example:

```java
import io.quarkus.runtime.Shutdown;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
class CacheFlush {
    @Shutdown
    void flush() {
        // cleanup logic
    }
}
```

For logic when the shutdown delay starts, use `@ShutdownDelayInitiated` (see `api.md`).

## Pattern: Conditional Defaults by Profile or Property

When to use:

- Extension-style defaults that application code may override.

Example:

```java
import java.time.Clock;
import jakarta.enterprise.context.Dependent;
import jakarta.enterprise.inject.Produces;
import io.quarkus.arc.DefaultBean;
import io.quarkus.arc.properties.IfBuildProperty;

@Dependent
class ClockConfiguration {
    @Produces
    @IfBuildProperty(name = "clock.real", stringValue = "true")
    Clock configuredClock() { return Clock.systemUTC(); }

    @Produces
    @DefaultBean
    Clock defaultClock() { return Clock.systemDefaultZone(); }
}
```

The `@DefaultBean` is used only when no other bean with the same types and qualifiers exists, so application code can override an extension default without `@Alternative`. For build-time profile conditions, use `@IfBuildProfile`/`@UnlessBuildProfile`; for the opposite property condition, use `@UnlessBuildProperty` (see `api.md`).

## Pattern: Collect All Implementations in Priority Order

When to use:

- Pipeline, strategy chain, plugin list, or ordered processing.

Example:

```java
import java.util.List;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import io.quarkus.arc.All;

interface Handler {
    void handle();
}

@ApplicationScoped
class HandlerRegistry {
    @Inject
    @All
    List<Handler> handlers;

    void runAll() {
        for (Handler handler : handlers) {
            handler.handle();
        }
    }
}
```

`@All List<T>` is immutable and sorted by bean priority (highest first). If `@All` is the only qualifier, `@Any` is implied.

## Pattern: Shared Mutable State with Container-Managed Locking

When to use:

- `@ApplicationScoped` or `@Singleton` beans with concurrent access.

Example:

```java
import java.math.BigDecimal;
import java.util.concurrent.TimeUnit;
import io.quarkus.arc.Lock;

@Lock
@ApplicationScoped
class BalanceService {
    void mutate() {}

    @Lock(value = Lock.Type.READ, time = 1, unit = TimeUnit.SECONDS)
    BigDecimal read() { return BigDecimal.ZERO; }
}
```

Each interceptor instance holds a separate non-fair `ReadWriteLock`; `@Lock` maps to `Lock.Type.WRITE`, and method-level `@Lock(value = Lock.Type.READ)` overrides it. If the wait time elapses without acquiring the lock, `LockException` is thrown. Use standard Java concurrency when finer-grained control is needed.

## Pattern: Decorate Business Behavior

When to use:

- Wrap an existing implementation with business-aware behavior (not just cross-cutting interception).

Example:

```java
import jakarta.annotation.Priority;
import jakarta.decorator.Decorator;
import jakarta.decorator.Delegate;
import jakarta.enterprise.inject.Any;
import jakarta.inject.Inject;

interface Notifier {
    void send(String message);
}

@Decorator
@Priority(10)
class NotifierDecorator implements Notifier {
    @Inject
    @Delegate
    @Any
    Notifier delegate;

    @Override
    public void send(String message) {
        delegate.send("[decorated] " + message);
    }
}
```

## Pattern: Intercept External Classes with `InterceptionProxy`

When to use:

- A produced class comes from an external library and cannot be annotated directly.

Example:

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import io.quarkus.arc.BindingsSource;
import io.quarkus.arc.InterceptionProxy;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Produces;
import jakarta.interceptor.InterceptorBinding;

@InterceptorBinding
@Retention(RetentionPolicy.RUNTIME)
@Target({ ElementType.TYPE, ElementType.METHOD })
@interface Logged {}

abstract class ExternalApiBindings {
    @Logged
    abstract String call(String input);
}

@ApplicationScoped
class ExternalApiProducer {
    @Produces
    ExternalApiClient client(
            @BindingsSource(ExternalApiBindings.class)
            InterceptionProxy<ExternalApiClient> proxy) {
        return proxy.create(new ExternalApiClient());
    }
}
```

`InterceptionProxy` supports only `@AroundInvoke` interceptors declared on interceptor classes; `@AroundInvoke` interceptors on the target class and its superclasses are not supported. The intercepted class must be proxyable: non-`final`, no non-private `final` methods, and a non-private no-args constructor; bytecode transformation can fix some cases when enabled. Pair `@Logged` with a matching interceptor such as the one in `api.md`.
