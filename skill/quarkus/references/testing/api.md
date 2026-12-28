# Quarkus Testing API Reference

Use this file for test annotations, injection points, and runtime test APIs with copy-ready examples.

## Dependencies

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-junit</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>io.rest-assured</groupId>
    <artifactId>rest-assured</artifactId>
    <scope>test</scope>
</dependency>
```

Add only the modules the tests need:

| Need | Artifact (`io.quarkus` unless noted) |
|------|--------------------------------------|
| `@InjectMock`, `@InjectSpy`, `@MockitoConfig` on `@QuarkusTest` | `quarkus-junit-mockito` |
| `@QuarkusComponentTest` | `quarkus-junit-component` |
| `@MockPanacheEntities` for classic Panache active-record entities | `quarkus-panache-mock` |
| JaCoCo coverage of `@QuarkusTest` runs | `quarkus-jacoco` |

Older projects use the names `quarkus-junit5`, `quarkus-junit5-mockito`, and `quarkus-junit5-component`. They are relocated to the names above.

Set the Surefire version explicitly, because the default of an older Maven may not run JUnit tests, and pass the JBoss log manager. Generated projects define `surefire-plugin.version` in `<properties>`; add the property to other projects:

```xml
<plugin>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>${surefire-plugin.version}</version>
    <configuration>
        <systemPropertyVariables>
            <java.util.logging.manager>org.jboss.logmanager.LogManager</java.util.logging.manager>
            <maven.home>${maven.home}</maven.home>
        </systemPropertyVariables>
    </configuration>
</plugin>
```

## `@QuarkusTest` with injection and REST Assured

`@QuarkusTest` starts the application once for the test run (or once per distinct profile, see below). The test class is a CDI bean, so `@Inject` works.

```java
import static io.restassured.RestAssured.given;
import static org.hamcrest.Matchers.is;
import static org.junit.jupiter.api.Assertions.assertEquals;

import jakarta.inject.Inject;

import org.junit.jupiter.api.Test;

import io.quarkus.test.junit.QuarkusTest;

@QuarkusTest
class GreetingResourceTest {

    @Inject
    GreetingService service;

    @Test
    void greetsOverHttp() {
        given()
            .when().get("/hello")
            .then()
            .statusCode(200)
            .body(is("hello"));
    }

    @Test
    void servicePlainJava() {
        String greeting = service.greeting("Quarkus");

        assertEquals("hello Quarkus", greeting);
    }
}
```

Rules:

- REST Assured is preconfigured with the test port. Use relative paths.
- Tests use the test HTTP port (`8081` by default), so a running dev-mode instance on `8080` does not conflict.

## Injecting URLs and scoping REST Assured

`@TestHTTPResource` injects a `URI`, `URL`, or `String` that points at the test server. `@TestHTTPEndpoint` sets the path from a resource class and can be placed on a class, a method, or a field.

```java
import java.net.URL;

import io.quarkus.test.common.http.TestHTTPEndpoint;
import io.quarkus.test.common.http.TestHTTPResource;
import io.quarkus.test.junit.QuarkusTest;

@QuarkusTest
@TestHTTPEndpoint(GreetingResource.class)
class GreetingResourceEndpointTest {

    @TestHTTPResource
    URL url;
}
```

Inside a test, `when().get()` with no path hits the `GreetingResource` root. `@TestHTTPResource("index.html")` appends a path.

| Attribute | Use |
|-----------|-----|
| `@TestHTTPResource("path")` | Append a path to the injected URL |
| `@TestHTTPResource(management = true)` | Point at the management interface (see `web-http`) |
| `@TestHTTPResource(tls = true)` | Use HTTPS and the TLS test port |

`@TestHTTPEndpoint` works with Jakarta REST, Servlets, and Reactive Routes. It ignores `@ApplicationPath`, so the requests get `404`. Replace that annotation with `quarkus.rest.path` (see `web-rest`).

## Test profiles

A `QuarkusTestProfile` changes configuration for the classes that select it. Every method has a default, so override only what you need.

```java
import java.util.Map;

import io.quarkus.test.junit.QuarkusTestProfile;

public class ApiPathProfile implements QuarkusTestProfile {

    @Override
    public Map<String, String> getConfigOverrides() {
        return Map.of("quarkus.rest.path", "/api");
    }
}
```

```java
import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.junit.TestProfile;

