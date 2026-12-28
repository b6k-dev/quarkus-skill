# Quarkus Tooling Usage Patterns

Use these patterns for repeatable command-line workflows. Command syntax is in [api.md](./api.md).

## Pattern: Daily Dev Loop

When to use:

- Active feature work on an existing service.

Commands:

```bash
quarkus dev
quarkus test --once
quarkus build
```

Maven: `./mvnw quarkus:dev`, `./mvnw test`, `./mvnw package`.
Gradle: `./gradlew --console=plain quarkusDev`, `./gradlew test`, `./gradlew build`.

## Pattern: Create a New Service with Explicit Coordinates

When to use:

- Bootstrap a new app and keep metadata explicit in terminal history.

Commands:

```bash
quarkus create app com.acme:orders-service:1.0.0-SNAPSHOT --extensions=rest,rest-jackson
quarkus create app com.acme:orders-service --gradle
```

Maven, non-interactive:

```bash
mvn io.quarkus.platform:quarkus-maven-plugin:<version>:create \
    -DplatformVersion=<version> \
    -DprojectGroupId=com.acme \
    -DprojectArtifactId=orders-service \
    -DprojectVersion=1.0.0-SNAPSHOT \
    -Dextensions="rest,rest-jackson" \
    -B
```

Set `platformVersion` or `stream` (CLI: `--stream`). Without them, the project gets the platform that the registry recommends, usually the newest one. The version of the plugin does not matter for that, so the project can get another major version than the plugin.

## Pattern: Discover Then Add Extensions

When to use:

- You know the capability area (for example JDBC or messaging) but not the exact extension IDs.

Commands:

```bash
quarkus ext list --concise -i -s jdbc
quarkus ext add jdbc-postgresql
```

Maven: `./mvnw quarkus:list-extensions` (set `installed` and `searchPattern` parameters to narrow it), then `./mvnw quarkus:add-extension -Dextension=jdbc-postgresql`.
Gradle: `./gradlew listExtensions`, then `./gradlew addExtension --extensions="jdbc-postgresql"`.

## Pattern: Build Container Images Without Editing Build Files

When to use:

- You need a quick image with minimal project churn. The CLI adds no container extension to the project.

Commands:

```bash
quarkus image build docker
quarkus image build jib
quarkus image push --registry=<registry> --registry-username=<username> --registry-password-stdin
```

Image builders and their options are in [../packaging-containers/README.md](../packaging-containers/README.md).

## Pattern: Switch Deployment Targets Quickly

When to use:

- The same application deploys to different local or cluster environments.

Commands:

```bash
quarkus deploy kind
quarkus deploy minikube
quarkus deploy kubernetes
```

Target prerequisites and manifests are in [../kubernetes/README.md](../kubernetes/README.md).

## Pattern: Team Automation with Plugins

When to use:

- The team wants reusable custom commands for scaffolding, validation, or operations.

Commands:

```bash
quarkus plugin list --installable
quarkus plugin add <name-or-location>
quarkus plugin sync
```

