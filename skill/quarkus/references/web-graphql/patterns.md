# Quarkus Web GraphQL Patterns

Use this file for complete GraphQL workflows. Declarations are in [api.md](./api.md); properties are in [configuration.md](./configuration.md).

## Pattern: Return a business error with a code

When to use:

- A client must tell "not found" apart from a server failure.

Steps:

1. Create the exception with `@ErrorCode` ([api.md](./api.md#errors)).
2. List its class in `show-runtime-exception-message`, because runtime exception messages are hidden by default.
3. List `code` in `error-extension-fields`, so the code is sent.
4. Throw it from the resolver.

Client result: `errors[0].message` is the exception message and `errors[0].extensions.code` is `FILM_NOT_FOUND`.

## Pattern: Batch a nested collection

When to use:

- A list field needs data from a second source, and resolving each parent separately would query once per item.

Steps:

1. Declare the field as a `@Source` method that takes `List<Parent>` and returns `List<List<Child>>`, or a list of single values ([api.md](./api.md#field-resolvers-source)).
2. Load the children for all parents in one query, then group them by parent.
3. Return the groups in the same order as the parents.

A query for three studios calls the batch method once, with all three studios as the list.

## Pattern: Protect an operation

When to use:

- Some queries or mutations must be restricted to roles.

Steps:

1. Add `quarkus-security` and an identity provider from [security-core](../security-core/README.md).
2. Put `@RolesAllowed` on the operation ([api.md](./api.md#authorization)).
3. Test both paths with `@TestSecurity` (see below).

A denied call returns HTTP 200 with an `errors` entry, not HTTP 401.

## Pattern: Test a GraphQL API with the typesafe client

When to use:

- A `@QuarkusTest` should call the same API the application serves, without an HTTP client by hand.

Steps:

1. Add `quarkus-smallrye-graphql-client` (compile scope, the client interface is in main code) and `quarkus-test-security` (test scope).
2. Define a `@GraphQLClientApi` interface for the operations under test ([api.md](./api.md#typesafe-client)).
3. Build the client in the test from the URL of the test server. `@TestHTTPResource` gives that URL for any test port, including `0`.
4. Assert on the returned objects, or on `GraphQLClientException.getErrors()` for failed calls.

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import java.net.URL;

import org.junit.jupiter.api.Test;

import io.quarkus.test.common.http.TestHTTPResource;
import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.security.TestSecurity;
import io.smallrye.graphql.client.typesafe.api.TypesafeGraphQLClientBuilder;

@QuarkusTest
class FilmApiTest {

    @TestHTTPResource("/graphql")
    URL graphqlUrl;

    @Test
    @TestSecurity(user = "alice", roles = "admin")
    void adminReadsSecret() {
        GalaxyClient galaxy = TypesafeGraphQLClientBuilder.newBuilder()
                .endpoint(graphqlUrl.toString())
                .build(GalaxyClient.class);

        String secret = galaxy.secret();

        assertEquals("s3cret", secret);
    }
}
```

## See Also

- [api.md](./api.md) - Annotations, client interfaces, and runtime helpers
- [configuration.md](./configuration.md) - Endpoint, error, and client keys
- [gotchas.md](./gotchas.md) - Symptom tables
- [../testing/README.md](../testing/README.md) - `@QuarkusTest` and test profiles
- [../security-core/README.md](../security-core/README.md) - Authentication mechanisms and role checks
