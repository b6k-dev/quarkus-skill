# Quarkus Security Core Configuration Reference

Use this file for high-value authentication, authorization, and mechanism-selection settings.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.security.jaxrs.deny-unannotated-endpoints` | `false` | Unannotated Jakarta REST endpoints should be denied by default (build time) |
| `quarkus.security.jaxrs.default-roles-allowed` | - | Unannotated Jakarta REST endpoints should require specific roles (build time) |
| `quarkus.security.deny-unannotated-members` | `false` | Unannotated methods and endpoints in classes with other secured methods should be denied (build time) |
| `quarkus.http.auth.permission."name".paths` | required | You need path-based HTTP authorization rules |
| `quarkus.http.auth.permission."name".policy` | required | A permission set should reference `permit`, `deny`, `authenticated`, or a named role/custom policy |
| `quarkus.http.auth.permission."name".methods` | all methods | Access should differ by HTTP method |
| `quarkus.http.auth.permission."name".auth-mechanism` | all matches | A path should use only selected mechanisms such as `basic`, `bearer`, `x509`, `form`, `code` (OIDC login), or `webauthn` |
| `quarkus.http.auth.permission."name".applies-to` | `all` | Permission checks should be delayed to Jakarta REST endpoint resolution |
| `quarkus.http.auth.permission."name".shared` | `false` | A policy should always run together with the winning path policy |
| `quarkus.http.auth.permission."name".enabled` | - | A declared permission set should be enabled or disabled, including at runtime |
| `quarkus.http.auth.policy."name".roles-allowed` | `**` | A named role policy should require specific roles |
| `quarkus.http.auth.policy."name".permissions."role"` | - | Roles should grant string or custom permissions for `@PermissionsAllowed` |
| `quarkus.http.auth.policy."name".permission-class` | `io.quarkus.security.StringPermission` | Role-mapped permissions should use a custom `Permission` type |
| `quarkus.http.auth.policy."name".roles."role"` | - | The winning role policy should map a role to deployment-specific roles |
| `quarkus.http.auth.roles-mapping."role"` | - | External roles should be remapped to deployment-specific roles globally |
| `quarkus.http.auth.basic` | - | Basic auth should be explicitly enabled or disabled; enabled by default when no mechanisms are configured or Quarkus can determine it is required (build time) |
| `quarkus.http.auth.realm` | - | Basic challenge should include a realm for legacy HTTP clients |
| `quarkus.http.auth.proactive` | `true` | Authentication should run only when the target requires identity (build time) |
| `quarkus.http.auth.propagate-security-identity` | `false` | `SecurityIdentity` should be injectable in Vert.x route handlers registered directly on the router (build time) |
| `quarkus.http.auth.certificate-role-properties` | - | Client certificate attributes should map to roles |
| `quarkus.http.auth.certificate-role-attribute` | `CN` | mTLS role mapping should read a different certificate RDN or SAN attribute |
| `quarkus.http.ssl.client-auth` | `none` | mTLS should request or require client certificates (build time) |
| `quarkus.http.auth.inclusive` | `false` | Multiple selected mechanisms should attempt authentication together (`strict` requires all) |
| `quarkus.http.auth.inclusive-mode` | `strict` | Inclusive auth should require all (`strict`) or at least one (`lax`) mechanism |
| `quarkus.http.auth.form.enabled` | `false` | Built-in form authentication should be enabled (build time) |
| `quarkus.http.auth.session.encryption-key` | - | Form auth sessions must work safely, especially across cluster members |
| `quarkus.http.auth.form.login-page` | `/login.html` | Form login redirects should use a custom page or be disabled |
| `quarkus.http.auth.form.error-page` | `/error.html` | Form auth failure redirect should change or be disabled |
| `quarkus.http.auth.form.landing-page` | `/index.html` | Post-login redirect target should change or be disabled |
| `quarkus.http.auth.form.http-only-cookie` | `false` | Set to `true` so that scripts cannot read the session cookie; logout then has to happen on the server |
| `quarkus.http.auth.form.timeout` | `30M` | Idle sessions should expire earlier or later |
| `quarkus.security.events.enabled` | `true` | Security event firing should be disabled |
| `quarkus.security.auth.enabled-in-dev-mode` | `true` | Authorization checks should be disabled in dev mode only (build time) |
| `quarkus.rest-csrf.enabled` | `true` | CSRF filter should be disabled (build time) |
| `quarkus.rest-csrf.create-token-path` | - | Tokens should be created only when the HTTP GET relative request path matches |
| `quarkus.rest-csrf.form-field-name` | `csrf-token` | The CSRF form field name should change |
| `quarkus.rest-csrf.cookie-name` | `csrf-token` | The CSRF cookie name should change |
| `quarkus.rest-csrf.token-header-name` | `X-CSRF-TOKEN` | The CSRF request header name should change |
| `quarkus.rest-csrf.require-form-url-encoded` | `true` | With `true`, a non-form request such as JSON gets HTTP 400 unless it sends the token header. With `false`, it passes without a check. Forms are checked in both cases |
| `quarkus.rest-csrf.verify-token` | `true` | The application should compare the form and cookie tokens itself |
| `quarkus.rest-csrf.token-signature-key` | - | CSRF cookie tokens should be HMAC-signed, with a key of at least 32 characters |

## HTTP permission matching rules

- A path starting with `/` is used as-is; a path without a leading slash gets `quarkus.http.root-path` prepended.
- The longest matching path wins. Only the winning path match applies unless a permission has `shared=true`; shared checks run before unshared ones, and all permissions on the winning path apply.
- Within a path match, rules that explicitly list the request method win over rules without methods. If a path matches but no matching rule allows the method, the request is denied. If several equally specific method rules (or several rules without methods) match, all must allow access.
- A trailing `*` matches zero or more path segments. A `*` anywhere else matches exactly one segment and must be the whole segment. An exact path `/forbidden` also secures `/forbidden/`.
- A `;` character is not allowed in `paths`; use a custom `HttpSecurityPolicy` to inspect matrix parameters. Ambiguous paths (encoded dot segments, backslashes, NUL, or an encoded slash with matrix parameters) are rejected with HTTP 400 before authentication.
- HTTP permission checks run before standard security annotations, so `@PermitAll` cannot override a restricting HTTP permission rule.
- A role policy maps roles only when it is the winning policy (or a shared one that runs). `quarkus.http.auth.roles-mapping` applies globally without securing any path.

## Secure all unannotated REST endpoints

```properties
quarkus.security.jaxrs.deny-unannotated-endpoints=true
```

Alternative:

```properties
quarkus.security.jaxrs.default-roles-allowed=**
```

If both are set, deny-unannotated-endpoints takes effect.

## Map roles from configuration

Global mapping, which does not secure any path by itself:

```properties
quarkus.http.auth.roles-mapping.admin=Admin1
```

Mapping by the winning policy:

```properties
quarkus.http.auth.policy.admin-policy.roles.admin=Admin1
```

## Public GET, deny everything else on same path

```properties
quarkus.http.auth.permission.public.paths=/docs/*
quarkus.http.auth.permission.public.policy=permit
quarkus.http.auth.permission.public.methods=GET,HEAD
```

`POST /docs/x` is denied if no other matching method rule applies.

## Require multiple mechanisms with inclusive authentication

```properties
quarkus.http.auth.inclusive=true
quarkus.http.ssl.client-auth=request
quarkus.http.auth.permission.mtls-basic.paths=/hello/mtls-basic
quarkus.http.auth.permission.mtls-basic.policy=authenticated
quarkus.http.auth.permission.mtls-basic.auth-mechanism=basic,x509
```

`strict` mode requires every selected mechanism to produce an identity; set `quarkus.http.auth.inclusive-mode=lax` to succeed with at least one and check specific identities in a `@PermissionChecker`. The `x509` mechanism is registered only when `quarkus.http.ssl.client-auth` is `required` or `request`.

## Form authentication

```properties
quarkus.http.auth.form.enabled=true
%prod.quarkus.http.auth.session.encryption-key=${SESSION_ENCRYPTION_KEY}
quarkus.http.auth.form.login-page=/login.html
quarkus.http.auth.form.landing-page=/app
quarkus.http.auth.form.error-page=/login-error.html
```

SPA-style setup without redirects:

```properties
quarkus.http.auth.form.login-page=
quarkus.http.auth.form.error-page=
quarkus.http.auth.form.landing-page=
quarkus.http.auth.form.http-only-cookie=false
```

Clearing `landing-page` returns 200 OK after login; clearing `login-page` and `error-page` returns 401 Unauthorized without redirects. Use a shared `quarkus.http.auth.session.encryption-key` of at least 16 characters and keep cluster clocks synchronized.

## CSRF protection

Create the CSRF cookie only on the form page, and accept non-form requests in the whole application without a token:

```properties
quarkus.rest-csrf.create-token-path=/service/user
quarkus.rest-csrf.require-form-url-encoded=false
```

Compare the cookie and form field in application code instead of the filter:

```properties
quarkus.rest-csrf.verify-token=false
```

Sign CSRF cookie tokens with an HMAC key of at least 32 characters:

```properties
quarkus.rest-csrf.token-signature-key=<at-least-32-characters>
```

## See Also

- [../configuration/README.md](../configuration/README.md) - General config source precedence, profiles, and overrides