Use the project catalog for plugins that only one repository needs. Use the user catalog for personal tools. See [configuration.md](./configuration.md#plugin-catalog).

## Pattern: Upgrade a Project to a Newer Stream

When to use:

- The project is on an older platform release and you want the latest or a specific stream.
- The update command is experimental. Review every change.

Steps:

1. Create a working branch in version control.
2. Install the latest CLI and confirm with `quarkus -v`.
3. Preview, then apply:

```bash
quarkus update --dry-run
quarkus update                  # or: quarkus update --stream=3.40
```

4. Read the output. Perform the suggested tasks that it lists.
5. Inspect the diff. Check every change.
6. Read the migration guide for the target version. Apply the steps the update command did not cover.
7. Build, run the tests, and start the application. Do this before any production deployment.

Maven equivalent:

```bash
./mvnw io.quarkus.platform:quarkus-maven-plugin:<version>:update -N -Dstream=3.40
./mvnw quarkus:update -DrewriteDryRun=true     # preview the recipe
./mvnw quarkus:update -Drewrite=true           # apply the recipe
```

Gradle: `./gradlew quarkusUpdate --stream=3.40 --rewriteDryRun` previews the change, and `--rewrite` applies it. Run `./gradlew help --task quarkusUpdate` for all options.

When an expected change is missing, the recipe may not cover that item, or an extension in the project may not be compatible with the target version.

## Pattern: Check Platform Alignment

When to use:

- You edited a platform version or an extension version by hand.
- Two platform BOMs are imported, for example through a parent pom.

Commands:

```bash
quarkus info
./mvnw quarkus:info
```

- `info` lists the imported BOMs and the extensions in use. An explicit extension version shows as `[<version> -> managed]`.
- Remove the explicit extension version so the BOM manages it.
- Member BOMs from different platform releases fail the build by default. See [configuration.md](./configuration.md#high-value-properties).

## Pattern: Add a Company Registry

When to use:

- Your organization publishes its own platform or extensions in a Quarkus extension registry.

Put the file in the project as `.quarkus/config.yaml`, or in `~/.quarkus/config.yaml` for all projects:

```yaml
registries:
- registry.acme.org
- registry.quarkus.io
```

In CI, pass the list through the environment instead:

```bash
export QUARKUS_REGISTRIES=registry.acme.org,registry.quarkus.io
quarkus ext list --concise -i -s acme
```

Keep `registry.quarkus.io` in the list. A custom list without it disables the community registry. Details are in [configuration.md](./configuration.md#quarkus-extension-registry-client).

## Pattern: Prepare a CI Build

When to use:

- A pipeline needs repeatable, non-interactive builds, possibly without network access during the build.

Maven:

```bash
./mvnw quarkus:go-offline                       # run once while the network is available
./mvnw -B -o package                            # later builds, offline
```

Gradle:

```bash
./gradlew quarkusGoOffline
./gradlew --console=plain build --offline
```

- Use `-B` (Maven) and `--console=plain` (Gradle) so the logs stay plain.
- Pin the extensions and the platform version in the build file. Avoid wildcard adds.
- `-Dquarkus.analytics.disabled=true` on the build command turns analytics off for that project.

## Pattern: Debug a Dev-Mode Application

When to use:

- You need a debugger attached to the running application.

Commands:

```bash
quarkus dev --suspend                                  # Maven projects
./mvnw quarkus:dev -Dsuspend=y
./gradlew --console=plain quarkusDev -Dsuspend=y
```

Attach the debugger to `localhost:5005`. The JVM waits until the debugger attaches because `suspend` is set. To accept connections from another host or a container, add `--debug-host=0.0.0.0` (CLI) or `-DdebugHost=0.0.0.0` (Maven and Gradle).

## Pattern: Run Remote Dev Against a Cluster

When to use:

- The app must run in its target environment, such as a container on OpenShift, and local file changes should appear there.
- Do not use this in production. Remote dev is for development environments only.

Remote side. Build a mutable application. In `application.properties`:

```properties
quarkus.package.jar.type=mutable-jar
quarkus.live-reload.password=${LIVE_RELOAD_PASSWORD}
quarkus.live-reload.url=http://my.cluster.host.com:8080
```

- Set the password through the environment at build time. Do not commit a real value.
- The URL is needed only on the local side. You can pass it on the command line instead.
- Keep `quarkus.package.jar.type` in `application.properties`, because the local side needs it too. Otherwise it fails with `remote-dev can only be used with mutable applications`.
- Build with `quarkus build`, `./mvnw install`, or `./gradlew build`. The remote side needs no Maven or Gradle.
- Start the app with `QUARKUS_LAUNCH_DEVMODE=true`. Docker runs need `-e QUARKUS_LAUNCH_DEVMODE=true`. The log should show `Profile dev activated. Live Coding activated`.
- In the remote Dockerfile, add `RUN chmod o+rw -R /deployments` after the `COPY` commands. Do not add it to the production Dockerfile.

Local side:

```bash
./mvnw quarkus:remote-dev -Dquarkus.live-reload.url=http://my-remote-host:8080
./gradlew quarkusRemoteDev -Dquarkus.live-reload.url=http://my-remote-host:8080
```

To try this on one machine, start the remote side from a copy of `target/quarkus-app`, because the local side rebuilds `target`.

Without a URL, the command rebuilds the local app continuously. Use an external tool such as `rsync` or `odo` to sync the output. Use SSL for remote dev. The password is hashed on the wire, so it is not sent in clear text even without SSL.

Remote dev properties are listed in [configuration.md](./configuration.md#high-value-properties).

## Pattern: Let an AI Agent Drive the Project

When to use:

- An agent should create, run, and inspect a Quarkus application, and look up version-matched docs.

Steps:

1. Install the Quarkus Agent MCP server with JBang. See [configuration.md](./configuration.md#quarkus-agent-mcp-setup).
2. Ask the agent to scaffold the project with the extensions you need. The server starts the app in dev mode.
3. Let the agent read extension skills and search the docs before it writes code.
4. Use the Dev MCP proxy for test runs and configuration checks in the running app.

The server is experimental. Check the agent's changes like any other change.

## See Also

- [../dev-services/README.md](../dev-services/README.md) - Dev mode, Dev UI, Dev MCP
- [../testing/README.md](../testing/README.md) - Test profiles and integration tests
- [../packaging-containers/README.md](../packaging-containers/README.md) - Image builders
- [../kubernetes/README.md](../kubernetes/README.md) - Deploy targets
