# Quarkus Web GraphQL Configuration Reference

Use this file for SmallRye GraphQL server endpoint, UI, error visibility, query limits, and GraphQL client keys.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.smallrye-graphql.root-path` | `graphql` | Move the query endpoint (build time) |
| `quarkus.smallrye-graphql.ui.always-include` | `false` | Ship GraphiQL in production builds (build time) |
| `quarkus.smallrye-graphql.ui.enabled` | `true` | Turn GraphiQL off at runtime |
| `quarkus.smallrye-graphql.show-runtime-exception-message` | - | Send the message of named runtime exceptions to clients |
| `quarkus.smallrye-graphql.hide-checked-exception-message` | - | Hide the message of named checked exceptions |
| `quarkus.smallrye-graphql.default-error-message` | - | Change the text sent for hidden messages (`System error` when unset) |
| `quarkus.smallrye-graphql.error-extension-fields` | - | Add `exception`, `code`, `classification`, and other fields to each error's `extensions` |
| `quarkus.smallrye-graphql.unwrap-exceptions` | - | Report the cause of named wrapper exceptions instead of the wrapper |
| `quarkus.smallrye-graphql.print-data-fetcher-exception` | `true` in dev and test, `false` in prod | Log resolver exceptions server-side (build time) |
| `quarkus.smallrye-graphql.instrumentation-query-depth` | `20` | Reject deeply nested queries |
| `quarkus.smallrye-graphql.instrumentation-query-complexity` | - | Reject queries with too many data fields |
| `quarkus.smallrye-graphql.http.get.enabled` | `false` | Allow queries through HTTP GET |
| `quarkus.smallrye-graphql.schema-include-introspection-types` | `false` | Include `__Schema` and `__Type` in the schema file |
| `quarkus.smallrye-graphql.field-visibility` | `default` | Set `no-introspection` to turn off introspection fields (`__schema`, `__type`) |
| `quarkus.smallrye-graphql.events.enabled` | `false` | Enable observers for bootstrap and execution events (build time) |
| `quarkus.smallrye-graphql.metrics.enabled` | - | Enable metrics (build time). Without a metrics extension, the build logs a warning |
| `quarkus.smallrye-graphql.tracing.enabled` | - | Enable tracing (build time). On by default when `quarkus-opentelemetry` is added |
| `quarkus.smallrye-graphql-client."config-key".url` | - | Set the endpoint of a named client |
| `quarkus.smallrye-graphql-client."config-key".header."name"` | - | Send a fixed HTTP header with each request of a named client |
| `quarkus.smallrye-graphql-client."config-key".max-redirects` | - | Follow redirects for a named client |

## Endpoint and UI

```properties
quarkus.smallrye-graphql.root-path=api/graphql
quarkus.smallrye-graphql.ui.always-include=true
```

The UI path is `quarkus.smallrye-graphql.ui.root-path` (default `graphql-ui`), relative to the non-application root path.

## Error visibility

```properties
quarkus.smallrye-graphql.show-runtime-exception-message=org.acme.MissingFilm
quarkus.smallrye-graphql.error-extension-fields=exception,code,classification
```

Lists take fully qualified class names. A listed runtime exception returns its message. By default `extensions` holds only `classification`. When `error-extension-fields` is set, only the listed keys appear. Validation errors are an exception: they always keep `violations` and `classification`.

## Query limits

```properties
quarkus.smallrye-graphql.instrumentation-query-depth=10
quarkus.smallrye-graphql.parser-max-tokens=5000
```

`instrumentation-query-depth` limits the nesting of a query. `parser-max-tokens` limits its length; a longer query is cancelled while it is parsed.

## Client

```properties
quarkus.smallrye-graphql-client.galaxy.url=https://swapi-graphql.netlify.app/graphql
quarkus.smallrye-graphql-client.galaxy.header.X-Api-Key=${GALAXY_API_KEY}
```

The key `galaxy` matches `configKey` in `@GraphQLClientApi` or the qualifier value of `@GraphQLClient`.

For tests with a fixed `quarkus.http.test-port`, point the client at the test server:

```properties
%test.quarkus.smallrye-graphql-client.galaxy.url=${test.url}/graphql
```

With `quarkus.http.test-port=0` this setting resolves to port 0. Build the client in the test instead ([patterns.md](./patterns.md)). Without `url`, a test client calls `localhost` on the test port, so it fails with port 0 (see [gotchas.md](./gotchas.md)).

Header and token propagation to other services belong to [security-oidc-client](../security-oidc-client/README.md).

## See Also

- [../security-oidc-client/README.md](../security-oidc-client/README.md) - Access tokens for calls to other services
