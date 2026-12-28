# Quarkus Concurrency Configuration Reference

Use this file for worker pool size, the blocked-thread limits that Vert.x enforces, and virtual thread naming.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.thread-pool.max-threads` | 8 per processor, at least 200 | Caps the Quarkus worker pool used by `@Blocking` handlers and `ManagedExecutor`. The deprecated `quarkus.vertx.worker-pool-size` falls back to it |
| `quarkus.vertx.max-event-loop-execute-time` | `2S` | Lower it to find blocking calls on the event loop sooner. Vert.x logs a WARN when an event loop callback runs longer |
| `quarkus.vertx.warning-exception-time` | `2S` | Time before a warning is displayed if the event loop is blocked |
| `quarkus.vertx.max-worker-execute-time` | `60S` | Same check for worker threads |
| `quarkus.vertx.event-loops-pool-size` | - | Number of event loop threads. Unset means one per processor, with a minimum of 2 and fewer when the heap is very small |
| `quarkus.virtual-threads.enabled` | `true` | Set `false` to turn virtual thread support off (build time) |
| `quarkus.virtual-threads.name-prefix` | `quarkus-virtual-thread-` | Change to tell virtual thread logs from other threads (build time) |

Durations accept the short form: `500ms`, `2S`, or `60` (seconds).

## Blocked-thread limit

`quarkus.vertx.max-event-loop-execute-time` sets the limit that the blocked-thread checker enforces. With `500ms`, a blocking call on an event loop logs `WARN ... has been blocked for 1784 ms, time limit is 500 ms` and then repeats the warning. The limit only changes when the warning appears. The blocked callback still runs to completion.

```properties
quarkus.vertx.max-event-loop-execute-time=500ms
```

## Virtual thread naming

```properties
quarkus.virtual-threads.name-prefix=orders-vt-
```

Build time property. Changing it needs a rebuild. Threads of `@RunOnVirtualThread` methods use this prefix.

## See Also

- [api.md](./api.md) - Annotations that select the thread pool each method uses
- [gotchas.md](./gotchas.md) - Blocked-thread and pool symptoms
