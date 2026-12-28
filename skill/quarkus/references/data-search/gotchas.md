# Quarkus Data Search Gotchas

Common Hibernate Search and Elasticsearch pitfalls, symptoms, and fixes.

## Startup

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Build fails: `ConfigurationException: The Elasticsearch version needs to be defined via properties: quarkus.hibernate-search-orm.elasticsearch.version` | `version` is not set | Set `quarkus.hibernate-search-orm.elasticsearch.version`, for example `9.4` or `opensearch:2` |
| `HSEARCH400597: Missing or imprecise Elasticsearch version` when version checks are off | `version-check.enabled=false` needs the version with at least `x.y` precision | Set `version=9.4` (or `opensearch:2.11`), not `9` |
| `HSEARCH000520` with `HSEARCH400559: Unexpected Elasticsearch version running on the cluster` | `version` does not match the server. The distribution and the major must match | Set `version` to the running server's major. For OpenSearch, use the `opensearch:` prefix. An `x.y` with the wrong minor also fails |
| `NoClassDefFoundError: io/vertx/core/Handler` at startup | No Vert.x classes on the classpath | Add an HTTP extension such as `quarkus-rest` |
| `HSEARCH800042: Cannot customize the indexing plan synchronization strategy` | `indexing.plan.synchronization.strategy` is set while `coordination.strategy=outbox-polling` | Remove the synchronization property. Outbox polling always indexes asynchronously |
| `HSEARCH000520` with `Validation of the existing index ... failed` after an analyzer, field, or alias change | `create-or-validate` (the default outside Dev Services) validates the existing index and does not change it | Rebuild the index (see `patterns.md`) or set `schema-management.strategy=drop-and-create` in dev and test |

## Connection and clusters

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `SearchException` with `HSEARCH400007: Elasticsearch request failed: Connect to ... failed: Connection refused` | Nothing listens on the configured host | Start the cluster, correct `hosts`, or use the offline settings in `configuration.md` |
| `HSEARCH400007: Elasticsearch request failed: Connection refused` at startup in dev or test, on a host you did not expect | `hosts` is set without a profile, so Dev Services do not start and the application connects to that host | Put `hosts` under `%prod.` (see `configuration.md`) |
| Client requests fail with HTTP 406 `Content-Type header [application/vnd.elasticsearch+json; compatible-with=9] is not supported` | The Java client targets Elasticsearch, and the server is OpenSearch | Use `Rest5Client` for OpenSearch |
| Startup logs a warning about credentials over HTTP | `protocol` is `http` while a username, password, or API key is set | Set `protocol=https` in the same profile as the credentials |
| `ConfigurationException` about username and API key | Both `username` and `api-key` are set on the low-level client | Keep one authentication method |

## Dev Services

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| No Elasticsearch container starts in dev mode or tests | `hosts` is set in a profile that dev and test use, Hibernate Search is inactive, or the persistence unit is not the default. Dev Services start only for the default persistence unit and backend | Put `hosts` under `%prod.`, and keep the default persistence unit |
| The container runs a different version than `version` says | Dev Services use the Quarkus default image (see `configuration.md`), not a version derived from `version`. A mismatch fails with `HSEARCH400559` | Pin the image with `quarkus.elasticsearch.devservices.image-name` |
| Indexed data is gone after every restart in dev or tests | The default for Dev Services is `drop-and-create-and-drop`, which drops indexes on shutdown | Expected. Set `schema-management.strategy` explicitly if the data must survive |
| An old index with stale data is found in a new test run | Testcontainers reuse is enabled, so the container and its data are kept | Disable reuse for the application with `quarkus.elasticsearch.devservices.reuse=false`, or turn off `testcontainers.reuse.enable` |

## Indexing and search

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| A saved entity is not in the search results in the next statement | The default `write-sync` does not wait for the index to make the change searchable | Use `sync` in tests. In production, accept the delay or use a read-after-write design |
| Rows imported with SQL or `import.sql` never show up in search | Hibernate Search only indexes changes made through the ORM session | Run `massIndexer(...).startAndWait()` after the import |
| `searchSession.indexingPlan()` calls index nothing, and no error is thrown | Outside a transaction the plan is not applied | Call `addOrUpdate` and `delete` inside a `@Transactional` method |
| `LazyInitializationException` when reading an association of a search hit outside a transaction | Hits are detached from the session when the search returns. Loading an association needs an open session | Read the association inside a `@Transactional` method, or select only the fields you need with a projection |
| Compile error: `sortable` is not an attribute of `@FullTextField` | `@FullTextField` has no `sortable` attribute | Add a `@KeywordField` with `sortable = Sortable.YES` and a normalizer, and sort on that |
| After a rebuild, only one tenant finds its data | `searchSession.schemaManager().dropAndCreate()` empties the index for all tenants, and `searchSession.massIndexer(...)` fills it for the current one | Rebuild through `SearchMapping` (see [patterns.md](./patterns.md#pattern-search-and-reindex-with-several-tenants)) |
| `HSEARCH800054: Cannot determine the set of all possible tenant identifiers` | A mass indexer for all tenants runs, and the tenants are not listed | Set `quarkus.hibernate-search-orm.multi-tenancy.tenant-ids` |
| `HSEARCH700160: Requesting a schema drop-create on start is not allowed when multitenancy is enabled` | `dropAndCreateSchemaOnStart(true)` on the mass indexer of one tenant | Call `schemaManager().dropAndCreate()` on the scope first, then index all tenants |
| Search results lag 1 to 2 seconds behind writes | Outbox polling indexes in a background processor | Expected. Poll or wait in tests |

## Reindex endpoint

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `curl -d '{...}'` returns HTTP 406 | `curl -d` sends `application/x-www-form-urlencoded`, and the endpoint accepts `application/json` only | Add `-H 'Content-Type: application/json'` |
| `GET` returns HTTP 406 | The endpoint accepts `POST` only | Use `POST` |

## Scope limits

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| AWS-hosted Elasticsearch rejects unsigned requests | The cluster requires SigV4 request signing, which is not part of the Quarkus platform | Add the Quarkiverse extension for Hibernate Search with AWS |

## See Also

- [../dev-services/README.md](../dev-services/README.md) - Dev Services behavior shared with other services
- [../testing/README.md](../testing/README.md) - test profiles and running Dev Services in tests
