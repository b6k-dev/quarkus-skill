# Quarkus Service Communication REST Configuration Reference

Use this file for high-value outbound REST client settings.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.rest-client.<client>.url` | - | A client needs a configured base URL (required unless `uri` or the `baseUri` attribute is set) |
| `quarkus.rest-client.<client>.scope` | - | The client should be a bean of a scope other than the default `@ApplicationScoped` (build time) |
| `quarkus.rest-client.<client>.connect-timeout` | - | Milliseconds to connect. Without it the global `quarkus.rest-client.connect-timeout` applies (`15000`) |
| `quarkus.rest-client.<client>.read-timeout` | - | Milliseconds to wait for a response. Without it the global `quarkus.rest-client.read-timeout` applies (`30000`) |
| `quarkus.rest-client.<client>.follow-redirects` | - | The downstream answers with redirects that must be followed. Unset means redirects are not followed |
| `quarkus.rest-client.<client>.max-redirects` | - | Redirect hops should be bounded explicitly |
| `quarkus.rest-client.<client>.proxy-configuration-name` | - | Calls must go through a named proxy from the Proxy Registry (`quarkus.proxy.<name>.*`) |
| `quarkus.rest-client.<client>.verify-host` | - | Hostname verification is on by default. Keep it on |
| `quarkus.rest-client.<client>.trust-store` | - | The downstream uses a private CA |
| `quarkus.rest-client.<client>.key-store` | - | Mutual TLS: the downstream requires a client certificate |
| `quarkus.rest-client.<client>.tls-configuration-name` | - | TLS settings come from a named `quarkus.tls.<name>.*` bucket (see [../web-http/README.md](../web-http/README.md)) |
| `quarkus.rest-client.<client>.connection-pool-size` | `50` | Concurrency needs a pool other than the default |
| `quarkus.rest-client.<client>.connection-ttl` | `60000` | Milliseconds an unused pooled connection is kept. Values of 999 or less mean no timeout |
| `quarkus.rest-client.<client>.keep-alive-enabled` | - | Connections should not be reused across calls (`false`). Global default `true` |
| `quarkus.rest-client.<client>.http2` | - | The downstream serves HTTP/2. Global default `false` |
| `quarkus.rest-client.<client>.query-param-style` | - | Multi-value query parameters must match a downstream convention |
| `quarkus.rest-client.<client>.disable-default-mapper` | `false` | Methods returning `Response` or `RestResponse` must receive 4xx and 5xx responses without an exception |
| `quarkus.rest-client.<client>.logging.scope` | - | Request and response logging is needed during troubleshooting (`request-response`, `all`, `none`) |
| `quarkus.rest-client.<client>.logging.body-limit` | `100` | Logs should include more or less of the body |
| `quarkus.rest-client.<client>.enable-local-proxy` | `false` | Dev or test traffic capture of HTTPS calls (build time, dev and test only) |
| `quarkus.stork."<service>".service-discovery.type` | - | The service name is resolved by Stork (preview) |

`<client>` is a `configKey`, such as `inventory-api`, or a fully qualified interface name in quotes.
Set `quarkus.rest-client.<client>.*` for one client. Set `quarkus.rest-client.*` (no client part) for all clients. The per-client value wins.

## Base URL with configKey

```java
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@RegisterRestClient(configKey = "inventory-api")
public interface InventoryClient {
    // REST methods
}
```

```properties
quarkus.rest-client.inventory-api.url=http://inventory.internal:8080
```

Without a `configKey`, use the quoted fully qualified name: `quarkus.rest-client."org.acme.InventoryClient".url`.

## Timeouts and redirects

```properties
quarkus.rest-client.inventory-api.connect-timeout=2000
quarkus.rest-client.inventory-api.read-timeout=5000
quarkus.rest-client.inventory-api.follow-redirects=true
quarkus.rest-client.inventory-api.max-redirects=3
```

- Timeouts are plain milliseconds. `2S` or `500ms` fails at startup with a configuration validation error.
- Global defaults are 15 s to connect and 30 s to read. Set them per client for external dependencies.
- With redirects followed, the default rules only redirect `GET` and `HEAD`. See [api.md](./api.md#redirect-handling).

## Scope and per-profile endpoints

```properties
quarkus.rest-client.billing-api.scope=jakarta.inject.Singleton
%dev.quarkus.rest-client.billing-api.url=http://localhost:8089
%prod.quarkus.rest-client.billing-api.url=https://billing.internal
```

Use profiles to keep local and production targets apart. `scope` is read at build time.

## TLS and mutual TLS

```properties
quarkus.rest-client.partner-api.url=https://partner.internal
quarkus.rest-client.partner-api.trust-store=client-truststore.p12
quarkus.rest-client.partner-api.trust-store-password=${PARTNER_TRUSTSTORE_PASSWORD}
quarkus.rest-client.partner-api.trust-store-type=PKCS12
quarkus.rest-client.partner-api.key-store=client-keystore.p12
quarkus.rest-client.partner-api.key-store-password=${PARTNER_KEYSTORE_PASSWORD}
quarkus.rest-client.partner-api.key-store-type=PKCS12
```

- Trust stores validate a private CA. Key stores present a client certificate. Use a key store only when the downstream requires one.
- Store types default to `JKS`.
- A named TLS configuration is selected with `quarkus.rest-client.partner-api.tls-configuration-name=partner`. The settings then come from `quarkus.tls.partner.*`, and the `trust-store` and `key-store` properties above are ignored.
- Do not disable hostname verification or trust all certificates in shared configuration.

## Proxy through the Proxy Registry

The Proxy Registry is a preview feature. Named proxies are declared under `quarkus.proxy.<name>`.

```properties
quarkus.proxy.corp.host=proxy.internal
quarkus.proxy.corp.port=8080
quarkus.proxy.corp.type=HTTP
quarkus.proxy.corp.non-proxy-hosts=localhost,catalog.internal
quarkus.proxy.corp.username=${PROXY_USERNAME}
quarkus.proxy.corp.password=${PROXY_PASSWORD}

