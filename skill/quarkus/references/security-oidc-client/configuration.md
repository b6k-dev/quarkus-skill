# Quarkus Security OIDC Client Configuration Reference

Use this file for high-value OIDC client, authentication, refresh, propagation, registration, and admin client settings that matter in outbound service calls.

## High-value OIDC client properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.oidc-client.auth-server-url` | none | The token endpoint should be discovered from the provider metadata |
| `quarkus.oidc-client.discovery-enabled` | `true` | Discovery is unavailable or you want to configure the token endpoint directly |
| `quarkus.oidc-client.token-path` | discovered | The token endpoint must be given explicitly as a relative path or full URL |
| `quarkus.oidc-client.client-id` | none | The outbound client identity must be declared |
| `quarkus.oidc-client.credentials.secret` | none | Shared-secret client authentication is used |
| `quarkus.oidc-client.credentials.client-secret.method` | none | A non-default secret method such as `post` or `post-jwt` is required; defaults to `basic` when a secret is configured |
| `quarkus.oidc-client.credentials.jwt.source` | `client` | JWT bearer (`bearer`) or SPIFFE JWT-SVID (`spiffe-jwt`) assertions are used |
| `quarkus.oidc-client.credentials.jwt.token-path` | none | A JWT bearer or SPIFFE token should be loaded from a file |
| `quarkus.oidc-client.credentials.jwt.signature-algorithm` | none | The signing algorithm must differ from the `RS256` default |
| `quarkus.oidc-client.credentials.for-all-endpoints` | `false` | Discovery or JWKS endpoints need client credentials; only `basic` or JWT bearer header authentication works |
| `quarkus.oidc-client.grant.type` | `client` | You need `password`, `code`, `exchange`, `jwt`, `refresh`, `ciba`, or another non-default grant |
| `quarkus.oidc-client.scopes` | none | The token must include explicit scopes |
| `quarkus.oidc-client.refresh-token-time-skew` | none | Quarkus should refresh shortly before expiry instead of waiting for a near-dead token |
| `quarkus.oidc-client.refresh-interval` | none | Filter-managed tokens should refresh asynchronously in the background |
| `quarkus.oidc-client.access-token-expires-in` | none | The provider sends no `expires_in`, and the token is not a JWT with an `exp` claim |
| `quarkus.oidc-client.revoke-path` | none | The revocation endpoint is not discovered or must be customized |
| `quarkus.oidc-client.tls.tls-configuration-name` | none | The client must use a named TLS configuration, for example for mTLS |
| `quarkus.oidc-client.health.enabled` | `false` | A readiness health check should validate the provider connection; requires discovery (build time) |

## Minimal service-to-service configuration

```properties
%prod.quarkus.oidc-client.auth-server-url=https://idp.example.com/realms/acme
%prod.quarkus.oidc-client.client-id=inventory-service
%prod.quarkus.oidc-client.credentials.secret=${OIDC_CLIENT_SECRET}
%prod.quarkus.oidc-client.scopes=inventory.read
```

The grant is `client_credentials` unless you set `grant.type`. In dev and test, Dev Services start Keycloak and configure the default client, so keep these values under `%prod.`.

## Client authentication with mTLS

```properties
%prod.quarkus.oidc-client.auth-server-url=https://idp.example.com/realms/acme
%prod.quarkus.oidc-client.client-id=inventory-service
%prod.quarkus.oidc-client.tls.tls-configuration-name=oidc-client

%prod.quarkus.tls.oidc-client.key-store.p12.path=/etc/certs/client-keystore.p12
%prod.quarkus.tls.oidc-client.key-store.p12.password=${KEYSTORE_PASSWORD}
%prod.quarkus.tls.oidc-client.trust-store.p12.path=/etc/certs/client-truststore.p12
%prod.quarkus.tls.oidc-client.trust-store.p12.password=${TRUSTSTORE_PASSWORD}
```

