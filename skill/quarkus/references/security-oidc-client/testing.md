# Quarkus Security OIDC Client Testing

Use this file to test code that requests tokens and sends them to other services, without a real OIDC provider.

## Start a stub of the provider

Add `io.quarkus:quarkus-test-oidc-server` with test scope. Its `OidcWiremockTestResource` answers token requests and needs no container:

```properties
%test.quarkus.oidc-client.auth-server-url=${keycloak.url:replaced-by-test-resource}/realms/quarkus
%test.quarkus.oidc-client.client-id=orders-service
%test.quarkus.oidc-client.credentials.secret=secret
```

- The test resource sets `keycloak.url`. Keep a default value in the expression. Without it, a Keycloak container starts too, although the client then uses WireMock.
- The token endpoint of the stub is `/auth/realms/quarkus/token`.
- The built-in answer for the `client_credentials` grant is a token without `expires_in`. It never expires in the test.

## Pattern: Check that a token is reused and renewed

When to use:

- A REST client gets its token from `@OidcClientFilter`, and you want to know how often tokens are requested.

Define the token answer in the test, with a short lifetime. Add `org.awaitility:awaitility` with test scope to wait for the end of that time:

```java
import static com.github.tomakehurst.wiremock.client.WireMock.okJson;
import static com.github.tomakehurst.wiremock.client.WireMock.post;
import static com.github.tomakehurst.wiremock.client.WireMock.postRequestedFor;
import static com.github.tomakehurst.wiremock.client.WireMock.urlEqualTo;
import static io.restassured.RestAssured.given;
import static org.awaitility.Awaitility.await;

import com.github.tomakehurst.wiremock.WireMockServer;
import io.quarkus.test.common.QuarkusTestResource;
import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.oidc.server.OidcWireMock;
import io.quarkus.test.oidc.server.OidcWiremockTestResource;
import java.time.Duration;
import org.junit.jupiter.api.Test;

@QuarkusTest
@QuarkusTestResource(value = OidcWiremockTestResource.class, restrictToAnnotatedClass = true)
class ServiceTokenTest {
    @OidcWireMock
    WireMockServer idp;

    @Test
    void reusesTheTokenUntilItExpires() {
        String tokenPath = "/auth/realms/quarkus/token";

        idp.stubFor(post(urlEqualTo(tokenPath))
                .atPriority(1)
                .willReturn(okJson("{\"access_token\":\"service-token\",\"expires_in\":3}")));

        for (int call = 0; call < 3; call++) {
            given().get("/orders").then().statusCode(200);
        }

        idp.verify(1, postRequestedFor(urlEqualTo(tokenPath)));

        await().atMost(Duration.ofSeconds(10)).untilAsserted(() -> {
            given().get("/orders").then().statusCode(200);
            idp.verify(2, postRequestedFor(urlEqualTo(tokenPath)));
        });
    }
}
```

- `/orders` stands for an endpoint that uses the REST client. Stub the downstream service too, see [../service-communication-rest/testing.md](../service-communication-rest/testing.md).
- `atPriority(1)` puts the stub before the built-in answer.
- The filter keeps its token as long as the application runs, also between test classes. `restrictToAnnotatedClass = true` restarts the application for this class, so it starts without a token. Without it, a token from an earlier test makes the first check fail.

## Pattern: Check the forwarded user token

When to use:

- A REST client has `@AccessToken`, and the downstream must get the token of the caller.

Steps:

1. Protect the endpoint with `quarkus-oidc`, and set `%test.quarkus.oidc.auth-server-url` to the same stub.
2. Create a token with `OidcWiremockTestResource.getAccessToken("alice", Set.of("user"))`, and send it with `auth().oauth2(token)`.
3. Check in the stub of the downstream service that the `Authorization` header is `Bearer ` plus this token.

## See Also

- [../security-testing/README.md](../security-testing/README.md) - Users, roles, and tokens for tests of protected endpoints
- [../service-communication-rest/testing.md](../service-communication-rest/testing.md) - Stubs for the downstream service
- [../testing/README.md](../testing/README.md) - Test resources and restarts of the application
