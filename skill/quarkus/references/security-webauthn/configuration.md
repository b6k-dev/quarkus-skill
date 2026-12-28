# Quarkus Security WebAuthn Configuration Reference

Use this file for high-value WebAuthn, relying-party, and cookie settings.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.webauthn.enabled` | `true` | The extension should be disabled for a build (build time) |
| `quarkus.webauthn.enable-registration-endpoint` | `false` | You want Quarkus to expose `POST /q/webauthn/register` and call `WebAuthnUserProvider.store` |
| `quarkus.webauthn.enable-login-endpoint` | `false` | You want Quarkus to expose `POST /q/webauthn/login` and call `WebAuthnUserProvider.update` |
| `quarkus.webauthn.origins` | the URI of the request | The browser origin differs from Quarkus' observed external URL or multiple origins must be accepted |
| `quarkus.webauthn.relying-party.id` | first allowed origin host | The RP ID must be pinned explicitly, often behind proxies or shared hostnames |
| `quarkus.webauthn.relying-party.name` | `Quarkus server` | Passkey prompts should show a user-friendly relying party name |
| `quarkus.webauthn.transports` | `USB,NFC,BLE,INTERNAL` | You want to restrict authenticators to internal or roaming devices |
| `quarkus.webauthn.authenticator-attachment` | - | Registration should prefer platform or cross-platform authenticators |
| `quarkus.webauthn.resident-key` | `required` | You want to relax or enforce discoverable credential behavior |
| `quarkus.webauthn.user-verification` | `required` | UX or security policy requires stronger or weaker biometric/PIN verification |
| `quarkus.webauthn.user-presence-required` | `true` | You need to relax user presence checks for a ceremony |
| `quarkus.webauthn.attestation` | `none` | You need attestation signals during registration |
| `quarkus.webauthn.load-metadata` | `false` | Attestation verification should use FIDO metadata |
| `quarkus.webauthn.public-key-credential-parameters` | `ES256,RS256` | You need to restrict or prioritize credential algorithms |
| `quarkus.webauthn.challenge-length` | `64` | Challenge entropy requirements differ from the default (minimum 32) |
| `quarkus.webauthn.timeout` | `5m` | Ceremonies need a shorter or longer challenge lifetime |
| `quarkus.webauthn.login-page` | `/login.html` | Unauthenticated redirects should land on a custom page |
| `quarkus.webauthn.session-timeout` | `30M` | Cookie-backed login sessions should expire sooner or later |
| `quarkus.webauthn.new-cookie-interval` | `1M` | Cookie renewal cadence should be tuned relative to idle timeout |
| `quarkus.webauthn.cookie-name` | `quarkus-credential` | The main session cookie name must avoid collisions |
| `quarkus.webauthn.challenge-cookie-name` | `_quarkus_webauthn_challenge` | Challenge cookie naming must avoid collisions |
| `quarkus.webauthn.cookie-same-site` | `strict` | Cross-site embedding or redirected flows need looser same-site behavior |
| `quarkus.webauthn.cookie-path` | `/` | Session or challenge cookies should be scoped to a narrower path |
| `quarkus.webauthn.cookie-max-age` | - | The browser should persist the login cookie beyond a browser restart |
| `quarkus.webauthn.priority` | `1000` | WebAuthn authentication mechanism priority must fit an existing chain |

## Minimal built-in endpoint setup

```properties
quarkus.webauthn.enable-registration-endpoint=true
quarkus.webauthn.enable-login-endpoint=true
```

Use this only when your `WebAuthnUserProvider` implements both `store` and `update`, and `store` rejects an existing username (see `api.md`).

## Relying party and origin setup

Dev mode and tests use the origin of the running server, so set the production values under `%prod.`. The RP ID must be the origin's host or a parent domain of it. Keep the origin, proxy headers, and RP ID aligned, or ceremonies fail.

```properties
%prod.quarkus.webauthn.origins=${WEBAUTHN_ORIGIN}
%prod.quarkus.webauthn.relying-party.id=${WEBAUTHN_RP_ID}
quarkus.webauthn.relying-party.name=Example Passkeys
```

## HTTPS and proxies

Browsers run WebAuthn only over HTTPS or on `localhost`. The login cookie gets `Secure` only when Quarkus sees the request as HTTPS (`ctx.request().isSSL()`). Behind a proxy that terminates TLS, read the forwarded scheme:

```properties
%prod.quarkus.http.proxy.proxy-address-forwarding=true
```

## Session encryption key

The login cookie is encrypted with `quarkus.http.auth.session.encryption-key`. Use a value longer than 16 characters, the same on every instance. Without a value, Quarkus generates a key at startup and login cookies become invalid after a restart. Dev mode keeps the generated key across restarts.

```properties
%prod.quarkus.http.auth.session.encryption-key=${SESSION_ENCRYPTION_KEY}
```

## Authenticator policy example

```properties
quarkus.webauthn.transports=INTERNAL
quarkus.webauthn.authenticator-attachment=PLATFORM
```

This restricts registration to built-in authenticators using the internal transport.

## Cookie and session controls

```properties
quarkus.webauthn.session-timeout=15M
quarkus.webauthn.new-cookie-interval=5M
quarkus.webauthn.cookie-max-age=7D
```

- Without `cookie-max-age`, the login cookie is a browser-session cookie.
- The login cookie is not `HttpOnly`, and no setting changes that.
- It has no `Domain` attribute and there is no setting for one, so other subdomains do not receive it.
