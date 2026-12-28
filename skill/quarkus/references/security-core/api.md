# Quarkus Security Core API Reference

Use this file for core security APIs and annotations with short, copy-ready examples.

## Dependencies

Core security types are in `io.quarkus:quarkus-security`, which security extensions pull in transitively. Add it explicitly for custom security code or BouncyCastle libraries.

## Core types

- `SecurityIdentity` - current principal, roles, credentials, attributes, permissions
- `IdentityProvider<T>` - verifies a request and builds a `SecurityIdentity`
- `SecurityIdentityAugmentor` - adds roles, permissions, or attributes after authentication
- `HttpAuthenticationMechanism` - extracts credentials from HTTP requests
- `HttpSecurityPolicy` - performs request-time authorization checks

## Inject the current identity

```java
import io.quarkus.security.identity.SecurityIdentity;
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
@Path("/me")
class MeResource {
    @Inject
    SecurityIdentity identity;

    @GET
    public String me() {
        return identity.isAnonymous() ? "anonymous" : identity.getPrincipal().getName();
    }
}
```

Use `SecurityIdentity` to read principal name, roles, credentials, attributes, and permissions.

## Standard authorization annotations

```java
import io.quarkus.security.Authenticated;
import jakarta.annotation.security.DenyAll;
import jakarta.annotation.security.PermitAll;
import jakarta.annotation.security.RolesAllowed;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
@RolesAllowed("admin")
class AdminService {
    @PermitAll
    String ping() { return "ok"; }

    @Authenticated
    String profile() { return "user"; }

    @DenyAll
    String disabled() { return "no"; }
}
```

The annotations work on CDI beans and REST resources. On an object that you create with `new`, they have no effect.
`@Authenticated` is equivalent to `@RolesAllowed("**")`.
`@RolesAllowed` values support runtime config expressions such as `@RolesAllowed("${admin-role}")` and `@RolesAllowed("${customer:User}")`; a comma-separated property value grants any role in the list.

### Inherited methods

An annotation on a class covers only the methods that this class declares or overrides. Inherited methods stay open to everyone, without a warning:

```java
abstract class CrudResource {
    @GET
    public String list() { return "all orders"; }
}

@Path("/orders")
@RolesAllowed("admin")
class OrderResource extends CrudResource { // GET /orders is public
}
```

| The annotation is on | The method is | REST endpoint | Other CDI bean |
|----------------------|---------------|---------------|----------------|
| The class | Declared or overridden in the class | Protected | Protected |
| The class | Inherited from a superclass, or a default method of an interface | **Open** | **Open** |
| The superclass or its method | Inherited | Protected | Protected |
| The superclass or its method | Overridden without an annotation | Protected | **Open** |
| The superclass | New in the subclass | **Open** | **Open** |
| The interface or its method | Implemented in the class | Protected | **Open** |

Annotate the methods in the class that declares them, or override them in the annotated class. For REST endpoints, also set `quarkus.security.jaxrs.deny-unannotated-endpoints=true`. An endpoint that no annotation covers is then denied for everyone, so the first test shows the gap. `quarkus.security.deny-unannotated-members` does not close it.

## Read the Jakarta REST security context

```java
import jakarta.annotation.security.RolesAllowed;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.core.Context;
import jakarta.ws.rs.core.SecurityContext;
@Path("/subject")
class SubjectResource {
    @GET
    @RolesAllowed("user")
    public String subject(@Context SecurityContext securityContext) {
        return securityContext.getUserPrincipal().getName();
    }
}
```

A custom `SecurityContext` set from a `ContainerRequestFilter` links to `SecurityIdentity` only when the filter is annotated `@PreMatching`; Jakarta REST `SecurityContext` exposes no permissions.

## Require permissions instead of roles

```java
import io.quarkus.security.PermissionsAllowed;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
@Path("/documents")
class DocumentResource {
    @POST
    @PermissionsAllowed(value = { "write", "approve" }, inclusive = true)
    public void publish() {
    }
}
```

Use `@PermissionsAllowed` when role checks are too coarse.

- One annotation lists alternative permissions; `inclusive = true` requires all listed permissions. `@PermissionsAllowed` is repeatable on methods, not on classes; use a meta-annotation for class-level reuse.
- Permission syntax is `name:action`. Escape a literal colon as `\\:` in Java; a single leading or trailing colon is part of the name, and more than one unescaped colon is rejected.
- A custom `permission = ...` class needs exactly one constructor starting with `String name`, optionally followed by `String[] actions`. Extra constructor parameter names match the secured method's parameter names. Register custom permission classes for reflection in native builds unless referenced in a `permission` attribute.
- `@PermissionChecker("name")` marks a method on a normal-scoped or `@Singleton` CDI bean (not `@Dependent`) returning `boolean` or `Uni<Boolean>`; private methods are not supported. The value must exactly match the raw `@PermissionsAllowed` value, including escapes. Checks run on the event loop by default; annotate with `@Blocking` to move them to a worker thread.
- `params = "beanParam.field.path"` passes a `@BeanParam` field or public accessor to a permission constructor or checker; other public `@BeanParam` fields and accessors match by parameter name.

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

