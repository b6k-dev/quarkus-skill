# Quarkus Web HTTP API Reference

Use this file for runtime HTTP server APIs, reactive routes, router hooks, TLS registry, CORS setup, management router, and load shedding extension points.

## Extension entry points

- `io.quarkus:quarkus-vertx-http`: Vert.x HTTP server, `Router`, static resources, and `HttpServer` injection. Added automatically by `quarkus-rest` and `quarkus-reactive-routes`.
- `io.quarkus:quarkus-reactive-routes`: `@Route`, `@RouteBase`, `@RouteFilter`, and `RoutingExchange`.
- `io.quarkus:quarkus-tls-registry`: central TLS configuration. Automatically included by compatible extensions such as Quarkus REST, gRPC, GraphQL client, and Reactive Routes.
- `io.quarkus:quarkus-load-shedding`: experimental overload protection for HTTP requests.
- `io.quarkus:quarkus-web-dependency-locator`: version-agnostic WebJars and mvnpm resources plus import maps.
- `io.quarkus:quarkus-undertow`: Servlet support only; most applications do not need it.

## Server lifecycle and server information

Quarkus asynchronously fires `HttpServerStart`, `HttpsServerStart`, and `DomainSocketServerStart` after the matching server starts listening. Observe them with `@ObservesAsync`; `StartupEvent` fires before the HTTP server is listening.

```java
import io.quarkus.vertx.http.HttpServerStart;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.ObservesAsync;

@ApplicationScoped
class HttpStartedListener {
    void onStarted(@ObservesAsync HttpServerStart start) {
        // The HTTP server is now listening on the configured host and port.
    }
}
```

Inject `io.quarkus.vertx.http.HttpServer` to read runtime listener values: `getPort()`, `getSecurePort()`, `getManagementPort()`, `getLocalBaseUri()`, and `getManagementBaseUri()` (an `Optional<URI>`).

## Customize Vert.x server options

Use this for Vert.x options that have no `quarkus.http.*` property. Implement `io.quarkus.vertx.http.HttpServerOptionsCustomizer` as a CDI bean. The interface has default no-op methods `customizeHttpServer(HttpServerOptions)`, `customizeHttpsServer(HttpServerOptions)`, and `customizeDomainSocketServer(HttpServerOptions)`.

```java
import io.quarkus.vertx.http.HttpServerOptionsCustomizer;
import io.vertx.core.http.HttpServerOptions;
import jakarta.inject.Singleton;

@Singleton
class ServerOptions implements HttpServerOptionsCustomizer {
    @Override
    public void customizeHttpServer(HttpServerOptions options) {
        options.setTcpKeepAlive(true);
    }
}
```

## Reactive routes

Add `quarkus-reactive-routes`. Annotate a non-private, non-static method of a CDI bean with `@io.quarkus.vertx.web.Route`; a class without a scope annotation gets `@Singleton`. `@Route` is repeatable and supports `path`, `regex`, `methods`, `type` (`NORMAL`, `BLOCKING`, `FAILURE`), `order` (positive; lower values run first), `produces`, and `consumes`. When both `path` and `regex` are set, `regex` wins. With no path or regex, the path is derived from the method name. `@Blocking` overrides the `type` attribute.

`@RouteBase` sets a path prefix and default `produces` and `consumes` for all routes in the class.

```java
import io.quarkus.vertx.web.Body;
import io.quarkus.vertx.web.Param;
import io.quarkus.vertx.web.Route;
import io.quarkus.vertx.web.RouteBase;

@RouteBase(path = "/greetings", produces = "application/json")
class GreetingRoutes {
    static class Greeting {
        public String name;
    }

    @Route(path = "/:name", methods = Route.HttpMethod.GET)
    Greeting greet(@Param String name) {
        Greeting greeting = new Greeting();
        greeting.name = name;
        return greeting;
    }

    @Route(path = "/echo", methods = Route.HttpMethod.POST)
    Greeting echo(@Body Greeting greeting) {
        return greeting;
    }
}
```

