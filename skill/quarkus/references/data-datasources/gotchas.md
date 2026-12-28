# Quarkus Datasources and Transactions Gotchas

Common datasource and transaction pitfalls, symptoms, and fixes.

## Datasource configuration and activation

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Startup fails with `InactiveBeanException: Bean is not active`, and the message lists the injection points | A bean injects a datasource that is inactive: `active=false`, or no JDBC URL in the active profile | Set the URL, or inject `@Any InjectableInstance<AgroalDataSource>` and call `getActive()` |
| A named datasource such as `my-ds` stays inactive in production, although `QUARKUS_DATASOURCE_MY_DS_JDBC_URL` is set | Quarkus cannot match the variable to a name with a hyphen or a capital letter | Use a name such as `orders`, or read a variable of your own (see [configuration](../configuration/configuration.md#names-with-user-defined-segments)) |
| Named datasource is never created | It sets no build-time property | Set at least `quarkus.datasource.<name>.db-kind` (usually) or a Dev Services property |
| The build fails with `Unsatisfied dependency for type javax.sql.DataSource`, and the log shows `no JDBC datasources have been defined` | Several JDBC drivers are present, and `db-kind` is missing. Quarkus then creates no datasource, even when a URL is set | Set `quarkus.datasource.db-kind` |
| The build fails with `Unable to find a JDBC driver corresponding to the database kind` | The JDBC extension is missing, or none exists for the database | Add the extension. For another driver, add `quarkus-agroal` and set `db-kind=other` and `quarkus.datasource.jdbc.driver` |
| Startup fails after deactivating a datasource | Another extension still consumes that datasource | Deactivate the consuming extension too, for example `quarkus.hibernate-orm."<name>".active=false` |
| Writes are rejected on a read-only pool | `quarkus.datasource.jdbc.read-only=true` creates connections with `Connection.setReadOnly(true)`, and the JDBC driver is responsible for enforcing read-only mode | Route writes to the primary pool and use the read-only pool only for read replicas |

## Pool behavior and Dev Services

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| PostgreSQL refuses connections with `sorry, too many clients already` | The pools of all instances together exceed `max_connections` of the server (default `100`). One pool can already take 50 | Lower `quarkus.datasource.jdbc.max-size`, or put a connection pooler in front of the database |
| Requests time out waiting for a connection | The pool is too small for concurrent demand; default acquisition timeout is 5 seconds | Size `max-size` for the workload, close JDBC resources promptly, and use leak detection to find connections that are not returned |
| Leak detection is on, but the log shows nothing | Quarkus sets the log category `io.agroal.pool` to `WARN`, and a lower root level does not change that. Leaks are logged with `INFO` or `DEBUG` | Set the level of the category, see [configuration.md](./configuration.md#leak-detection) |
| The log shows `Connection leak of ...` or `JDBC resources leaked` | A connection is held longer than the leak interval, or it returned to the pool with open statements | Close connections, statements, and result sets with try-with-resources |
| Dev Services do not start in dev or test | Dev Services are disabled explicitly, or a JDBC or reactive URL is set so Dev Services are not enabled by default | Remove the explicit URL in dev/test or keep production connection details under `%prod.`; check `quarkus.datasource.devservices.enabled` and `quarkus.devservices.enabled` |
| A Dev Service container refuses to start for DB2 or Microsoft SQL Server | License acceptance is required | Add the image name and tag to `src/main/resources/container-license-acceptance.txt`, or set `quarkus.datasource.devservices.container-env.ACCEPT_EULA=Y` (MSSQL) or `quarkus.datasource.devservices.container-env.LICENSE=accept` (DB2) |
| Dev Service containers stay alive after dev mode or tests | Testcontainers reuse is enabled and containers were kept for reuse across runs | Set `quarkus.datasource.devservices.reuse=false` or stop and remove the containers manually |
| Reused Dev Service database has old schema or data | Container reuse preserves the database schema and table content | Disable reuse, or manage the schema explicitly with Flyway, Liquibase, or Hibernate ORM schema management |
| Data in a mounted Dev Service volume is wiped on startup | Hibernate ORM drops and recreates the schema on startup by default with Dev Services | Set `quarkus.hibernate-orm.schema-management.strategy=none` or `validate`, or manage schema changes with migrations |

## Transactions and XA

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `SQLException` with cause `Failed to enlist` when a second datasource is used in one transaction | Multiple non-XA datasources in one transaction; the default `quarkus.transaction-manager.unsafe-multiple-last-resources=fail` rejects it | Set `quarkus.datasource[.<name>].jdbc.transactions=xa` for every relevant datasource, or split the work with `QuarkusTransaction.requiringNew()` or `@Transactional(REQUIRES_NEW)` |
| XA works in dev and test, and the commit fails in production with `RollbackException` and `prepared transactions are disabled` | PostgreSQL has `max_prepared_transactions=0` by default. Dev Services set it to `100` | Set `max_prepared_transactions` on the server to at least the number of parallel XA transactions, and restart it |
| `BlockingOperationNotAllowedException: @Transactional cannot start a JTA transaction within a reactive pipeline` | A method that returns `Uni` runs on the event loop | Add `@Blocking`, or use the transactions of the reactive client |
| Partial writes remain after a checked exception | `@Transactional` rolls back on runtime exceptions by default, not checked exceptions | Add the exception to `rollbackOn`, or mark the transaction rollback-only |
| `UserTransaction` fails inside a transactional method | A transaction was already started by `@Transactional` | Use `@Transactional` semantics or `QuarkusTransaction`; do not mix in `UserTransaction` inside that boundary |
| Long-running operation is rolled back at 60 seconds | Default transaction timeout is 60 seconds | Set `@TransactionConfiguration(timeout = ...)`, `TransactionRunnerOptions.timeout(...)`, `BeginOptions.timeout(...)`, or `quarkus.transaction-manager.default-transaction-timeout` |
| `@TransactionConfiguration` on a nested transactional method throws | The annotation may only be placed on the top-level method that starts the transaction | Move it to the entry method or class; remove it from nested methods |
| Reaper logs `TransactionReaper::check timeout`, `cancel ... returned, but worker is not done`, or zombie messages | Default 500 ms cancel wait periods are too aggressive in CPU-constrained environments and can declare zombies prematurely | Increase `quarkus.transaction-manager.reaper.cancel-wait-period` and `cancel-fail-wait-period` |
| XA recovery does not run for an XA datasource | `quarkus.transaction-manager.enable-recovery=false`, or per-datasource `jdbc.enable-recovery=false` | Enable recovery; incorrect recovery configuration can leave resources locked and cause data loss or unavailability |
| Oracle commits an unfinished transaction when its connection closes | Oracle unexpectedly commits uncommitted transactions on connection close | Keep the default Quarkus rollback interceptor; do not disable it with `-Dquarkus-oracle-no-automatic-rollback-on-connection-close=true` unless the behavior causes workload issues |

## Observability and credentials

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Datasource metrics are always zero | Metrics collection is disabled (`quarkus.datasource.metrics.enabled` defaults to `false`) | Set `quarkus.datasource.metrics.enabled=true` with a metrics extension such as `quarkus-micrometer-registry-prometheus`; `AgroalDataSource.getMetrics()` reports zero until then |
| `/q/health/ready` is DOWN while most datasources are healthy | A single datasource validation failure changes the whole check to DOWN | Fix the failing datasource, exclude it with `quarkus.datasource.<name>.health-exclude=true`, or disable the check with `quarkus.datasource.health.enabled=false` |
| Database connections fail after credentials rotate or expire | Pooled connections are not refreshed by the credentials provider | Set `jdbc.max-lifetime` (and `reactive.max-lifetime`) shorter than the credential lifetime |
| Startup fails with `unable to find credentials provider of type default` | Several `CredentialsProvider` beans exist, and none is selected | Annotate the providers with `@Named` and set `quarkus.datasource.credentials-provider-name` |
| The credentials provider is never called | Only `credentials-provider-name` is set | Also set `quarkus.datasource.credentials-provider`. Its value is passed to `getCredentials(...)` |
