# Web HTTP Reference

Use this module when the task is about the Quarkus HTTP server layer: ports and paths, TLS, HTTP/2, compression, CORS, reverse proxy headers, access logs, static resources, reactive routes, load shedding, or the management interface.

## Overview

Quarkus HTTP runs on Eclipse Vert.x and Netty. `quarkus-vertx-http` is pulled in by Quarkus REST and Reactive Routes.

- The main HTTP and HTTPS listeners share the application router and root path.
- The management interface is a separate HTTP server with its own host, port, root path, TLS, CORS, and host validation settings.
- TLS is configured centrally in the TLS registry under `quarkus.tls.*` and referenced by name from HTTP and other extensions.
- CORS filtering is owned by this module; authentication, authorization, and CSRF belong to `security-core`.

## General guidelines

- Prefer TLS registry configurations over the legacy `quarkus.http.ssl.*` properties.
- Leave proxy address forwarding off unless a trusted reverse proxy sets or strips forwarding headers.
- Configure authentication explicitly before exposing management endpoints; they are unauthenticated by default.
- Give custom Vert.x routes an order. Without one, they hide static files and REST endpoints with the same path (see [api.md](./api.md#observe-the-router-and-register-filters)).
- Keep reactive route handlers non-blocking, or mark them `@Blocking` or `Route.HandlerType.BLOCKING`.

## Scope split

- REST endpoints, JSON, multipart, REST filters, and exception mapping are in `web-rest`.
- Authentication, authorization, and CSRF are in `security-core`.
- What to expose on health, metrics, and other management endpoints is in `observability` and `openapi`.
- Event loop, worker threads, virtual threads, and Mutiny are in `concurrency`.
- WebSockets and GraphQL are in `web-websockets` and `web-graphql`.
- Server-side templates are in `templates`.

## Quick Routing

1. Server APIs, reactive routes, router hooks, TLS/CORS programmatic APIs, management router -> `api.md`
2. Listener, limits, compression, proxy, headers, access log, CORS, TLS, management, and load shedding properties -> `configuration.md`
3. HTTPS, certificates, proxy setup, static resources, random ports, management, compression, CORS, load shedding, graceful shutdown, domain sockets -> `patterns.md`
4. Symptoms and traps -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Runtime HTTP APIs, reactive routes, router hooks, TLS registry, and management router
- [configuration.md](./configuration.md) - High-value HTTP server, TLS, CORS, management, and load shedding properties
- [patterns.md](./patterns.md) - Repeatable HTTP server setup workflows
- [gotchas.md](./gotchas.md) - Common HTTP server pitfalls and fixes

## See Also

- [../web-rest/README.md](../web-rest/README.md) - REST endpoints, JSON, multipart, and REST-specific filters
- [../security-core/README.md](../security-core/README.md) - Authentication, authorization, policies, and CSRF protection
- [../observability/README.md](../observability/README.md) - Health, metrics, and observability endpoint routing
- [../observability-health/README.md](../observability-health/README.md) - Health endpoints and readiness behavior
- [../concurrency/README.md](../concurrency/README.md) - Event loop, worker threads, virtual threads, and Mutiny
- [../templates/README.md](../templates/README.md) - Qute templates and server-side rendering
- [../web-websockets/README.md](../web-websockets/README.md) - WebSocket endpoints on the same HTTP server
- [../kubernetes/README.md](../kubernetes/README.md) - Probes, Ingress, and Pod shutdown for the HTTP server
