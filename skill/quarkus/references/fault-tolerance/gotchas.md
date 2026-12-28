# Quarkus Fault Tolerance Gotchas

Use this file when fault tolerance does not behave as expected. Symptoms are grouped by theme.

## Retry counts

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| The method runs `maxRetries + 1` times | `maxRetries` counts retries, and the first call is not one of them | Expect one more invocation than `maxRetries` |
| The method runs 4 times with a plain `@Retry` | The default is 3 retries | Set `maxRetries` explicitly |
| A test sees more calls than the annotation says | A global `quarkus.fault-tolerance.global.retry.*` key replaces every `@Retry` attribute | Use a per-method key, or remove the global key |
| Side effects happen twice (orders, payments, messages) | The retry runs the method body again | Retry only idempotent operations, or make the operation idempotent before adding `@Retry` |
| `@Retry` appears to have no effect | The class is created with `new` instead of being injected, so the interceptor does not run | Inject the bean as a CDI bean |
| Startup fails with `DefinitionException: Backoff annotation ... but @Retry is missing` | `@ExponentialBackoff`, `@FibonacciBackoff`, and `@CustomBackoff` need `@Retry` on the same method | Add `@Retry` to the method |

## Transactions

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Every retry of a `@Transactional` method fails, for example with a `ConstraintViolationException` that its own first attempt caused, or a conflict at commit is not retried at all | `@Retry` and `@Transactional` on one method share one transaction. The rows written by a failed attempt stay in it, so the next attempt collides with them. The commit comes after the last attempt | Move `@Transactional` to a method of another bean and call it from the `@Retry` method (see [patterns.md](./patterns.md#pattern-retry-a-transactional-write)) |

## Exception matching

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| An exception is not retried although `abortOn` does not list its type | `abortOn` also matches the causes of the thrown exception | Remove the class of the cause from `abortOn` |
| A transient error is not retried | `retryOn` does not list the exception | Add the exception type to `retryOn` |
| The fallback does not run for an exception | The exception is in `skipOn`, or it is not in `applyOn` | Remove it from `skipOn`, or add it to `applyOn` |
| The breaker opens on an exception that should not count | `failOn` defaults to all exceptions | Add the exception to `skipOn` |

## Circuit breaker

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `CircuitBreakerOpenException` after a few failures | Failures reached `failureRatio` within the last `requestVolumeThreshold` calls. | Add a `@Fallback`, raise the threshold, or lower the ratio |
| Retries fail immediately with `CircuitBreakerOpenException` | The retry attempts count toward the breaker, so the breaker opens during the retries | Raise `requestVolumeThreshold` or reduce `maxRetries` |
| Breaker state cannot be read | No `@CircuitBreakerName`, so the breaker has a generated name | Add `@CircuitBreakerName` with a fixed value |
| The breaker, bulkhead, or rate limit of a `Guard` used with `@ApplyGuard` never takes effect | The producer has no scope, so every call gets a new guard | Add `@Singleton` to the producer, or use a `static final` producer field |
| A test sees an open breaker from another test | The breaker state is shared in the application and survives across test methods | Reset it with `CircuitBreakerMaintenance.get().reset(name)` |

## Timeout

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `TimeoutException` after a few milliseconds | `@Timeout(value)` without `unit` is in milliseconds | Set `unit = ChronoUnit.SECONDS` or use the millisecond value you intend |
| `TimeoutException` after about one second on `@Timeout` with no value | The default timeout is 1 second | Pass `value` |
| `TimeoutException` arrives much later than the configured time | The method is synchronous and its blocking call ignores the thread interrupt | Set a timeout in the client library, or use a reactive client that returns `Uni` |

## Concurrency and rate limits

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `BulkheadException` with only a few parallel calls | The limit is `value` of `@Bulkhead` (default 10) and synchronous calls are rejected, not queued | Raise `value`, or switch to asynchronous calls and use `waitingTaskQueue` |
| `RateLimitException` at a low call rate | The limit counts calls per window, not per second. `@RateLimit(value = 2, window = 10, windowUnit = SECONDS)` rejects the third call within 10 seconds | Raise `value`, shorten `window`, or wait for the next window |
| Rate limit does not reduce parallel load | A rate limit counts calls over time and ignores concurrency | Add `@Bulkhead` |

## Configuration

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| A per-method key has no effect | The identifier does not match the fully qualified class and the method name | Use `"org.acme.PriceService/price"` with the full package and quotes |
| A `fallback-method` override has no effect | The fallback method is fixed at build time | Set `@Fallback(fallbackMethod = ...)` in the code |
| Fallback still runs after `quarkus.fault-tolerance.enabled=false` | `enabled` does not switch off `@Fallback` | Set `quarkus.fault-tolerance."<identifier>".fallback.enabled=false` for that method |
