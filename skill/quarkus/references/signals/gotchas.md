# Quarkus Signals Gotchas

Common Signals pitfalls, symptoms, and fixes.

## Qualifiers

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `@Urgent` receiver never runs | The emitter has no `@Urgent` qualifier, for example plain `@Inject Signal<T>` | Inject `@Inject @Urgent Signal<T>`, or use `Signal.create(T.class, Urgent.Literal.INSTANCE)` |
| Default receiver also runs for an urgent emission | `select(...)` keeps the `@Default` qualifier of the injection point | Use an `@Urgent` injection point or `Signal.create` with explicit qualifiers |
| Receiver without qualifiers ignores a signal | Receivers without qualifiers match only signals carrying `@Default` | Add `@Any` to receive every signal of the type |

## Delivery and timing

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Side effect of a receiver is not visible right after `publish()` | Blocking receivers run on a worker thread after `publish()` returns | Use `reactive().publish(...).await().indefinitely()` in tests, or `request` when the caller needs the outcome |
| Exception from `publish()` or `send()` never reaches the caller | Receiver failures are logged at WARN and not thrown | Use `reactive().publish()` or `request()` to observe failure, and check logs |
| `CompletionException` from `request()` wraps a checked exception | A receiver threw a checked exception, and `request()` declares none | Catch `CompletionException` and read `getCause()` |
| `request()` returns `null` | No receiver has a response type assignable to the requested type, or the receiver returns `void` | Request the exact type the receiver returns |
| `reactive().publish()` does nothing | The `Uni` is lazy and no subscriber is attached | Call `await().indefinitely()`, return the `Uni`, or subscribe to it |
| `io.smallrye.mutiny.CompositeException` instead of the exception that the receiver threw | `reactive().publish()` always wraps the failures, even a single one | Read `getCauses()` |
| Receiver that returns `Uni` blocks the event loop | The receiver calls blocking code under the default `NON_BLOCKING` model | Annotate the method with `@Blocking` or return `void` |

## Build and compile

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `cannot find symbol: ExecutionModel` | The enum is nested in `Receivers` | Use `Receivers.ExecutionModel` with `io.quarkus.signals.Receivers` imported |
| Build fails: receiver method must not be private | `@Receives` method declared `private` | Make the method package-private or public |
| Build fails: receiver method must not be static | `@Receives` method declared `static` | Make it an instance method on a bean |
| Build fails: exactly one parameter annotated with `@Receives` | Two parameters carry the annotation | Keep one `@Receives` parameter; inject others as beans |
| `IllegalArgumentException: Metadata key already exists` | An enricher or the emitter already set the key | Use a unique key per metadata entry |
