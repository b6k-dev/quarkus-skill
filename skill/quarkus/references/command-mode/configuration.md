# Quarkus Command Mode Configuration Reference

Use this file for properties that change how a command mode application starts, prints, and selects its command tree.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.args` | - | Passing arguments in dev mode (`quarkus:dev`). `java -jar` ignores it (see `gotchas.md`) (runtime) |
| `quarkus.package.main-class` | - | Selecting one of several `@QuarkusMain` classes, by name or fully qualified class name (build time) |
| `quarkus.picocli.top-command` | - | Selecting one of several `@TopCommand` classes, by bean name or class name (runtime) |
| `quarkus.http.host-enabled` | `true` | The command has an HTTP extension such as `quarkus-rest` but must not open a port. Without such an extension, the key only logs a warning (runtime) |
| `quarkus.banner.enabled` | `true` | The startup banner would pollute stdout |
| `quarkus.log.console.stderr` | `false` | Log lines would pollute stdout, for example when the output is piped |
| `quarkus.log.console.enabled` | `true` | Logs are not wanted at all |
| `quarkus.aesh.top-command` | - | Selecting the class that starts the Aesh command tree in runtime mode, by fully qualified class name (runtime) |
| `quarkus.aesh.mode` | `auto` | Forcing `runtime` (single command) or `console` (interactive shell) (build time) |

## Clean stdout for a CLI

Use these together when the command's output is consumed by another program:

```properties
quarkus.banner.enabled=false
quarkus.log.console.stderr=true
```

## Picocli entry point

```properties
quarkus.picocli.top-command=org.acme.cli.App
```

Names the class annotated with `@picocli.CommandLine.Command` that starts the tree, by bean name or class name.

## Aesh runtime versus console

```properties
quarkus.aesh.mode=runtime
```

`runtime` runs one command and exits. `console` starts an interactive prompt. Leave `auto` when the application has one command or a command group.

## Launching with arguments in dev mode

```shell
quarkus dev -Dquarkus.args='greet -n Ana'
```

```shell
./mvnw quarkus:dev -Dquarkus.args='greet -n Ana'
```

`quarkus dev '--help'` prints the help of the Quarkus CLI, not of the application. Pass application arguments through `-Dquarkus.args`.

## See Also

- [api.md](./api.md) - Entry points that these properties select
- [../configuration/configuration.md](../configuration/configuration.md) - Property sources, profiles, and build vs runtime rules
