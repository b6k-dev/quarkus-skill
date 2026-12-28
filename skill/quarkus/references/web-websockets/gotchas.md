# Quarkus WebSockets Gotchas

Common WebSocket pitfalls, symptoms, and fixes.

## Handshake and upgrade

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Client fails with `UpgradeRejectedException: WebSocket upgrade failure: 401` | The endpoint class has a security annotation such as `@Authenticated`, and the handshake carries no identity | Send the credentials on the handshake, or remove the class-level annotation and secure callbacks instead |
| Client fails with `WebSocket upgrade failure: 403` | An `HttpUpgradeCheck` returned `rejectUpgrade(403)` | Check the rule in `perform`, for example the `Origin` header |
| An `HttpUpgradeCheck` never runs for one endpoint | `appliesTo` compares against the simple class name. The default endpoint id is the binary class name (`com.acme.ChatWebSocket`, or `Outer$Inner`) | Set `endpointId` on `@WebSocket` and compare against that value |
| Build fails with "can only be used when proactive authentication is disabled" | `@BearerTokenAuthentication` on an endpoint with the default `quarkus.http.auth.proactive=true` | Set `quarkus.http.auth.proactive=false` (see [configuration.md](./configuration.md#handshake-authentication)) |
| A page on another site opens the socket | Without the CORS filter, the handshake accepts any `Origin` | Enable `quarkus.http.cors.enabled` with `origins`, or add an `HttpUpgradeCheck` (see [configuration.md](./configuration.md#origin-check)) |
| Browser cannot send a bearer token | The JavaScript WebSocket API cannot set custom headers | Use the subprotocol carrier from [configuration.md](./configuration.md#browser-clients-with-a-token-in-a-subprotocol), with TLS and an origin check |

## Security failures

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Anonymous client connects, then the connection closes with code `1008` | A callback has `@RolesAllowed`. Callback checks run per message, and the handshake is not secured | Put `@Authenticated` on the endpoint class to secure the handshake |
| The `@OnError` method for `ForbiddenException` does not run for an anonymous client | The handler is skipped for the anonymous call, and the connection closes with `1008` | Secure the handshake with a class-level annotation, or add a separate `@OnError` for the anonymous case |
| Role-denied calls close the connection with code `1008` | No `@OnError` matches `ForbiddenException` | Add `@OnError String denied(ForbiddenException e)` to the endpoint |

## Message and close codes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Client receives close code `1011` after a callback throws | No `@OnError` matches. The default `unhandled-failure-strategy` is `log-and-close`, which sends `1011` on the server | Add an `@OnError` for the exception, or use `log` only when the session may continue |
| Close code `1011` with "Cannot process text frame of size N ... max message size of M" | The message is larger than `max-message-size`. The oversize path uses the unhandled failure strategy, so the code is `1011`, not `1009` | Raise `max-message-size` if memory allows, or limit the size on the client |
| Close reason has no text in production | The close reason carries the failure message only in dev and test mode | Send the error to the client from an `@OnError` if the client needs it |
| No more items after a returned `Multi` fails, and `ERROR` "Unable to send text message from Multi" in the log | A failed `Multi` stops sending items. The connection stays open | Recover inside the `Multi` with `onFailure().recoverWithItem(...)`, or add an `@OnError` that returns a reply |
| Messages from one client are handled one at a time | Inbound processing is `SERIAL` by default, so callbacks for one connection run in order | Use `@WebSocket(inboundProcessingMode = InboundProcessingMode.CONCURRENT)` only when ordering does not matter |

## Broadcast and connections

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Broadcast also reaches the sender | `broadcast()` has no sender exclusion | Add `.filter(c -> !c.id().equals(connection.id()))` |
| Broadcast does not reach clients of another endpoint | `broadcast()` covers only connections of the same endpoint class | Iterate `OpenConnections.findByEndpointId(...)` (see [api.md](./api.md#endpoint-id)) |
| Some clients miss a pushed message, and the log shows `WebSocket is closed` or `Broken pipe` | A loop over `OpenConnections` stopped at a client that had just disconnected | Handle the failure for each connection (see [patterns.md](./patterns.md#pattern-push-server-events-to-connected-clients)) |
| `findByEndpointId("ChatWebSocket")` returns nothing | The default endpoint id is the binary class name | Use `endpointId = "chat"` on the endpoint and query that id |
| `sendText(...)` sends nothing | `sendText` returns a lazy `Uni` | Return it from the callback, or subscribe to it |
| `WebSocketConnection` is not available in a service | The connection exists only during an endpoint callback | Pass the connection or its `id()` into the service from the callback |
| More connections than the custom limit are accepted | An `HttpUpgradeCheck` that counts `OpenConnections` runs before the connection is registered, so concurrent handshakes all pass | Count in an `AtomicInteger` incremented in the check and decremented in `@OnClose`, or use `quarkus.http.limits.max-connections` |

## Threads

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Event-loop blocked warnings | A callback returning `Uni` or `Multi` (non-blocking) calls blocking code | Return a plain type or `void` (worker), or add `@Blocking` |
| `IllegalStateException: The current thread cannot be blocked` from `sendTextAndAwait` | The callback runs on the event loop, and the blocking send must run on an executor thread | Use `sendText` and return its `Uni`, or make the callback blocking |

## Client connections

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Second connection from a reused connector fails or misbehaves | Connectors are not thread-safe and must not be reused | Call `Instance.get()` for each connection |
| `pathParam` throws `IllegalArgumentException` | The name is not a placeholder in the client `path` | Match the name to the `{placeholder}` in the path |
| Client connects without the expected trust store | The client does not fall back to the default TLS configuration | Name a TLS configuration and set `quarkus.websockets-next.client.tls-configuration-name` or `tlsConfigurationName` |

## See Also

- [configuration.md](./configuration.md) - Limit, failure strategy, and subprotocol keys referenced above
- [../security-core/README.md](../security-core/README.md) - Identity, roles, and permissions behind the security rows
