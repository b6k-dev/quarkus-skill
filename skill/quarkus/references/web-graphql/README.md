# Quarkus Web GraphQL Reference

Use this module when the task is about a GraphQL server or client in Quarkus: code-first `@GraphQLApi` classes, queries, mutations, subscriptions, `@Source` field resolvers and batching, errors returned to the client, GraphQL UI and schema endpoints, and the typesafe or dynamic SmallRye GraphQL client.

## Overview

Quarkus uses SmallRye GraphQL, an implementation of the MicroProfile GraphQL specification plus SmallRye extensions.

- Code-first: the schema is generated from annotated Java classes at build time.
- Server: `quarkus-smallrye-graphql` exposes the schema at `/graphql` and GraphiQL at `/q/graphql-ui` in dev and test.
- Client: `quarkus-smallrye-graphql-client` offers a typesafe client (Java interface) and a dynamic client (query DSL or string).
- Operations run on the event loop or a worker thread, chosen per method.

## General guidelines

- Annotate a CDI bean with `@GraphQLApi` and use the MicroProfile annotations (`@Query`, `@Mutation`, `@Source`, `@Name`) from `org.eclipse.microprofile.graphql`.
- Keep resolvers thin. Use `@Source` methods for nested fields and batch them with a `List` parameter when the parent is a collection.
- Map domain failures to `@ErrorCode` exceptions and configure which messages reach clients. Runtime exception messages are hidden by default.
- Protect operations with `@RolesAllowed` on the method. Anonymous callers get an error entry, not an HTTP 401.
- Set a query depth limit. Keep GET queries off, which is the default (`http.get.enabled=false`).

## Scope split

- This module covers the GraphQL schema, operations, errors, and the GraphQL clients.
- HTTP server settings (ports, CORS, compression) belong to `web-http`. REST endpoints belong to `web-rest`.
- Authentication and role configuration belong to `security-core`. Outbound OIDC tokens belong to `security-oidc-client`.
- Transactions on resolvers are documented in `api.md` because the extension adds them automatically.

## Quick Routing

1. Annotations, operations, `@Source`, subscriptions, errors, input validation, context, clients -> `api.md`
2. Endpoint, UI, limits, error visibility, client URLs and headers -> `configuration.md`
3. Complete resolver and client workflows -> `patterns.md`
4. Symptoms of unexpected schema, error, or client behavior -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Operations, field resolvers, errors, validation, context, and both clients
- [configuration.md](./configuration.md) - Endpoint, UI, error visibility, limits, and client keys
- [patterns.md](./patterns.md) - Resolver, error, authorization, and client recipes
- [gotchas.md](./gotchas.md) - Schema, error, and client pitfalls

## See Also

- [../web-rest/README.md](../web-rest/README.md) - REST endpoints that can sit next to a GraphQL API
- [../web-http/README.md](../web-http/README.md) - HTTP server settings, CORS, and limits
- [../validation/README.md](../validation/README.md) - Constraints on operation parameters and input types
- [../concurrency/README.md](../concurrency/README.md) - Combining `Uni` calls and sending live events to subscribers
- [../security-core/README.md](../security-core/README.md) - Roles, `@RolesAllowed`, and identity
- [../security-oidc-client/README.md](../security-oidc-client/README.md) - Token propagation to a GraphQL client
- [../service-communication/README.md](../service-communication/README.md) - Choosing the transport for calls between services
