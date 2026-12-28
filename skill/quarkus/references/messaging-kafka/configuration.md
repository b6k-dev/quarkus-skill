# Quarkus Messaging Kafka Configuration Reference

Kafka connector attributes, commit and failure strategies, transactions, schema registries, security, Kafka Streams, and health. Channel attributes shared by all connectors are in [../messaging/configuration.md](../messaging/configuration.md).

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `mp.messaging.incoming.<channel>.connector=smallrye-kafka` | attached automatically when it is the only connector | Several connectors are on the classpath |
| `mp.messaging.incoming.<channel>.topic` | channel name | The topic name differs from the channel |
| `mp.messaging.outgoing.<channel>.topic` | channel name | Publish to a topic whose name differs from the channel |
| `mp.messaging.incoming.<channel>.group.id` | `quarkus.application.name` | Use another consumer group, or `${quarkus.uuid}` for a new group on every start |
| `mp.messaging.incoming.<channel>.auto.offset.reset` | `latest` | Start from `earliest` when the group has no committed offset |
| `mp.messaging.incoming.<channel>.commit-strategy` | `throttled`, or `ignore` when `enable.auto.commit=true` | Choose when offsets advance |
| `mp.messaging.incoming.<channel>.failure-strategy` | `fail` | Choose what happens on a nack |
| `mp.messaging.incoming.<channel>.concurrency` | `1` | Run several consumers of one group in parallel |
| `mp.messaging.incoming.<channel>.ordered` | unset | Keep order per `key` or `partition` while processing concurrently. Requires `@Blocking(ordered = false)` |
| `mp.messaging.incoming.<channel>.value.deserializer` | autodetected | Required for JSON Schema and for `Message<ConsumerRecords<K, V>>` |
| `mp.messaging.outgoing.<channel>.value.serializer` | autodetected | Required for JSON Schema |
| `mp.messaging.outgoing.<channel>.acks` | `1` | Use `all` for durability. Transactional channels get `all` automatically |
| `kafka.bootstrap.servers` | `localhost:9092` | Point the application at a broker outside Dev Services |
| `quarkus.messaging.kafka.serializer-autodetection.enabled` | `true` | Turn serializer autodetection off (build time) |
| `quarkus.avro.trusted-classes` / `quarkus.avro.trusted-packages` | - | Trust non-generated Avro classes (build time) |

Any Kafka client property can be set on a channel, for example `mp.messaging.incoming.orders.max.poll.records=500`. Quarkus sets `reconnect.backoff.max.ms` to `10000` when the connector does not set it.

## Incoming attributes

