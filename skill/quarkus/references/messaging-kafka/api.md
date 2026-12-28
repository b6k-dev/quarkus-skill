# Quarkus Messaging Kafka API Reference

Kafka connector Java API: consuming, producing, batches, transactions, rebalance listeners, request-reply, serializers, and Kafka Streams. Channel annotations and emitters in general are in [../messaging/api.md](../messaging/api.md).

## Dependencies

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-messaging-kafka</artifactId>
</dependency>
```

Add only what the code uses. Artifacts are managed by the Quarkus BOM unless noted.

| Need | Artifact |
|------|----------|
| Kafka Streams | `quarkus-kafka-streams` |
| Avro with Apicurio Registry | `quarkus-apicurio-registry-avro` (also brings `quarkus-avro`, which generates classes from `.avsc`) |
| JSON Schema with Apicurio Registry | `quarkus-apicurio-registry-json-schema` (classes are written by hand) |
| Avro with Confluent Schema Registry | `quarkus-confluent-registry-avro`, `quarkus-rest-client`, `io.confluent:kafka-avro-serializer:${confluent.version}` |
| JSON Schema with Confluent Schema Registry | `quarkus-confluent-registry-json-schema`, `quarkus-rest-client`, `io.confluent:kafka-json-schema-serializer:${confluent.version}` |
| JSON-B serializers | `quarkus-jsonb` |
| In-memory tests (JVM only) | `io.smallrye.reactive:smallrye-reactive-messaging-in-memory` (`test`) |
| Tests against a broker | `io.quarkus:quarkus-test-kafka-companion` (`test`) |

The Confluent serializers are not in the BOM. Declare the version in `<properties>` as `<confluent.version>`, use the latest release you need, and add the Confluent repository:

```xml
<repositories>
    <repository>
        <id>confluent</id>
        <url>https://packages.confluent.io/maven/</url>
    </repository>
</repositories>
```

Exclude `jakarta.ws.rs:jakarta.ws.rs-api` from the Confluent serde dependency.

## Consuming

`@Incoming` attaches the method to a channel. The topic has the name of the channel unless `topic` is set (see [configuration.md](./configuration.md#high-value-properties)).

```java
import jakarta.enterprise.context.ApplicationScoped;
import org.eclipse.microprofile.reactive.messaging.Incoming;

@ApplicationScoped
public class PriceConsumer {

    @Incoming("prices")
    public void consume(double price) {
        // process price
    }
}
```

The parameter type decides what the method receives and when the record is acknowledged:

| Parameter | Receives | Acknowledged |
|-----------|----------|--------------|
| `T` | Deserialized value | When the method returns |
| `Record<K, V>` (`io.smallrye.reactive.messaging.kafka.Record`) | Key and value | When the method returns |
| `ConsumerRecord<K, V>` (Kafka client type) | Topic, partition, offset, key, value | When the method returns |
| `Message<T>` | Payload and metadata | When your code calls `ack()` or `nack(Throwable)` |
| `List<T>`, `ConsumerRecords<K, V>`, `KafkaRecordBatch<K, V>`, `Message<List<T>>` | One poll result | Batch acknowledgement, see [Batches](#batches) |

A method that returns a `CompletionStage` or `Uni` acknowledges when it completes. Use `@Acknowledgment(Acknowledgment.Strategy.NONE)` (`org.eclipse.microprofile.reactive.messaging.Acknowledgment`) to disable acknowledgement.

Read Kafka metadata from a `Message` consumer:

```java
import java.util.concurrent.CompletionStage;
import io.smallrye.reactive.messaging.kafka.api.IncomingKafkaRecordMetadata;
import org.eclipse.microprofile.reactive.messaging.Incoming;
import org.eclipse.microprofile.reactive.messaging.Message;

@Incoming("prices")
public CompletionStage<Void> consume(Message<Double> message) {
    IncomingKafkaRecordMetadata<String, Double> metadata = message
            .getMetadata(IncomingKafkaRecordMetadata.class)
            .orElseThrow();
    String topic = metadata.getTopic();
    int partition = metadata.getPartition();
    long offset = metadata.getOffset();
    // process message.getPayload()
    return message.ack();
}
```

`IncomingKafkaRecordMetadata` exposes `getTopic()`, `getPartition()`, `getOffset()`, and `getKey()`. A nacked message goes through the channel's `failure-strategy`.

## Producing

Inject an `Emitter` and return its `CompletionStage` from the endpoint:

```java
import java.util.concurrent.CompletionStage;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.reactive.messaging.Channel;
import org.eclipse.microprofile.reactive.messaging.Emitter;

@Path("/quotes")
public class QuoteRequestResource {

