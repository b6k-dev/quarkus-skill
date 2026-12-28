# Quarkus Messaging Kafka Usage Patterns

Task-shaped Kafka recipes. Signatures are in [api.md](./api.md), attributes in [configuration.md](./configuration.md), and symptoms in [gotchas.md](./gotchas.md).

## Pattern: Publish after the database commit

When to use:

- An event may be lost when Kafka is down or the application crashes, for example a cache refresh.
- When every committed row needs its event, use the outbox pattern in [../messaging/patterns.md](../messaging/patterns.md#pattern-publish-events-atomically-with-an-outbox) instead.

Persist in a transactional service, then send from the resource after the commit:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.transaction.Transactional;

@ApplicationScoped
public class OrderService {

    @Transactional
    public Long place(String product) {
        PurchaseOrder order = new PurchaseOrder();
        order.product = product;
        order.persist();
        return order.id;
    }
}
```

```java
import io.smallrye.reactive.messaging.MutinyEmitter;
import jakarta.inject.Inject;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.reactive.messaging.Channel;

@Path("/orders")
public class OrderResource {

    @Inject
    OrderService orders;

    @Channel("order-events")
    MutinyEmitter<String> events;

    @POST
    public Long place(String product) {
        Long id = orders.place(product);
        events.sendAndAwait(id.toString());
        return id;
    }
}
```

`PurchaseOrder` is a `PanacheEntity` with a `product` field, so the example also needs `quarkus-hibernate-orm-panache` and a JDBC driver. The endpoint returns a plain value, so it runs on a worker thread, where the transaction and `sendAndAwait` may block. An endpoint that returns `CompletionStage` or `Uni` runs on the event loop, and the transaction then fails with `BlockingOperationNotAllowedException`.

- A `@Transactional` method that sends the event itself publishes before the commit, and a rollback does not recall the event.
- A send failure after the commit leaves the row without its event.

## Pattern: Retry, then dead-letter a failing consumer

Retry transient failures inside the consumer. Park the record after the last retry:

```java
import jakarta.enterprise.context.ApplicationScoped;
import org.eclipse.microprofile.faulttolerance.Retry;
import org.eclipse.microprofile.reactive.messaging.Incoming;
import io.smallrye.common.annotation.Blocking;

@ApplicationScoped
public class PaymentConsumer {

    @Incoming("payments")
    @Blocking
    @Retry(maxRetries = 3, delay = 500, jitter = 100)
    public void charge(Payment payment) {
        // call the payment provider; throw on failure
    }
}

record Payment(String orderId, long cents) {
}
```

```properties
mp.messaging.incoming.payments.failure-strategy=dead-letter-queue
mp.messaging.incoming.payments.dead-letter-queue.topic=payments-dlq
```

After the last retry the method throws, the record is nacked, and the dead letter topic receives it with the `dead-letter-reason` header. The offset is committed, so the partition keeps moving. Replay the dead letter topic after fixing the cause. `@Retry` requires `quarkus-smallrye-fault-tolerance`.

To retry on Kafka instead of in the method, use the delayed retry strategy. Failed records move to `payments_retry_10000`, `payments_retry_20000`, and `payments_retry_50000`, and the default `delayed-retry-topic.max-retries` is `3`:

```properties
mp.messaging.incoming.payments.failure-strategy=delayed-retry-topic
mp.messaging.incoming.payments.dead-letter-queue.topic=payments-dlq
```

## Pattern: Exactly-once consume-transform-produce

Records are read from one topic, transformed, and written to another in one Kafka transaction. Kafka transactions own the offsets, so the connector must not commit them:

```properties
mp.messaging.incoming.prices-in.connector=smallrye-kafka
mp.messaging.incoming.prices-in.topic=prices-tx
mp.messaging.incoming.prices-in.batch=true
mp.messaging.incoming.prices-in.commit-strategy=ignore
mp.messaging.incoming.prices-in.failure-strategy=ignore
mp.messaging.incoming.prices-in.value.deserializer=org.apache.kafka.common.serialization.IntegerDeserializer
mp.messaging.outgoing.prices-out.connector=smallrye-kafka
mp.messaging.outgoing.prices-out.topic=enriched
```

- `batch=true` is required. Without it the connector delivers single records, and the method fails with a `ClassCastException` because it expects a `ConsumerRecords` payload.
- `value.deserializer` is required for `Message<ConsumerRecords<K, V>>`. Without it, startup fails with `The attribute value.deserializer ... must be set`.
- `commit-strategy=ignore` lets the transaction own the offsets. `enable.auto.commit` is `false` by default.

```java
import io.smallrye.mutiny.Uni;
import io.smallrye.reactive.messaging.kafka.KafkaRecord;
import io.smallrye.reactive.messaging.kafka.transactions.KafkaTransactions;
import jakarta.enterprise.context.ApplicationScoped;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.eclipse.microprofile.reactive.messaging.Channel;
import org.eclipse.microprofile.reactive.messaging.Incoming;
import org.eclipse.microprofile.reactive.messaging.Message;
import org.eclipse.microprofile.reactive.messaging.OnOverflow;

@ApplicationScoped
public class PriceEnricher {

    @Channel("prices-out")
    @OnOverflow(value = OnOverflow.Strategy.BUFFER, bufferSize = 500)
    KafkaTransactions<Integer> out;

    @Incoming("prices-in")
    public Uni<Void> process(Message<ConsumerRecords<String, Integer>> batch) {
        return out.withTransactionAndAck(batch, emitter -> {
            for (ConsumerRecord<String, Integer> record : batch.getPayload()) {
                emitter.send(KafkaRecord.of(record.key(), record.value() + 1));
            }
            return Uni.createFrom().voidItem();
        });
    }
}
```

- Each poll is one transaction. The buffer size must cover `max.poll.records`.
- The consumed offsets join the transaction and commit with the output. On abort the consumer goes back to the last committed offset, or to the beginning of the partition when nothing was committed yet, even with `auto.offset.reset=latest`.
- With `failure-strategy=ignore` the channel stays up after an aborted transaction, and the same records are read again. The default `fail` stops the channel.
- A record that fails every time aborts every transaction and blocks its partition. Catch the error inside the function and send the record to an error topic in the same transaction, with the topic set in `OutgoingKafkaRecordMetadata`.
- Consumers of `enriched` need `isolation.level=read_committed`, otherwise they also read records of aborted transactions.

## Pattern: Start consuming from a point in time

A new or restarted consumer replays the last ten minutes. The listener's `@Identifier` equals the consumer `group.id`, so it binds without `consumer-rebalance-listener.name`:

```java
import java.time.Duration;
import java.util.Collection;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import jakarta.enterprise.context.ApplicationScoped;
import io.smallrye.common.annotation.Identifier;
import io.smallrye.reactive.messaging.kafka.KafkaConsumerRebalanceListener;
import org.apache.kafka.clients.consumer.Consumer;
import org.apache.kafka.common.TopicPartition;

@ApplicationScoped
@Identifier("prices-replay")
public class ReplayTenMinutes implements KafkaConsumerRebalanceListener {

    @Override
    public void onPartitionsAssigned(Consumer<?, ?> consumer, Collection<TopicPartition> partitions) {
        long startAt = System.currentTimeMillis() - Duration.ofMinutes(10).toMillis();
        Map<TopicPartition, Long> request = new HashMap<>();
        for (TopicPartition partition : partitions) {
            request.put(partition, startAt);
        }
        consumer.offsetsForTimes(request).forEach((partition, found) -> {
            if (found == null) {
                consumer.seekToEnd(List.of(partition));
            } else {
                consumer.seek(partition, found.offset());
            }
        });
    }
}
```

```properties
mp.messaging.incoming.prices.group.id=prices-replay
mp.messaging.incoming.prices.commit-strategy=ignore
```

- The listener positions the consumer, so `commit-strategy=ignore` commits nothing.
- `offsetsForTimes` returns `null` for a partition without a newer record. That partition starts at its end.
- Every assignment, including every rebalance, seeks to the timestamp. The consumer must be idempotent.
- Use `assign-seek` ([configuration.md](./configuration.md#incoming-attributes)) when partitions and offsets are known and no rebalance should happen.

## Pattern: Registry-backed messages (Avro and JSON Schema)

Avro with Apicurio Registry. Put the schema in `src/main/avro/movie.avsc`. `quarkus-avro` generates `org.acme.kafka.quarkus.Movie` at build time:

```json
{
  "namespace": "org.acme.kafka.quarkus",
  "type": "record",
  "name": "Movie",
  "fields": [
    { "name": "title", "type": "string" },
    { "name": "year", "type": "int" }
  ]
}
```

```properties
%prod.mp.messaging.connector.smallrye-kafka.apicurio.registry.url=http://registry.internal:8080/apis/registry/v3
mp.messaging.outgoing.movies.connector=smallrye-kafka
mp.messaging.outgoing.movies.topic=movies
mp.messaging.outgoing.movies.apicurio.registry.auto-register=true
mp.messaging.incoming.movies-from-kafka.connector=smallrye-kafka
mp.messaging.incoming.movies-from-kafka.topic=movies
mp.messaging.incoming.movies-from-kafka.auto.offset.reset=earliest
```

The serializer and deserializer are autodetected for the generated `Movie`. Dev Services provide the registry in dev mode and tests.

Inject `Emitter<Movie>` on the `movies` channel and consume with `@Incoming("movies-from-kafka")`, as for any other type. Both sides use the generated `Movie` class.

JSON Schema with Apicurio Registry. Autodetection does not resolve JSON Schema types, so both serializers are set. Write the POJO by hand with a no-argument constructor and getters, then configure:

```properties
mp.messaging.outgoing.movies.connector=smallrye-kafka
mp.messaging.outgoing.movies.topic=movies
mp.messaging.outgoing.movies.value.serializer=io.apicurio.registry.serde.jsonschema.JsonSchemaKafkaSerializer
mp.messaging.outgoing.movies.apicurio.registry.artifact.schema.location=json-schema.json
mp.messaging.outgoing.movies.apicurio.registry.auto-register=true
mp.messaging.incoming.movies-from-kafka.connector=smallrye-kafka
mp.messaging.incoming.movies-from-kafka.topic=movies
mp.messaging.incoming.movies-from-kafka.value.deserializer=io.apicurio.registry.serde.jsonschema.JsonSchemaKafkaDeserializer
```

Place `json-schema.json` in `src/main/resources`. A serializer set in configuration is never replaced, so Avro channels in the same application keep their autodetected serializers.

## Pattern: Aggregate with Kafka Streams and serve the result

A running count per key is queryable over HTTP without subscribing to the output topic:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Produces;
import org.apache.kafka.common.serialization.Serdes;
import org.apache.kafka.streams.StreamsBuilder;
import org.apache.kafka.streams.Topology;
import org.apache.kafka.streams.kstream.Consumed;
import org.apache.kafka.streams.kstream.Materialized;
import org.apache.kafka.streams.kstream.Produced;

@ApplicationScoped
public class OrderCountTopology {

    static final String STORE = "orders-per-customer";

    @Produces
    public Topology topology() {
        StreamsBuilder builder = new StreamsBuilder();
        builder.stream("orders", Consumed.with(Serdes.String(), Serdes.String()))
                .groupByKey()
                .count(Materialized.as(STORE))
                .toStream()
                .to("orders-per-customer-out", Produced.with(Serdes.String(), Serdes.Long()));
        return builder.build();
    }
}
```

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.PathParam;
import jakarta.ws.rs.core.Response;
import org.apache.kafka.streams.KafkaStreams;
import org.apache.kafka.streams.StoreQueryParameters;
import org.apache.kafka.streams.errors.InvalidStateStoreException;
import org.apache.kafka.streams.state.QueryableStoreTypes;
import org.apache.kafka.streams.state.ReadOnlyKeyValueStore;

@ApplicationScoped
@Path("/orders")
public class OrderCountResource {

    @Inject
    KafkaStreams streams;

    @GET
    @Path("/{customer}/count")
    public Response count(@PathParam("customer") String customer) {
        Long count;
        try {
            ReadOnlyKeyValueStore<String, Long> store = streams.store(StoreQueryParameters.fromNameAndType(
                    OrderCountTopology.STORE, QueryableStoreTypes.keyValueStore()));
            count = store.get(customer);
        } catch (InvalidStateStoreException notRunningYet) {
            return Response.status(Response.Status.SERVICE_UNAVAILABLE).build();
        }
        return count == null
                ? Response.status(Response.Status.NOT_FOUND).build()
                : Response.ok(count).build();
    }
}
```

```properties
%prod.kafka.bootstrap.servers=kafka.internal:9092
quarkus.kafka-streams.application-id=order-counter
quarkus.kafka-streams.topics=orders
```

- The state store exists only while the pipeline runs. The `503` covers the time before `RUNNING`. Keep `store.get` inside the `try`, because `store` can already succeed while the pipeline still starts, and the read then fails.
- With several instances, a key may live on another instance. Use `queryMetadataForKey` ([api.md](./api.md#kafka-streams)).

## See Also

- [../messaging/patterns.md](../messaging/patterns.md) - Channel patterns, outbox, and in-memory tests shared by all connectors
- [../fault-tolerance/README.md](../fault-tolerance/README.md) - `@Retry` and other fault-tolerance annotations
