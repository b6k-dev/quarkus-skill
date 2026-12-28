# Quarkus gRPC Configuration Reference

Use this file for gRPC server, client, TLS, transport, and code generation settings.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.grpc.server.use-separate-server` | `true` | Serve gRPC from a dedicated Netty server. `false` moves gRPC onto the Quarkus HTTP server |
| `quarkus.grpc.server.port` | `9000` | The separate server port must change. With `use-separate-server=false`, `quarkus.http.port` applies |
| `quarkus.grpc.server.test-port` | `9001` | Port of the separate server in `@QuarkusTest` |
| `quarkus.grpc.server.plain-text` | `true` | Serve plain text. Set `false` to serve TLS. Setting `ssl.certificate` also disables plain text |
| `quarkus.grpc.server.max-inbound-message-size` | - | Requests larger than the default (`256 KB` unified, `4 MB` separate). Value is bytes |
| `quarkus.grpc.server.max-inbound-metadata-size` | - | Metadata larger than the default must be accepted. Value is bytes |
| `quarkus.grpc.server.ssl.client-auth` | `none` | Require client certificates (`REQUIRED`) on the separate server |
| `quarkus.grpc.server.enable-reflection-service` | `false` | `grpcurl` must work outside dev mode (dev mode enables reflection already) |
| `quarkus.grpc.server.instances` | `1` | Server handling should spread across more event loops |
| `quarkus.grpc.server.xds.enabled` | `false` | Serve through xDS (see xDS section) |
| `quarkus.grpc.server.health.enabled` | `true` | Add a gRPC readiness check to SmallRye Health (build time) |
| `quarkus.grpc.server.grpc-health.enabled` | `true` | Expose the standard `grpc.health.v1` service (build time) |
| `quarkus.grpc.clients.<name>.host` | `localhost` | The client must target a specific host |
| `quarkus.grpc.clients.<name>.port` | `9000` | The client must target a specific port |
| `quarkus.grpc.clients.<name>.test-port` | - | Tests need a fixed port. Without it, tests use the port of the running test server |
| `quarkus.grpc.clients.<name>.plain-text` | - | Explicit transport mode. Default is plain text unless `ssl.trust-store` is set |
| `quarkus.grpc.clients.<name>.use-quarkus-grpc-client` | `false` | Use the Vert.x based client, which reads `tls.*` and `tls-configuration-name` |
| `quarkus.grpc.clients.<name>.tls-configuration-name` | - | TLS comes from a named `quarkus.tls.<name>.*` configuration (Vert.x client only) |
| `quarkus.grpc.clients.<name>.deadline` | - | Every call through this client must fail after a bounded duration |
| `quarkus.grpc.clients.<name>.name-resolver` | `dns` | Host is a Stork service name when set to `stork` |
| `quarkus.grpc.clients.<name>.flow-control-window` | - | Large streamed responses need more throughput. Default is 1 MiB |
| `quarkus.grpc.clients.<name>.max-inbound-message-size` | - | Responses larger than the default (4 MB). Value is bytes |
| `quarkus.grpc.clients.<name>.max-inbound-metadata-size` | - | Response metadata larger than the default (8192 bytes). Value is bytes |

Clients are named by `@GrpcClient("<name>")`, or by the field name when no value is given.

## Code generation properties

Build-time settings, set in `application.properties` or in the build plugin.

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.grpc.codegen.proto-directory` | - | Proto files live outside `src/main/proto` (the default). Set it in the build plugin (build time) |
| `quarkus.grpc.codegen.skip` | `false` | Skip gRPC generation (build time) |
| `quarkus.generate-code.grpc.scan-for-proto` | `none` | Stubs should come from `.proto` files in dependencies (`groupId:artifactId` list) |
| `quarkus.generate-code.grpc.scan-for-imports` | `com.google.protobuf:protobuf-java` | Imported `.proto` files come from other dependencies |
| `quarkus.generate-code.grpc.descriptor-set.generate` | `false` | A protobuf descriptor set is written to the build output. Quarkus does not read it at runtime |
| `quarkus.generate-code.grpc.descriptor-set.name` | `descriptor_set.dsc` | Name of the descriptor set file |
| `quarkus.generate-code.grpc.descriptor-set.output-dir` | - | Output location relative to the build directory (Maven default `target/generated-sources/grpc`) |

## Server mode selection

Shared HTTP server, so REST and gRPC use one listener. Most `quarkus.grpc.server.*` transport settings stop applying; use `quarkus.http.*` instead, and gRPC answers on the HTTP port (`8080` here, not `9000`):

```properties
quarkus.grpc.server.use-separate-server=false
quarkus.http.port=8080
```

The default is a dedicated Netty server on port `9000`, with test port `9001`. Change them with `quarkus.grpc.server.port` and `quarkus.grpc.server.test-port`.

For random ports, set `quarkus.grpc.server.port=0` and `quarkus.grpc.server.test-port=0`. In unified mode use `quarkus.http.port=0` and `quarkus.http.test-port=0`. In tests, clients injected with `@GrpcClient` find the port by themselves. Any other client gets it from an injected `io.quarkus.grpc.runtime.GrpcServer` with `getPort()`.