quarkus.rest-client.catalog-api.proxy-configuration-name=corp
```

- `quarkus.proxy.host` and `quarkus.proxy.port` define a default proxy. Every client that does not name a proxy uses it. Set `proxy-configuration-name=none` on a client to bypass it.
- `type` is `HTTP` (default), `SOCKS4` or `SOCKS5`.
- Set both `username` and `password`, or neither. Setting only one fails at startup.
- Credentials can come from a Credentials Provider with `quarkus.proxy.credentials-provider.*` instead of literal values.
- `quarkus.rest-client.<client>.proxy-address`, `proxy-user`, `proxy-password` and `non-proxy-hosts` are deprecated. Use the Proxy Registry.

## HTTP/2 and connection pool

```properties
quarkus.rest-client.catalog-api.http2=true
quarkus.rest-client.catalog-api.connection-pool-size=100
```

- `http2=true` enables HTTP/2 and turns on ALPN for this client.
- `alpn=true` alone lets the TLS handshake pick HTTP/2 or HTTP/1.1, trying HTTP/2 first.
- Pool size applies per client. Tune it from measured concurrency; a larger pool holds more idle connections.

## Query parameter style

```properties
quarkus.rest-client.search-api.query-param-style=comma-separated
```

- `multi-pairs` (default): `?tag=a&tag=b`
- `comma-separated`: `?tag=a,b`
- `array-pairs`: `?tag[]=a&tag[]=b`

## Error responses

```properties
quarkus.rest-client.status-api.disable-default-mapper=true
```

By default the client throws `ClientWebApplicationException` for status 400 and above. This property matters only for methods returning `Response` or `RestResponse<T>`, which then receive the error status as a value.

## Headers and user agent

```properties
quarkus.rest-client.partner-api.headers."X-Client-Id"=pricing-service
quarkus.rest-client.partner-api.user-agent=pricing-service/1.0
org.eclipse.microprofile.rest.client.propagateHeaders=Authorization,X-Request-Id
```

- `headers."<name>"` adds a constant header to every request. `propagateHeaders` lists the incoming headers that `@RegisterClientHeaders` copies ([patterns.md](./patterns.md#pattern-forward-caller-headers)).

## Compression

```properties
quarkus.rest-client.enable-compression=true
quarkus.rest-client.catalog-api.enable-response-decompression=true
```

The global key is `enable-compression`; the per-client key is `enable-response-decompression`. Both send `Accept-Encoding: deflate, gzip, br` and decode the response. Quarkus also logs `Unrecognized configuration key` for the other spelling of the key. Ignore that warning; the setting works.

Do not use the global key in an application that has only clients built with `QuarkusRestClientBuilder`, because it then stops the start (see [gotchas.md](./gotchas.md#configuration-mistakes)).

## Diagnostics logging

```properties
quarkus.rest-client.logging.scope=request-response
quarkus.rest-client.logging.body-limit=1024
quarkus.rest-client.logging.masked-headers=Authorization,Cookie,X-Api-Key
quarkus.rest-client.catalog-api.logging.scope=all
quarkus.log.category."org.jboss.resteasy.reactive.client.logging".level=DEBUG
```

- `scope=all` adds low-level HTTP library logging. Body logging can expose secrets; keep `body-limit` small.
- Setting `masked-headers` replaces the default (`Authorization,Cookie`). List every header that must be hidden.

Declarative clients also publish metrics under the `http.clients` prefix. The tag `clientName` holds the `configKey`. See [../observability-metrics/README.md](../observability-metrics/README.md).

## Local proxy for dev and test

```properties
quarkus.rest-client.billing-api.enable-local-proxy=true
```

Point Wireshark or a similar tool at the local port printed at startup. Build time, dev and test only.

## Service discovery with Stork

Stork support is a preview feature. Add `io.quarkus:quarkus-smallrye-stork` and one provider, for example `io.smallrye.stork:stork-service-discovery-consul` together with `io.smallrye.reactive:smallrye-mutiny-vertx-consul-client`, or `io.smallrye.stork:stork-service-discovery-kubernetes`. The Quarkus BOM manages all of them. A base URI of the form `stork://<service>` then resolves through Stork.

