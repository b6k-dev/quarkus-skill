# Quarkus Scheduling Reference

Use this module when the task is about running code periodically: `@Scheduled` methods, cron or interval triggers, disabling or skipping runs, pausing jobs, programmatic jobs, or persistent and clustered jobs with Quartz.

## Overview

- `quarkus-scheduler` provides `@Scheduled` and a lightweight in-memory scheduler.
- `quarkus-quartz` replaces that scheduler with Quartz. Use it for persistent jobs, clustering, and direct access to the Quartz API.
- Scheduled methods run on a worker thread by default. Methods that return `Uni<Void>` run on the Vert.x event loop.
- Jobs run in every application instance unless Quartz with a JDBC store coordinates them.
- At shutdown, the database connections close even if a job still runs. A job that needs them must be awaited, see [patterns.md](./patterns.md#let-a-running-job-finish-at-shutdown).

## General guidelines

- Give each job an explicit `identity` when you need to pause, resume, or look it up.
- Keep the scheduled method thin: inject a service and call it.
- Do not block the event loop from a `Uni<Void>` method. Return `void` for blocking work.
- Use `quarkus.scheduler.*` for the in-memory scheduler and `quarkus.quartz.*` for Quartz. Both are configured in the same module.

## Scope split

- Transactions around a scheduled method belong to `data-datasources`.
- Sending mail from a job belongs to `mailer`.
- Virtual threads and the event loop in depth belong to `concurrency`.
- Scheduler control in `@QuarkusTest` belongs to `testing`.
- Metrics and tracing signals belong to `observability-metrics` and `observability-tracing`.

## Quick Routing

1. `@Scheduled` attributes, `Scheduler`, programmatic jobs, events, Quartz API -> `api.md`
2. Cron and interval keys, start mode, Quartz store and clustering -> `configuration.md`
3. Repeatable setups, including the persistent Quartz cluster -> `patterns.md`
4. Build errors, jobs that do not run, overlap, and store problems -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - `@Scheduled`, `Scheduler`, programmatic jobs, events, and Quartz APIs
- [configuration.md](./configuration.md) - Scheduler and Quartz configuration keys
- [patterns.md](./patterns.md) - Configurable jobs, overlap, shutdown, programmatic jobs, and a clustered Quartz setup
- [gotchas.md](./gotchas.md) - Build errors and runtime symptoms

## See Also

- [../mailer/README.md](../mailer/README.md) - Sending mail from scheduled jobs
- [../data-datasources/README.md](../data-datasources/README.md) - Datasource behind the Quartz JDBC store and transactions
- [../concurrency/README.md](../concurrency/README.md) - Event loop, worker threads, and virtual threads
- [../dependency-injection/README.md](../dependency-injection/README.md) - Scopes of the beans that hold scheduled methods
- [../testing/README.md](../testing/README.md) - Testing applications with scheduled jobs
