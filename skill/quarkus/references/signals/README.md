# Quarkus Signals Reference

Use this module when components in one application need typed, in-process messages with publish, send, or request-reply delivery, using the Quarkus Signals API.

## Overview

A `Signal<T>` emits an object, optionally with qualifiers and metadata, to receivers declared with `@Receives` or registered at runtime with `Receivers`.

- Experimental. Early feedback is requested, and there is no guarantee of stability or long-term presence. Pin the Quarkus version.
- Receivers run asynchronously. `publish()` and `send()` return before blocking receivers finish. `request()` waits for the answer.
- Resolution uses the signal type and qualifiers, following CDI observer rules with one difference: a receiver without qualifiers matches only `@Default`.
- `publish()` and `send()` log receiver failures instead of throwing them. `request()` throws.

## When to Choose Signals

Choose signals for typed request-reply or send-to-one inside one process, when you need no transaction phases or string addresses. Signals do not cluster. For the comparison with CDI events, the event bus, in-memory channels, and messaging, see [the table in cdi-events](../cdi-events/README.md#choosing-an-in-process-option).

## What This Covers

- Injecting `Signal<T>`, qualifiers, `select`, and metadata.
- Emission modes: `publish`, `send`, `request`, and their `reactive()` variants.
- Receiver methods, `SignalContext`, execution model, and programmatic `Receivers`.
- Failure semantics, the SPI for metadata enrichers and receiver interceptors, and receiver concurrency limits.

## What This Does Not Cover

- Transaction-bound delivery and CDI observers (see `cdi-events`).
- Vert.x Event Bus addresses, codecs, and clustering (see `vertx-event-bus`).
- Broker-backed channels (see `messaging`).

## Quick Routing

1. Injection, qualifiers, emission modes, receivers, SPI -> `api.md`
2. Receiver concurrency limits -> `configuration.md`
3. Request-reply pipelines, runtime receivers, testing -> `patterns.md`
4. Silent failures, null responses, qualifier surprises -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Emission modes, qualifiers, receivers, execution model, SPI
- [configuration.md](./configuration.md) - Receiver concurrency limits
- [patterns.md](./patterns.md) - Request-reply pipelines, runtime receivers, tests
- [gotchas.md](./gotchas.md) - Silent failures, qualifier and execution surprises

## See Also

- [../cdi-events/README.md](../cdi-events/README.md) - Synchronous CDI observers and transaction phases
- [../vertx-event-bus/README.md](../vertx-event-bus/README.md) - String-addressed local and clustered event bus
- [../messaging/README.md](../messaging/README.md) - Broker-backed messaging across process boundaries
- [../dependency-injection/README.md](../dependency-injection/README.md) - Scopes and the bean model for receiver classes
