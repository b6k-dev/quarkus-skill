# Quarkus Fault Tolerance Configuration Reference

Use this file for global switches and for overriding annotation attributes at runtime.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.fault-tolerance.enabled` | `true` | Every strategy except `@Fallback` must be switched off |
| `quarkus.fault-tolerance.metrics.enabled` | `true` | Fault tolerance metrics are not wanted |
| `quarkus.fault-tolerance.mp-compatibility` | `false` | Strict MicroProfile behavior is required instead of the Quarkus defaults (see [api.md](./api.md)) |
| `quarkus.fault-tolerance."<identifier>".retry.max-retries` | `3` | Retry count differs from the annotation |
| `quarkus.fault-tolerance."<identifier>".retry.enabled` | `true` | Retries are switched off for one method |
| `quarkus.fault-tolerance."<identifier>".timeout.value` | `1 second` | Timeout differs from the annotation |
| `quarkus.fault-tolerance."<identifier>".circuit-breaker.request-volume-threshold` | `20` | Breaker window differs from the annotation |
| `quarkus.fault-tolerance."<identifier>".circuit-breaker.failure-ratio` | `0.5` | Breaker opens at a different failure ratio |
| `quarkus.fault-tolerance."<identifier>".circuit-breaker.delay` | `5 seconds` | Open breaker waits a different time before half-open |
| `quarkus.fault-tolerance."<identifier>".circuit-breaker.success-threshold` | `1` | Half-open breaker needs a different number of successes to close |
| `quarkus.fault-tolerance."<identifier>".bulkhead.value` | `10` | Concurrency limit differs from the annotation |
| `quarkus.fault-tolerance."<identifier>".rate-limit.value` | `100` | Calls per window differ from the annotation |
| `quarkus.fault-tolerance."<identifier>".rate-limit.window` | `1 second` | Rate limit window differs from the annotation |
| `quarkus.fault-tolerance."<identifier>".fallback.apply-on` | `Throwable (all exceptions)` | Only some exceptions should trigger the fallback |
| `quarkus.fault-tolerance."<identifier>".fallback.enabled` | `true` | The `@Fallback` of one method must be switched off |

The `<identifier>` is one of:

- `"org.acme.PriceService/price"` - one method, `package.Class/method`
- `"org.acme.PriceService"` - every method of one class
- `global` - every method, written as `quarkus.fault-tolerance.global.<strategy>.<member>`
- the `@Identifier` value of a `Guard` used with `@ApplyGuard`

Attribute names are kebab case: `maxRetries` becomes `max-retries`, `failureRatio` becomes `failure-ratio`. Quote the identifier because it contains dots and slashes.

`fallback.fallback-method` and `before-retry.method-name` are fixed at build time. Set them in the annotation, not in `application.properties`.

## Per-method override

```properties
quarkus.fault-tolerance."org.acme.PriceService/price".retry.max-retries=1
quarkus.fault-tolerance."org.acme.PriceService/price".timeout.value=500
```

With the first key, `price` runs at most twice, whatever `maxRetries` its annotation has. The timeout number is in the `unit` of the annotation, which is milliseconds by default.

## Disable one strategy

```properties
quarkus.fault-tolerance."org.acme.PriceService/price".retry.enabled=false
quarkus.fault-tolerance."org.acme.PriceService/price".fallback.enabled=false
```

The first key makes the method run once. The second key makes the exception reach the caller instead of the fallback value.

`quarkus.fault-tolerance.enabled=false` switches off retries, timeouts, breakers, and the other strategies. It does not switch off `@Fallback`. Use the per-method `fallback.enabled` key for that.

## Global override

```properties
quarkus.fault-tolerance.global.retry.max-retries=4
```

This replaces `maxRetries` in every method that has `@Retry`, including methods that set the attribute in the code. All of them run at most 5 times.

A per-method key wins over the global key.

## Metrics

With `quarkus-micrometer` and a registry extension, such as `quarkus-micrometer-registry-prometheus`, the strategies publish meters with the `ft.` prefix. Examples:

- `ft.invocations.total` - calls per method, with `result` and `fallback` tags
- `ft.retry.calls.total` and `ft.retry.retries.total` - retry outcomes and retry count
- `ft.circuitbreaker.state.current`, `ft.circuitbreaker.state.total`, `ft.circuitbreaker.opened.total`, and `ft.circuitbreaker.calls.total` - breaker state and calls

`quarkus.fault-tolerance.metrics.enabled=false` removes all `ft.` meters.

## See Also

- [api.md](./api.md) - Annotation attributes and their meaning
- [gotchas.md](./gotchas.md) - Overrides that have no effect
