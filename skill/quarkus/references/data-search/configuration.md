# Quarkus Data Search Configuration Reference

Use this file for Hibernate Search ORM properties, the Elasticsearch client properties, and Dev Services for Elasticsearch.

## High-value properties

Hibernate Search ORM (`quarkus-hibernate-search-orm-elasticsearch`):

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.hibernate-search-orm.elasticsearch.version` | - | Required at build time: the build fails without it. Set the server's major, or `x.y` for `version-check.enabled=false` (build time) |
| `quarkus.hibernate-search-orm.elasticsearch.hosts` | `localhost:9200` | Pointing at the cluster |
| `quarkus.hibernate-search-orm.elasticsearch.protocol` | `http` | Using TLS (`https`) |
| `quarkus.hibernate-search-orm.elasticsearch.username` | - | Basic authentication |
| `quarkus.hibernate-search-orm.elasticsearch.password` | - | Basic authentication |
| `quarkus.hibernate-search-orm.elasticsearch.version-check.enabled` | `true` | The cluster may be down at startup |
| `quarkus.hibernate-search-orm.schema-management.strategy` | `drop-and-create-and-drop` with Dev Services, `create-or-validate` otherwise | Controlling index creation and validation at startup, or `none` for offline startup |
| `quarkus.hibernate-search-orm.indexing.plan.synchronization.strategy` | `write-sync` | Writes must be searchable when the request returns (`sync`) |
| `quarkus.hibernate-search-orm.coordination.strategy` | `none` | Several application nodes share the database (build time, needs the outbox-polling extension) |
| `quarkus.hibernate-search-orm.management.enabled` | `false` | Exposing the reindex endpoint (build time) |
| `quarkus.hibernate-search-orm.elasticsearch.thread-pool.size` | number of cores | Limiting backend threads (one pool per backend) |

Deprecated: `quarkus.hibernate-search-orm.automatic-indexing.synchronization.strategy` is replaced by `indexing.plan.synchronization.strategy`. `automatic-indexing.enable-dirty-check` is deprecated with no replacement.

The schema strategy key has no `elasticsearch.` segment. `quarkus.hibernate-search-orm.elasticsearch.schema-management.strategy` does not exist. The other schema keys (`settings-file`, `mapping-file`, `required-status`) do sit under `elasticsearch.`.

Timeouts and pools (`quarkus.hibernate-search-orm.elasticsearch.*`, all runtime):

| Property | Default | Use when |
|----------|---------|----------|
| `connection-timeout` | `1S` | Establishing a connection |
| `read-timeout` | `30S` | Waiting for a response |
| `request-timeout` | - | Bounding the whole request, including waiting for a connection |
| `max-connections` | `40` | Many concurrent requests |
| `max-connections-per-route` | `20` | One node receives most of the traffic |
| `indexing.queue-count` | `10` | Parallel indexing queues per index (more connections to Elasticsearch) |
| `indexing.max-bulk-size` | `100` | Documents per bulk request |

## Elasticsearch client properties

For `quarkus-elasticsearch-rest-client` and `quarkus-elasticsearch-java-client`. These are independent of Hibernate Search:

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.elasticsearch.hosts` | `localhost:9200` | Pointing the client at the cluster |
| `quarkus.elasticsearch.protocol` | `http` | Using TLS (`https`) |
| `quarkus.elasticsearch.username` | - | Basic authentication. Mutually exclusive with `api-key` |
| `quarkus.elasticsearch.password` | - | Password for basic authentication |
| `quarkus.elasticsearch.api-key` | - | API key authentication. Mutually exclusive with `username` |
| `quarkus.elasticsearch.connection-timeout` | `1S` | Establishing a connection |
| `quarkus.elasticsearch.socket-timeout` | `30S` | Waiting for data on a connection |
| `quarkus.elasticsearch.max-connections` | `40` | Many concurrent requests |
| `quarkus.elasticsearch.discovery.enabled` | `false` | Sniffing the node list |
| `quarkus.elasticsearch.health.enabled` | `true` | Publishing a readiness check when SmallRye Health is present (build time) |

