# Security OIDC Reference

Use this module when the task is about protecting Quarkus HTTP endpoints with OpenID Connect: bearer-token service APIs, authorization-code-flow web apps, multitenancy, Keycloak authorization, token/session handling, and role mapping.

## Overview

Quarkus OIDC supports two main protection models with the same extension:

- `service` applications validate bearer access tokens sent by clients.
- `web-app` applications redirect users to the provider and keep an authenticated session.
- `hybrid` applications can support browser login and bearer-token API access together.
- Multiple tenants can use different realms or providers, selected statically or dynamically per request.
- Roles can come from token claims, `UserInfo`, or custom identity augmentation.
- Keycloak Authorization Services can enforce resource permissions.

## General guidelines

- Choose the application type first: `service`, `web-app`, or `hybrid`.
- Keep discovery enabled unless the provider metadata is incomplete or unavailable.
- Verify issuer and audience intentionally instead of relying on provider defaults alone.
- Keep role extraction explicit when claims are not in standard locations.
- Use `quarkus.oidc.provider` for well-known social or OAuth2 providers before hand-configuring endpoints.
- Outbound token acquisition and propagation belong to `security-oidc-client`; mechanisms, RBAC, and permissions to `security-core`; plain JWT handling to `security-jwt`.

## Quick Routing

1. Bearer-token protection, code-flow injection points, multitenancy, and OIDC APIs -> `api.md`
2. High-value provider, token, role, session, and Dev Services settings -> `configuration.md`
3. Common implementation workflows -> `patterns.md`
4. Typical OIDC failures and debugging guidance -> `gotchas.md`

## Decision Split

- Protect a REST/service endpoint called with `Authorization: Bearer ...` -> use `service` mode
- Protect HTML/web endpoints with login redirects and a session cookie -> use `web-app` mode
- Protect both browser pages and token-authenticated APIs in one app -> use `hybrid` mode
- Authenticate against several realms or providers -> use OIDC multitenancy
- Enforce Keycloak Authorization Services policies -> add `quarkus-keycloak-authorization`
- Acquire or propagate tokens to downstream services -> use `security-oidc-client`

## In This Reference

- [api.md](./api.md) - Runtime OIDC entry points, multitenancy, events, and auth patterns
- [configuration.md](./configuration.md) - High-value OIDC configuration keys
- [patterns.md](./patterns.md) - Repeatable bearer, code-flow, and multitenancy workflows
- [gotchas.md](./gotchas.md) - Common OIDC pitfalls and fixes

## See Also

- [`../security-core/README.md`](../security-core/README.md) - Authentication mechanisms, RBAC, and permissions
- [`../security-oidc-client/README.md`](../security-oidc-client/README.md) - Outbound token acquisition, propagation, and exchange
- [`../security-jwt/README.md`](../security-jwt/README.md) - SmallRye JWT verification and token building
- [`../security-testing/README.md`](../security-testing/README.md) - Testing OIDC-secured applications
- [`../dev-services/README.md`](../dev-services/README.md) - Dev Services, Dev UI, and dev mode behavior
- [`../web-rest/README.md`](../web-rest/README.md) - HTTP endpoint behavior and Jakarta REST patterns
- [`../configuration/README.md`](../configuration/README.md) - Quarkus configuration and profile usage
- [`../templates/README.md`](../templates/README.md) - Server-rendered web pages often paired with code flow
