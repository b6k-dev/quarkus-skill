# Testing Reference

Use this module when writing or organizing Quarkus tests: `@QuarkusTest` with REST Assured, test profiles and test resources, mocks, component tests, integration tests against the packaged artifact, continuous testing, and JaCoCo coverage.

## Overview

Pick the test annotation by what the test must start:

- `@QuarkusTest` boots the application in the test JVM and runs tests over HTTP or through injected beans. Classes with the same configuration share one running application.
- `@QuarkusComponentTest` starts only the CDI container for selected beans, with mocked dependencies. No HTTP server.
- `@QuarkusIntegrationTest` runs tests against the packaged jar, native binary, or container.
- `@QuarkusMainTest` launches a command-line application and checks its output and exit code (see `command-mode`).

Continuous testing re-runs the tests that a code change affects while dev mode or `quarkus:test` is running.

## General guidelines

- Default to `@QuarkusTest` for endpoint and service behavior. Use `@QuarkusComponentTest` for one bean with mocked collaborators.
- Keep configuration variants few. Each distinct test profile restarts the application, so reuse one profile class.
- Keep tests on the default profile when the default configuration works.
- Mock with `@InjectMock` and keep the test on HTTP. Use fakes for external services through test resources.
- Run integration tests in failsafe, after `package`, never in the same run as `@QuarkusTest`.

## Scope split

- This module covers how to write and run tests.
- Secured endpoints (`@TestSecurity`, token tests) are in `security-testing`.
- WireMock for REST clients is in `service-communication-rest`.
- Native executable test workflow is in `native-image`.
- Application logic under test belongs to the feature module (for example `web-rest`, `data-orm`, or `messaging`).

## Quick Routing

1. Test annotations, injection, mocks, and component test APIs -> `api.md`
2. Test runner properties, HTTP test port and timeout, integration launch, continuous testing filters, JaCoCo keys -> `configuration.md`
3. Task-shaped recipes (fake services, rollback, integration runs, coverage gates) -> `patterns.md`
4. Restarts, mocks, component tests, hangs, and coverage failures -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Test annotations, profiles, test resources, mocks, component and integration test APIs
- [configuration.md](./configuration.md) - Test runner, HTTP test, integration launch, continuous testing, and coverage properties
- [patterns.md](./patterns.md) - Recipes for fakes, mocks, component tests, rollback, integration runs, continuous testing, and coverage
- [gotchas.md](./gotchas.md) - Restarts, mocks, component test, integration test, timeout, and coverage pitfalls

## See Also

- [../security-testing/README.md](../security-testing/README.md) - Testing secured applications with `@TestSecurity` and tokens
- [../native-image/README.md](../native-image/README.md) - Native builds and running tests against native executables
- [../service-communication-rest/README.md](../service-communication-rest/README.md) - REST client tests with WireMock
- [../messaging/README.md](../messaging/README.md) - Messaging connectors and their test resources
- [../dev-services/README.md](../dev-services/README.md) - Databases, brokers, and other services started automatically for tests
- [../command-mode/README.md](../command-mode/README.md) - Testing command-line applications
- [../tooling/README.md](../tooling/README.md) - Maven and Gradle commands for running tests
