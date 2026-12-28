# Advanced ORM Reference

Use this module when Hibernate ORM work in Quarkus goes beyond normal entity mapping and transactions.

## Prerequisite

Read `../data-orm/README.md` first for the baseline ORM model, default datasource behavior, and day-1 entity usage.

## Overview

- A persistence unit binds entity packages to one datasource. An application can have several named units, and each can be active or inactive at runtime.
- Multitenancy isolates tenants by database, by schema, or by a tenant column.
- CDI beans with `@PersistenceUnitExtension` add tenant resolvers, interceptors, statement inspectors, functions, and types to a unit.
- The second-level cache is local to one application instance.

## Use This Module For

- `@PersistenceUnit` injection, package attachment, and named persistence units
- `@PersistenceUnitExtension` customizations such as interceptors, statement inspectors, function/type contributors, and format mappers
- Runtime activation or deactivation of persistence units
- Schema, database, or discriminator multitenancy
- `persistence.xml`, `orm.xml`, or `hbm.xml` integration
- Offline startup when the database is not reachable during application boot
- Second-level cache and Envers or Spatial setup

## Do Not Start Here For

- Basic entity mapping, transactions, and single-datasource ORM setup
- Datasource pools, named datasources, and transaction configuration
- Panache-first CRUD usage
- Static metamodel and Jakarta Data repositories
- Migration tooling except where it is required by multitenancy or offline startup

## Quick Routing

1. Injection points, tenant resolvers, extension SPI types, interceptors -> `api.md`
2. Named persistence unit keys, active flags, multitenancy, cache, offline startup -> `configuration.md`
3. Complete setups for several units, tenant schemas, tenant databases, and jobs per tenant -> `patterns.md`
4. Startup failures, ambiguous or inactive units, and tenant resolver errors -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Advanced runtime APIs, qualifiers, and extension points
- [configuration.md](./configuration.md) - Selected high-value advanced Hibernate ORM properties
- [patterns.md](./patterns.md) - Repeatable multi-unit, multitenant, and extension integration patterns
- [gotchas.md](./gotchas.md) - Common advanced ORM failures and Quarkus-specific limits

## See Also

- [../data-orm/README.md](../data-orm/README.md) - Base Hibernate ORM concepts and defaults
- [../data-datasources/README.md](../data-datasources/README.md) - Datasource settings, named datasources, and transactions
- [../quarkus-data/README.md](../quarkus-data/README.md) - Static metamodel and Jakarta Data repositories
- [../data-migrations/README.md](../data-migrations/README.md) - Flyway companion for startup and tenant schema control
- [../dependency-injection/README.md](../dependency-injection/README.md) - CDI qualifiers, producers, and dynamic lookup patterns
