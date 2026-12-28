# Quarkus Web HTTP Configuration Reference

Use this file for high-value HTTP server, proxy, static resource, access log, CORS, TLS registry, management interface, and load shedding settings. REST endpoint configuration such as JSON or multipart handling belongs to `web-rest`.

## High-value properties

### Listener, paths, and HTTP/2

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.http.port` | `8080` | Change the main HTTP port |
| `quarkus.http.test-port` | `8081` | Change the HTTP port used by tests; set `0` for a random port |
| `quarkus.http.ssl-port` | `8443` | Change the HTTPS port |
| `quarkus.http.test-ssl-port` | `8444` | Change the HTTPS port used by tests |
| `quarkus.http.host` | - | Bind a specific host; dev/test default to `localhost`, prod defaults to `0.0.0.0` |
| `quarkus.http.host-enabled` | `true` | Set `false` to stop listening on host and port, for example when using a domain socket |
| `quarkus.http.root-path` | `/` | Serve all non-Servlet web endpoints under a context path (build time) |
| `quarkus.http.non-application-root-path` | `q` | Move non-application endpoints such as health or OpenAPI (build time) |
| `quarkus.http.insecure-requests` | - | Set `redirect` to redirect HTTP to HTTPS or `disabled` to close the HTTP port; `enabled` is the default unless client auth is `required` |
| `quarkus.http.http2` | `true` | Set `false` to disable HTTP/2, including cleartext upgrade |
| `quarkus.http.http2-push-enabled` | `true` | Set `false` to stop sending HTTP/2 `PUSH_PROMISE` frames |
| `quarkus.http.tls-configuration-name` | - | Select a named TLS registry configuration for HTTPS |
| `quarkus.http.ssl.client-auth` | `none` | Require or request client certificates (`none`, `request`, `required`) (build time) |

### Limits and body handling

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.http.limits.max-header-size` | `20K` | Change the total HTTP header size limit |
| `quarkus.http.limits.max-body-size` | `10240K` | Allow larger request bodies; a larger body returns 413 |
| `quarkus.http.limits.max-chunk-size` | `8192` | Change the HTTP chunk size limit |
| `quarkus.http.limits.max-initial-line-length` | `4096` | Change the request line length limit |
| `quarkus.http.limits.max-form-attribute-size` | `2048` | Allow larger form fields and non-file multipart parts; a larger field returns 413 |
| `quarkus.http.limits.max-form-fields` | `256` | Allow more form fields; `-1` is unlimited |
| `quarkus.http.limits.max-form-buffered-bytes` | `1K` | Change the form decoding buffer; `-1` is unlimited |
| `quarkus.http.limits.max-parameters` | `1000` | Change the parameter count limit; exceeding it closes the connection |
| `quarkus.http.limits.max-multipart-part-header-size` | `32K` | Change the header section limit per multipart part; exceeding it returns 413 |
| `quarkus.http.limits.max-multipart-header-count` | `40` | Change the header count limit per multipart part; exceeding it returns 413 |
| `quarkus.http.limits.max-connections` | - | Limit concurrent connections; a keep-alive connection that served a request holds a slot, and a new connection is closed without a response while all slots are taken. Pair with a short idle timeout |
| `quarkus.http.idle-timeout` | `30M` | Change the HTTP connection idle timeout |
| `quarkus.http.handle-100-continue-automatically` | `false` | Send `100 Continue` automatically for `Expect: 100-Continue` requests |
| `quarkus.http.use-semicolon-as-query-param-delimiter` | `true` | Set `false` to treat `;` as a literal character instead of a query delimiter |
| `quarkus.http.limits.max-header-list-size` | - | Change the HTTP/2 header list size setting |

