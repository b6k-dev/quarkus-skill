# Quarkus Vert.x Event Bus Gotchas

Common Event Bus pitfalls, symptoms, and fixes.

## Delivery

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Request fails at once with `ReplyException` of type `NO_HANDLERS` | No consumer is registered for the address | Add a matching `@ConsumeEvent` consumer, or use `publish` or `send` if no reply is needed |
| Request fails with `ReplyException` of type `TIMEOUT` | The consumer did not reply within the send timeout, 30 seconds by default | Make the consumer faster, or set `DeliveryOptions.setSendTimeout` |
| Only one consumer receives a message but all were expected to | `send` uses point-to-point delivery | Use `publish` for local pub/sub fan-out |
| Caller of `request` gets `ReplyException` after a consumer threw | The consumer threw, and the reply carries the failure | Catch and handle the error inside the consumer, or check `failureCode()` on the caller side |
| Consumer error on a `publish` is never seen by the sender | `publish` has no reply, so no failure travels back | Use `request` when the sender needs the outcome, and log inside the consumer |
| Event bus used for cross-service durable events | Event bus is local or clustered transport, not a broker with replay or consumer groups | Use Reactive Messaging with Kafka, RabbitMQ, AMQP, or another broker connector |

## Execution

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Handler blocks event-loop threads | Consumer performs blocking work without `@Blocking` | Add `@Blocking`, redesign around async APIs, or move work off the bus path |
| Expecting back-pressure, replay, or stream operators | Event Bus delivers messages, not broker-managed streams | Use Reactive Messaging for stream processing and broker-backed flow control |

## Configuration

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Startup fails with `Could not expand value` for `@ConsumeEvent("${...}")` | Config property is missing and no default was provided | Add the property or include a default value in the expression |
| Startup fails with `No ClusterManagerFactory instances found on classpath` | `quarkus.vertx.cluster.clustered=true` without a cluster manager | Add one, such as `io.vertx:vertx-infinispan` (see [configuration.md](./configuration.md#cluster-enablement)) |
| A consumer never receives messages from other cluster nodes | `@ConsumeEvent` consumers are local by default | Set `local = false`, and a codec for payloads that are your own classes |
