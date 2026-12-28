# Quarkus Native Image Gotchas

Common native-image pitfalls, symptoms, and fixes.

## Build environment mismatches

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Native build stops with `Out of date version of GraalVM or Mandrel detected` | The local installation is older than version 25 | Install GraalVM or Mandrel 25, or build with `quarkus.native.container-build=true` |
| Native build works locally but the binary does not run in the target container | The binary was built against a different OS or UBI level than the runtime image | Use a Linux container build for Linux targets and use a UBI 9 runtime base image with the default UBI 9 builder |
| Container native build fails with `NoSuchFileException: /project/...-runner.jar` | `quarkus.native.container-build=true` is talking to a remote daemon | Switch to `quarkus.native.remote-container-build=true` |
| Binary built in a container on macOS or Windows does not start on the host | A container build produces a 64-bit Linux executable | Expected. Run it in a Linux container, or build with a local GraalVM on the same OS |
| Native app fails at startup on older machines with `does not support all of the following CPU features` | The binary was built for a newer CPU baseline | Set `quarkus.native.march=compatibility`, or pass `-march=x86-64-v2` for AMD64 hosts |
| Native build stalls with `Image generator watchdog detected no activity` | The build host has too little entropy, and something at build time reads it, for example Bouncy Castle | Increase system entropy. For a throwaway test build only, `JAVA_OPTS=-Djava.security.egd=/dev/urandom` |

## Closed-world surprises

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `ClassNotFoundException`, `Jackson was unable to serialize type`, or a constructor error only in native mode | Types used reflectively were removed from the image | Register the classes for reflection with `@RegisterForReflection` or `reflect-config.json` |
| `ClassLoader.getResource*()` or similar works in JVM mode but fails in native mode | The resource was not included in the native binary | Add it via `quarkus.native.resources.includes` or `resource-config.json` |
| `MissingReflectionRegistrationError: Cannot reflectively access the proxy class inheriting [...]` | No proxy is registered for exactly this list of interfaces. A part of a registered list, or another order, is a different proxy | Register the list from the message in the same order with `@RegisterForProxy(targets = { ... })` or `proxy-config.json` |
| `ServiceLoader` finds no provider only in native mode | `META-INF/services` entries were not registered | Register the provider, see [api.md](./api.md#register-a-serviceloader-provider) |
| Native build fails with `UnresolvedElementException` or `AnalysisError$ParsingError` | A class from an optional dependency is referenced and missing from the classpath | Add the dependency to the project or remove the reference. Build-time linking requires every referenced class |
| Native build fails in `ConstraintHelper` with `NoClassDefFoundError: org/joda/time/ReadableInstant` | `quarkus.native.auto-service-loader-registration=true` in an application with Hibernate ORM and `quarkus-hibernate-validator`. It also registers the bootstrap of the validator, which refers to optional libraries | Remove the property and register only the providers you need |

## Class initialization traps

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Native build fails with `Random/SplittableRandom` image-heap errors | Static initialization created runtime-sensitive state at build time | Move the work to runtime code or add targeted `--initialize-at-run-time` settings |
| A timestamp, random value, or environment-derived value never changes between restarts | Static field initialization ran at image build time | Avoid static initialization for mutable runtime state; prefer CDI-managed instances |
| Crypto, DNS, or security code triggers opaque native build failures | A library static initializer is doing runtime-only work too early | Trace object instantiation, then target the exact class or move initialization into a method executed at runtime |

## Argument and flag traps

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| A class listed after a comma in `--initialize-at-run-time` still fails at build time | In `application.properties`, `\,` is unescaped to `,` before the list is split, so the second class becomes a separate argument | Write `\\,` in `application.properties`. `\,` is correct only in `pom.xml` |
| Native build fails on code that uses Java preview features | The preview flag was not passed to `native-image` | Add `-Dquarkus.native.additional-build-args=-J--enable-preview`. Test classes compiled with preview features also need `<argLine>--enable-preview</argLine>` in the Surefire and Failsafe configuration |
| `Warning: The option '-H:...' is experimental` | A library or the application adds an experimental VM option | Ask the library to remove it, or wrap it with `-H:+UnlockExperimentalVMOptions` and `-H:-UnlockExperimentalVMOptions` |

## SSL and certificate assumptions

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| HTTPS calls fail with `MalformedURLException: Accessing a URL protocol that was not enabled`, `Invalid REST Client URL used: 'https://...'`, or `requires SSL support but it is disabled` | No extension enabled native SSL, or `quarkus.ssl.native=false` overrides them | Set `quarkus.ssl.native=true` and rebuild |
| HTTPS calls fail only in the native executable with `unable to find valid certification path to requested target` | The executable contains the CA certificates of the machine or builder image that built it, not those of its host | Configure the trust store in the TLS registry, or start the executable with `-Djavax.net.ssl.trustStore=...` and `-Djavax.net.ssl.trustStorePassword=...`. Neither needs a rebuild |
| `UnsupportedFeatureError: Inaccessible trust store: ...` or `the trustAnchors parameter must be non-empty` | The file from `-Djavax.net.ssl.trustStore` does not exist on the host, or the password is not set | Check the path, and set `-Djavax.net.ssl.trustStorePassword` too |
| Native binary is unexpectedly much larger | SSL, extra charsets, or broad metadata inclusion increased the image size | Recheck `quarkus.ssl.native`, `quarkus.native.add-all-charsets`, and broad reflection/resource registration |

## Troubleshooting mistakes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Native build uses huge memory or gets killed in CI | The `native-image` heap is too large for the host | Set `quarkus.native.native-image-xmx` to a realistic limit and expect slower builds |
| A class-init or reachability issue is still unclear after reading the top error | Only the final failure is visible | Enable `quarkus.native.enable-reports`, add `-H:+PrintClassInitialization`, and use `--trace-object-instantiation` for the specific type |
| `gdb` or `perf` gives weak stack traces | The binary lacks debug symbols or local symbols | Rebuild with `quarkus.native.debug.enabled=true` and `-H:-OmitInlinedMethodDebugLineInfo` |
| No `.debug` file appears next to the binary | `objcopy` is not on the path of the local build host. Symbols are embedded in the binary instead | Install `binutils` (`objcopy`) and rebuild, or use a container build, which has its own `objcopy` |
| Native tests time out even though the app eventually starts | Native startup under test is slower than the default wait window | Increase `quarkus.test.wait-time` |

## Metadata file placement

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Manual `resource-config.json` seems ignored or gets overwritten | The file was placed directly under `META-INF/native-image/` | Put it under `src/main/resources/META-INF/native-image/<group-id>/<artifact-id>/` |
| Generated native-image agent files make later builds unstable or surprising | Generated config was applied blindly | Treat agent output as informative first; review and check in only the minimal stable metadata |
