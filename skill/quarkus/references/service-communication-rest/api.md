# Quarkus Service Communication REST API Reference

Use this file for outbound REST client APIs with short, copy-ready examples.

## Extension entry points

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-rest-client</artifactId>
</dependency>
```

Add a JSON extension for the message bodies. The Jackson variant is the usual choice:

- `io.quarkus:quarkus-rest-client-jackson` - Jackson, `application/json` by default
- `io.quarkus:quarkus-rest-client-jsonb` - JSON-B

The client is built on Quarkus REST. Server endpoints use `quarkus-rest` (see [../web-rest/README.md](../web-rest/README.md)).

## Minimal typed client

```java
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@Path("/inventory")
@RegisterRestClient(configKey = "inventory-api")
public interface InventoryClient {
    @GET
    ItemAvailability get();
}
```

`configKey` keeps configuration stable if the interface package or name changes.
Declarative clients are `@ApplicationScoped` by default. Use `quarkus.rest-client.<client>.scope` to change it (build time).

## Inject and use the client

```java
import jakarta.enterprise.context.ApplicationScoped;
import org.eclipse.microprofile.rest.client.inject.RestClient;

@ApplicationScoped
public class PricingService {
    @RestClient
    InventoryClient inventory;

    public ItemAvailability availability() {
        return inventory.get();
    }
}
```

Use `@RestClient` on the injection point; the interface type alone is not enough.
Calls on a plain return type are blocking. Keep them off the event loop, or use [reactive return types](#reactive-return-types).

## Request parameters

```java
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.PathParam;
import jakarta.ws.rs.QueryParam;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;
import org.jboss.resteasy.reactive.RestQuery;

@Path("/catalog")
@RegisterRestClient(configKey = "catalog-api")
public interface CatalogClient {
    @GET
    @Path("/items/{id}")
    Item get(@PathParam("id") String id,
             @QueryParam("expand") String expand,
             @RestQuery String locale);
}
```

`@RestQuery` is `@QueryParam` with an optional name: the method parameter name is used when the annotation has no value.
A `Map<String, String>` or `MultivaluedMap<String, String>` parameter with `@RestQuery` sends a variable set of query parameters.

## Query parameters on every call

```java
import io.quarkus.rest.client.reactive.ClientQueryParam;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@Path("/catalog")
@RegisterRestClient(configKey = "catalog-api")
@ClientQueryParam(name = "apiVersion", value = "${catalog.api-version}")
public interface CatalogClient {
    @GET
    @Path("/items")
    @ClientQueryParam(name = "format", value = "json")
    Item[] items();
}
```

`@ClientQueryParam` can sit on the interface or on a method. A `@QueryParam` method argument takes priority over any `@ClientQueryParam` with the same name.

## Headers on every call

```java
import java.util.UUID;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.HeaderParam;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.rest.client.annotation.ClientHeaderParam;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@Path("/partners")
@RegisterRestClient(configKey = "partner-api")
@ClientHeaderParam(name = "X-Service-Name", value = "pricing-service")
@ClientHeaderParam(name = "X-Api-Key", value = "${partner.api-key}")
public interface PartnerClient {
    @GET
    @ClientHeaderParam(name = "X-Trace-Id", value = "{traceId}")
    PartnerStatus status(@HeaderParam("X-Tenant") String tenant);

    default String traceId(String headerName) {
        return UUID.randomUUID().toString();
    }
}
```

- `value` can be a constant, `${config.key}`, or `{methodName}`.
- `{methodName}` calls a `default` or `static` method of the interface. The method takes no argument, one `String` (the header name), or a `ComputedParamContext`.
- `@HeaderParam` on a method argument sets the header from the call.
- Put the header on the interface when it applies to every method.

Basic auth:

```java
import io.quarkus.rest.client.reactive.ClientBasicAuth;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@RegisterRestClient(configKey = "partner-api")
@ClientBasicAuth(username = "${service.username}", password = "${service.password}")
public interface PartnerClient {
    // REST methods
}
```

Supply `service.username` and `service.password` at runtime (environment variables or another config source). Do not put them in source.

To forward headers of the incoming request, add `@RegisterClientHeaders` to the interface and list the headers in configuration; see [patterns.md](./patterns.md#pattern-forward-caller-headers).

## Override the target URL per call

```java
import io.quarkus.rest.client.reactive.Url;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.PathParam;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@Path("/tenants")
@RegisterRestClient(configKey = "tenant-api")
public interface TenantClient {
    @GET
    @Path("/{id}/health")
    HealthStatus health(@Url String baseUrl, @PathParam("id") String id);
}
```

A non-null `@Url` argument replaces the configured base URL for that call. The base URL is still mandatory in configuration.
Use it for exceptional routing; configured URLs are the normal case.

## Typed response with status and headers

```java
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.PathParam;
import org.jboss.resteasy.reactive.RestResponse;

