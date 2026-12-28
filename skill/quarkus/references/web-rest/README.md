# Web REST Reference

Use this module when the task is about Quarkus REST and HTTP APIs: endpoint mapping, JSON payloads, request/response handling, exception mapping, filters, multipart, and reactive streaming.

## Overview

Quarkus REST (formerly RESTEasy Reactive) is Quarkus' Jakarta REST implementation built on Vert.x with build-time optimization.

- Supports blocking and non-blocking endpoints in the same application.
- Supports JSON with Jackson (`quarkus-rest-jackson`) or JSON-B (`quarkus-rest-jsonb`), and XML with `quarkus-rest-jaxb`.
- Includes multipart handling, streaming, content negotiation, typed responses, web links, and REST Data with Panache resource generation.
- Shares provider infrastructure with Quarkus REST Client.
- Do not mix it with RESTEasy Classic (`quarkus-resteasy` extensions).

## General guidelines

- Prefer concrete return types (`Fruit`, `List<Fruit>`, `RestResponse<Fruit>`) over raw `Response`.
- Keep blocking work off the event-loop thread; use reactive APIs or `@Blocking`.
- Map domain/service exceptions to HTTP with `@ServerExceptionMapper` or a Jakarta REST `ExceptionMapper`, or use `quarkus-http-problem` for standard problem responses.
- Move uploaded files to durable storage during request handling.
- Parameter names require compiler `-parameters` metadata unless annotations specify names explicitly.

## Scope split

- This module covers REST endpoints, JSON/XML serialization, multipart, streaming, filters, and exception mapping.
- HTTP server behavior (compression, CORS, TLS, static resources, ports) belongs to `web-http`.
- Bean Validation belongs to `validation`; virtual threads and Mutiny in depth belong to `concurrency`.
- For server-side templates use `templates`.
- For API contract generation and docs use `openapi`.
- For outbound HTTP clients use `service-communication-rest`.
- Panache entities and repositories belong to `data-panache` / `data-reactive`; generated CRUD REST endpoints are covered here.

## Quick Routing

1. Endpoint annotations, params, response APIs, JSON customization, filters, streaming -> `api.md`
2. High-value REST/JSON/multipart settings -> `configuration.md`
3. Repeatable implementation workflows -> `patterns.md`
4. Common failures and debugging guidance -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Runtime REST APIs and annotation patterns
- [configuration.md](./configuration.md) - Quarkus REST and JSON configuration keys
- [patterns.md](./patterns.md) - Repeatable endpoint implementation workflows
- [gotchas.md](./gotchas.md) - Common web/REST pitfalls and fixes

## See Also

- [../web-http/README.md](../web-http/README.md) - HTTP server settings, CORS, compression, TLS, and static resources
- [../validation/README.md](../validation/README.md) - Bean Validation on REST parameters and bodies
- [../concurrency/README.md](../concurrency/README.md) - Event loop, worker threads, virtual threads, and Mutiny
- [../security-core/README.md](../security-core/README.md) - Authentication, roles, and permissions
- [../openapi/README.md](../openapi/README.md) - OpenAPI contract generation and Swagger UI guidance
- [../templates/README.md](../templates/README.md) - Qute templates and server-side rendering
- [../dependency-injection/README.md](../dependency-injection/README.md) - CDI patterns used by REST resources and providers
- [../service-communication-rest/README.md](../service-communication-rest/README.md) - Typed outbound HTTP clients and client-side testing
- [../web-graphql/README.md](../web-graphql/README.md) - GraphQL APIs when clients choose the fields they need
- [../web-websockets/README.md](../web-websockets/README.md) - Bidirectional connections with WebSockets Next
- [../testing/README.md](../testing/README.md) - Endpoint tests with `@QuarkusTest` and REST Assured
