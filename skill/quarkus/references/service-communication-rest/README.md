# Service Communication REST Reference

Use this module when a Quarkus application calls another HTTP service through a typed REST client.

## Overview

Quarkus REST Client provides interface-based outbound HTTP calls. It is the client side of Quarkus REST (formerly RESTEasy Reactive) and separate from the classic RESTEasy client.

- Use it for service-to-service HTTP calls with typed request and response models.
- Prefer `@RegisterRestClient` plus configuration over hand-built `WebTarget` or low-level HTTP clients.
- Keep downstream concerns such as auth headers, timeouts, TLS, and proxies close to the client boundary.
- Return concrete payload types or `RestResponse<T>` when status and headers matter.

## Scope split

- This module covers outbound HTTP calls, Stork discovery, and proxy configuration for them.
- For inbound REST endpoint design and request handling use `web-rest`.
- For asynchronous broker-backed integration use `messaging`.
- Retries, timeouts, and circuit breakers belong to `fault-tolerance`. Access tokens belong to `security-oidc-client`.

## Quick Routing

1. Client annotations, return types, headers, providers, redirects, streaming, and overrides -> `api.md`
2. Base URL, timeouts, TLS, proxies, pool, logging, and Stork discovery -> `configuration.md`
3. Repeatable downstream client workflows -> `patterns.md`
4. WireMock and mocked-client tests -> `testing.md`
5. Common client-side failures and debugging guidance -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Runtime REST client APIs and copy-ready examples
- [configuration.md](./configuration.md) - High-value REST client configuration keys, proxies, and Stork discovery
- [patterns.md](./patterns.md) - Repeatable downstream client usage workflows
- [testing.md](./testing.md) - WireMock-based client tests and mocked client beans
- [gotchas.md](./gotchas.md) - Common outbound HTTP pitfalls and fixes

## See Also

- [../service-communication/README.md](../service-communication/README.md) - Choosing between REST, gRPC, and messaging
- [../web-rest/README.md](../web-rest/README.md) - Server-side endpoint implementation with Quarkus REST
- [../messaging/README.md](../messaging/README.md) - Broker-backed async communication between services
- [../configuration/README.md](../configuration/README.md) - Profile-aware property management for client setup
- [../fault-tolerance/README.md](../fault-tolerance/README.md) - Retry, timeout, and circuit breaker around client calls
- [../security-oidc-client/README.md](../security-oidc-client/README.md) - Outbound access tokens for client calls
- [../web-http/README.md](../web-http/README.md) - TLS registry referenced by `tls-configuration-name`
- [../testing/README.md](../testing/README.md) - Test resources, mocks, and test profiles in general
