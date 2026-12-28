# Quarkus Security OIDC Usage Patterns

Use these patterns for repeatable bearer-token and authorization-code-flow implementation workflows.

## Pattern: Protect a service API with bearer tokens

When to use:

- A frontend, CLI, or another service calls your API with `Authorization: Bearer ...`.

Configuration:

```properties
%prod.quarkus.oidc.auth-server-url=https://idp.example.com/realms/acme
%prod.quarkus.oidc.token.audience=${quarkus.oidc.client-id}
quarkus.oidc.client-id=orders-api
quarkus.oidc.application-type=service
```

Endpoint:

```java
import io.quarkus.security.Authenticated;
import jakarta.annotation.security.RolesAllowed;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/orders")
@Authenticated
class OrderResource {
    @GET
    @RolesAllowed("user")
    public String list() {
        return "orders";
    }
}
```

## Pattern: Protect a server-rendered web app with code flow

When to use:

- Quarkus serves HTML pages and should redirect users to log in.

Configuration:

```properties
%prod.quarkus.oidc.auth-server-url=https://idp.example.com/realms/acme
%prod.quarkus.oidc.credentials.secret=${OIDC_CLIENT_SECRET}
quarkus.oidc.client-id=frontend
quarkus.oidc.application-type=web-app
quarkus.oidc.authentication.pkce-required=true
```

- Use `@Authenticated` on protected endpoints and inject `@IdToken JsonWebToken` when you need the logged-in user identity.
- By default, Keycloak puts realm roles only into the access token. For `@RolesAllowed`, add `quarkus.oidc.roles.source=accesstoken`.

## Pattern: Call protected endpoints from scripts in a page

When to use:

- A page of the `web-app` loads data with `fetch`, and the session can end while the page is open.

By default, such a call is redirected to the login page of the provider, and the browser blocks that response. Let Quarkus answer with status `499` instead:

```properties
quarkus.oidc.authentication.java-script-auto-redirect=false
```

```javascript
const response = await fetch('/orders', { headers: { 'X-Requested-With': 'JavaScript' } });
if (response.status === 499) {
    window.location.reload();
}
```

- The reload starts the normal login. Quarkus recognizes the call by the header.
- For a library that sends its own header, such as `HX-Request`, implement `io.quarkus.oidc.JavaScriptRequestChecker` as an `@ApplicationScoped` bean.

## Pattern: Combine browser login and bearer-token APIs

When to use:

- One Quarkus app serves browser pages and also exposes token-authenticated APIs.

Use two tenants: the default one for the pages, and a `service` tenant for the API paths:

```properties
quarkus.oidc.client-id=frontend
quarkus.oidc.application-type=web-app
quarkus.oidc.tenant-paths=/*
%prod.quarkus.oidc.auth-server-url=https://idp.example.com/realms/acme
%prod.quarkus.oidc.credentials.secret=${OIDC_CLIENT_SECRET}

quarkus.oidc.api.client-id=orders-api
quarkus.oidc.api.application-type=service
quarkus.oidc.api.tenant-paths=/api/*
quarkus.oidc.api.auth-server-url=${quarkus.oidc.auth-server-url}
%prod.quarkus.oidc.api.token.audience=${quarkus.oidc.api.client-id}
```

- A call to `/api/*` without a token gets `401`, and the browser session does not open the API.
- `tenant-paths=/*` for the default tenant is required. Without it, any path segment `api` selects the `api` tenant. The page `/docs/api` then answers the browser with `401` and accepts API tokens.
- If the same paths must accept both, set `quarkus.oidc.application-type=hybrid` and use one tenant. A request without a token and without a session is then redirected to the login, also on API paths.
- Do not limit a path of a `hybrid` application to `auth-mechanism=bearer`. A browser on that path is redirected between the application and the provider without end.

## Pattern: Map roles from non-standard claims

When to use:

- The provider does not expose roles in `groups` or Keycloak-style claims.

Configuration:

```properties
quarkus.oidc.roles.source=accesstoken
quarkus.oidc.roles.role-claim-path=groups/roles
```

If claims are still not enough, add roles in a `SecurityIdentityAugmentor`.

## Pattern: Use UserInfo only when it adds value

When to use:

- ID/access tokens do not contain enough profile data or roles.

Configuration:

