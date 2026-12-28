# Quarkus JAR Packaging Usage Patterns

Use these patterns to choose a jar layout based on operational needs instead of habit.

## Pattern: Default service packaging with `fast-jar`

When to use:

- Standard JVM service deployment.
- Container images or ZIP bundles can carry a directory, not just one file.

Example:

```bash
./mvnw package
java -jar target/quarkus-app/quarkus-run.jar
```

```bash
./gradlew build
java -jar build/quarkus-app/quarkus-run.jar
```

Ship the whole `quarkus-app/` directory, not only `quarkus-run.jar`.

## Pattern: Single-file handoff with `uber-jar`

When to use:

- The deployment target or operator strongly prefers one runnable file.
- You are handing off artifacts to environments that do not want a `quarkus-app/` directory.

Example:

```bash
./mvnw package -Dquarkus.package.jar.type=uber-jar
java -jar target/<artifactId>-<version>-runner.jar
```

For `com.example:orders:1.0.0` the file is `target/orders-1.0.0-runner.jar`.

```bash
./gradlew build -Dquarkus.package.jar.type=uber-jar
```

Tradeoff:

- Distribution is simpler.
- Dependency layering and file-level separation are gone.
- Resource/signature conflicts are more likely to matter. See [configuration.md](./configuration.md) for exclusions.

## Pattern: Ship one mutable build for environment-specific build-time choices

When to use:

- Users must change build-time-fixed behavior after packaging.
- One binary distribution must support multiple environment variants.

Example:

```properties
quarkus.package.jar.type=mutable-jar
quarkus.config.build-time-mismatch-at-runtime=fail
```

```bash
java -jar -Dquarkus.launch.rebuild=true -Dquarkus.datasource.db-kind=mysql target/quarkus-app/quarkus-run.jar
```

The rebuild step exits without starting the app. Start the app again without the flag. Re-augmentation uses only extensions present at packaging time (see [gotchas.md](./gotchas.md)). Keep secrets out of the build-time config.

## Pattern: Prepare a mutable jar for remote dev

When to use:

- The app runs remotely in a dev environment and local changes must sync into that environment.

Example:

```properties
quarkus.package.jar.type=mutable-jar
# Read at build time. Use a long random value.
quarkus.live-reload.password=${LIVE_RELOAD_PASSWORD}
```

Remote process:

```bash
export QUARKUS_LAUNCH_DEVMODE=true
java -jar target/quarkus-app/quarkus-run.jar
```

Local side:

```bash
./mvnw quarkus:remote-dev -Dquarkus.live-reload.url=http://my-remote-host:8080
./gradlew quarkusRemoteDev -Dquarkus.live-reload.url=http://my-remote-host:8080
```

This is a development workflow only, not a production packaging pattern.

## Pattern: Multi-build outputs with isolated directories

When to use:

- One module is packaged several times with different build-time config.
- You need to preserve each resulting `quarkus-app/` directory.

Example:

```properties
quarkus.package.output-directory=oracle-quarkus-app
quarkus.package.output-name=orders-oracle
```

Create a separate output directory per variant instead of letting later builds overwrite `quarkus-app`.

## Pattern: Package only the optional dependencies a variant actually needs

When to use:

- A project declares several optional drivers/providers.
- Each packaged variant should include only one selected subset.

Example:

```properties
quarkus.package.jar.filter-optional-dependencies=true
quarkus.package.jar.included-optional-dependencies=org.postgresql:postgresql::jar
```

## Pattern: Keep container entrypoints aligned with jar type

When to use:

- A Dockerfile or container-image extension overrides the default JVM command.

Example:

```properties
quarkus.jib.jvm-entrypoint=java,-jar,quarkus-run.jar
```

Use this only when the packaged layout is `fast-jar`, `mutable-jar`, or `aot-jar` and the working directory matches. Jib uses `/home/jboss` as the working directory by default (see [../packaging-containers/README.md](../packaging-containers/README.md)). With `uber-jar`, point the entrypoint at the runner jar instead.

## Pattern: Cold-start JVM service with an AOT cache

When to use:

- Startup time matters on the JVM, and native executables are not an option (debuggers, JFR, and JMX must keep working).
- Build and runtime use the same JDK.
- The project compiles for Java 25 or newer, and the pipeline runs integration tests in `verify`.

Example:

```bash
./mvnw verify -Dquarkus.package.jar.aot.enabled=true -DskipITs=false
cd target/quarkus-app
java -XX:AOTCache=app.aot -jar quarkus-run.jar
```

The integration tests train the cache, so make them represent the production workload. Other Java targets, and pipelines without integration tests, need a different file and flag. The table in [api.md](./api.md#aot-cache) lists each combination.

## Pattern: Shrink dependency JARs with tree-shaking

When to use:

- Image or artifact size matters and the application uses a small part of its dependencies.
- The team accepts an experimental feature and runs integration tests against the result.

Example:

```properties
quarkus.package.jar.tree-shake.mode=classes
quarkus.package.jar.tree-shake.excluded-artifacts=org.bouncycastle:bcprov-jdk18on
```

If the service fails with `ClassNotFoundException` or `NoClassDefFoundError`, set `mode=none` to confirm the cause (see [gotchas.md](./gotchas.md)).

## Pattern: Ship a self-contained runtime with jlink

When to use:

- You want a JDK footprint smaller than the full JDK without going native.
- You control the target OS and architecture and build the image for each one.
- JDK 25+ is available in the pipeline, and experimental status is acceptable.
- The application has no HTTP extension, for example a command-mode tool. Images of web applications fail at startup, see [gotchas.md](./gotchas.md#jlink-pitfalls).

Example:

```bash
./mvnw quarkus:add-extension -Dextensions='quarkus-jlink'
./mvnw package
./target/jlink-output/image/bin/my-app
```

The image contains its own `java` launcher, so the target machine needs no JDK. The build still produces the JAR in `target/` too. Start the image once in the pipeline before you ship it.

## Pattern: Publish an SBOM with the distribution

When to use:

- A vulnerability scanner or compliance process needs the exact runtime components of the build output.

Example:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-cyclonedx</artifactId>
</dependency>
```

```properties
quarkus.cyclonedx.runtime-only=true
```

`runtime-only` leaves out build-time dependencies. For a mutable jar, the deployment JARs in `lib/deployment/` are left out too.

## See Also

- [./configuration.md](./configuration.md) - Properties that implement these workflows
- [./gotchas.md](./gotchas.md) - Typical ways these patterns break in practice
- [../packaging-containers/README.md](../packaging-containers/README.md) - Image layout and working directory of each image builder
