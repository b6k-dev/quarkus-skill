# Quarkus Testing Patterns

Use this file for task-shaped testing recipes. Signatures and annotation attributes are in `api.md`; property keys are in `configuration.md`.

## Pattern: Keep the suite on one application instance

When to use:

- The suite is slow and the log shows the application starting many times.
- Test classes need different configuration and you want to avoid one restart per class.

Steps:

1. Use no profile whenever the default configuration is enough. `@QuarkusTest` classes without a profile run first, as one group.
2. Create one `QuarkusTestProfile` class per distinct configuration and reuse that exact class in every test that needs it.
3. Do not create a second profile class with the same overrides. Quarkus groups by profile class, so the duplicate restarts the application.
4. Use `@InjectMock` or `QuarkusMock` for per-test behavior instead of a new profile. Mocks do not restart Quarkus.
5. Use `@QuarkusTestResource(restrictToAnnotatedClass = true)` and `@WithTestResource(scope = RESTRICTED_TO_CLASS)` only when a resource must not be visible to other tests. Each one forces a restart.

Default run order: `@QuarkusTest` without a profile, `@QuarkusTest` grouped by profile and restricted resources, `@QuarkusMainTest`, `@QuarkusIntegrationTest`, plain JUnit tests, `@QuarkusComponentTest`.

## Pattern: Replace an outbound HTTP dependency with a fake

When to use:

- The application calls another HTTP service and the test should not depend on it.
- The fake is small enough to run in the JVM.

Example:

```java
import java.io.IOException;
import java.io.UncheckedIOException;
import java.net.InetSocketAddress;
import java.nio.charset.StandardCharsets;
import java.util.Map;

import com.sun.net.httpserver.HttpServer;

import io.quarkus.test.common.QuarkusTestResourceLifecycleManager;

public class FakeCatalogResource implements QuarkusTestResourceLifecycleManager {

    private HttpServer server;

    @Override
    public Map<String, String> start() {
        try {
            server = HttpServer.create(new InetSocketAddress("localhost", 0), 0);
            server.createContext("/products", exchange -> {
                byte[] body = "[]".getBytes(StandardCharsets.UTF_8);
                exchange.getResponseHeaders().add("Content-Type", "application/json");
                exchange.sendResponseHeaders(200, body.length);
                exchange.getResponseBody().write(body);
                exchange.close();
            });
            server.start();
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }

        return Map.of("catalog.url", "http://localhost:" + server.getAddress().getPort());
    }

    @Override
    public void stop() {
        if (server != null) {
            server.stop(0);
        }
    }
}
```

The map key must be a property the application reads. The example uses `catalog.url` as a placeholder; for a REST client, return `quarkus.rest-client."<config-key>".url` instead.

```java
import static io.restassured.RestAssured.given;

import org.junit.jupiter.api.Test;

import io.quarkus.test.common.QuarkusTestResource;
import io.quarkus.test.junit.QuarkusTest;

@QuarkusTest
@QuarkusTestResource(FakeCatalogResource.class)
class ProductResourceTest {

    @Test
    void returnsCatalogProducts() {
        given()
            .when().get("/products")
            .then()
            .statusCode(200);
    }
}
```

- Use `restrictToAnnotatedClass = true` only if no other test may call the fake; it forces a restart.
- For WireMock stubs, see [../service-communication-rest/testing.md](../service-communication-rest/testing.md).
- For broker tests (Kafka, AMQP, and others), see [../messaging/README.md](../messaging/README.md).

## Pattern: Mock one collaborator in a resource test

When to use:

- The endpoint is under test and one dependency must return a fixed answer or throw.

Steps:

1. Make sure the dependency is `@ApplicationScoped` or another normal scope. Mock it with `@InjectMock` (see `api.md`, "Mocking beans in `@QuarkusTest`").
2. Keep the test on HTTP so the real serialization, status codes, and exception mappers are exercised.
3. Use `Mockito.verify` on the field itself. Do not verify a `QuarkusMock` instance obtained through `@Inject`, because that is a CDI proxy.
4. Test failure paths by stubbing an exception, then assert the status code from the exception mapper (see `web-rest`).

