# Quarkus WebSockets Usage Patterns

Use these patterns for repeatable WebSocket implementation workflows. Code for a single API call is in [api.md](./api.md); the patterns link to it instead of repeating it.

## Pattern: Build a chat room with join, message, and leave events

When to use:

- Several clients share one channel and must see joins, messages, and departures.

Example:

```java
import io.quarkus.websockets.next.OnClose;
import io.quarkus.websockets.next.OnOpen;
import io.quarkus.websockets.next.OnTextMessage;
import io.quarkus.websockets.next.WebSocket;
import io.quarkus.websockets.next.WebSocketConnection;
import jakarta.inject.Inject;

@WebSocket(path = "/chat/{username}", endpointId = "chat")
public class ChatWebSocket {

    public enum Type {
        JOINED, LEFT, MESSAGE
    }

    public record ChatMessage(Type type, String from, String text) {
    }

    @Inject
    WebSocketConnection connection;

    @OnOpen(broadcast = true)
    ChatMessage onOpen() {
        return new ChatMessage(Type.JOINED, connection.pathParam("username"), null);
    }

    @OnTextMessage(broadcast = true)
    ChatMessage onMessage(ChatMessage message) {
        return new ChatMessage(Type.MESSAGE, connection.pathParam("username"), message.text());
    }

    @OnClose
    void onClose() {
        connection.broadcast().sendTextAndAwait(new ChatMessage(Type.LEFT, connection.pathParam("username"), null));
    }
}
```

Steps:

1. Return the records from callbacks. They are serialized to JSON.
2. Use `broadcast = true` on `@OnOpen` and `@OnTextMessage`. The sender receives its own message, because the broadcast has no sender exclusion.
3. `@OnClose` cannot return a message. Broadcast the departure from `@OnClose` with `connection.broadcast()`. The closing connection is no longer open, so it is not in the broadcast.
4. Set `endpointId` so other services can find the room with `OpenConnections.findByEndpointId("chat")`.

With this room, alice receives her own JOINED message, then bob's JOINED. Her MESSAGE reaches both clients. Bob's LEFT reaches alice after bob closes.

## Pattern: Secure the handshake, then check roles per message

When to use:

- Only signed-in users may open the socket, and some actions need a role.

Steps:

