# Quarkus Messaging Gotchas

Common Reactive Messaging pitfalls, symptoms, and fixes.

## Wiring and topology

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Deployment fails because a channel has multiple consumers | One outgoing channel feeds several `@Incoming` methods without `@Broadcast` | Add `@Broadcast` to the producing method, or split the flow explicitly |
| Deployment fails because a channel has multiple producers | Several methods write to one incoming channel without `@Merge` | Add `@Merge` to the consuming method, or redesign the topology |
| Calling an `@Incoming` method from your code does not give the expected result | The framework invokes `@Incoming` methods. Calls from user code bypass the channel | Publish through an emitter, a broker, or an in-memory channel and let Quarkus invoke the method |
| Copies of a channel with `concurrency` receive no messages | Each copy reads a destination named after the channel with `$N` appended (`orders$1`), not `orders` | Set `address` (AMQP), `topic` (Pulsar), or `queue.name` (RabbitMQ) on the channel. See [configuration.md](./configuration.md#concurrency) |
| Startup fails with `SRMSG00071: ... the connector attribute must be set for channel` | The channel has `mp.messaging` properties, but no active bean uses it: the bean is filtered out by profile, or the name has a typo | Give the properties the same profile as the bean, or set `connector` (see [configuration.md](./configuration.md#channel-disablement-by-profile)) |
| Startup fails with `SRMSG00019: Unable to connect an emitter with the channel` | The channel of the `Emitter` is disabled with `enabled=false`, or it has no consumer and no connector | Use the in-memory connector in that profile, or configure the channel |
| `SRMSG00034: Insufficient downstream requests to emit item` | More messages are sent than the consumer or the broker accepts, and the buffer of the emitter (128 messages) is full | Wait for the result of `send` before you send more, or raise `bufferSize` (see [api.md](./api.md#imperative-publishing-with-channel)) |
| Every send fails with `SRMSG00028: The subscription to <channel> has been cancelled` | An earlier overflow with the `FAIL` strategy ended the channel | Use another strategy, and restart the application |
| Need topics or channels created at runtime | Reactive Messaging channels are fixed at startup | Use the low-level broker client for dynamic topology |

## Execution and threading

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Consumer stalls under load | Blocking I/O runs in a handler dispatched on the event loop | Add `@Blocking` or `@RunOnVirtualThread`, or move the blocking call out of the handler |
| Blocking consumer has low throughput | `@Blocking` keeps message order by default (`ordered = true`) | Use `@Blocking(ordered = false)` when order does not matter |
| Messages are handled out of order | `@RunOnVirtualThread` runs each message on its own virtual thread and does not keep order | Use `@Blocking` (ordered by default) when order matters |
| `ContextNotActiveException` for a `@RequestScoped` bean in an `@Incoming` method | Incoming messages do not activate the request context | Set `quarkus.messaging.request-scoped.enabled=true` (build time). It works only for messages from a connector. In-memory channels also need `run-on-vertx-context=true` |
| Request or security context is missing in the consumer | Messaging disables context propagation by default | Put the data in the message, or propagate the context with `ContextualEmitter` and `@CurrentThreadContext` |

## Acknowledgement and failures

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Processing stops after one failed AMQP message | AMQP default `failure-strategy` is `fail` | Set `failure-strategy` to `reject`, `accept`, or another value that matches the broker semantics |
| The same Pulsar message is redelivered again and again | Pulsar default `failure-strategy` is `nack`, which asks the broker to redeliver | Use `reconsume-later`, or a `deadLetterPolicy` with `maxRedeliverCount` |
| AMQP or RabbitMQ outbound message is nacked | The payload is a custom class that the Quarkus JSON mapper cannot serialize | Make the class serializable by the Quarkus JSON mapper, or send a `String`, `byte[]`, or `JsonObject` |

## Connectors and brokers

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `smallrye-amqp` cannot talk to RabbitMQ | RabbitMQ speaks AMQP 0-9-1. The AMQP connector speaks AMQP 1.0 | Use `quarkus-messaging-rabbitmq`. For AMQP 1.0 on RabbitMQ, enable the AMQP 1.0 plugin, set `durable=false` on inbound channels, and set `use-anonymous-sender=false` on outbound channels |
| Dynamic outbound address does not work with RabbitMQ over AMQP 1.0 | RabbitMQ does not support anonymous senders over AMQP 1.0 | Set a fixed `address` per channel |
| No broker is started in dev mode | Connection settings such as `amqp-host` or `pulsar.client.serviceUrl` are set | Remove them for Dev Services, or keep them and run the broker yourself |
| MQTT messages published while the application is offline never arrive | `auto-clean-session` defaults to `true`, so no session is kept, and `qos` defaults to `0`, which the broker does not queue for an offline client | Set `auto-clean-session=false`, a fixed `client-id`, and `qos=1`. See [configuration.md](./configuration.md#mqtt-preview) |
| A large MQTT message never reaches the `@Incoming` method, and the connection drops (repeatedly at QoS 1) | A packet above `max-message-size` (default `8092` bytes) closes the connection. At QoS 1 with a persistent session, the broker sends the same message again after each reconnect, so later messages stay blocked. At QoS 0 the message is dropped | Raise `max-message-size` on the channel above the largest message. See [configuration.md](./configuration.md#mqtt-preview) |

## Health, metrics, and tracing

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Readiness fails during local work with no broker running | Channel health checks are on by default | Disable the checks for that channel with `quarkus.messaging.health.<channel>.enabled=false`, or use Dev Services |
| No per-channel Micrometer meters appear for messaging | Per-channel observation is off by default | Set `smallrye.messaging.observation.enabled=true` and add `quarkus-micrometer` |
| `SRMSG01009: Unable to find a pausable channel with name` when a `PausableChannel` is injected, or `ChannelRegistry.getPausable` returns `null` | The channel does not set `pausable=true` | Set `mp.messaging.incoming.<channel>.pausable=true` |

## Testing

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| In-memory tests pass but the broker behaves differently | `InMemoryConnector` skips connector metadata and real serialization | Add integration tests against a real broker through Dev Services |
| Code that needs a Vert.x context fails in an in-memory test | In-memory channels dispatch on the caller thread, not on a duplicated Vert.x context | Annotate the test method with `@RunOnVertxContext` (`quarkus-test-vertx`), or set `run-on-vertx-context=true` on the in-memory channel |
| Native tests fail with in-memory channels | `InMemoryConnector` is supported in JVM tests only | Use JVM tests for in-memory channels, and real-broker tests for native coverage |
| Test does not compile with `package org.awaitility does not exist` | Awaitility is not on the test classpath | Add `org.awaitility:awaitility` with `test` scope (see [api.md](./api.md#dependencies)) |

## See Also

- [../concurrency/README.md](../concurrency/README.md) - event loop, worker, and virtual thread execution
- [../testing/README.md](../testing/README.md) - `@QuarkusTest` and test resources
