# WebSockets Reference

Use this module when the task is about WebSocket servers or clients built with `quarkus-websockets-next`: declaring endpoints, callbacks, broadcast, connection state, handshake checks, security of the handshake and of messages, and typed or basic clients.

## Overview

- `quarkus-websockets-next` is the declarative WebSocket API. It does not implement Jakarta WebSocket (JSR 356).
- Endpoints are CDI beans. Callbacks are annotated methods (`@OnOpen`, `@OnTextMessage`, `@OnBinaryMessage`, `@OnClose`, `@OnError`).
- Messages are converted to and from JSON, except `String`, `JsonObject`, `JsonArray`, `Buffer`, and `byte[]`, which are sent as-is.
- The server shares the main HTTP server. Ports, TLS, root path, and idle timeout come from `quarkus.http.*`.
- The legacy `quarkus-websockets` extension (Jakarta WebSocket on Undertow) is a different API and is not covered here.

## General guidelines

- A value returned from a callback is sent to the peer. Set `broadcast = true` to send it to every connection of the endpoint.
- Return `Uni` or `Multi` for non-blocking work. A `void` callback or a callback returning a plain type runs on a worker thread.
- Check the handshake before the connection opens, with a security annotation on the endpoint class or an `HttpUpgradeCheck`. Per-message checks cost more and run after the connection exists.
- Bound memory for every public endpoint: `max-message-size` and `max-pending-messages`.
- Browsers cannot set custom headers on the handshake. Decide how the token travels before writing the endpoint.

## Scope split

- Identities, roles, permissions, and policies belong to `security-core`. OIDC token validation belongs to `security-oidc`.
- Ports, TLS, `quarkus.http.limits.max-connections`, idle timeout, and CORS belong to `web-http`.
- Event loop, worker, virtual threads, and Mutiny rules in depth belong to `concurrency`.
- Plain HTTP endpoints in the same application belong to `web-rest`.
- Tests of endpoints with `@QuarkusTest` belong to `testing`; this module shows only the client calls.

## Quick Routing

1. Endpoint annotations, callbacks, return types, connection API, upgrade checks, clients -> `api.md`
2. Message limits, subprotocols, client TLS, traffic logging, ping -> `configuration.md`
3. Chat rooms, authenticated handshakes, typed clients, endpoint tests -> `patterns.md`
4. Close codes, rejected handshakes, missing broadcasts, thread errors -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Endpoint, callback, connection, security, and client APIs
- [configuration.md](./configuration.md) - Server and client WebSocket configuration keys
- [patterns.md](./patterns.md) - Repeatable WebSocket implementation workflows
- [gotchas.md](./gotchas.md) - Close codes, handshake rejections, broadcast and thread pitfalls

## See Also

- [../web-http/README.md](../web-http/README.md) - Server-wide limits, TLS, CORS, and idle timeout for the shared HTTP server
- [../web-rest/README.md](../web-rest/README.md) - REST endpoints and JSON handling in the same application
- [../security-core/README.md](../security-core/README.md) - Security annotations, roles, permissions, and identity
- [../security-oidc/README.md](../security-oidc/README.md) - Bearer token authentication and token expiry on the handshake
- [../concurrency/README.md](../concurrency/README.md) - Event loop, worker threads, virtual threads, and Mutiny subscription rules
- [../testing/README.md](../testing/README.md) - `@QuarkusTest` setup for endpoint tests
