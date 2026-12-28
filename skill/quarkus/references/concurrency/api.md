# Quarkus Concurrency API Reference

Use this file for the annotations that choose the thread, the Mutiny calls Quarkus code uses, virtual thread setup, context propagation, and the managed Vert.x instance.

## Dependencies

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-rest-jackson</artifactId>
</dependency>
```

`quarkus-rest-jackson` brings Vert.x, Mutiny, context propagation, and virtual thread support. The endpoint examples below need nothing more. Add `quarkus-vertx` only when you want the dependency to be explicit.

## Which thread runs the method

Quarkus picks the thread from the method signature. An annotation overrides it. For REST endpoints:

| Endpoint method | Runs on |
|-----------------|---------|
| `String` or `void`, no annotation | Worker thread (`executor-thread-N`) |
| `Uni<T>`, no annotation | Event loop (`vert.x-eventloop-thread-N`) |
| `@NonBlocking` with a `String` return | Event loop |
| `@Blocking` with a `String` or `Uni<T>` return | Worker thread |
| `@RunOnVirtualThread` with a `String` return | Virtual thread (named by `quarkus.virtual-threads.name-prefix`) |
| `@RunOnVirtualThread` with a `Uni<T>` return | Virtual thread, startup logs an ERROR (see below) |

Rules:

- `@Blocking` is `io.smallrye.common.annotation.Blocking`. It takes no pool name, so `@Blocking("pool")` does not compile. The messaging `io.smallrye.reactive.messaging.annotations.Blocking` takes a pool name.
- `@RunOnVirtualThread` with `@NonBlocking` on the same REST method fails the build: `@RunOnVirtualThread can only be used on methods considered blocking`.
- `@RunOnVirtualThread` on a `Uni`-returning endpoint runs the method on a virtual thread and Quarkus logs `ERROR ... a method was both @NonBlocking and @RunOnVirtualThread, it is now considered @RunOnVirtualThread and @Blocking`. Use a blocking signature instead.

```java
import io.smallrye.common.annotation.Blocking;
import io.smallrye.common.annotation.NonBlocking;
import io.smallrye.common.annotation.RunOnVirtualThread;
import io.smallrye.mutiny.Uni;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/threads")
public class ThreadResource {

    @GET
    @Path("/event-loop")
    @NonBlocking
    public String eventLoop() {
        return "reactive-only work";
    }

    @GET
    @Path("/worker")
    @Blocking
    public Uni<String> worker() {
        return Uni.createFrom().item("blocking work before the Uni");
    }

    @GET
    @Path("/virtual")
    @RunOnVirtualThread
    public String virtual() {
        return "blocking work on a virtual thread";
    }
}
```

### Class and application level

An annotation on a resource class applies to every endpoint method of that class. An annotation on a `jakarta.ws.rs.core.Application` subclass applies to every endpoint that has no annotation of its own.

```java
import io.smallrye.common.annotation.Blocking;
import jakarta.ws.rs.ApplicationPath;
import jakarta.ws.rs.core.Application;

@ApplicationPath("/api")
@Blocking
public class App extends Application {
}
```

- `@Blocking` on the `Application` class makes the whole application blocking. Without it, a `Uni` endpoint runs on the event loop.
- `@NonBlocking` on a resource class makes its `String` endpoints run on the event loop.
- With Hibernate ORM, `@Transactional` does not make a `Uni` endpoint blocking. It fails on the event loop. Add `@Blocking` (see `gotchas.md`). Hibernate Reactive needs the event loop, so leave `@Blocking` out there.

## Event bus consumers

`@ConsumeEvent` methods follow the same rules:

| Consumer | Runs on |
|----------|---------|
| `String` return, no annotation | Event loop |
| `@Blocking` | Worker thread |
| `@RunOnVirtualThread` with a `String` return | Virtual thread |
| `@RunOnVirtualThread` with a `Uni<T>` return | Virtual thread (no error) |

## Mutiny essentials

- `Uni<T>` emits one item or one failure. `Multi<T>` emits zero to many items. Both are lazy: nothing runs until something subscribes. Quarkus REST subscribes to the `Uni` that an endpoint returns. Standalone code must subscribe.
- `map(f)` transforms an item synchronously. `flatMap(f)` (`onItem().transformToUni(f)`) continues with a `Uni` returned by `f`. Use `flatMap` when the next step is asynchronous.
- `onItem().invoke(consumer)` runs a synchronous side effect. `onItem().call(f)` waits for the `Uni` returned by `f` and keeps the original item.
- `onFailure().recoverWithItem(value)` and `onFailure().retry().atMost(n)` handle failures.

```java
Uni<String> name = client.fetchName()
        .onFailure().recoverWithItem("unknown")
        .onItem().transformToUni(this::enrich);
```

### Waiting for a Uni

`await()` blocks the calling thread until the `Uni` completes. Call it only from a worker or virtual thread.

```java
import io.smallrye.mutiny.Uni;
import java.time.Duration;

String value = Uni.createFrom().item("x")
        .await().atMost(Duration.ofSeconds(2));
