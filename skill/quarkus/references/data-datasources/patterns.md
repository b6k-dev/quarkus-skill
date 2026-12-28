# Quarkus Datasources and Transactions Usage Patterns

Use these patterns for task-shaped datasource and transaction setups in Quarkus.

## Pattern: Select an active datasource at runtime with profiles

When to use:

- The application must choose one of several predefined datasources at startup without rebuilding.

Example:

```properties
quarkus.datasource.pg.db-kind=postgresql
quarkus.datasource.pg.active=false
%pg.quarkus.datasource.pg.active=true
%pg.quarkus.datasource.pg.jdbc.url=jdbc:postgresql://db.internal:5432/app

quarkus.datasource.oracle.db-kind=oracle
quarkus.datasource.oracle.active=false
%oracle.quarkus.datasource.oracle.active=true
%oracle.quarkus.datasource.oracle.jdbc.url=jdbc:oracle:thin:@db.internal:1521/app
```

Steps:

- Start the application with `-Dquarkus.profile=prod,pg` or `-Dquarkus.profile=prod,oracle` (or set `QUARKUS_PROFILE`).
- Dev Services do not start for a datasource with `active=false`. In dev mode, use `-Dquarkus.profile=dev,pg` with a `%dev.` URL, or set `%dev.quarkus.datasource.pg.active=true` to get a container.
- Do not inject one of these datasources directly; startup fails for the inactive one. Inject `@Any InjectableInstance<AgroalDataSource>` and call `getActive()`, see [api.md](./api.md#activate-and-deactivate-at-runtime).
- Deactivate everything that uses the inactive datasource, for example its persistence unit with `quarkus.hibernate-orm.oracle.active=false`. See [../data-orm-advanced/patterns.md](../data-orm-advanced/patterns.md).

## Pattern: Use multiple JDBC datasources in one XA transaction

When to use:

- Two or more JDBC datasources must commit or roll back atomically.

Example:

```properties
quarkus.datasource.users.db-kind=postgresql
%prod.quarkus.datasource.users.jdbc.url=jdbc:postgresql://users-db.internal:5432/users
quarkus.datasource.users.jdbc.transactions=xa

quarkus.datasource.inventory.db-kind=postgresql
%prod.quarkus.datasource.inventory.jdbc.url=jdbc:postgresql://stock-db.internal:5432/inventory
quarkus.datasource.inventory.jdbc.transactions=xa
```

Steps:

- Allow XA on the database servers. For PostgreSQL, set `max_prepared_transactions` to at least the number of parallel XA transactions. Its default `0` makes the commit fail with `prepared transactions are disabled`. Dev Services set it for you.
- Keep the transaction log on storage that survives a restart, or [in a database](#pattern-store-transaction-logs-in-a-jdbc-datasource). The recovery of an interrupted commit needs it.
- Inject both datasources with `@DataSource` (see `api.md`) and perform the work in one `@Transactional` method or `QuarkusTransaction` boundary.
- A rollback in one datasource rolls back every datasource enrolled in the transaction.
- If exactly one datasource cannot use XA, Last Resource Commit Optimization (LRCO) still supports the transaction when every other datasource uses XA.
- XA is not supported for reactive datasources.
- If one datasource rollback does not need to roll back the others, avoid XA and use separate transactions instead (next pattern).

## Pattern: Split work across transactions without XA

When to use:

- Each step can commit independently, or XA is unavailable for one or more datasources.

Example:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.transaction.Transactional;

@ApplicationScoped
public class AuditService {
    @Transactional(Transactional.TxType.REQUIRES_NEW)
    public void recordAudit() {
        // runs in a new transaction; an existing transaction is suspended and resumed afterward
    }
}
```

Steps:

- Put the independent step in `QuarkusTransaction.requiringNew().run(...)` or in a separate CDI bean method annotated with `@Transactional(REQUIRES_NEW)`, so an existing transaction is suspended.
- Use an injected `UserTransaction` for more complex multi-step boundaries; do not use it inside a method whose transaction was started by `@Transactional`.
- Do not set `quarkus.transaction-manager.unsafe-multiple-last-resources` to `allow` or `warn-first`. Those deprecated values let several non-XA datasources join one transaction, and the commit is not coordinated across them.

## Pattern: Store transaction logs in a JDBC datasource

When to use:

- The application has no persistent volume for the Narayana transaction log, such as a container without persistent storage.

Example:

```properties
quarkus.transaction-manager.object-store.type=jdbc
quarkus.transaction-manager.object-store.datasource=txlog
quarkus.transaction-manager.object-store.create-table=true
quarkus.datasource.txlog.jdbc.transactions=disabled
```

Steps:

- Configure the named datasource used for the log store with normal datasource connection properties.
- Set `quarkus.transaction-manager.object-store.create-table=true` during the initial setup to create the log table; `drop-table` and `create-table` default to `false`.
- Set `quarkus.datasource.txlog.jdbc.transactions=disabled` on the datasource that writes the transaction logs to avoid an Agroal transaction-check conflict.
- Other JDBC datasources that participate in XA transactions need `quarkus.datasource[.<name>].jdbc.transactions=xa`.
- Recovery starts automatically when XA JDBC datasources are detected. For other XA resource providers such as pooled JMS, set `quarkus.transaction-manager.enable-recovery=true`; set it to `false` to disable recovery explicitly.
- In cloud-native deployments, also provide a stable unique `quarkus.transaction-manager.node-name` and a steady IP address. The node name is limited to 28 bytes; `quarkus.transaction-manager.shorten-node-name-if-necessary=true` hashes and shortens longer names.

## Pattern: Use time-limited credentials

When to use:

- A credentials provider returns credentials that expire, such as the Vault extension.

Example:

```properties
quarkus.datasource.jdbc.max-lifetime=60m
```

Steps:

- Configure `quarkus.datasource.credentials-provider=<name>` (and `credentials-provider-name` when selecting a named provider bean).
- Keep `quarkus.datasource.username` only if the provider supplies the password alone; omit it when the provider returns both username and password.
- Credentials are not refreshed automatically. Set the pool `max-lifetime` shorter than the credential expiration time, and set the same for reactive datasources via `quarkus.datasource.reactive.max-lifetime` when applicable.
- The developer is responsible for choosing a `max-lifetime` below the actual credential expiration.

## Pattern: Use Dev Services for a database in dev and test

When to use:

- Dev or test mode needs a zero-config database, and a Docker or Podman runtime is available for container-based databases. H2 runs in-process.

Example:

```properties
quarkus.datasource.db-kind=postgresql
quarkus.datasource.devservices.init-script-path=db/init.sql
```

Steps:

- Add the JDBC or reactive extension for the database and omit the JDBC or reactive URL, username, and password in dev and test mode. Quarkus starts the database automatically.
- Supported Dev Services databases: DB2, H2, MariaDB, Microsoft SQL Server, MySQL, Oracle Express Edition, and PostgreSQL. DB2 and Microsoft SQL Server are proprietary and require license acceptance.
- Keep production connection details under `%prod.` so they are not applied in dev mode and do not prevent Dev Services from starting (see `configuration.md`).
- Default login credentials: `quarkus` / `quarkus` with database name `quarkus` (or the datasource name) for PostgreSQL, MariaDB, MySQL, DB2, and H2. Microsoft SQL Server uses `sa` / `Quarkus123`, does not allow overriding the username or database name, and accepts only a password override.
- Override database name, username, or password with `quarkus.datasource.devservices.db-name`, `.username`, and `.password` where the database supports it.
- Customize the container with `quarkus.datasource.devservices.image-name`, `.port` (fixed port instead of random), `.show-logs=true`, `.init-script-path` (classpath SQL scripts), `.container-env."ENV"=value`, `.container-properties."key"=value`, or `.properties."key"=value` (added to the connection URL).
- Map host or classpath paths into the container with `quarkus.datasource.devservices.volumes."/host/path"=/container/path` or `quarkus.datasource.devservices.volumes."classpath\:./file"=/container/path`; the colon in `classpath:` must be escaped in `.properties` files.
- For DB2 or Microsoft SQL Server, add the image name and tag to `src/main/resources/container-license-acceptance.txt`, or pass the vendor acceptance variable with `quarkus.datasource.devservices.container-env.ACCEPT_EULA=Y` (MSSQL) or `quarkus.datasource.devservices.container-env.LICENSE=accept` (DB2).
- Disable Dev Services for one datasource with `quarkus.datasource.devservices.enabled=false`, or for all extensions with `quarkus.devservices.enabled=false`.
- Compose Dev Services is supported with `compose-devservices.yml`; see `dev-services` for general Dev Services behavior.

## Pattern: Test with an in-memory H2 database

When to use:

- Neither Dev Services nor an external database is available, or the test needs a fast local database in JVM mode.

Example:

```properties
quarkus.datasource.db-kind=h2
%test.quarkus.datasource.jdbc.url=jdbc:h2:mem:test
```

Steps:

- Embedded H2 works in JVM mode. Do not embed H2 in a native image; use a remote database or Dev Services instead.
- For integration tests that also run the application as a native executable, add `io.quarkus:quarkus-test-h2`, annotate any test class with `@QuarkusTestResource(H2DatabaseTestResource.class)` (`io.quarkus.test.common.QuarkusTestResource`, `io.quarkus.test.h2.H2DatabaseTestResource`), and configure `%test.quarkus.datasource.jdbc.url=jdbc:h2:tcp://localhost/mem:test`. The test resource starts and stops the managed H2 database for the test run.
- Prefer testing against the production database via Dev Services when possible; H2 behavior can differ from the production database.

## See Also

- [../data-orm-advanced/README.md](../data-orm-advanced/README.md) - Several persistence units, and units that are switched off at runtime
