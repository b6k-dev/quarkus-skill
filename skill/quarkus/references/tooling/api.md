# Quarkus Tooling API Reference

Use this file for command syntax across the Quarkus CLI, the Maven plugin, and the Gradle plugin, plus the Maven and Gradle equivalence table. Settings and property keys live in [configuration.md](./configuration.md).

## CLI Model

- `quarkus` is a command-line facade over Quarkus build tooling.
- It runs workflows for Maven, Gradle, and JBang-backed projects.
- The client help is the authoritative source for the installed version.

```text
quarkus [global-options] [command] [subcommand] [args]
```

```bash
quarkus --help
quarkus <command> --help
```

```text
Usage: quarkus [-ehv] [--refresh] [--verbose] [--config=CONFIG]
               [-D=<String=String>]... [COMMAND]
Options: --refresh (refresh the extension registry cache), --config=CONFIG, -e (show errors),
         --verbose, -D=<key=value> (Java properties), -h, -v
Commands:
  create                  Create a new project (app, cli, extension)
  build                   Build the current project.
  dev                     Run the current project in dev (live coding) mode.
  test                    Run the current project in continuous testing mode.
  extension, ext          Configure extensions (list, categories, add, remove)
  image                   Build (docker, podman, buildpack, jib, openshift) or push a container image.
  deploy                  Deploy (kubernetes, openshift, knative, kind, minikube).
  registry                Configure Quarkus registry client (list, add, remove)
  info                    Display project information and verify versions health.
  update, up, upgrade     Suggest recommended project updates, with the option to apply them.
  version                 Display CLI version information.
  plugin, plug            Configure plugins of the Quarkus CLI (list, add, remove, sync)
  completion              bash/zsh completion:  source <(quarkus completion)
```

## Project Creation

### CLI

```bash
quarkus create app                                  # org.acme:code-with-quarkus
quarkus create app bar                              # org.acme:bar
quarkus create app com.foo:bar:1.0                  # com.foo:bar, version 1.0
quarkus create app org.acme:my-app --gradle
quarkus create app org.acme:my-app --extensions=rest,rest-jackson
```

Defaults: `groupId=org.acme`, `artifactId=code-with-quarkus`, `version=1.0.0-SNAPSHOT`. Omitted segments fall back to these defaults.

Version targeting:

- `-P groupId:artifactId:version` selects a platform release BOM. `-P :quarkus-bom:` means `io.quarkus.platform:quarkus-bom:${project.version}`.
- `-S platformKey:streamId` selects a platform stream from the registry, for example `-S io.quarkus.platform:3.27`. Empty segments resolve to discovered defaults.
- `--dry-run` shows the computed value. Defaults change between releases, so check this before scripting them.
- For production, choose the current LTS stream listed on quarkus.io/releases. Select a stream with `--stream` (CLI `-S`, Maven `-Dstream`).

### Maven

```bash
mvn io.quarkus.platform:quarkus-maven-plugin:<version>:create \
    -DplatformVersion=<version> \
    -DprojectGroupId=org.acme \
    -DprojectArtifactId=my-app \
    -Dextensions="rest,rest-jackson" \
    -B
```

| Attribute | Default | Description |
|-----------|---------|-------------|
| `projectArtifactId` | `code-with-quarkus` | Artifact ID of the generated project. |
| `projectGroupId` | `org.acme` | Group ID of the generated project |
| `projectVersion` | `1.0.0-SNAPSHOT` | Version of the generated project |
| `platformGroupId`, `platformArtifactId`, `platformVersion` | `io.quarkus.platform`, `quarkus-bom`, registry-recommended | Platform BOM to use. The version of the plugin in the command does not select it: without `platformVersion` or `stream`, the project can get another major version |
| `stream` | not set | Platform stream such as `3.33` or `io.quarkus.platform:3.33` |
| `javaVersion` | the JDK that runs Maven | Java release of the project |
| `extensions` | `[]` | Comma-separated extension list |
| `buildTool` | `MAVEN` | `gradle` for Gradle, `gradle-kotlin-dsl` for Gradle with the Kotlin DSL |
| `noBuildToolWrapper` | `false` | Skip `mvnw` or `gradlew` |

Gradle scaffolding through Maven:

