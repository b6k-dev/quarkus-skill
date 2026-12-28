# Quarkus Security OIDC API Reference

Use this file for runtime OIDC APIs with short, copy-ready examples.

## Extension entry points

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-oidc</artifactId>
</dependency>
```

Optional stateful session storage extensions:

- `io.quarkus:quarkus-oidc-db-token-state-manager`
- `io.quarkus:quarkus-oidc-redis-token-state-manager`

## Protect a bearer-token service

```java
import io.quarkus.security.Authenticated;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/api/user")
@Authenticated
class UserResource {
    @GET
    public String me() {
        return "ok";
    }
}
```

Use `@Authenticated` for any authenticated principal and `@RolesAllowed` for role checks.

## Role-based access

```java
import jakarta.annotation.security.RolesAllowed;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/api/admin")
class AdminResource {
    @GET
    @RolesAllowed("admin")
    public String admin() {
        return "granted";
    }
}
```

## Access bearer token claims

```java
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.jwt.JsonWebToken;

@Path("/api/claims")
class ClaimsResource {
    @Inject
    JsonWebToken jwt;

    @GET
    public String subject() {
        return jwt.getSubject();
    }
}
```

## Use scopes as permissions

```java
import io.quarkus.security.PermissionsAllowed;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/orders")
class OrderResource {
    @GET
    @PermissionsAllowed("orders_read")
    public String list() {
        return "orders";
    }
}
```

## Access the current identity

```java
import io.quarkus.security.identity.SecurityIdentity;
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/api/me")
class IdentityResource {
    @Inject
    SecurityIdentity identity;

    @GET
    public String me() {
        return identity.getPrincipal().getName();
    }
}
```

## Access code-flow ID token

```java
import io.quarkus.oidc.IdToken;
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.jwt.JsonWebToken;

@Path("/web")
class WebResource {
    @Inject
    @IdToken
    JsonWebToken idToken;

    @GET
    public String user() {
        return idToken.getName();
    }
}
```

## Access the access token

```java
import io.quarkus.oidc.AccessTokenCredential;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
class DownstreamClient {
    @Inject
    AccessTokenCredential accessToken;

    String bearer() {
        return accessToken.getToken();
    }
}
```

In a `service` application, this is the bearer token of the current request. In a `web-app` application, it is the access token from the login. Inject `JsonWebToken` instead when the access token is a JWT and you need claims.

## Access UserInfo and provider metadata

```java
import io.quarkus.oidc.OidcConfigurationMetadata;
import io.quarkus.oidc.UserInfo;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
class OidcDetails {
    @Inject
    UserInfo userInfo;

    @Inject
    OidcConfigurationMetadata metadata;
}
```

`UserInfo` is available when Quarkus fetches it explicitly or auto-enables it.

## Create OIDC tenants programmatically

Observe `io.quarkus.oidc.Oidc` at startup and register the default tenant or named tenants. `createServiceApp(url)` creates a bearer-only default tenant, `createWebApp(url, clientId, clientSecret)` creates a code-flow default tenant, and `create(OidcTenantConfig)` accepts a builder-produced configuration.

```java
import io.quarkus.oidc.Oidc;
import io.quarkus.oidc.OidcTenantConfig;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;

@ApplicationScoped
class TenantStartup {
    void create(@Observes Oidc oidc) {
        oidc.createServiceApp("https://idp.example.com/realms/main");
        oidc.create(OidcTenantConfig.authServerUrl("https://idp.example.com/realms/hr")
                .tenantId("hr")
                .build());
    }
}
```

## Resolve tenants dynamically

Implement `TenantConfigResolver` to compute a tenant configuration per request. Return `null` to fall back to static tenant resolution, such as `TenantResolver`, configured tenant paths, or the default tenant.

```java
import io.quarkus.oidc.OidcRequestContext;
import io.quarkus.oidc.OidcTenantConfig;
import io.quarkus.oidc.TenantConfigResolver;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;
import io.vertx.ext.web.RoutingContext;