```

- On an event loop thread, `await()` throws `IllegalStateException: The current thread cannot be blocked`.
- On a worker or virtual thread it returns the item. Use `indefinitely()` only when no timeout applies.
- Some reactive code must run on the event loop, for example Hibernate Reactive. From a worker or virtual thread, use `VertxContextSupport.subscribeAndAwait(() -> service.find(id))` from `io.quarkus.vertx`. It subscribes on an event loop thread and blocks the caller until the result arrives (see [../data-reactive/api.md](../data-reactive/api.md#calling-thread)).

### Moving work off the event loop

`emitOn(executor)` runs everything downstream of it on the given executor. `Infrastructure.getDefaultExecutor()` is the Quarkus worker pool.

```java
import io.smallrye.mutiny.Uni;
import io.smallrye.mutiny.infrastructure.Infrastructure;

Uni<String> report = Uni.createFrom().item(orderId)
        .emitOn(Infrastructure.getDefaultExecutor())
        .map(id -> legacyReportService.render(id));
```

`Vertx.executeBlocking(Callable)` on the Mutiny `Vertx` returns a `Uni` and runs the callable on a worker thread:

```java
import io.smallrye.mutiny.Uni;
import io.vertx.mutiny.core.Vertx;
import jakarta.inject.Inject;

@Inject
Vertx vertx;

Uni<String> render() {
    return vertx.executeBlocking(() -> legacyReportService.render("42"));
}
```

## Virtual threads

- `@RunOnVirtualThread` (`io.smallrye.common.annotation.RunOnVirtualThread`) needs Java 21 or later. The build does not check the JDK. On an older JVM Quarkus logs a WARN ("You weren't able to create an executor that spawns virtual threads") and runs the method on the worker pool. Virtual threads are not pooled: each invocation gets a new one.
- Quarkus names them with a prefix followed by an index. The default prefix is set by `quarkus.virtual-threads.name-prefix`, which is build time (see `configuration.md`).
- The method sees the same duplicated context as an event loop endpoint (`Vertx.currentContext()` is a `DuplicatedContext`), so request scope and context locals work.
- Blocking calls inside the method, such as a REST client call or `Uni.await()`, block only the virtual thread.
- Use `@RunOnVirtualThread` for blocking code with simple control flow. Do not use it for CPU-bound loops: a long computation keeps its carrier thread.

## Context propagation

Quarkus includes SmallRye Context Propagation with `quarkus-rest-jackson`. Request-scoped beans are visible in work submitted to the managed executor and in `emitOn` chains.

```java
import jakarta.enterprise.context.RequestScoped;
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import io.smallrye.mutiny.Uni;
import org.eclipse.microprofile.context.ManagedExecutor;

@Path("/orders")
public class OrderResource {

    @Inject
    ManagedExecutor managedExecutor;

    @Inject
    RequestUser user;

    @GET
    public Uni<String> load() {
        return Uni.createFrom().completionStage(
                managedExecutor.supplyAsync(() -> "user=" + user.name()));
    }
}

// RequestUser.java
@RequestScoped
public class RequestUser {

    public String name() {
        return "alice";
    }
}
```

- `ManagedExecutor` is injected with `@Inject` and runs tasks on the Quarkus worker pool with the request context captured. Tasks run on `executor-thread-N` and see the request bean.
- `ThreadContext.withContextCapture(CompletionStage)` captures context for a `CompletionStage` that is not created by Quarkus (`org.eclipse.microprofile.context.ThreadContext`).
- `@CurrentThreadContext` (`io.smallrye.context.api.CurrentThreadContext`) on a method sets `propagated`, `cleared`, and `unchanged` for that call. `@ThreadContextConfig` and `@ManagedExecutorConfig` (`io.smallrye.context.api`) configure an injected `ThreadContext` or `ManagedExecutor`. `@NamedInstance("name")` shares one configured instance between injection points.

## Duplicated context and context locals

Each request runs on its own `io.vertx.core.Context` duplicate, so data put there stays with that request:

```java
import io.smallrye.common.vertx.ContextLocals;
import io.smallrye.mutiny.Uni;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/ctx")
public class CtxResource {

    @GET
    public Uni<String> show() {
        ContextLocals.put("requestId", "r-1");
        return Uni.createFrom().item(1)
                .map(i -> ContextLocals.<String>get("requestId").orElse("missing"));
    }
}
```

`ContextLocals.put` also works in `@Blocking` endpoints. Use `io.smallrye.common.vertx.VertxContext.isDuplicatedContext(Vertx.currentContext())` to check which kind of context you are on.

## Vert.x managed instance

Inject `io.vertx.mutiny.core.Vertx` with `@Inject` on a field or constructor, as in the `executeBlocking` example above.

- `io.vertx.core.Vertx` is the bare Vert.x API. `io.vertx.mutiny.core.Vertx` returns `Uni` and `Multi`.
- `Vertx.currentContext()` (static, on either variant) returns the Vert.x context of the current thread. Endpoints, event bus consumers, and virtual thread methods run in a `DuplicatedContext`.

## See Also

- [configuration.md](./configuration.md) - Thread pool, blocked-thread, and virtual thread properties
- [patterns.md](./patterns.md) - Full workflows that combine these calls
- [gotchas.md](./gotchas.md) - Thread failures and their symptoms
