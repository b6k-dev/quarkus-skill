# Quarkus JAR Packaging Configuration Reference

Use this file for the jar packaging settings that change artifact shape, delivery layout, and post-build behavior.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.package.jar.type` | `fast-jar` | You need `uber-jar`, `mutable-jar`, `aot-jar`, or `legacy-jar` (deprecated) (build time) |
| `quarkus.package.output-directory` | build-tool default | Different package variants must be written to separate output directories |
| `quarkus.package.output-name` | build-tool artifact name | The final artifact base name should differ from project coordinates |
| `quarkus.package.runner-suffix` | `-runner` | The generated runner artifact needs a custom suffix |
| `quarkus.package.jar.add-runner-suffix` | `true` | An uber jar should replace the original artifact name instead of adding a suffix |
| `quarkus.package.jar.user-configured-ignored-entries` | - | Conflicting or unwanted entries must be removed from an uber jar. Signature files are already excluded |
| `quarkus.package.jar.filter-optional-dependencies` | `false` | Optional dependencies should be filtered out unless explicitly included |
| `quarkus.package.jar.included-optional-dependencies` | - | Only specific optional dependencies should be packaged |
| `quarkus.package.jar.include-dependency-list` | `true` | Set `false` to skip the dependency coordinate list in `fast-jar` or `mutable-jar` |
| `quarkus.package.jar.user-providers-directory` | - | A mutable jar should expose a directory for user-supplied jars, processed at re-augmentation (build time) |
| `quarkus.package.output-timestamp` | - | Archive entries need a fixed timestamp (build time) |
| `quarkus.package.jar.aot.enabled` | `false` | An AOT cache file should be generated for JVM startup (build time) |
| `quarkus.package.jar.aot.type` | - (`auto`) | Force the cache type: `aot` (Leyden `app.aot`), `app-cds`, or `scc` (build time) |
| `quarkus.package.jar.aot.phase` | - (`auto`) | Write the cache in `package` (`build`) instead of the integration-test run (build time) |
| `quarkus.package.jar.tree-shake.mode` | `none` | Unreachable dependency classes should be removed from the JAR (experimental, build time) |
| `quarkus.package.jar.tree-shake.excluded-artifacts` | - | An artifact breaks under tree-shaking and all its classes must be kept (build time) |
| `quarkus.config.build-time-mismatch-at-runtime` | `warn` | Startup should fail instead of ignoring a build-time value that changed at launch |

## Choose the package type

Set the type in `application.properties` when the artifact shape is part of the service's delivery contract:

```properties
quarkus.package.jar.type=uber-jar
```

Valid values are `fast-jar` (default), `uber-jar`, `mutable-jar`, `aot-jar`, and `legacy-jar`. Pass `-Dquarkus.package.jar.type=...` on the command line for a one-off build.

## Uber-jar exclusions

```properties
quarkus.package.jar.type=uber-jar
quarkus.package.jar.user-configured-ignored-entries=META-INF/conflicting-resource.txt
```

Entries are paths as they appear in the jar. Separate several entries with commas.

Set `quarkus.package.jar.add-runner-suffix=false` only when replacing the original jar name is intentional and downstream tooling expects that exact filename.

## Separate outputs for multiple builds

```properties
quarkus.package.output-directory=postgresql-quarkus-app
quarkus.package.output-name=orders-postgresql
```

This matters when the same module is packaged multiple times with different build-time settings and you need both outputs preserved.

## Mutable-jar for re-augmentation

```properties
quarkus.package.jar.type=mutable-jar
quarkus.config.build-time-mismatch-at-runtime=fail
```

`mutable-jar` is required to rebuild augmentation output after packaging. Re-augmentation is triggered at launch with `-Dquarkus.launch.rebuild=true` (see [api.md](./api.md)).

With `fail`, a launch-time value for a build-time property that differs from the packaged value stops startup. See [gotchas.md](./gotchas.md).

## User providers directory for mutable jars

```properties
quarkus.package.jar.user-providers-directory=providers
```

This creates a directory in the packaged layout where users can place jars that become effective only after re-augmentation. It is for mutable-jar workflows only.

## Optional dependency filtering

```properties
quarkus.package.jar.filter-optional-dependencies=true
quarkus.package.jar.included-optional-dependencies=org.postgresql:postgresql::jar,com.oracle.database.jdbc:ojdbc11::jar
```

Both lines are required. The include list is ignored unless filtering is `true`. Each entry uses the shape `groupId:artifactId[:classifier[:type]]`, separated by commas.

## AOT cache

```properties
quarkus.package.jar.aot.enabled=true
quarkus.package.jar.aot.type=aot
quarkus.package.jar.aot.phase=build
```

The example forces the Leyden `app.aot` file and writes it in `package`. Without the two last lines, `aot.type` and `aot.phase` use their defaults, and the file depends on the Java target. See the table in [api.md](./api.md#aot-cache) for the file, the build step, and the JVM flag for each combination.

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.package.jar.aot.additional-recording-args` | - | Extra JVM logging for the training run. Commas inside an argument must be escaped |

## Tree-shaking

```properties
quarkus.package.jar.tree-shake.mode=classes
quarkus.package.jar.tree-shake.excluded-artifacts=org.bouncycastle:bcprov-jdk18on
```

`none` is the default. `excluded-artifacts` takes a comma-separated list of `groupId:artifactId[:classifier[:type]]`. Excluded artifacts keep all their classes. Libraries that check their own integrity, such as BouncyCastle FIPS, are typical exclusions.

## jlink image

```properties
quarkus.jlink.launcher-name=orders
```

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.jlink.enabled` | `true` | Has no effect, the image is always built. Remove the extension instead |
| `quarkus.jlink.launcher-name` | `my-app` | The launcher script in `bin/` needs a project name |
| `quarkus.jlink.image-path` | `image` | The image directory name under the output directory |
| `quarkus.jlink.output-directory` | `target/jlink-output` | The jlink build output location |
| `quarkus.jlink.staging-directory` | `staging` | The staging directory relative to the output directory |
| `quarkus.jlink.min-heap-size` | - | The image should start with a minimum heap size |
| `quarkus.jlink.max-heap-size` | - | The image should cap its heap size |

## SBOM generation

```properties
quarkus.cyclonedx.runtime-only=true
```

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.cyclonedx.enabled` | `true` | Turn off SBOM generation (build time) |
| `quarkus.cyclonedx.format` | `json` | `xml` or `all` is needed (build time) |
| `quarkus.cyclonedx.schema-version` | - | A specific CycloneDX schema version is required (build time) |
| `quarkus.cyclonedx.runtime-only` | `false` | The SBOM should list only runtime dependencies (build time) |
| `quarkus.cyclonedx.include-license-text` | `false` | License texts must be included (build time) |

## Launch-time rebuild switch

Pass `-Dquarkus.launch.rebuild=true` on the command line for a `mutable-jar` re-augmentation run (`quarkus.launch.rebuild`, default `false`). It is an operational flag, not a steady-state runtime setting, and it is not set in `application.properties`.

## See Also

- [./api.md](./api.md) - Concrete commands and output layout examples
- [./gotchas.md](./gotchas.md) - Failure modes caused by wrong package settings or launch assumptions
- [../configuration/README.md](../configuration/README.md) - Broader build-time vs runtime config behavior
