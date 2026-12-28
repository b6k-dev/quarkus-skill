# Quarkus Command Mode API Reference

Use this file for the runtime API of command mode applications: the application main, Java main entry points, Picocli and Aesh entry points, and the `@QuarkusMainTest` APIs.

## Dependencies

No extension is needed for a plain `QuarkusApplication`. Add the extension that matches the command framework:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-picocli</artifactId>
</dependency>
```

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-aesh</artifactId>
</dependency>
```

Tests need `quarkus-junit` in test scope:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-junit</artifactId>
    <scope>test</scope>
</dependency>
```

## Application main

Implement `QuarkusApplication` on a class annotated with `@QuarkusMain`. Quarkus starts, calls `run`, then shuts down and exits the JVM with the returned value.

```java
import io.quarkus.runtime.QuarkusApplication;
import io.quarkus.runtime.annotations.QuarkusMain;

@QuarkusMain
public class HelloMain implements QuarkusApplication {

    @Override
    public int run(String... args) {
        System.out.println("Hello " + args[0]);
        return 0;
    }
}
```

- `@QuarkusMain` has an optional `name`. Names must be unique across the application.
- With several named `@QuarkusMain` classes and no unnamed one, set `quarkus.package.main-class` at build time to the name or fully qualified class name of one of them. Without it the packaged JAR does not exit (see `gotchas.md`).
- The main class is a `@Singleton` bean. Request-scoped beans need `@ActivateRequestContext` on `run` (see below).
- A class that implements `QuarkusApplication` and also has a `static void main` is launched through that `main`.

### Java main

```java
import io.quarkus.runtime.Quarkus;
import io.quarkus.runtime.annotations.QuarkusMain;

@QuarkusMain
public class JavaMain {

    public static void main(String... args) {
        Quarkus.run(HelloMain.class, args);
    }
}
```

Keep the Java main to this call. In dev mode it runs in a different class loader than the application main.

### Request context

A command has no HTTP request, so request scope is not active by default. Put `@ActivateRequestContext` on `run` to use request-scoped beans there:

```java
import jakarta.enterprise.context.control.ActivateRequestContext;
import jakarta.inject.Inject;

import io.quarkus.runtime.QuarkusApplication;
import io.quarkus.runtime.annotations.QuarkusMain;

@QuarkusMain
public class ReportMain implements QuarkusApplication {

    @Inject
    RequestScopedReport report;

    @Override
    @ActivateRequestContext
    public int run(String... args) {
        System.out.println(report.render());
        return 0;
    }
}
```

### Staying alive and exiting early

- Returning from `run` ends the application.
- To start background work and keep running, call `Quarkus.waitForExit()` on the main thread at the end of `run`.
- From another thread, call `Quarkus.asyncExit(int)` to unblock `waitForExit()`, begin shutdown, and set the exit code. With `Quarkus.asyncExit(5)`, the JVM exits with 5 even when `run` returns 0. `Quarkus.asyncExit()` also unblocks `waitForExit()`.

## Picocli

The `quarkus-picocli` extension creates a `CommandLine` and runs it with the application arguments. Picocli creates the command objects through the `CommandLine.IFactory` bean, which looks up CDI beans. A subcommand that ArC removes is created by reflection (see `gotchas.md`).

```java
import io.quarkus.picocli.runtime.annotations.TopCommand;
import picocli.CommandLine;

@TopCommand
@CommandLine.Command(name = "app", mixinStandardHelpOptions = true, subcommands = { Greet.class })
public class App {
}
```

```java
import java.util.concurrent.Callable;

import picocli.CommandLine;

@CommandLine.Command(name = "greet", description = "Greets a person")
public class Greet implements Callable<Integer> {

    @CommandLine.Option(names = { "-n", "--name" }, defaultValue = "World")
    String name;

    private final GreetingService service;

    public Greet(GreetingService service) {
        this.service = service;
    }

