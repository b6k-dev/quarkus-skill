# Messaging Reference

Use this module when an event crosses a service or process boundary, or when you need broker-backed asynchronous messaging with durability, buffering, replay, or consumer scaling.

## Overview

Quarkus Messaging is built on MicroProfile Reactive Messaging with SmallRye connectors.

- Use it for AMQP 1.0, RabbitMQ, Apache Pulsar, MQTT, and similar broker-backed channels. Kafka is covered in [../messaging-kafka/README.md](../messaging-kafka/README.md).
- Model application flow with named channels, `@Incoming`, `@Outgoing`, and `@Channel`.
- Keep business code connector-agnostic where possible. Push broker details into configuration.
- Use it when messages must survive restarts, move between services, or wait in a broker queue.

## Choosing an Option

- The event must reach another service, survive a restart, or be replayed: use a broker-backed channel from this module.
- The event stays inside one application: compare CDI events, the Vert.x event bus, signals, and in-memory channels in [../cdi-events/README.md](../cdi-events/README.md#choosing-an-in-process-option).

## What This Covers

- Reactive Messaging channel model and connector-backed channels.
- `@Incoming`, `@Outgoing`, `@Channel`, emitters, `Message`, `Targeted`, `@Broadcast`, `@Merge`, and pausable channels.
- AMQP, RabbitMQ, Pulsar, and MQTT connector settings, failure strategies, and Dev Services.
- Health, metrics, tracing, TLS integration, and `InMemoryConnector` testing.

## What This Does Not Cover

- Kafka connector details (see [../messaging-kafka/README.md](../messaging-kafka/README.md)).
- In-process observer patterns (see [../cdi-events/README.md](../cdi-events/README.md)).
- Vert.x local event bus request/reply and pub/sub addresses.
- Low-level provider clients used directly instead of Reactive Messaging.
- JMS.

## Quick Routing

1. Channel annotations, emitters, metadata, execution control -> `api.md`
2. Connector and channel properties, failure strategies, Dev Services, TLS -> `configuration.md`
3. End-to-end integration and testing workflows -> `patterns.md`
4. Common delivery-model mistakes and Quarkus-specific limits -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Core channel APIs, broker connector quick reference, and copy-ready examples
- [configuration.md](./configuration.md) - Channel attributes, broker settings, failure strategies, and Dev Services
- [patterns.md](./patterns.md) - Repeatable producer, consumer, stream, outbox, and test workflows
- [gotchas.md](./gotchas.md) - Common pitfalls around wiring, execution, acknowledgement, and testing

## See Also

- [../messaging-kafka/README.md](../messaging-kafka/README.md) - Kafka connector, serialization, and Kafka Streams
- [../cdi-events/README.md](../cdi-events/README.md) - CDI events for same-process observer patterns
- [../vertx-event-bus/README.md](../vertx-event-bus/README.md) - Local async request/reply and pub/sub with Vert.x addresses
- [../concurrency/README.md](../concurrency/README.md) - Event loop, worker, and virtual thread execution
- [../configuration/README.md](../configuration/README.md) - Profiles and property layering for connector setup
- [../web-http/README.md](../web-http/README.md) - TLS registry for connector TLS
- [../web-rest/README.md](../web-rest/README.md) - HTTP endpoints that publish or stream messages
- [../observability/README.md](../observability/README.md) - Metrics, health, and tracing for channels
- [../dev-services/README.md](../dev-services/README.md) - Broker containers in dev mode and tests
