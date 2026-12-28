# Quarkus Messaging Configuration Reference

Use this file for Reactive Messaging channel attributes, broker connection settings, failure strategies, Dev Services, and TLS.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `mp.messaging.incoming.<channel>.connector` | auto-attached if one connector is on the classpath (`quarkus.messaging.auto-connector-attachment`) | Bind a channel to a connector when several are present |
| `mp.messaging.outgoing.<channel>.connector` | auto-attached if one connector is on the classpath | Bind an outgoing channel to a connector |
| `mp.messaging.incoming.<channel>.<connector-attr>` | connector-specific | Broker destination and options, for example `address`, `topic`, `queue.name` |
| `mp.messaging.outgoing.<channel>.<connector-attr>` | connector-specific | Broker destination and options, for example `address`, `topic`, `exchange.name` |
| `mp.messaging.connector.<connector>.<attr>` | connector-specific | Defaults for all channels of one connector, for example `tls-configuration-name` |
| `mp.messaging.incoming.<channel>.enabled` | `true` | Disable a channel for a profile or build slice |
| `mp.messaging.incoming.<channel>.concurrency` | `1` | Create parallel copies of an incoming channel. Set the destination too (see [Concurrency](#concurrency)) |
| `mp.messaging.incoming.<channel>.pausable` | `false` | Allow pause and resume through `ChannelRegistry` |
| `mp.messaging.incoming.<channel>.pausable.initially-paused` | `false` | Start a pausable channel paused. The shorter key `initially-paused` is also read |
| `mp.messaging.incoming.<channel>.failure-strategy` | connector-specific | Choose what happens when a message is nacked. See [Failure strategies](#failure-strategies) |
| `mp.messaging.<direction>.<channel>.tracing-enabled` | `true` (AMQP, Pulsar; RabbitMQ uses `tracing.enabled`) | Turn OpenTelemetry propagation off for one channel |
| `mp.messaging.<direction>.<channel>.tls-configuration-name` | - | Use a named TLS configuration from the Quarkus TLS registry for one channel |
| `mp.messaging.connector.<connector>.tls-configuration-name` | - | Use the same TLS configuration for all channels of a connector |
| `quarkus.messaging.auto-connector-attachment` | `true` | Attach channels without an upstream or downstream to the only connector (build time) |
| `quarkus.messaging.connector-context-propagation` | - | Propagate selected context types such as `CDI` through connectors (runtime) |
| `quarkus.messaging.request-scoped.enabled` | `false` | Activate the request context for each message from a connector (build time) |
| `quarkus.messaging.health.enabled` | `true` | Disable all messaging health checks (build time) |
| `quarkus.messaging.health.<channel>.enabled` | `true` | Disable health checks for one channel |
| `quarkus.messaging.health.<channel>.liveness.enabled` | `true` | Disable one health check type (`liveness`, `readiness`, or `startup`) for one channel |
| `smallrye.messaging.observation.enabled` | `false` | Publish per-channel Micrometer meters for message count, duration, acks, and failures. Needs `quarkus-micrometer` |
| `quarkus.messaging.metrics.enabled` | `false` | Publish the `mp.messaging.*` Micrometer meters when a metrics extension such as `quarkus-micrometer` is present (build time) |

Channel names that contain dots must be quoted in the key, for example `mp.messaging.incoming."orders.v1".topic=orders`.

## Broker connection settings

Set the connection only for the profile that needs it, for example `%prod`. A connection value without a profile also switches off Dev Services in dev mode and tests. Read credentials from the environment.

### AMQP 1.0

```properties
%prod.amqp-host=amqp.example.com
%prod.amqp-username=${AMQP_USERNAME}
%prod.amqp-password=${AMQP_PASSWORD}

mp.messaging.incoming.prices.connector=smallrye-amqp
mp.messaging.incoming.prices.address=prices
```

### RabbitMQ (preview)

```properties
%prod.rabbitmq-host=rabbitmq.example.com
%prod.rabbitmq-username=${RABBITMQ_USERNAME}
%prod.rabbitmq-password=${RABBITMQ_PASSWORD}

mp.messaging.incoming.prices.connector=smallrye-rabbitmq
mp.messaging.incoming.prices.queue.name=prices

mp.messaging.outgoing.orders.connector=smallrye-rabbitmq
mp.messaging.outgoing.orders.exchange.name=orders
```

`queue.name` defaults to the channel name on incoming channels. To use an existing queue or exchange, set `queue.declare=false` or `exchange.declare=false`.

### Apache Pulsar

```properties
%prod.pulsar.client.serviceUrl=pulsar://pulsar.example.com:6650

mp.messaging.incoming.prices.connector=smallrye-pulsar
mp.messaging.incoming.prices.topic=prices
mp.messaging.incoming.prices.subscriptionInitialPosition=Earliest
```

Pulsar client settings use the `pulsar.client.` prefix globally, and the channel attribute name per channel (`mp.messaging.incoming.prices.serviceUrl`).

### MQTT (preview)

```properties
%prod.mp.messaging.incoming.prices.host=mqtt.example.com
%prod.mp.messaging.incoming.prices.ssl=true
%prod.mp.messaging.incoming.prices.ssl.hostname-verification-algorithm=HTTPS
%prod.mp.messaging.incoming.prices.username=${MQTT_USERNAME}
%prod.mp.messaging.incoming.prices.password=${MQTT_PASSWORD}

mp.messaging.incoming.prices.connector=smallrye-mqtt
```

Set `host` on the channel (see [Dev Services](#dev-services)). The topic is the channel name unless `topic` is set. The port is `8883` with `ssl=true` and `1883` without. `HTTPS` checks the server certificate against `host`. The default, `NONE`, accepts any certificate that the trust store signs, for any host name.

- `qos` (default `0`) is the QoS used for the subscription and for outgoing messages. Incoming subscriptions accept `0` and `1`. Outgoing channels also accept `2`. With a persistent session, the broker queues messages published while the application is offline only for a `qos=1` subscription.
- Persistent session: `auto-clean-session` defaults to `true`, which starts a new session on each connection. Set `auto-clean-session=false` and a fixed `client-id`. Without `client-id`, the client generates a random ID on each connection. The broker keeps the subscription, and the client does not subscribe again when the broker reports the session, so a changed `qos` needs a new `client-id`.
- `max-message-size` (default `8092` bytes): a packet above this size closes the connection. At `qos=0` the message is dropped. At `qos=1` with a persistent session, the broker sends the same message again after each reconnect, so the channel never gets past it. Raise the limit above the largest message.

## Failure strategies

| Connector | Default | Accepted values |
|-----------|---------|-----------------|
| `smallrye-amqp` | `fail` | `fail`, `accept`, `release`, `reject`, `modified-failed`, `modified-failed-undeliverable-here` |
| `smallrye-rabbitmq` | `reject` | `fail`, `accept`, `reject`, `requeue`, or the name of a CDI bean that handles the failure |
| `smallrye-pulsar` | `nack` | `nack`, `fail`, `ignore`, `continue`, `reconsume-later` |
| `smallrye-mqtt` | `fail` | `fail` (the channel stops), `ignore` (the message is logged and dropped) |

Pulsar `nack` asks the broker to redeliver. Pulsar `reconsume-later` redelivers the message after `reconsumeLater.delay` seconds (default `3`).

## Pulsar redelivery and dead letters

```properties
mp.messaging.incoming.data.failure-strategy=reconsume-later
mp.messaging.incoming.data.reconsumeLater.delay=10
mp.messaging.incoming.data.retryEnable=true
```

```properties
mp.messaging.incoming.data.failure-strategy=nack
mp.messaging.incoming.data.deadLetterPolicy.maxRedeliverCount=2
mp.messaging.incoming.data.deadLetterPolicy.deadLetterTopic=my-dead-letter-topic
mp.messaging.incoming.data.subscriptionType=Shared
```

## Channel disablement by profile

```properties
%test.mp.messaging.incoming.orders.enabled=false
```

The application starts without the channel, and methods with `@Incoming("orders")` receive nothing. The WARN `SRMSG00207` about components that are not connected is expected.

An outgoing channel with an `Emitter` cannot be disabled this way: the start fails with `SRMSG00019`. Switch it to the in-memory connector for that profile (see [patterns.md](./patterns.md#pattern-test-without-a-broker-using-inmemoryconnector)).

To leave the consumer out of the build instead, annotate its bean:

```java
import io.quarkus.arc.profile.IfBuildProfile;
import io.quarkus.logging.Log;
import jakarta.enterprise.context.ApplicationScoped;
import org.eclipse.microprofile.reactive.messaging.Incoming;

@ApplicationScoped
@IfBuildProfile("prod")
class OrderIngestion {
    @Incoming("orders")
    void consume(String payload) {
        Log.infof("order: %s", payload);
    }
}
```

Then give the properties of the channel the same profile, for example `%prod.mp.messaging.incoming.orders.address`, and do not set `enabled=false`. A channel that has properties but no consumer gets no connector automatically, and the start fails with `SRMSG00071`.

## Concurrency

```properties
mp.messaging.incoming.orders.concurrency=4
mp.messaging.incoming.orders.address=orders
```

Creates four copies of the channel that feed the same method. Without a destination, each copy reads `orders$1` to `orders$4`. Set `address` (AMQP), `topic` (Pulsar), or `queue.name` (RabbitMQ). Useful with partitioned brokers, where copies consume different partitions.

## Dev Services

Dev Services start a broker in dev mode and during tests. Disable them per broker:

```properties
quarkus.amqp.devservices.enabled=false
quarkus.rabbitmq.devservices.enabled=false
quarkus.pulsar.devservices.enabled=false
quarkus.mqtt.devservices.enabled=false
```

Dev Services are disabled automatically when the connection is configured:

- AMQP: `amqp-host` or `amqp-port` is set, or all AMQP channels set `host` or `port`.
- RabbitMQ: `rabbitmq-host` or `rabbitmq-port` is set.
- Pulsar: `pulsar.client.serviceUrl` is set, or all Pulsar channels set `serviceUrl`.
- MQTT: `host` or `port` is set on every MQTT channel. A connector-level `mp.messaging.connector.smallrye-mqtt.host` does not count.

Other useful keys:

- `quarkus.pulsar.devservices.broker-config.<name>=<value>` sets broker options. For example, transactions need `transaction-coordinator-enabled=true` and `system-topic-enabled=true`.
- `quarkus.amqp.devservices.image-name` must point to an ActiveMQ Artemis image. `quarkus.pulsar.devservices.image-name` must point to an Apache Pulsar image.
- `quarkus.<broker>.devservices.shared=false` stops sharing one broker between dev-mode applications. For Pulsar, sharing is on in dev mode and off in tests.

## TLS

Connectors that support the Quarkus TLS registry: Pulsar (mTLS only), RabbitMQ, AMQP 1.0, and MQTT. Set TLS in the production profile, because the Dev Services brokers do not use it:

```properties
%prod.quarkus.tls.messaging.trust-store.p12.path=truststore.p12
%prod.quarkus.tls.messaging.trust-store.p12.password=${TRUSTSTORE_PASSWORD}

%prod.mp.messaging.incoming.orders.tls-configuration-name=messaging
```

Pulsar mTLS also needs the client key store:

```properties
%prod.quarkus.tls.messaging.key-store.p12.path=client-keystore.p12
%prod.quarkus.tls.messaging.key-store.p12.password=${KEYSTORE_PASSWORD}
```

Other trust-store and key-store formats (`jks`, `pem`) are under `trust-store.<format>` and `key-store.<format>`. Also see [../web-http/README.md](../web-http/README.md) for the TLS registry.

MQTT takes TLS from `tls-configuration-name` alone, which sets `ssl=true`. It keeps the channel's `port`, so set `port=8883` too. A TLS configuration that does not set `hostname-verification-algorithm` leaves MQTT's default `NONE` in place. Set it to `HTTPS` in the TLS configuration, which overrides the channel setting:

```properties
%prod.quarkus.tls.messaging.hostname-verification-algorithm=HTTPS
%prod.mp.messaging.incoming.prices.tls-configuration-name=messaging
%prod.mp.messaging.incoming.prices.port=8883
```

## See Also

- [../web-http/README.md](../web-http/README.md) - TLS registry: key stores, trust stores, and reloading
