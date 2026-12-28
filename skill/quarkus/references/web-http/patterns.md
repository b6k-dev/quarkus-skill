# Quarkus Web HTTP Usage Patterns

Use these patterns for repeatable HTTP server configuration and testing workflows.

## Pattern: Enable HTTPS with the TLS registry

When to use: you want HTTPS on the main HTTP server and prefer named TLS configurations over legacy `quarkus.http.ssl.*` properties.

Example with PEM files:

```properties
%prod.quarkus.tls.https.key-store.pem.0.cert=/etc/certs/server.crt
%prod.quarkus.tls.https.key-store.pem.0.key=/etc/certs/server.key
%prod.quarkus.http.tls-configuration-name=https
%prod.quarkus.http.insecure-requests=redirect
```

- The HTTPS port is `quarkus.http.ssl-port`, by default `8443` (`8444` in tests).
- `insecure-requests=redirect` answers HTTP requests with `301` and an HTTPS `Location`. `disabled` closes the HTTP port. Both stop the startup when TLS is not configured.
- For several certificates (SNI), set `quarkus.tls.https.key-store.sni=true` and add more pairs (`pem.1.cert`, `pem.1.key`). `pem.order` sets their order, and the first pair is the default. With a JKS or PKCS12 store, put all certificates into one store with the same password for every alias, and do not set `alias`.
- To check client certificates, add `quarkus.tls.https.trust-store.pem.certs` and set `quarkus.http.ssl.client-auth`. See [../security-core/README.md](../security-core/README.md).

## Pattern: Reload certificates

When to use: certificates rotate on disk without restarting the application.

```properties
quarkus.tls.https.reload-period=1H
```

The HTTP server, the management interface, gRPC, and WebSocket servers then use the new certificate without a restart. For a manual reload, inject `TlsConfigurationRegistry`, call `reload()` on the named `TlsConfiguration`, and fire `new CertificateUpdatedEvent(name, configuration)` if it returns `true`.

## Pattern: Serve behind a reverse proxy

When to use: a trusted proxy terminates TLS or routes by host and path.

Example for a proxy that sends `X-Forwarded-*` headers:

```properties
%prod.quarkus.http.proxy.proxy-address-forwarding=true
%prod.quarkus.http.proxy.trusted-proxies=10.0.0.0/8
%prod.quarkus.http.proxy.enable-forwarded-host=true
%prod.quarkus.http.proxy.enable-forwarded-prefix=true
```

- `X-Forwarded-For`, `X-Forwarded-Proto`, and `X-Forwarded-Port` work with the first line alone. `X-Forwarded-Host` and `X-Forwarded-Prefix` are ignored without their own `enable-` property.
- Always set `trusted-proxies`. Without it, every client can send these headers and fake its address, scheme, and host.
- For a proxy that sends the standard `Forwarded` header, set `allow-forwarded=true` and drop the two `enable-` lines. This turns `X-Forwarded-*` off.
- Set both `allow-` properties only if the proxy sends both kinds. Quarkus then rejects requests whose values differ, unless `strict-forwarded-control=false`; `forwarded-precedence` then picks the winner.
- For a proxy that identifies itself with a client certificate, set `quarkus.http.ssl.client-auth=required` and use indexed `trusted-proxy` entries under `quarkus.http.proxy` with `subject-dn` instead of `trusted-proxies`.

## Pattern: Control accepted Host headers

When to use: you want protection against Host header injection.

```properties
%prod.quarkus.http.host-validation.allowed-hosts=api.example.com,internal.example.com
```

- Other hosts receive `400`. Behind a proxy, Quarkus checks the forwarded host, so configure the proxy headers first.
- Set `quarkus.http.host-validation.require-localhost=true` to accept only localhost names. It cannot be combined with `allowed-hosts`.
- When the server is bound to localhost and neither property is set, localhost validation is on in dev and prod.

## Pattern: Serve static resources

When to use: you serve HTML, CSS, JavaScript, or other static assets.

Place files in `src/main/resources/META-INF/resources`; `index.html` is served at `/`. A directory serves its `index.html` only with a trailing slash (`/sub/`); `/sub` and directories without `index.html` return 404. `GET` and `HEAD` static resources take precedence over REST endpoints, and reactive routes on the same path take precedence over static files. For files on disk:

