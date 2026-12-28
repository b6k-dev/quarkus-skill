# Quarkus Testing Configuration Reference

Use this file for test runner properties, HTTP test settings, and integration-test launch settings.

## High-value properties

Set these in `application.properties` (or as system properties) for the test run. Defaults come from the Quarkus config metadata.

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.http.test-port` | `8081` | Move the HTTP test listener; `0` picks a free port |
| `quarkus.http.test-ssl-port` | `8444` | Port used by `@TestHTTPResource(tls = true)` |
| `quarkus.http.test-timeout` | `30S` | REST Assured connection and response timeout is too short for a slow endpoint |
| `quarkus.test.rest-assured.enable-logging-on-failure` | `true` | Set `false` for streaming endpoints that never end (see `gotchas.md`) |
| `quarkus.test.profile` | `test` | Quarkus profile(s) used by `@QuarkusTest` |
| `quarkus.test.profile.tags` | - | Run only the tests whose `QuarkusTestProfile.tags()` match (system property) |
| `quarkus.test.class-orderer` | - | Secondary `ClassOrderer` FQCN used after profile grouping |
| `quarkus.test.hang-detection-timeout` | `10M` | Stack dump after this long without JUnit callbacks |
| `quarkus.test.integration-test-profile` | `prod` | Profile used by `@QuarkusIntegrationTest` |
| `quarkus.test.arg-line` | - | JVM arguments for the launched integration artifact (debugging, JaCoCo agent) |
| `quarkus.test.env."NAME"` | - | Environment variable for the launched integration artifact |
| `quarkus.test.wait-time` | `1M` | Startup wait for the launched integration artifact |
| `quarkus.test.integration-test-artifact-type` | - | `jar` or `native`: launch that artifact although the build also produced a container |
| `quarkus.test.continuous-testing` | `paused` | `enabled` runs tests on startup, `disabled` turns continuous testing off |
| `quarkus.test.include-tags` | - | Continuous testing: only tests with these JUnit tags |
| `quarkus.test.exclude-tags` | `slow` | Continuous testing: skip tests with these tags; ignored when `include-tags` is set |
| `quarkus.test.include-pattern` | - | Continuous testing: class-name regex to include |
| `quarkus.test.exclude-pattern` | `.*\.IT[^.]+\|.*IT\|.*ITCase` | Continuous testing: class-name regex to exclude; ignored when `include-pattern` is set |
| `quarkus.test.type` | `all` | Continuous testing: `unit`, `quarkus-test`, or `all` |
| `quarkus.test.only-test-application-module` | `false` | Multi-module: skip tests in dependency modules during continuous testing |
| `quarkus.test.enable-callbacks-for-integration-tests` | `false` | Run `QuarkusTest*Callback` implementations for `@QuarkusIntegrationTest` too |

## Test-only application.properties

Properties in `src/test/resources/application.properties` apply to `@QuarkusTest` only. They are merged with `src/main/resources/application.properties` key by key, and the test file wins.

```properties
# src/test/resources/application.properties
greeting.message=hello from tests
```

`@QuarkusIntegrationTest` runs the packaged application, which contains only `src/main/resources` and uses the `prod` profile.

## Integration test launch

Choose the profile, JVM flags, and environment variables of the launched application:

```properties
quarkus.test.integration-test-profile=staging
quarkus.test.arg-line=-Xmx512m
quarkus.test.env.LOG_FORMAT=json
```

To run the integration tests against an application that is already running, pass its address as system properties. Nothing is launched then:

```bash
./mvnw verify -DskipITs=false -Dtest=none -Dsurefire.failIfNoSpecifiedTests=false \
  -Dquarkus.http.test-host=1.2.3.4 -Dquarkus.http.test-port=4321
```

`-Dtest=none` skips the unit tests. They would also use this port for the application that they start, and fail with `Port already bound` when it is taken on this machine.

Set `quarkus.http.test-ssl-enabled=true` and `quarkus.http.test-ssl-port` for TLS-only targets.

## Continuous testing filters

Select tests with patterns when no `-Dtest` filter is given:

```properties
quarkus.test.include-pattern=.*ResourceTest
quarkus.test.exclude-tags=slow
```

`-Dtest=...` (Maven) and `--tests ...` (Gradle) override the include and exclude patterns. See `patterns.md`.

## Coverage properties

These apply when `quarkus-jacoco` is on the test classpath. All are build-time keys.

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.jacoco.enabled` | `true` | Turn instrumentation off for a profile or run |
| `quarkus.jacoco.data-file` | `target/jacoco-quarkus.exec` | Keep the exec file for an aggregated multi-module report |
| `quarkus.jacoco.reuse-data-file` | `false` | Keep the coverage of earlier runs, for example of other modules |
| `quarkus.jacoco.report-location` | `target/jacoco-report` | Change where the HTML report is written |
| `quarkus.jacoco.includes` | `**` | Restrict the report to matching classes |
| `quarkus.jacoco.excludes` | - | Exclude generated or framework classes from the report |
| `quarkus.jacoco.aggregate-report-data` | `false` | Aggregate class and source data across modules into one report |

## See Also

- [../web-http/configuration.md](../web-http/configuration.md) - Test port, TLS, and management interface settings in the HTTP server
- [../tooling/README.md](../tooling/README.md) - Maven and Gradle commands that run tests
