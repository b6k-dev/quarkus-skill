# Quarkus Data Search Patterns

Use this file for task-shaped recipes that combine Hibernate Search settings and code. Individual signatures live in `api.md`, individual properties in `configuration.md`.

## Pattern: Test that a saved entity is searchable

When to use:

- A test writes through the ORM and asserts on a search result.

Settings: writes must be searchable before the next query runs. See `configuration.md` for the `%dev,test` snippet with `sync`.

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import java.util.List;

import jakarta.inject.Inject;

import org.hibernate.search.mapper.orm.session.SearchSession;
import org.junit.jupiter.api.Test;

import io.quarkus.test.junit.QuarkusTest;

@QuarkusTest
class ArticleSearchTest {

    @Inject
    ArticleService service;

    @Inject
    SearchSession searchSession;

    @Test
    void savedArticleIsFound() {
        Article article = new Article();
        article.title = "Avenue of Mysteries";
        article.author = "John Irving";

        service.save(article);

        List<Article> hits = searchSession.search(Article.class)
                .where(f -> f.simpleQueryString().fields("title").matching("mystery"))
                .fetchHits(10);

        assertEquals(1, hits.size(),
                "saved article is searchable");
    }
}
```

`ArticleService` is a bean whose `@Transactional` method calls `em.persist(article)`. Dev Services start the containers. The stemmed query `mystery` matches `Mysteries` through the `english` analyzer.

## Pattern: Rebuild the index after an analyzer or mapping change

When to use:

- You changed `@FullTextField`, `@KeywordField`, or an analysis configurer on an index that already exists.

Why: `create-or-validate` (the default outside Dev Services) validates the existing schema and fails on a mismatch. It does not fix it.

Steps:

1. Change the annotations or the `ElasticsearchAnalysisConfigurer`.
2. Dev and test: Dev Services drop and recreate the schema on each start by default, so restart the application.
3. Other environments: from a one-off job, call `searchSession.schemaManager().dropAndCreate()` and then `searchSession.massIndexer(Article.class).startAndWait()`. Dropping deletes the indexed data, so the index is empty until the mass indexer finishes.
4. With multitenancy, use the steps in [Search and reindex with several tenants](#pattern-search-and-reindex-with-several-tenants). The two calls above delete the data of all tenants and restore only the current one.

## Pattern: Search and reindex with several tenants

When to use:

- `quarkus.hibernate-orm.multitenant` is set, and entities are indexed.

All tenants share one index. Each document carries its tenant id, and `SearchSession` adds the current tenant to every query and every write. No filter is needed in your code.

List the tenants, so that jobs for all of them work:

```properties
quarkus.hibernate-search-orm.multi-tenancy.tenant-ids=${app.tenants}
```

Rebuild the index for all tenants through the mapping, not through the session:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import org.hibernate.search.mapper.orm.mapping.SearchMapping;

@ApplicationScoped
public class IndexRebuild {

    @Inject
    SearchMapping searchMapping;

    public void all() throws InterruptedException {
        var scope = searchMapping.scope(Article.class);
        scope.schemaManager().dropAndCreate();
        scope.massIndexer().startAndWait();
    }

    public void one(String tenant) throws InterruptedException {
        searchMapping.scope(Article.class).massIndexer(tenant).startAndWait();
    }
}
```