| Attribute | Default | Use when |
|-----------|---------|----------|
| `pattern` | `false` | `topic` is a regular expression |
| `assign-seek` | - | Assign partitions statically and seek to offsets. Used by [patterns.md](./patterns.md#pattern-start-consuming-from-a-point-in-time) |
| `topics` | - | Consume several topics in one channel |
| `enable.auto.commit` | `false` | Leave offset commits to the Kafka client. Not at-least-once |
| `isolation.level` | `read_uncommitted` | Set `read_committed` to skip records from aborted transactions |
| `fail-on-deserialization-failure` | `true` | Set `false` to keep the channel running when a record cannot be deserialized. See [Deserialization failures](#deserialization-failures) |
| `consumer-rebalance-listener.name` | - | Name of an `@Identifier` bean implementing `KafkaConsumerRebalanceListener` |

## Outgoing attributes

| Attribute | Default | Use when |
|-----------|---------|----------|
| `key` | - | Fixed key for records that carry none |
| `waitForWriteCompletion` | `true` | Acknowledge the incoming message only after Kafka acknowledges the write |
| `max-inflight-messages` | `1024` | Limit writes waiting for broker acknowledgement. `0` removes the limit |

## Commit strategies

| Strategy | Commits | Guarantee | Notes |
|----------|---------|-----------|-------|
| `throttled` | Highest consecutive acked offset, every `auto.commit.interval.ms` (default `5000`) | At-least-once, also with asynchronous processing | Default when `enable.auto.commit` is not `true`. The channel is unhealthy when a record stays unacked longer than `throttled.unprocessed-record-max-age.ms` (default `60000`, `0` disables the check) |
| `latest` | Offset of the most recent acked record | At-least-once only when processing is synchronous | Older unfinished records look lost after a crash |
| `ignore` | Nothing. The Kafka client commits if `enable.auto.commit=true` | Not at-least-once when auto commit is on | Default when `enable.auto.commit=true`. Used with transactions |
| `checkpoint` | Nothing to the broker. State goes to a state store | At-least-once from the last checkpoint | Experimental, see below |

## Failure strategies

`failure-strategy` applies when a record is nacked, which includes a consumer method that throws.

| Strategy | Effect |
|----------|--------|
| `fail` (default) | Fails the channel. The failed record's offset is not committed and no further records are processed |
| `ignore` | Logs the failure and continues. The offset is committed |
| `dead-letter-queue` | Writes the record to a dead letter topic and continues. The offset is committed |
| `delayed-retry-topic` | Moves the record to retry topics with increasing delay |

### Dead letter queue

`dead-letter-queue.topic` defaults to `dead-letter-topic-<channel>`. The key and value serializers default to the serializers that match the deserializers.

```properties
mp.messaging.incoming.orders.failure-strategy=dead-letter-queue
mp.messaging.incoming.orders.dead-letter-queue.topic=orders-dlq
```

The dead letter record carries these headers:

| Header | Value |
|--------|-------|
| `dead-letter-reason` | Message of the exception |
| `dead-letter-exception-class-name` | Class of the exception |
| `dead-letter-cause` | Message of the exception's cause, when there is a cause |
| `dead-letter-cause-class-name` | Class of the exception's cause, when there is a cause |
| `dead-letter-topic`, `dead-letter-partition`, `dead-letter-offset` | Origin of the failed record |

### Delayed retry topics

| Attribute | Default |
|-----------|---------|
| `delayed-retry-topic.topics` | `<channel>_retry_10000`, `<channel>_retry_20000`, `<channel>_retry_50000` |
| `delayed-retry-topic.max-retries` | `3`. A larger value reuses the last retry topic |
| `delayed-retry-topic.timeout` | `120000` (milliseconds) |

Retries are consumed 10, 20, and 50 seconds after the failed attempt. After the last retry the record goes to `dead-letter-queue.topic`. If that attribute is not set, the record is acknowledged and dropped, and the connector logs it.

### Deserialization failures

By default a record that cannot be deserialized stops the channel, whatever the `failure-strategy` is. Liveness and readiness go down, and the record is read again after a restart. To send such records to the dead letter topic and continue, set both attributes:

```properties
mp.messaging.incoming.orders.failure-strategy=dead-letter-queue
mp.messaging.incoming.orders.fail-on-deserialization-failure=false
```

With another failure strategy, `fail-on-deserialization-failure=false` passes `null` to the consumer. For custom handling, set `value-deserialization-failure-handler` (or `key-deserialization-failure-handler`) to the name of an `@Identifier` bean implementing `DeserializationFailureHandler<T>`.

## Serializers

- A serializer set in configuration is never replaced by autodetection.
- Jackson and JSON-B serializers write a `null` value as the text `null`. Set `json.serialize.null-as-null=true` on the channel to write a real `null`, which compacted topics use as a tombstone.

## Transactions and pooled producers

`KafkaTransactions` channels get `acks=all`, `enable.idempotence=true`, and `transactional.id=${quarkus.application.name}-<channel>`. Override the id per channel:

```properties
mp.messaging.outgoing.ledger-out.transactional.id=ledger-billing-1
```

The pooled producer runs several transactions on one channel at once:

```properties
mp.messaging.outgoing.prices-out.pooled-producer.enabled=true
mp.messaging.outgoing.prices-out.pooled-producer.max-pool-size=20
```

`pooled-producer.enabled` is `false` by default. `pooled-producer.max-pool-size` is `10` by default. Exhausting the pool throws an exception, so keep concurrency at or below the pool size.

## Checkpointing

Experimental. The `checkpoint` commit strategy stores processing state in a state store, together with the offset, instead of committing offsets to the broker.

```properties
mp.messaging.incoming.prices.group.id=prices-checkpoint
mp.messaging.incoming.prices.commit-strategy=checkpoint
mp.messaging.incoming.prices.checkpoint.state-store=quarkus-redis
mp.messaging.incoming.prices.checkpoint.state-type=org.acme.MeanCheckpointConsumer.AveragePrice
```

- `checkpoint.state-store` selects a built-in store: `quarkus-redis` (needs the extension `quarkus-redis-client`), `quarkus-hibernate-reactive`, or `quarkus-hibernate-orm`. It also accepts the `@Identifier` of a `CheckpointStateStore.Factory` bean.
- `checkpoint.unsynced-state-max-age.ms` (default `10000`) makes the channel unhealthy when unpersisted state is older. `0` disables the check.

## Share groups

Share groups need Kafka 4.2 or newer and are early access. Set `share-group=true`. `share-group.failure-acknowledgement-type` defaults to `release`, which redelivers to another consumer. `share-group.unprocessed-record-max-age.ms` (default `60000`) bounds how long a record may stay in processing before the health check fails.

## Schema registries

Apicurio Registry, set on the connector for all channels. Set the URL in the production profile:

```properties
%prod.mp.messaging.connector.smallrye-kafka.apicurio.registry.url=http://registry.internal:8080/apis/registry/v3
mp.messaging.outgoing.movies.apicurio.registry.auto-register=true
```

- `apicurio.registry.auto-register` registers the schema on first use.
- `apicurio.registry.artifact.schema.location` names the JSON Schema file on the classpath.
- `apicurio.registry.id-handler` selects the schema id width. It needs the full class name, for example `io.apicurio.registry.serde.OptimisticFallbackIdHandler`. `Default4ByteIdHandler` is the 4-byte Apicurio 3 format. `Legacy8ByteIdHandler` reads and writes 8-byte ids (Apicurio 2). `OptimisticFallbackIdHandler` writes 4-byte ids and reads both. Use it only while migrating.

Confluent Schema Registry:

```properties
%prod.mp.messaging.connector.smallrye-kafka.schema.registry.url=http://schema-registry.internal:8081
mp.messaging.outgoing.movies.auto.register.schemas=true
```

`auto.register.schemas` defaults to `true`.

Avro class trust (build time). Avro 1.12.2 and newer reject non-generated classes during deserialization:

```properties
quarkus.avro.trusted-classes=org.acme.model.Movie$Rating
quarkus.avro.trusted-packages=org.acme.dto
```

`trusted-classes` matches the exact binary name, so nested classes need `$`.

## Security

Set connection properties on the connector to apply them to every Kafka channel. Keep them in the production profile, because the Dev Services broker accepts plain connections only. Read secrets from the environment:

```properties
%prod.mp.messaging.connector.smallrye-kafka.security.protocol=SASL_SSL
%prod.mp.messaging.connector.smallrye-kafka.sasl.mechanism=PLAIN
%prod.mp.messaging.connector.smallrye-kafka.sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required username="${KAFKA_USER}" password="${KAFKA_PASSWORD}";
```

OAuth bearer tokens need `io.strimzi:kafka-oauth-client` and `io.strimzi:kafka-oauth-common` (both managed by the BOM):

```properties
%prod.mp.messaging.connector.smallrye-kafka.security.protocol=SASL_SSL
%prod.mp.messaging.connector.smallrye-kafka.sasl.mechanism=OAUTHBEARER
%prod.mp.messaging.connector.smallrye-kafka.sasl.jaas.config=org.apache.kafka.common.security.oauthbearer.OAuthBearerLoginModule required \
  oauth.client.id="${KAFKA_OAUTH_CLIENT_ID}" \
  oauth.client.secret="${KAFKA_OAUTH_CLIENT_SECRET}" \
  oauth.token.endpoint.uri="https://sso.example.com/realms/kafka/protocol/openid-connect/token";
%prod.mp.messaging.connector.smallrye-kafka.sasl.login.callback.handler.class=io.strimzi.kafka.oauth.client.JaasClientOauthLoginCallbackHandler
quarkus.ssl.native=true
```

`quarkus.ssl.native=true` (build time) is required for the callback handler in native mode.

Named TLS configuration from the TLS registry:

```properties
%prod.quarkus.tls.kafka-tls.trust-store.pem.certs=certs/kafka-ca.crt
%prod.kafka.tls-configuration-name=kafka-tls
%prod.kafka.security.protocol=SSL
```

For one channel, use `mp.messaging.incoming.<channel>.tls-configuration-name`. The client needs `SSL` or `SASL_SSL` as its security protocol. See [../web-http/README.md](../web-http/README.md) for the TLS registry.

## Kafka Streams

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.kafka-streams.bootstrap-servers` | `kafka.bootstrap.servers`, else `localhost:9092` | The pipeline uses another broker than the channels |
| `quarkus.kafka-streams.application-id` | `${quarkus.application.name}` | Kafka Streams application id |
| `quarkus.kafka-streams.application-server` | - | `host:port` of this instance, needed for queries across instances |
| `quarkus.kafka-streams.topics` | - | Topics that must exist before the pipeline starts |

Readiness reports missing topics. Liveness reports the Kafka Streams state. Both appear under `/q/health`.

## See Also

- [../messaging/configuration.md](../messaging/configuration.md) - Channel attributes and failure strategies shared by all connectors
- [../observability/README.md](../observability/README.md) - Metrics and tracing for Kafka channels
- [../dev-services/README.md](../dev-services/README.md) - Dev Services and Compose-managed brokers
- [../web-http/README.md](../web-http/README.md) - TLS registry: key stores, trust stores, and reloading
