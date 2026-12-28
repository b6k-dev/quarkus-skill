# Data Search

Use this module when the task involves Hibernate Search with Elasticsearch or OpenSearch, or the Elasticsearch low-level REST client or Java client in a Quarkus application.

## Overview

- Hibernate Search keeps an Elasticsearch or OpenSearch index in sync with ORM entities and runs full-text queries through `SearchSession`.
- The Elasticsearch clients (`quarkus-elasticsearch-rest-client`, `quarkus-elasticsearch-java-client`) send raw requests or typed calls without Hibernate Search.
- Mapping, sessions, and transactions for the ORM entities are in `../data-orm/README.md`.

## Guidelines

Choose the extension first:

- Index ORM entities automatically: `quarkus-hibernate-search-orm-elasticsearch` (stable).
- Several application nodes write to one database and share the index: add `quarkus-hibernate-search-orm-outbox-polling` (preview).
- Index entities that do not come from the ORM: `quarkus-hibernate-search-standalone-elasticsearch` (preview). It cannot be combined with the ORM extension in one application.
- Raw HTTP requests: `quarkus-elasticsearch-rest-client` (stable). It injects `Rest5Client`.
- Typed client calls: `quarkus-elasticsearch-java-client` (preview). It targets Elasticsearch and fails against OpenSearch.

## Scope Boundaries

- Entity mapping, `@Entity`, and transactions belong to `data-orm`.
- The Lucene backend is not supported by Quarkus.
- AWS request signing needs a separate Quarkiverse extension, so this module does not cover it.

## Quick Routing

1. Entity annotations, analyzers, search DSL, mass indexing, clients -> `api.md`
2. Hosts, versions, schema strategy, Dev Services, timeouts -> `configuration.md`
3. Reindexing, several tenants, outbox coordination, offline startup, management endpoint -> `patterns.md`
4. Startup errors, connection errors, stale or missing results -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Entity mapping, search DSL, mass indexing, and the Elasticsearch clients
- [configuration.md](./configuration.md) - Hibernate Search and client properties, Dev Services, and profile snippets
- [patterns.md](./patterns.md) - Reindexing, outbox coordination, offline startup, and the reindex endpoint
- [gotchas.md](./gotchas.md) - Startup failures, client errors, Dev Services behavior, and stale results

## See Also

- [../data-orm/README.md](../data-orm/README.md) - ORM entities, sessions, and transactions that drive indexing
- [../data-orm-advanced/README.md](../data-orm-advanced/README.md) - Multitenancy, which also separates the search results
- [../dev-services/README.md](../dev-services/README.md) - How Dev Services start the cluster in dev mode and tests
- [../testing/README.md](../testing/README.md) - Testing indexed entities with `sync` and Dev Services
- [../observability-health/README.md](../observability-health/README.md) - Readiness checks for the Elasticsearch connection
