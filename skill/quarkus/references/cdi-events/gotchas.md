# Quarkus CDI Events Gotchas

Common CDI event pitfalls, symptoms, and fixes.

## Delivery and exceptions

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Observer never runs after `fire(...)` | The observer is `@ObservesAsync`, and `fire()` does not notify async observers | Use `fireAsync(...)`, or change the observer to `@Observes` |
| `@Observes` observer never runs after `fireAsync(...)` | `fireAsync()` notifies only `@ObservesAsync` observers | Use `fire(...)`, or change the observer to `@ObservesAsync` |
| Async observer exception seems lost | The `CompletionStage` from `fireAsync()` completes exceptionally with `CompletionException`, which the caller ignores unless it observes the stage. The default handler also logs the failure at ERROR | Observe the returned `CompletionStage`. With several failures, the cause is `null`, so read `getSuppressed()` |
| `fire(...)` throws an exception from an observer | `IN_PROGRESS` observers run in the caller's thread, and their exception propagates to the caller | Catch the exception in the observer when the side effect is optional. Otherwise let it escape the transactional caller, which rolls the transaction back |
| `@ObservesAsync` method returns `Uni`, and its work never runs | The `Uni` is not subscribed | Return `void` and subscribe to the `Uni` inside the method |

## Transactions

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Welcome email or external side effect happens even though the transaction rolled back | The observer runs in the default `IN_PROGRESS` phase | Use `@Observes(during = TransactionPhase.AFTER_SUCCESS)` for post-commit side effects |
| `AFTER_SUCCESS` observer runs without any commit | No transaction was active when the event was fired, so transactional observers run at fire time | Fire the event inside a transaction, or use `IN_PROGRESS` for logic that must run without one |
| An `AFTER_SUCCESS` or `BEFORE_COMPLETION` observer throws, and the transaction still commits | Exceptions from these phases are logged at ERROR and do not reach the caller or change the outcome | Handle the failure inside the observer. To roll back on failure, use an `IN_PROGRESS` observer that throws |

## Scope

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Expecting CDI events to reach another service | CDI events stay in the JVM and are not durable | Use `messaging` for broker-backed delivery |
