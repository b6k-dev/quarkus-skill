---
name: quarkus
description: Guides Quarkus development across REST, GraphQL, WebSockets, CDI, configuration, validation, Hibernate ORM, Panache, Quarkus Data, reactive SQL, MongoDB, Redis, search, caching, Kafka and other messaging, REST and gRPC clients, fault tolerance, scheduling, mail, OIDC, JWT, passkeys, observability, testing, Dev Services, command-line apps, native image, containers, Kubernetes, and tooling. Use when building Quarkus applications, adding endpoints, clients, or consumers, configuring datasources or OIDC, writing tests, debugging build or runtime issues, packaging and deploying, or choosing extensions.
license: MIT
metadata:
  author: b6k-dev
  version: "0.1.0"
---

# Quarkus

Use this as the entrypoint skill for Quarkus work in any kind of project.
Use the decision tree below to find the right module, then read the files that the task needs from `references/<module>/`.

The references are verified against Quarkus 3.40 (LTS). Check the platform version in the build file first. On another version, confirm property names, defaults, and extension names before relying on them.

## Decision Tree

```
What do you need?
├─ Dependency injection (CDI / ArC), application lifecycle
│  └─ dependency-injection
├─ Application configuration (.properties, YAML, profiles, config mapping, secrets)
│  └─ configuration
├─ Threading: blocking or reactive code, Mutiny, virtual threads, context propagation
│  └─ concurrency
├─ REST and HTTP APIs, web
│  ├─ REST endpoints, JSON, multipart, Server-Sent Events, filters, exception mappers
│  │  └─ web-rest
│  ├─ Server settings: ports, TLS registry, CORS, limits, compression, management interface, static files, reactive routes
│  │  └─ web-http
│  ├─ Bean Validation on endpoints, services, and configuration
│  │  └─ validation
│  ├─ WebSocket endpoints and clients
│  │  └─ web-websockets
│  ├─ GraphQL APIs and clients
│  │  └─ web-graphql
│  ├─ OpenAPI documents and Swagger UI
│  │  └─ openapi
│  └─ Templates and server-side rendering (Qute)
│     └─ templates
├─ Databases, ORM, migrations, data access
│  ├─ Datasources, JDBC and reactive drivers, connection pools, transactions
│  │  └─ data-datasources
│  ├─ Standard JPA / Hibernate ORM usage, locking, bulk writes
│  │  └─ data-orm
│  ├─ Panache entities and repositories for simpler CRUD/data access
│  │  └─ data-panache
│  ├─ Quarkus Data: type-safe repositories on Jakarta Data
│  │  └─ quarkus-data
│  ├─ Hibernate Reactive, reactive Panache, reactive SQL clients
│  │  └─ data-reactive
│  ├─ Schema migrations and database evolution with Flyway or Liquibase
│  │  └─ data-migrations
│  ├─ Advanced Hibernate ORM features: multiple persistence units, multitenancy, second-level cache, extension points
│  │  └─ data-orm-advanced
│  ├─ Full-text search with Elasticsearch or OpenSearch
│  │  └─ data-search
│  ├─ MongoDB, with or without Panache
│  │  └─ data-mongodb
│  ├─ Redis as a store, cache backend, or pub/sub
│  │  └─ data-redis
│  └─ Caching method results
│     └─ caching
├─ Event streaming and asynchronous messaging channels
│  ├─ Is the event crossing a service/process boundary?
│  │  └─ YES
│  │     ├─ Kafka: consumers, producers, schema registry, Kafka Streams
│  │     │  └─ messaging-kafka
│  │     ├─ AMQP, RabbitMQ, Pulsar, MQTT, channels and emitters in general
│  │     │  └─ messaging
│  │     └─ A database change and its event must succeed together (outbox)
│  │        └─ messaging
│  └─ NO (in-process only)
│     ├─ Need text addresses with one worker or all listeners, clustering, or event loop delivery
│     │  └─ YES -> vertx-event-bus
│     ├─ Want portability and type safety
│     │  └─ YES -> cdi-events
│     ├─ Want typed signals with request/reply (Quarkus Signals)
│     │  └─ YES -> signals
│     └─ Send live events to many connected clients (SSE, GraphQL subscription, gRPC stream)
│        └─ YES -> concurrency
├─ Communicating with external APIs, communication between services
│  ├─ Need asynchronous delivery, replay, or broker-managed fan-out
│  │  └─ messaging
│  ├─ Need synchronous request/response calls
│  │  └─ service-communication
│  │     ├─ Shared protobuf contract and HTTP/2 streaming fit well
│  │     │  └─ service-communication-grpc
│  │     └─ Standard HTTP/JSON or simpler interoperability matters more
│  │        └─ service-communication-rest
│  ├─ Undo work in several services after a failed step (saga)
│  │  └─ service-communication
│  ├─ Retries, timeouts, circuit breakers, fallbacks, bulkheads, rate limits
│  │  └─ fault-tolerance
│  └─ Sending email
│     └─ mailer
├─ Scheduled jobs, cron expressions, Quartz
│  └─ scheduling
├─ Authentication, authorization, identity providers
│  ├─ Need core Quarkus security concepts, RBAC, built-in auth mechanisms, or custom policies
│  │  └─ security-core
│  ├─ Protect endpoints with OpenID Connect
│  │  ├─ Inbound bearer tokens, browser login redirects, or hybrid OIDC apps
│  │  │  └─ security-oidc
│  │  └─ Outbound token acquisition, refresh, exchange, or propagation to downstream services
│  │     └─ security-oidc-client
│  ├─ Need JWT verification or token building without full OIDC integration
│  │  └─ security-jwt
│  ├─ Need username/password identity stores backed by JPA, JDBC, LDAP, or properties files
│  │  └─ security-identity-providers
│  ├─ Need passkeys or WebAuthn flows
│  │  └─ security-webauthn
│  └─ Need to test secured applications
│     └─ security-testing
├─ Logging, health, metrics, traces
│  ├─ Need help choosing signals, management exposure, or local observability stack
│  │  └─ observability
│  ├─ Logging configuration, JSON logs, MDC, and log shipping
│  │  └─ observability-logging
│  ├─ Liveness/readiness/startup probes and Health UI
│  │  └─ observability-health
│  ├─ Metrics, Micrometer registries, and Prometheus/OTLP export
│  │  └─ observability-metrics
│  └─ Distributed tracing, propagation, and OpenTelemetry
│     └─ observability-tracing
├─ Command-line applications: main methods, arguments, exit codes, Picocli, Aesh
│  └─ command-mode
├─ Native image, jars, containers, deployment
│  ├─ Need help choosing between native, jar, and container packaging
│  │  └─ native-and-packaging
│  ├─ Need a native build, closed-world metadata, native SSL, or native-only runtime behavior
│  │  └─ native-image
│  ├─ Need JVM artifact shape decisions: `fast-jar`, `uber-jar`, `mutable-jar`, AOT cache, jlink, or re-augmentation
│  │  └─ packaging-jars
│  ├─ Need container image packaging: Jib, Docker, Podman, OpenShift, Buildpacks, tags, push, or base images
│  │  └─ packaging-containers
│  └─ Need Kubernetes or OpenShift manifests, config from the cluster, or the Kubernetes client
│     └─ kubernetes
├─ Testing
│  ├─ `@QuarkusTest`, test profiles, mocks, component and integration tests, continuous testing, coverage
│  │  └─ testing
│  └─ Tests for one feature
│     └─ The feature module: its `testing.md`, or the test pattern in its `patterns.md` (security: `security-testing`)
└─ Dev mode, CLI, build plugins
   ├─ Create, run, extend, and update projects with the CLI, Maven, or Gradle
   │  └─ tooling
   └─ Databases, brokers, and other services started automatically in dev and test, Compose, Dev UI, Dev MCP
      └─ dev-services
```

