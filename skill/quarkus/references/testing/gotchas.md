# Quarkus Testing Gotchas

Common testing pitfalls, symptoms, and fixes.

## Restarts and run order

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| The log shows Quarkus starting again between test classes that look identical | Each distinct `@TestProfile` class is its own group, even when two classes set the same overrides | Share one profile class (see `patterns.md`, "Keep the suite on one application instance") |
| Every class with a restricted resource restarts the application | `restrictToAnnotatedClass = true` or `RESTRICTED_TO_CLASS` forces a restart when the run enters or leaves the class | Use a global resource, or `MATCHING_RESOURCES` scope when the resource is shared |
| A resource starts for tests that have nothing to do with it | `@QuarkusTestResource` is global by default, even when declared on one class or profile | Add `restrictToAnnotatedClass = true` (causes restarts) or accept the shared resource |
| `@Nested` class cannot use its own profile or resource | Nested tests cannot have a different profile or resources than their parent class | Move the case to a top-level class |
| Test classes run in an unexpected order | Ordering is by group, then by class name. Plain `@QuarkusTest` classes first, then main, integration, other JUnit tests, component tests | Rename or move classes to change the order, or set `quarkus.test.class-orderer` |
| `SRCFG00017: Configuration already registered for the given class loader`, `Already a codec registered with name ...`, or a test run that hangs | JUnit parallel execution starts several `@QuarkusTest` classes at the same time | Do not enable parallel execution for `@QuarkusTest` classes |

## Mocks and injection

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `Invalid use of io.quarkus.test.InjectMock - the injected bean does not declare a CDI normal scope but: jakarta.inject.Singleton` | `@InjectMock` replaces the target of a client proxy. Singletons have no client proxy | Make the bean `@ApplicationScoped`, or add `@MockitoConfig(convertScopes = true)` to the field (the bean is then `@ApplicationScoped` in all test classes) |
| `IllegalStateException: @io.quarkus.test.InjectMock declared on one or more fields of a @QuarkusTest but the quarkus-junit-mockito dependency is not present` | The annotation comes with `quarkus-junit`, the mocks do not | Add `io.quarkus:quarkus-junit-mockito` with test scope |
| The real bean still runs during startup | Beans used on startup are not mocked; `@InjectMock` is local to the test | Use a `@Mock` alternative in `src/test/java` |
| `Mockito.verify` fails on an injected `QuarkusMock` instance | `@Inject` returns a CDI proxy, not the mock object | Keep the mock reference, or use `@InjectMock` |
| `@InjectMock` does not work for a REST client | `@RestClient` is missing on the field, or the client has no normal scope: `quarkus.rest-client.scope` is set to `Singleton` or `Dependent`, or the classic `quarkus-resteasy-client` is used | Add `@RestClient` and make the client `@ApplicationScoped` |
| `ContextNotActiveException` in a test calling a `@SessionScoped` bean | No session is active in a test method | Annotate the test method with `@ActivateSessionContext` (see `api.md`) |
| Rows from an HTTP test survive `@TestTransaction` | The endpoint commits its own transaction on another thread | Delete the rows in `@AfterEach`, or call the service directly in the test |

## Component tests

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `Instance<T>` or `@All List<T>` contains one Mockito mock instead of the implementations | Implementations of an interface type argument are not registered automatically, so the type is mocked | Pass them to `@QuarkusComponentTest(Impl.class)` or `addComponentClasses` |
| `@ParameterizedTest` fails with `No matching bean found for the type [...]` or `Discovered multiple competing ParameterResolvers` | Quarkus resolves every parameter of the test method as a bean | Annotate the arguments with `@SkipInject` |
| Properties from `application.yaml` are missing | Discovered config sources are off by default | `useDiscoveredConfigSources = true` |
| System properties or environment variables are missing | System and environment sources are off by default | `useSystemConfigSources = true` |
| `@MockPanacheEntities` does not work for a reactive or MongoDB entity | Only Hibernate ORM Panache is supported | Mock the repository or service that wraps the entity with `@InjectMock` |

