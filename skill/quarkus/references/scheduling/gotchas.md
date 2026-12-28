# Quarkus Scheduling Gotchas

Symptoms and fixes for `@Scheduled`, the `Scheduler`, and Quartz.

## Build errors

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `Invalid every() expression` at build | The value is not an ISO-8601 duration or short form, for example `200ms` | Use seconds or larger units, for example `1s` |
| `Invalid cron() expression` at build with "contains 1 parts" | A literal `off` or `disabled` is parsed as a cron expression | Use a property expression: `cron = "${job.cron:off}"` |
| `Invalid cron() expression` at build with a five-field expression | Default cron syntax is Quartz, which needs six or seven fields | Write six fields, or set `quarkus.scheduler.cron-type` to match your syntax |
| Build fails with "The Agroal extension is missing" | Quartz JDBC store without `quarkus-agroal` | Add `quarkus-agroal` |

## Runtime: jobs that do not run

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Job never runs and `getScheduledJob(identity)` returns `null` | The expression resolved to `off` or `disabled` | Set the property, see [patterns.md](./patterns.md#disabling-a-job) |
| `UnsupportedOperationException: Scheduler was not started` when calling `newJob(...).schedule()` | No `@Scheduled` method, so the default start mode does not start the scheduler | Set `quarkus.scheduler.start-mode=forced` |
| No job fires after startup, and `Scheduler.isStarted()` is `true` | Start mode is `halted` | Call `scheduler.resume()` |
| Every instance runs the same job | The default `ram` store with `clustered=false` does not coordinate instances | Set `quarkus.quartz.clustered=true` and `store-type=jdbc-cmt` |
| Startup fails with `Unable to create Scheduler` and `relation "qrtz_triggers" does not exist` | Quartz tables were not created | Add the Quartz DDL as a Flyway migration, see [patterns.md](./patterns.md#clustered-quartz-with-a-jdbc-store) |
| Startup fails with `ObjectAlreadyExistsException: Unable to store Job` for a job from your own code | `quartz.scheduleJob(job, trigger)` is called for a job that is already in the JDBC store | Use `quartz.scheduleJobs(Map.of(job, Set.of(trigger)), true)`, see [api.md](./api.md#quartz-api) |
| Several instances start together, and one fails with `Unable to create Scheduler`, caused by `LockException: Failure obtaining db row lock` or by `ObjectAlreadyExistsException` for a `@Scheduled` job | The instances insert the same new rows into the Quartz tables. This happens at the first start and when a new job is added | Start the failed instance again, or start one instance before the others. Later starts work, because the rows exist |
| `UnsupportedOperationException: Scheduler was not started` from `getScheduledJob` | `quarkus.scheduler.enabled=false` leaves the scheduler stopped | Do not call `Scheduler` methods when it is disabled, or guard the call |
| Startup fails with `Quartz scheduler is either explicitly disabled ... or no @Scheduled methods were found` | A bean uses `org.quartz.Scheduler` at startup, but the scheduler is not started | Set `quarkus.scheduler.start-mode=forced`. In tests, use `start-mode=halted` instead of `enabled=false` |

## Runtime: overlap and blocking

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Two runs of the same job execute at once | Default `concurrentExecution` allows overlap. `SKIP` checks one instance only | With one instance, use `concurrentExecution = SKIP`. With several, use `@Nonconcurrent` and the clustered Quartz JDBC store |
| A job fails during a deployment with `EntityManagerFactory is closed`, `ArC container not initialized`, or `InterruptedException` | The job still runs while Quarkus shuts down. The container and the connections close at once, and worker threads are interrupted after 10 seconds | Wait for the job in a `ShutdownEvent` observer, see [patterns.md](./patterns.md#let-a-running-job-finish-at-shutdown) |
| A `Uni<Void>` method logs that a Vert.x thread is blocked | Methods that return `Uni<Void>` run on the event loop | Return `void`, or use a non-blocking client |

## Runtime: failing runs

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Error is logged on every interval and the job keeps running | A `void` or `Uni` method throws. The scheduler logs the failure and schedules the next run | Catch the exception in the method, or observe `FailedExecution` to alert |
| Build fails with `description() must not exceed 250 characters` | The `description` of a `@Scheduled` method is too long | Shorten it |

## See Also

- [configuration.md](./configuration.md) - Keys behind start mode and store type
- [api.md](./api.md) - Attributes and APIs referenced here
