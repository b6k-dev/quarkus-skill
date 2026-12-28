# Quarkus Security OIDC Client Gotchas

Common outbound token acquisition and propagation pitfalls, symptoms, and fixes.

## Propagation vs acquisition mistakes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Downstream receives no `Authorization` header | The REST client has no `@OidcClientFilter`, `@AccessToken`, or manual header wiring | Put token behavior on the outbound client boundary explicitly |
| A service forwards the caller token through multiple internal hops | Raw bearer propagation was used where token exchange was safer | Exchange the token before forwarding it to downstream services |
| One REST client sometimes sends a service token and sometimes a propagated user token | Acquisition and propagation filters were mixed on the same client | Split into separate client interfaces with one auth strategy each |
| Two outbound tokens are requested per call and one is dropped | `@RegisterProvider(OidcClientRequestReactiveFilter.class)` was combined with `@OidcClientFilter` on the same interface, so both filters acquire a token | Use only `@OidcClientFilter` on the interface |
| Different OIDC clients are needed for different methods of one REST client | Class-level and method-level `@OidcClientFilter` annotations cannot be combined | Leave the interface unannotated and annotate every method that needs a token |
| Token request fails with `a JWT bearer client_assertion is missing` | `credentials.jwt.source=bearer` is set, but `credentials.jwt.token-path` is not, or the file holds no valid JWT with an `exp` claim | Set `token-path` to a current token file. Without a file, override `additionalParameters()` in a custom filter and add `client_assertion` |
| `OIDC server is not available` although the provider runs | The discovery endpoint requires client authentication. By default, Quarkus sends the credentials only to the token endpoint | Set `credentials.for-all-endpoints=true` with `client_secret_basic` or JWT bearer authentication. With a body-based method such as `post`, the application does not start: `Client credentials cannot be sent to all OIDC endpoints` |

## Refresh and expiry surprises

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| After some time every downstream call fails with `401`, and Quarkus never requests a new token | The provider sends no `expires_in`, and the token is not a JWT with an `exp` claim. Quarkus then uses it without a time limit | Set `quarkus.oidc-client.access-token-expires-in` to the lifetime of the token |
| Sporadic downstream `401` errors happen near token expiry | Refresh waits until the token is effectively dead | Add `quarkus.oidc-client.refresh-token-time-skew`; with filter `refresh-on-unauthorized` the request that got the `401` still fails and the next request gets a new token. Add a retry to repeat the failed one, see [patterns.md](./patterns.md#pattern-refresh-the-token-after-a-downstream-401-for-one-rest-client) |
| Requests pause while refreshing under load | Refresh happens on the request path only | Consider `quarkus.oidc-client.refresh-interval` for filter-managed tokens |
| Background refresh never runs for direct client calls | `refresh-interval` applies only to filters and `AbstractTokensProducer` extensions, not `OidcClient#getTokens()` | Use injected `Tokens` or a client filter when background refresh is needed |

## Injected `Tokens`

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `IllegalStateException: The current thread cannot be blocked` from `getAccessToken()` | `Tokens` blocks while it gets the token, and the method runs on the event loop, for example because it returns `Uni` | Use `OidcClient` with `TokensHelper` (see [api.md](./api.md#use-oidcclient-directly)), or make the method blocking |
| `ContextNotActiveException` from `Tokens` | `Tokens` is request-scoped, and the code runs without a request context, for example on a thread of your own `ExecutorService` | Use `OidcClient` with `TokensHelper`, or put `@ActivateRequestContext` on the method |

## Named-client confusion

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| A Keycloak container starts in dev and test, although all named clients are configured | Dev Services look only at the default client | Set `quarkus.keycloak.devservices.enabled=false`, or use the container for the named clients (see [configuration.md](./configuration.md#named-clients)) |
| The wrong credentials or scopes reach a downstream | A default OIDC client is being used accidentally | Use named clients explicitly and disable the default with `client-enabled=false` when that is safer |
| Annotation and config seem to disagree about client choice | Client name is set in both places | Treat the annotation value as the local override and keep one obvious source of truth |

## Grant and boundary mistakes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Service-to-service calls act as a hard-coded user | `password` grant was used for a workload identity problem | Prefer `client` grant for workload-to-workload communication |
| Token exchange is enabled but the provider rejects the request | Required exchange grant options such as audience or requested token use are missing | Configure the right `quarkus.oidc-client.grant-options.exchange.*` or `grant-options.jwt.*` values for that provider |
| Discovery fails in restricted environments | The provider metadata endpoint is unavailable | Disable discovery and configure `token-path` directly |

## Registration, health, and admin client mistakes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Each restart registers a new client, or even two when the settings have no registration name | `register-early` is `true` by default. The unnamed settings are registered twice | Set `register-early=false` and restore from the persisted registration URI and token |
| OIDC client health check reports unknown | `quarkus.oidc-client.health.enabled` is true but discovery is disabled | Keep discovery enabled because the health check uses endpoint discovery |
| Keycloak admin client injection fails | `quarkus.keycloak.admin-client.server-url` is missing and Keycloak Dev Services is not running | Configure `server-url` or create `Keycloak` with `KeycloakBuilder` |
| Keycloak admin client connects as the default admin client unexpectedly | Defaults are realm `master`, client `admin-cli`, user `admin`, and `password` grant | Configure the target realm, client, and credentials, or use the `client-credentials` grant |
