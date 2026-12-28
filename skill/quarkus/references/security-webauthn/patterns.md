# Quarkus Security WebAuthn Usage Patterns

Use these patterns for repeatable passkey registration and login workflows.

## Pattern: Start with the default Quarkus ceremony

When to use:

- You only need username-based registration and login.
- Cookie-backed sessions are acceptable.

Steps:

1. Enable both built-in endpoints ([configuration.md](./configuration.md#minimal-built-in-endpoint-setup)).
2. Provide a `WebAuthnUserProvider` with `findByUsername`, `findByCredentialId`, `store`, and `update` ([api.md](./api.md#webauthnuserprovider)).
3. Add the page that unauthenticated users are redirected to, `src/main/resources/META-INF/resources/login.html`:

```html
<input id="username" autocomplete="username webauthn" placeholder="User name">
<button id="register">Register</button>
<button id="login">Log in</button>
<p id="message"></p>

<script src="/q/webauthn/webauthn.js"></script>
<script>
  const webAuthn = new WebAuthn();
  const username = () => document.getElementById('username').value;
  const run = ceremony => ceremony
    .then(() => window.location = '/')
    .catch(error => document.getElementById('message').textContent = 'Failed: ' + error);

  document.getElementById('register').onclick =
    () => run(webAuthn.register({ username: username(), displayName: username() }));
  document.getElementById('login').onclick =
    () => run(webAuthn.login({ username: username() }));
</script>
```

An empty user name lets the browser offer all passkeys for this site during login. Log out with a link to `/q/webauthn/logout`.

## Pattern: Persist the required credential fields

When to use:

- You are designing the server-side identity store.

Persist at least:

- username or user identifier
- credential ID (unique)
- public key bytes
- public key algorithm
- signature counter
- AAGUID

Store them durably and map them back to `WebAuthnCredentialRecord` on reads, using `RequiredPersistedData` (see `api.md`).

## Pattern: Support multiple passkeys per account safely

When to use:

- Users may enroll more than one authenticator.

Approach:

- Make credential ID unique.
- Model username-to-credentials as one-to-many: one table for users with a unique username, one for credentials.
- Only allow adding a new credential to an existing account when the current session is already authenticated as that same user.

Do not treat an unauthenticated registration for an existing username as account linking.

## Pattern: Keep built-in challenge endpoints, customize the callback endpoints

When to use:

- Registration needs extra profile data or business validation.
- Login must issue JWTs or another custom session mechanism.

Browser side for the `PasskeyResource` in [api.md](./api.md#custom-login-and-registration-endpoints), which reads these form fields:

```javascript
const webAuthn = new WebAuthn();

async function submit(path, fields) {
  const response = await fetch(path, { method: 'POST', body: new URLSearchParams(fields) });
  if (!response.ok) throw new Error('Passkey request failed: ' + response.status);
}

async function register(username, displayName) {
  const credential = await webAuthn.registerClientSteps({ username, displayName });
  await submit('/passkeys/register', {
    username,
    webAuthnId: credential.id,
    webAuthnRawId: credential.rawId,
    webAuthnResponseAttestationObject: credential.response.attestationObject,
    webAuthnResponseClientDataJSON: credential.response.clientDataJSON,
    webAuthnType: credential.type
  });
}

async function login(username) {
  const credential = await webAuthn.loginClientSteps({ username });
  await submit('/passkeys/login', {
    webAuthnId: credential.id,
    webAuthnRawId: credential.rawId,
    webAuthnResponseClientDataJSON: credential.response.clientDataJSON,
    webAuthnResponseAuthenticatorData: credential.response.authenticatorData,
    webAuthnResponseSignature: credential.response.signature,
    webAuthnResponseUserHandle: credential.response.userHandle,
    webAuthnType: credential.type
  });
}
```

## Pattern: Use blocking persistence explicitly

When to use:

- The credential store is JPA, Panache, JDBC, or another blocking API.

Steps:

1. Annotate the `WebAuthnUserProvider` class with `@Blocking`.
2. Put `@Transactional` (`jakarta.transaction.Transactional`) on `store` and `update` when they write. Lookups need no transaction.
3. Do not block in `getRoles`. Load database roles in a `SecurityIdentityAugmentor` instead, as below.

Roles from a database: `context.runBlocking` runs the blocking query on a worker thread, and `@ActivateRequestContext` gives it a request context. `CredentialEntity` is your Panache entity with `username` and `role` fields.

```java
// DbRolesAugmentor.java
import io.quarkus.security.identity.AuthenticationRequestContext;
import io.quarkus.security.identity.SecurityIdentity;
import io.quarkus.security.identity.SecurityIdentityAugmentor;
import io.quarkus.security.runtime.QuarkusSecurityIdentity;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.context.control.ActivateRequestContext;
import jakarta.inject.Inject;

@ApplicationScoped
public class DbRolesAugmentor implements SecurityIdentityAugmentor {
    @Inject
    RoleLookup roles;

    @Override
    public Uni<SecurityIdentity> augment(SecurityIdentity identity, AuthenticationRequestContext context) {
        if (identity.isAnonymous()) {
            return Uni.createFrom().item(identity);
        }
        return context.runBlocking(() -> roles.augment(identity));
    }
}

// RoleLookup.java
@ApplicationScoped
public class RoleLookup {
    @ActivateRequestContext
    public SecurityIdentity augment(SecurityIdentity identity) {
        QuarkusSecurityIdentity.Builder builder = QuarkusSecurityIdentity.builder(identity);
        CredentialEntity.<CredentialEntity> list("username", identity.getPrincipal().getName())
                .forEach(e -> builder.addRole(e.role));
        return builder.build();
    }
}
```

## Pattern: Test ceremonies without physical hardware

When to use:

- You want repeatable integration tests for registration and login.

Prerequisites: enable both built-in endpoints in `application.properties`, and provide a `WebAuthnUserProvider` bean (yours, or `WebAuthnTestUserProvider`).

Test dependency:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-test-security-webauthn</artifactId>
    <scope>test</scope>
</dependency>
```

Use `WebAuthnHardware` to emulate an authenticator and `WebAuthnEndpointHelper` to drive the challenge/register/login endpoints. For a custom endpoint, pass the generated JSON to `addWebAuthnRegistrationFormParameters` or `addWebAuthnLoginFormParameters` instead of calling the default endpoint helpers.

```java
import static io.restassured.RestAssured.given;

import java.net.URL;

import org.junit.jupiter.api.Test;

import io.quarkus.test.common.http.TestHTTPResource;
import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.security.webauthn.WebAuthnEndpointHelper;
import io.quarkus.test.security.webauthn.WebAuthnHardware;
import io.restassured.filter.Filter;
import io.restassured.filter.cookie.CookieFilter;
import io.vertx.core.json.JsonObject;

@QuarkusTest
public class WebAuthnResourceTest {
    @TestHTTPResource
    URL url;

    @Test
    public void registersAndLogsIn() {
        Filter cookies = new CookieFilter();
        WebAuthnHardware token = new WebAuthnHardware(url);

        String registrationChallenge = WebAuthnEndpointHelper.obtainRegistrationChallenge("alice", cookies);
        JsonObject registration = token.makeRegistrationJson(registrationChallenge);
        WebAuthnEndpointHelper.invokeRegistration("alice", registration, cookies);
        WebAuthnEndpointHelper.invokeLogout(cookies);

        String loginChallenge = WebAuthnEndpointHelper.obtainLoginChallenge("alice", cookies);
        JsonObject login = token.makeLoginJson(loginChallenge);
        WebAuthnEndpointHelper.invokeLogin(login, cookies);

        // replace the path with an endpoint of your application that needs a login
        given().filter(cookies).get("/api/users/me").then().statusCode(200);
    }
}
```

To replace the application's provider in tests, add this class to the test sources:

```java
import io.quarkus.test.Mock;
import io.quarkus.test.security.webauthn.WebAuthnTestUserProvider;
import jakarta.enterprise.context.ApplicationScoped;

@Mock
@ApplicationScoped
public class TestUsers extends WebAuthnTestUserProvider {
}
```

It stores credentials in memory, grants every user the `admin` role, and accepts a second registration for the same username. Test the duplicate check against your own provider.