import io.quarkus.security.PermissionsAllowed;

@Retention(RetentionPolicy.RUNTIME)
@Target({ ElementType.METHOD, ElementType.TYPE })
@PermissionsAllowed("write")
public @interface CanWrite {
}
```

## Apply a named HTTP security policy

```java
import io.quarkus.vertx.http.security.AuthorizationPolicy;
import jakarta.annotation.security.DenyAll;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
@Path("/reports")
@DenyAll
class ReportResource {
    @GET
    @AuthorizationPolicy(name = "same-tenant")
    public String list() {
        return "ok";
    }
}
```

`@AuthorizationPolicy` applies to Jakarta REST endpoints, method-level annotations override class-level ones, and it combines with standard security annotations.

## Custom `HttpSecurityPolicy`

```java
import jakarta.enterprise.context.ApplicationScoped;

import io.quarkus.security.identity.SecurityIdentity;
import io.quarkus.vertx.http.runtime.security.HttpSecurityPolicy;
import io.smallrye.mutiny.Uni;
import io.vertx.ext.web.RoutingContext;
@ApplicationScoped
class SameTenantPolicy implements HttpSecurityPolicy {
    @Override
    public Uni<CheckResult> checkPermission(RoutingContext ctx, Uni<SecurityIdentity> identity,
            AuthorizationRequestContext requestContext) {
        String tenant = ctx.request().getHeader("X-Tenant");
        return identity.map(id -> new CheckResult(tenant != null && tenant.equals(id.getAttribute("tenant"))));
    }

    @Override
    public String name() {
        return "same-tenant";
    }
}
```

Bind it with config or `@AuthorizationPolicy`. Compare request values with the verified identity as shown; a request header alone proves nothing, because every client can set it.

A policy bean that does not override `name()` is global and runs on every request; a named policy runs only when referenced. `CheckResult.permit()` and `deny()` return `Uni<CheckResult>`; use `new CheckResult(true, augmentedIdentity)` to augment the identity, and `requestContext.runBlocking(ctx, identity, (context, id) -> ...)` for blocking work.

## Augment a `SecurityIdentity`

```java
import io.quarkus.security.identity.AuthenticationRequestContext;
import io.quarkus.security.identity.SecurityIdentity;
import io.quarkus.security.identity.SecurityIdentityAugmentor;
import io.quarkus.security.runtime.QuarkusSecurityIdentity;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
class RolesAugmentor implements SecurityIdentityAugmentor {
    @Override
    public Uni<SecurityIdentity> augment(SecurityIdentity identity, AuthenticationRequestContext context) {
        if (identity.isAnonymous() || !identity.hasRole("admin")) {
            return Uni.createFrom().item(identity);
        }
        return Uni.createFrom().item(QuarkusSecurityIdentity.builder(identity)
                .addRole("support")
                .build());
    }
}
```

Use an augmentor to add roles, permissions, or attributes after authentication.

- Higher `priority()` values run first; augmentors without `priority()` run in unspecified order.
- `QuarkusSecurityIdentity.builder(identity)` copies the existing principal, roles, credentials, and attributes; add roles, permissions, or attributes on the builder.
- To read `RoutingContext`, override `augment(identity, context, Map<String, Object> attributes)` and call `HttpSecurityUtils.getRoutingContextAttribute(attributes)`; the default 3-arg method delegates to the 2-arg overload. A custom `HttpAuthenticationMechanism` must call `HttpSecurityUtils.setRoutingContextAttribute(request, context)` for the context to be present.
- Use `context.runBlocking(...)` for blocking lookups and `@ActivateRequestContext` on a helper bean for request-scoped beans.
- For mTLS, `identity.getCredential(CertificateCredential.class)` returns the client certificate.

## Custom credentials: `HttpAuthenticationMechanism` and `IdentityProvider`

Write these only when the built-in Basic, Form, and mTLS mechanisms or the OIDC, JWT, and other extensions do not fit. The mechanism reads credentials from the request, the provider verifies them. Both are CDI beans; `patterns.md` has a complete API key example.

| `HttpAuthenticationMechanism` method | Contract |
|--------------------------------------|----------|
| `authenticate(context, providers)` | Return a null item if the request carries no credentials for this mechanism, otherwise delegate to `providers.authenticate(request)` |
| `getChallenge(context)` | Response when authentication is required, for example `new ChallengeData(401)` |
| `getCredentialTypes()` | Request types passed to `providers`, at least one needs an `IdentityProvider` |
| `getCredentialTransport(context)` | Defines the scheme name for `@HttpAuthenticationMechanism("...")` and `auth-mechanism=...` |
| `getPriority()` | Default `1000`; the highest priority goes first |

| `IdentityProvider<T>` method | Contract |
|------------------------------|----------|
| `getRequestType()` | The request type, for example `TokenAuthenticationRequest` or `UsernamePasswordAuthenticationRequest` |
| `authenticate(request, context)` | Return the identity, a null item if the request is not meant for this provider, or fail with `AuthenticationFailedException`; use `context.runBlocking(...)` for blocking lookups |

To wrap a built-in mechanism, add `@Alternative @Priority(1)`, inject the original (for example `JWTAuthMechanism`), and delegate all methods to it.

## Select an authentication mechanism on a REST endpoint

Mechanism annotations require `quarkus.http.auth.proactive=false`. A mechanism annotation without a standard security annotation adds `@Authenticated` automatically. Built-in annotations are `BasicAuthentication`, `FormAuthentication`, and `MTLSAuthentication` from `io.quarkus.vertx.http.runtime.security.annotation`, plus `HttpAuthenticationMechanism("scheme")` for any mechanism scheme. OIDC, JWT, and WebAuthn provide their own annotations.

```java
import io.quarkus.vertx.http.runtime.security.annotation.BasicAuthentication;
import io.quarkus.vertx.http.runtime.security.annotation.HttpAuthenticationMechanism;
import jakarta.annotation.security.RolesAllowed;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/hello")
class HelloResource {
    @GET
    @BasicAuthentication
    public String basic() { return "basic"; }

