# Quarkus Security Testing Configuration Reference

Use this file for the settings that test code needs for OIDC and Keycloak. For every other Dev Services key, see [Dev Services for OIDC and Keycloak](../security-oidc/configuration.md#dev-services).

## Test-relevant properties

| Property | Default | Use when |
|----------|---------|----------|
| `%prod.quarkus.oidc.auth-server-url` | - | Production uses a fixed provider. Keep it under `%prod.` so Dev Services start in tests. |
| `quarkus.oidc.client-id` | - | `OidcTestClient` needs a client ID. |
| `quarkus.oidc.credentials.secret` | - | `OidcTestClient` needs a client secret. |
| `quarkus.keycloak.devservices.realm-path` | - | Tests import a realm file. The import replaces the default users and clients. |
| `quarkus.keycloak.devservices.users.*` | `alice`, `bob` | Test users are set without a realm file. A password defaults to the user name. |
| `quarkus.keycloak.devservices.roles.*` | `alice`: `admin,user`; other users: `user` | Test user roles are set without a realm file. |
| `quarkus.keycloak.devservices.enabled` | `true` | Tests must not start a Keycloak container. |
| `%test.quarkus.http.auth.basic` | - | Tests send real Basic credentials. `@TestSecurity` does not need it. |

`quarkus.test.oidc.token.*` are JVM system properties of `OidcWiremockTestResource`, not application properties. See [api.md](./api.md#oidc-test-client-and-wiremock-oidc-server).

## Import a realm into Keycloak Dev Services

```properties
%prod.quarkus.oidc.auth-server-url=https://idp.example.com/realms/acme
quarkus.keycloak.devservices.realm-path=quarkus-realm.json
```

Scope the explicit OIDC server URL to `%prod.` so Dev Services can register its own test URL. With `realm-path`, Dev Services use the realm file and do not create the default users and clients. Changes to `users.*` and `roles.*` have no effect then.

## Customize Dev Services test users

```properties
%test.quarkus.keycloak.devservices.users.duke=duke
%test.quarkus.keycloak.devservices.roles.duke=reader
%test.quarkus.keycloak.devservices.users.john=john
%test.quarkus.keycloak.devservices.roles.john=reader,writer
```

These users exist only in the test container and replace `alice` and `bob`. The maps apply only when no realm file is imported.

## Point the app at a WireMock OIDC server

```properties
%test.quarkus.oidc.auth-server-url=${keycloak.url:replaced-by-test-resource}/realms/quarkus
```

`OidcWiremockTestResource` sets `keycloak.url` when it starts. Keep a default value in the expression. Without it, the URL cannot be resolved during the build, so a Keycloak container starts too, although the application then uses WireMock.

## Profile-based fallback auth for tests

Requires the `quarkus-elytron-security-properties-file` extension.

```properties
# quarkus.oauth2.enabled for quarkus-elytron-security-oauth2
%test.quarkus.oidc.enabled=false
%test.quarkus.security.users.embedded.enabled=true
%test.quarkus.security.users.embedded.plain-text=true
%test.quarkus.security.users.embedded.users.scott=scott
%test.quarkus.security.users.embedded.roles.scott=reader
```

Tests then log in with HTTP Basic, while the other profiles keep the real provider. This works only for code that does not inject OIDC types such as `UserInfo`, because the OIDC extension is switched off for the test build.

## Enable Basic auth for tests that send Basic credentials

```properties
%test.quarkus.http.auth.basic=true
```

Needed only when tests send real Basic credentials. `@TestSecurity` works without it.

## See Also

- [./patterns.md](./patterns.md) - How these properties fit typical secured test workflows
- [../configuration/README.md](../configuration/README.md) - Profiles and property scoping across dev, test, and prod
- [../security-oidc/README.md](../security-oidc/README.md) - OIDC runtime properties beyond test-specific setup
- [../dev-services/README.md](../dev-services/README.md) - General Dev Services lifecycle and configuration