@QuarkusTest
@TestProfile(ApiPathProfile.class)
class ApiPathTest {
}
```

| Method | Effect |
|--------|--------|
| `getConfigOverrides()` | Overrides keys; `application.properties` still applies to all other keys |
| `getEnabledAlternatives()` | Enables CDI alternatives for this profile only |
| `getConfigProfile()` | Sets the Quarkus profile (default `test`) |
| `testResources()` | Adds `QuarkusTestResourceLifecycleManager` entries for this profile |
| `disableGlobalTestResources()` | Ignores global test resources; only `testResources()` start |
| `tags()` | Used with `quarkus.test.profile.tags` to select tests (see `configuration.md`) |
| `disableApplicationLifecycleObservers()` | Turns off `StartupEvent` and `ShutdownEvent` observers |
| `commandLineParameters()`, `runMainMethod()` | Arguments for `main` and whether to run it |

CDI beans declared inside a profile class (producer methods, fields, or nested static beans) exist only when that profile is active.

## Test resources

A `QuarkusTestResourceLifecycleManager` starts a service before Quarkus boots and returns configuration for it. `start()` returns the properties; `stop()` cleans up. Implementations are not CDI beans, so `@Inject` does not work on them.

```java
import java.util.Map;

import io.quarkus.test.common.QuarkusTestResourceLifecycleManager;

public class MyResource implements QuarkusTestResourceLifecycleManager {

    @Override
    public Map<String, String> start() {
        return Map.of("my.service.url", "http://localhost:8090");
    }

    @Override
    public void stop() {
    }
}
```

Attach it with one of:

| Annotation | Scope | Restarts Quarkus |
|------------|-------|------------------|
| `@QuarkusTestResource(MyResource.class)` | Global: all tests, even when declared on one class. Stopped and started again when Quarkus restarts for another profile | No |
| `@QuarkusTestResource(value = MyResource.class, restrictToAnnotatedClass = true)` | Only the annotated class or profile | Yes, when the run enters or leaves the class |
| `@WithTestResource(MyResource.class)` | Default `scope = MATCHING_RESOURCES`: classes with the same resource share one run | Only when the set of resources changes |
| `@WithTestResource(value = MyResource.class, scope = TestResourceScope.RESTRICTED_TO_CLASS)` | Only the annotated class | Yes |
| `@WithTestResource(..., scope = TestResourceScope.GLOBAL)` | Same as `@QuarkusTestResource` | No |

Other attributes: `initArgs` (passed to `init(Map)` or `QuarkusTestResourceConfigurableLifecycleManager<A>`), `parallel = true` (start concurrently with other parallel resources).

`@QuarkusTestResource` and `@WithTestResource` are repeatable. Prefer `@QuarkusTestResource`: the Quarkus team currently advises against `@WithTestResource` until its behavior is reworked. Use `restrictToAnnotatedClass` only when a resource must not leak into other tests.

Test resource classes can inject fields into the test instance through `inject(TestInjector)`:

```java
@Override
public void inject(TestInjector testInjector) {
    testInjector.injectIntoFields(server,
        new TestInjector.AnnotatedAndMatchesType(InjectMyServer.class, MyServer.class));
}
```

## Mocking beans in `@QuarkusTest`

Requires `quarkus-junit-mockito`. `@InjectMock` replaces a normal-scoped bean (client proxy required: `@ApplicationScoped`, `@RequestScoped`, and similar) with a Mockito mock for the test class.

```java
import static io.restassured.RestAssured.given;
import static org.hamcrest.Matchers.is;
import static org.mockito.Mockito.when;

import io.quarkus.test.InjectMock;
import io.quarkus.test.junit.QuarkusTest;

import org.junit.jupiter.api.Test;

@QuarkusTest
class GreetingMockTest {

    @InjectMock
    GreetingService greetingService;

    @Test
    void usesMockedService() {
        when(greetingService.greet()).thenReturn("hi");

        given()
            .when().get("/greeting")
            .then()
            .statusCode(200)
            .body(is("hi"));
    }
}
```

- REST client: put `@RestClient` next to `@InjectMock` on the field. Clients of `quarkus-rest-client` are `@ApplicationScoped` by default. Clients of the classic `quarkus-resteasy-client` are `@Dependent` by default, so annotate their interface with `@ApplicationScoped` first.
- `@InjectSpy` wraps the real bean instead of replacing it. Use `doReturn(...).when(spy).method()` for stubbing. `delegate = true` forwards every call to the real bean. Observers are not disabled.
- `@MockitoConfig(convertScopes = true)` on a `@InjectMock` field converts a `@Singleton` bean to `@ApplicationScoped` so it can be mocked. One such field converts the bean for all test classes of the module. `returnsDeepMocks = true` uses `RETURNS_DEEP_STUBS`.
- Without the annotation: `io.quarkus.test.junit.QuarkusMock.installMockForType(mock, GreetingService.class)` in `@BeforeAll` replaces the bean for every test of the class. `installMockForInstance(mock, instance)` inside one test method replaces it for that test only.

`@Mock` (`io.quarkus.test.Mock`) is an alternative stereotype (`@Alternative`, `@Priority(1)`, `@Dependent`). Put a subclass in `src/test/java` to replace a bean globally for tests. It is not `org.mockito.Mock`.

## Component tests

`@QuarkusComponentTest` starts the CDI container and config only, not the HTTP server. Fields with `@Inject` and method parameters are the components under test; `@InjectMock` provides a mock for each unsatisfied dependency.

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import jakarta.inject.Inject;

import org.junit.jupiter.api.Test;
import org.mockito.Mockito;

import io.quarkus.test.InjectMock;
import io.quarkus.test.component.QuarkusComponentTest;
import io.quarkus.test.component.TestConfigProperty;

@QuarkusComponentTest
@TestConfigProperty(key = "bar", value = "true")
class FooTest {

    @Inject
    Foo foo;

    @InjectMock
    Charlie charlie;

    @Test
    void delegatesToCharlie() {
        Mockito.when(charlie.ping()).thenReturn("OK");

        assertEquals("OK", foo.ping());
    }
}
```

