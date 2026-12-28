# Quarkus Web REST API Reference

Use this file for runtime REST APIs with short, copy-ready examples.

## Extension entry points

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-rest</artifactId>
</dependency>
```

- JSON: `io.quarkus:quarkus-rest-jackson` (Jackson) or `io.quarkus:quarkus-rest-jsonb` (JSON-B).
- XML: `io.quarkus:quarkus-rest-jaxb`.
- Web links: `io.quarkus:quarkus-rest-links`; HAL: `io.quarkus:quarkus-hal` plus a JSON extension.
- Standard `application/problem+json` errors: `io.quarkiverse.httpproblem:quarkus-http-problem` (see `patterns.md`).
- Generated CRUD resources: `io.quarkus:quarkus-hibernate-orm-rest-data-panache` (see `patterns.md`).

## Minimal endpoint

```java
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/hello")
class GreetingResource {
    @GET
    public String hello() { return "hello"; }
}
```

Standard method annotations are `@GET`, `@HEAD`, `@POST`, `@PUT`, `@DELETE`, `@OPTIONS`, `@PATCH`. A custom method is an annotation meta-annotated with `@HttpMethod("NAME")`.

## Base path

```java
import jakarta.ws.rs.ApplicationPath;
import jakarta.ws.rs.core.Application;

@ApplicationPath("/api")
public class ApiApplication extends Application {}
```

Alternative: set `quarkus.rest.path=/api` (build-time property, resolved relative to `quarkus.http.root-path`).

## Request parameters

```java
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.jboss.resteasy.reactive.RestCookie;
import org.jboss.resteasy.reactive.RestHeader;
import org.jboss.resteasy.reactive.RestPath;
import org.jboss.resteasy.reactive.RestQuery;

@Path("/items/{id}")
class ItemResource {
    @GET
    public String get(@RestPath String id,
               @RestQuery String expand,
               @RestCookie("tenant") String tenant,
               @RestHeader("X-Request-Id") String requestId) {
        return id;
    }
}
```

`@RestPath` is optional when the parameter name matches a URI template variable. `@RestMatrix` and `@RestForm` bind matrix and form parameters. The Jakarta annotations (`@PathParam`, `@QueryParam`, `@HeaderParam`, `@CookieParam`, `@FormParam`, `@MatrixParam`) also work, but require an explicit name. Compile with `-parameters` so parameter names are available.

All request parameters accept `String` plus the following conversions:

- A `ParamConverter` from a registered `ParamConverterProvider`.
- Primitives and wrappers.
- A constructor taking one `String` (preferred over a static factory).
- A static `valueOf(String)` or `fromString(String)` method (`valueOf` wins unless the type is an enum, then `fromString` wins).
- `List<T>`, `Set<T>`, or `SortedSet<T>` where `T` has a converter, `String` constructor, or static factory. `@Separator(",")` splits a single query parameter value into a list.

`java.time` types such as `LocalDate` and `LocalDateTime` are supported with the JDK default format or `@DateFormat(pattern = "yyyy-MM-dd")`.

Group parameters in a container class or record and inject it with `@BeanParam`:

```java
import jakarta.ws.rs.BeanParam;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import org.jboss.resteasy.reactive.RestPath;
import org.jboss.resteasy.reactive.RestQuery;

record Parameters(@RestPath String id, @RestQuery String expand) {}

@Path("/items/{id}")
class ItemResource {
    @POST
    public String update(@BeanParam Parameters parameters) {
        return parameters.id() + ":" + parameters.expand();
    }
}
```

An unannotated parameter receives the request body as `File`, `byte[]`, `char[]`, `String`, `InputStream`, `Reader`, a primitive or wrapper, `BigDecimal`, `BigInteger`, JSON-P `JsonObject`/`JsonArray`/`JsonStructure`/`JsonValue`, Vert.x `Buffer`, or any type mapped from JSON. Context objects can be method parameters, `@Inject` fields, or constructor parameters: `UriInfo`, `HttpHeaders`, `SecurityContext`, `Request`, `ResourceInfo`, `SimpleResourceInfo`, `ResourceContext`, `Application`, `Configuration`, `Providers`, `Sse`, `ServerRequestContext`, Vert.x `HttpServerRequest`, and `HttpServerResponse`.

## Typed responses

```java
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.core.MediaType;
import jakarta.ws.rs.core.NewCookie;
import org.jboss.resteasy.reactive.RestResponse;
import org.jboss.resteasy.reactive.RestResponse.ResponseBuilder;