    @GET
    @Path("/custom")
    @RolesAllowed("admin")
    @HttpAuthenticationMechanism("custom")
    public String custom() { return "custom"; }
}
```

Stacking mechanism annotations on one endpoint accepts any of them, or requires all when inclusive authentication is enabled.

## Inclusive and multiple authentication identities

- `quarkus.http.auth.inclusive=true` asks every selected mechanism to authenticate; `inclusive-mode=strict` requires all selected mechanisms to produce an identity, while `lax` succeeds with at least one.
- The injected `SecurityIdentity` is the identity from the first mechanism by priority; with inclusive authentication enabled, mTLS priority is 3000 by default, otherwise 1000. Authorization checks see only that first identity.
- `HttpSecurityUtils.getSecurityIdentities(identity)` returns other mechanism identities keyed by authentication scheme (`basic`, `bearer`, `x509`), or `null` when unavailable. Check them in a `@PermissionChecker` when authorization must consider all identities.
- Do not combine `quarkus-oidc` bearer and `smallrye-jwt` mechanisms; both verify the bearer scheme.

## Programmatic HTTP security setup

```java
import io.quarkus.vertx.http.security.HttpSecurity;
import jakarta.enterprise.event.Observes;

class HttpSecurityConfiguration {
    void configure(@Observes HttpSecurity httpSecurity) {
        httpSecurity
                .get("/public/*").permit()
                .path("/admin/*").roles("admin")
                .path("/api/*").authenticated()
                .path("/internal/*").authorization().deny();
    }
}
```

The `HttpSecurity` CDI event fires when runtime configuration is ready. Start with `path()`, `get()`, `put()`, `post()`, or `delete()`, then:

- optional scope: `methods(...)`, `shared()`, `applyToJaxRs()`
- optional mechanism: `basic()`, `form()`, `mTLS()`, `bearer()`, `webAuthn()`, `authorizationCodeFlow()`, `authenticatedWith("scheme")`
- rule: `permit()`, `authenticated()`, `roles(...)`, `policy(policyBean)`, `authorization().deny()`, `authorization().permissions(...)`, or `authorization().policy(identity -> ...)`

Other `HttpSecurity` options: `basic("AdminRealm")`, `rolesMapping("admin", "Admin1")`, `mechanism(Form.builder()...build())`, `mTLS(MTLS.builder()...build())`, and `csrf(CSRF.builder()...build())`.

## Observe security events

CDI observers can consume `AuthenticationSuccessEvent`, `AuthenticationFailureEvent`, `AuthorizationSuccessEvent`, and `AuthorizationFailureEvent` from `io.quarkus.security.spi.runtime`; all implement `SecurityEvent`. Observers can be synchronous (`@Observes`) or asynchronous (`@ObservesAsync`). `FormAuthenticationEvent` and OIDC `SecurityEvent` cover form and OIDC events.

```java
import io.quarkus.security.spi.runtime.AuthenticationFailureEvent;
import io.quarkus.security.spi.runtime.AuthenticationSuccessEvent;
import jakarta.enterprise.event.ObservesAsync;
import org.jboss.logging.Logger;