```properties
quarkus.oidc.authentication.user-info-required=true
quarkus.oidc.roles.source=userinfo
quarkus.oidc.token-cache.max-size=1000
quarkus.oidc.token-cache.time-to-live=5M
```

Cache `UserInfo` or introspection results when every request would otherwise cause remote calls.

## Pattern: Make web-app sessions survive token expiry

When to use:

- Short-lived ID tokens should not force frequent full re-login.

Configuration:

```properties
quarkus.oidc.token.refresh-expired=true
quarkus.oidc.authentication.session-age-extension=30M
quarkus.oidc.token.refresh-token-time-skew=1M
```

`session-age-extension` is the time after the end of the ID token in which the session can still be renewed.

If the provider accepts a refresh token only once, also set `quarkus.oidc.token.refresh-token-cache-time-to-live=5S`. A page often sends several requests at the same time. Without the cache they all use the same refresh token, and all but one are redirected to the login.

## Pattern: Keep session cookies smaller

When to use:

- JWT-heavy ID, access, and refresh tokens make cookies too large.

Configuration:

```properties
quarkus.oidc.token-state-manager.strategy=id-refresh-tokens
quarkus.oidc.token-state-manager.split-tokens=true
%prod.quarkus.oidc.token-state-manager.encryption-secret=${OIDC_STATE_SECRET}
```

- `id-refresh-tokens` drops the access token. An injected `AccessTokenCredential` is empty then, and `quarkus.oidc.roles.source=accesstoken` stops the start.
- `split-tokens` stores each token in its own cookie. Quarkus also splits a cookie above 4 KB into chunks by itself.

Use DB or Redis token state management when cookie size or multi-node state becomes problematic. Add `quarkus-oidc-db-token-state-manager` plus one reactive SQL client and set `quarkus.datasource.reactive.url`, or add `quarkus-oidc-redis-token-state-manager` with the default Redis client.

## Pattern: Add logout to a web app intentionally

When to use:

- Users need either provider logout or application-local logout.

Configuration:

```properties
quarkus.oidc.logout.path=/logout
quarkus.oidc.logout.post-logout-path=/welcome.html
quarkus.oidc.logout.backchannel.path=/back-channel-logout

quarkus.http.auth.permission.logout.paths=/logout
quarkus.http.auth.permission.logout.policy=authenticated
quarkus.http.auth.permission.public.paths=/welcome.html
quarkus.http.auth.permission.public.policy=permit
```

- The logout path starts provider RP-initiated logout and must require authentication. The post-logout page must be public.
- Register the back-channel URL at the provider. It ends local sessions when the user logs out elsewhere.
- Use `OidcSession.logout()` for local logout when you do not want single sign-out at the provider. The user stays logged in there, so the next protected page starts a new session without asking for a password.
- A logout removes the cookie from the browser. A copy of the cookie still works until its ID token expires, so keep that lifetime short.

## Pattern: Secure multiple tenants

When to use:

- One app authenticates users or services from several realms or providers.

```properties
quarkus.oidc.resolve-tenants-with-issuer=true
quarkus.oidc.hr.auth-server-url=https://idp.example.com/realms/hr
quarkus.oidc.hr.client-id=hr-api
quarkus.oidc.hr.credentials.secret=${HR_SECRET}
quarkus.oidc.hr.tenant-paths=/api/hr,/api/hr/*
```

Choose the simplest mechanism that fits:

- Bearer tokens from several known issuers: `resolve-tenants-with-issuer`, no code needed. Tokens of every tenant are then valid on all paths without `tenant-paths`. To separate the data, read the tenant with `identity.getAttribute("tenant-id")` (`Default` for the default tenant).
- Tenant follows from the URL: `tenant-paths` for every tenant, with `quarkus.oidc.tenant-paths=/*` for the default one. More specific paths win.
- Tenant id depends on the request in another way: `TenantResolver`.
- Tenants are created at runtime, for example from a database: `TenantConfigResolver`. See [`./api.md`](./api.md).

Any path segment that equals a tenant ID selects that tenant, even when the tenant has its own `tenant-paths`: `/items/hr` accepts tokens of `hr`. `tenant-paths=/*` for the default tenant turns this off. It also turns off `resolve-tenants-with-issuer`, because Quarkus checks paths first.