```properties
quarkus.http.static-dir.path=static
quarkus.http.static-dir.endpoint=assets
```

Files in `static/` are served under `/assets/`. The path is relative to the working directory. The directory must exist, otherwise the application does not start.

- Browsers cache static resources for 24 hours by default. Tune this with `quarkus.http.static-resources.*`.
- Security annotations on REST resources do not protect static files. Use path policies (`quarkus.http.auth.permission.*`); see [../security-core/README.md](../security-core/README.md).
- For WebJars and mvnpm packages, add `quarkus-web-dependency-locator`. It serves WebJars at `/webjars/...`, mvnpm at `/_static/...`, and the import map at `/_importmap/generated_importmap.js`. Custom mappings go under `quarkus.web-dependency-locator.import-mappings`.

## Pattern: Serve a single-page application

When to use: the browser application has its own routes, such as `/orders/42`, and a page reload must return `index.html`.

```java
import io.vertx.ext.web.Router;
import jakarta.enterprise.event.Observes;

public class SpaRouting {
    void init(@Observes Router router) {
        router.getWithRegex("/(?!(?:api|q|assets)(?:/|$)).+").order(30000)
                .handler(rc -> rc.reroute("/"));
    }
}
```

The route runs only when no static file and no endpoint matched. List the prefixes of your API, of the non-application endpoints (`q`), and of the asset folder in the regular expression, so that a wrong path there still returns 404 instead of `index.html`.

## Pattern: Enable response compression

When to use: responses are large text or JSON payloads.

```properties
quarkus.http.enable-compression=true
```

Compression is disabled by default. Brotli is not available by default; add `br` to `quarkus.http.compressors` only if you accept the native image size cost. Responses compress only when the content type is in `compress-media-types` and the client sends `Accept-Encoding`. This applies to REST endpoints, reactive routes, and static resources. The default list covers JSON, HTML, CSS, JavaScript, and text types; `application/xml`, `image/svg+xml`, `text/markdown`, and `application/octet-stream` are not compressed unless added to the list.

Force or skip compression per endpoint with `@io.quarkus.vertx.http.Compressed` and `@io.quarkus.vertx.http.Uncompressed` on reactive routes and REST methods.

## Pattern: Add security headers and cache filters

When to use: every response needs headers such as `X-Content-Type-Options`, while assets need a different cache policy.

```properties
%prod,test.quarkus.http.header."Content-Security-Policy".value=default-src 'self'; frame-ancestors 'none'
quarkus.http.header."X-Content-Type-Options".value=nosniff
quarkus.http.header."X-Frame-Options".value=DENY

quarkus.http.filter.assets.matches=/assets/.*
quarkus.http.filter.assets.header."Cache-Control"=public, max-age=31536000, immutable
quarkus.http.filter.assets.methods=GET,HEAD
quarkus.http.filter.assets.order=100
```

The `Content-Security-Policy` is left out in dev mode, because it would block the inline scripts of the Dev UI. Header entries apply to all paths by default. For overlapping filters, higher `order` values take precedence. Do not put authentication or authorization logic in header filters.

## Pattern: Configure CORS

When to use: browser clients call the API from another origin.

```properties
quarkus.http.cors.enabled=true
quarkus.http.cors.origins=https://app.example.com,/https://([a-z0-9\\\\-_]+)\\\\.example\\\\.com/
quarkus.http.cors.methods=GET,POST
quarkus.http.cors.headers=Content-Type,Authorization
quarkus.http.cors.exposed-headers=Location
quarkus.http.cors.access-control-max-age=24H
```

In `application.properties`, escape regex escapes with four backslashes; with two, `\.` becomes `.` and `https://subXexample.com` matches. A refused origin gets `403` for simple requests and preflights, without an `Access-Control-Allow-Origin` header. When `origins` is unset, only same-origin requests are allowed. Use `return-exact-origins=false` with `origins=*` only for public endpoints without credentials. Do not mix these properties with the programmatic `HttpSecurity` CORS API.

## Pattern: Set SameSite attributes on cookies

When to use: cookies must not be sent on cross-site requests.

```properties
quarkus.http.same-site-cookie.session.value=Lax
```