@GET
@Path("/orders/{id}")
RestResponse<OrderSnapshot> getOrder(@PathParam("id") String id);
```

`RestResponse<T>` gives status and headers next to the body (`getStatus()`, `getHeaderString(...)`, `getLastModified()`).

It does not change the error handling: by default the client throws `ClientWebApplicationException` for status 400 and above, and no `RestResponse` is returned. To check error statuses yourself, set `quarkus.rest-client.<client>.disable-default-mapper=true` (see [configuration.md](./configuration.md)).

## Reactive return types

```java
import io.smallrye.mutiny.Uni;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.PathParam;

@GET
@Path("/quotes/{sku}")
Uni<Quote> quote(@PathParam("sku") String sku);
```

`Uni<T>` and `CompletionStage<T>` return without blocking. Each subscription to a `Uni` sends a new request, so `.onFailure().retry().atMost(3)` re-sends the call. A `CompletionStage` needs a new method call to retry.

## Streaming and Server-Sent Events

```java
import io.smallrye.mutiny.Multi;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.Produces;
import jakarta.ws.rs.core.MediaType;
import java.util.function.Predicate;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;
import org.jboss.resteasy.reactive.client.SseEvent;
import org.jboss.resteasy.reactive.client.SseEventFilter;

@Path("/prices")
@RegisterRestClient(configKey = "prices-api")
public interface PriceStreamClient {
    @GET
    @Produces(MediaType.SERVER_SENT_EVENTS)
    @SseEventFilter(HasPayload.class)
    Multi<String> stream();

    class HasPayload implements Predicate<SseEvent<String>> {
        @Override
        public boolean test(SseEvent<String> event) {
            return event.data() != null && !event.data().isEmpty();
        }
    }
}
```

- `Multi<String>` emits the payload of each event. Use `Multi<SseEvent<String>>` to read the event id and name too.
- Keep the filter. A keep-alive comment arrives as an event with an empty payload.
- A typed `Multi<Price>` works only when the server sends the header `X-SSE-Content-Type: application/json`, as Quarkus REST does. Without the header, or with a keep-alive comment and no filter, the `Multi` completes without any event and without an error. `Multi<SseEvent<Price>>` fails with a `ProcessingException` instead. For other servers, map the `String` with an `ObjectMapper`.
- `read-timeout` limits only the time until the response headers arrive, not the time between events. To end a stream that stays silent, add `.ifNoItem().after(...).fail()`.
- `RestMultiResponse<T>` extends `Multi<T>` and adds `response()`, a `Uni<BasicRestResponse>` with `status()` and `headers()`. Use it to read the status before the first item.
- Large request bodies: `InputStream`, `Multi<io.vertx.mutiny.core.buffer.Buffer>`, `File` and `Path` are sent without buffering them in memory. For large responses, return `InputStream`.

## Redirect handling

Redirects are followed only with `follow-redirects=true`:

```properties
quarkus.rest-client.extensions-api.follow-redirects=true
```

- `GET` and `HEAD` requests are repeated at the new location, without cookies. When the location has another origin, `Authorization` is removed too.
- After `303`, every method continues with a `GET`.
- Any other redirect of a `POST`, `PUT`, or `DELETE` is returned as a 3xx response.

To repeat a request with a body, send it again. `publishTo` has no `@Path`, so it calls exactly the given URL:

```java
import io.quarkus.rest.client.reactive.Url;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.core.Response;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@RegisterRestClient(configKey = "extensions-api")
public interface ExtensionsService {
    @POST
    @Path("/extensions")
    Response publish(Extension extension);

    @POST
    Response publishTo(@Url String location, Extension extension);
}
```

Pass `response.getLocation().toString()` as the location, and check its host before you send credentials to it.

A static interface method with `@ClientRedirectHandler`, which takes the `Response` and returns a `URI` or `null`, replaces the default rules. The request it causes has no body and no headers, and is a `GET` except after `307`. Do not use it for calls that need a body or a token.

## Client-side exception mapping

```java
import io.quarkus.rest.client.reactive.ClientExceptionMapper;
import jakarta.ws.rs.core.Response;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@RegisterRestClient(configKey = "inventory-api")
public interface InventoryClient {
    // REST methods