@Path("/fruits")
class FruitResource {
    @GET
    public RestResponse<Fruit> byId() {
        return ResponseBuilder.ok(new Fruit(), MediaType.APPLICATION_JSON_TYPE)
                .header("X-Cheese", "Camembert")
                .cookie(new NewCookie.Builder("Flavour").value("chocolate").build())
                .build();
    }
}
```

Prefer `RestResponse<T>` over raw `Response` when possible; it is strongly typed, so Quarkus registers the entity type for native reflection.

- Static status and headers: `@ResponseStatus(201)` and `@ResponseHeader(name = "X-Cheese", value = "Camembert")` (`org.jboss.resteasy.reactive`).
- Redirects: `RestResponse.seeOther(uri)`, `RestResponse.temporaryRedirect(uri)`, or throw `jakarta.ws.rs.RedirectionException`.
- File download: return `RestResponse<Path>` with a `Content-Disposition` header. `Path`, `PathPart`, `FilePart`, and Vert.x `AsyncFile` stream file contents.
- Caching: `@Cache` and `@NoCache` (`org.jboss.resteasy.reactive`) on a resource class or method set the `Cache-Control` header. `@NoCache` is short for `Cache-Control: no-cache`.
- Preconditions: inject `Request` and call `evaluatePreconditions(lastModified, entityTag)`. A non-null builder is a ready 304 or 412 response; null means proceed.

```java
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.core.EntityTag;
import jakarta.ws.rs.core.Request;
import jakarta.ws.rs.core.Response;
import java.time.Instant;
import java.util.Date;

@Path("/conditional")
class ConditionalResource {
    @GET
    public Response get(Request request) {
        Date modified = Date.from(Instant.parse("2026-01-01T00:00:00Z"));
        EntityTag tag = new EntityTag("v1");
        Response.ResponseBuilder conditional = request.evaluatePreconditions(modified, tag);
        return conditional != null ? conditional.build()
                : Response.ok("Some resource").lastModified(modified).tag(tag).build();
    }
}
```

## Multipart form handling

- `@RestForm` binds form and multipart parts as `String`, `FileUpload`, `Path`, `File`, or a POJO. `@PartType(MediaType.APPLICATION_JSON)` selects the media type used to read or write a typed part.
- `@RestForm(FileUpload.ALL) List<FileUpload>` receives every uploaded file part.
- `MultipartFormDataInput` exposes all parts as `Map<String, Collection<FormValue>>`.
- A part that cannot be read returns HTTP 400: `MultipartPartReadingException` for a JSON value of the wrong type, and a `WebApplicationException` with the `JsonParseException` as cause for invalid JSON syntax.

```java
import jakarta.ws.rs.Consumes;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.core.MediaType;
import java.util.ArrayList;
import java.util.List;
import org.jboss.resteasy.reactive.server.multipart.MultipartFormDataInput;

@Path("/uploads")
class UploadResource {
    @POST
    @Consumes(MediaType.MULTIPART_FORM_DATA)
    public List<String> upload(MultipartFormDataInput input) {
        List<String> names = new ArrayList<>();
        input.getValues().forEach((name, values) ->
                values.forEach(value -> names.add(name + ":" + value.getFileName())));
        return names;
    }
}
```

Move uploaded files to durable storage during request handling. Temp files are deleted when the response ends by default (`quarkus.http.body.delete-uploaded-files-on-end=true`) and written under `quarkus.http.body.uploads-directory`.

Two limits apply, and exceeding either returns HTTP 413: `quarkus.http.limits.max-form-attribute-size` (default 2048 bytes) for every part that is not a file, including JSON parts, and `quarkus.http.limits.max-body-size` (default 10 MB) for the whole request, including uploaded files.

### Multipart output

Return a POJO with `@RestForm` fields or a `MultipartFormDataOutput` from a method annotated `@Produces(MediaType.MULTIPART_FORM_DATA)`. Use `MultipartFormDataOutput` when parts must be added dynamically or need extra part headers. Returning multipart data is limited to blocking endpoints.

```java
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.Produces;
import jakarta.ws.rs.core.MediaType;
import org.jboss.resteasy.reactive.server.multipart.MultipartFormDataOutput;

