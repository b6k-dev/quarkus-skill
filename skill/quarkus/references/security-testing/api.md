# Quarkus Security Testing API Reference

Use this file for security-testing APIs with short, copy-ready examples.

## Test dependency

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-test-security</artifactId>
    <scope>test</scope>
</dependency>
```

## Disable authorization checks

```java
import io.quarkus.test.security.TestSecurity;
import io.restassured.RestAssured;
import org.junit.jupiter.api.Test;

@Test
@TestSecurity(authorizationEnabled = false)
void allowsAnonymousAccessToAdmin() {
    RestAssured.get("/admin").then().statusCode(200);
}
```

With `authorizationEnabled = false`, endpoints annotated with `@RolesAllowed` or `@Authenticated` return 200 without an identity. It can be combined with `user` and `roles` when endpoint code still needs an identity.

## Run as a specific user

```java
import io.quarkus.test.security.TestSecurity;
import io.quarkus.test.junit.QuarkusTest;
import io.restassured.RestAssured;
import org.junit.jupiter.api.Test;

@QuarkusTest
class GreetingResourceTest {
    @Test
    @TestSecurity(user = "alice", roles = { "admin", "user" })
    void callsSecuredEndpoint() {
        RestAssured.when()
                .get("/greeting")
                .then()
                .statusCode(200);
    }
}
```

`@TestSecurity` can annotate test methods or test classes. It works with `@QuarkusTest`, not `@QuarkusIntegrationTest`: in an integration test the request stays anonymous.

## Identity scope and precedence

- A method-level `@TestSecurity` replaces a class-level `@TestSecurity`. The two are not merged.
- A class-level `@OidcSecurity` is ignored for a method that has its own `@TestSecurity`. A method-level `@OidcSecurity` is added to a class-level `@TestSecurity`.
- The test identity applies to every request that reaches the app in the same JVM. This includes REST Assured calls made from other threads.
- With OIDC or Basic authentication, a real `Authorization` header wins over the test identity. With SmallRye JWT the test identity wins, because both mechanisms have the priority `1000`. Set `%test.quarkus.smallrye-jwt.priority=1001` when the token should win.

## Add custom identity attributes

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import io.quarkus.security.identity.SecurityIdentity;
import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.security.AttributeType;
import io.quarkus.test.security.SecurityAttribute;
import io.quarkus.test.security.TestSecurity;
import jakarta.inject.Inject;
import org.junit.jupiter.api.Test;

@QuarkusTest
class IdentityAttributeTest {
    @Inject
    SecurityIdentity identity;

    @Test
    @TestSecurity(
            user = "alice",
            roles = "admin",
            attributes = @SecurityAttribute(key = "tenant-id", value = "42", type = AttributeType.LONG))
    void readsAugmentedAttribute() {
        Long tenantId = identity.getAttribute("tenant-id");

        assertEquals(42L, tenantId);
    }
}
```

`AttributeType` is the top-level class `io.quarkus.test.security.AttributeType`. Its values are `LONG`, `INTEGER`, `BOOLEAN`, `STRING`, `JSON_ARRAY`, `JSON_OBJECT`, and `DEFAULT`.

## Grant permissions

```java
import io.quarkus.test.security.TestSecurity;
import io.restassured.RestAssured;
import org.junit.jupiter.api.Test;

@Test
@TestSecurity(user = "alice", permissions = "see:detail")
void passesPermissionsAllowedCheck() {
    RestAssured.get("/details").then().statusCode(200);
}
```

`/details` is secured with `@PermissionsAllowed("see:detail")`.

For a permission granted by a `SecurityIdentityAugmentor` CDI bean (including a custom `Permission` used with `@PermissionsAllowed(value = "see", permission = CustomPermission.class)`), add the permission in the augmentor and list the augmentor in `augmentors`. Quarkus only runs the augmentors listed in `@TestSecurity`, plus the one that handles `@PermissionsAllowed` with `@PermissionChecker` methods:

```java
import io.quarkus.security.StringPermission;
import io.quarkus.security.identity.AuthenticationRequestContext;
import io.quarkus.security.identity.SecurityIdentity;
import io.quarkus.security.identity.SecurityIdentityAugmentor;
import io.quarkus.security.runtime.QuarkusSecurityIdentity;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class CustomSecurityIdentityAugmentor implements SecurityIdentityAugmentor {
    @Override
    public Uni<SecurityIdentity> augment(SecurityIdentity identity, AuthenticationRequestContext context) {
        return Uni.createFrom().item(QuarkusSecurityIdentity.builder(identity)
                .addPermission(new StringPermission("see", "detail"))
                .build());
    }
}
```