## Dev Services for Elasticsearch

Started in dev mode and tests when no hosts are configured. The container's distribution follows the `opensearch:` prefix of `quarkus.hibernate-search-orm.elasticsearch.version`, but the image is the default below unless `image-name` is set (see `gotchas.md`).

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.elasticsearch.devservices.enabled` | enabled unless hosts are set | Turning the container off (build time) |
| `quarkus.elasticsearch.devservices.image-name` | `elasticsearch:9.4.1`, or `opensearch:3.6.0` for the opensearch distribution (3.40.2.1) | Pinning a different image (build time) |
| `quarkus.elasticsearch.devservices.distribution` | - | Choosing OpenSearch when no version or image says so (build time) |
| `quarkus.elasticsearch.devservices.shared` | `true` | Sharing one container between dev-mode applications (build time) |
| `quarkus.elasticsearch.devservices.port` | random | Fixing the host port (build time) |
| `quarkus.elasticsearch.devservices.java-opts` | `-Xms512m -Xmx1g` | Adjusting heap for the container (build time) |

## Configuration Snippets

Production cluster, with Dev Services in dev and test:

```properties
quarkus.hibernate-search-orm.elasticsearch.version=9.4

%prod.quarkus.hibernate-search-orm.elasticsearch.hosts=es.internal:9200
%prod.quarkus.hibernate-search-orm.elasticsearch.protocol=https
%prod.quarkus.hibernate-search-orm.elasticsearch.username=${ES_USERNAME}
%prod.quarkus.hibernate-search-orm.elasticsearch.password=${ES_PASSWORD}
```

Dev Services in dev and test: make writes searchable before the next query returns:

```properties
%dev,test.quarkus.hibernate-search-orm.indexing.plan.synchronization.strategy=sync
```

Offline startup, when the cluster may be unavailable when the application starts. Writes and searches fail until the cluster is reachable, and the schema must exist before the first write. Keep the settings in the production profile, so that Dev Services still get their schema:

```properties
quarkus.hibernate-search-orm.elasticsearch.version=9.4
%prod.quarkus.hibernate-search-orm.elasticsearch.version-check.enabled=false
%prod.quarkus.hibernate-search-orm.schema-management.strategy=none
```

Recreating the index on each dev and test start when there are no Dev Services (Dev Services already do this by default):

```properties
%dev,test.quarkus.hibernate-search-orm.schema-management.strategy=drop-and-create
```

OpenSearch instead of Elasticsearch. The prefix also selects the Dev Services distribution:

```properties
quarkus.hibernate-search-orm.elasticsearch.version=opensearch:3
```

Low-level or Java client with basic authentication:

```properties
%prod.quarkus.elasticsearch.hosts=es.internal:9200
%prod.quarkus.elasticsearch.protocol=https
%prod.quarkus.elasticsearch.username=${ES_USERNAME}
%prod.quarkus.elasticsearch.password=${ES_PASSWORD}
```

Low-level or Java client with an API key. Do not set `username` as well, or startup fails:

```properties
%prod.quarkus.elasticsearch.hosts=es.internal:9200
%prod.quarkus.elasticsearch.protocol=https
%prod.quarkus.elasticsearch.api-key=${ES_API_KEY}
```

## Configuration Guidance

- `version` is required at build time. Dev Services start only when `hosts` is not set in the dev and test profiles.
- Changing `version`, `coordination.strategy`, or `management.enabled` needs a rebuild. Changing hosts, timeouts, or synchronization strategy does not.
- Credentials go in environment variables or the `%prod.` profile. Never put them in a dev or test profile that is committed to source control.

## See Also

- [../configuration/README.md](../configuration/README.md) - profiles, environment variables, and build-time versus runtime properties
- [../testing/README.md](../testing/README.md) - test profiles and Dev Services in tests