Give each `web-app` tenant with its own paths a distinct `quarkus.oidc.<tenant>.authentication.cookie-path`, for example `/hr`. With the default path `/`, opening a page of one tenant ends the session of the other.

## Pattern: Require a stronger authentication level

When to use:

- A sensitive endpoint needs a specific ACR or fresh authentication while other endpoints do not.

```properties
quarkus.http.auth.proactive=false
```

Annotate the sensitive endpoint with `@AuthenticationContext("myACR")`, see [`./api.md`](./api.md). A bearer client that gets the `insufficient_user_authentication` challenge must re-authenticate and retry with a stronger token.

To demand the level for every endpoint of a tenant, set `quarkus.oidc.token.required-claims.acr=myACR` instead of using the annotation.

## Pattern: Bind access tokens to the client

When to use:

- The provider issues DPoP-bound tokens or mTLS certificate-bound tokens.

DPoP:

```properties
quarkus.oidc.token.authorization-scheme=dpop
```

Quarkus validates the DPoP proof and answers a missing or invalid nonce with `401` and a `DPoP-Nonce` header. Register a `DPoPNonceProvider` bean to supply nonces and reject replayed `jti` values.

mTLS:

```properties
quarkus.oidc.token.binding.certificate=true
quarkus.oidc.tls.tls-configuration-name=oidc-client-tls
quarkus.http.tls-configuration-name=oidc-server-mtls
quarkus.http.ssl.client-auth=required
```

Configure both TLS registry entries with keystores and truststores, in every profile that has these settings. Without them, the application does not start. Without `client-auth` (default `none`, build time) the server never asks for a client certificate and rejects every token. Set `quarkus.http.auth.inclusive=true` only when the endpoint also needs the separate mTLS identity.

## Pattern: Centralize authorization in Keycloak

When to use:

- Keycloak Authorization Services owns resource permissions and scopes.

Add `quarkus-keycloak-authorization`; it extends `quarkus-oidc`:

```properties
quarkus.keycloak.policy-enforcer.enabled=true
quarkus.keycloak.policy-enforcer.paths.1.paths=/api/protected
quarkus.keycloak.policy-enforcer.paths.1.methods.get.method=GET
quarkus.keycloak.policy-enforcer.paths.1.methods.get.scopes=read
```

The policy enforcer matches request paths to Keycloak resources; permissions arrive in the `SecurityIdentity` `permissions` attribute. Check scopes with `identity.checkPermission(...)` or `@PermissionsAllowed("Resource Name:read")`, and inject `AuthzClient` only when the policy enforcer is enabled.

It works with `service` applications by default. For a `web-app`, also set `quarkus.oidc.roles.source=accesstoken`. For public paths, define a `quarkus.http.auth.permission.*.policy=permit` HTTP policy or set `quarkus.keycloak.policy-enforcer.paths.1.enforcement-mode=DISABLED` for an uncovered public path.

## Pattern: Configure a well-known or OAuth2-only provider

When to use:

- A social provider preset or an OAuth2 provider without an ID token is needed.

```properties
quarkus.oidc.provider=github
quarkus.oidc.client-id=${GITHUB_CLIENT_ID}
quarkus.oidc.credentials.secret=${GITHUB_CLIENT_SECRET}
quarkus.oidc.token-cache.max-size=1000
quarkus.oidc.token-cache.time-to-live=5M
```

`quarkus.oidc.provider` supplies endpoints, scopes, and client authentication defaults. `quarkus.oidc.authentication.scopes` overrides default scopes, while `authentication.extra-params.scope` adds one.

For an OAuth2-only provider configured manually, set `quarkus.oidc.authentication.id-token-required=false`; validate the access token with `introspection-path` or with `quarkus.oidc.token.verify-access-token-with-user-info=true` and `quarkus.oidc.user-info-path`. `UserInfo` is cached in the internal ID token unless `quarkus.oidc.cache-user-info-in-idtoken=false`.

The lighter `quarkus-elytron-security-oauth2` extension validates opaque bearer tokens by introspection using `quarkus.oauth2.introspection-url`, `quarkus.oauth2.client-id`, and `quarkus.oauth2.client-secret`; roles come from the `scope` claim by default (`quarkus.oauth2.role-claim`, build time).

## See Also

- [`./api.md`](./api.md) - code snippets for these workflows
- [`./configuration.md`](./configuration.md) - key properties used by these patterns
