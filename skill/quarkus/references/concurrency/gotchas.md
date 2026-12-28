# Quarkus Concurrency Gotchas

Thread-related failures, symptoms, and fixes.

## Blocking and thread selection

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `IllegalStateException: The current thread cannot be blocked: vert.x-eventloop-thread-N` | `await()` runs on an event loop thread | Return the `Uni` from the method, or make the method `@Blocking` or `@RunOnVirtualThread` |
| WARN `Thread Thread[vert.x-eventloop-thread-N,...] has been blocked for N ms, time limit is 2000 ms` | Blocking call on the event loop, usually after a `@NonBlocking` or `Uni` signature | Move the call with `@Blocking`, `emitOn(Infrastructure.getDefaultExecutor())`, or `vertx.executeBlocking` |
| Consumer stalls under load | `@ConsumeEvent` consumers run on the event loop by default | Add `@Blocking` to the consumer |
| Build fails: `@RunOnVirtualThread can only be used on methods considered blocking` | `@NonBlocking` and `@RunOnVirtualThread` on the same REST method | Remove `@NonBlocking`, or use `@Blocking` without `@RunOnVirtualThread` |
| Startup ERROR `a method was both @NonBlocking and @RunOnVirtualThread, it is now considered @RunOnVirtualThread and @Blocking` on a method that returns `Uni` | A `Uni` return is non-blocking, so `@RunOnVirtualThread` conflicts with it | Return a plain value from the method, or drop `@RunOnVirtualThread`. The method runs on a virtual thread either way |
| `BlockingOperationNotAllowedException: @Transactional cannot start a JTA transaction within a reactive pipeline` (HTTP 500), or `A blocking operation occurred on the IO thread` | `@Transactional` on a method that returns `Uni` runs on the event loop | Add `@Blocking` to the method, or use Hibernate Reactive for reactive transactions |
| Compile error on `@Blocking("pool-name")` | `io.smallrye.common.annotation.Blocking` has no pool argument | Use the messaging `@Blocking` (`io.smallrye.reactive.messaging.annotations.Blocking`), which takes a pool name, in messaging code |
| Method you expected on a worker runs on `vert.x-eventloop-thread` | Method returns `Uni` without `@Blocking` | Add `@Blocking`, or keep the reactive chain and move the blocking step with `emitOn` |

## Virtual threads

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Memory rises with many concurrent virtual threads | Libraries that pool objects in `ThreadLocal` allocate them again for each virtual thread | Use `@Blocking` for that code path |
| Other virtual threads wait while one runs a long CPU-bound loop | A CPU-bound loop in `@RunOnVirtualThread` keeps its carrier thread busy until the loop ends | Move CPU work to `@Blocking` or a `ManagedExecutor` |
| `Pinning` stack trace or event with `-Djdk.tracePinnedThreads` | A blocking call runs inside a `synchronized` block or a native call | Run on JDK 24 or newer, where a `synchronized` block no longer pins. On older JDKs, replace the lock with `ReentrantLock`, or upgrade the library |

## Context and Mutiny

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `ThreadLocal` value is `null` after work moved to another thread | Thread locals do not follow work across threads | Use CDI request scope with `ManagedExecutor`, or `ContextLocals` inside duplicated context |
| Request bean value is missing in a background task | The task was not submitted through a context-aware executor | Submit through the injected `ManagedExecutor`, or capture with `ThreadContext.withContextCapture` |
| Mutiny pipeline builds but never runs | The `Uni` or `Multi` was created and not returned or subscribed | Return it from the endpoint, or subscribe explicitly |
| A stream ends with `BackPressureFailure: Could not emit item downstream due to lack of requests` | A `BroadcastProcessor` sent an event before the subscriber was ready for the next one | Add an overflow buffer (see [patterns.md](./patterns.md#pattern-send-live-events-to-many-subscribers)) |
| Code after `emitOn` runs on a worker, code before it runs on the event loop | `emitOn` changes the thread only for downstream events | Put blocking steps after `emitOn`, not before it |

## See Also

- [api.md](./api.md) - Which annotation selects which thread
- [configuration.md](./configuration.md) - Blocked-thread limits and pool settings
- [patterns.md](./patterns.md) - Working recipes that avoid these failures