## TLS server configuration

Unified server mode uses the centralized TLS configuration of the HTTP server:

```properties
quarkus.grpc.server.use-separate-server=false
quarkus.grpc.server.plain-text=false

quarkus.tls.key-store.p12.path=certs/grpc-server.p12
quarkus.tls.key-store.p12.password=${KEYSTORE_PASSWORD}
quarkus.http.insecure-requests=disabled
```

Dedicated gRPC server with PEM files. The separate server reads its own `ssl.*` keys and does not use the TLS registry:

```properties
quarkus.grpc.server.ssl.certificate=tls/server.pem
quarkus.grpc.server.ssl.key=tls/server.key
```

Require client certificates on the separate server:

```properties
quarkus.grpc.server.ssl.trust-store=tls/ca.jks
quarkus.grpc.server.ssl.trust-store-password=${TRUSTSTORE_PASSWORD}
quarkus.grpc.server.ssl.client-auth=REQUIRED
```

## TLS client configuration

Centralized TLS, Vert.x client. The default `quarkus.tls.*` trust store is used when `tls-configuration-name` is not set:

```properties
quarkus.tls.trust-store.p12.path=certs/grpc-client-truststore.p12
quarkus.tls.trust-store.p12.password=${TRUSTSTORE_PASSWORD}

quarkus.grpc.clients.orders.use-quarkus-grpc-client=true
quarkus.grpc.clients.orders.plain-text=false
```

Client-local trust, Vert.x client. Hostname verification is on by default:

```properties
quarkus.grpc.clients.orders.use-quarkus-grpc-client=true
quarkus.grpc.clients.orders.plain-text=false
quarkus.grpc.clients.orders.tls.enabled=true
quarkus.grpc.clients.orders.tls.trust-certificate-pem.certs=certs/ca.crt
```

The default Java gRPC client reads `ssl.trust-store` instead, and supports PEM only. Avoid `tls.trust-all=true` outside short-lived local development.

## Discovery

Stork discovery, where `host` is a Stork service name. Define that service under `quarkus.stork."<service>".*` (see [../service-communication-rest/configuration.md](../service-communication-rest/configuration.md)):

```properties
quarkus.grpc.clients.orders.host=orders-service
quarkus.grpc.clients.orders.name-resolver=stork
```

## Deadlines and keepalive

```properties
quarkus.grpc.clients.orders.deadline=2s
quarkus.grpc.clients.orders.keep-alive-time=30s
quarkus.grpc.clients.orders.keep-alive-timeout=10s
```

`keep-alive-without-calls` (default `false`) controls whether pings run when no RPC is outstanding. Use conservative values unless you have confirmed idle channel drops from proxies or load balancers.

## Message size and flow control

Set limits in bytes on the side that receives the message:

```properties
quarkus.grpc.server.max-inbound-message-size=8388608
quarkus.grpc.clients.orders.max-inbound-message-size=8388608
quarkus.grpc.clients.orders.max-inbound-metadata-size=16384
quarkus.grpc.clients.orders.flow-control-window=10485760
```

Increase these only for known large payloads or streams. The keys are `int` byte counts: write `8388608`, not `8M`.

## Metrics

gRPC client and server metrics are enabled automatically with `quarkus-micrometer`. Disable them with `quarkus.micrometer.binder.grpc-server.enabled=false` and `quarkus.micrometer.binder.grpc-client.enabled=false` (build time).

## xDS

Requires `io.quarkus:quarkus-grpc-xds`. With xDS configured, `plain-text` is disabled automatically.

```properties
quarkus.grpc.clients.<client-name>.name-resolver=xds
quarkus.grpc.clients.<client-name>.port=30051
quarkus.grpc.server.xds.enabled=true
quarkus.grpc.server.port=30051
```

## Code generation examples

Custom proto directory, in the `quarkus-maven-plugin` `<properties>` block (Gradle: `quarkusBuildProperties`):

```xml
<plugin>
    <groupId>${quarkus.platform.group-id}</groupId>
    <artifactId>quarkus-maven-plugin</artifactId>
    <extensions>true</extensions>
    <executions>
        <execution>
            <configuration>
                <properties>
                    <quarkus.grpc.codegen.proto-directory>${project.basedir}/proto/contracts</quarkus.grpc.codegen.proto-directory>
                </properties>
            </configuration>
        </execution>
    </executions>
</plugin>
```

Generate stubs from `.proto` files in a dependency. Dependencies that ship only generated classes need a Jandex index instead (see [gotchas.md](./gotchas.md)):

```properties
quarkus.generate-code.grpc.scan-for-proto=com.acme:contracts
quarkus.generate-code.grpc.scan-for-imports=all
```

To use a local `protoc` binary, set `quarkus.grpc.protoc-path` (for example `-Dquarkus.grpc.protoc-path=/path/to/protoc`). The Java plugin is still downloaded.

## See Also

- [../service-communication/README.md](../service-communication/README.md) - Choosing gRPC over REST or messaging
- [../web-http/README.md](../web-http/README.md) - Centralized TLS registry and HTTP server settings used by unified gRPC mode
- [../service-communication-rest/README.md](../service-communication-rest/README.md) - Stork service discovery settings
