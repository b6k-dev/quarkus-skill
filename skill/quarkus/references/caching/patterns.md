# Quarkus Cache Patterns

Use this file for task-shaped caching workflows. Annotation semantics and key rules are in [api.md](./api.md).

## Pattern: Cache a reactive lookup with a bound and an expiry

When to use:

- A remote call returns `Uni`, and the cache must stay small and must not serve stale data for long.

Example:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import io.quarkus.cache.CacheResult;
import io.smallrye.mutiny.Uni;

@ApplicationScoped
public class QuoteClient {

    @Inject
    QuoteApi api;

    @CacheResult(cacheName = "quotes")
    public Uni<Quote> quote(String symbol) {
        return api.fetch(symbol);
    }
}
```

```properties
quarkus.cache.caffeine."quotes".maximum-size=500
quarkus.cache.caffeine."quotes".expire-after-write=30s
```

A failed `Uni` is not stored, so the next call calls the API again.

## Pattern: Evict after a write has committed

When to use:

- A write changes a value that is cached by key, and readers must see the new value soon after the write.

`@CacheInvalidate` runs before the method body. If the eviction is on the write method itself, a reader can cache the old value between the eviction and the write. Call a separate evicting method after the write. The transaction is on the repository method, so it has committed by then:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import io.quarkus.cache.CacheInvalidate;
import io.quarkus.cache.CacheKey;
import io.quarkus.cache.CacheResult;

@ApplicationScoped
public class ProductCatalog {

    @Inject
    ProductRepository repository;

    @CacheResult(cacheName = "products")
    public Product find(@CacheKey long id) {
        return repository.load(id);
    }

    public void rename(long id, String name) {
        repository.rename(id, name);
        evict(id);
    }

    @CacheInvalidate(cacheName = "products")
    void evict(@CacheKey long id) {
    }
}
```

```properties
quarkus.cache.caffeine."products".maximum-size=10000
quarkus.cache.caffeine."products".expire-after-write=10m
```

- `evict` is called on `this` and still runs the interceptor, so the entry is removed.
- Do not add `@Transactional` to `rename`. The transaction would then commit after the eviction. If a caller already has a transaction, evict in an observer that runs after the commit, see [../cdi-events/patterns.md](../cdi-events/patterns.md).
- With Caffeine, the eviction also drops a value that is still being loaded, so a slow reader cannot store the old value afterwards. With Redis it can, because each reader writes its value on its own. Keep the expiry: it limits how long such a value stays.

## Pattern: Refresh a whole cache after a bulk import

When to use:

- A batch job replaces many entries at once, and a failed run must leave the old entries in place.

```java
import jakarta.enterprise.context.ApplicationScoped;

import io.quarkus.cache.CacheInvalidateAll;

@ApplicationScoped
public class ProductImport {

    @CacheInvalidateAll(cacheName = "products")
    public void replaceAll(CatalogFile file) {
        parseAndStore(file);
    }
}
```

`@CacheInvalidateAll` runs after the method completes. When the import throws, the entries stay.

## Pattern: Share a cache across instances with Redis

When to use:

- Several application instances must see the same cached results.

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-redis-cache</artifactId>
</dependency>
```

```properties
quarkus.cache.type=caffeine
quarkus.cache."products".type=redis
quarkus.cache.redis."products".prefix=shop:products
quarkus.cache.redis."products".expire-after-write=10m
%prod.quarkus.redis.hosts=redis://cache.internal:6379
```

- The annotations stay the same, and the key format is `shop:products:{key}`.
- The value type must be readable as JSON, and the cached method must not return `null`.
- The Redis backend is preview.

## Pattern: Clear every cache between tests

When to use:

- Tests call cached methods and must not depend on earlier tests.

```java
import static org.junit.jupiter.api.Assertions.assertSame;

import jakarta.inject.Inject;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import io.quarkus.cache.CacheManager;
import io.quarkus.test.junit.QuarkusTest;

@QuarkusTest
class ProductCatalogTest {

    @Inject
    CacheManager cacheManager;

    @Inject
    ProductCatalog catalog;

    @BeforeEach
    void clearCaches() {
        for (String name : cacheManager.getCacheNames()) {
            cacheManager.getCache(name).orElseThrow().invalidateAll().await().indefinitely();
        }
    }

    @Test
    void secondCallIsServedFromCache() {
        Product first = catalog.find(42L);
        Product second = catalog.find(42L);

        assertSame(first, second);
    }
}
```

## See Also

- [api.md](./api.md) - Annotation order, key rules, and null handling
- [configuration.md](./configuration.md) - Bounds, expiry, and backend properties
- [gotchas.md](./gotchas.md) - Symptoms when a pattern does not behave as expected
- [../data-redis/patterns.md](../data-redis/patterns.md) - Direct Redis access without annotations
- [../cdi-events/README.md](../cdi-events/README.md) - Observers that run after the transaction commits
