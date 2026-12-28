# Quarkus Security OIDC Gotchas

Common OIDC pitfalls, symptoms, and fixes.

## Application type and flow selection

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Browser request gets `401` instead of login redirect | `quarkus.oidc.application-type=service` is used for a web app | Switch to `web-app` or `hybrid` |
| Bearer-token API starts redirecting to the login page | `web-app` or `hybrid` mode is used for the API paths | Use a separate `service` tenant for them, see [patterns.md](./patterns.md#pattern-combine-browser-login-and-bearer-token-apis) |
| Endless redirects between the application and the provider | A path of a `hybrid` application is limited to `auth-mechanism=bearer` | Same fix |
| A `fetch` call fails in the browser after the session has ended | The call is redirected to the provider, and the browser blocks the response | Answer scripts with `499`, see [patterns.md](./patterns.md#pattern-call-protected-endpoints-from-scripts-in-a-page) |

## Provider and endpoint configuration

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Startup or first auth request fails against the provider | Discovery is disabled but required endpoint paths were not set | Configure `authorization-path`, `token-path`, `jwks-path`, and other needed paths |
| Logout works locally but not at the provider | Provider does not expose or accept the default end-session contract | Configure `quarkus.oidc.end-session-path` and provider-specific logout params |
| Redirect URI mismatch at login | Provider expects one fixed callback URL | Set `quarkus.oidc.authentication.redirect-path` and register it with the provider |
| Error or session-expired redirect loops into authentication | The target page is protected | Make the `authentication.error-path` and `authentication.session-expired-path` endpoints public |
| Keycloak Dev Services does not start | `quarkus.oidc.auth-server-url` is set in the active profile | Prefix the production URL with `%prod.` or disable Dev Services |

## Token validation and claims

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Valid-looking token is rejected with issuer errors | Discovered issuer URL differs from token `iss` | Align provider external URL or set `quarkus.oidc.token.issuer` explicitly |
| Token from another client is accepted unexpectedly | The audience of bearer tokens is not checked by default. `quarkus.oidc.client-id` does not change that, it counts only for ID tokens | Set `quarkus.oidc.token.audience`, for example to `${quarkus.oidc.client-id}` |
| 401, and the log shows `No Audience (aud) claim present` | `quarkus.oidc.token.audience` is set, but the token has no `aud` claim. Keycloak adds the claim only with an audience mapper, and Dev Services tokens have none | Add an audience mapper at the provider, and set the audience check under `%prod.` |
| Role-based checks always fail | The token has the roles in another claim than `groups`, `realm_access/roles`, or `resource_access/<client-id>/roles` | Set `quarkus.oidc.roles.role-claim-path`. See [configuration.md](./configuration.md#role-mapping-from-custom-claims) |
| Role checks work with the real Keycloak and fail with 403 in tests | `role-claim-path=realm_access/roles` is set, but the tokens from Keycloak Dev Services carry the roles in `groups` | Remove the setting. Quarkus finds both without it |
| Web app can log in but role checks still fail | Roles are in the access token, not the ID token | Set `quarkus.oidc.roles.source=accesstoken` |
| A `Validator`, `TokenCertificateValidator`, `OidcRequestFilter`, `OidcResponseFilter`, or `OidcRedirectFilter` bean is never called. Tokens that the validator should reject are accepted | ArC removed the bean at build time, because nothing injects it | Add `@Unremovable` (`io.quarkus.arc`) to the class, and test a token that must be rejected |

## UserInfo and introspection costs

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Every request becomes slower after enabling profile lookups | `UserInfo` or introspection adds remote calls on each request | Set `token-cache.max-size` to a positive value (default `0` disables caching) and tune `token-cache.time-to-live` |
| Opaque tokens always fail | Introspection endpoint is missing or not authenticated correctly | Configure `quarkus.oidc.introspection-path` and any required introspection credentials |
| JWT validation unexpectedly depends on remote introspection | Default fallback to introspection is still enabled | Disable it with `quarkus.oidc.token.allow-jwt-introspection=false` if appropriate |

## Web-app sessions and cookies

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Users are asked to log in again too often | ID token expires and session refresh is disabled | Set `quarkus.oidc.token.refresh-expired=true` and tune session age |
| Users return after inactivity and are treated as brand new | Session cookie expired before refresh could happen | Increase `quarkus.oidc.authentication.session-age-extension` reasonably |
| Login works on one pod but not another | Session-cookie encryption key differs across nodes | Set a stable `quarkus.oidc.token-state-manager.encryption-secret` |
| A public page redirects to the login | The browser still sends an expired session cookie, and proactive authentication checks it on every path | Set `quarkus.http.auth.proactive=false` (build time), and do not use `SecurityIdentity` on that page |
| After the ID token has expired, some requests of a page are redirected to the login | The provider accepts a refresh token only once, and parallel requests use the same one | Set `quarkus.oidc.token.refresh-token-cache-time-to-live=5S` |
| Startup fails with `Access token is required to check the roles but DefaultTokenStateManager is configured to not keep the access token` | `quarkus.oidc.roles.source=accesstoken` together with the strategy `id-refresh-tokens` or `id-token` | Keep all tokens, or let the provider put the roles into the ID token |
| A proxy rejects requests because the headers are too large | The session cookies carry all tokens. Quarkus splits them into chunks, but the browser sends all of them | Use `id-refresh-tokens`, or DB/Redis token state |

## Multitenancy

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `/items/hr` gets `401`, or accepts tokens of the tenant `hr` | Any path segment that equals a tenant ID selects that tenant, even when it has its own `tenant-paths` | Set `quarkus.oidc.tenant-paths=/*` for the default tenant. More specific paths of other tenants still win |
| A token of the default tenant opens a path of another tenant, for example with `//tenant-c/data` or `/tenant-c;x/data` | Your `TenantConfigResolver` or `TenantResolver` compares the raw `request().path()`, or `normalizedPath()` with its matrix parameters | Use `tenant-paths`, or compare the path as shown in [api.md](./api.md#resolve-tenants-dynamically) |
| `@Tenant` on an endpoint has no effect, and the default tenant checks the token | Proactive authentication is on by default. It runs before Quarkus knows the endpoint | Set `quarkus.http.auth.proactive=false` (build time) |
| Build fails with `annotation is only supported when proactive authentication is disabled` | An endpoint has `@AuthenticationContext` | Set `quarkus.http.auth.proactive=false` (build time) |
| `401` for a path with an encoded semicolon (`%3B`) or a doubly encoded character (`%2574`) in the part that selects the tenant | Quarkus rejects a path that leads to different tenants when it is decoded once and completely | Nothing for normal clients. Plain matrix parameters (`/api/hr;v=1`) and encoded characters work |
| Opening a page of one web-app tenant logs the user out of another one, or `OidcSession` reports the wrong tenant | All tenants use the cookie path `/` | Set a distinct `authentication.cookie-path` per web-app tenant |

## Web-app logout behavior

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Logout endpoint loops back into authentication | Logout or post-logout page is still protected | Make logout target pages public where required |
| Logout removes the user from the whole identity provider unexpectedly | RP-initiated logout was used but local app-only logout was intended | Use `OidcSession.logout()` for local logout |
| The user is logged in again right after a local logout | The session at the provider is still open | Use `quarkus.oidc.logout.path` to log out there too |
| Post-logout redirect is rejected by the provider | Redirect URI is not registered or the provider expects a different parameter name | Register the URI and align `logout.post-logout-uri-param` with the provider |
| Back-channel logout token is rejected | The provider logout token has no `exp` claim | Set `quarkus.oidc.token.age` |
| Users must log in again every few seconds after `token.age` was set | The limit applies to every token of the tenant, including the ID token in the session | Use a value that is at least as long as the ID token lifetime |

## See Also

- [`./configuration.md`](./configuration.md) - property fixes for these failures
- [`./patterns.md`](./patterns.md) - recommended implementation baselines
- [`../web-rest/gotchas.md`](../web-rest/gotchas.md) - HTTP and endpoint-level troubleshooting
