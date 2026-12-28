# Quarkus Reactive Data Reference

Use this module when the task is about non-blocking relational access in Quarkus: Hibernate Reactive, reactive Panache, reactive SQL clients, reactive datasources, or using Hibernate ORM and Hibernate Reactive in the same application.

## Overview

- Hibernate Reactive is a reactive API for Hibernate ORM on non-blocking database drivers. It keeps Jakarta Persistence mapping annotations but uses reactive sessions instead of blocking sessions.
- Hibernate Reactive is considered preview: backward compatibility and ecosystem presence are not guaranteed, and configuration or APIs may change.
- It targets reactive high-concurrency use cases. It is not a replacement for Hibernate ORM, and Quarkus REST works with blocking Hibernate ORM too. Choose Hibernate ORM when high concurrency is not a requirement or the team is not comfortable with reactive code.
- `quarkus-hibernate-reactive-panache` adds active-record entities (`PanacheEntity`) and repositories (`PanacheRepository`) whose operations return `Uni`.
- The reactive SQL clients provide Mutiny wrappers around Vert.x SQL pools for direct SQL and full driver control.

## Choose the access layer

| Need | Use |
|------|-----|
| Mapped entities, relationships, HQL, and persistence context | Hibernate Reactive, optionally with reactive Panache |
| Direct SQL, batches, pipelining, or low-overhead row mapping | Reactive SQL client `Pool` |
| Blocking ORM with simple web endpoints | Hibernate ORM, covered by `data-orm` and `data-panache` |
| Reactive REST with Hibernate ORM | Supported; Hibernate Reactive is not required |

## Scope boundaries

- Mutiny composition, event loops, worker threads, and context propagation belong to [../concurrency/README.md](../concurrency/README.md).
- Blocking JDBC datasources, Agroal connection pools, and JTA transactions belong to [../data-datasources/README.md](../data-datasources/README.md).
- Classic blocking ORM and Panache belong to [../data-orm/README.md](../data-orm/README.md) and [../data-panache/README.md](../data-panache/README.md).
- Schema migration tooling belongs to [../data-migrations/README.md](../data-migrations/README.md).

## Quick Routing

1. Dependencies, `Mutiny.SessionFactory`, sessions, reactive Panache, SQL clients, row mapping, transactions, batches, pipelining, and ORM coexistence -> `api.md`
2. Reactive datasource URLs, pool settings, persistence unit switches, named datasources, and Unix sockets -> `configuration.md`
3. REST services, Panache transactions, DTO projections, SQL CRUD, and pipelined queries -> `patterns.md`
4. Symptoms for sessions, lazy loading, mixing transaction styles, ORM coexistence, and SQL clients -> `gotchas.md`
5. Reactive test dependencies, `@RunOnVertxContext`, `UniAsserter`, `TransactionalUniAsserter`, and rollbacks -> `testing.md`

## In This Reference

- [api.md](./api.md) - Hibernate Reactive, reactive Panache, and reactive SQL client APIs
- [configuration.md](./configuration.md) - Reactive datasource, pool, persistence unit, and URL settings
- [patterns.md](./patterns.md) - Task-shaped reactive persistence recipes
- [gotchas.md](./gotchas.md) - Symptom-driven failure tables
- [testing.md](./testing.md) - Testing reactive persistence with Vert.x context assertions

## See Also

- [../data-orm/README.md](../data-orm/README.md) - Base Hibernate ORM mapping and configuration shared by Hibernate Reactive
- [../data-panache/README.md](../data-panache/README.md) - Classic blocking Panache with the same active-record and repository patterns
- [../data-datasources/README.md](../data-datasources/README.md) - Datasource and JDBC pool configuration that reactive datasources sit beside
- [../concurrency/README.md](../concurrency/README.md) - Mutiny, event loop, worker thread, and Vert.x context fundamentals
- [../data-migrations/README.md](../data-migrations/README.md) - Flyway and Liquibase schema management for reactive applications
- [../web-rest/README.md](../web-rest/README.md) - Quarkus REST endpoints that consume `Uni` and `Multi`
- [../testing/README.md](../testing/README.md) - General Quarkus testing concepts and test resources