    @Channel("quote-requests")
    Emitter<String> quoteRequests;

    @POST
    public CompletionStage<Void> request(String quoteId) {
        return quoteRequests.send(quoteId);
    }
}
```

- `send` completes when Kafka acknowledges the write (`acks`, `waitForWriteCompletion`) and completes exceptionally on failure.
- A `void` endpoint can answer before the write, so failures are not reported to the caller.
- `MutinyEmitter<T>` (`io.smallrye.reactive.messaging.MutinyEmitter`) offers `sendAndAwait`, which blocks until the write completes. Use it on a worker thread, for example in an endpoint that also uses a database transaction. See [patterns.md](./patterns.md#pattern-publish-after-the-database-commit).

Write a key with `Record`. A null key is allowed:

```java
import io.smallrye.reactive.messaging.kafka.Record;
import org.eclipse.microprofile.reactive.messaging.Channel;
import org.eclipse.microprofile.reactive.messaging.Emitter;

@Channel("prices")
Emitter<Record<String, Double>> prices;

prices.send(Record.of("EUR", 4.25));
```

To set the key, topic, partition, timestamp, or headers of one message, add `OutgoingKafkaRecordMetadata.<T>builder()` to a `Message` (`io.smallrye.reactive.messaging.kafka.api.OutgoingKafkaRecordMetadata`). A topic in the metadata overrides the channel's `topic`, which routes one channel to several topics.

Emitters buffer messages that Kafka has not accepted. Without `@OnOverflow` the buffer holds 128 messages (`mp.messaging.emitter.default-buffer-size`). When it is full, `send` fails with `SRMSG00034: Insufficient downstream requests to emit item`. Change the size per emitter. The other strategies are in [../messaging/api.md](../messaging/api.md#imperative-publishing-with-channel):

```java
import io.smallrye.reactive.messaging.MutinyEmitter;
import org.eclipse.microprofile.reactive.messaging.Channel;
import org.eclipse.microprofile.reactive.messaging.OnOverflow;

@Channel("prices")
@OnOverflow(value = OnOverflow.Strategy.BUFFER, bufferSize = 500)
MutinyEmitter<Double> prices;
```

The connector also limits writes waiting for broker acknowledgement with `max-inflight-messages` (default `1024`).

## Transactions

`KafkaTransactions<T>` writes records atomically in one Kafka transaction:

```java
import io.smallrye.mutiny.Uni;
import io.smallrye.reactive.messaging.kafka.KafkaRecord;
import io.smallrye.reactive.messaging.kafka.transactions.KafkaTransactions;
import jakarta.enterprise.context.ApplicationScoped;
import java.util.List;
import org.eclipse.microprofile.reactive.messaging.Channel;

@ApplicationScoped
public class LedgerWriter {

    @Channel("ledger-out")
    KafkaTransactions<String> ledger;

    public Uni<Void> writeEntries(String account, List<String> entries) {
        return ledger.withTransaction(tx -> {
            for (String entry : entries) {
                tx.send(KafkaRecord.of(account, entry));
            }
            return Uni.createFrom().voidItem();
        });
    }
}
```

- The transaction commits when the returned `Uni` succeeds and aborts when it fails. `tx.markForAbort()` aborts without failing.
- Quarkus sets `acks=all`, `enable.idempotence=true`, and `transactional.id=${quarkus.application.name}-<channel>` for a channel that injects `KafkaTransactions`. The id must be unique per application instance.
- A `withTransaction` call inside another transaction on the same channel throws `IllegalStateException` ("A transaction is already in progress for channel ..."). Run one transaction at a time per channel, or use the pooled producer (see [configuration.md](./configuration.md#transactions-and-pooled-producers)).
- `withTransactionAndAck(message, fn)` (returns `Uni<Void>`) and `withTransactionAndAwait(metadata, fn)` join a transaction to the consumed record's offset. Use them in consume-transform-produce, see [patterns.md](./patterns.md#pattern-exactly-once-consume-transform-produce).

## Batches

Batch mode delivers one poll result to the method. Quarkus detects batch parameter types from the signature.

```java
import java.util.List;
import jakarta.enterprise.context.ApplicationScoped;
import org.eclipse.microprofile.reactive.messaging.Incoming;

@ApplicationScoped
public class PriceBatchConsumer {

    @Incoming("prices")
    public void consume(List<Double> prices) {
        for (double price : prices) {
            // process price
        }
    }
}
```

`KafkaRecordBatch<K, V>` (`io.smallrye.reactive.messaging.kafka.KafkaRecordBatch`) gives per-record keys and a batch-level `ack()`:

```java
import java.util.concurrent.CompletionStage;
import io.smallrye.reactive.messaging.kafka.KafkaRecordBatch;
import org.eclipse.microprofile.reactive.messaging.Incoming;

