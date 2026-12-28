# Quarkus Security Testing Usage Patterns

Use these patterns for repeatable secured-endpoint and auth integration-test workflows.

## Pattern: Use `@TestSecurity` for fast authorization tests

When to use:

- You are in `@QuarkusTest` and want to verify role or permission checks without booting a real identity provider.

Example:

```java
import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.security.TestSecurity;
import io.restassured.RestAssured;
import org.junit.jupiter.api.Test;

@QuarkusTest
class AdminEndpointTest {
    @Test
    @TestSecurity(user = "alice", roles = "admin")
    void allowsAdmin() {
        RestAssured.get("/admin").then().statusCode(200);
    }

    @Test
    @TestSecurity(user = "bob", roles = "user")
    void rejectsNonAdmin() {
        RestAssured.get("/admin").then().statusCode(403);
    }
}
```

Keep these tests close to the secured resource or service and use them as the fastest feedback loop.

## Pattern: Switch to bearer tokens when claims matter

When to use:

- Endpoint code reads token claims, injects `JsonWebToken`, or depends on the real bearer mechanism.

Example with Keycloak Dev Services:

```java
import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.keycloak.client.KeycloakTestClient;
import io.restassured.RestAssured;
import org.junit.jupiter.api.Test;

@QuarkusTest
class AdminApiTest {
    KeycloakTestClient keycloakClient = new KeycloakTestClient();

    @Test
    void allowsAdminAndRejectsUser() {
        RestAssured.given()
                .auth().oauth2(keycloakClient.getAccessToken("alice"))
                .get("/api/admin")
                .then()
                .statusCode(200);
        RestAssured.given()
                .auth().oauth2(keycloakClient.getAccessToken("bob"))
                .get("/api/admin")
                .then()
                .statusCode(403);
    }
}
```

Prefer real tokens over `@TestSecurity` when the test should prove token parsing and claim mapping, not just authorization.

## Pattern: Keep one JVM test layer and one integration-test layer

Use two complementary test layers:

- `@QuarkusTest` plus `@TestSecurity` for fast authorization and identity-driven code paths.
- HTTP integration tests with bearer tokens or a real OIDC login flow for end-to-end auth behavior.

Do not force all security checks into only one style. They answer different questions.

`@TestSecurity` does not work in `@QuarkusIntegrationTest`. Reuse a bearer-token test through a subclass annotated with `@QuarkusIntegrationTest`; Dev Services for Keycloak starts the container in integration-test mode too.

## Pattern: Use Keycloak Dev Services for realistic OIDC tests

When to use:

- The application is secured with `quarkus-oidc` and the test should talk to a real provider.

With an empty `application.properties`, Dev Services for Keycloak starts in test mode and registers `quarkus.oidc.auth-server-url`, the `quarkus-app` client, and the built-in `alice` and `bob` users. When the application already configures OIDC properties, move only the server URL to `%prod.`:

```properties
%prod.quarkus.oidc.auth-server-url=https://idp.example.com/realms/acme
```

This is usually the best default for OIDC service or web-app integration tests in local development and CI.

## Pattern: Import a realm instead of rebuilding test users in code

When to use:

- Roles, clients, scopes, redirect URIs, or mappers are part of the behavior under test.

Example:

```properties
%prod.quarkus.oidc.auth-server-url=https://idp.example.com/realms/acme
quarkus.keycloak.devservices.realm-path=quarkus-realm.json
```

Prefer a checked-in realm file when authorization behavior depends on provider-side configuration. A realm import replaces the default synthesized users, roles, and clients.

## Pattern: Mix `@TestSecurity` and real tokens intentionally

When to use:

- Some test methods need shortcut identities while others must send actual credentials.

Example:

```java
import static org.hamcrest.Matchers.is;

import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.keycloak.client.KeycloakTestClient;
import io.quarkus.test.security.TestSecurity;
import io.restassured.RestAssured;
import org.junit.jupiter.api.Test;

// GET /hello returns the name of the caller
@QuarkusTest
class MixedSecurityTest {
    KeycloakTestClient keycloakClient = new KeycloakTestClient();

    @Test
    @TestSecurity(user = "bob")
    void choosesBearerTokenWhenPresent() {
        String token = keycloakClient.getAccessToken("alice");

        RestAssured.given()
                .auth().oauth2(token)
                .get("/hello")
                .then()
                .body(is("alice"));
        RestAssured.given()
                .get("/hello")
                .then()
                .body(is("bob"));
    }
}
```

With OIDC, the token wins when an `Authorization` header is present. Without it, the test identity is used. For SmallRye JWT, see [api.md](./api.md#identity-scope-and-precedence).

## Pattern: Use `%test` profiles to simplify auth only in tests

When to use:

- Production uses OAuth2 or OIDC but tests need simpler local auth for selected suites.

Use the profile-based fallback snippet in [configuration.md](./configuration.md#profile-based-fallback-auth-for-tests). The production security settings stay untouched, and the tests need no external provider.

## Pattern: Run auth integration tests continuously

When to use:

- You want continuous testing or normal `test` runs to boot the auth provider automatically.

Dev Services for Keycloak starts in test mode when OIDC is present and `quarkus.oidc.auth-server-url` is not set in the test profile. That makes it a good fit for CI and continuous testing without a separately managed Keycloak.

## Pattern: Use a WireMock provider instead of a container

When to use:

- Tests should check real token verification and roles, but no container runtime is available or Keycloak starts too slowly.

Add `quarkus-test-oidc-server`, point the application at the stub ([configuration.md](./configuration.md#point-the-app-at-a-wiremock-oidc-server)), and sign tokens with the roles that each test needs:

```java
import io.quarkus.test.common.QuarkusTestResource;
import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.oidc.server.OidcWiremockTestResource;
import io.restassured.RestAssured;
import java.util.Set;
import org.junit.jupiter.api.Test;

@QuarkusTest
@QuarkusTestResource(OidcWiremockTestResource.class)
class AdminApiWiremockTest {
    @Test
    void acceptsAdmin() {
        String token = OidcWiremockTestResource.getAccessToken("alice", Set.of("admin"));

        RestAssured.given()
                .auth().oauth2(token)
                .get("/api/admin")
                .then()
                .statusCode(200);
    }

    @Test
    void rejectsUser() {
        String token = OidcWiremockTestResource.getAccessToken("bob", Set.of("user"));

        RestAssured.given()
                .auth().oauth2(token)
                .get("/api/admin")
                .then()
                .statusCode(403);
    }
}
```

For a provider with its own wiring or data, write a `QuarkusTestResourceLifecycleManager` that returns the OIDC properties. See [../testing/api.md](../testing/api.md).

## See Also

- [./api.md](./api.md) - Copy-ready annotations and test resource snippets
- [./configuration.md](./configuration.md) - Properties for Keycloak, OIDC, and mixed auth flows
- [../security-core/README.md](../security-core/README.md) - Identity, role, and permission concepts behind these tests
- [../testing/README.md](../testing/README.md) - Test resources and test profiles
