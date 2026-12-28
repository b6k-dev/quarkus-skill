# Quarkus Cache Reference

Use this module when a Quarkus application caches method results with `@CacheResult`, `@CacheInvalidate`, and `@CacheInvalidateAll`, or reads and writes a cache through the programmatic `CacheManager` API.

## Overview

- `quarkus-cache` adds the annotations on CDI bean methods. Its backend is Caffeine, an in-memory cache. Each application instance has its own entries, so an eviction on one instance does not reach the others.
- Each cache is a named store. Entries are keyed from the method arguments, or from `@CacheKey` arguments, or from a custom `CacheKeyGenerator`.
- Two additional backends are preview: Redis (`quarkus-redis-cache`) and Infinispan (`quarkus-infinispan-cache`). Adding one of them makes it the default for every cache. Each cache can pick its backend with `quarkus.cache.<name>.type`.
- Exceptions are not cached. Caffeine caches `null` results, and the Redis backend rejects them.

## General guidelines

- Use `@CacheResult` for reads and `@CacheInvalidate` or `@CacheInvalidateAll` on the write path. Keep the key arguments identical on both sides.
- Bound Caffeine caches with `maximum-size` or an expiry. Without one, entries stay until they are invalidated.
- Invalidation annotations run in a fixed order relative to the method body. Read [api.md](./api.md) before choosing one.
- Keep cached values immutable or copy them. The cache returns the stored object, and callers can change it.
- Caching annotations do not apply to `Multi` results. Cache a `Uni` or a `List`.

## Scope boundaries

- The second-level Hibernate ORM cache belongs to `data-orm-advanced`.
- HTTP caching headers and `ETag` handling belong to `web-rest` and `web-http`.
- Redis client commands, codecs, and transactions belong to `data-redis`.
- Infinispan client connection settings are not covered by a module in this reference.

## Quick Routing

1. Annotations, key rules, null and exception behavior, programmatic API -> `api.md`
2. Caffeine bounds, Redis and Infinispan backend properties -> `configuration.md`
3. Task-shaped recipes (read-through, write-path eviction, shared Redis cache, tests) -> `patterns.md`
4. Symptoms: stale values, uncached calls, unexpected invalidation -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Annotations, cache keys, programmatic API, backends
- [configuration.md](./configuration.md) - Caffeine, Redis, and Infinispan cache properties
- [patterns.md](./patterns.md) - Repeatable caching workflows
- [gotchas.md](./gotchas.md) - Stale values, invalidation order, and uncached calls

## See Also

- [../data-redis/README.md](../data-redis/README.md) - Redis client, data sources, and transactions behind the Redis cache backend
- [../data-orm-advanced/README.md](../data-orm-advanced/README.md) - Second-level Hibernate ORM cache
- [../web-rest/README.md](../web-rest/README.md) - REST responses and caching headers
- [../dependency-injection/README.md](../dependency-injection/README.md) - CDI beans, interceptors, and proxies that the annotations rely on
- [../native-image/README.md](../native-image/README.md) - Reflection registration for Caffeine classes in native builds