Select it with `@TestSecurity(user = "alice", augmentors = CustomSecurityIdentityAugmentor.class)`. The example above grants `StringPermission("see", "detail")`, which satisfies `@PermissionsAllowed("see:detail")`.

## Reuse a common test identity

```java
import io.quarkus.test.security.TestSecurity;
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Retention(RetentionPolicy.RUNTIME)
@Target({ ElementType.METHOD })
@TestSecurity(user = "alice", roles = { "admin", "user" })
public @interface AdminUser {
}
```

Meta-annotations keep repeated security fixtures short and consistent.

## Select an authentication mechanism

```java
import io.quarkus.test.security.TestSecurity;
import io.restassured.RestAssured;
import org.junit.jupiter.api.Test;

@Test
@TestSecurity(user = "alice", roles = "user", authMechanism = "basic")
void exercisesBasicAuthPath() {
    RestAssured.get("/basic-only").then().statusCode(200);
}
```

Use `authMechanism` when the app combines mechanisms or uses path-specific auth policies. The value matches `quarkus.http.auth.permission.<name>.auth-mechanism` and the `@BasicAuthentication` or `@FormAuthentication` endpoint annotations; examples use `basic` and `form`. To mix `@TestSecurity` with Basic authentication fallback, enable Basic auth in tests with `%test.quarkus.http.auth.basic=true`.

## Match the claims extension to the application

| Application uses | Test dependency | Annotation |
|------------------|-----------------|------------|
| `quarkus-oidc` | `quarkus-test-security-oidc` | `@OidcSecurity` |
| `quarkus-smallrye-jwt` | `quarkus-test-security-jwt` | `@JwtSecurity` |

Add only one of the two. With both on the test classpath, Quarkus applies neither, and the injected tokens stay empty without an error.

Both annotations need `@TestSecurity`, which supplies the principal name and the roles. The roles are also returned by `JsonWebToken.getGroups()`.

## Inject OIDC claims

Add `quarkus-test-security-oidc`:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-test-security-oidc</artifactId>
    <scope>test</scope>
</dependency>
```

`@OidcSecurity` fills the injected `JsonWebToken` (access token and `@IdToken`), `UserInfo`, `OidcConfigurationMetadata`, and `TokenIntrospection`:

```java
import static org.hamcrest.Matchers.is;

import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.security.TestSecurity;
import io.quarkus.test.security.oidc.Claim;
import io.quarkus.test.security.oidc.ConfigMetadata;
import io.quarkus.test.security.oidc.OidcSecurity;
import io.quarkus.test.security.oidc.TokenIntrospection;
import io.quarkus.test.security.oidc.UserInfo;
import io.restassured.RestAssured;
import org.junit.jupiter.api.Test;

@QuarkusTest
class ProfileResourceTest {
    @Test
    @TestSecurity(user = "alice", roles = "viewer")
    @OidcSecurity(
            claims = @Claim(key = "email", value = "alice@example.com"),
            userinfo = @UserInfo(key = "sub", value = "subject-1"),
            config = @ConfigMetadata(key = "issuer", value = "https://idp.example.com"))
    void readsTokenClaims() {
        RestAssured.get("/profile")
                .then()
                .statusCode(200)
                .body("email", is("alice@example.com"));
    }

    @Test
    @TestSecurity(user = "alice", roles = "viewer")
    @OidcSecurity(
            introspectionRequired = true,
            introspection = @TokenIntrospection(key = "email", value = "alice@example.com"))
    void readsOpaqueToken() {
        RestAssured.get("/profile/opaque")
                .then()
                .statusCode(200)
                .body("email", is("alice@example.com"));
    }
}
```

With `introspectionRequired = true` the access token is opaque. The injected `TokenIntrospection` contains `username`, `scope` (the roles), and the listed attributes. A call on the injected `JsonWebToken` throws `OIDCException`.

## Inject JWT claims

Add `quarkus-test-security-jwt`:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-test-security-jwt</artifactId>
    <scope>test</scope>
</dependency>
```

`@JwtSecurity` adds claims to the injected `JsonWebToken`:

