# Quarkus Messaging Kafka Gotchas

Kafka-specific pitfalls, symptoms, and fixes. Channel-wide pitfalls are in [../messaging/gotchas.md](../messaging/gotchas.md).

## Startup and wiring

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| No broker starts in dev mode and the connector cannot connect | `kafka.bootstrap.servers` is set, which turns Dev Services off | Remove it for Dev Services, or run the broker yourself |
| Startup fails with `The attribute value.deserializer ... must be set` | Autodetection does not resolve the type, for example `Message<ConsumerRecords<K, V>>` or a JSON Schema type | Set `value.deserializer` or `value.serializer` explicitly. See [patterns.md](./patterns.md#pattern-exactly-once-consume-transform-produce) and [patterns.md](./patterns.md#pattern-registry-backed-messages-avro-and-json-schema) |
| Dev Services ignore a `topic-partitions` value | The topic already exists, and Dev Services do not repartition existing topics | Delete the topic in the broker, or create it with the right count yourself |
| Kafka channels are not attached to the connector | Several connectors are on the classpath, so attachment is not automatic | Set `mp.messaging.<direction>.<channel>.connector=smallrye-kafka` |

## Offsets and message loss

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Consumer skips old records on a new group | `auto.offset.reset` defaults to `latest` | Set `auto.offset.reset=earliest` for the first start, or use `assign-seek` |
| Some records are lost after a crash with `commit-strategy=latest` | Offset advances to the latest acked record, past unfinished older records | Use `throttled` (default) unless processing is strictly synchronous |
| The last records are processed again after a crash | `throttled` commits every 5 seconds (`auto.commit.interval.ms`), so acked records can be uncommitted | Make the consumer idempotent |
| The whole topic is processed again on every start | The group ID changes on every start (`${quarkus.uuid}`) with `auto.offset.reset=earliest`, or nothing commits offsets (`commit-strategy=ignore`) | Use a fixed `group.id` and the default commit strategy |
| Records are lost with `enable.auto.commit=true` | The Kafka client commits offsets before processing finishes | Leave `enable.auto.commit` at `false` unless the loss is acceptable |
| One record blocks an exactly-once consumer, which repeats the same batch | The record fails every time, so every transaction aborts and the offsets go back | Handle the bad record inside the transaction. See [patterns.md](./patterns.md#pattern-exactly-once-consume-transform-produce) |
| Replayed records repeat on every rebalance | A rebalance listener seeks on every assignment | Seek only when needed. See [patterns.md](./patterns.md#pattern-start-consuming-from-a-point-in-time) |

## Health and backpressure

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Liveness fails with `The record ... has waited for ... seconds to be acknowledged`, and consumption stops | A record stayed unacknowledged longer than `throttled.unprocessed-record-max-age.ms` (default `60000`) | Acknowledge every record. Raise the limit for slow processing. With `@Acknowledgment(NONE)`, set `commit-strategy=ignore` |
| One malformed record stops the channel, and the dead letter topic stays empty | `fail-on-deserialization-failure` is `true` (default), so the failure strategy is not used | See [Deserialization failures](./configuration.md#deserialization-failures) |
| Readiness reports `No partition assignments for channel` | `health-topic-verification-enabled=true`, and the group has more consumers than partitions | Add partitions, or lower `concurrency` or the number of instances |

## Threads and concurrency

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Consumer stalls under load | A blocking call runs on the event loop | Add `@Blocking`, or use a `Uni` that does not block |
| `ordered=partition` gives no speed-up | Ordering serializes each partition | Add partitions and `concurrency`, or use `@Blocking(ordered = false)` when order does not matter |
| Pooled producer transactions fail | More parallel transactions than `pooled-producer.max-pool-size` | Keep parallelism at or below the pool size |
| `IllegalStateException` when a transaction starts | A `KafkaTransactions` call runs inside a transaction that is still open, such as a nested or concurrent call on the same channel | Use one transaction per call and do not call the channel from another transaction |
| Consumer reads records from aborted transactions | The default `isolation.level` is `read_uncommitted` | Set `isolation.level=read_committed` on the downstream consumer |

## Serialization

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| A tombstone is stored as the text `"null"` | Jackson and JSON-B write `null` as a string | Set `json.serialize.null-as-null=true` on the channel |
| Avro message is rejected with a `SecurityException` | Avro 1.12.2 and newer trust only generated classes | Add `quarkus.avro.trusted-classes` or `quarkus.avro.trusted-packages` (build time) |
| Avro messages fail to read after a registry migration | Schema id width differs between Apicurio 2 (8 bytes) and Apicurio 3 (4 bytes) | Use `apicurio.registry.id-handler=io.apicurio.registry.serde.OptimisticFallbackIdHandler` while migrating. The class name without the package gives a `ClassNotFoundException` |
| The message format changes after a class was added | Autodetection prefers a `Serializer<T>` or `ObjectMapperSerializer<T>` class of the application over the generated one | Set the serializer explicitly on the channel |

## Native and packaging

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Snappy compression fails in a native executable | Snappy native support is off | Set `quarkus.kafka.snappy.enabled=true` |
| OAuth callback handler is missing at runtime in native | SSL classes are not included | Set `quarkus.ssl.native=true` (build time) |
| Native test cannot inject `InMemoryConnector` | Native tests do not support injection | Keep the in-memory connector to JVM tests |

## Testing

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Kafka companion test waits and fails with `No completion (or failure) event received` | The application's consumer starts after the companion produced, and the default `latest` skips those records | Set `auto.offset.reset=earliest` on the consumer |
| Companion producer never stops | `usingGenerator` was called without a record count or duration | Pass a count, for example `usingGenerator(fn, 10L)` |
| In a test with in-memory channels, a consumer does not receive what the application sends to the same topic | In-memory channels are not connected through topics. An outgoing channel ends in an `InMemorySink` | Send with `connector.source(...)` and read with `connector.sink(...)`, or use the companion |

## See Also

- [../messaging/gotchas.md](../messaging/gotchas.md) - Channel-wide wiring, threading, and acknowledgement pitfalls
- [../observability/README.md](../observability/README.md) - Metrics and health for Kafka channels
