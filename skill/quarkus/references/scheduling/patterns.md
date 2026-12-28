# Quarkus Scheduling Patterns

Use this file for task-shaped recipes. API details are in [api.md](./api.md); keys are in [configuration.md](./configuration.md).

## Configurable job

Read the cron expression from configuration and keep a working default:

```java
@ApplicationScoped
public class ReportJobs {

    @Inject
    ReportService reports;

    @Scheduled(cron = "${report.cron:0 0 6 * * ?}", identity = "daily-report")
    void daily() {
        reports.generateDaily();
    }
}
```

## Disabling a job

Use a property expression with `off` as the fallback. The job is not registered when the property is missing or `off`:

```java
@Scheduled(every = "${sync.every:off}", identity = "sync")
void sync() {
    orders.sync();
}
```

```properties
sync.every=30s
```

Setting `sync.every=off` or `sync.every=disabled` also disables the job. `Scheduler.getScheduledJob("sync")` returns `null` for a disabled job.

## Skipping overlapping runs

Use `SKIP` when a run may take longer than the interval and the next run must not start early:

```java
@Scheduled(every = "1m", concurrentExecution = Scheduled.ConcurrentExecution.SKIP)
void reconcile() {
    ledger.reconcile();
}
```

Skipped runs fire `SkippedExecution`. Count them in a listener if you need a metric.

The check covers one application instance. With several instances, use `@Nonconcurrent` and the [clustered JDBC store](#clustered-quartz-with-a-jdbc-store).

## Let a running job finish at shutdown

At shutdown, Quarkus closes the CDI container and the database connections even if a job still runs. The next bean call or query of the job then fails, for example with `EntityManagerFactory is closed`. `ShutdownEvent` comes before that, so wait there until the job has ended:

```java
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.ReentrantLock;
import io.quarkus.runtime.ShutdownEvent;
import io.quarkus.scheduler.Scheduled;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;
import jakarta.inject.Inject;

@ApplicationScoped
class InvoiceJob {
    private final ReentrantLock running = new ReentrantLock();
    private volatile boolean stopping;

    @Inject
    InvoiceService invoices;

    @Scheduled(every = "10m", concurrentExecution = Scheduled.ConcurrentExecution.SKIP)
    void sendInvoices() {
        running.lock();
        try {
            while (!stopping && invoices.sendNextBatch()) {
            }
        } finally {
            running.unlock();
        }
    }

    void onShutdown(@Observes ShutdownEvent event) throws InterruptedException {
        stopping = true;
        running.tryLock(25, TimeUnit.SECONDS);
    }
}
```

- `sendNextBatch()` is a `@Transactional` method of another bean. It processes a small batch and returns `false` when nothing is left. A later run continues where this one stopped, also after a crash.
- The platform must wait longer than `tryLock`. Kubernetes kills the container after `terminationGracePeriodSeconds`, and the manifests that Quarkus generates set 10 seconds. See [../kubernetes/patterns.md](../kubernetes/patterns.md#pattern-roll-out-without-dropped-requests).
- `quarkus.thread-pool.shutdown-interrupt` (default `10S`) and `quarkus.quartz.shutdown-wait-time` do not replace this wait. They give a job more time, but its beans and connections are already closed.

## Pure programmatic scheduling

Create jobs at startup when no `@Scheduled` method exists. Force the start mode, then schedule:

```properties
quarkus.scheduler.start-mode=forced
```

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Observes;
import jakarta.inject.Inject;

import io.quarkus.runtime.StartupEvent;
import io.quarkus.scheduler.Scheduler;

@ApplicationScoped
public class DynamicJobs {

    @Inject
    Scheduler scheduler;

    @Inject
    MonitorService monitor;

    void onStart(@Observes StartupEvent event) {
        scheduler.newJob("heartbeat")
                .setInterval("30s")
                .setTask(execution -> monitor.heartbeat())
                .schedule();
    }
}
```

Remove a job with `scheduler.unscheduleJob("heartbeat")`.

## Clustered Quartz with a JDBC store

Use this setup when a job must run once across several instances and survive restarts. The first start needs care, because instances that start together can fail; see [gotchas.md](./gotchas.md#runtime-jobs-that-do-not-run).

Dependencies:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-quartz</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-agroal</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-jdbc-postgresql</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-flyway</artifactId>
</dependency>
```

Configuration:

```properties
quarkus.quartz.clustered=true
quarkus.quartz.store-type=jdbc-cmt
quarkus.datasource.db-kind=postgresql
%prod.quarkus.datasource.jdbc.url=${DB_URL}
%prod.quarkus.datasource.username=${DB_USER}
%prod.quarkus.datasource.password=${DB_PASSWORD}
quarkus.flyway.migrate-at-start=true
```

Table DDL: copy `org/quartz/impl/jdbcjobstore/tables_postgres.sql` from the Quartz jar that the Quarkus BOM manages into `src/main/resources/db/migration/V1__quartz.sql`. The script drops and recreates the `QRTZ_` tables, so run it once as the first migration. Other databases have their own `tables_<vendor>.sql` file.

Jobs:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import io.quarkus.quartz.Nonconcurrent;
import io.quarkus.scheduler.Scheduled;

@ApplicationScoped
public class InvoiceJobs {

    @Inject
    InvoiceService invoices;

    @Nonconcurrent
    @Scheduled(every = "10m", identity = "send-invoices", description = "Sends open invoices")
    void sendInvoices() {
        invoices.sendOpen();
    }
}
```

Each trigger fires in one instance. Without `@Nonconcurrent`, a second instance can start the next run while the first run is still working. Job and trigger rows are stored in `QRTZ_JOB_DETAILS` and `QRTZ_TRIGGERS`.

## See Also

- [../data-datasources/README.md](../data-datasources/README.md) - Datasource and transaction configuration used by the JDBC store
- [../mailer/README.md](../mailer/README.md) - Sending mail from a job
- [../kubernetes/README.md](../kubernetes/README.md) - Rolling updates and the termination grace period