```java
import static org.hamcrest.Matchers.is;

import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.security.TestSecurity;
import io.quarkus.test.security.jwt.Claim;
import io.quarkus.test.security.jwt.ClaimType;
import io.quarkus.test.security.jwt.JwtSecurity;
import io.restassured.RestAssured;
import org.junit.jupiter.api.Test;

@QuarkusTest
class JwtTokenTest {
    @Test
    @TestSecurity(user = "alice", roles = "viewer")
    @JwtSecurity(claims = {
            @Claim(key = "email", value = "alice@example.com"),
            @Claim(key = "level", value = "7", type = ClaimType.LONG)
    })
    void exposesJwtClaims() {
        RestAssured.get("/jwt-profile")
                .then()
                .statusCode(200)
                .body("email", is("alice@example.com"));
    }
}
```

## Test WebAuthn ceremonies

Add `quarkus-test-security-webauthn`:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-test-security-webauthn</artifactId>
    <scope>test</scope>
</dependency>
```

It provides `WebAuthnHardware` to emulate an authenticator, `WebAuthnEndpointHelper` to drive the challenge/register/login/logout endpoints, and `WebAuthnTestUserProvider` as an in-memory provider for tests. See [../security-webauthn/patterns.md](../security-webauthn/patterns.md) for a complete ceremony test.

## Keycloak test client

Add `quarkus-test-keycloak-server`:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-test-keycloak-server</artifactId>
    <scope>test</scope>
</dependency>
```

`io.quarkus.test.keycloak.client.KeycloakTestClient` acquires tokens from Dev Services for Keycloak or a configured Keycloak server. Key methods:

- `getAccessToken(String userName)` and `getRefreshToken(String userName)`
- `getAdminAccessToken()`, `getAuthServerUrl()`, and `getAuthServerBaseUrl()`
- `createRealm(RealmRepresentation)` and `deleteRealm(String)`

It reads `quarkus.oidc.auth-server-url`, `quarkus.oidc.client-id`, and `quarkus.oidc.credentials.secret` from the test configuration. When the client ID or secret is not set, it uses `quarkus-app` and `secret`, the client that Dev Services creates. See `patterns.md` for a test class and the `@QuarkusIntegrationTest` subclass pattern.

## OIDC test client and WireMock OIDC server

Add `quarkus-test-oidc-server`:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-test-oidc-server</artifactId>
    <scope>test</scope>
</dependency>
```

`io.quarkus.test.oidc.client.OidcTestClient` requests tokens from any provider in `quarkus.oidc.auth-server-url`. It reads `quarkus.oidc.client-id` and `quarkus.oidc.credentials.secret`:

```java
import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.oidc.client.OidcTestClient;
import io.restassured.RestAssured;
import org.junit.jupiter.api.AfterAll;
import org.junit.jupiter.api.Test;

@QuarkusTest
class OrderApiTest {
    static final OidcTestClient oidcClient = new OidcTestClient();

    @AfterAll
    static void close() {
        oidcClient.close();
    }

    @Test
    void acceptsServiceToken() {
        RestAssured.given()
                .auth().oauth2(oidcClient.getClientAccessToken())
                .get("/orders")
                .then()
                .statusCode(200);
    }
}
```

For a user token, call `getAccessToken("alice", "alice-password")`.

`io.quarkus.test.oidc.server.OidcWiremockTestResource` is an OIDC provider built on WireMock. It needs no container, uses a free port, and sets `keycloak.url`.

- `OidcWiremockTestResource.getAccessToken(String userName, Set<String> roles)` returns a signed token with that name and those roles. See [patterns.md](./patterns.md#pattern-use-a-wiremock-provider-instead-of-a-container) for a test.
- The password and client credentials grants always return a token for `alice` with the admin roles, whatever user name is requested.
- A field `@OidcWireMock WireMockServer server` in the test class gives access to the server for custom stubs. The token endpoint is `/auth/realms/quarkus/token`. [../security-oidc-client/testing.md](../security-oidc-client/testing.md) has an example.

The issuer and audience default to `https://server.example.com`. Change them with the `quarkus.test.oidc.token.issuer` and `quarkus.test.oidc.token.audience` system properties. The roles come from `quarkus.test.oidc.token.user-roles` (default `user`) and `quarkus.test.oidc.token.admin-roles` (default `user,admin`). The class reads these properties when it loads, so pass them as JVM system properties, for example with `-D` or the surefire `systemPropertyVariables`. Setting them in `application.properties` has no effect.

## See Also

- [./patterns.md](./patterns.md) - When to choose `@TestSecurity`, bearer tokens, or Dev Services
- [../security-jwt/README.md](../security-jwt/README.md) - Token-building approaches for JWT-backed tests
- [../security-oidc/README.md](../security-oidc/README.md) - Runtime OIDC behavior that integration tests should exercise
- [../security-webauthn/README.md](../security-webauthn/README.md) - Passkey endpoints and the user provider under test