For secrets, private keys, and JWT files, see [api.md](./api.md#client-authentication).

## Disable discovery and set the token endpoint directly

```properties
%prod.quarkus.oidc-client.auth-server-url=https://idp.example.com/realms/acme
%prod.quarkus.oidc-client.discovery-enabled=false
%prod.quarkus.oidc-client.token-path=/protocol/openid-connect/token
```

You can also set `quarkus.oidc-client.token-path` to a full URL when discovery and `auth-server-url` are not useful.

## Named clients

```properties
%prod.quarkus.oidc-client.inventory.auth-server-url=https://idp.example.com/realms/acme
%prod.quarkus.oidc-client.inventory.client-id=inventory-service
%prod.quarkus.oidc-client.inventory.credentials.secret=${INVENTORY_SECRET}
%prod.quarkus.oidc-client.inventory.scopes=inventory.read

%prod.quarkus.oidc-client.payments.auth-server-url=https://idp.example.com/realms/acme
%prod.quarkus.oidc-client.payments.client-id=payments-service
%prod.quarkus.oidc-client.payments.credentials.secret=${PAYMENTS_SECRET}
%prod.quarkus.oidc-client.payments.scopes=payments.write
```

- `quarkus.oidc-client.<name>.*` defines a named outbound client. Use one per downstream when scopes, audiences, or credentials differ.
- `%prod.quarkus.oidc-client.client-enabled=false` disables the unnamed default client, so that every caller must name its client.

In dev and test, the Keycloak Dev Service starts too, but it configures only the default client. Point the named clients at the same container:

```properties
%dev,test.quarkus.oidc-client.inventory.auth-server-url=${quarkus.oidc-client.auth-server-url}
%dev,test.quarkus.oidc-client.inventory.client-id=quarkus-app
%dev,test.quarkus.oidc-client.inventory.credentials.secret=secret
```

`quarkus-app` and `secret` are the client that the Dev Service creates. If you do not want the container, set `quarkus.keycloak.devservices.enabled=false`; settings of named clients do not stop it.

## Password grant for user-bound outbound calls

```properties
%prod.quarkus.oidc-client.grant.type=password
%prod.quarkus.oidc-client.grant-options.password.username=alice
%prod.quarkus.oidc-client.grant-options.password.password=${ALICE_PASSWORD}
```

Use this only for narrowly justified legacy or machine-driven flows; it is not the normal service-to-service default.

## Token refresh behavior

```properties
quarkus.oidc-client.refresh-token-time-skew=30S
quarkus.oidc-client.refresh-interval=1M
quarkus.oidc-client.access-token-expires-in=10M
```

- `refresh-token-time-skew` refreshes slightly early to reduce avoidable `401` races.
- `refresh-interval` helps filter-managed tokens refresh off the request path.
- `access-token-expires-in` is needed only when the provider sends no `expires_in` and the token is not a JWT with an `exp` claim. Without it, Quarkus never replaces such a token.

## REST client OIDC filter settings

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.rest-client-oidc-filter.client-name` | none | A reactive REST client should use a named OIDC client instead of the default (build time) |
| `quarkus.rest-client-oidc-filter.refresh-on-unauthorized` | `false` | The filter should refresh the token after a downstream `401` (build time). The request that got the `401` still fails; the next request uses the new token |

## Token propagation and exchange settings

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.rest-client-oidc-token-propagation.enabled` | `true` | The propagation filter should be disabled globally (build time) |
| `quarkus.rest-client-oidc-token-propagation.exchange-token` | `false` | The incoming token should be exchanged before forwarding (build time) |
| `quarkus.rest-client-oidc-token-propagation.client-name` | none | Token exchange should use a named OIDC client (build time) |
| `quarkus.rest-client-oidc-token-propagation.enabled-during-authentication` | `false` | Propagation is needed during `SecurityIdentity` augmentation (build time) |

## Exchange-token setup for multi-hop calls

```properties
%prod.quarkus.oidc-client.ledger-exchange.auth-server-url=https://idp.example.com/realms/acme
%prod.quarkus.oidc-client.ledger-exchange.client-id=service-a
%prod.quarkus.oidc-client.ledger-exchange.credentials.secret=${SERVICE_A_SECRET}
%prod.quarkus.oidc-client.ledger-exchange.grant.type=exchange
%prod.quarkus.oidc-client.ledger-exchange.grant-options.exchange.audience=ledger-api
```

Use this when service A must call service B on behalf of a user, but service B should receive a token minted for service B rather than the original caller token. Then choose where the exchange applies:

- One REST client: `@AccessToken(exchangeTokenClient = "ledger-exchange")` on the interface.
- Every client with a plain `@AccessToken`:

  ```properties
  quarkus.rest-client-oidc-token-propagation.client-name=ledger-exchange
  quarkus.rest-client-oidc-token-propagation.exchange-token=true
  ```

## Dynamic client registration

The `quarkus-oidc-client-registration` extension is experimental.

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.oidc-client-registration.enabled` | `true` | The registration extension should be disabled (build time) |
| `quarkus.oidc-client-registration.auth-server-url` | none | The registration endpoint is discovered from provider metadata |
| `quarkus.oidc-client-registration.metadata.client-name` | none | The registered client needs a human-readable name |
| `quarkus.oidc-client-registration.metadata.redirect-uri` | none | The registered client needs an allowed redirect URI |
| `quarkus.oidc-client-registration.register-early` | `true` | Registration should wait until first use to avoid duplicates after a restart |
| `quarkus.oidc-client-registration.initial-token` | none | The provider requires an initial registration access token |

Named registrations use `quarkus.oidc-client-registration.<name>.*`.

## Keycloak admin client

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.keycloak.admin-client.enabled` | `true` | Injection of `org.keycloak.admin.client.Keycloak` should be disabled (build time) |
| `quarkus.keycloak.admin-client.server-url` | none | The Keycloak URL is known and not supplied by Dev Services |
| `quarkus.keycloak.admin-client.realm` | `master` | The admin client targets another realm |
| `quarkus.keycloak.admin-client.client-id` | `admin-cli` | The admin client authenticates as another client |
| `quarkus.keycloak.admin-client.grant-type` | `password` | The admin client should use `client-credentials` |
| `quarkus.keycloak.admin-client.client-secret` | none | The `client-credentials` grant needs a secret |
| `quarkus.keycloak.admin-client.username` | `admin` | The `password` grant needs another user |
| `quarkus.keycloak.admin-client.password` | `admin` | The `password` grant needs another password |
| `quarkus.keycloak.admin-client.tls-configuration-name` | none | The admin client needs a named TLS configuration |
