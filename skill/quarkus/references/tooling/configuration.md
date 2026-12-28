# Quarkus Tooling Configuration Reference

Use this file for CLI installation and shell setup, the extension registry client, build analytics, Maven and Gradle build settings, and Quarkus Agent MCP setup.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.bootstrap.misaligned-platform-imports` | `error` | Member BOMs from different platform releases are imported. `error` fails the build. `warn` logs a warning within one platform stream. Across two streams, `warn` fails too. `ignore` skips the check (build time) |
| `quarkus.analytics.disabled` | - | Turn off build analytics for one project: `-Dquarkus.analytics.disabled=true` on the build command (build time) |
| `quarkus.analytics.timeout` | `3000` | Milliseconds to wait for the analytics service (build time) |
| `quarkus.live-reload.url` | - | Local side of remote dev: URL of the running remote app (build time) |
| `quarkus.live-reload.password` | - | Shared secret between the local and remote sides of remote dev (build time) |

## Installation Matrix

Install a JDK before the CLI, except with JBang, which installs one when needed.

| Method | Platforms | Install | Update |
|--------|-----------|---------|--------|
| SDKMAN! | Linux, macOS | `sdk install quarkus` | `sdk upgrade quarkus` |
| Homebrew | Linux, macOS | `brew install quarkusio/tap/quarkus` | `brew update && brew upgrade quarkus` |
| Chocolatey | Windows | `choco install quarkus` | `choco upgrade quarkus` |
| Scoop | Windows | `scoop install quarkus-cli` | `scoop update quarkus-cli` |
| JBang | Linux, macOS, Windows | `jbang app install --fresh --force quarkus@quarkusio` | same command |

Use a JBang release that supports `app install`. An older JBang reports that `app` is not readable. The first install also trusts the CLI repository:

```bash
curl -Ls https://sh.jbang.dev | bash -s - trust add https://repo1.maven.org/maven2/io/quarkus/quarkus-cli/
curl -Ls https://sh.jbang.dev | bash -s - app install --fresh --force quarkus@quarkusio
```

## Shell Configuration

```bash
source <(quarkus completion)                # completion for this session; add to the profile to keep it
alias q=quarkus
complete -F _complete_quarkus q             # completion for the alias
```

## Plugin Catalog

- User scope: `~/.quarkus/cli/plugins/quarkus-cli-catalog.json`
- Project scope: `<project>/.quarkus/cli/plugins/quarkus-cli-catalog.json`

The project catalog overrides the user catalog for that project. Use `--user` to act on the user scope explicitly.

## Quarkus Extension Registry Client

The default registry is `registry.quarkus.io`. Add a registry only for a custom catalog, a different update policy, or an offering filter.

### Config file location

The tools search in this order and use the first file found:

| Order | Location | Use |
|-------|----------|-----|
| 1 | File named by the `quarkus.tools.config` system property | Explicit file |
| 2 | `.quarkus/config.yaml` in the current directory | Project |
| 3 | `~/.quarkus/config.yaml` | User |
| 4 | none | Default `registry.quarkus.io` |

### Registry list

```yaml
registries:
- registry.acme.org
- registry.quarkus.io
```

- Registries are searched top to bottom. Extensions found first are preferred.
- A custom list replaces the default. If `registry.quarkus.io` is not in the list, it is disabled.
- `enabled: false` disables one entry: `- registry.quarkus.io:` followed by `enabled: false`.
- `offering: acme-cloud` restricts the registry to one offering. Only one offering per registry.
- `update-policy` sets how often catalogs are checked for updates: `always`, `daily` (default), `interval:<minutes>`, or `never`.
- `maven.repository.url` overrides a registry URL while keeping its ID. `debug: true` logs artifact transfers.
- The registry is a Maven snapshot repository, cached locally. Mirrors in `settings.xml` apply to it, so add it to the mirror group.

```yaml
registries:
- registry.acme.org:
    offering: acme-cloud
    update-policy: "always"
- registry.quarkus.io
```

### Environment variables

`QUARKUS_REGISTRIES` takes a comma-separated list of registry IDs. Per-registry options use `QUARKUS_REGISTRY_<ID>_` with the ID uppercased and `.` replaced by `_`:

```bash
QUARKUS_REGISTRIES=registry.acme.org,registry.quarkus.io
QUARKUS_REGISTRY_REGISTRY_ACME_ORG_REPO_URL=https://internal.registry.acme.org/maven
QUARKUS_REGISTRY_REGISTRY_ACME_ORG_UPDATE_POLICY=always
QUARKUS_REGISTRY_REGISTRY_ACME_ORG_OFFERING=acme-magic
QUARKUS_REGISTRY_REGISTRY_ACME_ORG_RECOMMEND_STREAMS_FROM_IO_QUARKUS_PLATFORM=3.27
```

`RECOMMEND_STREAMS_FROM_<PLATFORM_KEY>` sets the oldest acceptable stream per platform. Older streams are ignored.

## Build Analytics

Analytics collect anonymous data at build time only. They are off until you opt in. The first dev-mode run asks, and the console waits a few seconds for an answer.

To disable analytics for one project, use the property in the table above. To disable them for every project, create `~/.redhat/io.quarkus.analytics.localconfig` with `{"disabled":true}`.

## Maven

### Project setup

Generated projects use the `quarkus` packaging, the platform BOM, and the Quarkus Maven plugin with extensions enabled. The BOM import is in [api.md](./api.md#platform-bom).

```xml
<packaging>quarkus</packaging>
<properties>
  <quarkus.platform.group-id>io.quarkus.platform</quarkus.platform.group-id>
  <!-- platform release the project targets -->
  <quarkus.platform.version>...</quarkus.platform.version>
