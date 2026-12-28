# Quarkus Security Core Usage Patterns

Use these patterns for repeatable authentication and authorization workflows.

## Pattern: Choose annotations or path rules

- Use annotations (`@RolesAllowed`, `@Authenticated`, `@PermissionsAllowed`) when access follows the endpoint or bean method. See `api.md`.
- Use HTTP permission config for whole prefixes, static files, or a mechanism per path.
- For fail-closed REST endpoints, set `quarkus.security.jaxrs.deny-unannotated-endpoints=true` and open single endpoints with `@PermitAll`.
- An annotation on a class does not protect the endpoints that the class inherits. See [api.md](./api.md#inherited-methods).

## Pattern: Use HTTP permission config for path-wide rules

When to use:

- Static assets, public paths, admin prefixes, or method-based rules must be secured consistently.

Configuration:

```properties
quarkus.http.auth.policy.admin-policy.roles-allowed=admin

quarkus.http.auth.permission.public.paths=/public/*
quarkus.http.auth.permission.public.policy=permit
quarkus.http.auth.permission.public.methods=GET,HEAD

quarkus.http.auth.permission.admin.paths=/admin/*
quarkus.http.auth.permission.admin.policy=admin-policy
```

## Pattern: Require permissions with a custom `@PermissionChecker`

When to use:

- A permission decision needs identity attributes or request parameter values, not just a configured permission set.

Example:

```java
import io.quarkus.security.PermissionChecker;
import io.quarkus.security.PermissionsAllowed;
import io.quarkus.security.identity.SecurityIdentity;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.PathParam;

@Path("/projects/{projectName}")
class ProjectResource {
    @POST
    @PermissionsAllowed("rename-project")
    public void rename(@PathParam("projectName") String projectName) {
    }
}

@ApplicationScoped
class ProjectPermissionChecker {
    @PermissionChecker("rename-project")
    boolean canRenameProject(SecurityIdentity identity, String projectName) {
        return identity.hasRole("admin") || projectName.startsWith("team-");
    }
}
```

The checker runs on the event loop by default; add `@Blocking` when it performs blocking work.

## Pattern: Grant permissions through HTTP role policies

When to use:

- Endpoints use `@PermissionsAllowed` but identities naturally start as roles.

```properties
quarkus.http.auth.policy.editor-policy.permissions.editor=write,approve
quarkus.http.auth.permission.docs.paths=/docs/*
quarkus.http.auth.permission.docs.policy=editor-policy
```

## Pattern: Restrict a path to one auth mechanism

When to use:

- Different areas of the same service should use different credential types.

```properties
quarkus.http.auth.permission.basic-only.paths=/admin/*
quarkus.http.auth.permission.basic-only.policy=authenticated
quarkus.http.auth.permission.basic-only.auth-mechanism=basic
```

Add `quarkus.http.auth.permission.basic-only.applies-to=jaxrs` when a matching endpoint selects its mechanism with an annotation, so the check waits for endpoint resolution. The `auth-mechanism` value must match the mechanism's `HttpCredentialTransport` scheme.

## Pattern: Combine form login for pages with bearer tokens for an API

When to use:

- One application serves HTML pages to browsers and a JSON API to other clients.

With both mechanisms enabled and no further rule, the API also accepts the login cookie, and an API call without credentials is redirected to the login page. Assign one mechanism to each area:

```properties
quarkus.http.auth.permission.pages.paths=/members,/admin/*
quarkus.http.auth.permission.pages.policy=permit
quarkus.http.auth.permission.pages.auth-mechanism=form

quarkus.http.auth.permission.api.paths=/api/*
quarkus.http.auth.permission.api.policy=permit
quarkus.http.auth.permission.api.auth-mechanism=bearer
```

- `policy=permit` leaves the decision to the annotations on the endpoints, such as `@RolesAllowed`. The rule only selects the mechanism.
- A page without a login cookie now redirects to the login page. An API call without a valid token gets `401`, also when it sends the cookie.
- `bearer` is the name for `quarkus-smallrye-jwt` and for `quarkus-oidc` in service mode.
- With `quarkus.http.auth.proactive=false`, you can put `@FormAuthentication` and `@HttpAuthenticationMechanism("Bearer")` on the resource classes instead (see [api.md](./api.md)).

## Pattern: Authenticate requests with an API key

When to use:

- Clients send a static key in a header and no built-in mechanism fits.

The mechanism extracts the key:

```java
import io.quarkus.security.credential.TokenCredential;
import io.quarkus.security.identity.IdentityProviderManager;
import io.quarkus.security.identity.SecurityIdentity;
import io.quarkus.security.identity.request.AuthenticationRequest;
import io.quarkus.security.identity.request.TokenAuthenticationRequest;
import io.quarkus.vertx.http.runtime.security.ChallengeData;
import io.quarkus.vertx.http.runtime.security.HttpAuthenticationMechanism;
import io.quarkus.vertx.http.runtime.security.HttpCredentialTransport;
import io.smallrye.mutiny.Uni;
import io.vertx.ext.web.RoutingContext;
import jakarta.enterprise.context.ApplicationScoped;
import java.util.Set;

@ApplicationScoped
class ApiKeyMechanism implements HttpAuthenticationMechanism {
    @Override
    public Uni<SecurityIdentity> authenticate(RoutingContext context, IdentityProviderManager providers) {
        String key = context.request().getHeader("X-API-Key");
        if (key == null) {
            return Uni.createFrom().nullItem();
        }
        return providers.authenticate(new TokenAuthenticationRequest(new TokenCredential(key, "api-key")));
    }

    @Override
    public Uni<ChallengeData> getChallenge(RoutingContext context) {
        return Uni.createFrom().item(new ChallengeData(401));
    }

    @Override
    public Set<Class<? extends AuthenticationRequest>> getCredentialTypes() {
        return Set.of(TokenAuthenticationRequest.class);
    }

    @Override
    public Uni<HttpCredentialTransport> getCredentialTransport(RoutingContext context) {
        return Uni.createFrom().item(new HttpCredentialTransport(
                HttpCredentialTransport.Type.OTHER_HEADER, "X-API-Key", "api-key"));
    }
}
```

The provider verifies it:

```java
import io.quarkus.security.AuthenticationFailedException;
import io.quarkus.security.identity.AuthenticationRequestContext;
import io.quarkus.security.identity.IdentityProvider;
import io.quarkus.security.identity.SecurityIdentity;
import io.quarkus.security.identity.request.TokenAuthenticationRequest;
import io.quarkus.security.runtime.QuarkusPrincipal;
import io.quarkus.security.runtime.QuarkusSecurityIdentity;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import org.eclipse.microprofile.config.inject.ConfigProperty;

@ApplicationScoped
class ApiKeyIdentityProvider implements IdentityProvider<TokenAuthenticationRequest> {
    @ConfigProperty(name = "app.api-key")
    String expectedKey;

    @Override
    public Class<TokenAuthenticationRequest> getRequestType() {
        return TokenAuthenticationRequest.class;
    }

    @Override
    public Uni<SecurityIdentity> authenticate(TokenAuthenticationRequest request,
            AuthenticationRequestContext context) {
        if (!"api-key".equals(request.getToken().getType())) {
            return Uni.createFrom().nullItem();
        }
        byte[] actual = request.getToken().getToken().getBytes(StandardCharsets.UTF_8);
        if (!MessageDigest.isEqual(actual, expectedKey.getBytes(StandardCharsets.UTF_8))) {
            return Uni.createFrom().failure(new AuthenticationFailedException());
        }
        return Uni.createFrom().item(QuarkusSecurityIdentity.builder()
                .setPrincipal(new QuarkusPrincipal("batch-client"))
                .addRole("client")
                .build());
    }
}
```

`@RolesAllowed("client")` and HTTP permissions now work as with any other mechanism; `auth-mechanism=api-key` restricts a path to it. Look up keys from a database inside `context.runBlocking(...)`.

## Pattern: Use form auth only with a real identity provider

When to use:

- You need browser login flow without external SSO.

Checklist:

- Enable `quarkus.http.auth.form.enabled=true`.
- Set `quarkus.http.auth.session.encryption-key`.
- For pages rendered on the server, set `quarkus.http.auth.form.http-only-cookie=true`. By default, scripts can read the login cookie.
- Back credentials with JPA, JDBC, LDAP, or another provider.
- Use embedded users only for tests and examples.

## Pattern: Log out a form-authenticated user

When to use:

- A browser or SPA session must end without waiting for the cookie timeout.

Example:

```java
import io.quarkus.security.identity.SecurityIdentity;
import io.quarkus.vertx.http.runtime.security.FormAuthenticationMechanism;
import jakarta.inject.Inject;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.core.Response;

@Path("/logout")
class LogoutResource {
    @Inject
    SecurityIdentity identity;

    @POST
    public Response logout() {
        if (!identity.isAnonymous()) {
            FormAuthenticationMechanism.logout(identity);
        }
        return Response.noContent().build();
    }
}
```

`logout` removes the persistent login cookie (default "quarkus-credential"). With `http-only-cookie=true`, log out on the server; with `false`, a client-side SPA can also delete the cookie itself.

## Pattern: Protect forms and AJAX requests with CSRF tokens

When to use:

- Browser forms or JavaScript clients send state-changing requests.

Add `io.quarkus:quarkus-rest-csrf` and `io.quarkus:quarkus-rest-qute`, and render the token in the form of a [Qute template](../templates/README.md):

```html
<form action="/service/user" method="post">
    <input type="hidden" name="{inject:csrf.parameterName}" value="{inject:csrf.token}" />
    <input type="text" name="name" />
    <input type="submit" />
</form>
```

For header-based clients, inject `{inject:csrf.headerName}` and `{inject:csrf.token}` into requests such as `hx-headers` on HTMX elements. JSON requests need the header too. Set `quarkus.rest-csrf.require-form-url-encoded=false` only if they cannot send it; those requests then pass without a token check.

The extension checks REST endpoints only. The form of the built-in form login posts to `/j_security_check`, which is not one, so a token in that form has no effect. The login cookie itself is safe from other sites, because it is `SameSite=Strict` by default. To also stop other sites from submitting the login form, check the header that browsers add to each request:

```java
import io.quarkus.vertx.http.runtime.filters.Filters;
import io.vertx.core.http.HttpMethod;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;

@ApplicationScoped
class LoginFormGuard {
    void register(@Observes Filters filters) {
        filters.register(context -> {
            String site = context.request().getHeader("Sec-Fetch-Site");
            if (context.request().method() == HttpMethod.POST
                    && context.normalizedPath().endsWith("/j_security_check")
                    && site != null && !site.equals("same-origin")) {
                context.response().setStatusCode(403).end();
            } else {
                context.next();
            }
        }, 1000);
    }
}
```

Browsers send this header only over HTTPS and to `localhost`. Requests without it still pass.

## Pattern: Map client certificate attributes to roles

When to use:

- mTLS identities need roles derived from the certificate subject or SAN.

Configure the certificate of the server and the CA of the client certificates, then map certificate attributes:

```properties
%prod.quarkus.tls.https.key-store.pem.0.cert=/etc/certs/server.crt
%prod.quarkus.tls.https.key-store.pem.0.key=/etc/certs/server.key
%prod.quarkus.tls.https.trust-store.pem.certs=/etc/certs/client-ca.crt
%prod.quarkus.http.tls-configuration-name=https
%prod.quarkus.http.ssl.client-auth=required
quarkus.http.auth.certificate-role-properties=cert-role-mappings.properties
quarkus.http.auth.permission.certauthenticated.paths=/*
quarkus.http.auth.permission.certauthenticated.policy=role-policy-cert
quarkus.http.auth.policy.role-policy-cert.roles-allowed=user,admin
```

`client-auth=required` also closes the plain HTTP port. Without TLS settings it stops the startup, so give both the same profile prefix. Use `request` to keep other mechanisms possible.

The UTF-8 file `src/main/resources/cert-role-mappings.properties` maps the certificate attribute value to roles, for example `alice=user,admin` and `bob=user`. The attribute defaults to `CN`; set `quarkus.http.auth.certificate-role-attribute` for an RDN or SAN such as `SAN_RFC822`.

## Pattern: Customize authentication failure responses

When to use:

- Authentication failures need a custom response body or status.

Example:

```java
import io.quarkus.security.AuthenticationFailedException;
import io.vertx.ext.web.Router;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;

@ApplicationScoped
class AuthenticationFailedExceptionHandler {
    void init(@Observes Router router) {
        router.route().failureHandler(event -> {
            if (event.failure() instanceof AuthenticationFailedException) {
                event.response().end("CUSTOMIZED_RESPONSE");
            } else {
                event.next();
            }
        });
    }
}
```

This works with proactive authentication, the default, and keeps the status and headers that the mechanism prepared. An `ExceptionMapper<AuthenticationFailedException>` replaces the whole response, so avoid it for mechanisms that build their own challenge, such as the OIDC code flow.