```bash
mvn io.quarkus.platform:quarkus-maven-plugin:<version>:create \
    -DplatformVersion=<version> \
    -DprojectArtifactId=my-app \
    -Dextensions="rest,rest-jackson" \
    -DbuildTool=gradle -B
```

The generated project includes a Dockerfile pair for JVM and native builds in `src/main/docker`.

### Gradle

Project scaffolding (CLI or Maven plugin) installs the Gradle wrapper (`./gradlew`). Use `--gradle` with the CLI or `-DbuildTool=gradle` with the Maven goal. If you use a standalone Gradle instead of the wrapper, use the Gradle version the guide names for the release.

## Extensions

### CLI

```bash
quarkus ext ls                              # project: installed; outside a project: release catalog
quarkus ext list --concise -i -s jdbc      # installable extensions matching "jdbc"
quarkus ext add kubernetes health
quarkus ext add smallrye-*
quarkus ext rm kubernetes
```

- Output formats: `--id` (artifactId), `--concise` (artifactId and description), `--full` (concise plus version and status), `--origins` (catalog that provides the extension), `--support-scope` (support scope for a configured offering).
- `-i` limits the list to installable extensions. `-s <term>` filters.
- Partial names resolve (`agroal` becomes `io.quarkus:quarkus-agroal`). Use the exact name or the GAV when a term matches several extensions.

### Maven

```bash
./mvnw quarkus:list-extensions
./mvnw quarkus:add-extension -Dextension=rest
./mvnw quarkus:add-extensions -Dextensions=jdbc-postgresql,agroal
./mvnw quarkus:add-extensions -Dextensions='smallrye-*'
./mvnw quarkus:remove-extension -Dextension=rest
./mvnw quarkus:remove-extensions -Dextensions=rest,rest-jackson
```

- `quarkus:list-extensions` parameters: `all` (default `true`; `false` for installable only), `installed`, `format` (`id`, `concise`, `origins`, `support-scope`, `full`), `searchPattern`, `category`.
- `add-extension` and `remove-extension` take a single `extension`. The plural goals take `extensions`.
- Show any goal's parameters with `./mvnw quarkus:help -Ddetail=true -Dgoal=<goal-name>`.

### Gradle

```bash
./gradlew listExtensions
./gradlew addExtension --extensions="rest"
./gradlew addExtension --extensions='smallrye-*'
./gradlew removeExtension --extensions=rest
```

`listExtensions` takes `--all`, `--installed`, `--category`, `--format`, and `--searchPattern`. `listPlatforms` takes `--installed`. Run `./gradlew help --task <name>` for any task.

## Dev Mode

```bash
quarkus dev
quarkus dev --clean                         # clean as part of the build
./mvnw quarkus:dev
./mvnw quarkus:dev -DwatchedFiles=/path/to/library.jar
./gradlew --console=plain quarkusDev
```

- The Maven goal restarts the Maven process when `pom.xml` changes.
- `watchedFiles` (Maven) adds files whose changes trigger a reload. Extension developers use it with artifacts in the local repository.
- Gradle: use `--console=plain`. Gradle runs as a daemon, so continuous test output falls back to plain logs. `quarkusDev { workingDirectory = ...; environmentVariables = [FOO_VALUE: 'abc'] }` sets the working directory and environment.
- Gradle: a dependency declared in the `quarkusDev` configuration exists only in dev mode:

```groovy
dependencies {
    quarkusDev 'io.quarkus:quarkus-jdbc-h2'
}
```

Dev-mode behavior (live reload, Dev Services, Dev UI, Dev MCP) belongs to [../dev-services/README.md](../dev-services/README.md).

### Debugging

Dev mode listens for a debugger on port `5005` by default, without suspending. The CLI has its own flags. Maven and Gradle read system properties:

| Setting | CLI | Maven and Gradle |
|---------|-----|------------------|
| Switch debugging off | `--no-debug` | `-Ddebug=false` |
| Port | `--debug-port=<port>` | `-DdebugPort=<port>` |
| Host, default `localhost` | `--debug-host=<host>` | `-DdebugHost=<host>` |
| Connect instead of listen | `--debug-mode=connect` | - |
| Wait for the debugger | `--suspend`, in a Gradle project `-Dsuspend=y` | `-Dsuspend=y` |

