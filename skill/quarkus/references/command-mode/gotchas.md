# Quarkus Command Mode Gotchas

Symptoms and fixes for command mode applications.

## Exit codes and output

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Process exits with `1` after an exception from `run` or `call()` | An uncaught exception ends the application with exit code `1` | Catch expected failures and return a specific code |
| Packaged JAR does not exit and prints no result; `@QuarkusMainTest` runs hang | Several named `@QuarkusMain` classes and no `quarkus.package.main-class`: the build succeeds and the generated main keeps the application running | Set `quarkus.package.main-class` to the name or class of the one that must run |
| `@QuarkusMainTest` fails with `ParameterResolutionException ... Exit code did not match` | `@Launch` expects `0` by default and the command returned another code | Set `@Launch(exitCode = ...)` to the value the command returns |
| Picocli exits `2` and prints `Unknown option` | Argument not declared as an option or subcommand | Check the option name and the subcommand list of the top command |
| Picocli exits `1` instead of `2` for invalid input | A custom `setExitCodeExceptionMapper` also maps the usage errors | Return `2` for `CommandLine.ParameterException`, or set only an execution exception handler (see `patterns.md`) |
| Wrong arguments or `--help` end with `1` and `Failed to start application` | The application starts before Picocli reads the arguments, for example with Flyway `migrate-at-start=true` while the database is down | Leave `migrate-at-start` off, inject `Flyway`, and call `migrate()` in the commands that need the database |
| A failed command prints a stack trace to the user | Picocli prints the exception by default | Set an execution exception handler that prints a short message (see `patterns.md`) |
| `-Dquarkus.args=...` has no effect on `java -jar` | The runtime uses only the command-line arguments of the JAR | Pass the arguments after the JAR name: `java -jar app.jar greet -n Ana` |
| Stdout contains the banner and `INFO` lines | Startup banner and console logs go to stdout | Set `quarkus.banner.enabled=false` and `quarkus.log.console.stderr=true` |

## Ports

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| The command logs `Listening on` and an HTTP port is open | An HTTP extension such as `quarkus-rest` starts the server before `run` | Set `quarkus.http.host-enabled=false` for a command that serves no HTTP |

## Beans and injection

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Log shows `CDI: programmatic lookup problem detected ... marked as unused and removed` and then `Cannot instantiate ...: the class has no constructor` | A subcommand with a scope annotation such as `@Dependent` is listed only in the `subcommands` attribute, so ArC removes its bean. Picocli then creates it by reflection, which fails for a constructor with arguments | Add `@Unremovable` to the subcommand class |
| Injected field is `null` in a subcommand with a scope annotation | The same removal: Picocli creates the object by reflection, so `@Inject` fields are not processed | Add `@Unremovable` to the subcommand class |
| Option field is `null` on an `@ApplicationScoped` command | Picocli sets the field on the client proxy, not on the bean behind it | Put the option on a setter, see [patterns.md](./patterns.md#pattern-applicationscoped-command) |
| `@Inject` field in a `@QuarkusMainTest` class is `null` | CDI injection is not performed in the test class | Assert through the launched output, or swap beans with a test profile |
| `ContextNotActiveException` when a command calls a request-scoped bean | `run` has no active request context | Add `@ActivateRequestContext` to `run` of the `@QuarkusMain` class |

## Testing

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| The launched command uses the real bean although `@InjectMock` is on a field | `@InjectMock` is not supported in `@QuarkusMainTest` and has no effect | Use a test profile with an `@Alternative` subclass (see `patterns.md`) |
| `QuarkusMock.installMockForType` throws `IllegalStateException: Unable to locate CDIProvider` | `QuarkusMock` is not supported in `@QuarkusMainTest` | Use a test profile with an `@Alternative` subclass (see `patterns.md`) |

## See Also

- [api.md](./api.md) - Exit code rules and the test API
- [configuration.md](./configuration.md) - Output properties
- [../dependency-injection/gotchas.md](../dependency-injection/gotchas.md) - Scope and removal rules behind the bean rows