    @Override
    public Integer call() {
        System.out.println(service.greet(name));
        return 0;
    }
}
```

- `App` has no code of its own, so a call without a subcommand prints the usage and exits with `2`.
- The top command is the only class annotated with `@TopCommand`, or the one selected by `quarkus.picocli.top-command`. A single `@Command` class without `@TopCommand` is used as the entry point. Its name is then not an argument: call `java -jar app.jar -n Ana`, not `java -jar app.jar greet -n Ana`.
- Constructor injection works without `@Inject` on the only constructor. A subcommand with a scope annotation needs `@Unremovable` for its constructor arguments and `@Inject` fields to be set (see `gotchas.md`).
- The value that `call()` returns is the exit code. A command that implements `Runnable` exits with `0`. Picocli exits with `2` for invalid input and with `1` when the command throws. For other codes, see [patterns.md](./patterns.md#pattern-own-exit-codes-and-short-error-messages).
- To react to the parsed arguments before the command runs, inject `CommandLine.ParseResult` or observe it with `@Observes CommandLine.ParseResult`. This works only when the extension provides the `QuarkusApplication`. With your own `@QuarkusMain`, no event is fired, and injecting `ParseResult` fails at runtime.
- To use your own entry point with Picocli, inject `CommandLine.IFactory` into a `@QuarkusMain` and call `new CommandLine(this, factory).execute(args)`.

## Aesh

Choose Aesh over Picocli when the same command tree should also run as an interactive shell (`quarkus.aesh.mode=console`). Use Picocli for a one-shot CLI.

`quarkus-aesh` runs `@org.aesh.command.CommandDefinition` classes. Runtime mode executes one command and exits.

```java
import jakarta.inject.Inject;

import org.aesh.command.Command;
import org.aesh.command.CommandDefinition;
import org.aesh.command.CommandResult;
import org.aesh.command.invocation.CommandInvocation;
import org.aesh.command.option.Option;

@CommandDefinition(name = "hello", description = "Greet someone")
public class HelloCommand implements Command<CommandInvocation> {

    @Option(shortName = 'n', name = "name", defaultValue = "World")
    private String name;

    @Inject
    GreetingService greetingService;

    @Override
    public CommandResult execute(CommandInvocation invocation) {
        invocation.println(greetingService.greet(name));
        return CommandResult.SUCCESS;
    }
}
```

- The single `@CommandDefinition` class is the entry point. Pass only options and arguments, for example `java -jar app.jar --name=Alice` or `-n Bob`. The command name `hello` in front of them is rejected. Command classes are `@Dependent` beans. Do not use proxied scopes on them, because Aesh sets fields through reflection.

## Testing: `@QuarkusMainTest`

A test for the Picocli application above:

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertTrue;

import org.junit.jupiter.api.Test;

import io.quarkus.test.junit.main.Launch;
import io.quarkus.test.junit.main.LaunchResult;
import io.quarkus.test.junit.main.QuarkusMainLauncher;
import io.quarkus.test.junit.main.QuarkusMainTest;

@QuarkusMainTest
class AppTest {

    @Test
    @Launch({ "greet", "-n", "Alice" })
    void greets(LaunchResult result) {
        assertTrue(result.getOutput().contains("Hello Alice"));
    }

    @Test
    @Launch(value = { "greet", "--bogus" }, exitCode = 2)
    void rejectsUnknownOption(LaunchResult result) {
        assertTrue(result.getErrorOutput().contains("Unknown option: '--bogus'"));
    }

    @Test
    void runsTwice(QuarkusMainLauncher launcher) {
        LaunchResult first = launcher.launch("greet", "-n", "Bob");
        LaunchResult second = launcher.launch("greet", "-n", "Eve");

        assertEquals(0, first.exitCode());
        assertEquals(0, second.exitCode());
    }
}
```

- `@Launch` runs the application before the test method with the given arguments. Its `exitCode` defaults to `0`. A different exit code fails the test with a `ParameterResolutionException` that names the output.
- `LaunchResult` gives `exitCode()`, `getOutput()`, `getErrorOutput()`, and the line lists `getOutputStream()` and `getErrorStream()`. The output contains log lines too, even with `quarkus.log.console.stderr=true`, so assert with `contains`, not with `equals`.
- `QuarkusMainLauncher.launch(String...)` runs the application again in the same test. Use it when one test needs several runs.
- CDI beans are not injected into the test class. A `@Inject` field stays `null`. Replace beans with a test profile (see `patterns.md`). To check database rows or sent mails, test the service behind the command in a `@QuarkusTest`.
- `@QuarkusMainIntegrationTest` runs the packaged JAR or native executable with the same `@Launch` API. Put it on a subclass of a `@QuarkusMainTest` class to reuse the test methods. Name the class `*IT` and configure `maven-failsafe-plugin` with the `integration-test` and `verify` goals (see [testing](../testing/patterns.md#pattern-run-the-same-tests-against-the-packaged-application)), so that `./mvnw verify` runs it.

## See Also

- [configuration.md](./configuration.md) - Properties for the command entry point, logs, and banner
- [patterns.md](./patterns.md) - Recipes that combine these APIs
- [gotchas.md](./gotchas.md) - Exit codes, null fields, and missing beans
- [../dependency-injection/api.md](../dependency-injection/api.md) - Scopes and `@Unremovable`
