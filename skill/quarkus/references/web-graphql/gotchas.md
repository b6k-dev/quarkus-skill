# Quarkus Web GraphQL Gotchas

Common GraphQL server and client pitfalls, symptoms, and fixes.

## Schema and operations

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Client error `Field 'createHero' in type 'Query' is undefined` | The typesafe client method for a mutation has no `@Mutation` | Add `@Mutation` to the client method |
| `errors[0].message` is `maximum query depth exceeded 21 > 20` and there is no `data` | `instrumentation-query-depth` is `20` by default | Raise the limit or reduce nesting |
| An input type is called `HeroInputInput` | The class is already called `HeroInput`, and the suffix `Input` is always added | Set the name with `@Input("HeroInput")`, or call the class `Hero` or `NewHero` |
| A batched field returns `System error` for every item, and the log shows `The size of the promised values MUST be the same size as the key list` | The batch method returned fewer or more entries than it got parents | Return one entry per parent in the same order, with `null` for a missing value |
| Subscribers miss events or get one twice, or a subscription ends with `System error` | The `BroadcastProcessor` is used from parallel mutations without `serialized()` and an overflow buffer | Publish as shown in [api.md](./api.md#subscriptions) |
| Introspection is available in production | Introspection is on by default | Set `quarkus.smallrye-graphql.field-visibility=no-introspection` |

## Error messages

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Client gets `System error` instead of the exception message | Runtime exceptions are hidden by default | List the exception class in `show-runtime-exception-message` |
| Access-denied error shows `System error` | The denial is a runtime exception and is hidden by default | Expected with default settings. The client sees no detail on purpose |
| `extensions.code` is missing | `code` is not in `error-extension-fields` | Add `code` to `error-extension-fields` |
| Checked exception message is sent to clients | Checked exception messages are shown by default | List the class in `hide-checked-exception-message` |

## Clients

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Injection fails at startup with `URL not configured for client. Please define the property quarkus.smallrye-graphql-client.<key>.url` | The injected key has no `url`. A `max-redirects` line alone does not set it. Tests wire the URL automatically, so the error shows only outside tests | Set `quarkus.smallrye-graphql-client.<key>.url` |
| Test client fails with `Connection refused: localhost/127.0.0.1:0` | The test port is `0`. `${test.url}` and `${quarkus.http.test-port}` also resolve to `0` | Build the client in the test from `@TestHTTPResource` ([patterns.md](./patterns.md)), or use a fixed test port with `${test.url}` |

## See Also

- [api.md](./api.md) - Error and client APIs
- [configuration.md](./configuration.md) - Error, limit, and client keys
- [../web-rest/gotchas.md](../web-rest/gotchas.md) - REST pitfalls
