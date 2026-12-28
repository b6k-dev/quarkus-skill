# Quarkus Security WebAuthn API Reference

Use this file for runtime WebAuthn APIs and short, copy-ready examples.

## Extension entry points

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-security-webauthn</artifactId>
</dependency>
```

Typical persistence companions:

- `io.quarkus:quarkus-hibernate-orm-panache`
- a JDBC or reactive datasource driver

## Built-in endpoints

Quarkus serves these endpoints when the extension is enabled:

- `GET /q/webauthn/register-options-challenge?username=...&displayName=...`
- `POST /q/webauthn/register?username=...` (only with `quarkus.webauthn.enable-registration-endpoint=true`)
- `GET /q/webauthn/login-options-challenge?username=...`
- `POST /q/webauthn/login` (only with `quarkus.webauthn.enable-login-endpoint=true`)
- `GET /q/webauthn/logout`
- `GET /.well-known/webauthn`
- `GET /q/webauthn/webauthn.js`

Each ceremony has two steps. The challenge endpoints return JSON and set the challenge cookie. A successful `register` or `login` clears that cookie, calls `store` or `update`, sets the login cookie, and returns `204`. A failed `register` or `login` returns `400`, for example when `store` rejects a username that is already taken. Quarkus also logs that failure as an error with a stack trace. `logout` clears the login cookie and returns `302` to `/`. `/.well-known/webauthn` returns the configured origins as JSON.

## Browser helper library

```html
<script src="/q/webauthn/webauthn.js" type="text/javascript"></script>
<script>
  const webAuthn = new WebAuthn();
</script>
```

Default helpers:

- `webAuthn.register({ username, displayName })`
- `webAuthn.login({ username })`
- `webAuthn.registerClientSteps(...)`
- `webAuthn.loginClientSteps(...)`

All helpers return a promise. `username` is optional for discoverable credentials/passkeys during login.

- `register` and `login` run the whole ceremony. They post the credential as JSON to `/q/webauthn/register?username=...` and `/q/webauthn/login`.
- `registerClientSteps` and `loginClientSteps` stop before that request and return the credential, so you can submit it yourself.

Pass `registerPath`, `loginPath`, `registerOptionsChallengePath`, or `loginOptionsChallengePath` to `new WebAuthn({...})` when you customize paths, and pass `csrf: { header, value }` when your own endpoints are behind CSRF protection. Built-in Quarkus WebAuthn endpoints are not CSRF-protected.

## `WebAuthnUserProvider`

Expose a CDI bean so Quarkus can load, store, and update credentials. The in-memory map below shows the full contract; replace it with your persistent store. A credential row holds the username, credential ID, public key bytes, public key algorithm, signature counter, and AAGUID. One username may have several credential IDs.

```java
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;

import io.quarkus.security.identity.SecurityIdentity;
import io.quarkus.security.webauthn.WebAuthnCredentialRecord;
import io.quarkus.security.webauthn.WebAuthnCredentialRecord.RequiredPersistedData;
import io.quarkus.security.webauthn.WebAuthnUserProvider;
import io.smallrye.common.annotation.Blocking;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

// @Blocking: store() reads SecurityIdentity, which must not run on the event loop
@ApplicationScoped
@Blocking
public class MyWebAuthnUserProvider implements WebAuthnUserProvider {
    private final Map<String, RequiredPersistedData> credentials = new ConcurrentHashMap<>();

    @Inject
    SecurityIdentity identity;

    @Override
    public Uni<List<WebAuthnCredentialRecord>> findByUsername(String username) {
        List<WebAuthnCredentialRecord> records = credentials.values().stream()
                .filter(data -> data.username().equals(username))
                .map(WebAuthnCredentialRecord::fromRequiredPersistedData)
                .toList();
        return Uni.createFrom().item(records);
    }

    @Override
    public Uni<WebAuthnCredentialRecord> findByCredentialId(String credentialId) {
        RequiredPersistedData data = credentials.get(credentialId);
        if (data == null) {
            return Uni.createFrom().failure(new IllegalArgumentException("Unknown credential ID"));
        }
        return Uni.createFrom().item(WebAuthnCredentialRecord.fromRequiredPersistedData(data));
    }

    @Override
    public synchronized Uni<Void> store(WebAuthnCredentialRecord record) {
        RequiredPersistedData data = record.getRequiredPersistedData();
        boolean usernameExists = credentials.values().stream()
                .anyMatch(existing -> existing.username().equals(data.username()));
        if (usernameExists && (identity.isAnonymous()
                || !identity.getPrincipal().getName().equals(data.username()))) {
            return Uni.createFrom().failure(new IllegalStateException("Username already registered"));
        }
        credentials.put(data.credentialId(), data);
        return Uni.createFrom().voidItem();
    }

    @Override
    public Uni<Void> update(String credentialId, long counter) {
        RequiredPersistedData data = credentials.get(credentialId);
        if (data == null) {
            return Uni.createFrom().failure(new IllegalArgumentException("Unknown credential ID"));
        }
        credentials.put(credentialId, new RequiredPersistedData(
                data.username(),
                data.credentialId(),
                data.aaguid(),
                data.publicKey(),
                data.publicKeyAlgorithm(),
                counter));
        return Uni.createFrom().voidItem();
    }

