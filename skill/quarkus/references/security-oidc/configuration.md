# Quarkus Security OIDC Configuration Reference

Use this file for high-value OIDC provider, application type, role mapping, token validation, and session settings.

## High-value properties

| Property | Typical value | Use when |
|----------|---------------|----------|
| `quarkus.oidc.auth-server-url` | provider realm/base URL | You need Quarkus to discover or resolve OIDC endpoints |
| `quarkus.oidc.provider` | `google`, `github`, `apple` | A built-in preset supplies endpoints, scopes, and client auth defaults |
| `quarkus.oidc.discovery-enabled` | `true` | Provider metadata should be auto-discovered (default `true`) |
| `quarkus.oidc.application-type` | `service`, `web-app`, `hybrid` | You must choose bearer mode, browser login mode, or both (default `service`) |
| `quarkus.oidc.client-id` | provider client id | Required for `web-app` and `hybrid`, optional for `service`. It is the expected audience of ID tokens, but not of bearer tokens |
| `quarkus.oidc.credentials.secret` | client secret | The provider requires confidential client authentication |
| `quarkus.oidc.credentials.jwt.key-file` | PEM or keystore path | The provider requires `private_key_jwt` or Apple-style JWT client secrets |
| `quarkus.oidc.credentials.for-all-endpoints` | `true` | Provider enforces authentication on discovery and JWKS endpoints (default `false`). Works only with `client_secret_basic` or JWT bearer authentication |
| `quarkus.oidc.authorization-path` | relative path | Discovery is disabled or provider metadata is incomplete |
| `quarkus.oidc.token-path` | relative path | Discovery is disabled or provider metadata is incomplete |
| `quarkus.oidc.jwks-path` | relative path | JWT verification key endpoint must be set manually |
| `quarkus.oidc.user-info-path` | relative path | `UserInfo` must be requested explicitly |
| `quarkus.oidc.introspection-path` | relative path | Opaque tokens or remote introspection must be supported |
| `quarkus.oidc.end-session-path` | relative path | RP-initiated logout endpoint must be set or overridden |
| `quarkus.oidc.roles.source` | `idtoken`, `accesstoken`, `userinfo` | Roles are not in the default token source |
| `quarkus.oidc.roles.role-claim-path` | `app/roles` | Roles live in a custom claim (default: `groups`, then the Keycloak claims, see [Role mapping](#role-mapping-from-custom-claims)) |
| `quarkus.oidc.authentication.user-info-required` | `true` | UserInfo is needed for claims or roles (default `true` when `UserInfo` is injected, `false` otherwise) |
| `quarkus.oidc.token.issuer` | issuer URL | Issuer verification must be pinned or overridden |
| `quarkus.oidc.token.audience` | expected audience | Audience claim must be verified |
| `quarkus.oidc.token.required-claims.acr` | `myACR` | Every tenant token must contain a required ACR claim value |
| `quarkus.oidc.token.allow-jwt-introspection` | `false` | JWT tokens should never fall back to introspection (default `true`) |
| `quarkus.oidc.token.allow-opaque-token-introspection` | `false` | Opaque token introspection must be disabled (default `true`) |
| `quarkus.oidc.token.require-jwt-introspection-only` | `true` | JWTs should always be validated remotely (default `false`) |
| `quarkus.oidc.token.authorization-scheme` | `dpop` | DPoP-bound access tokens are accepted (default `Bearer`) |
| `quarkus.oidc.token.binding.certificate` | `true` | Access tokens must be bound to the mTLS client certificate (default `false`) |
| `quarkus.oidc.token.age` | duration | Tokens must not be older than this, counted from `iat`; also lets back-channel logout tokens omit `exp` (default none) |
| `quarkus.oidc.token-cache.max-size` | positive number | Introspection or `UserInfo` calls should be cached (default `0`, disabled) |
| `quarkus.oidc.authentication.redirect-path` | `/callback` | Provider requires one stable redirect URI (default none, current request path) |
| `quarkus.oidc.authentication.restore-path-after-redirect` | `true` | Original requested path should be restored after callback (default `false`) |
| `quarkus.oidc.authentication.pkce-required` | `true` | Code flow should use PKCE (default `false`) |
| `quarkus.oidc.authentication.state-secret` | 32+ char secret | PKCE and state encryption must be stable across nodes (default derived or random) |
| `quarkus.oidc.authentication.java-script-auto-redirect` | `false` | Scripts in a page need status `499` instead of a redirect to the provider (default `true`) |
| `quarkus.oidc.authentication.error-path` | `/error` | Provider redirect failures should go to a public error page (default none) |
| `quarkus.oidc.authentication.session-expired-path` | `/session-expired` | Users should see a public page before re-authentication (default none) |
| `quarkus.oidc.authentication.cookie-path` | `/app` | Web-app tenants share a host and must not share session cookies (default `/`) |
| `quarkus.oidc.token.refresh-expired` | `true` | Web-app sessions should refresh instead of forcing re-login (default `false`) |
| `quarkus.oidc.authentication.session-age-extension` | duration | Session cookie should outlive the ID token (default `5M`) |
| `quarkus.oidc.token.refresh-token-time-skew` | duration | Refresh should happen before token expiry (default none) |
| `quarkus.oidc.token.refresh-token-cache-time-to-live` | `5S` | The provider accepts a refresh token only once, and requests arrive in parallel (default `0S`) |
| `quarkus.oidc.token-state-manager.strategy` | `keep-all-tokens`, `id-refresh-tokens`, `id-token` | Web-app session cookies should store fewer tokens (default `keep-all-tokens`) |
| `quarkus.oidc.token-state-manager.split-tokens` | `true` | Cookie size might exceed browser limits (default `false`) |
| `quarkus.oidc.token-state-manager.encryption-secret` | 32+ char secret | Session cookie encryption must be stable across nodes (default derived or random) |
| `quarkus.oidc.logout.path` | `/logout` | User-initiated logout should be enabled (default none) |
| `quarkus.oidc.logout.post-logout-path` | `/welcome.html` | User should return to a local page after logout (default none) |
| `quarkus.oidc.logout.post-logout-uri-param` | `returnTo` | Provider uses a non-standard post-logout parameter name (default `post_logout_redirect_uri`) |
| `quarkus.oidc.logout.backchannel.path` | `/back-channel-logout` | Provider should force logout through back-channel calls (default none) |
| `quarkus.oidc.<tenant>.tenant-paths` | `/api/b,/api/b/*` | Static tenant selected by request path (default none). For the default tenant, set `quarkus.oidc.tenant-paths=/*`, see [patterns.md](./patterns.md#pattern-secure-multiple-tenants) |
| `quarkus.oidc.resolve-tenants-with-issuer` | `true` | Service or hybrid tenant selected from JWT `iss` (default `false`) |
| `quarkus.keycloak.policy-enforcer.enabled` | `true` | Keycloak Authorization Services enforces resource permissions (default `false`) (build time) |
| `quarkus.oidc.devservices.enabled` | `true` | Use OIDC Dev Services instead of Keycloak (build time; default enabled when Docker and Podman are unavailable) |

## Minimal bearer-token service

```properties
%prod.quarkus.oidc.auth-server-url=https://idp.example.com/realms/acme
%prod.quarkus.oidc.token.audience=${quarkus.oidc.client-id}
quarkus.oidc.client-id=inventory-service
quarkus.oidc.application-type=service
```

The provider URL and the audience check are in the production profile. In dev mode and tests, Keycloak Dev Services provide the server, and their tokens have no `aud` claim.

## Minimal code-flow web app

```properties
%prod.quarkus.oidc.auth-server-url=https://idp.example.com/realms/acme
%prod.quarkus.oidc.credentials.secret=${OIDC_CLIENT_SECRET}
%prod.quarkus.oidc.authentication.state-secret=${OIDC_STATE_SECRET}
quarkus.oidc.client-id=frontend
quarkus.oidc.application-type=web-app
quarkus.oidc.authentication.pkce-required=true
```

## Manual endpoint configuration

```properties
quarkus.oidc.auth-server-url=https://idp.example.com/realms/acme
quarkus.oidc.discovery-enabled=false
quarkus.oidc.authorization-path=/protocol/openid-connect/auth
quarkus.oidc.token-path=/protocol/openid-connect/token
quarkus.oidc.jwks-path=/protocol/openid-connect/certs
quarkus.oidc.user-info-path=/protocol/openid-connect/userinfo
quarkus.oidc.introspection-path=/protocol/openid-connect/token/introspect
quarkus.oidc.end-session-path=/protocol/openid-connect/logout
```

## Role mapping from custom claims

Quarkus reads the roles from the `groups` claim. If the token has none, it reads the Keycloak claims `realm_access/roles` and `resource_access/<client-id>/roles`. So Keycloak needs no setting. For another provider, set the path:

```properties
quarkus.oidc.roles.role-claim-path=app/roles
```

- A slash separates nested claims. This path reads `{"app": {"roles": ["admin"]}}`. Put a claim name that contains slashes in double quotes, for example `"https://acme.example.com/roles"`.
- With an explicit path, Quarkus reads only that claim. `realm_access/roles` therefore breaks tests with Keycloak Dev Services, because their tokens carry the roles in `groups`.
- A `web-app` reads the ID token. If only the access token has the roles, set `quarkus.oidc.roles.source=accesstoken`.

## UserInfo-backed roles

```properties
quarkus.oidc.authentication.user-info-required=true
quarkus.oidc.roles.source=userinfo
quarkus.oidc.roles.role-claim-path=groups/roles
```

## Session refresh and cookie sizing

These settings and the logout settings below need `application-type` `web-app` or `hybrid`. In a `service` application, the start fails with `property can only be enabled for WEB_APP application types`.

```properties
quarkus.oidc.token.refresh-expired=true
quarkus.oidc.authentication.session-age-extension=30M
quarkus.oidc.token.refresh-token-time-skew=1M
quarkus.oidc.token-state-manager.strategy=id-refresh-tokens
quarkus.oidc.token-state-manager.split-tokens=true
%prod.quarkus.oidc.token-state-manager.encryption-secret=${OIDC_STATE_SECRET}
```

## Logout flow

```properties
quarkus.oidc.logout.path=/logout
quarkus.oidc.logout.post-logout-path=/welcome.html
quarkus.oidc.logout.clear-site-data=cache,cookies
quarkus.oidc.authentication.cookie-path=/
```

Only for providers that do not follow the RP-initiated logout specification, such as Auth0:

```properties
quarkus.oidc.end-session-path=v2/logout
quarkus.oidc.logout.post-logout-uri-param=returnTo
quarkus.oidc.logout.extra-params.client_id=${quarkus.oidc.client-id}
```

## Multitenancy

```properties
quarkus.oidc.reports.auth-server-url=https://idp.example.com/realms/reports
quarkus.oidc.reports.client-id=reports-api
quarkus.oidc.reports.credentials.secret=${REPORTS_SECRET}
quarkus.oidc.hr.auth-server-url=https://idp.example.com/realms/hr
quarkus.oidc.hr.client-id=hr-api
quarkus.oidc.hr.credentials.secret=${HR_SECRET}
quarkus.oidc.hr.tenant-paths=/api/hr,/api/hr/*
quarkus.oidc.resolve-tenants-with-issuer=true
```

## Introspection and caching

```properties
quarkus.oidc.introspection-credentials.name=introspection-client
quarkus.oidc.introspection-credentials.secret=${INTROSPECTION_SECRET}
quarkus.oidc.token-cache.max-size=1000
quarkus.oidc.token-cache.time-to-live=5M
```

Set the introspection credentials only when they differ from the client credentials.

## Well-known and OAuth2-only providers

```properties
quarkus.oidc.provider=github
quarkus.oidc.client-id=${GITHUB_CLIENT_ID}
quarkus.oidc.credentials.secret=${GITHUB_CLIENT_SECRET}
quarkus.oidc.token-cache.max-size=1000
```

For a manually configured OAuth2 provider without ID tokens, set `quarkus.oidc.authentication.id-token-required=false` and either configure `introspection-path` or set `quarkus.oidc.token.verify-access-token-with-user-info=true` with `quarkus.oidc.user-info-path`.

## Dev Services

Keycloak starts automatically in dev and test mode when `quarkus.oidc.auth-server-url` is not set. The generated realm has the client from `quarkus.oidc.client-id` and two users: `alice` with the roles `admin` and `user`, and `bob` with the role `user`. The password is the user name.

Define other users, or import your own realm:

```properties
quarkus.keycloak.devservices.users.erin=erin
quarkus.keycloak.devservices.roles.erin=manager

# or
quarkus.keycloak.devservices.realm-path=quarkus-realm.json
```

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.keycloak.devservices.enabled` | `true` | The Keycloak container must not start (build time) |
| `quarkus.keycloak.devservices.image-name` | - | Pin the Keycloak version, or use an internal registry (build time) |
| `quarkus.keycloak.devservices.realm-path` | - | Import one or more realm files (build time) |
| `quarkus.keycloak.devservices.users."name"` | - | Replace the users `alice` and `bob`. The value is the password (build time) |
| `quarkus.keycloak.devservices.roles."user"` | - | Set the roles of a user (build time) |
| `quarkus.keycloak.devservices.shared` | `true` | Applications in dev mode must not share one container (build time) |
| `quarkus.keycloak.devservices.port` | - | The container needs a fixed port (build time) |

`quarkus.oidc.devservices.enabled=true` selects the lightweight OIDC server instead of Keycloak. It is the default when neither Docker nor Podman is available.

## Diagnostics logging

```properties
quarkus.log.category."io.quarkus.oidc.runtime.OidcProvider".level=TRACE
quarkus.log.category."io.quarkus.oidc.runtime.OidcProvider".min-level=TRACE
quarkus.log.category."io.quarkus.oidc.runtime.OidcRecorder".level=TRACE
quarkus.log.category."io.quarkus.oidc.runtime.OidcRecorder".min-level=TRACE
```

## See Also

- [`./api.md`](./api.md) - runtime APIs tied to these properties
- [`./gotchas.md`](./gotchas.md) - common property mistakes
- [`../configuration/configuration.md`](../configuration/configuration.md) - profile and property organization guidance
