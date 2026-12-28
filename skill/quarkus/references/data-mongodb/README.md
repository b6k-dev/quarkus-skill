# Quarkus MongoDB Reference

Use this module when the task is about MongoDB in Quarkus: the MongoDB client (blocking or reactive), named clients, POJO mapping, MongoDB with Panache, MongoDB transactions, Dev Services for MongoDB, or Liquibase MongoDB migrations.

## Overview

- `quarkus-mongodb-client` injects the MongoDB driver `MongoClient` or the Mutiny-based `ReactiveMongoClient`.
- `quarkus-mongodb-panache` adds active-record entities (`PanacheMongoEntity`) and repositories (`PanacheMongoRepository`) on top of the client. It brings the client with it.
- Reactive variants (`ReactivePanacheMongoEntity`, `ReactivePanacheMongoRepository`) return `Uni` and `Multi`.
- `quarkus-liquibase-mongodb` applies changelogs for collections, indexes, and seed documents.

## When to use which

| Need | Use |
|------|-----|
| Custom documents, aggregations, or full driver control | Client only |
| Entities with CRUD and simple queries | Panache active record or repository |
| Non-blocking endpoints and services | Reactive client or reactive Panache |
| Schema, index, and seed data management | `quarkus-liquibase-mongodb` |

## Scope boundaries

- Relational Panache and Hibernate ORM belong to [../data-panache/README.md](../data-panache/README.md) and [../data-orm/README.md](../data-orm/README.md).
- SQL migrations belong to [../data-migrations/README.md](../data-migrations/README.md).
- Dev Services behavior shared by all extensions belongs to [../dev-services/README.md](../dev-services/README.md).

## Quick Routing

1. Dependencies, client injection, named and reactive clients, POJO mapping, entities, queries, transactions -> `api.md`
2. Connection, credentials, TLS, Dev Services, health, metrics, tracing, Liquibase properties -> `configuration.md`
3. REST resources, paging, projections, transactions, multi-database, changelogs -> `patterns.md`
4. Mocking repositories and active-record entities in tests -> `testing.md`
5. Symptoms such as codec errors, empty queries, rolled-back writes, and startup failures -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - clients, POJO mapping, Panache entities and repositories, PanacheQL, transactions, Liquibase factory
- [configuration.md](./configuration.md) - connection, TLS, Dev Services, observability, Liquibase properties
- [patterns.md](./patterns.md) - REST resources, transactions, named clients, tenancy, changelogs
- [testing.md](./testing.md) - test dependencies and mocking with `@InjectMock` and `PanacheMock`
- [gotchas.md](./gotchas.md) - symptom tables for startup, mapping, queries, transactions, tenancy, and tests

## See Also

- [../data-panache/README.md](../data-panache/README.md) - relational Panache uses the same active-record and repository model
- [../data-migrations/README.md](../data-migrations/README.md) - SQL migrations and Liquibase concepts
- [../dependency-injection/README.md](../dependency-injection/README.md) - scopes and qualifiers used by clients and resolvers
- [../observability-health/README.md](../observability-health/README.md) - readiness checks for MongoDB
- [../data-orm/README.md](../data-orm/README.md) - Relational persistence with Hibernate ORM
- [../dev-services/README.md](../dev-services/README.md) - Dev Services behavior shared by all extensions
