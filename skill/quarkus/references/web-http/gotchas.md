# Quarkus Web HTTP Gotchas

Common HTTP server pitfalls, symptoms, and fixes.

## Startup, ports, and paths

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| HTTP server not yet listening in an observer | `StartupEvent` fires before the listener is ready | Observe `HttpServerStart`, `HttpsServerStart`, or `DomainSocketServerStart` with `@ObservesAsync` |
| A URL contains port `0` | The code read `quarkus.http.port` or `quarkus.http.test-port` before the server started, for example in a `StartupEvent` observer or in a field of an early bean. The assigned port is available only afterwards | Inject `HttpServer`, or `@TestHTTPResource` in tests, and read the port when you need it |
| Application endpoints appear under an unexpected prefix | `quarkus.http.root-path` also shifts REST paths, and `quarkus.rest.path` is relative to it | Decide the root path first, then set REST and non-application paths relative to it |
| Management endpoints ignore the application root path | `quarkus.management.root-path` defaults to `/q` and is independent of HTTP root paths | Set `quarkus.management.root-path` explicitly when needed |
| Startup fails after setting `insecure-requests` to `redirect` or `disabled` | No TLS certificate is configured for the HTTP server | Configure a TLS registry configuration and set `quarkus.http.tls-configuration-name`, or set `insecure-requests=enabled` |

## TLS and certificates

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Named TLS configuration misses a keystore or truststore | Named configurations are independent buckets; the unnamed configuration is not inherited | Repeat required settings in the named bucket or reference the correct certificate name |
| Some SNI hostnames present the wrong certificate | PEM order is lexicographic by default, or JKS/PKCS12 aliases use different passwords | Set `quarkus.tls.key-store.pem.order`, or use one store with identical passwords and no `alias` |
| Certificate changes are not picked up | No periodic reload or event fired after a manual `reload()` | Set `quarkus.tls.reload-period` (or `quarkus.http.ssl.certificate.reload-period` for legacy config), or fire `CertificateUpdatedEvent` after `TlsConfiguration.reload()` |
| Production server trusts every client certificate | `quarkus.tls.trust-all=true` left in configuration | Remove it; reserve trust-all for tests |

## Reverse proxy and CORS

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Clients can spoof host, scheme, or client address | Enabling `quarkus.http.proxy.proxy-address-forwarding` without `trusted-proxies`: all addresses are trusted, and `X-Forwarded-*` is on by default | Set `quarkus.http.proxy.trusted-proxies` to the proxy networks; set `allow-x-forwarded=false` if only `Forwarded` is used |
| `400` for every request behind a proxy | Host validation sees the internal host name, because `X-Forwarded-Host` is ignored by default | Set `proxy-address-forwarding=true` and `enable-forwarded-host=true`, and list the public host in `quarkus.http.host-validation.allowed-hosts` |
| An origin from `quarkus.http.cors.origins` is refused with `403` | An `HttpSecurity` observer calls `cors(...)`, and its settings replace those from the properties | Configure CORS in one place only |
| CORS accepts an origin the regex should refuse, such as `https://subXexample.com` | Two backslashes in `application.properties` leave the dot unescaped | Escape regex backslashes as `\\\\` (four in the file) and test the resulting pattern |
| Browser refuses a request with credentials although `origins=*` is set | With a wildcard, the response contains `Access-Control-Allow-Credentials: false` | List the exact origins, then credentials are allowed by default. Do not add `access-control-allow-credentials=true` to `*`: every site could then call the API with the cookies of the user |

## Static resources, compression, and routes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| REST endpoint is shadowed by a static file | Static `GET` and `HEAD` resources take precedence over REST endpoints; a reactive route on the same path takes precedence over both | Rename the static file or move it to a different path; with Undertow (`quarkus-undertow`), Jakarta REST endpoints take precedence, except RESTEasy Classic when its path is `/` |
| Static resource shadowing warning in logs | A static resource and endpoint occupy the same path | Change one path or raise the log category level if shadowing is intentional |
| Responses are not compressed | Compression is disabled by default, or the content type or `Accept-Encoding` does not qualify. `application/xml`, SVG, Markdown, and octet-stream are not in the default list | Set `quarkus.http.enable-compression=true`, add the media type to `compress-media-types`, or use `@Compressed` on the endpoint |
| A custom route hides a static file or a REST endpoint | A route without an order runs before both. With order `20000`, it still runs before REST endpoints | Use order `30000` for a route that answers only what nothing else matches |
| Reactive route hangs the request | A `void` handler or `@RouteFilter` did not end the response or call `rc.next()` | End the response or call `rc.next()` on every path |
| Blocking work stalls the event loop | Blocking calls run on the IO thread | Use `@Blocking` or `Route.HandlerType.BLOCKING` |

## Management, shutdown, and platform

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Health probes or metrics on the management port fail after TLS was configured | The default TLS configuration, `quarkus.tls.key-store.*`, also applies to the management interface, which then answers only HTTPS | Use a named configuration for the application (`quarkus.tls.web.*` with `quarkus.http.tls-configuration-name=web`), or switch the clients to HTTPS |
| Management endpoints are public, even with `quarkus.management.auth.enabled=true` | The setting only enables authentication. No policy requires a login | Add `quarkus.management.auth.permission.*` (see [patterns.md](./patterns.md#pattern-expose-custom-management-endpoints)), or restrict the network access |
| `ManagementInterface` observer never runs | The management interface is disabled | Set `quarkus.management.enabled=true` |
| Graceful shutdown does not wait for requests | `quarkus.shutdown.timeout` is not set | Set the timeout; only HTTP request support is provided |
| Domain socket is not created | Native transport dependency or socket permissions are missing | Add the platform native transport dependency and grant write access; set `quarkus.http.host-enabled=false` to close TCP |
| HTTP/2 clients lose other requests (`EOF reached while reading`) or report `Prohibited header name 'connection'` when load shedding rejects one | The extension answers a rejected request with `Connection: close` and closes the connection, also for HTTP/2 | Set `quarkus.http.http2=false`, so that clients and proxies use HTTP/1.1 |
| A custom prioritizer or classifier is ignored | The implementation is not a CDI bean | Expose it as a CDI bean and note that load shedding is experimental |
| Secrets leak into request logs | `long` pattern or `%{ALL_REQUEST_HEADERS}` logs sensitive request headers | Keep `Authorization` masked (always on), add `masked-headers` and `masked-cookies`, and avoid logging all headers on sensitive routes |