@Incoming("prices")
public CompletionStage<Void> consume(KafkaRecordBatch<String, Double> batch) {
    batch.getRecords().forEach(record -> {
        String key = record.getKey();
        Double value = record.getPayload();
    });
    return batch.ack();
}
```

The value type of a `List<T>` or `KafkaRecordBatch<K, V>` batch is autodetected. `Message<ConsumerRecords<K, V>>` is not: set `value.deserializer` on the channel (see [patterns.md](./patterns.md#pattern-exactly-once-consume-transform-produce)).

## Consumer rebalance listener

Implement `KafkaConsumerRebalanceListener` as an `@Identifier` bean:

| Method (all `default`) | Called when |
|------------------------|-------------|
| `onPartitionsAssigned(Consumer<?, ?>, Collection<TopicPartition>)` | Partitions are assigned, including at startup |
| `onPartitionsRevoked(Consumer<?, ?>, Collection<TopicPartition>)` | Partitions are taken away during a rebalance |
| `onPartitionsLost(Consumer<?, ?>, Collection<TopicPartition>)` | Partitions are lost without a clean revoke |
| `onPartitionsSeeked(Consumer<?, ?>, Collection<TopicPartition>)` | Partitions were sought |

The methods run on the Kafka polling thread and block the rebalance. Do not return asynchronous work from them. The listener binds through `consumer-rebalance-listener.name`, or implicitly when its `@Identifier` equals the consumer `group.id`. A worked example is in [patterns.md](./patterns.md#pattern-start-consuming-from-a-point-in-time).

## Request-reply

`KafkaRequestReply<Req, Rep>` publishes a request and waits for the correlated reply:

```java
import io.smallrye.mutiny.Uni;
import io.smallrye.reactive.messaging.kafka.reply.KafkaRequestReply;
import jakarta.enterprise.context.ApplicationScoped;
import org.eclipse.microprofile.reactive.messaging.Channel;

@ApplicationScoped
public class PriceRequester {

    @Channel("price-requests")
    KafkaRequestReply<Integer, String> requests;

    public Uni<String> price(Integer productId) {
        return requests.request(productId);
    }
}
```

- Replies are read from the request topic with the suffix `-replies` (`KafkaRequestReply.DEFAULT_REPLIES_TOPIC_SUFFIX`), so `price-requests` replies on `price-requests-replies`.
- The request carries the headers `REPLY_CORRELATION_ID` and `REPLY_TOPIC`. A replier must send the correlation id back on the reply record.
- `requestMulti` returns a `Multi` for several replies.

A Quarkus replier is a method that returns the reply:

```java
import jakarta.enterprise.context.ApplicationScoped;
import org.eclipse.microprofile.reactive.messaging.Incoming;
import org.eclipse.microprofile.reactive.messaging.Outgoing;

@ApplicationScoped
public class PriceReplier {

    @Incoming("requests-in")
    @Outgoing("answers-out")
    public String answer(Integer productId) {
        return "price-" + productId;
    }
}
```

```properties
mp.messaging.incoming.requests-in.topic=price-requests
```

The connector copies the correlation id and writes to the topic named in `REPLY_TOPIC`, not to `answers-out`. When requester and replier are in one application, their channel names must differ. Otherwise the start fails with `value.deserializer ... must be set`.

## Kafka clients

`KafkaClientService` gives access to the connector's producers and consumers by channel name:

```java
import io.smallrye.reactive.messaging.kafka.KafkaClientService;
import io.smallrye.reactive.messaging.kafka.KafkaProducer;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import org.apache.kafka.clients.producer.ProducerRecord;

@ApplicationScoped
public class PriceSender {

    @Inject
    KafkaClientService clients;

