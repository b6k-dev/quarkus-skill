# Quarkus Cache API Reference

Use this file for the caching annotations, how cache keys are built, the null and exception rules, and the programmatic `Cache` API.

## Dependency

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-cache</artifactId>
</dependency>
```

Caffeine comes with this extension. For Redis or Infinispan backends add `quarkus-redis-cache` or `quarkus-infinispan-cache`. Both backends are preview, and each becomes the default backend once it is a dependency.

## Annotations

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import io.quarkus.cache.CacheInvalidate;
import io.quarkus.cache.CacheInvalidateAll;
import io.quarkus.cache.CacheKey;
import io.quarkus.cache.CacheResult;

@ApplicationScoped
public class WeatherService {

    @Inject
    ForecastClient client;

    @CacheResult(cacheName = "weather")
    public Forecast forecast(@CacheKey String city, String requestId) {
        return client.fetch(city);
    }

    @CacheInvalidate(cacheName = "weather")
    public void forget(@CacheKey String city, String requestId) {
    }

    @CacheInvalidateAll(cacheName = "weather")
    public void reset() {
    }
}
```

| Annotation | Attributes | Behavior |
|------------|------------|----------|
| `@CacheResult` | `cacheName`, `lockTimeout` (ms, default `0`), `keyGenerator` | Returns the cached value, or runs the method and stores its result |
| `@CacheInvalidate` | `cacheName`, `keyGenerator` | Removes the entry for the computed key. Runs before the method body, so the entry is removed even when the body throws. For a `Uni` result, both run on subscription |
| `@CacheInvalidateAll` | `cacheName` | Removes every entry of the cache. Runs after the method completes normally |

`@CacheResult` has no condition attribute. To skip caching for some results, throw an exception or return `null` as described below.

`@CacheResult` cannot be used on a `void` method. The annotations work on public and package-private methods of CDI beans. A call through `this` from another method of the same bean is intercepted. An instance made with `new` is not, because the container does not manage it. Private methods fail the build.

## Cache keys

The key is computed from the method arguments:

| Arguments | Key |
|-----------|-----|
| None | `DefaultCacheKey` built from the cache name. All calls share one entry |
| One | The argument itself |
| Several, exactly one with `@CacheKey` | That annotated argument |
| Several, two or more with `@CacheKey` | `CompositeCacheKey` of the annotated arguments, in signature order |
| Several, none with `@CacheKey` | `CompositeCacheKey` of all arguments, in signature order |

Argument names are not used, but order is. A `@CacheInvalidate` method that takes the same two values in reverse order does not remove an entry stored by `@CacheResult`. Key arguments need correct `equals` and `hashCode`.

Use `@CacheKey` to leave an argument out of the key:

```java
@CacheResult(cacheName = "weather")
public Forecast forecast(@CacheKey String city, String requestId) {
    return client.fetch(city);
}
```

Leave an argument out of the key only when it does not change the result. A user, tenant, or permission argument left out of the key returns one caller's result to every other caller.

A key generator replaces the key computation. It implements `CacheKeyGenerator`. A generator that is not a CDI bean needs a public no-argument constructor:

```java
import java.lang.reflect.Method;

import io.quarkus.cache.CacheKeyGenerator;

public class FirstArgumentKey implements CacheKeyGenerator {

    public FirstArgumentKey() {
    }

    @Override
    public Object generate(Method method, Object... methodParams) {
        return methodParams[0];
    }
}
```

```java
@CacheResult(cacheName = "weather", keyGenerator = FirstArgumentKey.class)
public Forecast forecast(String city, String requestId) {
    return client.fetch(city);
}
```

With this generator, `requestId` never changes the key, so the cached result is shared by every `requestId`. Use it only when the result does not depend on that argument. When a generator is declared, `@CacheKey` annotations on the method are ignored.

## Null values and exceptions

