# Quarkus WebSockets API Reference

Use this file for the runtime API of `quarkus-websockets-next`: endpoints, callbacks, connection state, broadcast, handshake and message security, codecs, and clients.

## Dependency

Add `io.quarkus:quarkus-websockets-next`. The version comes from the Quarkus BOM.

Later examples leave out imports. The WebSocket types are in `io.quarkus.websockets.next`. The security types are `io.quarkus.security.Authenticated`, `ForbiddenException`, `PermissionsAllowed`, and `PermissionChecker`, `io.quarkus.security.identity.SecurityIdentity`, and `jakarta.annotation.security.RolesAllowed`.

## Server endpoint

```java
import io.quarkus.websockets.next.OnOpen;
import io.quarkus.websockets.next.OnTextMessage;
import io.quarkus.websockets.next.WebSocket;
import io.quarkus.websockets.next.WebSocketConnection;
import jakarta.inject.Inject;

@WebSocket(path = "/chat/{username}")
public class ChatWebSocket {

    @Inject
    WebSocketConnection connection;

    @OnOpen
    String onOpen() {
        return "joined " + connection.pathParam("username");
    }

    @OnTextMessage
    String onMessage(String message) {
        return connection.pathParam("username") + ": " + message;
    }
}
```

Rules:

- The endpoint is a CDI bean with the `@Singleton` scope by default. See [Scopes](#scopes).
- At most one each of `@OnTextMessage`, `@OnBinaryMessage`, `@OnPingMessage`, `@OnPongMessage`, `@OnOpen`, and `@OnClose`. Any number of `@OnError`.
- An endpoint needs at least one `@OnOpen`, `@OnTextMessage`, `@OnBinaryMessage`, `@OnPingMessage`, or `@OnPongMessage` method. The build fails otherwise.
- Path placeholders are `{name}` and values are always `String`. The endpoint path is appended to `quarkus.http.root-path`. Query parameters are read from `connection.handshakeRequest().query()`.

## Callbacks

| Annotation | Runs when | Return type |
|------------|-----------|-------------|
| `@OnOpen(broadcast)` | Connection is opened | `void`, `Uni<Void>`, `X`, `Uni<X>`, `Multi<X>` |
| `@OnTextMessage(broadcast, codec, outputCodec)` | Text frame arrives | Same as `@OnOpen` |
| `@OnBinaryMessage(broadcast, codec, outputCodec)` | Binary frame arrives | Same as `@OnOpen` |
| `@OnPingMessage` | Ping frame arrives | `void` or `Uni<Void>`, parameter `Buffer` |
| `@OnPongMessage` | Pong frame arrives | `void` or `Uni<Void>`, parameter `Buffer` |
| `@OnClose` | Connection is closed | `void` or `Uni<Void>` only. A message cannot be returned |
| `@OnError` | Callback throws, conversion fails, or a returned `Uni`/`Multi` fails | `void`, `Uni<Void>`, or a value sent to the peer |

- `@OnTextMessage` and `@OnBinaryMessage` take one message parameter: the message type, or `Multi<X>` for a stream.
- Any callback may also take `WebSocketConnection` (`WebSocketClientConnection` on clients), `HandshakeRequest`, and `@PathParam String name`. `@OnClose` may take `CloseReason`. `@OnError` takes one `Throwable` parameter.

## Return values and execution model

The method signature decides where the callback runs.

| Method | Model | Thread name |
|--------|-------|-------------|
| `void`, `String`, any other object type | Blocking | `executor-thread-N` (Quarkus worker) |
| Returns `Uni<X>` or `Multi<X>` | Non-blocking | `vert.x-eventloop-thread-N` |
| `@Blocking` or `@Transactional` | Blocking | Worker, also for a `Uni` return |
| `@NonBlocking` | Non-blocking | Event loop |
| `@RunOnVirtualThread` on the method or class | Virtual thread | A new Quarkus virtual thread per invocation |

Imports for the annotations: `io.smallrye.common.annotation.Blocking`, `NonBlocking`, `RunOnVirtualThread`.

A callback may return `Uni<X>` or `Multi<X>`. Quarkus subscribes to the returned `Uni` or `Multi`. A callback that returns `null` sends nothing.

## Connection API

Inject `WebSocketConnection` into the endpoint. It is available during callbacks only.

```java
@OnTextMessage
Uni<Void> relay(String text) {
    return connection.broadcast()
            .filter(c -> !c.id().equals(connection.id()))
            .sendText(text);
}
```

- `sendText`, `sendBinary`, `sendPing`, and `sendPong` return a lazy `Uni<Void>`. Nothing is sent until the `Uni` is subscribed. Return it from the callback, or subscribe to it. The `...AndAwait` variants block. Call them from a worker thread. On the event loop they throw `IllegalStateException: The current thread cannot be blocked`.
- `broadcast()` reaches every open connection of the same endpoint class, including the sender. `filter(Predicate<WebSocketConnection>)` narrows it.
- `closeAndAwait(new CloseReason(4001, "quota exceeded"))` or `close(...)` closes the connection. Codes 4000-4999 are application codes.

| Member | Returns |
|--------|---------|
| `id()` | Unique connection id |
| `endpointId()` | Endpoint id (see [Endpoint id](#endpoint-id)) |
| `pathParam(name)` | Path value, or `null` if absent |
| `handshakeRequest()` | `HandshakeRequest`: `header(name)`, `headers()`, `query()`, `path()`, `remoteAddress()` |
| `subprotocol()`, `isOpen()`, `isClosed()`, `closeReason()` | Negotiated subprotocol and state |
| `userData()` | `UserData` keyed by `TypedKey`, for example `TypedKey.forBoolean("isCool")` |
| `getOpenConnections()` | Immutable set of open connections of this endpoint class |

`CloseReason` takes a code and an optional message. Constants: `NORMAL`, `ABNORMAL`, `EMPTY`, `INTERNAL_SERVER_ERROR`.

## Endpoint id

The default endpoint id is the binary class name: `com.acme.ChatWebSocket`, or `com.acme.Outer$Inner` for a nested class. It is not the simple name. Set a stable id with `endpointId`:

```java
@WebSocket(path = "/chat/{username}", endpointId = "chat")
public class ChatWebSocket {
    // callbacks
}
```

`OpenConnections` (injectable bean) finds connections outside callbacks: `listAll()`, `findByEndpointId(String)`, `findByConnectionId(String)` (returns `Optional`), and `stream()`. Use it to reach other endpoints, as in [patterns.md](./patterns.md#pattern-push-server-events-to-connected-clients).

CDI events: an `@ObservesAsync` method with a `WebSocketConnection` parameter and the `@Open` or `@Closed` qualifier (`io.quarkus.websockets.next`). Async observers run on the blocking executor. In the observer, `pathParam()` returns `null`. Use `endpointId()` to tell endpoints apart.

```java
void opened(@ObservesAsync @Open WebSocketConnection connection) {
    LOG.infof("Opened %s on %s", connection.id(), connection.endpointId());
}
```

## Scopes

| Scope on endpoint | Behavior |
|-------------------|----------|
| `@Singleton` (default), `@ApplicationScoped` | One instance for all connections. Keep it thread-safe |
| `@SessionScoped` | One instance per connection. Active during callbacks, ends after `@OnClose` |
| `@RequestScoped` | New request context per callback invocation |

```java
@SessionScoped
@WebSocket(path = "/counter")
public class CounterWebSocket {

    private int n;

    @OnTextMessage
    String inc(String ignored) {
        n++;
        return "n=" + n;
    }
}
```

Each new connection starts again at `n=1`. A `@RequestScoped` endpoint starts at `n=1` for every message.

## Errors

`@OnError` runs when a callback throws, a conversion fails, or a returned `Uni`/`Multi` fails. The handler whose parameter is the most specific supertype wins. An endpoint handler takes precedence over a global handler. A global handler is an `@OnError` method on a non-endpoint bean; it cannot take `@PathParam`.

```java
@OnTextMessage
String place(String order) {
    if (order.isBlank()) {
        throw new IllegalArgumentException("empty order");
    }
    return "accepted";
}

@OnError
String invalid(IllegalArgumentException e) {
    return "invalid: " + e.getMessage();
}
```

With no matching handler, the server closes the connection with code `1011`, or `1008` for a security failure (see `unhandled-failure-strategy` in [configuration.md](./configuration.md#failure-handling)).

## Security

### Secure the handshake

A standard security annotation on the endpoint class secures the HTTP upgrade. An anonymous client is refused before the connection opens.

```java
@Authenticated
@WebSocket(path = "/secure")
public class SecureWebSocket {

    @Inject
    SecurityIdentity identity;

    @OnTextMessage
    String who(String message) {
        return identity.getPrincipal().getName();
    }
}
```

An anonymous handshake fails with HTTP 401. A security annotation on a callback does not secure the handshake: an anonymous client connects, and only the message is refused.

For OIDC bearer tokens, put `@BearerTokenAuthentication` (`io.quarkus.oidc`) on the endpoint class. It needs `quarkus.http.auth.proactive=false`. With the default `true`, the build fails (see [configuration.md](./configuration.md#handshake-authentication)).

### Secure callbacks

A security annotation on a callback checks every message. An authenticated user without the role gets `ForbiddenException`, which the `@OnError` below receives. An anonymous caller is not handled by that handler: the connection closes with code 1008 (see [gotchas.md](./gotchas.md#security-failures)).

```java
@WebSocket(path = "/admin")
public class AdminWebSocket {

    @RolesAllowed("admin")
    @OnTextMessage
    String purge(String message) {
        return "purged";
    }

    @OnError
    String denied(ForbiddenException e) {
        return "forbidden";
    }
}
```

`@PermissionsAllowed` works the same way, with a `@PermissionChecker` method on the endpoint. The checker takes `SecurityIdentity` first, then the callback's message parameter. A denied call raises `ForbiddenException`.

```java
@WebSocket(path = "/items")
public class ItemWebSocket {

    @PermissionsAllowed("items:read")
    @OnTextMessage
    String read(String id) {
        return "item " + id;
    }

    @PermissionChecker("items:read")
    boolean canRead(SecurityIdentity identity, String id) {
        return identity.hasRole("reader");
    }
}
```

For identities and roles, see [../security-core/README.md](../security-core/README.md).

### HTTP upgrade check

Implement `HttpUpgradeCheck` to inspect the handshake. Use it for rules that are not identity-based, such as an origin allow-list.

```java
@ApplicationScoped
public class OriginCheck implements HttpUpgradeCheck {

    @ConfigProperty(name = "app.allowed-origin")
    String allowedOrigin;

    @Override
    public boolean appliesTo(String endpointId) {
        return "chat".equals(endpointId);
    }

    @Override
    public Uni<CheckResult> perform(HttpUpgradeContext context) {
        if (allowedOrigin.equals(context.httpRequest().getHeader("Origin"))) {
            return CheckResult.permitUpgrade();
        }
        return CheckResult.rejectUpgrade(403);
    }
}
```

- `CheckResult.permitUpgrade()` and `rejectUpgrade(int)` return `Uni<CheckResult>`. The `...Sync` variants return the result directly. `Map` overloads add response headers. `context.httpRequest()` is the Vert.x `HttpServerRequest` of the handshake, and `context.securityIdentity()` returns the identity as a `Uni`.
- `appliesTo` defaults to `true`, so the check runs for every endpoint unless overridden. The argument is the endpoint id.
- The bean must be `@ApplicationScoped`, `@Singleton`, or `@Dependent`. `@RequestScoped` is not supported.
- A rejected handshake reaches the client as an upgrade failure that carries the status code (see [gotchas.md](./gotchas.md#handshake-and-upgrade)).

## Codecs

Messages that are not `String`, `JsonObject`, `JsonArray`, `Buffer`, or `byte[]` are converted with JSON (Jackson) by default.

Implement `TextMessageCodec<T>` (or `BinaryMessageCodec<T>`) as a public CDI bean. Select it per callback with `@OnTextMessage(codec = PointCodec.class)`. The codec decodes the parameter and encodes the return value. Add `outputCodec` to use a different codec for the reply.

```java
@WebSocket(path = "/move")
public class MoveWebSocket {

    @OnTextMessage(codec = PointCodec.class)
    PointCodec.Point move(PointCodec.Point p) {
        return new PointCodec.Point(p.x() + 1, p.y() + 1);
    }
}

@Singleton
public class PointCodec implements TextMessageCodec<PointCodec.Point> {

    public record Point(int x, int y) {
    }

    @Override
    public boolean supports(Type type) {
        return type.equals(Point.class);
    }

    @Override
    public String encode(Point value) {
        return value.x() + "," + value.y();
    }

    @Override
    public Point decode(Type type, String value) {
        String[] parts = value.split(",");
        return new Point(Integer.parseInt(parts[0]), Integer.parseInt(parts[1]));
    }
}
```

The text message `1,2` gets the reply `2,3`. Both classes are shown together; put each in its own file.

## Streams

A callback with a `Multi<X>` parameter receives each message as an item. Return `Multi<X>` to send the items back. `@OnTextMessage Multi<String> echo(Multi<String> incoming) { return incoming.map(String::toUpperCase); }` turns the message "a" into "A".

- If the method returns a `Multi` derived from the input, Quarkus subscribes to it.
- If the method returns `void`, subscribe to the input `Multi` yourself, or no data is consumed.
- When a returned `Multi` fails, it stops sending items and the error is logged. The connection stays open. An `@OnError` method sends its value to the peer, as in [Errors](#errors).

## Ping and pong

Servers and clients answer pings automatically. Use `@OnPingMessage` and `@OnPongMessage` (parameter `Buffer`, returning `void` or `Uni<Void>`) to observe them. Send with `sendPing(Buffer)` or `sendPingAndAwait(Buffer)`, and unsolicited pongs with `sendPong(Buffer)`. Automatic pings use `auto-ping-interval` (see [configuration.md](./configuration.md#ping)).

## Client endpoints

A client endpoint is a class annotated with `@WebSocketClient`. It receives messages from a server. Its return values are sent back to the server.

```java
import io.quarkus.websockets.next.PathParam;

@WebSocketClient(path = "/chat/{username}")
public class ChatClient {

    @OnTextMessage
    String onMessage(@PathParam String username, String message) {
        return "ack " + username;
    }
}
```

Inject `WebSocketConnector<ChatClient>` (or `Instance<...>`) and set the server address with `baseUri(...)`:

```java
@Inject
Instance<WebSocketConnector<ChatClient>> connectors;

WebSocketClientConnection join(URI chatUri, String username) {
    return connectors.get()
            .baseUri(chatUri)
            .pathParam("username", username)
            .connectAndAwait();
}
```

- Connectors are not thread-safe and must not be reused. Call `Instance.get()` for each connection. `connect()` returns `Uni<WebSocketClientConnection>`, and `connectAndAwait()` blocks.
- `addHeader(name, value)` adds a handshake header. `customizeOptions((connectOptions, clientOptions) -> ...)` sets Vert.x options that have no Quarkus property.
- The client connection has the same send and close methods as the server connection, plus `clientId()`. `OpenClientConnections` lists open client connections.

## Basic connector

`BasicWebSocketConnector` opens a connection without a client class. Callbacks are lambdas.

```java
public WebSocketClientConnection open(List<String> received) {
    return BasicWebSocketConnector.create()
            .baseUri("ws://localhost:8080")
            .path("/chat/zed")
            .executionModel(BasicWebSocketConnector.ExecutionModel.NON_BLOCKING)
            .onTextMessage((c, m) -> received.add(m))
            .connectAndAwait();
}
```

- `baseUri` is required. `path` is appended to it.
- `executionModel` selects where the lambdas run: `BLOCKING` (default), `NON_BLOCKING` (event loop), or `VIRTUAL_THREAD`.
- Other lambdas: `onOpen`, `onBinaryMessage`, `onPing`, `onPong`, `onClose(connection, CloseReason)`, and `onError(connection, Throwable)`.
- `addHeader(name, value)` and `addSubprotocol(value)` add to the handshake.

## See Also

- [configuration.md](./configuration.md) - Limits, subprotocols, TLS, and traffic logging keys
- [patterns.md](./patterns.md) - Chat rooms, authenticated handshakes, typed clients, and endpoint tests
- [gotchas.md](./gotchas.md) - Close codes, rejected handshakes, and broadcast pitfalls
- [../security-core/README.md](../security-core/README.md) - Identities, roles, and permission checks
