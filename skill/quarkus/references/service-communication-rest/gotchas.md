# Quarkus Service Communication REST Gotchas

Common outbound REST client pitfalls, symptoms, and fixes.

## Injection and client registration

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Unsatisfied dependency for a client interface | The interface is missing `@RegisterRestClient`, or the injection point is missing `@RestClient` | Add both annotations |
| Client config is ignored | Properties are keyed by the fully qualified name, but the interface moved packages or the key does not match | Use `configKey` and the same key in `quarkus.rest-client.<key>.*` |

## Configuration mistakes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `IllegalArgumentException: Unable to determine the proper baseUrl/baseUri` on the first call | No `url` or `uri` property for the client, and no `baseUri` attribute on `@RegisterRestClient` | Set `quarkus.rest-client.<client>.url`. The client still injects without it |
| Startup fails with `Expected a long value, got "2S"` or `"500ms"` | Timeouts are plain milliseconds | Use `connect-timeout=2000` and `read-timeout=500` |
| Startup fails with `SRCFG00039: The config property quarkus.rest-client.enable-response-decompression.connect-timeout ...` | `quarkus.rest-client.enable-compression` is set, but the application has no `@RegisterRestClient` interface, only clients built with `QuarkusRestClientBuilder` | Remove the key and call `enableCompression(true)` on the builder |
| Startup fails with a proxy configuration error | Only one of `quarkus.proxy.<name>.username` or `password` is set | Set both, or neither |
| Deprecated proxy keys still in use | `proxy-address`, `proxy-user`, `proxy-password` and `non-proxy-hosts` are deprecated | Use `proxy-configuration-name` with a `quarkus.proxy.<name>.*` entry |
| Requests go to the wrong host | A `@Url` argument overrides the configured URL | Pass `null` to keep the configured URL, or stop passing `@Url` |
| The client returns the 3xx response instead of following it | `follow-redirects` is off by default, and a `@ClientRedirectHandler` alone does nothing | Set `quarkus.rest-client.<client>.follow-redirects=true`. A `POST` or `PUT` is not repeated even then, see [api.md](./api.md#redirect-handling) |
| A redirected `POST` arrives without its body, or a redirected call gets `401` | The request of a `@ClientRedirectHandler` has no body and no headers | Remove the handler. Send the request again, see [api.md](./api.md#redirect-handling) |

## Blocking and reactive mismatch

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Status 500, and the log shows `BlockingNotAllowedException` and `A blocking operation occurred on the IO thread` | A plain (blocking) client method runs on the event loop, for example in an endpoint that returns `Uni` | Return `Uni` or `CompletionStage` from the client method, or annotate the endpoint with `@Blocking` |
| `IllegalStateException: The current thread cannot be blocked` | `.await().indefinitely()` runs on the event loop | Return the `Uni`, and continue with `map` or `flatMap`. On a worker thread `await()` works, but it blocks the thread like a plain client method |
| `BlockingNotAllowedException` in an exception mapper that reads the body | Mappers run on the event loop by default | Annotate the mapper with `@Blocking` (`io.smallrye.common.annotation.Blocking`) |
| Retrying a `CompletionStage` result sends no new request | The request starts when the method is called. A `Uni` sends one request per subscription | Call the client method again for each attempt |

## Response and error mapping

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Every status 400 and above throws `ClientWebApplicationException`, also with the return type `Response` or `RestResponse<T>` | The default exception mapper is active for every return type | Map expected statuses with `@ClientExceptionMapper`. To get the status as a value, return `Response` or `RestResponse<T>` and set `quarkus.rest-client.<client>.disable-default-mapper=true` |
| A mapper applies to clients that should not use it | A `@Provider` mapper is registered for every client | Remove `@Provider` and use `@RegisterProvider` on the interface that needs it |

## Headers, auth, and transport settings

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Downstream rejects requests as unauthorized | The auth or tenant header is not sent | Add `@ClientHeaderParam`, `@HeaderParam`, `@ClientBasicAuth`, or `propagateHeaders` |
| Forwarded header is missing in a background job | Header propagation reads the incoming request, which a job does not have | Send the header explicitly from the job |
| HTTPS calls fail only in internal environments | The downstream certificate chain is not trusted | Configure `trust-store`, or a named TLS configuration |
| Calls stall under high concurrency | The pool is too small or the timeouts are at their defaults (30 s read) | Tune `connection-pool-size`, `connect-timeout`, and `read-timeout` per client |
| Multi-value query parameters arrive in the wrong format | The default style is `multi-pairs` | Set `query-param-style` to match the downstream |

## Scope and behavior changes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| One client instance is shared by every request | Declarative clients are `@ApplicationScoped` by default | Set `quarkus.rest-client.<client>.scope` (build time) if another scope is needed |
| `Authorization` or `Cookie` values appear in logs | Setting `logging.masked-headers` replaces the default `Authorization,Cookie` | List every header that must be masked, including those two |
| The log shows only the start of a body | `logging.body-limit` defaults to 100 characters | Raise it while troubleshooting |

## Testing blind spots

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Unit tests pass but the integration breaks | The test mocked the client and never exercised HTTP serialization, headers, or status mapping | Add a WireMock test for the request shape and error mapping |
| `@InjectMock` on the client is ignored in an integration test | Mocking does not apply to `@QuarkusIntegrationTest` | Use `@QuarkusTest`, or test against a stub server |
