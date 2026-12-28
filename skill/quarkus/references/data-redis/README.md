# Redis Client Reference

Use this module when a Quarkus application reads or writes Redis through `quarkus-redis-client`: typed data sources, command groups, codecs, transactions, pub/sub, named clients, and standalone, sentinel, cluster, or replication topologies.

## Overview

- `RedisDataSource` is the blocking, type-safe API. `ReactiveRedisDataSource` exposes the same command groups and returns `Uni` or `Multi`.
- Commands are grouped the way Redis groups them: `value`, `hash`, `key`, `list`, `set`, `sorted set`, `stream`, `pubsub`, and `json`.
- Non-standard values are stored as JSON through Jackson. Custom formats need a CDI `Codec`.
- `RedisAPI` from Vert.x is available for raw commands when the high-level API does not cover a command.

## General guidelines

- Pick one style per code path: `RedisDataSource` in imperative code, `ReactiveRedisDataSource` in reactive code.
- Blocking calls wait at most `quarkus.redis.timeout` (default `10S`). Keep them off the event loop.
- Pub/sub consumers run on a Vert.x event loop thread. Do not block inside them. A subscription ends when the connection to Redis is lost, so subscribe again in that case.
- The connection pool has 6 connections and lets 24 commands wait. Further commands fail at once, so size it for your load.
- Use `TypeReference` for generic values, because `value(Class)` cannot express type parameters.
- Use transactions only for writes that must succeed or fail together. Use optimistic locking when a write depends on a read.
- Some command groups need server modules (`json`, `search`, `bloom`, and others). Redis Stack and Redis 8 include them. Redis 7, which is the Dev Services default, rejects those commands.

## Scope boundaries

- Redis as a backend for `@CacheResult` and the programmatic cache API belongs to `caching`.
- Container lifecycle, sharing, and Dev Services behavior belong to `dev-services`.
- Health endpoints belong to `observability-health`. Redis client metrics belong to `observability-metrics`.
- Blocking versus reactive threading in general belongs to `concurrency`.
- CDI scopes, `@Startup`, and `@PreDestroy` belong to `dependency-injection`.

## Quick Routing

1. Injection, command groups, codecs, transactions, pub/sub, raw commands -> `api.md`
2. Hosts, topologies, TLS, pool, timeouts, preload, health -> `configuration.md`
3. Task-shaped recipes (counters, read-through, conditional updates, notifications, tests) -> `patterns.md`
4. Symptoms and their causes -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Data source injection, command groups, codecs, transactions, pub/sub
- [configuration.md](./configuration.md) - Connection, topology, TLS, pool, and preload properties
- [patterns.md](./patterns.md) - Repeatable Redis workflows
- [gotchas.md](./gotchas.md) - Transactions, pub/sub threads, topology, and serialization pitfalls

## See Also

- [../caching/README.md](../caching/README.md) - Redis as the backend for `@CacheResult` and related annotations
- [../dev-services/README.md](../dev-services/README.md) - Dev Services for Redis, container sharing, and image choice
- [../concurrency/README.md](../concurrency/README.md) - Event loop, worker threads, and blocking calls
- [../observability-health/README.md](../observability-health/README.md) - Readiness checks that include the Redis connection
- [../dependency-injection/README.md](../dependency-injection/README.md) - Scopes, `@Startup`, and bean lifecycle