```properties
quarkus.stork.my-service.service-discovery.type=consul
quarkus.stork.my-service.service-discovery.consul-host=consul.example.com
quarkus.stork.my-service.service-discovery.consul-port=8500
```

- `service-discovery.type` names the provider, such as `consul` or `kubernetes`. Each provider has its own `stork-service-discovery-*` artifact.
- Any other key under `service-discovery.*` is passed to the provider as a parameter (`consul-host` above). Kubernetes uses `k8s-namespace`.
- `load-balancer.type` defaults to `round-robin`. Other strategies need their `stork-load-balancer-*` artifact.

### Register this application

Registration is a preview feature. Add a registrar artifact, for example `io.smallrye.stork:stork-service-registration-consul`, next to `quarkus-smallrye-stork`. The registrar type comes from that artifact. At startup the application registers itself, and at shutdown it deregisters. The registered name is the `<service>` in the key, or `quarkus.application.name` when no `service-registrar` key is set.

Without overrides, the registered host is the first non-loopback IPv4 address of the machine, the port is `quarkus.http.port`, and Consul is expected at `localhost:8500`. In a container, set the address and port that other services reach:

```properties
%prod.quarkus.stork.orders.service-registrar.consul-host=${CONSUL_HOST}
%prod.quarkus.stork.orders.service-registrar.ip-address=${PUBLIC_HOST}
%prod.quarkus.stork.orders.service-registrar.port=${PUBLIC_PORT}
%dev,test.quarkus.stork.orders.service-registrar.enabled=false
```

- When Consul is not reachable, the application logs `Failed to complete registration` and starts anyway. It is then not registered and does not try again.
- Other `service-registrar.*` keys are passed to the registrar as parameters. Setting them without a registrar artifact fails startup.

## See Also

- [../configuration/README.md](../configuration/README.md) - Property layering, profiles, and config sources
- [../web-http/README.md](../web-http/README.md) - TLS registry (`quarkus.tls.*`) used by `tls-configuration-name`
- [../observability-metrics/README.md](../observability-metrics/README.md) - Metrics exposed by the client