## Pattern: Component-test a bean without the HTTP layer

When to use:

- A CDI bean has logic and a few injected dependencies, and a full application start is not needed.

Steps:

1. Use `@QuarkusComponentTest` with `quarkus-junit-component`. Name the bean under test as a field with `@Inject`.
2. Mock each dependency with `@InjectMock`. An unsatisfied dependency gets an unconfigured Mockito mock automatically, so only the dependencies you stub need the annotation.
3. Set configuration with `@TestConfigProperty` (see `api.md`, "Component tests").
4. For Hibernate ORM Panache active-record entities, add `quarkus-panache-mock` and `@MockPanacheEntities(Entity.class)`. This works only with Hibernate ORM, not with reactive or MongoDB Panache.
5. Group cases with `@Nested` classes if needed. Set `@TestConfigProperty` on the top-level class, because it is ignored on a nested class.

## Pattern: Assert a log message

When to use:

- The log line is the only visible result, for example of an asynchronous observer or a scheduled job.

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertNotNull;

import io.quarkus.test.junit.QuarkusTest;
import jakarta.inject.Inject;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.LinkedBlockingQueue;
import java.util.concurrent.TimeUnit;
import java.util.logging.Handler;
import java.util.logging.LogRecord;
import java.util.logging.Logger;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

@QuarkusTest
class StockAuditTest {
    private static final Logger LOGGER = Logger.getLogger(StockAudit.class.getName());

    private final BlockingQueue<LogRecord> records = new LinkedBlockingQueue<>();
    private final Handler handler = new Handler() {
        @Override
        public void publish(LogRecord record) {
            records.add(record);
        }

        @Override
        public void flush() {
        }

        @Override
        public void close() {
        }
    };

    @Inject
    StockAudit audit;

    @BeforeEach
    void attach() {
        LOGGER.addHandler(handler);
    }

    @AfterEach
    void detach() {
        LOGGER.removeHandler(handler);
    }

    @Test
    void logsTheChange() throws InterruptedException {
        audit.stockChanged("apple", 7);

        LogRecord record = records.poll(5, TimeUnit.SECONDS);

        assertNotNull(record, "No log message within 5 seconds");
        assertEquals("Stock of apple is 7", record.getMessage());
    }
}
```

`getMessage()` returns the text with its parameters filled in. Messages below the configured level of the category do not arrive.

## Pattern: Roll back database writes after a test

When to use:

- A test calls a repository or service directly and the next test must not see its rows.

Steps:

1. Inject the repository or the `EntityManager` into the `@QuarkusTest` class.
2. Annotate the test method with `@TestTransaction`. The method runs in a transaction that rolls back at the end.
3. Assert within the test method. Data written by one test is gone for the next.
4. For tests over HTTP, delete the rows in an `@AfterEach` method instead. The endpoint commits its own transaction, which `@TestTransaction` cannot roll back.

For the data access side, see [../data-orm/README.md](../data-orm/README.md) and [../data-panache/README.md](../data-panache/README.md).

## Pattern: Run the same tests against the packaged application

When to use:

- Release checks must run the jar or native binary that ships.

Steps:

1. Create an `*IT` class that extends the `@QuarkusTest` class and annotate it with `@QuarkusIntegrationTest` (see `api.md`). The extended class cannot have `@Inject` fields.
2. Configure failsafe with the same `java.util.logging.manager` system property as surefire. Use the same plugin version as surefire.

```xml
<plugin>
    <artifactId>maven-failsafe-plugin</artifactId>
    <version>${surefire-plugin.version}</version>
    <executions>
        <execution>
            <goals>
                <goal>integration-test</goal>
                <goal>verify</goal>
            </goals>
        </execution>
    </executions>
    <configuration>
        <systemPropertyVariables>
            <java.util.logging.manager>org.jboss.logmanager.LogManager</java.util.logging.manager>
        </systemPropertyVariables>
    </configuration>
