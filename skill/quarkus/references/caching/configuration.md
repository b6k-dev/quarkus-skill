# Quarkus Cache Configuration Reference

Use this file for cache backend selection, Caffeine bounds and expiry, and the Redis and Infinispan backend properties. Replace `cache-name` with the name used in `cacheName`.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.cache."cache-name".type` | - | Choose the backend of one cache: `caffeine`, `redis`, or `infinispan`. Unset means `quarkus.cache.type` (build time) |
| `quarkus.cache.type` | `caffeine` | Set the backend for every cache that has no explicit type. The default is `redis` with `quarkus-redis-cache` and `infinispan` with `quarkus-infinispan-cache` (build time) |
| `quarkus.cache.enabled` | `true` | Turn caching off without removing the annotations |
| `quarkus.cache.caffeine."cache-name".maximum-size` | - | Bound the number of entries and evict the least useful ones |
| `quarkus.cache.caffeine."cache-name".expire-after-write` | - | Remove an entry a fixed time after it was stored |
| `quarkus.cache.caffeine."cache-name".expire-after-access` | - | Remove an entry after a period without reads |
| `quarkus.cache.caffeine."cache-name".initial-capacity` | - | Pre-size the internal table for a known number of entries |
| `quarkus.cache.caffeine."cache-name".metrics-enabled` | - | Record Caffeine statistics for Micrometer. Needs a Micrometer registry extension, for example `quarkus-micrometer-registry-prometheus` |
| `quarkus.cache.redis.prefix` | - | Prefix for Redis keys. Unset means `cache:{cache-name}`. `{cache-name}` is replaced with the cache name |
| `quarkus.cache.redis.expire-after-write` | - | Remove a Redis entry a fixed time after it was stored |
| `quarkus.cache.redis.expire-after-access` | - | Remove a Redis entry after a period without reads |
| `quarkus.cache.redis.client-name` | - | Use a named Redis client for the cache. Unset means the default client (build time) |
| `quarkus.cache.redis.use-optimistic-locking` | - | Write through `WATCH` and `MULTI`/`EXEC`. Off unless set to `true` |
| `quarkus.cache.infinispan.lifespan` | - | Remove an entry this long after it was created |
| `quarkus.cache.infinispan.max-idle` | - | Remove an entry after this long without access |

The Redis and Infinispan properties also have a form for one cache, for example `quarkus.cache.redis."weather".expire-after-write`. It takes precedence. `client-name` exists only in the general form.

## Caffeine bounds

```properties
quarkus.cache.caffeine."weather".maximum-size=1000
quarkus.cache.caffeine."weather".expire-after-write=10m
quarkus.cache.caffeine."quotes".expire-after-access=30s
```

Duration values use `java.time.Duration` syntax. The simple form also works: a bare number means seconds, `ms` means milliseconds, and `h`, `m`, `s`, `d` are accepted as units. Without any bound, Caffeine keeps entries until they are invalidated.

## Redis backend

```properties
quarkus.cache."weather".type=redis
quarkus.cache.redis."weather".prefix=myapp:weather
quarkus.cache.redis."weather".expire-after-write=10m
```

Entries are stored under `cache:{cache-name}:{key}` unless `prefix` is set. With the prefix above, the key for `london` is `myapp:weather:london`. Values are stored as JSON.

Set an expiry on every Redis cache. Without one, the entries stay in Redis until they are invalidated, also after the application is gone.

Use a separate Redis client for all Redis caches:

```properties
quarkus.cache.redis.client-name=cache-redis
%prod.quarkus.redis.cache-redis.hosts=redis://cache.internal:6379
```

Connection settings are described in [../data-redis/configuration.md](../data-redis/configuration.md).

## Infinispan backend

```properties
quarkus.cache."sessions".type=infinispan
quarkus.cache.infinispan."sessions".lifespan=10m
quarkus.cache.infinispan."sessions".max-idle=2m
```

Keys and values are marshalled with Protobuf. Primitive types need no setup. Other types need schema classes, as described in the Infinispan guide.

## Multiple backends side by side

```properties
quarkus.cache.type=caffeine
quarkus.cache."forecasts".type=redis
quarkus.cache.redis."forecasts".expire-after-write=1h
```

The first line keeps the caches without a `type` entry on Caffeine. Without it, they move to Redis as soon as `quarkus-redis-cache` is a dependency.

## See Also

- [api.md](./api.md) - Annotations, keys, and the programmatic API that use these caches
- [patterns.md](./patterns.md) - Recipes that combine a backend with an eviction strategy
- [gotchas.md](./gotchas.md) - Eviction surprises and backend-specific errors
- [../data-redis/configuration.md](../data-redis/configuration.md) - Redis connection settings used by the Redis backend
