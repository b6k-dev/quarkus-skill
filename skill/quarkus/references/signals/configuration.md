# Quarkus Signals Configuration Reference

Use this file for the receiver concurrency limits in Quarkus Signals.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.signals.receivers.blocking-concurrency-limit` | - | Cap how many `BLOCKING` receivers run at once; extra invocations wait in a queue |
| `quarkus.signals.receivers.virtual-thread-concurrency-limit` | - | Cap how many `VIRTUAL_THREAD` receivers run at once; extra invocations wait in a queue |

Both properties are read at runtime. An unset limit means no limit.

## Limit blocking receivers

```properties
quarkus.signals.receivers.blocking-concurrency-limit=8
```

Set the limit when blocking receivers call a constrained resource, such as a connection pool or a remote API that allows few concurrent calls.

## See Also

- [api.md](./api.md) - Execution model rules that decide which limit applies
