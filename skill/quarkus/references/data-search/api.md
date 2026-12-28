# Quarkus Data Search API Reference

Use this file for Hibernate Search entity mapping, the search DSL, mass indexing, schema management, and the Elasticsearch clients.

## Dependencies

Hibernate Search with Hibernate ORM entities (indexes are kept in sync with the database):

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-hibernate-search-orm-elasticsearch</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-hibernate-orm</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-jdbc-postgresql</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-rest</artifactId>
</dependency>
```

The extension needs Vert.x classes at startup. Without an HTTP extension such as `quarkus-rest`, startup fails with `NoClassDefFoundError: io/vertx/core/Handler`.

Low-level REST client and Java client (no ORM needed):

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-elasticsearch-rest-client</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-elasticsearch-java-client</artifactId>
</dependency>
```

`quarkus-elasticsearch-java-client` is in preview and depends on `quarkus-elasticsearch-rest-client`, which provides the `Rest5Client` bean. Add only the Java client when you use `ElasticsearchClient`.

## Entity Mapping

Annotate ORM entities. `@Indexed` registers the entity, and each field annotation declares one index field.

```java
package org.acme.search;

import java.time.LocalDate;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.Id;

import org.hibernate.search.engine.backend.types.Sortable;
import org.hibernate.search.mapper.pojo.mapping.definition.annotation.FullTextField;
import org.hibernate.search.mapper.pojo.mapping.definition.annotation.GenericField;
import org.hibernate.search.mapper.pojo.mapping.definition.annotation.Indexed;
import org.hibernate.search.mapper.pojo.mapping.definition.annotation.KeywordField;

@Entity
@Indexed // <1>
public class Article {

    @Id
    @GeneratedValue
    public Long id;

    @FullTextField(analyzer = "english") // <2>
    @KeywordField(name = "title_sort", sortable = Sortable.YES, normalizer = "sort") // <3>
    public String title;

    @KeywordField // <4>
    public String author;

    @GenericField(sortable = Sortable.YES)
    public LocalDate publishedAt;
}
```

1. Marks the entity as indexed. The index name defaults to the entity name.
2. Full-text field: tokenized with the named analyzer. `@FullTextField` has no `sortable` attribute.
3. Sort copy of the title: a single untokenized token passed through the named normalizer.
4. Keyword field: one untokenized value, for exact matches, filters, and sorting.

Index layout with the default `simple` strategy: an index `article-000001` with aliases `article-write` and `article-read`. Use `layout.strategy=no-alias` only on legacy clusters (see `configuration.md`).

Relations are indexed with `@IndexedEmbedded`. Use `includePaths` to limit the copied fields. This field belongs to an indexed `Writer` entity, which `Article` references with `@ManyToOne Writer writer`:

```java
import java.util.List;

import jakarta.persistence.OneToMany;

import org.hibernate.search.mapper.pojo.mapping.definition.annotation.IndexedEmbedded;

@OneToMany(mappedBy = "writer")
@IndexedEmbedded(includePaths = { "title" }) // <1>
public List<Article> articles;
```

1. Copies only `title` of each `Article` into the `Writer` document. A changed title also reindexes the `Writer`.

## Analyzers and Normalizers

Define analyzers in an `ElasticsearchAnalysisConfigurer`. Annotating it with `@SearchExtension` registers it for the default persistence unit and all Elasticsearch indexes.

```java
package org.acme.search;

import org.hibernate.search.backend.elasticsearch.analysis.ElasticsearchAnalysisConfigurationContext;
import org.hibernate.search.backend.elasticsearch.analysis.ElasticsearchAnalysisConfigurer;

import io.quarkus.hibernate.search.orm.elasticsearch.SearchExtension;

@SearchExtension
public class SearchAnalysisConfigurer implements ElasticsearchAnalysisConfigurer {

    @Override
    public void configure(ElasticsearchAnalysisConfigurationContext context) {
        context.analyzer("english").custom()
                .tokenizer("standard")
                .tokenFilters("asciifolding", "lowercase", "porter_stem");
        context.normalizer("sort").custom()
                .tokenFilters("asciifolding", "lowercase");
    }
}
```

- `@SearchExtension` is a bean-defining annotation. The class becomes an `@ApplicationScoped` bean without any other annotation.
- Attributes `persistenceUnit`, `backend`, and `index` narrow the scope. Empty values mean the default backend and all indexes.
- The configurer runs during bootstrap, even when the schema is not created.

## Injecting Hibernate Search

