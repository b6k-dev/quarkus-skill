# Quarkus Vert.x Event Bus Configuration Reference

Use this file for the transport, clustering, and execution settings most relevant to Event Bus usage.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.vertx.cluster.clustered` | `false` | Enable Vert.x clustering so the event bus can communicate across nodes |
| `quarkus.vertx.cluster.host` | `localhost` | Bind the cluster manager to a specific host |
| `quarkus.vertx.cluster.port` | - | Pin the cluster port instead of letting the cluster manager choose |
| `quarkus.vertx.cluster.public-host` | - | Advertise a reachable public host when bind and advertised addresses differ |
| `quarkus.vertx.cluster.public-port` | - | Advertise a reachable public port |
| `quarkus.vertx.cluster.ping-interval` | `20S` | Tune cluster heartbeat traffic |
| `quarkus.vertx.cluster.ping-reply-interval` | `20S` | Tune heartbeat response timing |
| `quarkus.vertx.eventbus.connect-timeout` | `60S` | Adjust how long remote event-bus connections may take |
| `quarkus.vertx.eventbus.reconnect-attempts` | `0` | Retry remote event-bus reconnection instead of failing immediately |
| `quarkus.vertx.eventbus.reconnect-interval` | `1S` | Control retry interval for reconnect attempts |
| `quarkus.vertx.eventbus.ssl` | `false` | Enable SSL for clustered event-bus transport |
| `quarkus.vertx.eventbus.client-auth` | `NONE` | Client certificates on clustered transport: `NONE`, `REQUEST` (asks, does not require), or `REQUIRED` |
| `quarkus.vertx.eventbus.trust-all` | `false` | Test clusters only: trusts every peer certificate |
| `quarkus.vertx.event-loops-pool-size` | - | Tune event-loop parallelism; unset means one per processor, and at least 2 |
| `quarkus.vertx.max-event-loop-execute-time` | `2S` | Detect handlers that block the event loop too long |
| `quarkus.vertx.warning-exception-time` | `2S` | Control when blocked-event-loop warnings appear |

## Cluster enablement

Clustering needs a Vert.x cluster manager on the classpath. Without one, startup fails with `No ClusterManagerFactory instances found on classpath`. The Quarkus BOM manages the versions of `vertx-infinispan`, `vertx-hazelcast`, `vertx-ignite`, and `vertx-zookeeper`:

```xml
<dependency>
    <groupId>io.vertx</groupId>
    <artifactId>vertx-infinispan</artifactId>
</dependency>
```

```properties
%prod.quarkus.vertx.cluster.clustered=true
%prod.quarkus.vertx.cluster.host=0.0.0.0
%prod.quarkus.vertx.cluster.public-host=app-1.internal
%prod.quarkus.vertx.cluster.port=15701
```

- `host` and `port` are the address this node listens on. `public-host` is the address that other nodes use, if it differs.
- How nodes find each other is configured in the cluster manager, not in Quarkus.
- Only consumers with `@ConsumeEvent(local = false)` receive messages from other nodes.
- Clustering does not turn the event bus into a durable broker.

## Reconnect behavior

```properties
quarkus.vertx.eventbus.reconnect-attempts=10
quarkus.vertx.eventbus.reconnect-interval=2S
quarkus.vertx.eventbus.connect-timeout=10S
```

Use reconnect settings only for clustered transport issues. They do not add message durability.

## SSL families

Each family has its own key and trust properties. The example uses JKS:

- PEM: `quarkus.vertx.eventbus.key-certificate-pem.*`, `quarkus.vertx.eventbus.trust-certificate-pem.*`
- JKS: `quarkus.vertx.eventbus.key-certificate-jks.*`, `quarkus.vertx.eventbus.trust-certificate-jks.*`
- PFX: `quarkus.vertx.eventbus.key-certificate-pfx.*`, `quarkus.vertx.eventbus.trust-certificate-pfx.*`

Example with JKS:

```properties
quarkus.vertx.eventbus.ssl=true
quarkus.vertx.eventbus.client-auth=REQUIRED
quarkus.vertx.eventbus.key-certificate-jks.path=eventbus-keystore.jks
quarkus.vertx.eventbus.key-certificate-jks.password=${EVENTBUS_KEYSTORE_PASSWORD}
quarkus.vertx.eventbus.trust-certificate-jks.path=eventbus-truststore.jks
quarkus.vertx.eventbus.trust-certificate-jks.password=${EVENTBUS_TRUSTSTORE_PASSWORD}
```

`client-auth=REQUIRED` requires client certificates. `REQUEST` asks for them without requiring them. The default `NONE` asks for none.

## Event-loop safety signals

```properties
quarkus.vertx.max-event-loop-execute-time=500ms
quarkus.vertx.warning-exception-time=500ms
```

Use these warnings to catch handlers that should move to `@Blocking` or other worker execution.

## See Also

- [api.md](./api.md) - Consumer execution rules behind the event-loop warnings
- [../web-rest/README.md](../web-rest/README.md) - Endpoints that call into the event bus