## Files to read

| Task | Files in the module |
|------|---------------------|
| Set up a project or configure a feature | `README.md`, `configuration.md` |
| Implement a feature | `README.md`, `api.md`, `patterns.md` |
| Find the cause of an error | `gotchas.md` |
| Write tests | `testing.md` if the module has one, otherwise `patterns.md`, plus the `testing` module |

`service-communication`, `observability`, and `native-and-packaging` help you choose. Start with their `README.md`.

## Names that changed

Older code and articles use names that do not work anymore, or only with a warning. `quarkus update` replaces many of them. A project on an older platform version can still need the older name.

| Older name | Current name |
|------------|--------------|
| `quarkus-resteasy-reactive*`, `quarkus-rest-client-reactive*` | `quarkus-rest*`, `quarkus-rest-client*` |
| `quarkus-smallrye-reactive-messaging*` | `quarkus-messaging*` |
| `quarkus-oidc-client-reactive-filter`, `quarkus-oidc-token-propagation-reactive` | `quarkus-rest-client-oidc-filter`, `quarkus-rest-client-oidc-token-propagation` |
| `quarkus-csrf-reactive`, `quarkus-vertx-web` | `quarkus-rest-csrf`, `quarkus-reactive-routes` |
| `quarkus-opentelemetry-exporter-otlp`, `quarkus-smallrye-opentracing` | `quarkus-opentelemetry` |
| `quarkus-smallrye-metrics` | `quarkus-micrometer-registry-prometheus` |
| `quarkus-junit5`, `quarkus-junit5-mockito` | `quarkus-junit`, `quarkus-junit-mockito` |
| `quarkus.http.cors=true` | `quarkus.http.cors.enabled=true` |
| `quarkus.datasource.devservices=false` | `quarkus.datasource.devservices.enabled=false` |
| `quarkus.hibernate-orm.database.generation` | `quarkus.hibernate-orm.schema-management.strategy` |
| `quarkus.package.type` | `quarkus.package.jar.type`, `quarkus.native.enabled` |
| `quarkus.log.console.json` | `quarkus.log.console.json.enabled` |
| `quarkus.resteasy-reactive.*`, `quarkus.opentelemetry.*` | `quarkus.rest.*`, `quarkus.otel.*` |
| `quarkus.http.ssl.certificate.file`, `quarkus.http.ssl.certificate.key-file` | `quarkus.tls.key-store.pem.*`, see `web-http` |
| `quarkus.kubernetes.expose`, `quarkus.openshift.expose` | `quarkus.kubernetes.ingress.expose`, `quarkus.openshift.route.expose` |
| `javax.*` packages of Jakarta EE | `jakarta.*` |
| `@NativeImageTest` | `@QuarkusIntegrationTest` |
| `io.quarkus.test.junit.mockito.InjectMock` | `io.quarkus.test.InjectMock` |
| `io.quarkus.arc.config.ConfigProperties` | `io.smallrye.config.ConfigMapping` |
| `@ReactiveTransactional` | `@WithTransaction` |

- A removed extension name fails the build with `'dependencies.dependency.version' for io.quarkus:<name>:jar is missing`.
- A removed property is only ignored, and the log shows `Unrecognized configuration key`. Treat this warning as an error.

## Not covered

Extension development, Kotlin, the Spring compatibility extensions, serverless functions (AWS Lambda, Azure Functions, Google Cloud Functions, Funqy), the Infinispan client, and JReleaser. For these, read the official guides at https://quarkus.io/guides/ and select the version of the project there.

## General guidelines 

- Quarkus resolves much of its framework wiring at build time, so expect many integration mistakes to fail during build or startup rather than deep at runtime.
- Align all extension versions through the Quarkus platform BOM.
- Start with the smallest extension set, then add only what the feature needs.
- Never skip writing high-level integration tests and prefer them opposed to unit testing individual components. Only write unit tests when they are actually beneficial, e.g. implementing methods with complex logic