### Compression

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.http.enable-compression` | `false` | Enable response compression (build time) |
| `quarkus.http.compressors` | `gzip,deflate` | Add `br` to enable Brotli; adds about 1 MB to native executables (build time) |
| `quarkus.http.compression-level` | - | Set an explicit compression level (build time) |
| `quarkus.http.compress-media-types` | `text/html,text/plain,text/xml,text/css,text/javascript,application/javascript,application/json,application/graphql+json,application/xhtml+xml` | Change media types compressed automatically (build time) |
| `quarkus.http.enable-decompression` | `false` | Decompress compressed request bodies (build time) |

### Static resources, headers, and cache filters

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.http.static-resources.index-page` | `index.html` | Change the served index page |
| `quarkus.http.static-resources.include-hidden` | `true` | Set `false` to stop serving hidden files such as dot files |
| `quarkus.http.static-resources.enable-range-support` | `true` | Set `false` to disable range requests and resumable downloads |
| `quarkus.http.static-resources.caching-enabled` | `true` | Disable static resource caching headers and file property cache |
| `quarkus.http.static-resources.cache-entry-timeout` | `30S` | Change the file property cache entry timeout |
| `quarkus.http.static-resources.max-age` | `24H` | Change the `max-age` caching header value |
| `quarkus.http.static-resources.max-cache-size` | `10000` | Change the maximum cache size |
| `quarkus.http.static-resources.content-encoding` | `UTF-8` | Change the encoding for text resources |
| `quarkus.http.static-dir.path` | - | Serve static files from a local filesystem directory (build time) |
| `quarkus.http.static-dir.endpoint` | `static` | Change the URL endpoint for filesystem static resources (build time) |
| `quarkus.http.static-dir.enabled` | `true` | Set `false` to disable filesystem static resources (build time) |
| `quarkus.http.header."<name>".value` | - | Add a response header to every matching response (required) |
| `quarkus.http.header."<name>".path` | `/*` | Restrict a header to a path |
| `quarkus.http.header."<name>".methods` | - | Restrict a header to HTTP methods |
| `quarkus.http.filter."<name>".matches` | - | Match paths for a per-path header filter (required) |
| `quarkus.http.filter."<name>".header."<header-name>"` | - | Set headers on matched paths |
| `quarkus.http.filter."<name>".methods` | - | Restrict a filter to HTTP methods |
| `quarkus.http.filter."<name>".order` | - | Resolve overlapping filters; higher values take precedence |

### Reverse proxy and host validation

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.http.proxy.proxy-address-forwarding` | `false` | Update host, scheme, and URI from proxy headers; enable only behind a trusted proxy |
| `quarkus.http.proxy.allow-forwarded` | `false` | Use the standard `Forwarded` header; requires address forwarding |
| `quarkus.http.proxy.allow-x-forwarded` | `true` unless `allow-forwarded=true` | Use non-standard `X-Forwarded-*` headers; requires address forwarding. Set `false` to ignore them |
| `quarkus.http.proxy.enable-forwarded-host` | `false` | Take the request host from `X-Forwarded-Host`. The host in `Forwarded` is always used |
| `quarkus.http.proxy.enable-forwarded-prefix` | `false` | Take a path prefix from `X-Forwarded-Prefix`. `Forwarded` has no prefix |
| `quarkus.http.proxy.trusted-proxies` | all addresses | Restrict which proxy addresses may supply forwarding headers |
| `quarkus.http.proxy.strict-forwarded-control` | `true` | Require identical `Forwarded` and `X-Forwarded-*` values when both are enabled |
| `quarkus.http.proxy.forwarded-precedence` | `forwarded` | Choose `forwarded` or `x-forwarded` when both are enabled and strict control is off |
| `quarkus.http.proxy.forwarded-proto-validation` | `reject` | Set `none` to accept invalid proto values; default rejects them with 400 |
| `quarkus.http.proxy.use-proxy-protocol` | `false` | Accept the HA `PROXY` protocol from a proxy |
| `quarkus.http.host-validation.require-localhost` | - | Require localhost `Host` names; automatic in dev/prod when bound to localhost and neither host validation property is set; mutually exclusive with `allowed-hosts` |
| `quarkus.http.host-validation.allowed-hosts` | - | Allow an explicit set of `Host` names; mutually exclusive with `require-localhost` |

For mTLS proxy trust, indexed entries under `quarkus.http.proxy` named `trusted-proxy` accept `subject-dn` (RFC 2253) and `truststore-alias`. They cannot be combined with `trusted-proxies` and require `quarkus.http.ssl.client-auth` set to `request` or `required`.

### Access log

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.http.access-log.enabled` | `false` | Enable HTTP access logging |
| `quarkus.http.access-log.pattern` | `common` | Choose `common`, `combined`, `long`, or a custom pattern |
| `quarkus.http.access-log.exclude-pattern` | - | Exclude paths from access logging. The regular expression must match the whole path, such as `/q/health.*` |
| `quarkus.http.access-log.masked-headers` | - | Mask header values used with `%{ALL_REQUEST_HEADERS}` |
| `quarkus.http.access-log.masked-cookies` | - | Mask cookie values used with `%{ALL_REQUEST_HEADERS}` |
| `quarkus.http.access-log.log-to-file` | `false` | Write access logs to a separate file |
| `quarkus.http.access-log.base-file-name` | `quarkus` | Change the access log file base name |
| `quarkus.http.access-log.log-directory` | - | Choose the access log directory |
| `quarkus.http.access-log.log-suffix` | `.log` | Change the access log file suffix |
| `quarkus.http.access-log.category` | `io.quarkus.http.access-log` | Change the category when logging through standard logging |
| `quarkus.http.access-log.rotate` | `true` | Set `false` to stop daily rotation |
| `quarkus.http.access-log.consolidate-rerouted-requests` | `false` | Consolidate internally rerouted requests into one entry |
| `quarkus.http.record-request-start-time` | `false` | Record request start times for timing log attributes |

