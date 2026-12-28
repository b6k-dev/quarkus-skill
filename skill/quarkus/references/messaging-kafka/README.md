# Quarkus Messaging Kafka

Apache Kafka connector for SmallRye Reactive Messaging. Use it when channels read from or write to Kafka topics, when Kafka transactions or Kafka Streams are involved, or when messages carry Avro or JSON Schema payloads from a schema registry.

Channel annotations (`@Incoming`, `@Outgoing`, `@Channel`, `Emitter`, `Message`, acknowledgement) are the same for every connector. They are in [../messaging/README.md](../messaging/README.md). This module covers what is specific to Kafka.

## Quick Routing

| Need | Start with |
|------|------------|
| Consume or publish a Kafka topic from a channel | [api.md](./api.md) and [configuration.md](./configuration.md) |
| Choose what happens on failure (dead letter topic, retry topics) | [configuration.md](./configuration.md#failure-strategies) |
| Exactly-once consume-transform-produce | [patterns.md](./patterns.md#pattern-exactly-once-consume-transform-produce) |
| Avro or JSON Schema with Apicurio or Confluent | [patterns.md](./patterns.md#pattern-registry-backed-messages-avro-and-json-schema) |
| Kafka Streams pipeline with interactive queries | [patterns.md](./patterns.md#pattern-aggregate-with-kafka-streams-and-serve-the-result) |
| SASL, OAuth, or TLS to the broker | [configuration.md](./configuration.md#security) |
| Tests without a broker or against a real one | [testing.md](./testing.md) |
| Symptoms such as lost offsets, unhealthy readiness, or serializer errors | [gotchas.md](./gotchas.md) |

## In This Reference

- [api.md](./api.md) - Consumer and producer types, batches, `KafkaTransactions`, rebalance listeners, request-reply, serializers, share groups, Kafka Streams
- [configuration.md](./configuration.md) - Connector attributes, commit and failure strategies, transactions, schema registries, security, health
- [patterns.md](./patterns.md) - Publish after commit, retry and dead-letter, exactly-once, offsets from a timestamp, registry-backed messages, Kafka Streams
- [testing.md](./testing.md) - Dev Services, the in-memory connector, and the Kafka companion
- [gotchas.md](./gotchas.md) - Offsets, health, threading, serialization, native, and testing pitfalls

## Quick Start

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-messaging-kafka</artifactId>
</dependency>
```

```java
import jakarta.enterprise.context.ApplicationScoped;
import org.eclipse.microprofile.reactive.messaging.Incoming;

@ApplicationScoped
public class PriceListener {

    @Incoming("prices")
    public void onPrice(Double price) {
        // process price
    }
}
```

With one connector on the classpath, the `prices` channel attaches to Kafka and reads topic `prices`. In dev mode and tests, Dev Services start a broker when no bootstrap server is configured.

## See Also

- [../messaging/README.md](../messaging/README.md) - Channel model, annotations, and acknowledgement shared by all connectors
- [../messaging/patterns.md](../messaging/patterns.md) - Outbox and in-memory testing shared by all connectors
- [../concurrency/README.md](../concurrency/README.md) - `@Blocking`, event loop, and virtual threads
- [../configuration/README.md](../configuration/README.md) - Config sources, profiles, and property expressions
- [../observability/README.md](../observability/README.md) - Metrics, tracing, and health for Kafka channels
- [../dev-services/README.md](../dev-services/README.md) - Dev Services and Compose-managed brokers