1. Put `@Authenticated` on the endpoint class, so anonymous clients are refused with 401 before the connection opens. See [api.md](./api.md#secure-the-handshake).
2. Put `@RolesAllowed("ops")` on the callback that needs the role. See [api.md](./api.md#secure-callbacks).
3. Add `@OnError` with `ForbiddenException` so a denied call returns a message instead of closing the connection.
4. Test both: an anonymous handshake, and an authenticated user without the role. Use `@TestSecurity` on the test method. See [Pattern: Test an endpoint](#pattern-test-an-endpoint).

Note: the handshake check happens once per connection. The role check happens for every message.

## Pattern: Allow only trusted browser origins

When to use:

- Browsers open the socket from a web page, and only your site should be allowed.

If the same origins may use the whole application, enable the CORS filter and stop here. It also covers the WebSocket handshake. See [configuration.md](./configuration.md#origin-check).

For a rule that applies to one endpoint only:

1. Implement `HttpUpgradeCheck` as shown in [api.md](./api.md#http-upgrade-check). It reads the allowed origin from a property of your own. Use the value that the browser sends, with the scheme and the port.
2. Set `endpointId` on the endpoint, and return `true` from `appliesTo` for that id only. The default id is the binary class name.
3. Test with a client that sends an `Origin` header: a matching value connects, and any other value fails the handshake with `WebSocket upgrade failure: 403`.

```java
BasicWebSocketConnector.create()
        .baseUri("ws://localhost:8080")
        .path("/token")
        .addHeader("Origin", "http://evil.example")
        .connectAndAwait();
```

## Pattern: Push server events to connected clients

When to use:

- A REST call, a scheduler, or a domain event must notify open sockets.

Steps:

1. Give the endpoint a stable `endpointId`, such as `"prices"`.
2. Send from an observer of a CDI event. The code that changes the data then does not depend on WebSockets.
3. Handle the failure for each connection:

```java
import io.quarkus.logging.Log;
import io.quarkus.websockets.next.OpenConnections;
import io.quarkus.websockets.next.WebSocketConnection;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.ObservesAsync;
import jakarta.inject.Inject;

@ApplicationScoped
public class PriceNotifier {

    @Inject
    OpenConnections connections;

    void onPriceChanged(@ObservesAsync PriceChanged event) {
        for (WebSocketConnection connection : connections.findByEndpointId("prices")) {
            connection.sendText(event).subscribe().with(
                    done -> { },
                    failure -> Log.debugf(failure, "Client %s is gone", connection.id()));
        }
    }
}
```

- A client can disconnect at any moment. With a plain `sendTextAndAwait` in the loop, the first closed connection ends the loop, and the clients after it miss the message. `connection.broadcast()` in a callback ignores closed connections by itself.
- Quick successive events are observed in parallel, so the messages can arrive in another order. Put a sequence number or a time stamp into them if the client must know the newest one.
- To reach several endpoint classes, loop once per endpoint id. `broadcast()` does not cross endpoint classes.

## Pattern: Connect a typed client with a bearer token

When to use:

- A service consumes a WebSocket API that needs a token, and the client is Java.

Steps:

1. Declare the `@WebSocketClient` endpoint and inject `Instance<WebSocketConnector<...>>` (see [api.md](./api.md#client-endpoints)).
2. Call `connectors.get()` for each connection. Connectors are not reusable.
3. Add the token as a handshake header. Java clients can set headers, unlike browsers.

```java
WebSocketClientConnection connection = connectors.get()
        .baseUri(chatUri)
        .pathParam("username", username)
        .addHeader("Authorization", "Bearer " + token)
        .connectAndAwait();
```

4. Close the connection when the work is done with `closeAndAwait()`.

## Pattern: Connect a browser client with a token

When to use:

- A web page must authenticate its WebSocket, and browsers cannot set headers.

Steps:

1. Enable the subprotocol carrier on the server (see [configuration.md](./configuration.md#browser-clients-with-a-token-in-a-subprotocol)).
2. Put the header into the Quarkus HTTP upgrade subprotocol. Its value is the header name and the header value, separated by `#` after the Quarkus prefix, and the whole string is URI-encoded.
3. Offer the carrier name and the encoded header as two subprotocols.
4. Before the token expires, send a new one as a message. The callback calls `WebSocketSecurity.updateSecurityIdentity(token)`. The OIDC bearer mechanism supports this out of the box; other mechanisms need their own identity provider. Keep these messages out of traffic logs.

```javascript
const token = getBearerToken();
const carrier = encodeURIComponent("quarkus-http-upgrade#Authorization#Bearer " + token);
const socket = new WebSocket("wss://" + location.host + "/chat/alice", ["bearer-token-carrier", carrier]);
```

The new token must keep the same `sub` claim as the handshake token. Use `wss://` so the token is encrypted.

## Pattern: Test an endpoint

When to use:

- You need a regression test that opens a real connection to the endpoint.

Example:

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import io.quarkus.test.common.http.TestHTTPResource;
import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.websockets.next.BasicWebSocketConnector;
import io.quarkus.websockets.next.WebSocketClientConnection;
import java.net.URI;
import java.net.URL;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.LinkedBlockingQueue;
import java.util.concurrent.TimeUnit;
import org.junit.jupiter.api.Test;

@QuarkusTest
public class UpperWebSocketTest {

    @TestHTTPResource("/")
    URL url;

    @Test
    public void echoesUpperCase() throws Exception {
        BlockingQueue<String> received = new LinkedBlockingQueue<>();
        URI base = URI.create("ws://localhost:" + url.getPort() + "/");

        WebSocketClientConnection connection = BasicWebSocketConnector.create()
                .baseUri(base)
                .path("/stream")
                .onTextMessage((c, m) -> received.add(m))
                .connectAndAwait();

        connection.sendTextAndAwait("a");
        String reply = received.poll(5, TimeUnit.SECONDS);

        assertEquals("A", reply);
        connection.closeAndAwait();
    }
}
```

Steps:

1. Use `@TestHTTPResource("/")` to get the port of the test server, and build the `ws://` base URI from it.
2. Collect messages in a thread-safe queue. Client callbacks run on another thread, so do not assert inside the callback.
3. Poll with a timeout. A `null` result means no message arrived.
4. Add `@TestSecurity(user = "alice", roles = "ops")` to a test method to act as an identity on the handshake. This works for `@Authenticated` endpoints.
5. For a rejected handshake, catch the exception from `connectAndAwait()` and assert it is an `io.vertx.core.http.UpgradeRejectedException`. The message includes the status code.

Testing setup in general is in [../testing/README.md](../testing/README.md).

## See Also

- [api.md](./api.md) - Endpoint, callback, connection, security, and client APIs used by these patterns
- [configuration.md](./configuration.md) - Limit, subprotocol, and TLS keys
- [gotchas.md](./gotchas.md) - Close codes and handshake failures to check when a pattern does not work
- [../security-core/README.md](../security-core/README.md) - Roles and identity used by the security patterns
- [../testing/README.md](../testing/README.md) - Test structure, mocks, and test profiles
- [../cdi-events/README.md](../cdi-events/README.md) - Events that trigger a push to the clients