Choose `Strict`, `Lax`, or `None` per cookie. `None` adds `Secure` unless `add-secure-for-none=false`. The client checker skips `SameSite=None` for user agents known to reject it.

The setting applies to cookies that are added through Vert.x, for example with `routingContext.response().addCookie(...)`. It does not change a `NewCookie` in a Jakarta REST response. Set the attribute in its builder: `new NewCookie.Builder("session").value(id).path("/").httpOnly(true).secure(true).sameSite(NewCookie.SameSite.LAX).build()`.

## Pattern: Test with random ports

When to use: tests run in parallel or ports are assigned by the operating system.

```properties
quarkus.http.test-port=0
quarkus.management.test-port=0
```

Inject `io.quarkus.vertx.http.HttpServer` to read `getPort()`, `getSecurePort()`, `getManagementPort()`, `getLocalBaseUri()`, and `getManagementBaseUri()`. In tests, inject URLs with `@TestHTTPResource`.

```java
import io.quarkus.test.common.http.TestHTTPResource;
import java.net.URI;

class InjectedUrls {
    @TestHTTPResource("/hello")
    URI application;

    @TestHTTPResource(value = "/health", management = true)
    URI managementHealth;

    @TestHTTPResource(value = "/hello", tls = true)
    URI secureApplication;
}
```

For the management interface, the configured management root path is added automatically, so `value = "/health"` resolves under `/q/health`. When the application has a default TLS configuration (`quarkus.tls.key-store.*`), the management interface uses HTTPS too, and its URLs also need `tls = true`.

## Pattern: Expose custom management endpoints

When to use: health or admin details must not be reachable from the application port.

```properties
quarkus.management.enabled=true
```