Accepted handler parameters:

- `RoutingContext`, `RoutingExchange`, `HttpServerRequest`, `HttpServerResponse`, and their Mutiny variants.
- `@Param`: `String`, `Optional<String>`, or `List<String>`.
- `@Header`: `String`, `Optional<String>`, or `List<String>`.
- `@Body`: `String`, `Buffer`, `JsonObject`, `JsonArray`, or a POJO mapped from JSON.
- A failure handler with `type = Route.HandlerType.FAILURE` declares a single parameter extending `Throwable`.

A `void` route method must end the response or request; `RoutingExchange` helpers such as `ok(...)` do this for you. Otherwise return `String`, `Buffer`, or an object serialized as JSON (setting `application/json` when no content type is set). A `Uni<T>` failure or `null` produces HTTP 500; `Uni<Void>` produces 204. Bean Validation `@Valid` works on `@Param` and `@Body` parameters and on returned objects or `Uni` items; invalid parameters return 400, invalid returned items return 500, and JSON error responses use the Problem format when the request accepts JSON. Only `@Valid` is supported on return types.

### Stream responses

`Multi<String>`, `Multi<Buffer>`, and `Multi<Object>` write items chunked; objects are serialized one per chunk. Set `produces` to choose a stream format:

- `ReactiveRoutes.ND_JSON` (`application/x-ndjson`): newline-delimited JSON; put it first in `produces`.
- `ReactiveRoutes.APPLICATION_JSON`: streamed JSON array; `Multi<Buffer>` is not supported and `Multi<Void>` produces an empty array.
- `ReactiveRoutes.EVENT_STREAM` (`text/event-stream`): server-sent events; implement `ReactiveRoutes.ServerSentEvent<T>` (`data()`, optional `event()` and `id()`) to customize event fields.

Return the `Multi` directly. `ReactiveRoutes.asJsonStream`, `asJsonArray`, and `asEventStream` are deprecated and incompatible with the Quarkus security layer.

```java
import io.quarkus.vertx.web.ReactiveRoutes;
import io.quarkus.vertx.web.Route;
import io.smallrye.mutiny.Multi;

class StreamingRoutes {
    @Route(path = "/events", produces = ReactiveRoutes.EVENT_STREAM)
    Multi<String> events() {
        return Multi.createFrom().items("one", "two");
    }
}
```

## Observe the Router and register filters

Inject the Vert.x Web `Router` by declaring a CDI observer. The order decides which route answers a path first:

| Order of your route | Runs |
|---------------------|------|
| None, or below `10000` | Before static files, Servlets, and REST endpoints |
| `20000` | After static files and Servlets, before REST endpoints, which have `20500` |
| `30000` | After REST endpoints, for paths that nothing else matches |

`io.quarkus.vertx.http.runtime.RouteConstants` has constants for the built-in orders.

```java
import io.vertx.ext.web.Router;
import jakarta.enterprise.event.Observes;

class CustomRoutes {
    void init(@Observes Router router) {
        router.get("/status").order(20000)
                .handler(rc -> rc.response().end("ok"));
    }
}
```

The Mutiny variant `io.vertx.mutiny.ext.web.Router` is also available. Router access comes from `quarkus-vertx-http`.

`@io.quarkus.vertx.web.RouteFilter(value)` marks a filter method that takes exactly one `RoutingContext` and returns `void`. Higher `value` priority runs first; the filter must call `rc.next()` to continue the chain. Filters apply to Servlets, Jakarta REST resources, and reactive routes.

## TLS registry API

Inject `io.quarkus.tls.TlsConfigurationRegistry`: `getDefault()`, `get(name)`, and `register(name, configuration)` return or manage `io.quarkus.tls.TlsConfiguration` objects. `TlsConfiguration` provides `createSSLContext()`, `getSSLOptions()`, `getKeyStoreOptions()`, `getTrustStoreOptions()`, `reload()`, `isTrustAll()`, `usesSni()`, and `getName()`.

