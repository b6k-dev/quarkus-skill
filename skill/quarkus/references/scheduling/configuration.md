# Quarkus Scheduling Configuration Reference

Use this file for the scheduler and Quartz keys that change which jobs run and where their state lives.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.scheduler.enabled` | `true` | Turning off all scheduled jobs, for example in a test profile |
| `quarkus.scheduler.start-mode` | `normal` | Starting the scheduler without `@Scheduled` methods (`forced`), or starting it paused (`halted`) |
| `quarkus.scheduler.cron-type` | `quartz` | Using another cron syntax: `unix`, `cron4j`, `spring`, `spring53` (build time) |
| `quarkus.scheduler.overdue-grace-period` | `1S` | Changing when `Trigger.isOverdue()` reports a late job |
| `quarkus.scheduler.metrics.enabled` | `false` | Publishing scheduler metrics with a metrics extension present (build time) |
| `quarkus.quartz.clustered` | `false` | Sharing jobs between application instances through a database (build time) |
| `quarkus.quartz.store-type` | `ram` | Persisting jobs in a database with `jdbc-cmt` or `jdbc-tx` (build time) |
| `quarkus.quartz.table-prefix` | `QRTZ_` | Changing the Quartz table names (build time) |
| `quarkus.quartz.misfire-threshold` | `60S` | Deciding how late a trigger may fire before it counts as misfired |
| `quarkus.quartz.misfire-policy."identity"` | `smart-policy` | Choosing what a misfired trigger does for one job |
| `quarkus.quartz.thread-count` | `10` | Sizing the Quartz trigger thread pool |
| `quarkus.thread-pool.shutdown-interrupt` | `10S` | Changing when a running `@Scheduled` method is interrupted at shutdown. Beans and connections close earlier, see [patterns.md](./patterns.md#let-a-running-job-finish-at-shutdown) |

`quarkus.scheduler.start-mode` values: `normal` starts only when a `@Scheduled` method exists. `forced` always starts. `halted` starts but does not fire jobs until `Scheduler.resume()` is called.

## Start mode

Pure programmatic scheduling, with no `@Scheduled` method in the application:

```properties
quarkus.scheduler.start-mode=forced
```

Halted start, for initialization that must finish before jobs run:

```properties
quarkus.scheduler.start-mode=halted
```

## Disabling the scheduler in tests

```properties
%test.quarkus.scheduler.enabled=false
```

With `enabled=false`, the scheduler is not started and no job runs. A test can still call a `@Scheduled` method directly on the injected bean. Such a call bypasses the scheduler, so `concurrentExecution` and `skipExecutionIf` do not apply to it. `Scheduler` methods throw, see [gotchas.md](./gotchas.md).

`start-mode=halted` starts the scheduler, but no job runs until `Scheduler.resume()`. Use it when a test resumes the scheduler on purpose, or when a bean schedules jobs at startup: with `enabled=false`, the application then does not start.

## Quartz with a JDBC store

```properties
quarkus.quartz.clustered=true
quarkus.quartz.store-type=jdbc-cmt
```

The JDBC store needs `quarkus-agroal`, a datasource, and the Quartz tables, which are not created automatically. The complete setup is in [patterns.md](./patterns.md#clustered-quartz-with-a-jdbc-store).

## Misfire policy per job

```properties
quarkus.quartz.misfire-policy."daily-report"=ignore-misfire-policy
```

The key is the job `identity`. Trigger-type defaults are `quarkus.quartz.cron-trigger.misfire-policy` and `quarkus.quartz.simple-trigger.misfire-policy`.

## See Also

- [api.md](./api.md) - Attributes and APIs these keys affect
- [patterns.md](./patterns.md) - Full clustered Quartz setup
- [gotchas.md](./gotchas.md) - Symptoms caused by these keys
