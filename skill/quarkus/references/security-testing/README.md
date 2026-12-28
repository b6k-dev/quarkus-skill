# Security Testing Reference

Use this module when the task is about testing secured Quarkus applications: shortcut identities with `@TestSecurity`, token and claim injection with `@OidcSecurity` or `@JwtSecurity`, bearer token tests, OIDC or Keycloak dev services, and auth-focused integration-test workflows.

## Overview

Quarkus supports complementary security-testing styles:

- In-process security context tests with `quarkus-test-security`, `@TestSecurity`, `quarkus-test-security-oidc`, and `quarkus-test-security-jwt`.
- Hardware-free WebAuthn ceremony tests with `quarkus-test-security-webauthn`.
- HTTP-level tests that send real bearer tokens or log in through a real OIDC provider.
- OIDC and Keycloak Dev Services for realistic local and CI auth flows without hand-managed IdP setup.
- Profile-aware fallback auth setups for tests that should avoid production-only identity providers.

## General guidelines

- Use `@TestSecurity` for fast JVM tests that exercise authorization rules inside `@QuarkusTest`.
- Combine `@OidcSecurity` or `@JwtSecurity` with `@TestSecurity` when endpoint code injects `JsonWebToken`, `UserInfo`, `OidcConfigurationMetadata`, or `TokenIntrospection`.
- Use real HTTP tokens for integration tests, token claim mapping, and end-to-end auth behavior.
- Prefer Dev Services for Keycloak when testing OIDC-protected services against a realistic provider.
- Keep test users and test credentials under `%test`, and the address of the real provider under `%prod`.

## Scope split

- This module covers testing secured applications.
- For test annotations, profiles, mocks, and test resources in general, use [../testing/README.md](../testing/README.md).

## Quick Routing

1. `@TestSecurity`, test tokens, OIDC/JWT annotations, and copy-ready snippets -> `api.md`
2. High-value `%test`, OIDC, and Dev Services properties -> `configuration.md`
3. Repeatable secured-endpoint and integration-test workflows -> `patterns.md`
4. Common auth-testing failures and fixes -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Runtime testing APIs and example-first security-test snippets
- [configuration.md](./configuration.md) - High-value test security, OIDC, and Dev Services properties
- [patterns.md](./patterns.md) - Repeatable workflows for secured endpoint and integration testing
- [gotchas.md](./gotchas.md) - Common security testing pitfalls and fixes

## See Also

- [../security-core/README.md](../security-core/README.md) - Core Quarkus security concepts, identities, and authorization
- [../security-oidc/README.md](../security-oidc/README.md) - OIDC service and web-app runtime configuration
- [../security-jwt/README.md](../security-jwt/README.md) - JWT claims, principal mapping, and token generation details
- [../security-webauthn/README.md](../security-webauthn/README.md) - WebAuthn runtime setup exercised by the webauthn test helpers
- [../testing/README.md](../testing/README.md) - Test annotations, profiles, mocks, and test resources
