# Datasources and Transactions Reference

Use this module when the task involves JDBC datasources, Agroal connection pools, named datasources, datasource activation, XA or JTA transactions, `@Transactional`, `QuarkusTransaction`, transaction configuration, transaction-scoped beans, transaction recovery, credential providers, or database Dev Services.

## Overview

Quarkus configures JDBC and reactive datasources through one `quarkus.datasource.*` model.

- JDBC datasources use Agroal (`quarkus-agroal`) for connection pooling, plus a Quarkus JDBC driver extension for the database.
- Transactions use the Narayana JTA transaction manager (`quarkus-narayana-jta`), which `quarkus-agroal` brings with it.
- Named datasources use the same properties under `quarkus.datasource.<name>.*` and inject with `@io.quarkus.agroal.DataSource("<name>")`.
- Pool timeouts and transaction timeouts are separate settings.
- Dev Services start a database in dev and test mode for every datasource without a URL.

## Scope

This module covers:

- JDBC driver extensions, `db-kind`, JDBC URLs, and custom JDBC drivers.
- Default and named datasources, `AgroalDataSource`, activation and deactivation.
- Pool sizing, validation, leak detection, read-only pools, health, and metrics.
- Credentials providers and time-limited credentials.
- Database Dev Services setup, disabling, and in-memory testing.
- JTA transaction boundaries, `@Transactional`, `QuarkusTransaction`, timeouts, XA, transaction synchronization, recovery, and the transaction object store.

Not covered here:

- Entities, `EntityManager`, and Hibernate ORM persistence units -> use `data-orm`.
- Reactive SQL clients and reactive datasource details -> use `data-reactive`.
- Schema migrations with Flyway or Liquibase -> use `data-migrations`.
- General Dev Services behavior and Compose Dev Services -> use `dev-services`.
- Narayana LRA (`quarkus-narayana-lra`) is a separate long-running-action extension with its own coordinator configuration and is not covered here.

## Quick Routing

1. Dependencies, datasource injection, activation, and transaction APIs -> `api.md`
2. Property tables, defaults, pool, Dev Services, and transaction-manager settings -> `configuration.md`
3. Common setups and task recipes -> `patterns.md`
4. Symptoms, causes, and fixes -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Driver dependencies, datasource runtime API, and transaction APIs
- [configuration.md](./configuration.md) - High-value datasource, pool, Dev Services, and transaction properties
- [patterns.md](./patterns.md) - Datasource, XA, credentials, Dev Services, and transaction recipes
- [gotchas.md](./gotchas.md) - Common datasource and transaction pitfalls

## See Also

- [../data-orm/README.md](../data-orm/README.md) - Hibernate ORM entities and persistence units that consume a JDBC datasource
- [../data-reactive/README.md](../data-reactive/README.md) - Reactive SQL clients and reactive datasource configuration
- [../data-migrations/README.md](../data-migrations/README.md) - Flyway and Liquibase migrations for the configured datasource
- [../dev-services/README.md](../dev-services/README.md) - Dev Services overview, Compose Dev Services, and container reuse behavior
- [../configuration/README.md](../configuration/README.md) - Profiles, runtime versus build-time properties, and configuration sources
- [../observability-health/README.md](../observability-health/README.md) - Health endpoint details for the datasource readiness check
- [../observability-metrics/README.md](../observability-metrics/README.md) - Metrics endpoint and Micrometer integration