### CORS and SameSite cookies

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.http.cors.enabled` | `false` | Enable the CORS filter |
| `quarkus.http.cors.origins` | - | List allowed origins; URLs in forward slashes are regular expressions |
| `quarkus.http.cors.methods` | - | Restrict allowed CORS methods; any method by default |
| `quarkus.http.cors.headers` | - | Restrict allowed CORS headers; any header by default |
| `quarkus.http.cors.exposed-headers` | - | Expose response headers to browsers |
| `quarkus.http.cors.access-control-max-age` | - | Cache preflight results for a duration |
| `quarkus.http.cors.access-control-allow-credentials` | - | Control credentials in cross-origin requests; defaults to true for exact configured origins |
| `quarkus.http.cors.return-exact-origins` | `true` | Set `false` with `origins=*` to return literal `*` for public cacheable APIs |
| `quarkus.http.cors.vary-origin` | `true` | Set `false` to omit `Vary: Origin` when the origin is not a wildcard |
| `quarkus.http.same-site-cookie.<name>.value` | - | Add a `SameSite` attribute to the named cookie |
| `quarkus.http.same-site-cookie.<name>.case-sensitive` | `false` | Match cookie names case-sensitively |
| `quarkus.http.same-site-cookie.<name>.enable-client-checker` | `true` | Avoid sending `SameSite=None` to incompatible user agents |
| `quarkus.http.same-site-cookie.<name>.add-secure-for-none` | `true` | Add `Secure` automatically to `SameSite=None` cookies |

### TLS registry

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.tls.key-store.pem."<name>".cert` | - | Configure a PEM certificate (required) |
| `quarkus.tls.key-store.pem."<name>".key` | - | Configure the matching PEM private key (required) |
| `quarkus.tls.key-store.pem.order` | - | Change lexicographic order of PEM certificate/key pairs; the first pair is the SNI default |
| `quarkus.tls.key-store.p12.path` | - | Configure a PKCS12 keystore (required) |
| `quarkus.tls.key-store.p12.password` | - | Set the keystore password |
| `quarkus.tls.key-store.sni` | `false` | Present multiple certificates by SNI |
| `quarkus.tls.trust-store.pem.certs` | - | Configure trusted PEM certificate files |
| `quarkus.tls.trust-store.pem.cert-dirs` | - | Load trusted PEM certificates from directories |
| `quarkus.tls.protocols` | `TLSv1.3` | Change enabled TLS protocols |
| `quarkus.tls.cipher-suites` | - | Restrict cipher suites |
| `quarkus.tls.trust-all` | `false` | Trust all certificates for testing only |
| `quarkus.tls.reload-period` | - | Reload certificates periodically on the default configuration |
| `quarkus.tls.handshake-timeout` | `10S` | Change the TLS handshake timeout |
| `quarkus.tls.alpn` | `true` | Set `false` to disable ALPN |
| `quarkus.tls.hostname-verification-algorithm` | - | Set `HTTPS`, `LDAPS`, or `NONE`; the extension decides the default |
| `quarkus.tls.trust-store.certificate-expiration-policy` | `warn` | Choose what happens with an expired certificate: `ignore`, `warn`, or `reject` |
| `quarkus.tls.lets-encrypt.enabled` | `false` | Enable the Let's Encrypt ACME challenge route (build time) |

### Management interface

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.management.enabled` | `false` | Move management endpoints to a separate HTTP server (build time) |
| `quarkus.management.host` | - | Bind the management interface; dev/test default to `localhost`, prod defaults to `0.0.0.0` |
| `quarkus.management.port` | `9000` | Change the management port |
| `quarkus.management.test-port` | `9001` | Change the management test port; set `0` for a random port |
| `quarkus.management.root-path` | `/q` | Change the management root path (build time) |
| `quarkus.management.tls-configuration-name` | - | Secure the management interface with a named TLS registry configuration |
| `quarkus.management.ssl.client-auth` | `none` | Request or require client certificates for management endpoints (build time) |
| `quarkus.management.auth.enabled` | `${quarkus.management.auth.basic:false}` | Enable authentication on management endpoints (build time) |

### Load shedding

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.load-shedding.enabled` | `true` | Disable load shedding after adding the extension |
| `quarkus.load-shedding.priority.enabled` | `true` | Set `false` for pure load shedding that rejects all requests under overload |
| `quarkus.load-shedding.initial-limit` | `100` | Change the initial concurrent request limit |
| `quarkus.load-shedding.max-limit` | `1000` | Change the maximum concurrent request limit |
| `quarkus.load-shedding.alpha-factor` | `3` | Tune the Vegas overload detection alpha factor |
| `quarkus.load-shedding.beta-factor` | `6` | Tune the Vegas overload detection beta factor |
| `quarkus.load-shedding.probe-factor` | `30.0` | Tune the Vegas overload detection probe factor |