- Built-in endpoints such as `/q/health` move to port `9000` (`9001` in tests). The application port returns 404 for them.
- Routes registered on `ManagementInterface` are served at the root of that port, not under `/q`. See [api.md](./api.md#management-interface-router).
- In production, the interface listens on all addresses. Bind it with `quarkus.management.host=localhost` only if nothing outside the machine uses it; Kubernetes probes, for example, could not reach it.
- TLS, CORS, host validation, proxy, limits, and compression have their own settings under `quarkus.management.*`.

Every endpoint on this port is public by default. `quarkus.management.auth.enabled=true` alone does not change that, because a path is protected only by a policy. This example requires the role `ops` for everything except the health probes:

```properties
quarkus.management.auth.enabled=true
quarkus.management.auth.permission.probes.paths=/q/health/*
quarkus.management.auth.permission.probes.policy=permit
quarkus.management.auth.permission.ops.paths=/*
quarkus.management.auth.permission.ops.policy=ops-only
quarkus.management.auth.policy.ops-only.roles-allowed=ops
```

The users come from the identity providers of the application, for example with basic authentication. The policies under `quarkus.http.auth.*` do not apply to this port.

## Pattern: Add a reactive route filter

When to use: cross-cutting logic must run for every request handled by reactive routes, REST, or Servlets.

Declare routes as shown in `api.md`. Register filters with `@RouteFilter`; higher priority runs first and the method must call `rc.next()`.

```java
import io.quarkus.vertx.web.RouteFilter;
import io.vertx.ext.web.RoutingContext;
import jakarta.inject.Singleton;

@Singleton
class RequestHeaderFilter {
    @RouteFilter(100)
    void addHeader(RoutingContext rc) {
        rc.response().headers().set("X-Request-Source", "quarkus");
        rc.next();
    }
}
```

## Pattern: Configure graceful shutdown

When to use: in-flight HTTP requests need time to finish during deployment.

```properties
quarkus.shutdown.timeout=30S
quarkus.shutdown.delay-enabled=true
quarkus.shutdown.delay=5S
```

- Graceful shutdown is disabled by default. With a timeout, Quarkus stops accepting new requests and waits for active HTTP requests until the timeout ends. Only the HTTP extension supports this.
- During the delay, the application still answers requests, but the readiness check fails. This gives the infrastructure time to stop routing traffic. `delay-enabled` is a build-time property.
- On Kubernetes, the grace period of the Pod must be longer than delay plus timeout. Generated manifests set 10 seconds. See [../kubernetes/patterns.md](../kubernetes/patterns.md#pattern-roll-out-without-dropped-requests).
- To react to the start of the delay, put `@io.quarkus.runtime.ShutdownDelayInitiated` on a CDI bean method without arguments, or observe `ShutdownDelayInitiatedEvent`.

## Pattern: Listen on a Unix domain socket

When to use: a local sidecar or service mesh proxy connects over a socket.

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-transport-native-epoll</artifactId>
    <classifier>linux-x86_64</classifier>
</dependency>
```

```properties
quarkus.http.domain-socket=/var/run/io.quarkus.app.socket
quarkus.http.domain-socket-enabled=true
quarkus.vertx.prefer-native-transport=true
quarkus.http.host-enabled=false
```

- The dependency is the Netty native transport of your platform. On macOS, use `netty-transport-native-kqueue` with the classifier `osx-x86_64`.
- The process needs write permission on the socket path.
- `host-enabled=false` closes the TCP listener.
- Observe `DomainSocketServerStart` with `@ObservesAsync` to know when the socket is ready.

## Pattern: Issue Let's Encrypt certificates

When to use: you want automated ACME certificate issuance and renewal.

The domain must resolve to the application, and port 80 must be reachable from the Internet.

1. Set these properties and build the application. The first two are build-time properties.

   ```properties
   quarkus.tls.lets-encrypt.enabled=true
   quarkus.management.enabled=true
   %prod.quarkus.http.insecure-requests=redirect
   ```

2. In the project root, run `quarkus tls lets-encrypt prepare --domain=example.com`. It creates a self-signed certificate in `.letsencrypt/` and a `.env` file that puts it into the default TLS configuration.
3. Start the application with `java -jar target/quarkus-app/quarkus-run.jar`.
4. Request the certificate. Add `--insecure` while the management interface uses the self-signed certificate:

   ```bash
   quarkus tls lets-encrypt issue-certificate --domain=example.com --email=admin@example.com --management-url=https://localhost:9000
   ```

5. Renew it regularly, for example from a scheduled job:

   ```bash
   quarkus tls lets-encrypt renew-certificate --domain=example.com --management-url=https://localhost:9000
   ```

## Pattern: Create certificates for local HTTPS

When to use: you want HTTPS in dev mode without browser warnings.

```bash
quarkus tls generate-quarkus-ca --install --renew --truststore
quarkus tls generate-certificate --name my-cert
```

The first command creates a development CA at `$HOME/.quarkus/quarkus-dev-root-ca.pem` and installs it on the machine. The second creates a certificate signed by it in `.certs/` (`my-cert-keystore.p12`, `my-cert-truststore.p12`) and a matching `.env` file.

## Pattern: Protect against overload with load shedding

When to use: you want to reject low-priority requests under load instead of failing everything.

Add `io.quarkus:quarkus-load-shedding` and tune the request limit when needed:

```properties
quarkus.load-shedding.initial-limit=200
quarkus.load-shedding.max-limit=2000
```

Implement `RequestPrioritizer<RoutingContext>` for endpoints and `RequestClassifier<RoutingContext>` for cohorts `1` to `128`; both must be CDI beans. Priorities are `CRITICAL`, `IMPORTANT`, `NORMAL` (default), `BACKGROUND`, and `DEGRADED`. Non-application endpoints are `CRITICAL` by default. Only HTTP request/response is covered; gRPC, WebSocket, streaming, and messaging are not protected.

## Pattern: Enable the access log

When to use: you need request logs for auditing or traffic analysis.

```properties
quarkus.http.access-log.enabled=true
quarkus.http.access-log.pattern=combined
quarkus.http.access-log.exclude-pattern=/q/health.*
quarkus.http.access-log.log-to-file=true
```

`Authorization` is always masked. Other sensitive headers and cookies logged by `%{ALL_REQUEST_HEADERS}` (also used by the `long` pattern) are masked with `masked-headers` and `masked-cookies`. The `long` pattern logs the request line and all request headers, not bodies, but header values can still contain secrets.

## See Also

- [../security-core/README.md](../security-core/README.md) - Client certificates and authentication mechanisms
- [../kubernetes/README.md](../kubernetes/README.md) - Rollouts, probes, and the termination grace period
