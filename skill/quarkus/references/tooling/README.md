# Tooling Reference

Use this module when you or the user need to work with Quarkus from the command line or the build tools: create a project, manage extensions, run dev mode, test, build, upgrade, and configure platform and extension registries.

## Overview

There are three ways to drive a Quarkus project:
- Quarkus CLI (`quarkus`)
- Maven (`./mvnw` with the `quarkus-maven-plugin` goals)
- Gradle (`./gradlew` with the `io.quarkus` plugin tasks)

The CLI delegates to the project's build tool, so one command style works for Maven and Gradle projects. Maven and Gradle are equal citizens: each task has a command in both, and the equivalence table in [api.md](./api.md) shows them side by side.

An AI agent can drive the same tasks through the Quarkus Agent MCP server (experimental). See [api.md](./api.md#quarkus-agent-mcp-server-experimental).

## General guidelines

- Use the Quarkus CLI for local work when it is installed.
- `quarkus dev` and `quarkus test` keep running and wait for input. In scripts and agents, use `quarkus test --once` for tests and start dev mode in the background.
- Use `./mvnw` or `./gradlew` in CI, in automation scripts, and wherever zero extra-tool assumptions matter.
- For new projects, default to Maven unless the user asks for Gradle.
- For new projects, use the platform version the registry recommends (the default of `quarkus create`) unless the user names a version or stream.
- Pin the Java version when the team needs one. The Maven `create` goal uses the JDK that runs Maven by default.
- For production, choose the current LTS stream listed on quarkus.io/releases, and select it with `--stream` (CLI `-S`, Maven `-Dstream`).
- Prefer explicit coordinates in team scripts instead of defaults.
- For reproducible automation, avoid wildcard extension adds (`smallrye-*`) unless intentionally broad.

## Quick Routing

1. Check CLI availability: `quarkus --version`.
2. If available, run CLI commands.
3. If unavailable, detect the build tool:
   - Maven: `pom.xml` or `mvnw`
   - Gradle: `build.gradle`, `build.gradle.kts`, or `gradlew`
4. Prefer local wrappers over global tools.

## Essential Commands

| Task | Quarkus CLI | Maven | Gradle |
|------|-------------|-------|--------|
| Create app | `quarkus create app org.acme:my-app` | `mvn io.quarkus.platform:quarkus-maven-plugin:<version>:create -DplatformVersion=<version> -DprojectGroupId=org.acme -DprojectArtifactId=my-app` | `quarkus create app org.acme:my-app --gradle` |
| Run dev mode | `quarkus dev` | `./mvnw quarkus:dev` | `./gradlew --console=plain quarkusDev` |
| Run tests once | `quarkus test --once` | `./mvnw test` | `./gradlew test` |
| Build package | `quarkus build` | `./mvnw package` | `./gradlew build` |
| Add extension | `quarkus ext add rest` | `./mvnw quarkus:add-extension -Dextension=rest` | `./gradlew addExtension --extensions="rest"` |
| Build native | `quarkus build --native` | `./mvnw install -Dnative` | `./gradlew build -Dquarkus.native.enabled=true` |
| Build image | `quarkus image build docker` | `./mvnw quarkus:image-build` | `./gradlew imageBuild` |
| Deploy | `quarkus deploy kubernetes` | `./mvnw quarkus:deploy` | `./gradlew deploy` |
| Update | `quarkus update` | `./mvnw quarkus:update` | `./gradlew quarkusUpdate` |

## In This Reference

- [api.md](./api.md) - CLI, Maven, and Gradle commands side by side; Quarkus Agent MCP server
- [configuration.md](./configuration.md) - CLI installation, registry client, analytics, Maven and Gradle settings
- [patterns.md](./patterns.md) - Upgrades, registries, offline builds, debugging, remote dev
- [gotchas.md](./gotchas.md) - Symptoms in CLI, Maven, Gradle, updates, and registries

## See Also

- [../dev-services/README.md](../dev-services/README.md) - Dev mode behavior, Dev UI, Dev MCP
- [../testing/README.md](../testing/README.md) - `@QuarkusTest`, test profiles, integration tests
- [../packaging-jars/README.md](../packaging-jars/README.md) - JAR shapes, uber-jar, tree shaking
- [../packaging-containers/README.md](../packaging-containers/README.md) - Container image builders and pushes
- [../native-image/README.md](../native-image/README.md) - Native executables and builder images
- [../kubernetes/README.md](../kubernetes/README.md) - Deploy targets and manifests
- [../dependency-injection/README.md](../dependency-injection/README.md) - Bean discovery in multi-module projects