```java
import io.quarkus.tls.TlsConfiguration;
import io.quarkus.tls.TlsConfigurationRegistry;
import jakarta.inject.Inject;
import jakarta.inject.Singleton;

@Singleton
class TlsLookup {
    @Inject
    TlsConfigurationRegistry registry;

    TlsConfiguration https() {
        return registry.get("https").orElseThrow();
    }
}
```

`TlsConfiguration.reload()` reloads keystores, truststores, and CRLs and returns `true` when the operation succeeds. To notify listeners, fire `io.quarkus.tls.CertificateUpdatedEvent(name, configuration)` after a successful reload; HTTP, REST, gRPC, WebSocket servers, the management interface, and Quarkus REST Client handle periodic reload events automatically.

## CORS programmatic API

Configure CORS either with properties or programmatically, never both. Observe `io.quarkus.vertx.http.security.HttpSecurity` and call `cors(...)` with origins or a built `io.quarkus.vertx.http.security.CORS` object. The `CORS.builder()` supports `origin`/`origins`, `method`/`methods`, `header`/`headers`, `exposedHeader`/`exposedHeaders`, `accessControlMaxAge(Duration)`, `accessControlAllowCredentials(...)`, and `returnExactOrigins(boolean)`.

```java
import io.quarkus.vertx.http.security.CORS;
import io.quarkus.vertx.http.security.HttpSecurity;
import jakarta.enterprise.event.Observes;

class CorsSetup {
    void configure(@Observes HttpSecurity httpSecurity) {
        httpSecurity.cors(CORS.builder()
                .origin("https://example.com")
                .method("GET")
                .header("Content-Type")
                .build());
    }
}
```

The observer runs only when `quarkus-security` is on the classpath, which every security extension brings along. Without it, the settings are ignored.

`HttpSecurity` also exposes CSRF and authentication mechanism hooks; see `security-core` for those.

## Management interface router

When `quarkus.management.enabled=true`, observe `io.quarkus.vertx.http.ManagementInterface` and register routes on `mi.router()`. Paths are relative to `/`; the observer is not called when the management interface is disabled.

```java
import io.quarkus.vertx.http.ManagementInterface;
import jakarta.enterprise.event.Observes;

class ManagementRoutes {
    void register(@Observes ManagementInterface mi) {
        mi.router().get("/admin").handler(rc -> rc.response().end("admin"));
    }
}
```

## Load shedding extension points

`io.quarkus.load.shedding.RequestPrioritizer<R>` (`appliesTo(Object)`, `priority(R)`) assigns one of `RequestPriority.CRITICAL`, `IMPORTANT`, `NORMAL`, `BACKGROUND`, or `DEGRADED`; `NORMAL` is the fallback. `RequestClassifier<R>` (`appliesTo(Object)`, `cohort(R)`) assigns a cohort from `1` to `128`. For HTTP requests, `R` is `io.vertx.ext.web.RoutingContext`.

Both interfaces must be implemented by CDI beans; non-beans are ignored. With multiple beans, CDI typesafe resolution and `@Priority` rules apply (highest priority retained; otherwise sorted descending).

```java
import io.quarkus.load.shedding.RequestPrioritizer;
import io.quarkus.load.shedding.RequestPriority;
import io.vertx.ext.web.RoutingContext;
import jakarta.inject.Singleton;

@Singleton
class CheckoutPriority implements RequestPrioritizer<RoutingContext> {
    @Override
    public boolean appliesTo(Object request) {
        return request instanceof RoutingContext rc
                && rc.normalizedPath().startsWith("/checkout");
    }

    @Override
    public RequestPriority priority(RoutingContext request) {
        return RequestPriority.IMPORTANT;
    }
}
```
