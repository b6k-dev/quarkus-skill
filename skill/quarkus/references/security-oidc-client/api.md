# Quarkus Security OIDC Client API Reference

Use this file for outbound token acquisition and propagation APIs with short, copy-ready examples.

## Extension entry points

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-oidc-client</artifactId>
</dependency>

<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-rest-client-oidc-filter</artifactId>
</dependency>

<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-rest-client-oidc-token-propagation</artifactId>
</dependency>
```

The filter and propagation extensions bring `quarkus-oidc-client` with them, so add only what you use:

- `quarkus-oidc-client`: get tokens in code.
- `quarkus-rest-client-oidc-filter`: a REST client gets its own token for every call.
- `quarkus-rest-client-oidc-token-propagation`: a REST client forwards or exchanges the token of the current user.

## Minimal client-credentials setup

```properties
%prod.quarkus.oidc-client.auth-server-url=https://idp.example.com/realms/acme
%prod.quarkus.oidc-client.client-id=inventory-service
%prod.quarkus.oidc-client.credentials.secret=${OIDC_CLIENT_SECRET}
```

The default grant is `client_credentials`: the service calls under its own identity. In dev and test, Dev Services start Keycloak and set all three properties for the default client, so keep them under `%prod.`.

## Client authentication

Default secret authentication uses `client_secret_basic` through `quarkus.oidc-client.credentials.secret` or `credentials.client-secret.value`. Set `credentials.client-secret.method=post` for `client_secret_post`, or `post-jwt` for the non-standard `client_secret_post_jwt` method used by providers such as Apple, where the secret is a JWT signed using `private_key_jwt` style key settings and Apple-specific `issuer` and `subject` claims.

`private_key_jwt` with a PEM key file (default signature algorithm `RS256`):

```properties
%prod.quarkus.oidc-client.credentials.jwt.key-file=/etc/keys/inventory-private-key.pem
%prod.quarkus.oidc-client.credentials.jwt.signature-algorithm=RS512
```

- `client_secret_jwt`: set `credentials.jwt.secret` (`HS256`).
- Other sources for the private key: `credentials.jwt.key` or `credentials.jwt.key-store-file`.
- Claims of the generated JWT: `credentials.jwt.audience`, `issuer`, `subject`, `token-key-id`, and `claims."claim-name"`.
- mTLS: set `quarkus.oidc-client.tls.tls-configuration-name` to a named TLS configuration with a client keystore and a truststore.
- A JWT that something else issues, such as a Kubernetes service account token: set `credentials.jwt.source=bearer` and `credentials.jwt.token-path` to the file. Quarkus needs an `exp` claim in it. This works for injected clients and for filters. Without a file, pass `client_assertion` to `getTokens(Map.of(...))`, or override `additionalParameters()` in a custom filter.
- SPIFFE JWT-SVID: the same with `credentials.jwt.source=spiffe-jwt`. Quarkus verifies that `sub` starts with `spiffe://`.
- Discovery endpoint behind authentication: set `credentials.for-all-endpoints=true`. The credentials then go to the JWKS endpoint too, and only header-based methods work, such as `client_secret_basic` or JWT bearer.

## Inject `Tokens`

```java
import io.quarkus.oidc.client.Tokens;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class DownstreamAuthHeaderFactory {
    @Inject
    Tokens tokens;

    public String authorization() {
        return "Bearer " + tokens.getAccessToken();
    }
}
```

`Tokens` is the simplest API when you need the current outbound access token and want Quarkus to handle refresh. It has two limits:

- It blocks while it gets a token. Use it on a worker or virtual thread. On the event loop, it fails with `The current thread cannot be blocked`.
- It is request-scoped. Without an active request context, for example on a thread of your own `ExecutorService` or in `QuarkusApplication.run`, it fails with `ContextNotActiveException`.

In both cases, use `OidcClient` with `TokensHelper` as shown below.

## Use `OidcClient` directly

```java
import io.quarkus.oidc.client.OidcClient;
import io.quarkus.oidc.client.Tokens;
import io.quarkus.oidc.client.runtime.TokensHelper;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import java.util.Map;

@ApplicationScoped
public class TokenService {
    @Inject
    OidcClient client;

    private final TokensHelper tokensHelper = new TokensHelper();

    public Uni<String> accessToken() {
        return tokensHelper.getTokens(client)
                .map(tokens -> tokens.getAccessToken());
    }

    public Uni<Tokens> withParameters(Map<String, String> parameters) {
        return client.getTokens(parameters);
    }

    public Uni<Tokens> refresh(String refreshToken) {
        return client.refreshTokens(refreshToken);
    }

    public Uni<Boolean> revoke(String accessToken) {
        return client.revokeAccessToken(accessToken);
    }
}
```

Use `OidcClient` when you need reactive composition or non-default grants such as token exchange.

