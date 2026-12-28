# Quarkus Data Hibernate Reference

Use this module when the task is about Quarkus Data Hibernate: Jakarta Data `@Repository` interfaces for plain entities, entities that extend `io.quarkus.data.hibernate.ManagedEntity` or `RecordEntity` with a nested repository, the generated `Cat_` metamodel, or Jakarta Data `PageRequest` and `Order` parameters on REST endpoints.

## Overview

- Extension `quarkus-data-hibernate`, package `io.quarkus.data.hibernate`. Maturity: **Experimental**, so class, package, and module names may change. For code that must stay stable, use classic Panache ([../data-panache/README.md](../data-panache/README.md)) or plain Hibernate ORM ([../data-orm/README.md](../data-orm/README.md)).
- You write entities and repository interfaces. A build-time annotation processor (`quarkus-data-processor`) generates the repository implementations and the metamodel.
- A base type for the entity is optional. A Jakarta Data `@Repository` interface also works with a plain `@Entity` class.
- Two session models: managed (`ManagedEntity`, changes are flushed automatically) and stateless (`RecordEntity`, you call `insert()` and `update()` yourself).
- Repository query methods are checked at build time: HQL field paths and `@Find` parameter names.
- Built on Hibernate ORM. Classic Panache is a different API in a different package; see [gotchas.md](./gotchas.md) before you mix them.

## When it fits

- New Hibernate ORM code where generated finder methods replace hand-written query helpers.
- Stateless entities where every write must be explicit.
- Jakarta Data repositories (`jakarta.data.repository`) and Jakarta Data paging and sorting in REST endpoints.

## Scope boundaries

- Classic Panache (`PanacheEntity`, `PanacheRepository`, `io.quarkus.hibernate.orm.panache`) is covered in [../data-panache/README.md](../data-panache/README.md).
- Plain Hibernate ORM mapping, `EntityManager`, and `Session` are covered in [../data-orm/README.md](../data-orm/README.md).
- Several persistence units and named datasources are covered in [../data-orm-advanced/README.md](../data-orm-advanced/README.md).
- Reactive operations (`Uni`, `@WithTransaction`, Hibernate Reactive setup) are covered in [../data-reactive/README.md](../data-reactive/README.md). This module shows only the reactive base types.
- Datasource and pool configuration is covered in [../data-datasources/README.md](../data-datasources/README.md).

## Quick Routing

1. Dependencies, entity base types, repositories, query annotations, metamodel, pagination, REST parameters -> `api.md`
2. Datasource and schema-management properties -> `configuration.md`
3. Entity and repository setup, stateless entities, paginated endpoints, migration from classic Panache -> `patterns.md`
4. Import mix-ups, missing generated code, transaction and flush traps -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Dependencies, entity base types, repositories, query methods, metamodel, pagination, REST parameters
- [configuration.md](./configuration.md) - Datasource and schema settings used with this extension
- [patterns.md](./patterns.md) - Entity and repository setup, stateless entities, paginated REST lists, migration from classic Panache
- [gotchas.md](./gotchas.md) - Import mix-ups, generated-code failures, transaction and pagination traps

## See Also

- [../data-panache/README.md](../data-panache/README.md) - Classic Panache on Hibernate ORM, the API this module's imports are most often confused with
- [../data-orm/README.md](../data-orm/README.md) - Plain Hibernate ORM mapping and sessions underneath both
- [../data-orm-advanced/README.md](../data-orm-advanced/README.md) - Several persistence units, named datasources, and multitenancy
- [../data-reactive/README.md](../data-reactive/README.md) - Reactive entities, repositories, and transactions in depth
- [../data-datasources/README.md](../data-datasources/README.md) - Datasource, pool, and transaction configuration
- [../web-rest/README.md](../web-rest/README.md) - Jakarta REST endpoints that receive the paging and sorting parameters