```java
import jakarta.inject.Inject;

import io.quarkus.hibernate.orm.PersistenceUnit;
import org.hibernate.search.mapper.orm.mapping.SearchMapping;
import org.hibernate.search.mapper.orm.session.SearchSession;

@Inject
SearchSession searchSession; // default persistence unit

@Inject
@PersistenceUnit("users") // io.quarkus.hibernate.orm.PersistenceUnit
SearchSession usersSearchSession;

@Inject
SearchMapping searchMapping;
```

Use `SearchSession` for queries, indexing, mass indexing, and schema operations. `SearchMapping` gives access to the mapping metadata and `scope(...)`.

## Searching

```java
import java.util.List;

import jakarta.inject.Inject;
import jakarta.transaction.Transactional;

import org.hibernate.search.mapper.orm.session.SearchSession;

@Inject
SearchSession searchSession;

public List<Article> search(String text, String author, int size) {
    return searchSession.search(Article.class)
            .where(f -> f.bool()
                    .must(f.simpleQueryString().fields("title").matching(text)) // <1>
                    .filter(f.match().field("author").matching(author))) // <2>
            .sort(f -> f.field("title_sort").asc()) // <3>
            .fetchHits(size);
}
```

1. `must` contributes to the score. `simpleQueryString` accepts the `+`, `-`, and `"` syntax.
2. `filter` narrows results without scoring.
3. Sorts on the keyword sort field, never on the full-text field.

A search needs no surrounding transaction; the hits are loaded through the session. Reading an association of a hit needs an open session, for example inside a `@Transactional` method. Outside one, it throws `LazyInitializationException`.

Predicates: `f.matchAll()`, `f.match()`, `f.simpleQueryString()`, `f.range().field("publishedAt")`, `f.phrase()`, `f.bool()` with `must`, `should`, `filter`, `mustNot`, and `minimumShouldMatchNumber(n)`. When the DSL cannot express a predicate, use `f.extension(...)` for the Elasticsearch JSON form.

Paging and counts on the same query:

```java
var query = searchSession.search(Article.class)
        .where(f -> f.matchAll());

List<Article> page = query.fetchHits(20, 40); // offset 20, limit 40
long total = query.fetchTotalHitCount();
```

`fetchHits(n)` returns at most `n` results. `fetchAllHits()` loads every match, so use it only for small result sets.

Projections return values without loading entities:

```java
List<String> titles = searchSession.search(Article.class)
        .select(f -> f.field("title", String.class))
        .where(f -> f.matchAll())
        .fetchHits(20);
```

## Indexing on Change

Entity changes made through the ORM session are indexed automatically. When the transaction commits, Hibernate Search applies the change to the index according to `indexing.plan.synchronization.strategy` (see `configuration.md`).

Explicit indexing is for changes that the ORM does not see, such as data written through another client. Call these methods inside a `@Transactional` method. Outside a transaction, the change is not indexed and no error is thrown:

```java
searchSession.indexingPlan().addOrUpdate(article);
searchSession.indexingPlan().delete(article);
```

## Mass Indexing

Reindex all indexed entities, or only the listed types. This bean does it on every start in dev mode, where `import.sql` loads the rows:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;
import jakarta.inject.Inject;

import org.hibernate.search.mapper.orm.session.SearchSession;

import io.quarkus.arc.profile.IfBuildProfile;
import io.quarkus.runtime.StartupEvent;

@ApplicationScoped
@IfBuildProfile("dev")
public class ArticleReindexer {

    @Inject
    SearchSession searchSession;