@Path("/multipart")
class DownloadResource {
    @GET
    @Produces(MediaType.MULTIPART_FORM_DATA)
    public MultipartFormDataOutput getFile() {
        MultipartFormDataOutput form = new MultipartFormDataOutput();
        form.addFormData("status", "ready", MediaType.TEXT_PLAIN_TYPE);
        return form;
    }
}
```

## Reactive endpoints

```java
import io.smallrye.mutiny.Multi;
import io.smallrye.mutiny.Uni;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@GET
@Path("/latest")
public Uni<Fruit> latest() {
    return Uni.createFrom().item(new Fruit());
}

@GET
@Path("/stream")
public Multi<Fruit> stream() {
    return Multi.createFrom().items(new Fruit(), new Fruit());
}
```

Use `Uni` for one async value and `Multi` for streams. `CompletionStage` and `org.reactivestreams.Publisher` are also supported return types.

### Streaming responses

- `Multi` streams items. Response filters and exception mappers are not invoked for streamed responses because the response may already be written.
- Return `RestMulti` to set status or headers: `RestMulti.fromMultiData(multi).status(201).header("foo", "bar").build()`.
- When status or headers depend on an async result, use `RestMulti.fromUniResponse(uni, response -> response.data(), r -> Map.of("X-Header", List.of(r.header())))`.
- `.withDemand(n)` allows concurrent item processing (order is not guaranteed). `.encodeAsJsonArray(false)` emits separate JSON objects instead of one JSON array.

### Server-Sent Events and cancellation

Annotate a `Multi` method with `@RestStreamElementType(MediaType.APPLICATION_JSON)` to send each element as a JSON SSE event; this also implies `text/event-stream` without an explicit `@Produces`. For custom event names, return `Multi<OutboundSseEvent>` built from an injected `Sse` with `sse.newEventBuilder().name("book").data(book.title).build()`. Headers and status cannot be delayed via `RestMulti.fromUniResponse` for SSE.

Endpoints returning `Uni` support request cancellation: when the client closes the connection, the request pipeline is cancelled. Control this with `@Cancellable` (`org.jboss.resteasy.reactive.server`) on a resource class or method. Response filters are skipped when the connection drops, except those with `@ServerResponseFilter(cancellable = false)` and `ContainerResponseFilter` classes with `@Cancellable(false)`.

## JSON customization

Jackson ignores unknown properties and writes dates as ISO-8601 by default. Configure these with `quarkus.jackson.fail-on-unknown-properties` and `quarkus.jackson.write-dates-as-timestamps` (see `configuration.md`). JSON-B uses `io.quarkus.jsonb.JsonbConfigCustomizer`; provide an `ObjectMapperCustomizer` bean for Jackson:

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.module.SimpleModule;
import io.quarkus.jackson.ObjectMapperCustomizer;
import jakarta.inject.Singleton;

@Singleton
class Customiser implements ObjectMapperCustomizer {
    @Override
    public void customize(ObjectMapper mapper) {
        mapper.registerModule(new SimpleModule("custom"));
    }
}
```

If you provide your own `ObjectMapper` bean, inject `@All List<ObjectMapperCustomizer>` and apply every customizer; otherwise Jackson customizations from Quarkus and other extensions are not applied. `@JacksonMixin(Target.class)` on a mixin class registers it automatically. The same applies when you provide a custom `Jsonb` bean and `JsonbConfigCustomizer` beans.

