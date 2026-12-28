# Quarkus Command Mode Patterns

Use this file for task-shaped recipes: building a command tree, reading its arguments, and testing it. APIs are defined in `api.md`.

## Pattern: CLI with subcommands and an injected service

When to use:

- A tool has several subcommands that call services.

Steps:

1. Create one empty top command and one class per subcommand, as in [api.md](./api.md#picocli). List every subcommand class in the `subcommands` attribute of the top command.
2. Inject services through the constructor. Do not put a scope annotation on the command classes.
3. Return the exit code from `call()`. Let unexpected exceptions propagate.
4. Test each subcommand with `@QuarkusMainTest`, see [api.md](./api.md#testing-quarkusmaintest).

## Pattern: Own exit codes and short error messages

When to use:

- A script that calls the tool must tell failures apart, or users must not see stack traces.

Example:

```java
import io.quarkus.picocli.runtime.PicocliCommandLineFactory;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Produces;
import picocli.CommandLine;

@ApplicationScoped
public class CommandLineConfiguration {

    @Produces
    CommandLine commandLine(PicocliCommandLineFactory factory) {
        return factory.create()
                .setExecutionExceptionHandler((e, commandLine, parseResult) -> {
                    commandLine.getErr().println("Error: " + e.getMessage());
                    return e instanceof CustomerNotFoundException ? 3 : 1;
                });
    }
}
```

The handler receives every exception that a command throws. Usage errors that Picocli finds itself, such as an unknown option, do not reach it and still exit with `2`.

## Pattern: `@ApplicationScoped` command

When to use:

- Other beans need the same command instance, for example to read its options.

Example:

```java
import java.util.concurrent.Callable;

import jakarta.enterprise.context.ApplicationScoped;

import io.quarkus.arc.Unremovable;
import picocli.CommandLine;

@Unremovable
@CommandLine.Command(name = "scan")
@ApplicationScoped
public class Scan implements Callable<Integer> {

    private String target;

    @CommandLine.Option(names = "--target", required = true)
    public void setTarget(String target) {
        this.target = target;
    }

    @Override
    public Integer call() {
        System.out.println("Scanning " + target);
        return 0;
    }
}
```

Steps:

1. Put the option on a setter. An option field stays `null`, because Picocli sets it on the client proxy.
2. Keep `@Unremovable` on the class. Without it, ArC removes the bean, and Picocli creates a plain object without injection.

## Pattern: Test a command with a mocked service

When to use:

- A `@QuarkusMainTest` must not call a real remote or database dependency.

Example:

```java
import static org.junit.jupiter.api.Assertions.assertTrue;

import java.util.Set;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Alternative;

import org.junit.jupiter.api.Test;

import io.quarkus.test.junit.QuarkusTestProfile;
import io.quarkus.test.junit.TestProfile;
import io.quarkus.test.junit.main.Launch;
import io.quarkus.test.junit.main.LaunchResult;
import io.quarkus.test.junit.main.QuarkusMainTest;

@QuarkusMainTest
@TestProfile(GreetTest.MockProfile.class)
class GreetTest {

    @Test
    @Launch({ "greet", "-n", "Ana" })
    void greetsThroughMock(LaunchResult result) {
        assertTrue(result.getOutput().contains("mocked Ana"));
    }

    public static class MockProfile implements QuarkusTestProfile {

        @Override
        public Set<Class<?>> getEnabledAlternatives() {
            return Set.of(MockedGreetingService.class);
        }
    }

    @Alternative
    @ApplicationScoped
    public static class MockedGreetingService extends GreetingService {

        @Override
        public String greet(String name) {
            return "mocked " + name;
        }
    }
}
```

Steps:

1. Make the mock a subclass of the real bean with the same scope.
2. Mark it `@Alternative` without `@Priority`, and list it in `getEnabledAlternatives()`.
3. Launch the command with `@Launch`. The command receives the mock through its normal injection point.

## Pattern: Clean stdout for a pipeline

When to use:

- The command's stdout is parsed by another program.

Steps:

1. Set `quarkus.banner.enabled=false` and `quarkus.log.console.stderr=true` (see `configuration.md`).
2. Print only the result with `System.out`. Send diagnostics to `System.err`.

## See Also

- [api.md](./api.md) - Entry points and test annotations used here
- [gotchas.md](./gotchas.md) - Why the steps above are needed