## Integration tests

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `@QuarkusIntegrationTest` cannot find the artifact | It runs after `package`; in surefire the jar does not exist yet | Move the class to failsafe (`*IT`) and run `verify` |
| `@Inject is not supported in @QuarkusIntegrationTest tests` | The `*IT` class extends a `@QuarkusTest` class that has an `@Inject` field | Put tests that need beans into a class without an `*IT` subclass |
| Test properties in `src/test/resources/application.properties` are ignored | Integration tests launch the packaged app with the `prod` profile | Set `quarkus.test.integration-test-profile` or pass properties to the launched app with `quarkus.test.env` |
| `@QuarkusTest` and `@QuarkusIntegrationTest` classes fail when run together | Both need separate execution runs | Run them in different surefire and failsafe executions |
| Debugger does not attach to the launched app | The JVM flag is not passed to the launched app | Set `quarkus.test.arg-line` (see `patterns.md`) |
| `@TestSecurity` has no effect in an integration test | Shortcut identities only work in `@QuarkusTest` | See [../security-testing/gotchas.md](../security-testing/gotchas.md) |

## Output, timeouts, and hangs

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Test on a server-sent-events endpoint never ends | REST Assured reads the whole body to log it when validation fails | Set `quarkus.test.rest-assured.enable-logging-on-failure=false` |
| Slow endpoint fails with a timeout after 30 seconds | REST Assured timeout defaults to `quarkus.http.test-timeout` (`30S`) | Raise `quarkus.http.test-timeout` |
| Test run looks hung with no failure | No JUnit callback ran for `quarkus.test.hang-detection-timeout` (default `10M`) | Read the stack traces printed to the console; the tests keep running |
| Tests fail to bind their HTTP port | The test port (`8081` by default) is in use by another process | Set `quarkus.http.test-port`, or use `0` for a free port |
| Requests with `@TestHTTPEndpoint` get `404`, but the endpoint works | The application has `@ApplicationPath`, which the test URL ignores | Replace `@ApplicationPath` with `quarkus.rest.path` (see `web-rest`), or set both to the same value |

## Continuous testing

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Tests do not run after saving a file in dev mode | Continuous testing starts `paused` by default | Press `r`, or set `quarkus.test.continuous-testing=enabled` |
| A test is never run during continuous testing | Its tag is excluded by default (`slow`) | Set `quarkus.test.include-tags` or remove the tag |
| `quarkus.test.include-pattern` seems ignored | `-Dtest` or `--tests` takes precedence and ignores include and exclude patterns | Use one selection mechanism |
| No Dev UI under `quarkus:test` | Continuous testing without dev mode has no Dev UI | Use `quarkus:dev` |

## Coverage

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Coverage is empty for plain JUnit tests | `quarkus-jacoco` alone covers only `@QuarkusTest` classes | Add the `plain-tests` execution from [patterns.md](./patterns.md#pattern-measure-coverage-with-jacoco) |
| Some classes show no coverage of `@QuarkusTest` classes after the integration tests | One report covers both test kinds. Packaging changed the class, and JaCoCo matches coverage by the exact class file | Write two reports, see [patterns.md](./patterns.md#pattern-measure-coverage-with-jacoco) |
| Integration tests add no coverage, or only for some classes | The artifact is not a jar, the agent is not passed to the launched jar, or `quarkus.package.write-transformed-bytecode-to-build-output` is not set | Apply all three settings from [patterns.md](./patterns.md#pattern-measure-coverage-with-jacoco) |
| Coverage is missing in a native build | JaCoCo does not run in native mode | Measure coverage on the JVM build |

## See Also

- [../native-image/testing.md](../native-image/testing.md) - Native executable test workflow
- [../service-communication-rest/testing.md](../service-communication-rest/testing.md) - WireMock stubs for REST clients
- [../security-testing/README.md](../security-testing/README.md) - Test identities, test tokens, and their limits