- Parameters can be injected instead of fields: `void test(Foo foo, @InjectMock Charlie charlie)`. Every parameter is resolved as a bean, so annotate the arguments of a `@ParameterizedTest` with `@SkipInject`.
- Static nested classes of the test class are components (`addNestedClassesAsComponents = true`). Add more with `@QuarkusComponentTest(Extra.class)`.
- Programmatic setup: `@RegisterExtension static QuarkusComponentTestExtension extension = QuarkusComponentTestExtension.builder().configProperty("bar", "true").build();`

Builder methods: `addComponentClasses`, `configProperty`, `useDefaultConfigProperties`, `useSystemConfigSources`, `useDiscoveredConfigSources`, `mock(Class)`, `addAnnotationsTransformer`, `addConverter`.

## Integration tests

`@QuarkusIntegrationTest` launches the packaged artifact (jar, native binary, or container) and runs the tests over HTTP. It is a black-box test.

```java
import io.quarkus.test.junit.QuarkusIntegrationTest;

@QuarkusIntegrationTest
class GreetingResourceIT extends GreetingResourceTest {
}
```

The subclass reuses the `@QuarkusTest` tests as-is. Run it with failsafe after `package`, never in the same surefire run as `@QuarkusTest`. The app runs in a separate process, so application beans cannot be injected or mocked. Skip a single inherited test with `@DisabledOnIntegrationTest` (see [../native-image/testing.md](../native-image/testing.md)).

## Transactions

`@TestTransaction` runs the test method in a transaction that rolls back at the end. It is an interceptor binding on a test method or class.

```java
import org.junit.jupiter.api.Test;

import io.quarkus.test.TestTransaction;
import io.quarkus.test.junit.QuarkusTest;

@QuarkusTest
class CustomerRepositoryTest {

    @Test
    @TestTransaction
    void insertIsRolledBack() {
    }
}
```

- The rollback covers only work done by the test method itself. A REST Assured call is handled on another thread in the application's own transaction, so its writes are committed and stay in the database.
- Use `io.quarkus.test.TestReactiveTransaction` for reactive transactions.
- Plain `@Transactional` on a test commits its changes.

## Conditional execution

`@EnabledIfConfig` and `@DisabledIfConfig` read the full config system, so properties from `application.properties`, system properties, and environment variables all count.

```java
import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.junit.condition.EnabledIfConfig;

@QuarkusTest
@EnabledIfConfig(named = "db.type", matches = "postgresql")
class PostgresOnlyTest {
}
```

- `named` is the key, `matches` is a regular expression, `disabledReason` is optional.
- A missing key disables a test under `@EnabledIfConfig` and enables it under `@DisabledIfConfig`.
- Stacked `@EnabledIfConfig` annotations are ANDed. Stacked `@DisabledIfConfig` annotations are ORed.
- These annotations are not `@Inherited`.

## Dev Services in tests

`DevServicesContext` (`io.quarkus.test.common`) exposes the properties of the Dev Services that started for the run.

```java
import io.quarkus.test.common.DevServicesContext;
import io.quarkus.test.junit.QuarkusTest;

@QuarkusTest
class DevServicesTest {

    DevServicesContext context;
}
```

Injection works into `@QuarkusTest` and `@QuarkusIntegrationTest` fields. `devServicesProperties()` returns the map; `containerNetworkId()` returns the network of an integration-test container.

## Session-scoped beans

Calling a `@SessionScoped` bean from a test fails with `ContextNotActiveException`, because no session is active. Put `@io.quarkus.test.ActivateSessionContext` on the test method, or on a method of a helper bean in `src/test/java`:

```java
import io.quarkus.test.ActivateSessionContext;

@Test
@ActivateSessionContext
void countsItems() {
    cart.add("apple");

    assertEquals(1, cart.size());
}
```

The session ends when the method returns, also for an asynchronous return type. The annotation is only available in tests.

## See Also

- [../security-testing/api.md](../security-testing/api.md) - `@TestSecurity` and security test resources
- [../native-image/testing.md](../native-image/testing.md) - Running native executables from integration tests