    public void sendRaw() {
        KafkaProducer<String, Double> producer = clients.getProducer("prices-out");
        producer.send(new ProducerRecord<>("prices", "EUR", 4.25)).await().indefinitely();
    }
}
```

`getProducer(channel)`, `getConsumer(channel)`, and `getShareConsumer(channel)` take the channel name, and return `null` for a channel that does not exist. A channel that no emitter or method uses needs its connector and serializer in the configuration. `KafkaClientService` is experimental:

```properties
mp.messaging.outgoing.prices-out.connector=smallrye-kafka
mp.messaging.outgoing.prices-out.value.serializer=org.apache.kafka.common.serialization.DoubleSerializer
```

A plain Kafka `AdminClient` takes the connector's settings from the `Map<String, Object>` qualified with `@Identifier("default-kafka-broker")`. The map holds every property prefixed `kafka.`. Copy the keys that `AdminClientConfig.configNames()` lists before you create the client.

## Serializers

With the `smallrye-kafka` connector, Quarkus picks a serializer or deserializer from the Java type of the channel method or injection point:

- Primitives and wrappers (`short`, `int`, `long`, `float`, `double`), `byte[]`, `String`, `UUID`, `ByteBuffer`, `Bytes`, Vert.x `Buffer`, `JsonObject`, and `JsonArray`.
- Classes with a direct `Serializer<T>` or `Deserializer<T>` implementation.
- Subclasses of `ObjectMapperSerializer` / `ObjectMapperDeserializer` (Jackson) and `JsonbSerializer` / `JsonbDeserializer` (JSON-B). Quarkus generates a Jackson serializer for other POJOs.
- Avro classes and `GenericRecord` when a registry extension is present.

Rules:

- A serializer set in configuration is never replaced.
- Autodetection does not resolve `Message<ConsumerRecords<K, V>>`, JSON Schema types, or `Targeted` return types. Set the serializer on the channel for these.
- Disable autodetection with `quarkus.messaging.kafka.serializer-autodetection.enabled=false` (see [configuration.md](./configuration.md#serializers)).

Subclass for a POJO that needs a custom mapper or a generic type:

```java
import io.quarkus.kafka.client.serialization.ObjectMapperDeserializer;

public class FruitDeserializer extends ObjectMapperDeserializer<Fruit> {

    public FruitDeserializer() {
        super(Fruit.class);
    }
}
```

For a generic collection, pass a `TypeReference`: `super(new TypeReference<List<Fruit>>() {})`. The JSON-B equivalent passes a `java.lang.reflect.Type`.

## Avro and JSON Schema

- Avro: put `.avsc` files under `src/main/avro`. `quarkus-avro` generates the classes at build time and in dev mode. With a registry extension, the serializer and deserializer are autodetected for generated classes. Avro 1.12.2 and newer reject non-generated classes unless they are trusted (see [configuration.md](./configuration.md#schema-registries)).
- JSON Schema: write the POJO by hand and set `value.serializer` and `value.deserializer` explicitly. Example in [patterns.md](./patterns.md#pattern-registry-backed-messages-avro-and-json-schema).

## Share groups

Share groups (KIP-932) are early access and need Kafka 4.2 or newer brokers. Set `share-group=true` on the channel. The method receives a `ShareGroupAcknowledgement` (`io.smallrye.reactive.messaging.kafka.queues`) with `accept()`, `release()` (redeliver to another consumer), and `reject()` (no redelivery). Without an explicit call, the record is accepted on success.

## Kafka Streams

With `quarkus-kafka-streams`, declare the topology as a `@Produces` method. Quarkus starts and stops the Kafka Streams engine:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Produces;
import org.apache.kafka.common.serialization.Serdes;
import org.apache.kafka.streams.StreamsBuilder;
import org.apache.kafka.streams.Topology;
import org.apache.kafka.streams.kstream.Consumed;
import org.apache.kafka.streams.kstream.Produced;

@ApplicationScoped
public class TopologyProducer {

    @Produces
    public Topology buildTopology() {
        StreamsBuilder builder = new StreamsBuilder();
        builder.stream("orders", Consumed.with(Serdes.String(), Serdes.String()))
                .mapValues(value -> value.toUpperCase())
                .to("orders-upper", Produced.with(Serdes.String(), Serdes.String()));
        return builder.build();
    }
}
```

Query a state store with the injected `KafkaStreams`:

```java
import org.apache.kafka.streams.KafkaStreams;
import org.apache.kafka.streams.StoreQueryParameters;
import org.apache.kafka.streams.state.QueryableStoreTypes;
import org.apache.kafka.streams.state.ReadOnlyKeyValueStore;

ReadOnlyKeyValueStore<Integer, String> store = streams.store(StoreQueryParameters
        .fromNameAndType("orders-store", QueryableStoreTypes.keyValueStore()));
```

- `store(...)` throws `InvalidStateStoreException` until the pipeline is `RUNNING`. Retry or report unavailability instead of spinning.
- `streams.queryMetadataForKey(storeName, key, serializer)` returns `KeyQueryMetadata`. Its `activeHost()` gives `host()` and `port()`, which locate the instance that owns a key.
- Configuration is in [configuration.md](./configuration.md#kafka-streams).

## See Also

- [../messaging/api.md](../messaging/api.md) - Channel annotations, emitters, and `@Blocking` shared by all connectors
- [../concurrency/README.md](../concurrency/README.md) - Blocking and virtual-thread execution of consumers
