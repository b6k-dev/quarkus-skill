# Quarkus WebSockets Configuration Reference

Use this file for the `quarkus.websockets-next.*` keys that control message limits, handshake behavior, failure handling, subprotocols, and client TLS. Ports, TLS server settings, and the global connection cap belong to `web-http`.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.websockets-next.server.max-message-size` | `262144` | Lower it to bound the memory of one incoming message. A larger message closes the connection (bytes) |
| `quarkus.websockets-next.server.max-pending-messages` | `256` | Lower it to cap messages in flight per connection. `0` or a negative value disables back-pressure |
| `quarkus.websockets-next.server.unhandled-failure-strategy` | `log-and-close` | Keep connections open after an unhandled callback failure (`log`), or close without logging (`close`), or ignore (`noop`) |
| `quarkus.websockets-next.server.activate-request-context` | `auto` | Activate the request context for every callback with `always` (build time) |
| `quarkus.websockets-next.server.activate-session-context` | `auto` | Activate the session context for every callback with `always` (build time) |
| `quarkus.websockets-next.server.supported-subprotocols` | - | Negotiate subprotocols, for example to carry a token for browser clients |
| `quarkus.websockets-next.server.propagate-subprotocol-headers` | `false` | Copy headers sent in the Quarkus HTTP upgrade subprotocol into the handshake (build time) |
| `quarkus.websockets-next.server.security.auth-failure-redirect-url` | - | Redirect a rejected handshake to a URL instead of returning 401 or 403 |
| `quarkus.websockets-next.server.auto-ping-interval` | - | Send a server ping to every client on this interval |
| `quarkus.websockets-next.server.traffic-logging.enabled` | `false` | Log sent and received messages at DEBUG for `io.quarkus.websockets.next.traffic` |
| `quarkus.websockets-next.server.traces.enabled` | `true` | Disable WebSocket traces when the OpenTelemetry extension is present |
| `quarkus.websockets-next.server.metrics.enabled` | `false` | Collect message, error, and byte metrics when the Micrometer extension is present |
| `quarkus.websockets-next.client.max-message-size` | `262144` | Lower the memory limit of one message received by a client |
| `quarkus.websockets-next.client.max-pending-messages` | `256` | Cap in-flight messages per client connection |
| `quarkus.websockets-next.client.unhandled-failure-strategy` | `log` | Close the client connection on an unhandled failure (`log-and-close`) |
| `quarkus.websockets-next.client.tls-configuration-name` | - | Use a named TLS configuration for `wss://` connections |
| `quarkus.websockets-next.client.offer-per-message-compression` | `false` | Offer per-message compression (RFC 7692) on client handshakes |
| `quarkus.http.limits.max-connections` | - | Cap all HTTP and WebSocket connections. Unset means unbounded (see `web-http`) |
| `quarkus.http.auth.proactive` | `true` | Must be `false` with `@BearerTokenAuthentication` on an endpoint. The build fails with `true` (build time) |

## Message limits

```properties
quarkus.websockets-next.server.max-message-size=65536
quarkus.websockets-next.server.max-pending-messages=32
```

Worst-case buffered memory per connection is roughly `max-pending-messages` times `max-message-size`. Multiply by the connection cap to size the process. A message over `max-message-size` closes the connection with code 1011 (see [gotchas.md](./gotchas.md#message-and-close-codes)).

## Connection cap

```properties
quarkus.http.limits.max-connections=1000
# Optional: close idle sockets so they stop counting against the cap
# quarkus.http.idle-timeout=2M
```

The cap applies to all HTTP and WebSocket connections together, so size it for both. The property belongs to the `web-http` module; it is shown here because it is the built-in limit for WebSocket memory use.

## Handshake authentication

```properties
quarkus.http.auth.proactive=false
```

Required with `@BearerTokenAuthentication` on the endpoint class. With the default `true`, the build fails with "can only be used when proactive authentication is disabled". `@Authenticated` on the class works with the default setting.

## Origin check

Without the CORS filter, the handshake accepts any `Origin` header. Enable the CORS filter to reject foreign origins. The CORS keys belong to `web-http`:

```properties
quarkus.http.cors.enabled=true
quarkus.http.cors.origins=https://app.example.com
```

A handshake from another origin fails with HTTP 403. For a rule per endpoint, use an `HttpUpgradeCheck` (see [api.md](./api.md#http-upgrade-check)).

## Rejected handshakes

```properties
quarkus.websockets-next.server.security.auth-failure-redirect-url=/login
```

The redirect applies when an HTTP upgrade is rejected by an authorization failure. Write an `HttpUpgradeCheck` for any other handshake rule.

## Browser clients with a token in a subprotocol

```properties
quarkus.websockets-next.server.supported-subprotocols=bearer-token-carrier
quarkus.websockets-next.server.propagate-subprotocol-headers=true
```

These two keys enable one mechanism: the browser offers the subprotocol `bearer-token-carrier` plus the Quarkus HTTP upgrade subprotocol, which carries the header name and value. The server copies the header into the handshake. Browsers do not apply the same-origin policy to the handshake. Enable this only with TLS (`wss://`), an origin check (`HttpUpgradeCheck`), and a short-lived token or ticket.

## Client TLS

```properties
quarkus.tls.my-ws-client.trust-store.p12.path=server-truststore.p12
quarkus.tls.my-ws-client.trust-store.p12.password=${TRUSTSTORE_PASSWORD}
quarkus.websockets-next.client.tls-configuration-name=my-ws-client
```

The client does not use the default TLS configuration, so a named configuration is required. The connector also accepts `tlsConfigurationName("my-ws-client")`, which overrides this key. TLS configuration keys are described in the `web-http` module.

## Failure handling

```properties
quarkus.websockets-next.server.unhandled-failure-strategy=log
```

With `log`, a failure that no `@OnError` handles is logged and the connection stays open. Use `log` only when a failed message must not end the session.

## Ping

```properties
quarkus.websockets-next.server.auto-ping-interval=30S
```

Pings can keep idle connections alive through proxies. The client has its own key, `quarkus.websockets-next.client.auto-ping-interval`.

## Diagnostics

```properties
quarkus.websockets-next.server.traffic-logging.enabled=true
quarkus.websockets-next.server.traffic-logging.text-payload-limit=50
quarkus.log.category."io.quarkus.websockets.next.traffic".level=DEBUG
```

Text payloads are truncated to `text-payload-limit` characters (default `100`). The messages are logged only when the `io.quarkus.websockets.next.traffic` logger is at DEBUG.

```properties
quarkus.websockets-next.server.traces.enabled=false
```

```properties
quarkus.websockets-next.server.metrics.enabled=true
```

Traces require the OpenTelemetry extension. Metrics require the Micrometer extension. Telemetry is not collected for `BasicWebSocketConnector`.

## See Also

- [api.md](./api.md) - Callbacks, upgrade checks, and connection API that these keys control
- [gotchas.md](./gotchas.md) - Symptoms when a limit or failure strategy is hit
- [../web-http/README.md](../web-http/README.md) - Server-wide connection cap, idle timeout, TLS registry, and proxies
