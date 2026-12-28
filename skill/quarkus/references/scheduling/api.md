# Quarkus Scheduling API Reference

Use this file for `@Scheduled`, the `Scheduler` bean, programmatic jobs, scheduler events, and the Quartz API.

## Dependencies

In-memory scheduler:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-scheduler</artifactId>
</dependency>
```

Quartz replaces the in-memory scheduler. Add it for persistent or clustered jobs:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-quartz</artifactId>
</dependency>
```

The Quartz JDBC store also needs `quarkus-agroal` and a database driver, for example `quarkus-jdbc-postgresql`. See [Clustered Quartz with a JDBC store](./patterns.md#clustered-quartz-with-a-jdbc-store).

## `@Scheduled`

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import io.quarkus.scheduler.Scheduled;

@ApplicationScoped
public class ReportJobs {

    @Inject
    ReportService reports;

    @Scheduled(cron = "0 15 10 * * ?", timeZone = "Europe/Prague")
    void dailyReport() {
        reports.generateDaily();
    }

    @Scheduled(every = "10s", identity = "cache-refresh")
    void refresh() {
        reports.refreshCache();
    }
}
```

Rules:

- A scheduled method must not be private or abstract. It must return `void` or `Uni<Void>`, and take no parameters or one `ScheduledExecution`.
- Declare exactly one trigger: `cron` or `every`. If both are set, `cron` wins.
- The default cron syntax is Quartz with six fields (seconds first). A five-field expression fails the build.
- `every` takes an ISO-8601 duration or a short form: `1s`, `15m`, `2h`, `1d`. Milliseconds (`200ms`) fail the build. Values below one second are not reliable.
- A literal `cron = "off"` or `"disabled"` fails the build. Disable with a property expression, see [Disabling a job](./patterns.md#disabling-a-job).

Execution attributes:

| Attribute | Effect |
|-----------|--------|
| `identity` | Name for `Scheduler` calls and logs. Generated when omitted |
| `delayed = "5s"` | Delays the first execution. The first fire happens about five seconds after the trigger starts |
| `concurrentExecution = Scheduled.ConcurrentExecution.SKIP` | Skips a run while a previous run of the same method is still running in this application instance. Other instances are not checked. The default is `PROCEED`, which allows overlap |
| `skipExecutionIf = Gate.class` | Skips a run when the predicate returns `true`, see below |
| `timeZone = "Europe/Prague"` | Time zone for the cron expression |
| `description` | Up to 250 characters. With the Quartz JDBC store it is saved in the `DESCRIPTION` column |
| `executeWith = Scheduled.SIMPLE` | Chooses the scheduler implementation when several are active |

Skip predicate. It must be exactly one CDI bean of that type, or a class with a public no-argument constructor:

```java
import io.quarkus.scheduler.Scheduled;
import io.quarkus.scheduler.ScheduledExecution;
import jakarta.inject.Singleton;
import jakarta.inject.Inject;

@Scheduled(every = "1s", skipExecutionIf = Gate.class)
void poll() {
    client.fetch();
}

@Singleton
class Gate implements Scheduled.SkipPredicate {

    @Inject
    Connector connector;

    @Override
    public boolean test(ScheduledExecution execution) {
        return !connector.ready();
    }
}
```

## Long-running and async methods

A method that returns `Uni<Void>` runs on the Vert.x event loop. Use it when the body is non-blocking, for example with a reactive client:

```java
import io.smallrye.mutiny.Uni;
import io.quarkus.scheduler.Scheduled;

@Scheduled(every = "10s")
Uni<Void> poll() {
    return client.fetch().replaceWithVoid();
}
```

A `void` method runs on a worker thread and may block. For jobs that take longer than a few seconds, see [Let a running job finish at shutdown](./patterns.md#let-a-running-job-finish-at-shutdown). Annotate the method with `@RunOnVirtualThread` to run it on a virtual thread:

```java
import io.smallrye.common.annotation.RunOnVirtualThread;

@RunOnVirtualThread
@Scheduled(every = "1m")
void sync() {
    orders.sync();
}
```

## `Scheduler` bean

```java
import io.quarkus.scheduler.Scheduler;
import io.quarkus.scheduler.Trigger;

@Inject
Scheduler scheduler;

scheduler.pause("cache-refresh");                      // one job
boolean paused = scheduler.isPaused("cache-refresh");
scheduler.resume("cache-refresh");

scheduler.pause();                                     // all jobs
boolean running = scheduler.isRunning();               // false now, isPaused(...) does not show this
scheduler.resume();

Trigger trigger = scheduler.getScheduledJob("cache-refresh"); // null when an off expression disabled the job
```

`Scheduler.getScheduledJobs()` returns every `Trigger`. `Trigger` provides `getNextFireTime()`, `getPreviousFireTime()`, and `isOverdue()`.

## Programmatic jobs

```java
@Inject
Scheduler scheduler;

scheduler.newJob("sync-orders")
        .setInterval("30s")
        .setTask(execution -> orders.sync())
        .schedule();

scheduler.unscheduleJob("sync-orders");
```

Use `setCron("0 0/5 * * * ?")` instead of `setInterval`. A method with `@Scheduled` is not required, but the scheduler must be started. See [Pure programmatic scheduling](./configuration.md#start-mode).

Calls on `Scheduler` throw `UnsupportedOperationException: Scheduler was not started` when the scheduler is not started, for example with `quarkus.scheduler.enabled=false`.

## Scheduler events

Observe these CDI events to log or count executions:

| Event | Fired when |
|-------|------------|
| `io.quarkus.scheduler.SkippedExecution` | A run is skipped (concurrent run, skip predicate). `getExecution()` returns the execution |
| `io.quarkus.scheduler.FailedExecution` | A run throws. `getException()` returns the cause |
| `io.quarkus.scheduler.StartedExecution` | A run starts |
| `io.quarkus.scheduler.SuccessfulExecution` | A run completes |

```java
import jakarta.enterprise.event.Observes;
import io.quarkus.scheduler.FailedExecution;

void onFailed(@Observes FailedExecution event) {
    alerts.raise(event.getException());
}
```

## Quartz API

With `quarkus-quartz`, inject `QuartzScheduler` for Quartz-specific job definitions and the underlying `org.quartz.Scheduler`:

```java
import io.quarkus.quartz.QuartzScheduler;

@Inject
QuartzScheduler quartz;

quartz.newJob("reindex")
        .setCron("0 0 2 * * ?")
        .setNonconcurrent()
        .setTask(execution -> search.reindex())
        .schedule();

org.quartz.Scheduler raw = quartz.getScheduler();
```

`setNonconcurrent()` is a Quartz-only option. Use `io.quarkus.quartz.Nonconcurrent` on a `@Scheduled` method for the same behavior:

```java
import io.quarkus.quartz.Nonconcurrent;

@Nonconcurrent
@Scheduled(every = "1s", identity = "slow")
void slow() {
    work.run();
}
```

A method with `@Nonconcurrent` never overlaps with itself. With a clustered JDBC store, this holds for all instances together. The `SkippedExecution` event is not fired for these skips.

A Quartz `Job` class is a CDI bean and supports injection:

```java
import jakarta.inject.Inject;

import org.quartz.Job;
import org.quartz.JobExecutionContext;

public class ExportJob implements Job {

    @Inject
    ExportService exports;

    @Override
    public void execute(JobExecutionContext context) {
        exports.run();
    }
}
```

Schedule it at startup with the Quartz `Scheduler`. The second argument of `scheduleJobs`, `true`, replaces a job that is already in a JDBC store, so a changed cron expression takes effect:

```java
import java.util.Map;
import java.util.Set;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;
import jakarta.inject.Inject;

import org.quartz.CronScheduleBuilder;
import org.quartz.JobBuilder;
import org.quartz.JobDetail;
import org.quartz.Scheduler;
import org.quartz.SchedulerException;
import org.quartz.Trigger;
import org.quartz.TriggerBuilder;

import io.quarkus.runtime.StartupEvent;

@ApplicationScoped
public class ExportSchedule {

    @Inject
    Scheduler quartz;

    void onStart(@Observes StartupEvent event) throws SchedulerException {
        JobDetail job = JobBuilder.newJob(ExportJob.class).withIdentity("export").build();
        Trigger trigger = TriggerBuilder.newTrigger()
                .withIdentity("export")
                .withSchedule(CronScheduleBuilder.cronSchedule("0 0 2 * * ?"))
                .build();
        quartz.scheduleJobs(Map.of(job, Set.of(trigger)), true);
    }
}
```

Without any `@Scheduled` method in the application, this also needs `quarkus.scheduler.start-mode=forced`.

## See Also

- [configuration.md](./configuration.md) - Start mode, cron syntax, Quartz store keys
- [patterns.md](./patterns.md) - Configurable jobs and the clustered Quartz setup
- [gotchas.md](./gotchas.md) - Build errors and runtime symptoms