    void onStart(@Observes StartupEvent event) throws InterruptedException {
        searchSession.massIndexer(Article.class) // <1>
                .threadsToLoadObjects(4)
                .batchSizeToLoadObjects(100)
                .startAndWait(); // <2>
    }
}
```

1. `massIndexer()` with no arguments reindexes every indexed type. Varargs select types.
2. `start()` returns a `CompletionStage` and runs in the background. `startAndWait()` blocks and throws `InterruptedException`.

The mass indexer first deletes the documents of the types (`purgeAllOnStart`, default `true`), so searches miss results until it finishes. Do not run it on every start in production. Use a one-off job or the reindex endpoint instead (see `patterns.md`).

Other options on `MassIndexer`: `typesToIndexInParallel(int)`, `idFetchSize(int)`, `transactionTimeout(int)`, `limitIndexedObjectsTo(long)`, `dropAndCreateSchemaOnStart(boolean)`, `mergeSegmentsOnFinish(boolean)`, `failFast(boolean)`.

## Schema Management

```java
searchSession.schemaManager().createIfMissing(); // create missing indexes only
searchSession.schemaManager().createOrValidate(); // create, then fail on mismatch
searchSession.schemaManager().dropAndCreate(); // destroys existing index data
```

`createIfMissing()` and `createOrValidate()` keep the existing documents. `createIfMissing()` does nothing when the index exists, even if its mapping differs. `dropAndCreate()` deletes the documents.

Other methods: `validate()`, `createOrUpdate()`, `dropIfExisting()`, `exportExpectedSchema(Path)`. Prefer the `schema-management.strategy` property for startup behavior, and call these methods only for explicit operations.

## Low-Level REST Client

Injected as `Rest5Client` from `quarkus-elasticsearch-rest-client`. Requests are raw HTTP:

```java
import java.io.IOException;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import org.apache.hc.core5.http.ParseException;
import org.apache.hc.core5.http.io.entity.EntityUtils;

import co.elastic.clients.transport.rest5_client.low_level.Request;
import co.elastic.clients.transport.rest5_client.low_level.Response;
import co.elastic.clients.transport.rest5_client.low_level.Rest5Client;

import io.vertx.core.json.JsonObject;

@ApplicationScoped
public class ArticleSearch {

    @Inject
    Rest5Client restClient;

    public String searchByTitle(String title) throws IOException, ParseException {
        JsonObject body = new JsonObject()
                .put("query", new JsonObject()
                        .put("match", new JsonObject().put("title", title)));

        Request request = new Request("GET", "/articles/_search");
        request.setJsonEntity(body.encode()); // <1>

        Response response = restClient.performRequest(request);
        return EntityUtils.toString(response.getEntity());
    }
}
```

1. Build the body with a JSON library. Never concatenate user input into a JSON string.

The path starts with the index name. For an index that Hibernate Search manages, use its read alias: `/article-read/_search`.

Do not use `org.elasticsearch.client.RestClient` or other `org.elasticsearch.client` types. The `elasticsearch-rest-client` artifact was removed from the Quarkus BOM and is only on the classpath transitively through Hibernate Search.

### Customizing the HTTP client

Annotate an `ElasticsearchClientConfigConfigurer` with `@ElasticsearchClientConfig`. Quarkus applies it to the `Rest5Client` it builds. Replacing the connection manager inside the configurer drops the pool limits and timeouts that Quarkus set, so set them again on the new manager. A complete trust-store example is in `patterns.md`.

## Java Client

Injected as `ElasticsearchClient` (blocking) or `ElasticsearchAsyncClient` (async). Both wrap the `Rest5Client`. The extension is in preview.

The client targets Elasticsearch. OpenSearch rejects every request with HTTP 406 (`Content-Type header [application/vnd.elasticsearch+json; compatible-with=9] is not supported`). Use the low-level client for OpenSearch.

```java
import java.io.IOException;
import java.util.List;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import co.elastic.clients.elasticsearch.ElasticsearchClient;
import co.elastic.clients.elasticsearch.core.SearchResponse;
import co.elastic.clients.elasticsearch.core.search.Hit;

@ApplicationScoped
public class ArticleIndex {

    public record ArticleDocument(String id, String title) {
    }

    @Inject
    ElasticsearchClient client;

    public void add(ArticleDocument article) throws IOException {
        client.index(i -> i
                .index("articles")
                .id(article.id())
                .document(article)); // <1>
    }

    public List<ArticleDocument> searchByTitle(String title) throws IOException {
        SearchResponse<ArticleDocument> response = client.search(s -> s
                .index("articles")
                .query(q -> q.match(m -> m
                        .field("title")
                        .query(title))),
                ArticleDocument.class);
        return response.hits().hits().stream()
                .map(Hit::source)
                .toList();
    }
}
```

1. The client serializes the object with Jackson. Use a document type of your own, not the ORM entity.

Writes through the Java client bypass the Hibernate Search mapping and are not synchronized with ORM entities. Index entities that Hibernate Search maps through `SearchSession` (see `gotchas.md`).

## See Also

- [../data-orm/README.md](../data-orm/README.md) - entity mapping, sessions, and transactions that Hibernate Search builds on
- [../configuration/README.md](../configuration/README.md) - profiles, environment variables, and `%prod.` prefixes
- [../dependency-injection/README.md](../dependency-injection/README.md) - scopes and qualifiers for configurers and services