@ApplicationScoped
class PathTenantConfigResolver implements TenantConfigResolver {
    @Override
    public Uni<OidcTenantConfig> resolve(RoutingContext context,
            OidcRequestContext<OidcTenantConfig> requestContext) {
        String path = context.normalizedPath().replaceAll(";[^/]*", "");
        if (path.equals("/tenant-c") || path.startsWith("/tenant-c/")) {
            OidcTenantConfig config = OidcTenantConfig.authServerUrl("https://idp.example.com/realms/c")
                    .tenantId("tenant-c").clientId("multi-tenant-api").credentials("secret").build();
            return Uni.createFrom().item(config);
        }
        return null;
    }
}
```

Compare the normalized path without matrix parameters, as in the example. Quarkus REST uses this path to find the endpoint. With `request().path()`, a call to `//tenant-c/data` does not match, and with `normalizedPath()` alone, `/tenant-c;x/data` does not. The default tenant then checks the token, and its users can read the data of `tenant-c`. Avoid `endsWith`, because a trailing slash gets past it. For tenants in `application.properties`, use `tenant-paths` instead, which handles all of this.

Use `TenantResolver.resolve(RoutingContext)` returning a tenant id when only the id is dynamic. Annotate a resource class or method with `@io.quarkus.oidc.Tenant("hr")` to select a static tenant for that endpoint; proactive authentication must be disabled.

## Resolve a tenant explicitly outside HTTP

`TenantIdentityProvider.authenticate(AccessTokenCredential)` verifies a token and returns `Uni<SecurityIdentity>`. Qualify it with `@Tenant` for a non-default static tenant; dynamic tenant configurations are not supported outside HTTP.

```java
import io.quarkus.oidc.AccessTokenCredential;
import io.quarkus.oidc.Tenant;
import io.quarkus.oidc.TenantIdentityProvider;
import io.quarkus.security.identity.SecurityIdentity;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
class TokenVerifier {
    @Inject
    @Tenant("hr")
    TenantIdentityProvider provider;

    SecurityIdentity verify(String rawToken) {
        return provider.authenticate(new AccessTokenCredential(rawToken)).await().indefinitely();
    }
}
```

## Local logout for web apps

```java
import io.quarkus.oidc.OidcSession;
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/session")
class SessionResource {
    @Inject
    OidcSession oidcSession;

    @GET
    @Path("logout")
    public String logout() {
        oidcSession.logout().await().indefinitely();
        return "logged out";
    }
}
```

`OidcSession` also exposes `getTenantId()`, `expiresAt()`, `validFor()`, and `getIdToken()`.

## Custom token state storage

The default `TokenStateManager` keeps encrypted ID, access, and refresh tokens in the session cookie. Provide an `@ApplicationScoped` `TokenStateManager` bean to store them elsewhere by implementing `createTokenState(...)`, `getTokens(...)`, and `deleteTokens(...)`. Returning `null` or failing `getTokens` with `AuthenticationFailedException` removes the session cookie and triggers re-authentication. The `quarkus-oidc-db-token-state-manager` and `quarkus-oidc-redis-token-state-manager` extensions replace the default manager with stateful implementations.

## Revoke tokens and observe OIDC events

Use `OidcProviderClient` to revoke tokens, introspect tokens, or fetch `UserInfo` for the current tenant. It is also stored on `SecurityIdentity` under the attribute name `OidcProviderClient.class.getName()`.

```java
import io.quarkus.oidc.AccessTokenCredential;
import io.quarkus.oidc.OidcProviderClient;
import io.quarkus.oidc.OidcSession;
import io.quarkus.oidc.RefreshToken;
import io.smallrye.mutiny.Uni;
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/session")
class SessionResource {
    @Inject
    OidcSession session;
    @Inject
    OidcProviderClient provider;
    @Inject
    AccessTokenCredential accessToken;
    @Inject
    RefreshToken refreshToken;

    @GET
    @Path("revoke")
    public Uni<String> revoke() {
        return session.logout()
                .chain(() -> provider.revokeAccessToken(accessToken.getToken()))
                .chain(() -> provider.revokeRefreshToken(refreshToken.getToken()))
                .replaceWith("logged out");
    }
}
```

Observe `SecurityEvent` with `@Observes` or `@ObservesAsync`, for example `void onEvent(@Observes SecurityEvent event)`. Useful `SecurityEvent.Type` values include `OIDC_LOGIN`, `OIDC_SESSION_REFRESHED`, `OIDC_LOGOUT_RP_INITIATED`, and `OIDC_BACKCHANNEL_LOGOUT_COMPLETED`. `event.getSecurityIdentity()` exposes the user identity and its token credentials.

