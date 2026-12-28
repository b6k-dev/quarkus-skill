# Quarkus JAR Packaging API Reference

Use this file for package type commands, artifact shape, and the launch command for each layout.

## Select a package type

Maven:

```bash
./mvnw package -Dquarkus.package.jar.type=fast-jar
./mvnw package -Dquarkus.package.jar.type=uber-jar
./mvnw package -Dquarkus.package.jar.type=mutable-jar
./mvnw package -Dquarkus.package.jar.type=aot-jar
```

Gradle:

```bash
./gradlew build -Dquarkus.package.jar.type=fast-jar
./gradlew build -Dquarkus.package.jar.type=uber-jar
./gradlew build -Dquarkus.package.jar.type=mutable-jar
```

To set the type in `application.properties`, see [configuration.md](./configuration.md).

## Package type outputs

| Type | Output shape | Typical launch | Best fit |
|------|--------------|----------------|----------|
| `fast-jar` | `target/quarkus-app/` or `build/quarkus-app/` directory | `java -jar quarkus-run.jar` from that directory layout | Default production JVM packaging |
| `mutable-jar` | Same as `fast-jar` plus `lib/deployment/` | Same as `fast-jar` | Re-augmentation or remote dev |
| `aot-jar` | Same as `fast-jar` (`quarkus-app/`) plus an AOT cache file | `-XX:AOTCache=app.aot` or `-XX:SharedArchiveFile=app-cds.jsa`, see [AOT cache](#aot-cache) | JVM cold start |
| `uber-jar` | Single runnable jar in the build output directory | `java -jar target/<artifactId>-<version>-runner.jar` | Single-file delivery |
| `legacy-jar` | Older Quarkus jar layout (deprecated) | Depends on produced legacy runner jar layout | Compatibility with older tooling/scripts only |

## Fast-jar layout

Maven output root:

```text
target/quarkus-app/
  app/
  lib/
  quarkus/
  quarkus-app-dependencies.txt
  quarkus-run.jar
```

Gradle output root:

```text
build/quarkus-app/
  app/
  lib/
  quarkus/
  quarkus-app-dependencies.txt
  quarkus-run.jar
```

Launch:

```bash
java -jar target/quarkus-app/quarkus-run.jar
java -jar build/quarkus-app/quarkus-run.jar
```

The full `quarkus-app/` directory is the deliverable. Do not copy only `quarkus-run.jar`.

## Mutable-jar delta

`mutable-jar` keeps the `fast-jar` layout and adds deployment artifacts:

```text
quarkus-app/
  lib/
    deployment/
```

That `lib/deployment/` directory is what enables re-augmentation and remote dev style rebuild workflows after packaging. Native executables cannot be built from a mutable jar.

## Uber-jar behavior

Basic build:

```bash
./mvnw package -Dquarkus.package.jar.type=uber-jar
./gradlew build -Dquarkus.package.jar.type=uber-jar
```

Maven writes the runner jar as `target/<artifactId>-<version>-runner.jar` for the default final name. With `<packaging>jar</packaging>`, it also renames the original jar to `<artifactId>-<version>.jar.original`. The `quarkus` packaging of generated projects creates no original jar. `quarkus.package.runner-suffix` changes the runner suffix. `quarkus.package.jar.add-runner-suffix=false` writes the uber jar under the original jar name instead, and no `.original` file is kept.

Exclude conflicting entries with `quarkus.package.jar.user-configured-ignored-entries` (see [configuration.md](./configuration.md)). Do not use the Gradle option `--ignored-entry`. The build accepts it, but the entry stays in the jar.

## Re-augmentation command

Build as mutable jar first, then rebuild augmentation output with new build-time config:

```bash
./mvnw package -Dquarkus.package.jar.type=mutable-jar
java -jar -Dquarkus.launch.rebuild=true -Dquarkus.datasource.db-kind=mysql target/quarkus-app/quarkus-run.jar
```

```bash
./gradlew build -Dquarkus.package.jar.type=mutable-jar
java -jar -Dquarkus.launch.rebuild=true -Dquarkus.datasource.db-kind=mysql build/quarkus-app/quarkus-run.jar
```

This command rebuilds augmentation output and exits. It does not start the application normally. Augmentation can only use extensions that were present at original build time.

## AOT cache

`aot.enabled=true` with no `quarkus.package.jar.type` selects `aot-jar`. The layout is the fast-jar layout plus one cache file. The file and the step that writes it depend on the Java target and the two AOT settings:

| Java target | `aot.type` | `aot.phase` | File | Written during | JVM flag |
|-------------|------------|-------------|------|----------------|----------|
| 25 or newer | unset (`auto`) | unset | `app.aot` | integration tests | `-XX:AOTCache=app.aot` |
| 25 or newer | unset (`auto`) | `build` | `app.aot` | `package` | `-XX:AOTCache=app.aot` |
| below 25 | unset (`auto`) | unset or `build` | `app-cds.jsa` | `package` | `-XX:SharedArchiveFile=app-cds.jsa` |
| any | `aot` | `build` | `app.aot` | `package` | `-XX:AOTCache=app.aot` |
| any | `aot` | unset | `app.aot` | integration tests | `-XX:AOTCache=app.aot` |
| any | `app-cds` | unset or `build` | `app-cds.jsa` | `package` | `-XX:SharedArchiveFile=app-cds.jsa` |

"Integration tests" means the `@QuarkusIntegrationTest` run in `verify`. Generated Maven projects skip it unless `-DskipITs=false` is set. When the build runs on JDK 25 or newer, these tests write `app.aot` for a target below 25 too, next to `app-cds.jsa`.

Java 25+ target, cache trained in integration tests:

```bash
./mvnw verify -Dquarkus.package.jar.aot.enabled=true -DskipITs=false
cd target/quarkus-app
java -XX:AOTCache=app.aot -jar quarkus-run.jar
```

Gradle: `./gradlew build quarkusIntTest -Dquarkus.package.jar.aot.enabled=true`.

Any target, cache written by `package` (AppCDS):

```bash
./mvnw package -Dquarkus.package.jar.aot.enabled=true -Dquarkus.package.jar.aot.type=app-cds
cd target/quarkus-app
java -XX:SharedArchiveFile=app-cds.jsa -jar quarkus-run.jar
```

Any target, Leyden `app.aot` written by `package`:

```bash
./mvnw package -Dquarkus.package.jar.aot.enabled=true -Dquarkus.package.jar.aot.type=aot -Dquarkus.package.jar.aot.phase=build
cd target/quarkus-app
java -XX:AOTCache=app.aot -jar quarkus-run.jar
```

Container images with the cache: add `-Dquarkus.container-image.build=true` and see [../packaging-containers/README.md](../packaging-containers/README.md).

## Tree-shaking (experimental)

Removes unreachable classes from dependency JARs. Disabled by default.

```bash
./mvnw package -Dquarkus.package.jar.tree-shake.mode=classes
```

Applies to `fast-jar`, `uber-jar`, `legacy-jar`, and `aot-jar`. Not supported for `mutable-jar`. The build log prints a summary line with the removed class count.

## jlink image (experimental)

Requires JDK 25 or newer. Adds a self-contained runtime image next to the JAR.

```bash
./mvnw quarkus:add-extension -Dextensions='quarkus-jlink'
./mvnw package
./target/jlink-output/image/bin/my-app
```

Gradle adds the extension with `./gradlew addExtension --extensions='quarkus-jlink'`.

Image layout:

```text
target/jlink-output/image/
  bin/        launcher script (name from quarkus.jlink.launcher-name)
  lib/        JDK runtime modules
  lib/quarkus/ application modules, loaded on demand after startup
```

Limits:

- The image of an application with an HTTP extension, such as `quarkus-rest`, is built but fails at startup. See [gotchas.md](./gotchas.md#jlink-pitfalls). Command-mode applications start.
- CDS and AOT precompilation are not supported for jlink images yet.
- The image runs only on the OS and architecture it was built for.

## Distribution SBOM (CycloneDX)

Add the extension. The version comes from the Quarkus BOM:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-cyclonedx</artifactId>
</dependency>
```

```gradle
implementation("io.quarkus:quarkus-cyclonedx")
```

The SBOM is written on every build to the build output directory as `<executable-name>-cyclonedx.<format>`. Properties are in [configuration.md](./configuration.md).

- Fast JAR: the executable JAR is the main component; build-time dependencies are recorded too.
- Mutable JAR: deployment JARs in `lib/deployment/` are listed with scope `excluded`.
- Uber JAR: the SBOM is published as a Maven artifact unless the `attachSboms` parameter of `quarkus:build` is `false`.

## Output naming

Output names and directories are set with properties (see [configuration.md](./configuration.md)). Use them when several package variants must coexist in one build tree.

## Container layout note

- `fast-jar`, `mutable-jar`, and `aot-jar` images run `quarkus-run.jar` from the `quarkus-app/` layout. Jib puts it in `/home/jboss`, the working directory, by default.
- `uber-jar` images have no `quarkus-run.jar`. A custom entrypoint must reference the runner jar. The generated `Dockerfile.jvm` does not fit, see [../packaging-containers/gotchas.md](../packaging-containers/gotchas.md#layout-and-entrypoint-mismatches).
- If you override a container entrypoint manually, align it with the selected jar type instead of hard-coding one layout for all builds.

## See Also

- [./configuration.md](./configuration.md) - The properties behind these commands and output shapes
- [./patterns.md](./patterns.md) - How to choose among these layouts in practice
- [../packaging-containers/README.md](../packaging-containers/README.md) - Container images with a startup cache