- `searchSession.massIndexer(...)` and `searchSession.workspace(...).purge()` work on the current tenant only. `searchSession.schemaManager().dropAndCreate()` empties the index for all tenants.
- `Rest5Client` and the Java client add no tenant filter. A raw query returns the documents of every tenant, so add a filter on `_tenant_id`.
- Tenant resolution is in [../data-orm-advanced/api.md](../data-orm-advanced/api.md#tenant-resolution).

## Pattern: Index rows that were inserted without the ORM

When to use:

- Data came from `import.sql`, a SQL script, or another writer. Hibernate Search only sees changes made through the ORM session.

Steps:

1. Load the rows.
2. Run one mass index over the affected types after the load. A row inserted with SQL is not indexed until `massIndexer(...).startAndWait()` runs. The `StartupEvent` observer in `api.md` shows the call.
3. Run it only when the data was really imported. Running it on every start reindexes all rows each time.

## Pattern: Write-through coordination across several application nodes

When to use:

- Several instances write to the same database and all must update one index without duplicate or lost events.

Steps:

1. Add the `quarkus-hibernate-search-orm-outbox-polling` artifact. The extension is in preview.
2. Set `quarkus.hibernate-search-orm.coordination.strategy=outbox-polling` (build time).
3. Do not set `quarkus.hibernate-search-orm.indexing.plan.synchronization.strategy`. Startup fails with `HSEARCH800042` when it is set.
4. Make sure the tables `HSEARCH_AGENT` and `HSEARCH_OUTBOX_EVENT` exist. Hibernate ORM creates them when it generates the schema. Otherwise create them yourself. Table names can be changed with the `coordination.entity-mapping.*` properties.
5. Expect a delay before a write is searchable: about 1 to 2 seconds on one node.

## Pattern: Start the application while the cluster is down

When to use:

- The Elasticsearch or OpenSearch cluster may not be up when the application starts, for example in a shared environment where services start in any order.

Steps:

1. Apply the offline settings from `configuration.md`: `version` with `x.y` precision, `version-check.enabled=false`, and `schema-management.strategy=none`.
2. Create the indexes after the cluster is reachable: `searchSession.schemaManager().createIfMissing()`. With `none`, nothing creates the schema at startup.
3. Searches fail with a connection error while the cluster is unreachable. Use a retry or a health check. See `../observability-health/README.md`.

## Pattern: Reindex through the management interface

When to use:

- An operator needs to rebuild the index on a running node without a restart.

Steps:

1. Enable the management interface and the Hibernate Search endpoint (build time):

```properties
quarkus.management.enabled=true
quarkus.hibernate-search-orm.management.enabled=true
```

2. Send a `POST` with `Content-Type: application/json` to `/q/hibernate-search/reindex` on the management port. The management port is set with `quarkus.management.port` and defaults to 9000.

```bash
curl -X POST 'http://localhost:9000/q/hibernate-search/reindex?wait_for=finished' \
  -H 'Content-Type: application/json' \
  -d '{"filter": {"types": ["Article"]}}'
```

The body limits the reindex to the `Article` type. Without a body, every indexed type is reindexed. With multitenancy, `"tenants": ["mycompany"]` in the filter limits it to these tenants. Without `wait_for=finished`, the response arrives when the reindexing starts.

The management interface has no authentication by default, and a reindex empties the index first. Keep the port internal, or secure the interface (see [../web-http/configuration.md](../web-http/configuration.md#management-interface)).

## Pattern: Trust a private CA for the low-level client

When to use:

- The Elasticsearch cluster uses TLS with a certificate issued by a private CA.

Steps:

1. Export the CA certificate to a PKCS12 truststore. Keep the password in configuration or a secret store.
2. Set `quarkus.elasticsearch.protocol=https` and the host in `quarkus.elasticsearch.hosts`.
3. Add a configurer that loads the truststore. It replaces the connection manager, so it sets the pool and timeout values again. Its values are read from configuration:

```java
import java.io.InputStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.security.KeyStore;
import java.time.Duration;

import javax.net.ssl.SSLContext;

import jakarta.enterprise.context.ApplicationScoped;

import org.apache.hc.client5.http.config.ConnectionConfig;
import org.apache.hc.client5.http.impl.async.HttpAsyncClientBuilder;
import org.apache.hc.client5.http.impl.nio.PoolingAsyncClientConnectionManagerBuilder;
import org.apache.hc.client5.http.ssl.ClientTlsStrategyBuilder;
import org.apache.hc.core5.ssl.SSLContexts;
import org.apache.hc.core5.util.Timeout;
import org.eclipse.microprofile.config.inject.ConfigProperty;

import io.quarkus.elasticsearch.restclient.lowlevel.ElasticsearchClientConfig;
import io.quarkus.elasticsearch.restclient.lowlevel.ElasticsearchClientConfigConfigurer;

@ElasticsearchClientConfig
@ApplicationScoped
public class TrustStoreConfigurer implements ElasticsearchClientConfigConfigurer {

    @ConfigProperty(name = "quarkus.elasticsearch.max-connections", defaultValue = "40") // <1>
    int maxConnections;

    @ConfigProperty(name = "quarkus.elasticsearch.max-connections-per-route", defaultValue = "20")
    int maxConnectionsPerRoute;

    @ConfigProperty(name = "quarkus.elasticsearch.connection-timeout", defaultValue = "PT1S")
    Duration connectionTimeout;

    @ConfigProperty(name = "quarkus.elasticsearch.socket-timeout", defaultValue = "PT30S")
    Duration socketTimeout;

    @ConfigProperty(name = "app.elasticsearch.truststore.password")
    String trustStorePassword;

    @Override
    public void accept(HttpAsyncClientBuilder httpClientBuilder) {
        try (InputStream in = Files.newInputStream(Path.of("/path/to/truststore.p12"))) {
            KeyStore trustStore = KeyStore.getInstance("PKCS12");
            trustStore.load(in, trustStorePassword.toCharArray());
            SSLContext sslContext = SSLContexts.custom()
                    .loadTrustMaterial(trustStore, null)
                    .build();

            // Replacing the connection manager drops the pool limits and timeouts that Quarkus
            // set before this method runs, so set them again here.
            httpClientBuilder.setConnectionManager(PoolingAsyncClientConnectionManagerBuilder.create()
                    .setMaxConnTotal(maxConnections)
                    .setMaxConnPerRoute(maxConnectionsPerRoute)
                    .setDefaultConnectionConfig(ConnectionConfig.custom()
                            .setConnectTimeout(Timeout.of(connectionTimeout))
                            .setSocketTimeout(Timeout.of(socketTimeout))
                            .build())
                    .setTlsStrategy(ClientTlsStrategyBuilder.create()
                            .setSslContext(sslContext)
                            .buildAsync())
                    .build());
        } catch (Exception e) {
            throw new IllegalStateException("Cannot load the Elasticsearch trust store", e);
        }
    }
}
```

## See Also

- [../data-orm/README.md](../data-orm/README.md) - the ORM sessions and transactions that drive automatic indexing
- [../data-orm-advanced/README.md](../data-orm-advanced/README.md) - multitenancy and tenant resolvers
- [../observability-health/README.md](../observability-health/README.md) - readiness checks that report the Elasticsearch connection
- [../web-http/README.md](../web-http/README.md) - The management interface and how to protect it