## Identity augmentation

Use `SecurityIdentityAugmentor` when provider claims are not enough to build application roles or permissions.

## Flow-specific OIDC filters

Use these when requests to the OIDC provider need custom headers, body changes, or logging:

- `OidcRequestFilter`
- `OidcResponseFilter`
- `OidcRedirectFilter`
- `@AuthorizationCodeFlow`
- `@BearerTokenAuthentication`

Implement the blocking `filter(context)` method or the reactive `filter(...FilterContext)` method returning `Uni<Void>`. Annotate every filter with `@Unremovable`. Quarkus looks up filters at runtime, so ArC otherwise removes the bean, and the filter is skipped without any message.

Restrict a filter with `@OidcEndpoint(Type.TOKEN)` (for example `DISCOVERY`, `TOKEN`, `TOKEN_REVOCATION`, `INTROSPECTION`, `JWKS`, `USERINFO`, `PUSHED_AUTHORIZATION_REQUEST`), `@TenantFeature({"tenant-a", "tenant-b"})`, or the flow annotations.

`OidcRedirectFilter.filter(OidcRedirectContext)` can change redirect query parameters, headers, and cookies for authorization, logout, error, and session-expired redirects. Restrict it with `@Redirect(Location.OIDC_AUTHORIZATION)` or `Location.OIDC_LOGOUT`, `ERROR_PAGE`, `SESSION_EXPIRED_PAGE`, `LOCAL_ENDPOINT_CALLBACK`, and `ALL`.

```java
import io.quarkus.arc.Unremovable;
import io.quarkus.oidc.OidcRedirectFilter;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
@Unremovable
class LanguageRedirectFilter implements OidcRedirectFilter {
    @Override
    public void filter(OidcRedirectContext context) {
        context.additionalQueryParams().add("ui_locales", "en");
    }
}
```

## Cache introspection and UserInfo

Implement `TokenIntrospectionCache` (`addIntrospection`, `getIntrospection`) or `UserInfoCache` (`addUserInfo`, `getUserInfo`) as an `@ApplicationScoped @Alternative @Priority(1)` bean. Quarkus also provides a default memory cache. Per-tenant allow flags decide whether a tenant's introspection or `UserInfo` data may be cached.

## Require step-up authentication

`@AuthenticationContext` declares required ACR values and an optional maximum authentication age on a REST resource class or method. When the token does not satisfy them, Quarkus returns `401` with `WWW-Authenticate: Bearer error="insufficient_user_authentication", acr_values="..."` so the client can re-authenticate. Proactive authentication must be disabled for the annotation to be matched before authentication.

```java
import io.quarkus.oidc.AuthenticationContext;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/orders")
class OrderResource {
    @GET
    @AuthenticationContext(value = "myACR", maxAge = "PT120m")
    public String list() {
        return "orders";
    }
}
```

A custom Jose4j `Validator` bean can enforce complex ACR rules and throw `AuthenticationFailedException(Map.of(OidcConstants.ACR_VALUES, "myACR,yourACR"))`. Annotate it with `@ApplicationScoped` and `@Unremovable`. Without `@Unremovable`, the bean is removed at build time, and tokens are accepted without its check. Test that a token which breaks your rule gets `401`.

## DPoP and token certificate validation

Register an `@ApplicationScoped` `DPoPNonceProvider` bean and override `getNonce(DPoPNonceContext)` and `isValid(DPoPNonceContext)`; `context.nonce()` and `context.jti()` expose the nonce and verified proof identifier. Quarkus responds to a missing or invalid nonce with `401` and the expected nonce in the `DPoP-Nonce` header.

For JWT tokens with an `x5c` certificate chain, configure the certificate-chain truststore and optional leaf certificate name, or register an `@ApplicationScoped` and `@Unremovable` `TokenCertificateValidator` implementing `validate(OidcTenantConfig, List<X509Certificate>, String)` and throwing `CertificateException` to reject the chain. Qualify the validator with `@TenantFeature` to scope it to specific tenants.

## See Also

- [`./configuration.md`](./configuration.md) - properties that activate these patterns
- [`./patterns.md`](./patterns.md) - end-to-end implementation workflows
- [`../web-rest/api.md`](../web-rest/api.md) - endpoint annotations and response APIs