    @Override
    public Set<String> getRoles(String username) {
        return Set.of("user");
    }
}
```

Contract details:

- `findByUsername` returns all credentials for the username, or an empty list when none exist.
- `findByCredentialId` must return a failed `Uni` for an unknown credential ID, not a null item.
- `store` and `update` have no-op defaults. Implement `store` only when using the default registration endpoint and `update` only when using the default login endpoint.
- `store` must reject a username that already has a credential unless the current session is authenticated as that same user. The example above does this. The note under the custom endpoints explains why `store` is the guard.
- Check and write must be atomic, otherwise two parallel registrations for the same new name share one account. The example uses `synchronized`. In a database, keep the usernames in their own table with a unique constraint.
- `getRoles` returns an empty set by default. It runs on the event loop for every request with a login cookie, so it must not block. For roles from a database, use a `SecurityIdentityAugmentor` (see `patterns.md`).

## Custom login and registration endpoints

Use the browser helper's client-only steps plus `WebAuthnSecurity` when the built-in endpoints are too limited:

```java
import jakarta.inject.Inject;
import jakarta.ws.rs.BeanParam;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.core.Response;
import org.jboss.resteasy.reactive.RestForm;

import io.quarkus.security.webauthn.WebAuthnCredentialRecord;
import io.quarkus.security.webauthn.WebAuthnLoginResponse;
import io.quarkus.security.webauthn.WebAuthnRegisterResponse;
import io.quarkus.security.webauthn.WebAuthnSecurity;
import io.quarkus.security.webauthn.WebAuthnUserProvider;
import io.vertx.ext.web.RoutingContext;

@Path("/passkeys")
public class PasskeyResource {
    @Inject
    WebAuthnSecurity webAuthnSecurity;

    @Inject
    WebAuthnUserProvider userProvider;

    @POST
    @Path("/login")
    public Response login(@BeanParam WebAuthnLoginResponse response, RoutingContext ctx) {
        if (!response.isSet() || !response.isValid()) {
            return Response.status(Response.Status.BAD_REQUEST).build();
        }
        try {
            WebAuthnCredentialRecord record = webAuthnSecurity.login(response, ctx).await().indefinitely();
            userProvider.update(record.getCredentialID(), record.getCounter()).await().indefinitely();
            webAuthnSecurity.rememberUser(record.getUsername(), ctx);
            return Response.ok().build();
        } catch (Exception e) {
            return Response.status(Response.Status.BAD_REQUEST).build();
        }
    }

    @POST
    @Path("/register")
    public Response register(@RestForm String username,
                             @BeanParam WebAuthnRegisterResponse response,
                             RoutingContext ctx) {
        if (username == null || username.isBlank() || !response.isSet() || !response.isValid()) {
            return Response.status(Response.Status.BAD_REQUEST).build();
        }
        try {
            WebAuthnCredentialRecord record = webAuthnSecurity.register(username, response, ctx).await().indefinitely();
            userProvider.store(record).await().indefinitely();
            webAuthnSecurity.rememberUser(record.getUsername(), ctx);
            return Response.ok().build();
        } catch (Exception e) {
            return Response.status(Response.Status.BAD_REQUEST).build();
        }
    }
}
```

`WebAuthnRegisterResponse` and `WebAuthnLoginResponse` read form fields (see [patterns.md](./patterns.md#pattern-keep-built-in-challenge-endpoints-customize-the-callback-endpoints) for the browser side). To accept the JSON that `webAuthn.register()` and `webAuthn.login()` send, take a `JsonObject` body and the `username` query parameter instead, and call `register(username, json, ctx)` or `login(json, ctx)`.

`WebAuthnSecurity` validates ceremonies and clears the challenge cookie. It does not call `store` or `update` and does not set a login cookie. Your endpoint calls the provider, then calls `rememberUser` or issues its own token.

`WebAuthnSecurity.register` uses the username from the request, and the challenge cookie does not bind it. The provider's `store` duplicate check is the only guard, so keep it.

## Blocking and virtual-thread usage

- Add `@Blocking` to `WebAuthnUserProvider` when it does blocking work or reads `SecurityIdentity`. Without it, the built-in endpoints call the provider on the event loop, and a `SecurityIdentity` read there fails with `The current thread cannot be blocked`.
- `@RunOnVirtualThread` runs the built-in provider calls on a virtual thread instead.
- `getRoles` is not covered by either annotation. It runs on the event loop for every request with a login cookie, so it must not block (see `patterns.md`).

## Testing helpers

Add `io.quarkus:quarkus-test-security-webauthn` with `test` scope. It provides:

- `io.quarkus.test.security.webauthn.WebAuthnHardware(URL origin)` with `makeRegistrationJson(String challenge)` and `makeLoginJson(String challenge)`
- `io.quarkus.test.security.webauthn.WebAuthnEndpointHelper` with `obtainRegistrationChallenge`, `obtainLoginChallenge`, `invokeRegistration`, `invokeLogin`, `invokeLogout`, `addWebAuthnRegistrationFormParameters`, `addWebAuthnLoginFormParameters`, `getMainCookie`, and `getChallengeCookie`
- `io.quarkus.test.security.webauthn.WebAuthnTestUserProvider`, an in-memory test provider that grants every user the `admin` role

See `patterns.md` for a complete ceremony test.