    @ClientExceptionMapper
    static RuntimeException map404(Response response) {
        if (response.getStatus() == 404) {
            return new UnknownItemException();
        }
        return null;
    }
}
```

Return an exception to throw it, or `null` to let the next mapper decide. `priority` orders the mappers. The method may also take a `java.lang.reflect.Method` argument.

Reading the response body in a mapper needs `@Blocking` (`io.smallrye.common.annotation.Blocking`) on the mapper, because mappers run on the event loop by default.

## Provider-based mappers and filters

```java
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.client.ClientRequestContext;
import jakarta.ws.rs.client.ClientRequestFilter;
import java.util.UUID;
import org.eclipse.microprofile.rest.client.annotation.RegisterProvider;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

public class DownstreamCorrelationFilter implements ClientRequestFilter {
    @Override
    public void filter(ClientRequestContext requestContext) {
        requestContext.getHeaders().putSingle("X-Request-Id", UUID.randomUUID().toString());
    }
}

@Path("/billing")
@RegisterRestClient(configKey = "billing-api")
@RegisterProvider(DownstreamCorrelationFilter.class)
public interface BillingClient {
    @GET
    @Path("/summary")
    BillingSummary summary();
}
```

- `@RegisterProvider` registers the class for this interface only. A class annotated with `@Provider` (`jakarta.ws.rs.ext`) is registered for every client, unless `quarkus.rest-client.provider-autodiscovery=false`.
- A `ResponseExceptionMapper<T>` (`org.eclipse.microprofile.rest.client.ext`) is a provider too. Its `toThrowable(Response)` returns the exception, or `null`.
- Response filters implement `jakarta.ws.rs.client.ClientResponseFilter`. A request filter that needs the Quarkus context can implement `org.jboss.resteasy.reactive.client.spi.ResteasyReactiveClientRequestFilter` instead.

## Programmatic clients

```java
import io.quarkus.rest.client.reactive.QuarkusRestClientBuilder;
import java.net.URI;
import java.util.concurrent.TimeUnit;

ExtensionsService extensions = QuarkusRestClientBuilder.newBuilder()
        .baseUri(URI.create("https://stage.code.quarkus.io/api"))
        .connectTimeout(2, TimeUnit.SECONDS)
        .readTimeout(5, TimeUnit.SECONDS)
        .register(DownstreamCorrelationFilter.class)
        .build(ExtensionsService.class);
```

Create such a client once and reuse it. Each `build` opens its own connection pool, so a new client per request leaves connections open. If you need a short-lived client, let the interface extend `java.io.Closeable` and create it in a try-with-resources block.

Use `build(Interface.class)` when your code creates the client instead of injecting it. The builder also has `followRedirects`, `disableDefaultMapper`, `clientHeadersFactory`, `clientLogger`, `proxyType` and `httpClientOptions`.

## Custom ObjectMapper per client

Requires `quarkus-rest-client-jackson`.

```java
import com.fasterxml.jackson.databind.DeserializationFeature;
import com.fasterxml.jackson.databind.ObjectMapper;
import io.quarkus.rest.client.reactive.jackson.ClientObjectMapper;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@RegisterRestClient(configKey = "legacy-api")
public interface LegacyClient {
    // REST methods

    @ClientObjectMapper
    static ObjectMapper objectMapper(ObjectMapper defaultObjectMapper) {
        return defaultObjectMapper.copy()
                .disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES);
    }
}
```

The method must be `static`. Its argument is the CDI `ObjectMapper`; always `copy()` it, never change it.

## Multipart for service integrations

```java
import jakarta.ws.rs.Consumes;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.core.MediaType;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;
import org.jboss.resteasy.reactive.PartType;
import org.jboss.resteasy.reactive.RestForm;

@Path("/imports")
@RegisterRestClient(configKey = "import-api")
public interface ImportClient {
    @POST
    @Consumes(MediaType.MULTIPART_FORM_DATA)
    ImportResult upload(@RestForm("file") byte[] file,
                        @RestForm @PartType(MediaType.APPLICATION_JSON) ImportMetadata metadata);
}
```

- `File`, `Path`, `byte[]`, `Buffer` and `FileUpload` parts are sent as `application/octet-stream`. Other parts are `text/plain` unless `@PartType` says otherwise.
- A file-type `@RestForm` parameter, or one with `@PartType`, implies `multipart/form-data` unless `@Consumes` is set. Plain `@RestForm` fields alone imply `application/x-www-form-urlencoded`.
- Use `ClientMultipartForm` (`org.jboss.resteasy.reactive.client.api.ClientMultipartForm`) when the parts are built at runtime.

Prefer JSON for ordinary calls. Use multipart only when binary payloads are part of the contract.

## See Also

- [../web-rest/README.md](../web-rest/README.md) - Server endpoints that consume and produce these payloads
- [../configuration/README.md](../configuration/README.md) - Config sources used by `${...}` values
