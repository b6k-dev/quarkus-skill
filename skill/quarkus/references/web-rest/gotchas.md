# Quarkus Web REST Gotchas

Common REST pitfalls, symptoms, and fixes.

## Routing and parameter binding

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| A new endpoint returns 404 and the build log says `is not public and will therefore be ignored` | The resource method is package-private, protected, or private | Declare the resource method `public`. The class itself may stay package-private |
| Endpoint path is not where expected | `@ApplicationPath`, `quarkus.rest.path`, and `quarkus.http.root-path` are combined unexpectedly | Standardize on one base-path strategy and verify final path composition |
| A parameter is `null` after a Java parameter was renamed | `@RestPath`, `@RestQuery`, `@RestHeader`, and similar annotations without a value use the Java name. The build does not report a mismatch, not even with the path template | Put the public name into the annotation, such as `@RestQuery("name")` |
| Build fails with a duplicate endpoint error | Two methods resolve to the same path, HTTP method, and content types, even when only path parameter names differ | Change one route or set `quarkus.rest.fail-on-duplicate=false` to warn instead |
| Request filter sees no form values | Form body is read before filters only when a form parameter is declared or `@WithFormRead` is present | Add `@WithFormRead` to the endpoint or request filter |

## JSON behavior

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| HTTP 500 with a `NullPointerException` when a request has an empty JSON body | The body parameter is `null`. This is not an error for Quarkus REST | Declare the parameter as `@NotNull @Valid` (see [validation](../validation/gotchas.md)), or check for `null` |
| Unknown JSON fields are silently accepted | Jackson defaults to ignore unknown properties in Quarkus | Set `quarkus.jackson.fail-on-unknown-properties=true` |
| HTTP 500 only in the native executable, and the log shows `Jackson was unable to serialize type` | Quarkus cannot see the type behind a raw `Response` return type | Return the type itself or `RestResponse<T>`, or annotate the class with `@RegisterForReflection` |
| Extension-provided JSON behavior disappears | Custom `ObjectMapper` or `Jsonb` producer ignored Quarkus customizers | Inject and apply all customizer beans in custom producers |
| Callers without the role see a `@SecureField` value | Quarkus did not recognize the declared return type at build time, for example a `Response` without a JSON `@Produces`, an `Optional<T>`, or a `Uni<RestResponse<T>>`. Arrays and `Multi` are never covered | Put `@Produces(MediaType.APPLICATION_JSON)` and `@EnableSecureSerialization` on the resource class, return a `List<T>` instead of an array or a `Multi`, and test the output. See [patterns.md](./patterns.md#pattern-hide-sensitive-json-fields-by-role) |
| Startup fails with `SRCFG00011: Could not expand value ...` in `QuarkusSecurityRolesAllowedConfigSource` | A `${...}` expression in `@SecureField(rolesAllowed = ...)` has no value. Quarkus checks it even with `@DisableSecureSerialization` | Set the property, or add a default: `${role:admin}` |

## Multipart uploads

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Upload of a large file fails with HTTP 413 | The request exceeds `quarkus.http.limits.max-body-size` (10 MB) | Increase the limit |
| Multipart request with a small file but large JSON part fails with HTTP 413 | A non-file part exceeds `quarkus.http.limits.max-form-attribute-size` (2048 bytes) | Increase the limit, or send the part as a file |
| Uploaded file is unavailable after request completion | File remained in temp storage and was cleaned up | Move uploads to durable storage during request handling |
| Multipart request with a JSON part returns HTTP 400 with an empty body | The part has invalid JSON syntax (`WebApplicationException` with a `JsonParseException` as cause), or a value of the wrong type (`MultipartPartReadingException`) | Map both exceptions to customize the response |

## Threading and filters

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Event-loop blocked warnings or degraded throughput | Blocking code runs on IO thread | Use reactive APIs or `@Blocking` |
| Filter behavior differs between endpoints | Filters follow the endpoint threading model | Use `@ServerRequestFilter(nonBlocking = true)` when event-loop pre-processing is required |
| Response filter does not run after the client disconnects | Response filters are skipped on closed connections unless explicitly non-cancellable | Use `@ServerResponseFilter(cancellable = false)`, or `@Cancellable(false)` on a class that implements `ContainerResponseFilter` |

## Streaming and events

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| An SSE connection closes, and the log shows `BackPressureFailure: Could not emit item downstream due to lack of requests` | The endpoint returns a `BroadcastProcessor` directly, and two events came quickly one after the other | Add an overflow buffer (see [../concurrency/patterns.md](../concurrency/patterns.md#pattern-send-live-events-to-many-subscribers)) |
| Response filter or exception mapper does not run for a stream | Streamed `Multi` responses may already be written | Set status and headers before streaming with `RestMulti` |

## Exception mapping

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Custom mapper for `JsonMappingException` is not invoked | Built-in mapper for subtype (`MismatchedInputException`) takes precedence | Disable selected built-in mapper with `quarkus.rest.exception-mapping.disable-mapper-for` |
| Exception context is missing in logs | Quarkus REST suppresses some exception logs by default | Raise relevant REST log categories to `DEBUG` |
| A mapper is not called for an exception that comes at transaction commit, and the client gets status 500 | The exception is wrapped in `ArcUndeclaredThrowableException`, and a general mapper for `Exception` or `Throwable` handles the wrapper, for example the one in `quarkus-http-problem` | Add `@UnwrapException` as shown in [../data-orm/api.md](../data-orm/api.md#optimistic-locking) |
| CDI interceptor on an exception mapper method does not run | `@ServerExceptionMapper` methods do not run CDI interceptors by default | Add the interceptor binding annotation to the mapper method |

## Endpoint inclusion

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Runtime property does not disable an endpoint in a native executable | `@EndpointDisabled` does not work in native builds | Use build-time profile or property conditions to exclude the resource from the native build |

## See Also

- [../data-orm/README.md](../data-orm/README.md) - Optimistic locking and conflicts at commit
- [../concurrency/README.md](../concurrency/README.md) - Live events for many subscribers
