# Quarkus gRPC Gotchas

Common gRPC pitfalls, symptoms, and fixes.

## Proto generation and contract setup

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Code generation fails with `Tried to write the same file twice` | `option java_generic_services = true;` in a `.proto` file | Remove the option. Generic services are not compatible with Quarkus code generation |
| Generated service or message classes are missing | `.proto` files are not under `src/main/proto`, or the custom directory is not set in the build plugin | Move the files, or set `quarkus.grpc.codegen.proto-directory` in the build plugin |
| Generated classes from another artifact cannot be injected | The dependency ships generated classes without a Jandex index | Ship the `.proto` files and use `quarkus.generate-code.grpc.scan-for-proto`, or add a Jandex index to the dependency |

## Naming and wiring

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `@GrpcClient` connects to the wrong host or port | The name in code does not match `quarkus.grpc.clients.<name>.*` | Make `@GrpcClient("name")` match the configured name, or use the exact field name |
| Clients cannot reach port `9000` after `use-separate-server=false` | gRPC now shares the HTTP listener | Connect to `quarkus.http.port` (default `8080`) |
| Service works in dev but another service cannot call it | The server listens on a different port or mode than the client expects | Confirm `use-separate-server`, host, and port on both sides |
| Generated type names are not what the code expects | Proto `service`, `package`, or `java_package` changed | Check the names in `target/generated-sources/grpc` |
| A test client connects to the wrong port | In `@QuarkusTest` the server uses `test-port` (`9001` by default), and the client uses the running server port unless its own `test-port` is set | Do not hard-code `9000` in tests. Set `test-port` only when the test needs a fixed port |
| Interceptors run in an unexpected order | Interceptors without `Prioritized` have priority `0` | Implement `jakarta.enterprise.inject.spi.Prioritized`; the highest value runs first |

## Threading and reactive misuse

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Event-loop blocked warnings appear under load | Blocking work runs in a service method without `@Blocking` | Annotate the method with `@Blocking` or `@RunOnVirtualThread` |
| A method with a `Multi` parameter hangs or fails with `TimeoutException` while it waits for the items | Items arrive only after the method returns, also with `@Blocking` and `@RunOnVirtualThread` | Return a `Uni` or `Multi` built from the parameter, for example `requests.collect().asList().map(...)` |

## TLS and transport config

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Handshake fails or the connection is refused | One side uses TLS and the other uses plain text | Align `plain-text` and certificates on both sides |
| `UNAVAILABLE` with the cause `No subject alternative names matching ... found` | The certificate does not cover the host that the client uses | Issue a certificate for the host, or fix `quarkus.grpc.clients.<name>.host`. Only the Vert.x client can skip the check (`tls.verify-hostname=false`), for local tests |
| `UNAVAILABLE` with the cause `PKIX path building failed`, although `tls.trust-certificate-pem` or `tls.trust-all` is set | The default Java client ignores all `tls.*` settings | Set `quarkus.grpc.clients.<name>.ssl.trust-store` to the PEM file of the CA, or use the Vert.x client (`use-quarkus-grpc-client=true`) |
| The Vert.x client fails with `UNAVAILABLE` and works only with `tls.trust-all=true` | It does not trust the CA of the server | Configure `tls.trust-certificate-pem`, `-jks`, or `-p12` instead |
| Every call to a method with `@RolesAllowed` fails with `PERMISSION_DENIED`, also with valid credentials | The separate gRPC server (default) ignores credentials, except for custom `GrpcSecurityMechanism` beans | Set `quarkus.grpc.server.use-separate-server=false` |

## Message sizing, metadata, and deadlines

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Large requests or responses fail | The message is above `max-inbound-message-size` (server default `256 KB` unified, `4 MB` separate; client default `4 MB`) | Raise the limit on the receiving side, in bytes |
| Large headers are rejected | Metadata is above `max-inbound-metadata-size` (client default `8192` bytes) | Raise the limit on the receiving side only when needed |
| Calls fail with `DEADLINE_EXCEEDED` | `quarkus.grpc.clients.<name>.deadline` applies to every call through that client | Raise the client deadline, or use a per-call Mutiny timeout (see [api.md](./api.md#deadlines)) |

## Tooling, health, and native

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `grpcurl` works in dev but not in test or production | Reflection is enabled by default only in dev mode | Set `quarkus.grpc.server.enable-reflection-service=true` where needed |
| gRPC readiness is missing from `/q/health` | `quarkus-smallrye-health` is not on the classpath | Add the SmallRye Health extension |
| Native build of a service that uses `quarkus-grpc-xds` fails | xDS integration does not support native executables | Build a JVM artifact, or remove xDS for the native build |