- `getTokens()` sends a token request on every call. `TokensHelper`, `Tokens`, and the client filters keep the tokens and reuse them until they expire.
- `tokensHelper.getTokens(client, Map.of(), true)` requests a new token at once, for example after a downstream rejected the current one with `401`.
- `quarkus.oidc-client.refresh-interval` works for `Tokens` and the filters, not for direct `getTokens()` calls.
- `refreshTokens` returns a new pair of access and refresh token.
- `revokeAccessToken` uses the discovered revocation endpoint or `quarkus.oidc-client.revoke-path`. It returns `true` when the token is revoked or was already invalid, and `false` when you can retry later.

Set the grant with `quarkus.oidc-client.grant.type`. Some grants need values at runtime, which you pass to `getTokens(Map)`:

| `grant.type` | Runtime parameters |
|--------------|--------------------|
| `client` (default, `client_credentials`) | - |
| `password` | - (user and password come from `grant-options.password.*`) |
| `code` | `code`, `redirect_uri` |
| `exchange` | `subject_token` |
| `jwt` | `assertion` |
| `ciba` | `auth_req_id` |
| `device` | `device_code` |
| `preauthorized-code` | `pre-authorized_code` |
| `refresh` | Only `refreshTokens(...)` works. `getTokens()` throws, so `Tokens` and filters cannot use this grant |

## Attach a token to a REST client manually

```java
import io.smallrye.mutiny.Uni;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.HeaderParam;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@Path("/inventory")
@RegisterRestClient(configKey = "inventory-api")
public interface InventoryClient {
    @GET
    Uni<String> get(@HeaderParam("Authorization") String authorization);
}
```

Manual header passing is useful when token choice is dynamic per call. Like every REST client, this one needs its URL in `quarkus.rest-client.inventory-api.url`; see [../service-communication-rest/README.md](../service-communication-rest/README.md).

## Use the OIDC client filter on a reactive REST client

```java
import io.quarkus.oidc.client.filter.OidcClientFilter;
import io.smallrye.mutiny.Uni;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@Path("/inventory")
@RegisterRestClient(configKey = "inventory-api")
@OidcClientFilter
public interface InventoryClient {
    @GET
    Uni<String> get();
}
```

`@OidcClientFilter` is the usual choice when one outbound client should always send a token from one OIDC client.

The annotation `value` takes precedence over `quarkus.rest-client-oidc-filter.client-name`. Class-level and method-level `@OidcClientFilter` annotations cannot be combined on the same interface; to use different clients per method, leave the interface unannotated and annotate every method that needs a token. A custom filter that overrides `refreshOnUnauthorized()` applies to every method of the interface it is registered on. The request that receives the `401` still fails; the next request uses a new token.

## Select a named OIDC client

```java
import io.quarkus.oidc.client.NamedOidcClient;
import io.quarkus.oidc.client.Tokens;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class PaymentsAuthHeaderFactory {
    @Inject
    @NamedOidcClient("payments")
    Tokens tokens;

    public String authorization() {
        return "Bearer " + tokens.getAccessToken();
    }
}
```

Use named clients when different downstreams need different credentials, scopes, or grant options.

## Propagate the incoming access token

```java
import io.quarkus.oidc.token.propagation.common.AccessToken;
import io.smallrye.mutiny.Uni;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@Path("/reports")
@RegisterRestClient(configKey = "reports-api")
@AccessToken
public interface ReportsClient {
    @GET
    Uni<String> currentUserReport();
}
```

Use propagation only when the downstream should act on behalf of the current caller.

## Exchange a propagated token before forwarding it

```java
import io.quarkus.oidc.token.propagation.common.AccessToken;
import io.smallrye.mutiny.Uni;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@Path("/ledger")
@RegisterRestClient(configKey = "ledger-api")
@AccessToken(exchangeTokenClient = "ledger-exchange")
public interface LedgerClient {
    @GET
    Uni<String> entries();
}
```

This is the safer pattern for multi-hop service calls when the downstream should receive a token minted for that service boundary, not the original caller token.

`@AccessToken` can be placed on both the class and individual methods; the class-level annotation applies to unannotated methods and the method-level annotation, including its `exchangeTokenClient` attribute, applies to annotated methods. The client name in `@AccessToken(exchangeTokenClient=...)` overrides `quarkus.rest-client-oidc-token-propagation.client-name`, and `quarkus.rest-client-oidc-token-propagation.exchange-token` is ignored when that attribute is set. Set `quarkus.rest-client-oidc-token-propagation.enabled-during-authentication=true` when propagation is needed from a `SecurityIdentityAugmentor`; it relies on a duplicated Vert.x context.

## OIDC request and response filters

Register request and response filters as CDI beans and restrict them with `@OidcEndpoint`.

```java
import io.quarkus.arc.Unremovable;
import io.quarkus.oidc.common.OidcEndpoint;
import io.quarkus.oidc.common.OidcEndpoint.Type;
import io.quarkus.oidc.common.OidcRequestFilter;
import io.quarkus.oidc.common.runtime.OidcConstants;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
@Unremovable
@OidcEndpoint(Type.TOKEN)
public class TokenRequestCustomizer implements OidcRequestFilter {
    @Override
    public Uni<Void> filter(OidcRequestFilterContext requestContext) {
        String grantType = requestContext.contextProperties().getString(OidcConstants.GRANT_TYPE);
        if (grantType != null) {
            requestContext.request().putHeader("X-Grant-Type", grantType);
        }
        return Uni.createFrom().voidItem();
    }
}
```

