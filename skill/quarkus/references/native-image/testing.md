# Quarkus Native Image Testing Reference

Use this file for testing the produced native executable rather than only validating JVM-mode behavior.

## Why this gets its own page

Native tests answer a different question than `@QuarkusTest`: does the produced artifact behave correctly once Quarkus and GraalVM or Mandrel have finished ahead-of-time processing?

- They catch reflection, resource, proxy, and class-init issues that JVM tests often miss.
- They exercise the real native executable or produced artifact instead of the in-process test harness.
- They are slower and narrower than normal JVM tests, so they need deliberate scope.

## Pattern: Share assertions, specialize the native launcher

When to use:

- You want one set of endpoint assertions in JVM mode and native mode.

Example:

```java
import io.quarkus.test.junit.QuarkusIntegrationTest;
import io.quarkus.test.junit.QuarkusTest;

@QuarkusTest
class GreetingResourceTest {
}

@QuarkusIntegrationTest
class GreetingResourceIT extends GreetingResourceTest {
}
```

Keep the JVM test as the main home of the assertions. Let the `@QuarkusIntegrationTest` subclass reuse them against the produced artifact.

## Pattern: Run native tests as part of the native build flow

Typical commands:

```bash
./mvnw verify -Dnative
./gradlew testNative
```

- In Maven, the common pattern is a `native` profile that flips `quarkus.native.enabled` on and runs integration tests. The profile is shown in [api.md](./api.md#maven-native-profile).
- In Gradle, `testNative` builds the native image first and then runs the native tests.

## Pattern: Keep native tests HTTP-level and artifact-focused

When to use:

- The value is proving the packaged app works externally.

Good native test targets:

- HTTP endpoints and serialization.
- Database schema/resources needed by the packaged app.
- TLS/client connectivity that depends on native SSL.
- Startup behavior and production wiring.

Poor native test targets:

- Pure unit logic with no artifact boundary.
- Tests that inspect implementation details unavailable from outside the process.

## Pattern: Exclude tests that do not make sense in integration-test modes

When to use:

- A shared test should run in JVM mode but not against the packaged artifact.

Annotate the method of the shared class with `@DisabledOnIntegrationTest` (see [api.md](./api.md#skip-a-test-in-integration-test-modes)). The subclass with `@QuarkusIntegrationTest` then skips it for the JAR, the container, and the native executable. To skip it only for the native executable, pass `forArtifactTypes = DisabledOnIntegrationTest.ArtifactType.NATIVE_BINARY`.

A shared class cannot have `@Inject` fields. The integration test fails with `@Inject is not supported in @QuarkusIntegrationTest tests`. Put tests that need a bean into a class of their own.

## Pattern: Adjust startup wait time for slower native test environments

When to use:

- CI runners or larger apps take longer than the default 60 seconds to start.

Example:

```bash
./mvnw verify -Dnative -Dquarkus.test.wait-time=300
```

Increase this sparingly; persistent slowness can still point to a real startup issue.

## Pattern: Use profile overrides intentionally in native tests

When to use:

- The executable should run with test-only runtime settings.

Example:

```bash
./mvnw verify -Dnative -Dquarkus.test.integration-test-profile=test
```

This changes the profile used when the native executable runs during the test. If you instead build the executable with `-Dquarkus.profile=test`, you are also changing what gets packaged into the binary.

## Pattern: Include test-only native resources without polluting production

When to use:

- Native tests need extra seed files or fixtures that production should not ship.

Example:

```properties
quarkus.native.resources.includes=version.txt
%test.quarkus.native.resources.includes=version.txt,import-dev.sql
%test.quarkus.hibernate-orm.schema-management.strategy=drop-and-create
%test.quarkus.hibernate-orm.sql-load-script=import-dev.sql
```

```bash
./mvnw clean verify -Dnative -Dquarkus.profile=test
```

The `%test.` build settings only apply if the executable is built with the `test` profile as shown. Do not deploy that binary; build again for production.

Native tests with a `prod` executable can read extra properties from a file. Point `QUARKUS_CONFIG_LOCATIONS` at it in the failsafe `environmentVariables` section, for example `./src/test/resources/application-nativeit.properties`. A YAML file needs `quarkus-config-yaml`.

## Pattern: Re-run tests against an existing binary

When to use:

- You already paid the native build cost and only need another test pass.

Example:

```bash
./mvnw test-compile failsafe:integration-test -Dnative
./mvnw test-compile failsafe:integration-test -Dnative -Dnative.image.path=target/app-runner
```

This is useful for flaky-environment diagnosis or iterative test debugging.

## Pattern: Use the native image agent carefully

When to use:

- JVM integration tests can help discover missing reflection, proxy, or resource metadata.

Steps (Maven only, needs a running container runtime because the tests run in the Mandrel builder image):

```bash
./mvnw verify -DskipITs=false -Dquarkus.test.integration-test-profile=test-with-native-agent
```

- The executions of `quarkus-maven-plugin` must contain the goal `native-image-agent`, as in generated projects. Without it, only the unfiltered `target/native-image-agent-base-config` is written.
- The filtered output is in `target/native-image-agent-final-config`. Review `reachability-metadata.json` there. It holds the entries for reflection, resources, and proxies.
- Copy only the minimal stable files you want to keep into `src/main/resources/META-INF/native-image/<group-id>/<artifact-id>/`.
- To apply the generated files to a native build for a quick check, add `-Dquarkus.native.agent-configuration-apply=true` to `./mvnw verify -Dnative`. The build log says when files are applied.
- To see why an entry was generated, add `-Dquarkus.test.native.agent.output.property.name=trace-output` and `-Dquarkus.test.native.agent.output.property.value=native-image-agent-trace-file.json`. The run then writes a trace file and no configuration.

Guidance:

- Treat generated config as informative first.
- Review and check in only the minimal stable metadata you actually want.
- Regenerate after Mandrel upgrades if you rely on agent-produced files.

Blindly applying generated agent output can make native behavior depend on incidental test coverage. Disabling a test can change the generated config.
