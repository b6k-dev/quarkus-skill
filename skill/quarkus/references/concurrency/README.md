# Concurrency Reference

Use this module when the question is on which thread code runs, how to move work between the event loop, worker threads, and virtual threads, or how to write Mutiny pipelines that use the managed Vert.x instance.

## Overview

- REST endpoints that return a plain value or `void` run on a worker thread from the Quarkus pool. REST endpoints that return `Uni` run on the event loop (I/O) thread. Event bus consumers run on the event loop unless annotated. Few event loop threads serve many requests, so they must never block.
- `@Blocking`, `@NonBlocking`, and `@RunOnVirtualThread` override that choice per method.
- Mutiny (`Uni`, `Multi`) is the async API. Quarkus subscribes to return values from endpoints and consumers for you.
- Request data travels with Vert.x duplicated contexts and CDI request scope. Thread locals do not follow work across threads.

## Guidelines

- Pick the thread with an annotation, not by hiding a blocking call in a lambda.
- Use `Uni` on the event loop for high-concurrency I/O, `@Blocking` for blocking libraries, and `@RunOnVirtualThread` for simple blocking code on Java 21+.
- Never call `await()` on an event loop thread. It throws.
- Keep `@RunOnVirtualThread` off methods annotated `@NonBlocking` and off `Uni`-returning endpoints.

## Scope boundaries

- This module owns thread selection, Mutiny, virtual threads, context propagation, and the managed Vert.x instance.
- Event bus delivery, addresses, and codecs belong to `vertx-event-bus`.
- Reactive database clients and reactive Panache belong to `data-reactive`.
- Endpoint signatures, parameters, and JSON belong to `web-rest`.

## Quick Routing

1. Which annotation or signature picks the thread, and what it runs on -> `api.md`
2. Pool sizes, blocked-thread limits, virtual thread naming -> `configuration.md`
3. Blocking calls in endpoints, reactive chains, virtual thread handlers, live events for many subscribers -> `patterns.md`
4. Symptoms such as `cannot be blocked`, blocked-thread warnings, build errors -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Thread selection annotations, Mutiny calls, virtual threads, context propagation, Vert.x instance
- [configuration.md](./configuration.md) - Thread pool, Vert.x blocked-thread, and virtual thread properties
- [patterns.md](./patterns.md) - Blocking work inside reactive and virtual thread code, live events for many subscribers
- [gotchas.md](./gotchas.md) - Thread-related failures and fixes

## See Also

- [../web-rest/README.md](../web-rest/README.md) - Endpoint signatures and REST behavior that decide the default thread
- [../vertx-event-bus/README.md](../vertx-event-bus/README.md) - `@ConsumeEvent` and event bus messaging
- [../messaging/README.md](../messaging/README.md) - `@Blocking` and `@RunOnVirtualThread` on `@Incoming` methods
- [../data-reactive/README.md](../data-reactive/README.md) - Reactive SQL clients and Hibernate Reactive on the event loop
- [../service-communication-rest/README.md](../service-communication-rest/README.md) - Blocking REST client calls on virtual threads
- [../service-communication-grpc/README.md](../service-communication-grpc/README.md) - gRPC services with `@Blocking` and `@RunOnVirtualThread`
- [../dependency-injection/README.md](../dependency-injection/README.md) - Request scope and other CDI contexts that propagate to async work
- [../security-core/README.md](../security-core/README.md) - Blocking identity lookups that must run off the event loop
- [../observability-logging/README.md](../observability-logging/README.md) - MDC values stored in duplicated contexts
