# Quarkus Fault Tolerance Reference

Use this module when the task adds retries, timeouts, circuit breakers, fallbacks, bulkheads, or rate limits to calls that can fail, or when a fault tolerance annotation behaves differently than expected.

## Overview

- Quarkus implements MicroProfile Fault Tolerance with SmallRye Fault Tolerance and adds `@RateLimit`, `@ApplyGuard`, and the programmatic `Guard` API.
- Add `io.quarkus:quarkus-smallrye-fault-tolerance`. The MicroProfile and SmallRye annotation APIs come with it.
- Strategies apply through a CDI interceptor to methods of CDI beans.
- Methods that return `Uni` or `CompletionStage` get asynchronous fault tolerance without `@Asynchronous`.
- Every attribute can be overridden per method in `application.properties` without code changes.

## Guidelines

- Put `@Retry` only on operations that are safe to repeat. A retry runs the method body again.
- Stack the strategies in one method when they protect the same call. Each strategy has a fixed place in the chain. See [api.md](./api.md) for the order.
- Use `@CircuitBreakerName` on every breaker that code or tests read.
- Give every breaker-protected or retried call a `@Fallback` or an explicit error contract. The caller must handle `CircuitBreakerOpenException` or the original exception.

## Scope split

- This module covers the annotations, their order, their configuration, and their exceptions.
- REST client URLs, timeouts, and proxies belong to `service-communication-rest`.
- Limiting incoming requests (load shedding, concurrency on the server) belongs to `web-http`.
- Event loop, worker threads, and Mutiny operators belong to `concurrency`.
- Fault tolerance metrics are emitted through the metrics extensions described in `observability-metrics`.

## Quick Routing

1. Annotations, attributes, exception types, programmatic `Guard`, `Uni` results -> `api.md`
2. Global switches and per-method property keys -> `configuration.md`
3. Combining strategies, transactional retries, limits, tests -> `patterns.md`
4. Unexpected invocation counts, exceptions, or open circuits -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Annotations, strategy order, exceptions, `Uni` results, and the programmatic `Guard` API
- [configuration.md](./configuration.md) - Global switches, per-method property keys with their defaults, and metrics
- [patterns.md](./patterns.md) - Combined strategies, transactional retries, limits, and tests
- [gotchas.md](./gotchas.md) - Retry counts, transactions, exception matching, breaker, timeout, and limit pitfalls

## See Also

- [../service-communication-rest/README.md](../service-communication-rest/README.md) - REST client setup and outbound calls that need resilience
- [../web-http/README.md](../web-http/README.md) - Server-side overload protection and request limits
- [../concurrency/README.md](../concurrency/README.md) - Event loop, worker threads, and Mutiny behavior under retries and timeouts
- [../dependency-injection/README.md](../dependency-injection/README.md) - CDI beans and interceptors that carry the annotations
- [../observability-metrics/README.md](../observability-metrics/README.md) - Where fault tolerance metrics are exported
- [../testing/README.md](../testing/README.md) - `@QuarkusTest` setup for testing resilient beans
