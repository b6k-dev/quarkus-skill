# Quarkus JAR Packaging Gotchas

Common jar packaging pitfalls, symptoms, and fixes.

## Delivery and layout mistakes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `quarkus-run.jar` exists but startup fails with missing classes/resources | Only the runner jar was copied, not the full `quarkus-app/` directory | Ship the entire `quarkus-app/` directory, including `app/`, `lib/`, and `quarkus/` |
| Container starts with `java -jar app.jar` but the file does not exist | The image entrypoint assumes an uber jar while the build produced `fast-jar` | Align the entrypoint with the selected jar type and actual output layout |
| Older scripts expect the pre-`fast-jar` layout | The build defaults to `fast-jar` | Update the scripts, or use `legacy-jar` (deprecated) only when compatibility requires it |

## Re-augmentation and build-time values

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Build-time property changes appear ignored after packaging | The app was built as `fast-jar`, `uber-jar`, or `aot-jar`, not `mutable-jar` | Rebuild as `mutable-jar` before trying `quarkus.launch.rebuild=true` |
| Re-augmentation runs but the app never starts | `quarkus.launch.rebuild=true` rebuilds augmentation output and exits by design | Run the rebuild step first, then launch normally without the rebuild flag |
| Re-augmentation cannot use a new feature or driver | The needed extension was not present at original build time | Include the extension during the original build |
| Re-augmentation stops working after image slimming | `quarkus-app/lib/deployment/` was deleted to save space | Keep `lib/deployment/` if future re-augmentation is required |
| Native image is not produced for a mutable-jar project | `mutable-jar` cannot be used with native images | Keep the native build on a non-mutable package type |
| Sensitive values appear inside mutable-jar contents | Build-time `quarkus.*` values were put in `pom.xml` or `gradle.properties` | Keep secrets out of build tool config and inject them at runtime |
| Startup logs `Build time property cannot be changed at runtime` and the app runs with the old value | A build-time property has another value at launch. The default `warn` logs the mismatch and keeps the packaged value | Rebuild or re-augment with the new value. Set `quarkus.config.build-time-mismatch-at-runtime=fail` to stop startup instead |

## Uber-jar pitfalls

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Uber-jar build fails or runtime verification breaks | Dependency resource entries conflict when merged | Exclude conflicting entries with `quarkus.package.jar.user-configured-ignored-entries` |
| Excluded entries still appear in the uber jar | The property name is wrong, for example `quarkus.package.ignored-entries`, or the Gradle option `--ignored-entry` is used, which has no effect | Use `quarkus.package.jar.user-configured-ignored-entries` |
| A signed dependency no longer verifies at runtime | Uber-jar merging drops JAR signatures from signed dependencies, and signature files are excluded by default | Keep the signed dependency out of the uber jar, or use `fast-jar` |
| Downstream script cannot find the expected jar name | The default `-runner` suffix changed the final filename | Point the script at `<artifactId>-<version>-runner.jar`, or set `quarkus.package.runner-suffix` or `add-runner-suffix=false` |

## Optional dependency filtering pitfalls

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Expected optional driver/provider is missing from the package | `filter-optional-dependencies=true` is set, but the dependency is not listed, or it is listed as `groupId:artifactId:jar` | List it in `quarkus.package.jar.included-optional-dependencies` as `groupId:artifactId::jar`, with two colons |
| Package still contains all optional dependencies | The include list was set but filtering itself was not enabled | Set both `quarkus.package.jar.filter-optional-dependencies=true` and the include list |

## AOT cache pitfalls

The file each setting writes is in [api.md](./api.md#aot-cache).

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| No `app.aot` after `./mvnw package` | The default phase writes `app.aot` in integration tests, which `package` does not run. Or the target is below 25, which writes `app-cds.jsa` | Use `verify -DskipITs=false` on a Java 25+ target, or set `aot.type=aot` and `aot.phase=build` |
| `app-cds.jsa` is written instead of `app.aot` | `aot.type=auto` picks AppCDS for a target below 25 | Use a Java 25+ target, or set `aot.type=aot` and `aot.phase=build` |
| Warning: building AppCDS from integration tests is not supported, and no archive is written | `aot.phase=integration-tests` with the AppCDS type | Use `phase=build` for AppCDS |
| The JVM does not use the cache | The runtime JDK differs from the build JDK, or the JVM runs outside `quarkus-app/` | Use the exact same JDK, run from the directory that holds the file, and check with `-Xlog:aot` |

## Tree-shaking pitfalls

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `ClassNotFoundException` or `NoClassDefFoundError` at runtime | A class needed at runtime was judged unreachable | Set `quarkus.package.jar.tree-shake.mode=none` to confirm, then exclude the artifact with `quarkus.package.jar.tree-shake.excluded-artifacts` |
| `mutable-jar` build has no tree-shaking | Tree-shaking is not supported for `mutable-jar` | Use `fast-jar` or `uber-jar` for tree-shaken output |
| Size saved is smaller than the build log summary | The log reports raw bytecode; the JAR is compressed and keeps non-class resources | Measure the packaged JAR, not the log line |

## jlink pitfalls

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| jlink build fails | jlink needs Java 25 or later | Build with JDK 25+ |
| Image fails on another machine | The image is built for one OS and architecture | Build the image on each target OS and architecture |
| The image fails at startup with `Class loader for ModuleClassLoader[...] does not link against package io.quarkus.arc` | In Quarkus 3.40, this happens to every application with an HTTP extension, such as `quarkus-rest` or `quarkus-reactive-routes` | Ship the `fast-jar`, which the same build produces |
| The image is built although `quarkus.jlink.enabled=false` is set | The extension does not read the property | Remove the extension |

## See Also

- [./configuration.md](./configuration.md) - The properties behind these failure modes
- [./patterns.md](./patterns.md) - Safer package selection and delivery workflows
