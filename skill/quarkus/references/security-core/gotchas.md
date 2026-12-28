# Quarkus Security Core Gotchas

Common security pitfalls, symptoms, and fixes.

## Annotation vs HTTP permission rules

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `@PermitAll` does not open an endpoint | HTTP permission config already restricts the path | Relax or remove the matching `quarkus.http.auth.permission.*` rule |
| A new REST endpoint is accidentally public | No annotation and no default-deny setting | Set `quarkus.security.jaxrs.deny-unannotated-endpoints=true` or `quarkus.security.jaxrs.default-roles-allowed` |
| Anonymous requests succeed although the class has `@RolesAllowed`, `@Authenticated`, or `@DenyAll` | The endpoint is inherited from a superclass, or it is a default method of an interface. An annotation on a class covers only its own methods | Annotate the method where it is declared, or override it (see [api.md](./api.md#inherited-methods)) |
| A CDI bean method is open although its interface or the overridden method has an annotation | For CDI beans other than REST resources, annotations on interfaces do not count, and an override drops the annotation | Annotate the bean class or its own method |
| CDI method is callable without checks | Unannotated member lives in a bean that mixes secured and unsecured methods | Set `quarkus.security.deny-unannotated-members=true` |
| A path configured only with role mapping is still public | `quarkus.http.auth.roles-mapping` remaps roles but does not secure any path | Add endpoint annotations or HTTP permission rules |

## Path matching and policy selection

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| A broader rule does not apply | Longest matching path wins | Verify which permission path is more specific |
| `POST` is denied even though the path matches | The winning permission set lists methods that exclude `POST` | Add the method to the winning rule or define a fallback rule without methods |
| Permission paths break after changing `quarkus.http.root-path` | Paths without a leading slash get the root path prepended; leading-slash paths are used as-is | Standardize path style and test effective URLs |
| Wildcard rules behave unexpectedly | A trailing `*` matches zero or more segments and must be the final segment; `*` elsewhere matches exactly one whole segment; an exact path `/forbidden` also secures `/forbidden/` | Keep patterns simple and test all secured paths |
| A shared rule does not run on a more specific path | Only the most specific unshared path match applies | Set `quarkus.http.auth.permission.<name>.shared=true` on rules that must always run |
| A request is denied when several permissions match | Equally specific winning permission sets must all allow access | Align roles, methods, and policies across all matching sets |
| A request gets HTTP 400 before authentication or authorization | The path is ambiguous: encoded dot segments, backslashes, NUL, or an encoded slash with matrix parameters | Fix the request path; pass Windows-style path values in query parameters or the request body |

## Authentication mechanism setup

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| The application starts, but every request fails with HTTP 500 and `HttpAuthenticationMechanism ... requires one or more IdentityProviders` | No `IdentityProvider` supports the request types from the mechanism's `getCredentialTypes()` | Add the provider, or an extension that brings one |
| A public endpoint returns 401 when the client sends an expired or wrong credential | Proactive authentication verifies credentials on every request | Set `quarkus.http.auth.proactive=false` to authenticate only where it is required |
| Basic or form login always fails with correct credentials | An `IdentityProvider` exists, but it does not know the user, or it compares another password format | Check the user source and the password type (see [../security-identity-providers/gotchas.md](../security-identity-providers/gotchas.md)) |
| Form auth works on one node but not another | Session cookie encryption key differs or clocks drift | Share the same `quarkus.http.auth.session.encryption-key` and keep clocks synchronized |
| API clients are redirected to the login page instead of getting `401`, or the API accepts the login cookie | Form login and bearer tokens are both active for every path | Assign one mechanism to each path (see [patterns.md](./patterns.md#pattern-combine-form-login-for-pages-with-bearer-tokens-for-an-api)) |
| The login form is accepted without a CSRF token although `quarkus-rest-csrf` is present | The form posts to `/j_security_check`, which is not a REST endpoint | Add the filter from [patterns.md](./patterns.md#pattern-protect-forms-and-ajax-requests-with-csrf-tokens) |
| SPA login flow keeps redirecting | Default form auth pages are still enabled | Clear `login-page`, `error-page`, and `landing-page` for SPA-style behavior |
| mTLS authenticates but roles are missing | Certificate subject is not mapped to roles | Configure `quarkus.http.auth.certificate-role-properties` or use an augmentor; adjust `certificate-role-attribute` if mapping a SAN |
| Inclusive auth rejects a request when only one mechanism authenticates | `strict` mode requires every selected mechanism to produce an identity | Use `inclusive-mode=lax` or ensure every selected mechanism authenticates |
| JSON `POST` or `DELETE` requests fail with HTTP 400 after adding `quarkus-rest-csrf` | Requests without a form body and without the token header are rejected by default | Send the token in the `X-CSRF-TOKEN` header, or set `quarkus.rest-csrf.require-form-url-encoded=false` |
| A token that SmallRye JWT should accept gives 401 or 500 | OIDC and SmallRye JWT are both present. Both read `Authorization: Bearer`, and only OIDC runs, because its priority is higher (`1001` against `1000`) | Use only one of them. OIDC can check tokens of several issuers with tenants |

## Custom policies and permissions

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `@RequestScoped` data is unavailable in `HttpSecurityPolicy` | Authorization ran before Jakarta REST request setup | Apply the policy to JAX-RS endpoints with `@AuthorizationPolicy` or `applies-to=jaxrs` |
| A custom `HttpSecurityPolicy` that compares the path lets through variants such as `/reports/` or `/reports;x` | The policy uses `request().path()`, the raw path | Select the paths with `quarkus.http.auth.permission.<name>.paths`. Quarkus matches these variants too |
| `@PermissionsAllowed` fails in native mode with custom permission classes | Custom `Permission` type is not registered for reflection | Register the permission class for reflection when needed |
| `@PermissionsAllowed` always gives 403, and `checkPermissionBlocking(...)` throws a `NullPointerException` | A request filter replaced the `SecurityContext`. The replacement supports roles, but no permissions | Add roles and permissions with a `SecurityIdentityAugmentor` instead of replacing the `SecurityContext` |
| Build fails with `Private method ... cannot be annotated with the @PermissionChecker annotation` or `The CDI bean is a dependent scoped bean` | The checker method is private, or its bean is `@Dependent` | Use a normal-scoped or `@Singleton` bean and a non-private method |

## Threading and request timing

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `BlockingOperationNotAllowedException` on an IO-thread endpoint with lazy auth | `quarkus.http.auth.proactive=false` and a secured CDI method synchronously returns a value | Annotate the endpoint `@Blocking`, return a reactive type, or move the security annotation to the endpoint |
| `ContextNotActiveException` during authentication or authorization | A `@RequestScoped` bean is accessed before the request context is active | Disable proactive authentication or activate the request context with `@ActivateRequestContext`; for policies, apply to JAX-RS endpoints |
| `SecurityIdentity` injection does not work in a route handler registered directly on the Vert.x router | Identity propagation is off for programmatically registered routes | Set `quarkus.http.auth.propagate-security-identity=true`; `@Route` and REST endpoints do not need it |
| `RoutingContext` is null during identity augmentation | A custom authentication mechanism did not store it, or augmentation happens after the HTTP request completes | Call `HttpSecurityUtils.setRoutingContextAttribute` from a custom mechanism; otherwise expect null after request completion |

## See Also

- [../web-rest/gotchas.md](../web-rest/gotchas.md) - REST path, filter, and threading issues that often surface with security