`@JsonView` applies a view to returned POJOs and to request bodies:

```java
import com.fasterxml.jackson.annotation.JsonView;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;

public class Views {
    public static class Public {}
    public static class Private extends Public {}
}
public class User {
    @JsonView(Views.Private.class) public int id;
    @JsonView(Views.Public.class) public String name;
}
@Path("/users")
public class UserResource {
    @GET
    @JsonView(Views.Public.class)
    public User publicUser() { return new User(); }
    @POST
    public User create(@JsonView(Views.Public.class) User user) { return user; }
}
```

`@SecureField` from `quarkus-rest-jackson` on fields or getters (for example `rolesAllowed = "${role:admin}"`) hides them from users lacking the listed roles. Quarkus decides at build time, from the declared return type and `@Produces`, where the check applies. In cases that it does not recognize, every caller sees the field. Put `@Produces(MediaType.APPLICATION_JSON)` and `@EnableSecureSerialization` on the resource class, and check the remaining gaps in [patterns.md](./patterns.md#pattern-hide-sensitive-json-fields-by-role). Use `@DisableSecureSerialization` to opt out, but role expressions are still validated at startup. `rolesAllowed` supports the same property expressions as `@RolesAllowed`.

`@CustomSerialization` and `@CustomDeserialization` on a resource or method take a class implementing `BiFunction<ObjectMapper, Type, ObjectWriter>` or `BiFunction<ObjectMapper, Type, ObjectReader>` for per-endpoint customization. The reflection-free Jackson optimization is disabled by default and marked as a Technology Preview; enabling `quarkus.rest.jackson.optimization.enable-reflection-free-serializers` generates reflection-free serializers and deserializers at build time, except for Kotlin classes.

## Exception mapping

```java
import jakarta.ws.rs.core.MediaType;
import jakarta.ws.rs.core.Response;
import org.jboss.resteasy.reactive.RestResponse;
import org.jboss.resteasy.reactive.server.ServerExceptionMapper;

record ApiError(String message) {
}

class Mappers {
    @ServerExceptionMapper
    RestResponse<ApiError> map(UnknownFruitException x) {
        return RestResponse.ResponseBuilder.create(Response.Status.NOT_FOUND, new ApiError(x.getMessage()))
                .type(MediaType.APPLICATION_JSON)
                .build();
    }
}
```

- Set the media type. Without it, the error of an endpoint that returns `String` is sent as `text/plain`, with the `toString()` text of the entity as body.
- A mapper inside a resource class handles only exceptions from that resource class; a mapper outside a resource class is global.
- Mapper parameters can be the exception plus any context object or `ContainerRequestContext`. Return `RestResponse`, `Response`, or a `Uni` of either.
- Mapper methods do not run CDI interceptors by default; add the interceptor binding annotations to the mapper method to opt in.
- Use `@UnwrapException` on a wrapper exception type, or on a class with the wrapper types as its `value`, to reach the cause. Strategies are `UNWRAP_IF_NO_MATCH` (default), `UNWRAP_IF_NO_EXACT_MATCH`, and `ALWAYS`.
- The Jakarta REST way (`@Provider` implementing `ExceptionMapper<T>`) is also supported. See `patterns.md` for an example.

## Request/response filters

```java
import java.net.URI;
import java.util.Optional;
import jakarta.ws.rs.HttpMethod;
import jakarta.ws.rs.container.ContainerRequestContext;
import jakarta.ws.rs.container.ContainerResponseContext;
import jakarta.ws.rs.core.Response;
import org.jboss.resteasy.reactive.RestResponse;
import org.jboss.resteasy.reactive.server.ServerRequestFilter;
import org.jboss.resteasy.reactive.server.ServerResponseFilter;

class Filters {
    @ServerRequestFilter(preMatching = true)
    void rewrite(ContainerRequestContext ctx) {
        if ("yes".equals(ctx.getHeaderString("Cheese"))) {
            ctx.setRequestUri(URI.create("/cheese"));
        }
    }
    @ServerRequestFilter
    Optional<RestResponse<Void>> onlyGet(ContainerRequestContext ctx) {
        if (!ctx.getMethod().equals(HttpMethod.GET)) {
            return Optional.of(RestResponse.status(Response.Status.METHOD_NOT_ALLOWED));
        }
        return Optional.empty();
    }
    @ServerResponseFilter(cancellable = false)
    void shout(ContainerResponseContext response) {
        if (response.getEntity() instanceof String text) {
            response.setEntity(text.toUpperCase());
        }
    }
}
```

- Pre-matching filters (`preMatching = true`) run before endpoint matching, always on the event-loop thread; they can rewrite the request URI.
- Normal request filters default to the endpoint's thread. Add `nonBlocking = true` to run them on the event loop instead; they must then run before filters that require a worker thread.
- Request filters returning `Response`, `RestResponse`, or `Optional` can abort processing; return `Uni<RestResponse<?>>`/`Uni<Response>` for async abort.
- Response filters also run for handled exceptions, receive a `Throwable` parameter when one occurred, and modify the response context. `cancellable = false` keeps the filter running when the client disconnects.
- `@WithFormRead` (`org.jboss.resteasy.reactive.server`) on a request filter or endpoint forces the form body to be read and parsed before filters and the endpoint run, even when no form parameter is declared.
- `@NameBinding` restricts filters to annotated resource methods or classes. Jakarta REST `@Provider` implementations of `ContainerRequestFilter`/`ContainerResponseFilter` work too; add `@ConstrainedTo(RuntimeType.SERVER)` to keep a provider off REST Client calls.

## Execution model

Endpoint methods run on a worker thread by default, except methods returning `Uni`, `Multi`, `CompletionStage`, `org.reactivestreams.Publisher`, or Kotlin `suspend` functions, which run on the event-loop thread. Override the default with `@Blocking` or `@NonBlocking` on a method or class, or on the `Application` subclass to set the application default. `@RunOnVirtualThread` runs an endpoint on a virtual thread.

`@Transactional` does not change the thread; the return type decides. A method that returns `Uni` and uses JTA (Hibernate ORM, JDBC) needs an explicit `@Blocking`.

## Custom body readers and writers

Implement a `@Provider` `MessageBodyReader<T>`/`MessageBodyWriter<T>` to map another body type; extend `ServerMessageBodyWriter<T>` to write through the non-blocking server response. Add `@Consumes`/`@Produces` on the provider to restrict media types. `ReaderInterceptor`/`WriterInterceptor` providers wrap reads and writes.

## Web links

Add `quarkus-rest-links`. Mark methods that define links with `@RestLink(rel = "self")` (the relation defaults to the method name) and annotate methods that should emit them with `@InjectRestLinks` or `@InjectRestLinks(RestLinkType.INSTANCE)`. The entity type must contain or inherit an `id` field, an `@Id` field, or an `@RestLinkId` field (precedence: `@RestLinkId`, then `@Id`, then `id`). Example: `@Path("/records/{id}") @GET @RestLink(rel = "self") @InjectRestLinks(RestLinkType.INSTANCE) Record get(@RestPath String id)` emits links for the instance.

For HAL, add `quarkus-hal` and a JSON extension, then `@Produces({MediaType.APPLICATION_JSON, RestMediaType.APPLICATION_HAL_JSON})`; return `HalCollectionWrapper<T>` or `HalEntityWrapper<T>` (created with injected `HalService`) to add links programmatically. Inject `RestLinksProvider` for `getTypeLinks(Class)` and `getInstanceLinks(T)`.

## Endpoint inclusion

Build-time conditions (`@IfBuildProfile`, `@UnlessBuildProfile`, `@IfBuildProperty`, `@UnlessBuildProperty`) apply to resource and provider classes, unless an `Application` subclass overrides `getClasses()`/`getSingletons()`, in which case Quarkus uses only what that subclass returns. `@EndpointDisabled(name = "some.property", stringValue = "disable")` disables a resource at runtime, but does not work in native builds.