```bash
quarkus dev --debug-port=5006 --suspend
./mvnw quarkus:dev -DdebugPort=5006 -Dsuspend=y
./gradlew --console=plain quarkusDev -DdebugPort=5006 -Dsuspend=y
```

Gradle ignores `-Dsuspend` without a value, and the CLI passes `--suspend` on in that form. The log then shows `Ignoring invalid value "" for "suspend" param`, and the application starts without waiting.

### Extension JVM Options

Extensions can add JVM options to dev mode. Disable them in the plugin configuration:

- Maven: `<extensionJvmOptions><disableAll>true</disableAll></extensionJvmOptions>`, or `<disableFor><extension>io.quarkus:quarkus-smallrye-health</extension></disableFor>`.
- Gradle: `quarkusDev { extensionJvmOptions { disableAll = true } }`, or `disableFor = ["io.quarkus:quarkus-smallrye-health"]`.

## Test

```bash
quarkus test --once                         # one run, then exit
quarkus test                                # continuous testing, keeps running
./mvnw test                                 # unit tests (surefire)
./mvnw quarkus:test                         # continuous testing outside dev mode
./mvnw verify -DskipITs=false               # *IT and @QuarkusIntegrationTest
./gradlew test
./gradlew quarkusTest
./gradlew quarkusIntTest                    # tests in src/integrationTest/java
./gradlew testNative
```

- Maven pom setup sets `skipITs` to `true`. The `native` profile sets it to `false`, which is why `verify -Dnative` runs integration tests.
- Gradle `quarkusIntTest` depends on `quarkusBuild`, so it builds the artifact first. `testNative` builds the native image first.
- Custom test profile (JVM mode): Maven surefire or failsafe `<quarkus.test.profile>foo</quarkus.test.profile>` in `systemPropertyVariables`; Gradle `test { systemProperty "quarkus.test.profile", "foo" }`. Native tests always run with `prod`.

Test authoring belongs to [../testing/README.md](../testing/README.md).

## Build and Package

```bash
quarkus build
quarkus build --clean
quarkus build --native
quarkus build --native -Dquarkus.native.container-build=true   # on Windows and macOS add --no-tests: the Linux executable cannot run there
./mvnw package
./mvnw install -Dnative
./mvnw install -Dnative -Dquarkus.native.container-build=true
./gradlew build
./gradlew build -Dquarkus.native.enabled=true
./gradlew build -Dquarkus.native.enabled=true -Dquarkus.native.container-build=true
```

- Default JVM output: `target/quarkus-app/quarkus-run.jar` (Maven) or `build/quarkus-app/quarkus-run.jar` (Gradle). Run it with `java -jar`, keeping the whole `quarkus-app` directory.
- Native output: the runner in `target/` or `build/`.
- The container-friendly native build is a 64-bit Linux executable, built inside a builder container. It does not need GraalVM locally.
- Uber-jar: `-Dquarkus.package.jar.type=uber-jar` on either build tool. Jar shapes belong to [../packaging-jars/README.md](../packaging-jars/README.md). Native details belong to [../native-image/README.md](../native-image/README.md).
- Gradle native options go in `quarkusBuild { nativeArgs { containerBuild = true } }` (Groovy, keys in lower camel case) or `tasks.quarkusBuild { nativeArgs { "container-build" to true } }` (Kotlin).

## Container Images and Deploy

```bash
quarkus image build docker                  # also: podman, buildpack, jib, openshift
quarkus image push --registry=<registry> --registry-username=<user> --registry-password-stdin
quarkus deploy kubernetes                   # also: openshift, knative, kind, minikube
./mvnw quarkus:image-build
./mvnw quarkus:image-push
./mvnw quarkus:deploy
./gradlew imageBuild
./gradlew imagePush
./gradlew deploy
```

Image and deploy details belong to [../packaging-containers/README.md](../packaging-containers/README.md) and [../kubernetes/README.md](../kubernetes/README.md).

## Platform Update