Request filters can update headers or the request body and inspect request properties such as `client_id` and `grant_type`. Response filters implement `OidcResponseFilter` and can inspect `statusCode()`, headers, body, and request properties, or replace the response body with `io.vertx.mutiny.core.buffer.Buffer`.

## Create a client programmatically

```java
import io.quarkus.oidc.client.OidcClient;
import io.quarkus.oidc.client.OidcClients;
import io.quarkus.oidc.client.runtime.OidcClientConfig;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class DynamicOidcClientFactory {
    @Inject
    OidcClients clients;

    public Uni<OidcClient> create(String authServerUrl, String clientId, String secret) {
        OidcClientConfig config = OidcClientConfig
                .authServerUrl(authServerUrl)
                .id("dynamic")
                .clientId(clientId)
                .credentials(secret)
                .build();
        return clients.newClient(config);
    }
}
```

Programmatic creation is for tenants or credentials that cannot be declared statically. Keep the created client and reuse it. Call `close()` when you no longer need it.

## Logging and health

For token acquisition or refresh errors:

```properties
quarkus.log.category."io.quarkus.oidc.client.runtime.OidcClientImpl".level=TRACE
quarkus.log.category."io.quarkus.oidc.client.runtime.OidcClientImpl".min-level=TRACE
```

For `OidcClient` initialization errors, use the same two properties for `io.quarkus.oidc.client.runtime.OidcClientRecorder`.

With `quarkus-smallrye-health`, set `quarkus.oidc-client.health.enabled=true` to validate OIDC provider connectivity in readiness checks. The check uses endpoint discovery, so discovery must stay enabled.

## Dynamic client registration (experimental)

Add `io.quarkus:quarkus-oidc-client-registration`.

```properties
%prod.quarkus.oidc-client-registration.auth-server-url=https://idp.example.com/realms/acme
quarkus.oidc-client-registration.metadata.client-name=orders-client
%prod.quarkus.oidc-client-registration.metadata.redirect-uri=https://orders.example.com/callback
```

Named registrations use `quarkus.oidc-client-registration.<name>.*`. Register a client on demand or read the one registered at startup:

```java
import io.quarkus.oidc.client.registration.ClientMetadata;
import io.quarkus.oidc.client.registration.OidcClientRegistration;
import io.quarkus.oidc.client.registration.RegisteredClient;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class ClientRegistrar {
    @Inject
    OidcClientRegistration registration;

    public Uni<RegisteredClient> register(String redirectUri) {
        ClientMetadata metadata = ClientMetadata.builder().clientName("orders-client").redirectUri(redirectUri).build();
        return registration.registerClient(metadata);
    }
}
```

`OidcClientRegistrations` exposes `getClientRegistration(name)` for named configurations and `newClientRegistration(OidcClientRegistrationConfig)` for a new endpoint configuration. `RegisteredClient` exposes `metadata()`, `registrationUri()`, and `registrationToken()`; call `read()`, `update(ClientMetadata)`, or `delete()` to manage it. Set `quarkus.oidc-client-registration.register-early=false` and persist the registration URI and token so restarts reuse the existing registration instead of creating duplicates.

## Keycloak admin client

Add `io.quarkus:quarkus-keycloak-admin-rest-client` and `io.quarkus:quarkus-rest-jackson`.

```properties
%prod.quarkus.keycloak.admin-client.server-url=https://idp.example.com
%prod.quarkus.keycloak.admin-client.realm=quarkus
%prod.quarkus.keycloak.admin-client.client-id=admin-service
%prod.quarkus.keycloak.admin-client.client-secret=${ADMIN_CLIENT_SECRET}
%prod.quarkus.keycloak.admin-client.grant-type=client-credentials
```

```java
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.keycloak.admin.client.Keycloak;
import org.keycloak.representations.idm.RoleRepresentation;
import java.util.List;

@Path("/admin")
public class RolesResource {
    @Inject
    Keycloak keycloak;

    @GET
    @Path("/roles")
    public List<RoleRepresentation> roles() {
        return keycloak.realm("quarkus").roles().list();
    }
}
```

`org.keycloak.admin.client.Keycloak` is a request-scoped CDI bean. `server-url` is required unless Keycloak Dev Services supplies it; otherwise injection fails, so create the client with `KeycloakBuilder` and close it, for example from `@PreDestroy`. The `password` grant uses the default `admin` username and password; the `client-credentials` grant needs `client-secret`. Configure TLS with `quarkus.keycloak.admin-client.tls-configuration-name` pointing at `quarkus.tls.<name>.*`.

## See Also

- [testing.md](./testing.md) - Token requests in tests without a real provider
- [../service-communication-rest/README.md](../service-communication-rest/README.md) - REST client URLs, headers, and filters
