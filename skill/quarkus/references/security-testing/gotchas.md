# Quarkus Security Testing Gotchas

Common security-testing pitfalls, symptoms, and fixes.

## `@TestSecurity` scope

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `@TestSecurity` appears to do nothing in an integration test | The annotation only works with `@QuarkusTest`; `@QuarkusIntegrationTest` requests stay anonymous | Use `@QuarkusTest` for shortcut identities, or send real credentials in `@QuarkusIntegrationTest` |
| Injected `JsonWebToken` or `UserInfo` is empty although `@OidcSecurity` or `@JwtSecurity` is set | Both `quarkus-test-security-oidc` and `quarkus-test-security-jwt` are on the test classpath, or only the one that does not match the application | Keep only `quarkus-test-security-oidc` for `quarkus-oidc`, or only `quarkus-test-security-jwt` for `quarkus-smallrye-jwt` |
| `@OidcSecurity` or `@JwtSecurity` has no effect | The annotation is used without `@TestSecurity`, or in a `@QuarkusIntegrationTest` | Combine it with `@TestSecurity` in a `@QuarkusTest` |
| Test passes authorization but misses token-dependent bugs | `@TestSecurity` bypasses real token parsing and provider interaction | Use bearer token tests when claims, token format, or OIDC behavior matter |
| A custom permission is not granted even though a `SecurityIdentityAugmentor` bean exists | `@TestSecurity` runs only the augmentors it lists | Add the augmentor class to `@TestSecurity(augmentors = ...)` |
| A call on the injected `JsonWebToken` throws `OIDCException` in a test with `introspectionRequired = true` | The test simulates an opaque access token, which has no readable claims | Read the caller from `SecurityIdentity` and the token data from `TokenIntrospection` |

## Mixed authentication mechanisms

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Basic auth tests fail while `@TestSecurity` tests pass | Basic auth fallback was never enabled in `%test` | Set `%test.quarkus.http.auth.basic=true` |
| Wrong identity is used in a mixed bearer and `@TestSecurity` test | With OIDC and Basic authentication, an `Authorization` header wins over the test identity. With SmallRye JWT, the test identity wins | Remove the header when you want the `@TestSecurity` identity. For real tokens with SmallRye JWT, leave out `@TestSecurity`, or set `%test.quarkus.smallrye-jwt.priority=1001` |
| Path-based auth tests behave unexpectedly | `authMechanism` was not selected or does not match the protected path | Set `@TestSecurity(authMechanism = "...")` and verify the path policy |

## OIDC and Dev Services

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Keycloak Dev Services does not start | `quarkus.oidc.auth-server-url` is already configured or the tenant is disabled | Remove the explicit server URL for Dev Services flows, or scope it to `%prod.` when production needs it |
| `@RolesAllowed` does not match the roles of the Dev Services users | Quarkus reads roles from the `groups` claim; a custom realm may put them in another claim | Check the `groups` claim of the token and `quarkus.oidc.roles.role-claim-path` |
| Dev Services startup is flaky in CI | Auth container startup exceeds the timeout | Increase `quarkus.devservices.timeout` and keep realm imports small |
| Changes to users or clients are ignored | A `realm-path` import replaces the default users and clients | Update the imported realm instead of only changing `quarkus.keycloak.devservices.users.*` |
| A Keycloak container starts although the test uses `OidcWiremockTestResource` | `${keycloak.url}` has no default value, so the server URL counts as not configured during the build | Write `${keycloak.url:replaced-by-test-resource}` (see [configuration.md](./configuration.md#point-the-app-at-a-wiremock-oidc-server)) |
| Tests fail to start with `Could not expand value` for a test user's password | The password refers to an environment variable that is not set | Use a literal password for users that exist only in tests |

## See Also

- [./patterns.md](./patterns.md) - Preferred workflow choices before debugging failures
- [../security-oidc/README.md](../security-oidc/README.md) - OIDC runtime troubleshooting and provider setup
- [../security-jwt/README.md](../security-jwt/README.md) - JWT claim and token-shape issues that often surface in tests
