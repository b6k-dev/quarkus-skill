# gRPC Service Communication Reference

Use this module when two services need request/response RPC over HTTP/2 with a shared protobuf contract and typed clients.

## Overview

Quarkus gRPC supports both service implementation and service consumption from the same `quarkus-grpc` extension.

- Use it for internal service-to-service communication where both sides can share `.proto` contracts.
- Prefer proto-first design: define messages and RPC methods first, then let Quarkus generate service and client types.
- Default to Mutiny-based generated interfaces and stubs; use blocking stubs only at clearly blocking boundaries.
- Keep transport details such as endpoints, TLS, deadlines, and discovery in configuration instead of application code.

## Choosing gRPC

Whether a call should be gRPC, REST, or messaging is decided in [../service-communication/README.md](../service-communication/README.md). This module starts after that decision is made.

## What This Covers

- Proto-first workflow, code generation, and generated service/client types.
- `@GrpcService`, `@GrpcClient`, Mutiny interfaces, generated stubs, and `StreamObserver` interop.
- Unary, server-streaming, client-streaming, and bidirectional streaming RPCs.
- Server and client configuration for ports, TLS, deadlines, metadata, name resolution, and message sizing.
- Interceptors, exception mapping, health, reflection, and xDS.
- Testing gRPC services with `@QuarkusTest` and mocked clients.

## Quick Routing

1. Generated APIs, annotations, stubs, streaming, interceptors, and exception mapping -> `api.md`
2. Server and client properties, TLS, discovery, and code generation -> `configuration.md`
3. End-to-end recipes and testing workflows -> `patterns.md`
4. Common contract, transport, and runtime mistakes -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Core gRPC annotations, generated types, interceptors, and compact examples
- [configuration.md](./configuration.md) - High-value gRPC server, client, TLS, discovery, xDS, and code generation properties
- [patterns.md](./patterns.md) - Repeatable service, client, and testing workflows
- [gotchas.md](./gotchas.md) - Common pitfalls around proto generation, ports, threading, TLS, and limits

## See Also

- [../service-communication/README.md](../service-communication/README.md) - Choosing gRPC, REST, or messaging
- [../service-communication-rest/README.md](../service-communication-rest/README.md) - REST clients and Stork discovery, the alternative for HTTP-based services
- [../web-http/README.md](../web-http/README.md) - HTTP server ports, TLS registry, and HTTP/2 settings used by unified gRPC mode
- [../security-core/README.md](../security-core/README.md) - Authentication and authorization for gRPC services in unified server mode
- [../concurrency/README.md](../concurrency/README.md) - Event loop, worker, and virtual thread execution for service methods
- [../observability-metrics/README.md](../observability-metrics/README.md) - gRPC client and server metrics through Micrometer
- [../messaging/README.md](../messaging/README.md) - Asynchronous cross-service delivery through brokers
- [../configuration/README.md](../configuration/README.md) - Profiles and layered properties for client targets, TLS, and environment overrides
