# CDI Events Reference

Use this module when the task is about in-process domain events with Jakarta CDI in Quarkus: `Event<T>`, `@Observes`, `@ObservesAsync`, transactional observers, and deciding when CDI events are enough.

## Overview

CDI events are the lightest eventing model in Quarkus.

- Use them when producers and observers live in the same service.
- Prefer them for portable, type-safe in-process choreography.
- Synchronous observers run in the firing thread, before `fire()` returns.
- Use transactional observers to align side effects with commit outcome.

## Choosing an In-Process Option

This table is the one comparison for CDI events, the Vert.x event bus, signals, in-memory channels, and broker-backed messaging. The other module READMEs link here.

| Need | Use | Module |
|------|-----|--------|
| Observers run inside the firing call, in `@Priority` order, or after the transaction commits | CDI events | `cdi-events` |
| String addresses, request-reply with a reply timeout, event-loop consumers, or clustering | Vert.x event bus | [vertx-event-bus](../vertx-event-bus/README.md) |
| Typed request-reply or send-to-one in one process, with no transaction phases (experimental) | Signals | [signals](../signals/README.md) |
| Reactive Messaging channels with no connector, inside one application | In-memory channels | [messaging](../messaging/README.md) |
| Delivery to another service, durability, or replay | Broker-backed messaging | [messaging](../messaging/README.md) |

In-memory channels call the receiver on the sending thread, and the receiver finishes before `send()` completes. Use CDI events when the observer must join the transaction.

## What This Covers

- `Event<T>` injection and event firing.
- Synchronous and asynchronous observers, and their ordering with `@Priority`.
- Transaction phases such as `AFTER_SUCCESS`.
- Exception behavior of `fire()` and `fireAsync()`.
- Migration guidance from local observers to broker-backed messaging.

## What This Does Not Cover

- Broker-backed channels and connectors.
- Vert.x Event Bus addresses, request-reply, and codecs.
- Quarkus Signals receivers and qualifiers.
- General CDI bean discovery and qualifier design beyond what events need.

## Quick Routing

1. `Event<T>`, `@Observes`, `@ObservesAsync`, transaction phases -> `api.md`
2. Relevant ArC and test settings -> `configuration.md`
3. Local event choreography and transaction-bound side effects -> `patterns.md`
4. Common observer, async, and transaction mistakes -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Core CDI event APIs and compact examples
- [configuration.md](./configuration.md) - High-value settings that affect observers and tests
- [patterns.md](./patterns.md) - Repeatable local eventing workflows
- [gotchas.md](./gotchas.md) - Common pitfalls around async delivery and transaction phases

## See Also

- [../dependency-injection/README.md](../dependency-injection/README.md) - Broader CDI/ArC injection, scopes, qualifiers, and bean model
- [../vertx-event-bus/README.md](../vertx-event-bus/README.md) - Local async request/reply and event-loop friendly messaging
- [../signals/README.md](../signals/README.md) - Typed in-process request-reply and send-to-one (experimental)
- [../messaging/README.md](../messaging/README.md) - Broker-backed asynchronous messaging across service boundaries