</plugin>
```

3. Run `./mvnw verify -DskipITs=false`. Generated projects set `skipITs` to `true`, so integration tests are skipped without this flag.
4. To debug the launched jar, pass the JDWP agent with `-Dquarkus.test.arg-line="-agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=*:5005"`.
5. To test a native executable, see [../native-image/testing.md](../native-image/testing.md).

## Pattern: Run continuous testing while coding

When to use:

- You want feedback after each save.

Steps:

1. Start `./mvnw quarkus:dev`. Tests start paused. Press `r` to run them.
2. Use the hotkeys: `r` runs all tests, `f` runs failed tests, `b` runs only broken tests, `v` shows the last failures, `p` pauses, `s` forces a restart, `h` lists the rest.
3. Filter with `-Dtest=...` (Maven) or `--tests ...` (Gradle). When set, these override `quarkus.test.include-pattern` and `exclude-pattern`.
4. Set `quarkus.test.continuous-testing=enabled` to start the run automatically.
5. If dev mode gets in the way of the tests, for example because both start WireMock on the same port, run `./mvnw quarkus:test` instead. The Dev UI is not available there.

Slow tests tagged `slow` are excluded by default. Set `quarkus.test.include-tags` to include them (see `configuration.md`).

## Pattern: Measure coverage with JaCoCo

When to use:

- The team wants a coverage report for `@QuarkusTest` and optional thresholds.

Add `quarkus-jacoco` with `test` scope and run `./mvnw verify`. The extension writes the coverage of all `@QuarkusTest` classes to `target/jacoco-report`.

For plain JUnit tests, a threshold, or integration tests, also configure the JaCoCo plugin. Keep only the executions you need. `jacoco.version` is a property that you define yourself:

```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>${jacoco.version}</version>
    <executions>
        <!-- Adds plain JUnit tests to the report of the extension -->
        <execution>
            <id>plain-tests</id>
            <goals>
                <goal>prepare-agent</goal>
            </goals>
            <configuration>
                <exclClassLoaders>*QuarkusClassLoader</exclClassLoaders>
                <destFile>${project.build.directory}/jacoco-quarkus.exec</destFile>
            </configuration>
        </execution>
        <!-- Fails the build below a threshold -->
        <execution>
            <id>threshold</id>
            <phase>prepare-package</phase>
            <goals>
                <goal>check</goal>
            </goals>
            <configuration>
                <dataFile>${project.build.directory}/jacoco-quarkus.exec</dataFile>
                <rules>
                    <rule>
                        <element>BUNDLE</element>
                        <limits>
                            <limit>
                                <counter>LINE</counter>
                                <value>COVEREDRATIO</value>
                                <minimum>0.8</minimum>
                            </limit>
                        </limits>
                    </rule>
                </rules>
            </configuration>
        </execution>
        <!-- Writes the coverage of @QuarkusIntegrationTest to target/site/jacoco-it -->
        <execution>
            <id>integration-tests</id>
            <goals>
                <goal>prepare-agent-integration</goal>
                <goal>report-integration</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

- The extension writes its report only when at least one `@QuarkusTest` runs. For a module without one, use the `report` goal of the plugin.
- Integration tests need a jar as artifact, the setting `quarkus.package.write-transformed-bytecode-to-build-output=true`, and `<quarkus.test.arg-line>${argLine}</quarkus.test.arg-line>` in the `systemPropertyVariables` of the failsafe plugin. Always build with `clean`, because the setting writes changed classes into the build output.
- Keep the two reports apart, and check the threshold before packaging. Quarkus changes some classes while it packages them, for example beans without a default constructor, and JaCoCo matches coverage by the exact class file. In one common report, such a class loses the coverage of the `@QuarkusTest` classes without a warning.
- Coverage is not measured in native mode.

## See Also

- [../security-testing/README.md](../security-testing/README.md) - Testing secured endpoints with `@TestSecurity` and token-based tests
- [../native-image/README.md](../native-image/README.md) - Native executable builds and their test workflow
- [../service-communication-rest/testing.md](../service-communication-rest/testing.md) - WireMock and REST client test resources
- [../messaging/README.md](../messaging/README.md) - Tests with an in-memory channel or a broker
- [../data-orm/README.md](../data-orm/README.md) - Sessions and transactions of the code under test
- [../data-panache/README.md](../data-panache/README.md) - Mocking entities and repositories
