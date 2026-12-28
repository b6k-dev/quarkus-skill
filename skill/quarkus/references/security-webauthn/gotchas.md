# Quarkus Security WebAuthn Gotchas

Common WebAuthn and passkey pitfalls, symptoms, and fixes.

## Registration safety

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| A new passkey can be attached to an existing account by an unauthenticated user | `WebAuthnUserProvider.store` allows duplicate usernames during registration | Reject registration for existing usernames unless the current session is already authenticated as that same user |

## Origin and browser context issues

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Browser refuses to start the ceremony | The page is not served from HTTPS and is not `localhost` | Use HTTPS outside localhost; make sure the browser sees a secure context |
| Registration works locally but fails behind a proxy or on another hostname | `quarkus.webauthn.origins` or `quarkus.webauthn.relying-party.id` do not match the public URL | Set explicit origins and RP ID based on the externally visible hostnames, under `%prod.` |
| Login cookie has no `Secure` attribute behind a TLS-terminating proxy | Quarkus sees the request as HTTP | Set `quarkus.http.proxy.proxy-address-forwarding=true` so the scheme comes from the forwarded headers |
| A user who is logged in on `app.example.com` is anonymous on `api.example.com` | The login cookie is sent only to the host that set it, and there is no setting for a cookie domain | Serve both under one host name, for example behind one proxy |
| A user who follows a link from another site appears logged out until the next click | `quarkus.webauthn.cookie-same-site` defaults to `strict`, so the browser omits the cookie on that first request | Set it to `lax` |

## Blocking and roles

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Built-in register fails with `The current thread cannot be blocked`, or the provider fails with `BlockingOperationNotAllowedException` | The provider reads `SecurityIdentity` or runs a blocking query on the event loop | Annotate the provider with `@Blocking`, or use non-blocking persistence |
| Every request with a login cookie returns `500` with `BlockingOperationNotAllowedException` | `getRoles` runs a blocking query, and Quarkus calls it on the event loop | Keep `getRoles` non-blocking; load database roles in a `SecurityIdentityAugmentor` with `context.runBlocking` |
| A passkey is not stored, or a counter is not updated, with `TransactionRequiredException` | `store` or `update` writes without a transaction | Put `@Transactional` on those provider methods |

## Endpoint ownership mistakes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Default `POST /q/webauthn/register` returns `204` but the new user cannot log in later | Built-in registration is enabled and `WebAuthnUserProvider.store` was left at its no-op default | Implement `store` and persist the credential record |
| Default `POST /q/webauthn/login` returns `204` but signature counters stay stale | Built-in login is enabled and `WebAuthnUserProvider.update` was left at its no-op default | Implement `update` and persist the new signature counter |
| Custom endpoints validate WebAuthn but users do not stay logged in | `WebAuthnSecurity` was used without issuing a cookie or token | Call `rememberUser(...)` for cookie sessions or issue your own token/session explicitly |
| Custom endpoints expect `WebAuthnSecurity.register` or `login` to persist credentials or update counters | The `WebAuthnSecurity` methods do not call `WebAuthnUserProvider.store` or `update` | Persist or update the returned record in the endpoint before responding |
| The passkey session also opens the token-protected API, or the other way round | Without path rules, every path accepts every mechanism | Set `quarkus.http.auth.permission."name".auth-mechanism` to `webauthn` for the pages and to `bearer` for the API. The setup is the same as for form login, see [../security-core/patterns.md](../security-core/patterns.md#pattern-combine-form-login-for-pages-with-bearer-tokens-for-an-api) |
| Protected endpoint returns `302` to `/login.html` instead of `401` for an unauthenticated API client | The WebAuthn mechanism redirects unauthenticated requests to `quarkus.webauthn.login-page` | For endpoints with `@Authenticated` or `@RolesAllowed`, map `UnauthorizedException` to `401` with a `@ServerExceptionMapper`. In browser code, call `fetch(url, { redirect: 'manual' })` |
| A custom endpoint returns `400` although the browser ceremony succeeded | `webAuthn.register()` and `webAuthn.login()` send JSON, but `@BeanParam WebAuthnRegisterResponse` and `WebAuthnLoginResponse` read form fields | Submit form fields (see `patterns.md`) or take a `JsonObject` body (see `api.md`) |

## Session and CSRF issues

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Users lose their session after a restart or when another instance handles the request | No stable `quarkus.http.auth.session.encryption-key` is configured, so a temporary key was generated | Configure the same encryption key on every instance |
| A script on the page can read the login cookie | The login cookie (see `quarkus.webauthn.cookie-name`) is not `HttpOnly`, and no setting changes that | Keep untrusted HTML out of pages |
| Custom endpoint requests fail with `400` after `quarkus-rest-csrf` was added | The browser helper was not given the CSRF header name and token | Pass `csrf: { header, value }` to `new WebAuthn({...})` |

## Credential lifecycle and policy issues

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Attestation is requested, but credentials arrive without it | Browsers and synced passkeys can withhold attestation for privacy | Do not make registration depend on attestation unless you issue the authenticators yourself |