```bash
quarkus update                              # to the latest recommended stream
quarkus update --stream=3.40                # to a specific stream
quarkus update --dry-run                    # preview the changes
./mvnw io.quarkus.platform:quarkus-maven-plugin:<version>:update -N
./mvnw quarkus:update -Dstream=3.40
./mvnw quarkus:update -Drewrite=true        # apply the suggested OpenRewrite recipe (goal parameter)
./mvnw quarkus:update -DrewriteDryRun=true  # preview the recipe (goal parameter)
./gradlew quarkusUpdate --stream=3.40 --rewriteDryRun   # preview; use --rewrite to apply
```

Without `-Drewrite` or `-DrewriteDryRun`, the Maven goal asks whether to apply the recipe (`[y]es, [n]o, [d]ry-run`).

- `update` uses OpenRewrite recipes for dependencies, source, and docs. It automates a subset. Review the migration guide for the target version.
- Recipes come from the Quarkus Updates repository. A missing change means the recipe does not cover that item, or an extension is not compatible with the target version.
- The update command is experimental. The procedure is in [patterns.md](./patterns.md#pattern-upgrade-a-project-to-a-newer-stream).

### Project Info

```bash
quarkus info                                # platform and extension versions, health
./mvnw quarkus:info                         # experimental; BOMs and extension versions
./gradlew quarkusInfo                       # experimental; --perModule logs each module
```

An extension with an explicit version that differs from the BOM shows as `[<version> -> managed]`. A member BOM from another platform release shows as `[<version> -> <recommended version>]`, and a BOM without any extension in use as `not recommended`.

## Platform BOM

Maven projects import the platform BOM in `dependencyManagement`. The pom and the plugin declaration are in [configuration.md](./configuration.md#maven):

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>${quarkus.platform.group-id}</groupId>
      <artifactId>quarkus-bom</artifactId>
      <version>${quarkus.platform.version}</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

- Extensions from the same platform share one version. Do not pin an extension version that differs from the BOM.
- Gradle projects declare the platform BOM as an `enforcedPlatform`. Keep it in the build file.

## Dependency Inspection and Offline Builds

```bash
./mvnw quarkus:dependency-tree              # prod build classpath, including deployment deps
./mvnw quarkus:go-offline                   # every runtime, build, test, and dev dependency
./gradlew quarkusGoOffline
./gradlew build --offline
```

- `dependency-tree` parameters: `mode` (`prod` default, `test`, or `dev`), `outputFile`, `appendOutput`, `runtimeOnly`. `dependency-list` adds `flags` and `verbose`. Set them in the plugin `<configuration>` or on the command line when the goal exposes them. `./mvnw quarkus:help -Ddetail=true -Dgoal=<goal>` lists them.
- A plain `mvn dependency:tree` shows only runtime dependencies. Extension deployment dependencies are missing from it.

## Extension Registry

```bash
quarkus registry list
quarkus registry add --help                 # add and remove syntax
quarkus --refresh ext ls                    # refresh the local catalog cache
```

Registry YAML and environment variables are in [configuration.md](./configuration.md#quarkus-extension-registry-client).

## Plugin API

```bash
quarkus plugin list
quarkus plugin list --installable
quarkus plugin add <name-or-location>
quarkus plugin remove <name>
quarkus plugin sync
```

Plugin sources: local executables prefixed with `quarkus-`, runnable JARs, JBang aliases prefixed with `quarkus-`, and Maven coordinates of a runnable JAR, in `groupId:artifactId:classifier:type:version` form.

## Build Tool Equivalence

`-` means that the tool has no command of its own for the task.

| Intent | Quarkus CLI | Maven | Gradle |
|--------|-------------|-------|--------|
| Create app | `quarkus create app org.acme:my-app` | `mvn io.quarkus.platform:quarkus-maven-plugin:<v>:create -DplatformVersion=<v> -DprojectGroupId=org.acme -DprojectArtifactId=my-app` | `quarkus create app org.acme:my-app --gradle` |
| Create with extensions | `quarkus create app org.acme:my-app --extensions=rest` | `-Dextensions="rest"` on the create goal | `--extensions=rest --gradle` |
| List extensions | `quarkus ext ls` | `./mvnw quarkus:list-extensions` | `./gradlew listExtensions` |
| Add extension | `quarkus ext add rest` | `./mvnw quarkus:add-extension -Dextension=rest` | `./gradlew addExtension --extensions="rest"` |
| Remove extension | `quarkus ext rm rest` | `./mvnw quarkus:remove-extension -Dextension=rest` | `./gradlew removeExtension --extensions=rest` |
| Dev mode | `quarkus dev` | `./mvnw quarkus:dev` | `./gradlew --console=plain quarkusDev` |
| Debug dev mode from the first line | `quarkus dev --suspend` (Maven projects) | `./mvnw quarkus:dev -Dsuspend=y` | `./gradlew --console=plain quarkusDev -Dsuspend=y` |
| Remote dev | - | `./mvnw quarkus:remote-dev -Dquarkus.live-reload.url=<url>` | `./gradlew quarkusRemoteDev -Dquarkus.live-reload.url=<url>` |
| Continuous testing | `quarkus test` | `./mvnw quarkus:test` | `./gradlew quarkusTest` |
| Unit tests, one run | `quarkus test --once` | `./mvnw test` | `./gradlew test` |
| Integration tests | - | `./mvnw verify -DskipITs=false` | `./gradlew quarkusIntTest` |
| Native tests | - | `./mvnw verify -Dnative` | `./gradlew testNative` |
| Build | `quarkus build` | `./mvnw package` | `./gradlew build` |
| Clean build | `quarkus build --clean` | `./mvnw clean package` | `./gradlew clean build` |
| Native build | `quarkus build --native` | `./mvnw install -Dnative` | `./gradlew build -Dquarkus.native.enabled=true` |
| Native container build | `quarkus build --native -Dquarkus.native.container-build=true` | `./mvnw install -Dnative -Dquarkus.native.container-build=true` | `./gradlew build -Dquarkus.native.enabled=true -Dquarkus.native.container-build=true` |
| Image build | `quarkus image build docker` | `./mvnw quarkus:image-build` | `./gradlew imageBuild` |
| Image push | `quarkus image push --registry=...` | `./mvnw quarkus:image-push` | `./gradlew imagePush` |
| Deploy | `quarkus deploy kubernetes` | `./mvnw quarkus:deploy` | `./gradlew deploy` |
| Update | `quarkus update --stream=3.40` | `./mvnw quarkus:update -Dstream=3.40` | `./gradlew quarkusUpdate --stream=3.40` |
| Project info | `quarkus info` | `./mvnw quarkus:info` | `./gradlew quarkusInfo` |
| List platforms | - | `./mvnw quarkus:list-platforms` | `./gradlew listPlatforms` |
| Dependency tree | - | `./mvnw quarkus:dependency-tree` | - |
| Go offline | - | `./mvnw quarkus:go-offline` | `./gradlew quarkusGoOffline` |
| Effective config | - | - | `./gradlew quarkusShowEffectiveConfig` |

## Quarkus Agent MCP Server (experimental)

The Quarkus Agent MCP server is a standalone MCP server for AI coding agents, and the recommended way to connect them to Quarkus. It provides:

- Project scaffolding with chosen extensions, build tool (Maven or Gradle), and version. The app starts in dev mode after creation.
- Application lifecycle: start, stop, restart, log access, and automatic recovery after a crash.
- Dev MCP proxy: reaches the running app's Dev MCP tools, such as tests, extensions, configuration, and build-time data.
- Documentation search: semantic search over Quarkus docs, matched to the project's version. Extension docs from Quarkiverse and third-party extensions are included.
- Extension skills: extension-specific patterns, testing guidelines, and pitfalls.
- Version management: detects the current version, checks for newer releases, and previews migrations with `quarkus update --dry-run`.

Connecting directly to Dev MCP gives none of the lifecycle, documentation search, or skills. Installation is in [configuration.md](./configuration.md#quarkus-agent-mcp-setup).

## See Also

- [../dev-services/README.md](../dev-services/README.md) - Dev mode behavior, Dev UI, Dev MCP
- [../testing/README.md](../testing/README.md) - Writing and running tests
- [../packaging-jars/README.md](../packaging-jars/README.md) - Jar shapes and tree shaking
- [../native-image/README.md](../native-image/README.md) - Native builds
- [../packaging-containers/README.md](../packaging-containers/README.md) - Image builders and base images
- [../kubernetes/README.md](../kubernetes/README.md) - Manifests and deployment targets
