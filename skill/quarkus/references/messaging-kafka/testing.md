# Quarkus Messaging Kafka Testing Reference

Dev Services during development and tests, the in-memory connector for JVM tests without a broker, and the Kafka companion for tests against a real broker. Attributes are in [configuration.md](./configuration.md).

Dev Services start a broker in dev mode and tests when a Kafka extension is present. They need a container runtime and are turned off when `kafka.bootstrap.servers` is set.

## In-memory tests

The in-memory connector replaces a Kafka channel in JVM tests only. Add `io.smallrye.reactive:smallrye-reactive-messaging-in-memory` (`test`). The test for plain payloads is the same for every connector, see [../messaging/patterns.md](../messaging/patterns.md#pattern-test-without-a-broker-using-inmemoryconnector). A consumer that uses Kafka types such as `KafkaRecordBatch` needs Kafka messages. Switch the channel in a test resource:

```java
import java.util.Map;
import io.quarkus.test.common.QuarkusTestResourceLifecycleManager;
import io.smallrye.reactive.messaging.memory.InMemoryConnector;

public class KafkaInMemoryResource implements QuarkusTestResourceLifecycleManager {

    @Override
    public Map<String, String> start() {
        return InMemoryConnector.switchIncomingChannelsToInMemory("prices");
    }

    @Override
    public void stop() {
        InMemoryConnector.clear();
    }
}
```

The application has an incoming channel `prices` that takes a `KafkaRecordBatch<String, Double>`. The test sends a batch and waits for the commit:

```java
import static org.awaitility.Awaitility.await;

import io.quarkus.test.common.QuarkusTestResource;
import io.quarkus.test.junit.QuarkusTest;
import io.smallrye.mutiny.Uni;
import io.smallrye.reactive.messaging.kafka.IncomingKafkaRecord;
import io.smallrye.reactive.messaging.kafka.IncomingKafkaRecordBatch;
import io.smallrye.reactive.messaging.kafka.commit.KafkaCommitHandler;
import io.smallrye.reactive.messaging.kafka.fault.KafkaFailureHandler;
import io.smallrye.reactive.messaging.memory.InMemoryConnector;
import io.smallrye.reactive.messaging.memory.InMemorySource;
import jakarta.inject.Inject;
import java.util.List;
import java.util.Map;
import java.util.concurrent.atomic.AtomicBoolean;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.apache.kafka.common.TopicPartition;
import org.eclipse.microprofile.reactive.messaging.Metadata;
import org.eclipse.microprofile.reactive.messaging.spi.Connector;
import org.junit.jupiter.api.Test;

@QuarkusTest
@QuarkusTestResource(KafkaInMemoryResource.class)
class PriceBatchTest {

    @Inject
    @Connector("smallrye-in-memory")
    InMemoryConnector connector;

    @Test
    void commitsTheBatch() {
        String channel = "prices";
        InMemorySource<IncomingKafkaRecordBatch<String, Double>> source = connector.source(channel);
        AtomicBoolean committed = new AtomicBoolean(false);

        KafkaCommitHandler commitHandler = new KafkaCommitHandler() {
            @Override
            public <K, V> Uni<Void> handle(IncomingKafkaRecord<K, V> record) {
                committed.set(true);
                return Uni.createFrom().voidItem();
            }
        };
        KafkaFailureHandler failureHandler = new KafkaFailureHandler() {
            @Override
            public <K, V> Uni<Void> handle(IncomingKafkaRecord<K, V> record, Throwable reason,
                    Metadata metadata) {
                return Uni.createFrom().voidItem();
            }
        };

        ConsumerRecord<String, Double> record = new ConsumerRecord<>(channel, 0, 0L, "EUR", 4.25);
        ConsumerRecords<String, Double> records = new ConsumerRecords<>(
                Map.of(new TopicPartition(channel, 0), List.of(record)));
        IncomingKafkaRecordBatch<String, Double> batch = new IncomingKafkaRecordBatch<>(
                records, channel, 0, commitHandler, failureHandler, false, false);

        source.send(batch);

        await().until(committed::get);
    }
}
```

## Kafka companion tests

The companion produces and consumes against the broker that Dev Services start. Add `io.quarkus:quarkus-test-kafka-companion` (`test`). The application consumes `orders` and writes `orders-processed`:

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import io.quarkus.test.common.QuarkusTestResource;
import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.kafka.InjectKafkaCompanion;
import io.quarkus.test.kafka.KafkaCompanionResource;
import io.smallrye.reactive.messaging.kafka.companion.ConsumerTask;
import io.smallrye.reactive.messaging.kafka.companion.KafkaCompanion;
import java.util.UUID;
import org.apache.kafka.clients.producer.ProducerRecord;
import org.junit.jupiter.api.Test;

@QuarkusTest
@QuarkusTestResource(KafkaCompanionResource.class)
class OrderProcessorTest {

    @InjectKafkaCompanion
    KafkaCompanion companion;

    @Test
    void processesEveryOrder() {
        String inputTopic = "orders";
        String outputTopic = "orders-processed";
        long orderCount = 10L;

        companion.produceStrings().usingGenerator(
                i -> new ProducerRecord<>(inputTopic, UUID.randomUUID().toString()),
                orderCount);

        ConsumerTask<String, String> processed = companion.consumeStrings()
                .fromTopics(outputTopic, orderCount);
        processed.awaitCompletion();

        assertEquals(orderCount, processed.count());
    }
}
```

```properties
mp.messaging.incoming.orders.connector=smallrye-kafka
mp.messaging.incoming.orders.auto.offset.reset=earliest
mp.messaging.outgoing.orders-processed.connector=smallrye-kafka
```

- `usingGenerator(fn, count)` stops after `count` records. Without a count the producer keeps writing.
- `awaitCompletion()` waits 10 seconds by default. Pass a `Duration` for a slower pipeline.

## See Also

- [../testing/README.md](../testing/README.md) - Test resources and Quarkus test setup
- [../messaging/README.md](../messaging/README.md) - Tests with the in-memory connector