</properties>
<build>
  <plugins>
    <plugin>
      <groupId>${quarkus.platform.group-id}</groupId>
      <artifactId>quarkus-maven-plugin</artifactId>
      <version>${quarkus.platform.version}</version>
      <extensions>true</extensions>
    </plugin>
  </plugins>
</build>
```

- The `quarkus` packaging runs the plugin goals `generate-code`, `generate-code-tests`, and `build` on its own. An application module with `jar` packaging must list these goals in an `<execution>` of the plugin.
- Use `quarkus` packaging only in the application module. Library modules keep `jar`.
- `<extensions>true</extensions>` registers the Quarkus lifecycle participant that closes the Quarkus classloaders. A build that fails between `generate-code` and `build` can still leave the augmentation classloader open, which locks JARs on Windows.
- Index library modules of a multi-module project with `jandex-maven-plugin` (`goal: jandex`), so their CDI beans are found. See [../dependency-injection/README.md](../dependency-injection/README.md).

### Test plugins

Quarkus resolves dependencies again during the test phase. If tests resolve differently from the build, pass the Maven settings to the test JVM. Add these `systemPropertyVariables` to the surefire and failsafe plugins as needed:

```xml
<systemPropertyVariables>
  <maven.home>${maven.home}</maven.home>
  <maven.repo.local>${settings.localRepository}</maven.repo.local>
  <maven.settings>${session.request.userSettingsFile.path}</maven.settings>
  <maven.top-level-basedir>${session.topLevelProject.basedir.absolutePath}</maven.top-level-basedir>
</systemPropertyVariables>
```

- Set the system property `quarkus.bootstrap.effective-model-builder=true` only for projects whose modules are declared in a profile. It reads effective POMs, which is slower.

## Gradle

### Build configuration sources

Quarkus build tasks use the `prod` profile. Sources, highest priority first:

1. System properties (`./gradlew -Dquarkus.package.jar.type=fast-jar ...`)
2. Environment variables (`QUARKUS_PACKAGE_JAR_TYPE=fast-jar ./gradlew ...`)
3. Gradle project properties (`./gradlew -Pquarkus.package.jar.type=fast-jar ...`)
4. `application.properties`, `application.yaml`, `application.yml`, and the `-prod` variants

Show the result with `./gradlew quarkusShowEffectiveConfig`. Add `--save-config-properties` to also write `build/<final-name>.quarkus-build.properties`.

### Task inputs

- Only `quarkus.*` system properties and `QUARKUS_*` environment variables, also from a `.env` file in the project directory, are task inputs.
- System properties with other names, such as `-Dfoo.message=...`, do not reach the Gradle build. Use an environment variable instead.
- Any change in the `application.*` files triggers a rebuild.
- If `application.properties` refers to another environment variable, such as `${FOO_MESSAGE:Hello}`, declare the variable. Otherwise Gradle misses its changes:

```groovy
plugins {
    id 'java'
    id 'io.quarkus'
}

quarkus {
    cachingRelevantProperties.add("FOO_MESSAGE")
}
```

Put the block directly below `plugins`. It has no effect below the `compileJava { }` block (Groovy) or the `tasks.withType<JavaCompile> { }` block (Kotlin) of a generated build file. Use the exact name, because a regular expression does not match environment variables.

## Quarkus Agent MCP Setup

The Agent MCP server needs JBang. Check with `jbang version`.

```bash
claude mcp add quarkus-agent -- jbang quarkus-agent-mcp@quarkusio
```

Most agents use stdio transport. For other agents, copy the snippet from the Dev UI settings, Dev MCP tab.

Extension skills can be customized in two places. Customizations append to the shipped skill by default. Override mode replaces it.

- Global: `~/.quarkus/skills/`, applies to all projects.
- Project: `.quarkus/skills/`, applies to the current project only.

## See Also

- [../dev-services/README.md](../dev-services/README.md) - Dev mode, Dev Services, Dev UI, Dev MCP
- [../packaging-containers/README.md](../packaging-containers/README.md) - Image builders and push targets
- [../dependency-injection/README.md](../dependency-injection/README.md) - Bean discovery and Jandex indexes
