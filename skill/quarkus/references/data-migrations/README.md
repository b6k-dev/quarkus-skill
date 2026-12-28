# Data Migrations Reference

Use this module when the task is about schema evolution in Quarkus with Flyway or Liquibase: migration setup, versioned SQL files or change logs, startup migration, baseline and repair, contexts and labels, or moving from Hibernate-managed schema creation to managed migrations.

## Overview

Quarkus integrates Flyway and Liquibase as first-class extensions and wires both to the configured datasource.

- Flyway tracks applied migrations in a schema history table (`flyway_schema_history` by default) and reads versioned and repeatable SQL (or Java) migrations from `db/migration` by default.
- Liquibase tracks executed changeSets in its change log tables (`DATABASECHANGELOG` and `DATABASECHANGELOGLOCK` by default) and reads a change log at `db/changeLog.xml` by default, in XML, YAML, JSON, or SQL format.
- Both can run migrations automatically at startup or be invoked programmatically.
- Named datasources use the same model with datasource-specific property prefixes; both tools are configured for every datasource by default.
- Both rely on a JDBC datasource and can be externalized as Kubernetes initialization tasks.

## Choosing between Flyway and Liquibase

- Choose Flyway for versioned SQL migration files with `V`/`R` naming, SQL or Java migrations, and a repair flow.
- Choose Liquibase for change log files in XML, YAML, JSON, or SQL, changeSet contexts and labels, and change-log parameters.
- Both support startup migration, validation, named datasources, and programmatic execution; the choice is mainly file format and change selection model.

## General guidelines

- Treat applied migrations and changeSets as append-only once applied anywhere shared.
- Prefer versioned forward-only migrations for schema evolution; review repeatable migrations and contexts carefully.
- Use Liquibase contexts and labels to select changeSets per environment.
- Keep Hibernate schema generation for prototyping, then switch production-facing environments to managed migrations (Flyway or Liquibase).
- Use profiles to separate dev conveniences such as `clean-at-start` from production behavior.

## Scope split

- This module covers schema lifecycle and migration execution for Flyway and Liquibase.
- For Liquibase MongoDB use [../data-mongodb/README.md](../data-mongodb/README.md).
- For entity mapping and persistence behavior use [../data-orm/README.md](../data-orm/README.md).
- For Panache APIs use [../data-panache/README.md](../data-panache/README.md).
- For Kubernetes init task details use [../kubernetes/README.md](../kubernetes/README.md).

## Quick Routing

1. Dependencies, migration naming, change log format, `Flyway` and `LiquibaseFactory` injection, customizers -> `api.md`
2. Startup, baseline, validation, repair, contexts, labels, and datasource-specific properties -> `configuration.md`
3. Dev-to-prod workflows and rollout patterns -> `patterns.md`
4. Common migration failures and safety rules -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Runtime Flyway and Liquibase entry points and file conventions
- [configuration.md](./configuration.md) - High-value Flyway and Liquibase settings
- [patterns.md](./patterns.md) - Repeatable migration workflows
- [gotchas.md](./gotchas.md) - Common pitfalls and recovery guidance

## See Also

- [../data-orm/README.md](../data-orm/README.md) - ORM schema-management context and the handoff to managed migrations
- [../data-panache/README.md](../data-panache/README.md) - Panache applications use the same migration strategy underneath
- [../configuration/README.md](../configuration/README.md) - Profiles and environment-specific configuration overrides
- [../data-datasources/README.md](../data-datasources/README.md) - JDBC datasource setup and named or inactive datasources
- [../data-mongodb/README.md](../data-mongodb/README.md) - Liquibase MongoDB
- [../kubernetes/README.md](../kubernetes/README.md) - Kubernetes initialization tasks and generated manifests
