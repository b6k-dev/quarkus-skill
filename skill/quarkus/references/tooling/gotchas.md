# Quarkus Tooling Gotchas

Common pitfalls across the CLI, Maven, and Gradle, with the fix for each.

## CLI Availability and Version Drift

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `quarkus: command not found` | CLI not installed or not on `PATH` | Install with SDKMAN, Homebrew, Chocolatey, Scoop, or JBang, then run `quarkus --version` |
| JBang reports that `app` is not readable | JBang is too old for `app install` | Upgrade JBang, then reinstall with `jbang app install --fresh --force quarkus@quarkusio` |
| `quarkus test` never ends in a script or agent session | It starts continuous testing | Use `quarkus test --once` |
| A command or flag from the docs fails locally | The installed CLI is a different release | Check `quarkus <command> --help`. The client help is authoritative |
| A newer extension does not show up | The registry catalog is cached, and the default update check is daily | `quarkus --refresh ext ls` |

## Extension Resolution

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `Multiple extensions matching 'jdbc'`, when you create a project followed by `Failed to create project because of invalid extensions` | The term matches several extensions | Use the exact name or GAV, for example `io.quarkus:quarkus-jdbc-postgresql` |
| `'dependencies.dependency.version' for io.quarkus:<name>:jar is missing` | The extension was renamed or removed, or the platform BOM is not imported | Use the current name, see [SKILL.md](../../SKILL.md#names-that-changed) |
| `Cannot find a dependency matching '...'` when you create a project, or `Nothing installed because keyword(s) '...' were not matched in the catalog` when you add an extension | Typo, or no catalog entry for the term | Search with `quarkus ext list --concise -i -s <term>` |
| Unexpected extensions added | A glob such as `smallrye-*` matched many extensions, also from other platforms such as Camel | Use exact IDs in scripts. When you remove the extensions, also remove the BOM that was added, for example `quarkus-camel-bom` |
| `registry.quarkus.io` extensions disappear | A custom registry list replaced the default | Keep `registry.quarkus.io` in the list |
| Extensions from a company registry are missing | The registry is not listed, or is set to `enabled: false` | Add it to the list, in the order you want |

## Platform and Versions

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Build fails because imported platform BOMs `belong to different platform releases` or `belong to different platform streams` | A member BOM has another version than `quarkus-bom` | Use one version for all platform BOMs. `quarkus:info` shows the right one, for example `[3.37.3 -> 3.40.2.1]` |
| `quarkus:info` shows `[<version> -> managed]` for an extension | Its version is set explicitly and differs from the BOM | Remove the explicit version so the BOM manages it |
| `quarkus:info` shows a BOM as `not recommended` | The project uses no extension from this BOM | Remove the import |
| An extension has an unknown origin | No configured registry lists it | Add the registry that lists it, or confirm the artifact is intended |

## Update

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| An expected change is missing after `quarkus update` | The recipe does not cover that item, or an extension is incompatible with the target | Make the change by hand, and check the migration guide |
| The build breaks after an update | The update command automates only part of the migration | Apply the steps from the migration guide for the target version |

## Maven

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `mvn dependency:tree` lacks extension dependencies | Deployment dependencies exist only at build time, and standard plugins do not see them | `./mvnw quarkus:dependency-tree` |
| Tests resolve dependencies differently from the build | The test JVM does not inherit Maven CLI settings | Pass `maven.settings`, `maven.repo.local`, and `maven.home` through surefire and failsafe `systemPropertyVariables` |
| Offline build misses a dependency | Standard plugins cannot pre-download deployment dependencies | `./mvnw quarkus:go-offline` while online |
| `Native` build not produced | No `native` profile in the pom, or the flag is missing | Add the profile, then run `./mvnw install -Dnative` |
| Build fails with `Unsatisfied dependency` for a bean from a library module, or REST resources of that module are missing | Library modules are not indexed by default | Add `jandex-maven-plugin` to that module |

## Gradle

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `Configuration cache entry discarded because incompatible task was found` | `quarkusDev`, `quarkusTest`, `quarkusRun`, `deploy`, and the extension, info, and update tasks do not support the configuration cache | Nothing to fix, the task still runs. `--no-configuration-cache` removes the message. Build tasks such as `quarkusBuild` and `imageBuild` use the cache |
| Build does not rerun after changing an environment variable | A non-`QUARKUS_` variable used in `application.properties` is not a task input. A declaration below `compileJava { }`, or one with a regular expression, has no effect | Put `quarkus { cachingRelevantProperties.add("FOO_MESSAGE") }` directly below `plugins`, see [configuration.md](./configuration.md#task-inputs) |
| A `${foo.message}` expression in `application.properties` ignores `-Dfoo.message=...` | Gradle passes only `quarkus.*` system properties on to the build | Use an environment variable |
| `quarkus dev` ends with `Unable to access jarfile .../build/<name>-dev.jar` | `org.gradle.daemon=false` is set. The file is deleted when Gradle ends, before the CLI starts it | Run `./gradlew --console=plain quarkusDev`, or allow the daemon |
| `nativeArgs` rejects `container-build` in Groovy | Groovy DSL keys use lower camel case | Use `containerBuild = true`. Kotlin DSL accepts `"container-build" to true` |
| `maven-publish` refuses to publish | The platform BOM is an `enforcedPlatform` | `tasks.withType(GenerateModuleMetadata).configureEach { suppressedValidationErrors.add('enforced-platform') }` |

## Dev Mode, Analytics, and Remote Dev

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| The debugger cannot connect from another host or container | `debugHost` defaults to `localhost` | Add `--debug-host=0.0.0.0` (CLI) or `-DdebugHost=0.0.0.0` (Maven and Gradle) |
| The application starts without waiting for the debugger | In a Gradle project, `quarkus dev --suspend` and `-Dsuspend` without a value are ignored | Use `-Dsuspend=y` |
| Dev mode waits a few seconds on the first run | The analytics opt-in prompt | Answer it, or disable with `-Dquarkus.analytics.disabled=true` |
| `Server did not start a remote dev session: Incorrect password` | `quarkus.live-reload.password` differs between the two sides | Use the same `LIVE_RELOAD_PASSWORD` for the build of the remote application and for the local command |
| `Server did not start a remote dev session. Make sure the environment variable 'QUARKUS_LAUNCH_DEVMODE' is set` | The remote application runs in normal mode | Start it with `QUARKUS_LAUNCH_DEVMODE=true` |
| Remote dev cannot update files in the container | The container user cannot write to `/deployments` | Add `RUN chmod o+rw -R /deployments` to the dev Dockerfile, never to production |

## Images, Plugins, and Shell

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `quarkus image push` fails with auth errors | Registry credentials are missing or wrong | Pass `--registry-username` and `--registry-password-stdin` |
| Plugin works in one project only | It is in the project catalog | Check `<project>/.quarkus/cli/plugins/quarkus-cli-catalog.json` |
| User plugin is ignored inside a project | The project catalog overrides the user catalog | Use `--user` to act on the user scope |
| Completion works only in the current terminal | Completion is not in the shell profile | Add `source <(quarkus completion)` to the profile |

## See Also

- [../dev-services/README.md](../dev-services/README.md) - Dev mode behavior
- [../dependency-injection/README.md](../dependency-injection/README.md) - Bean discovery
- [../native-image/README.md](../native-image/README.md) - Native build failures