| Result | Stored | Visible to the next call |
|--------|--------|--------------------------|
| Normal return | Yes | The value is returned from the cache, and the method is not run again |
| `null`, Caffeine backend | Yes | `null` is returned from the cache, and the method is not run again |
| `null`, Redis backend | No | The call itself fails with `IllegalArgumentException` (``Cannot cache `null` value``) |
| Exception thrown from the method | No | The method runs again |
| `Uni` or `CompletionStage` that fails | No | The method runs again |
| `Multi` return type | Never cached | The method runs on every call |

Exceptions reach the caller as thrown, without a `CacheException` wrapper. For a cache in Redis, return a value that means "not found", such as an empty list or a record with a flag, or throw an exception.

## Concurrent misses and lock timeout

With Caffeine, when several calls miss the same key at once, the method runs once. The other callers wait for its result. With Redis, the calls do not wait for each other, so the method can run once per call.

`lockTimeout` is in milliseconds. For a blocking method, a waiting caller that exceeds it runs the method itself and returns that result, which is not stored. The first caller's result is stored when it completes. The default `0` disables the timeout.

Do not set `lockTimeout` on a method that returns `Uni`. The first caller that exceeds it cancels the shared call and runs the method again, and the callers that still wait fail with `CancellationException`.

```java
@CacheResult(cacheName = "quotes", lockTimeout = 200)
public Quote quote(String symbol) {
    return slowQuoteService(symbol);
}
```

## Programmatic API

Inject `CacheManager` to reach a cache by name. Caches are created from the annotations, so `getCache` returns an empty `Optional` for a name that no annotation declares:

```java
import jakarta.inject.Inject;

import io.quarkus.cache.Cache;
import io.quarkus.cache.CacheManager;

@Inject CacheManager cacheManager;

Cache cache = cacheManager.getCache("weather").orElseThrow();
Forecast forecast = cache.get("london", city -> client.fetch(city)).await().indefinitely();
cache.invalidate("london").await().indefinitely();
cache.invalidateAll().await().indefinitely();
```

`Cache` methods return `Uni`: `get(key, loader)`, `getAsync(key, loader)`, `invalidate(key)`, `invalidateAll()`, and `invalidateIf(predicate)`. A null key throws `NullPointerException`.

`cache.as(CaffeineCache.class)` gives access to Caffeine operations: `keySet()`, `getIfPresent(key)`, `put(key, CompletableFuture)`, `setExpireAfterWrite(Duration)`, `setExpireAfterAccess(Duration)`, and `setMaximumSize(long)`. The setters throw `IllegalStateException` when the cache was not configured with that limit.

`cacheManager.getCacheNames()` lists the declared caches.

## Redis and Infinispan backends

With `quarkus-redis-cache` or `quarkus-infinispan-cache` as a dependency, all caches use that backend. To move only some caches, set the default back to Caffeine:

```properties
quarkus.cache.type=caffeine
quarkus.cache."weather".type=redis
```

The annotations and the programmatic API stay the same. When Redis refuses the connection, a `@CacheResult` method runs and returns its result, and the log has a warning. `@CacheInvalidate` and `@CacheInvalidateAll` fail with `CompletionException` in that case.

The Redis backend's cache object is `io.quarkus.cache.redis.runtime.RedisCache`. Every Redis cache needs a value type at build time. Quarkus takes it from the return type of the `@CacheResult` method. For a cache without such a method, set `quarkus.cache.redis.<name>.value-type`, otherwise the build fails. To read another type, use `get(key, Class, Function)`. For the Redis key format and properties see [configuration.md](./configuration.md).

## See Also

- [configuration.md](./configuration.md) - Caffeine bounds and backend properties
- [patterns.md](./patterns.md) - Read-through, write-path eviction, and test isolation
- [gotchas.md](./gotchas.md) - Stale values, ordering surprises, and uncached calls
- [../data-redis/api.md](../data-redis/api.md) - Redis client API used by the Redis backend
