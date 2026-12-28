# Quarkus Cache Gotchas

Use this file when a cached method runs every time, a value never changes, or an invalidation does not take effect.

## Calls that are not cached

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Build fails with `DeploymentException` ... because the method is private | A caching annotation is on a `private` method | Make the method package-private or public, or remove the annotation |
| The method body runs on every call | The object was created with `new` and not injected, so no interceptor wraps it | Inject the bean with `@Inject` |
| A `Multi` endpoint never hits the cache | `Multi` results are never cached | Return a `Uni` or a `List` from the cached method |

## Stale or missing eviction

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| A value never refreshes | No `expire-after-write` or `expire-after-access` is set, so the entry stays | Set an expiry, or invalidate on write |
| One instance still serves the old value after an eviction on another instance | Caffeine is local to each instance | Use the Redis or Infinispan backend, or a short `expire-after-write` |
| The old value stays after an update | The `@CacheInvalidate` method passes key values that do not match the cached key. Positions count, names do not | Pass the same key values in the same order, or use `@CacheInvalidateAll` |
| A fallback value is still served after the service is back | `@CacheResult` and `@Fallback` are on one method. The cache is the outer interceptor and stores the fallback value | Put `@CacheResult` on a method of another bean, and call it from the method with `@Fallback` |
| The entry is gone although the write failed | `@CacheInvalidate` runs before the method body | Call the evicting method after the write succeeds (see [patterns.md](./patterns.md)) |
| A reader caches the old value right after an eviction | The eviction ran before the write committed | Same fix: evict after the write |
| Parallel calls for the same cold key run the method several times | The first call took longer than `lockTimeout`. The waiting callers then ran the method themselves, and their results were not stored | Raise `lockTimeout`, or set it to `0` to wait without a limit |
| A concurrent caller of a `Uni` method fails with `CancellationException` | `lockTimeout` is set on a method that returns `Uni`. The first caller that exceeded it canceled the shared call | Set `lockTimeout` to `0` on `Uni` methods |

## Null and failure results

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `null` keeps coming back after the source recovered | Caffeine caches `null` like any value | Throw an exception for a failure, or invalidate the key |
| ``IllegalArgumentException: Cannot cache `null` value`` | The cached method returned `null`, and the cache is in Redis | Return a value that means "not found", or throw an exception |
| A failed call is not cached, but every caller sees the failure | Expected. Failures are not stored, so each caller runs the method | Add a retry or a fallback in the caller |

## Backend errors

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Every cache moved to Redis after `quarkus-redis-cache` was added | The extension changes the default of `quarkus.cache.type` to `redis` | Set `quarkus.cache.type=caffeine`, and `quarkus.cache."<name>".type=redis` for the shared caches |
| A cold key runs the method many times at once, with a cache in Redis | The Redis backend does not join concurrent misses | Accept the extra calls, or limit them at the source, for example with a bulkhead (see [../fault-tolerance/README.md](../fault-tolerance/README.md)) |
| A write fails with `CompletionException` and `Connection refused` while Redis is down | `@CacheInvalidate` and `@CacheInvalidateAll` need Redis. Only `@CacheResult` continues without it | Evict after the write has committed, catch the failure there, and set an expiry so that the old entry disappears |
| `DecodeException` from a cached call after a release, and the same error on every later call | The Redis entry holds JSON from the old class, which cannot be converted to the new type. Missing fields become defaults, and unknown fields are ignored, so only a type mismatch fails | Change the cache `prefix` in the release that changes the type, or call `invalidateAll` on the cache. The old keys stay in Redis until they expire |
| The build fails with `Unable to determine the value type for '<name>' Redis cache` | The cache is used only through `@CacheName` or `CacheManager`, so there is no `@CacheResult` method whose return type Quarkus can use | Set `quarkus.cache.redis.<name>.value-type` (build time) |
| Redis entries are not found under a bare key | The key is stored as `cache:{cache-name}:{key}`, or as the configured prefix plus the key | Search with `redis-cli --scan --pattern '<prefix>:*'`. `KEYS` blocks the server |
| `IllegalStateException` from `setMaximumSize`, `setExpireAfterWrite`, or `setExpireAfterAccess` | The Caffeine cache was not built with that limit | Configure the limit in `application.properties` for that cache |
| `NullPointerException` from the programmatic API | Cache keys cannot be `null` in the `Cache` methods | Use a non-null key |
| Caffeine metrics are not published | `metrics-enabled` is off, or no Micrometer registry extension is present | Add a Micrometer registry extension such as `quarkus-micrometer-registry-prometheus` and set `quarkus.cache.caffeine."<name>".metrics-enabled=true` |
| Native executable fails with `ClassNotFoundException` for a Caffeine class | Caffeine registers only common implementation classes for reflection | Add `@RegisterForReflection(classNames = {...})` for the class named in the error (see [../native-image/README.md](../native-image/README.md)) |

## See Also

- [api.md](./api.md) - Annotation order, key rules, and the `lockTimeout` behavior
- [patterns.md](./patterns.md) - Write-path eviction and bulk refresh recipes
- [configuration.md](./configuration.md) - Bounds, expiry, and backend properties
- [../data-redis/gotchas.md](../data-redis/gotchas.md) - Redis connection and transaction symptoms
- [../fault-tolerance/README.md](../fault-tolerance/README.md) - Bulkheads, timeouts, and fallbacks for the calls behind a cache
- [../native-image/README.md](../native-image/README.md) - Reflection registration in native builds