class SecurityEventObserver {
    private static final Logger LOG = Logger.getLogger(SecurityEventObserver.class);

    void onSuccess(@ObservesAsync AuthenticationSuccessEvent event) {
        LOG.infof("Authenticated: %s", event.getSecurityIdentity().getPrincipal().getName());
    }

    void onFailure(@ObservesAsync AuthenticationFailureEvent event) {
        LOG.infof("Authentication failed: %s", event.getAuthenticationFailure().getMessage());
    }
}
```

## Form authentication logout

`FormAuthenticationMechanism.logout(identity)` removes the persistent login cookie (default name "quarkus-credential"); `logout(RoutingContext)` is also available. See `patterns.md` for a logout endpoint.

## CSRF token handling

The `quarkus-rest-csrf` extension checks every POST, PUT, PATCH, DELETE, and other state-changing request to a REST endpoint and answers HTTP 400 if the check fails. Defaults are form field `csrf-token`, cookie `csrf-token`, and header `X-CSRF-TOKEN`.

| Request | Result by default |
|---------|-------------------|
| Sends the token header | Header must match the cookie, any content type |
| Form or multipart body | Form field must match the cookie |
| Anything else without the header, for example JSON or a `DELETE` without a body | HTTP 400; skipped only with `quarkus.rest-csrf.require-form-url-encoded=false` |

- Qute templates inject `{inject:csrf.parameterName}`, `{inject:csrf.headerName}`, `{inject:csrf.token}`, and `{inject:csrf.cookieName}`; see `patterns.md` for a form example.
- To read the CSRF cookie from JavaScript, set `quarkus.rest-csrf.cookie-http-only=false`.
- `quarkus.rest-csrf.create-token-path` limits where the cookie is created, not which requests are verified.
- To compare tokens in application code, set `quarkus.rest-csrf.verify-token=false` and compare `@CookieParam` and `@FormParam` values; the filter still requires a valid CSRF cookie with the expected token size.
- Sign cookie tokens with `quarkus.rest-csrf.token-signature-key` (at least 32 characters).
- Programmatic setup: `httpSecurity.csrf(CSRF.builder().formFieldName("my-csrf-token").tokenSize(32).build())` requires both `quarkus-rest-csrf` and `quarkus-security`.

## Access and propagate `SecurityIdentity`

With `quarkus.http.auth.proactive=false`, accessing `SecurityIdentity` can block. On the event loop, inject `CurrentIdentityAssociation` and subscribe to its deferred identity:

```java
import io.quarkus.security.identity.CurrentIdentityAssociation;
import io.smallrye.mutiny.Uni;
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/me")
class ReactiveMeResource {
    @Inject
    CurrentIdentityAssociation currentIdentity;

    @GET
    public Uni<String> me() {
        return currentIdentity.getDeferredIdentity()
                .map(identity -> identity.isAnonymous() ? "anonymous" : identity.getPrincipal().getName());
    }
}
```

For reactive callbacks, add `io.quarkus:quarkus-smallrye-context-propagation` and use an executor that propagates context, not `CompletableFuture.supplyAsync`. To inject `SecurityIdentity` in a Vert.x route handler registered directly on the router, set `quarkus.http.auth.propagate-security-identity=true`; `@Route` methods and Jakarta REST endpoints do not need it.

## Disable authorization

In dev mode, set `quarkus.security.auth.enabled-in-dev-mode=false`. In a `@QuarkusTest`, use `@TestSecurity(authorizationEnabled = false)`; see [../security-testing/README.md](../security-testing/README.md). For a special deployment, override the controller and limit it to a build profile. Only an application that was built with `-Dquarkus.profile=open-demo` contains this class:

```java
import io.quarkus.arc.profile.IfBuildProfile;
import io.quarkus.security.spi.runtime.AuthorizationController;
import jakarta.annotation.Priority;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Alternative;
import jakarta.interceptor.Interceptor;

@IfBuildProfile("open-demo")
@Alternative
@Priority(Interceptor.Priority.LIBRARY_AFTER)
@ApplicationScoped
class DisabledAuthController extends AuthorizationController {
    @Override
    public boolean isAuthorizationEnabled() {
        return false;
    }
}
```
