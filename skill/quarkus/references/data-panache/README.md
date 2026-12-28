# Data Panache Reference

Use this module when the task is about classic Quarkus Panache on top of Hibernate ORM: `PanacheEntity`, `PanacheRepository`, active record, repository-style data access, simplified HQL, paging, projections, filters, or Panache-specific mocking.

## Overview

Classic Panache reduces common ORM boilerplate while still using Hibernate ORM underneath. This module covers the API in `io.quarkus.hibernate.orm.panache` from the `quarkus-hibernate-orm-panache` extension.

- Use `PanacheEntity` for the active record style with built-in `id` and static query helpers.
- Use `PanacheEntityBase` when you want Panache helpers but need your own ID mapping.
- Use `PanacheRepository<T>` or `PanacheRepositoryBase<T, ID>` when you prefer injected repositories over static entity methods.
- Use Panache query helpers for common CRUD, simplified HQL fragments, sorting, paging, projections, filters, and locking.

## Choose the data access style

- `data-panache` (this module, `quarkus-hibernate-orm-panache`): Hibernate ORM with Panache active record or repositories, simplified HQL, and Panache paging, projections, and mocking.
- [data-orm](../data-orm/README.md): plain Hibernate ORM and JPA with `EntityManager`, without Panache base classes or helpers.
- [quarkus-data](../quarkus-data/README.md) (`quarkus-data-hibernate`): experimental. It provides managed and stateless entities and repositories, including Jakarta Data repositories. Early feedback is requested. There is no guarantee of stability or long-term presence, and API, package, or module names may change. Choose it only when you want that API.
- [data-reactive](../data-reactive/README.md): Hibernate Reactive and reactive Panache, for non-blocking database access.

## When Panache is a good fit

- Most persistence work is straightforward CRUD or filtered lookup.
- You want less repository and DAO boilerplate.
- You want query helpers close to the entity or repository code.
- You still want full Hibernate ORM behavior when needed.

## Scope boundaries

- This module covers the classic Panache programming model and Panache-specific APIs.
- It does not re-explain basic JPA mapping, datasource setup, or advanced persistence unit design in depth.
- Panache still depends on normal Hibernate ORM concepts: entities, transactions, flush, locking, and HQL.

## Quick Routing

1. Core Panache types, query helpers, paging, projections, filters, and locking -> `api.md`
2. Config inherited from Hibernate ORM and datasource setup -> `configuration.md`
3. CRUD, REST, paging, projection, and testing workflows -> `patterns.md`
4. Common Panache pitfalls -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Panache types, query helpers, paging, sorting, projections, flushing, locking
- [configuration.md](./configuration.md) - High-value Hibernate ORM settings that affect Panache
- [patterns.md](./patterns.md) - Repeatable CRUD, REST, paging, projection, and test workflows
- [gotchas.md](./gotchas.md) - Panache-specific pitfalls and limits

## See Also

- [../data-orm/README.md](../data-orm/README.md) - Base Hibernate ORM concepts, entities, and transactions Panache builds on
- [../data-orm-advanced/README.md](../data-orm-advanced/README.md) - Multiple persistence units, multitenancy, and caching
- [../data-datasources/README.md](../data-datasources/README.md) - Datasource, pool, and JTA transaction configuration
- [../web-rest/README.md](../web-rest/README.md) - REST endpoints and generated REST resources for Panache
- [../dependency-injection/README.md](../dependency-injection/README.md) - CDI scopes and injection patterns for repositories
- [../quarkus-data/README.md](../quarkus-data/README.md) - Type-safe repositories with Jakarta Data and Panache Next
- [../data-reactive/README.md](../data-reactive/README.md) - Reactive Panache on Hibernate Reactive
