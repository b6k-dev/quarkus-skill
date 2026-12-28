# Command Mode Reference

Use this module when the application starts, runs a task from its arguments, and exits: CLI tools, one-shot jobs started from the command line, Picocli or Aesh command trees, and tests for them.

## Overview

A command mode application is a Quarkus application whose main work is done in one call.

- Implement `QuarkusApplication` and annotate the class with `@QuarkusMain`. Quarkus calls `run(String...)`, and the JVM exits with the returned int.
- Use Picocli (`quarkus-picocli`) for option parsing and subcommands. Quarkus creates the command objects through CDI.
- Use Aesh (`quarkus-aesh`) for the same kind of command tree, with an optional interactive console.
- Test the launched application with `@QuarkusMainTest` and `@Launch`.

## General guidelines

- Keep the `main` method (if any) to one line that calls `Quarkus.run`. Put the logic in the `QuarkusApplication` or in a command.
- Return the exit code from `run`. Do not call `System.exit`.
- Write only the program's result to stdout. Send logs to stderr when the output is piped.
- Leave Picocli commands without a scope annotation. A command with one needs `@Unremovable`, and an `@ApplicationScoped` command also needs its options on setters (see `gotchas.md`).

## Scope split

- Native executables and their build flags belong to `native-image`.
- Jobs that run inside a long-lived service on a timer belong to `scheduling`.
- Packaging the runnable JAR belongs to `packaging-jars`; container images to `packaging-containers`.
- Injection scopes, qualifiers, and producers belong to `dependency-injection`.
- Property sources, profiles, and `quarkus.args` precedence belong to `configuration`.
- Test profiles and general `@QuarkusTest` usage belong to `testing`.
- Deploying a command as a Kubernetes Job belongs to `kubernetes`.

## Quick Routing

1. Plain `QuarkusApplication`, `@QuarkusMain`, `Quarkus.run`, `Quarkus.waitForExit` -> `api.md`
2. Picocli commands, Aesh commands, `@QuarkusMainTest` APIs -> `api.md`
3. Properties for logs, banner, top command, Aesh mode -> `configuration.md`
4. Recipes: a CLI with subcommands, testing a command, clean stdout -> `patterns.md`
5. Exit codes, missing beans, null fields, ignored arguments -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Application main, Picocli and Aesh entry points, and test annotations
- [configuration.md](./configuration.md) - Command mode, Picocli, Aesh, and console properties
- [patterns.md](./patterns.md) - Task-shaped recipes for CLIs and their tests
- [gotchas.md](./gotchas.md) - Exit codes, missing beans, request context, and stdout pitfalls

## See Also

- [../dependency-injection/README.md](../dependency-injection/README.md) - Scopes, `@Unremovable`, and producers used by commands
- [../configuration/README.md](../configuration/README.md) - Property sources, profiles, and build-time vs runtime properties
- [../testing/README.md](../testing/README.md) - `@QuarkusTest`, test profiles, and mocks
- [../native-image/README.md](../native-image/README.md) - Building the command as a native executable
- [../packaging-jars/README.md](../packaging-jars/README.md) - Runnable JAR shapes for command applications
- [../scheduling/README.md](../scheduling/README.md) - Recurring jobs inside a running service
- [../observability-logging/README.md](../observability-logging/README.md) - Log destinations and formats
