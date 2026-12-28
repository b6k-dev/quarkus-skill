# Quarkus Datasources and Transactions API Reference

Use this file for JDBC driver dependencies, datasource injection and activation, and transaction APIs with short, copy-ready examples.

## Dependencies

Add Agroal and one JDBC driver extension for your database:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-agroal</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-jdbc-postgresql</artifactId>
</dependency>
```

`quarkus-hibernate-orm`, `quarkus-flyway`, and `quarkus-jdbc-postgresql` bring `quarkus-agroal` with them. Some drivers, such as `quarkus-jdbc-h2`, do not, and the compile then fails with `package io.agroal.api does not exist`. Built-in kinds, drivers, and JDBC URL examples:

| Database | Extension | `db-kind` | JDBC URL example |
|----------|-----------|-----------|------------------|
| H2 | `quarkus-jdbc-h2` | `h2` | `jdbc:h2:mem:test` |
| DB2 | `quarkus-jdbc-db2` | `db2` | `jdbc:db2://localhost:50000/MYDB` |
| MariaDB | `quarkus-jdbc-mariadb` | `mariadb` | `jdbc:mariadb://localhost:3306/test` |
| Microsoft SQL Server | `quarkus-jdbc-mssql` | `mssql` | `jdbc:sqlserver://localhost:1433;databaseName=AdventureWorks` |
| MySQL | `quarkus-jdbc-mysql` | `mysql` | `jdbc:mysql://localhost:3306/test` |
| Oracle | `quarkus-jdbc-oracle` | `oracle` | `jdbc:oracle:thin:@localhost:1521/ORCL_SVC` |
| PostgreSQL | `quarkus-jdbc-postgresql` | `postgresql` | `jdbc:postgresql://localhost:5432/hibernate_orm_test` |

- PostgreSQL accepts the aliases `pgsql` and `pg`.
- `db-kind` is required only when multiple drivers are present, except for named datasources, which must set at least one build-time property, usually `db-kind`.
- PostgreSQL defaults when omitted from the URL: host `localhost`, port `5432`, database name equal to the username.

For a custom JDBC driver:

```properties
quarkus.datasource.db-kind=other
quarkus.datasource.jdbc.driver=com.vendor.jdbc.VendorDriver
%prod.quarkus.datasource.jdbc.url=jdbc:vendor://db.internal:5000/app
%prod.quarkus.datasource.username=app
%prod.quarkus.datasource.password=${DB_PASSWORD}
```

Add the driver as a normal dependency. A custom driver works in JVM mode; a native executable needs an existing Quarkus extension or a custom one. Dev Services do not know the `other` kind.

`quarkus-agroal` also brings the transaction manager, so `@Transactional` needs no further dependency.

Reactive SQL client extensions (`quarkus-reactive-pg-client`, `quarkus-reactive-mysql-client`, `quarkus-reactive-mssql-client`, `quarkus-reactive-oracle-client`, `quarkus-reactive-db2-client`) are covered in `data-reactive`. When both a JDBC extension and a reactive extension for the same `db-kind` are present, Quarkus creates both datasources; disable one with `quarkus.datasource.jdbc=false` or `quarkus.datasource.reactive=false`.

## Get the datasource

Inject the default datasource without a qualifier:

```java
import io.agroal.api.AgroalDataSource;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class QueryService {
    @Inject
    AgroalDataSource defaultDataSource;
}
```

`AgroalDataSource` is a `javax.sql.DataSource` subtype. Inject `javax.sql.DataSource` when only standard JDBC methods are needed; use `AgroalDataSource` for methods such as `getMetrics()`.

Named datasources use the `@io.quarkus.agroal.DataSource` qualifier:

```java
import io.agroal.api.AgroalDataSource;
import io.quarkus.agroal.DataSource;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class NamedDataSourceService {
    @Inject
    @DataSource("users")
    AgroalDataSource usersDataSource;

    @Inject
    @DataSource("inventory")
    AgroalDataSource inventoryDataSource;
}
```

## Activate and deactivate at runtime

A datasource configured at build time is active by default when its URL is set at runtime; Quarkus starts its JDBC connection pool or reactive client at application startup. To deactivate it, set `quarkus.datasource[.<name>].active=false`, or omit the JDBC/reactive URL in production. In dev mode and tests, Dev Services provide a missing URL, so the datasource is active there. The build-time `db-kind` cannot change at runtime, so define one datasource per database kind and activate the right one.

An inactive datasource:

- does not connect during startup;
- does not contribute a health check;
- fails startup with `io.quarkus.arc.InactiveBeanException` when a bean injects it directly, for example with `@Inject @DataSource("users") AgroalDataSource`;
- can be injected as `Instance<AgroalDataSource>` or `InjectableInstance<AgroalDataSource>`; then only a method call on the inactive datasource throws `InactiveBeanException`;
- fails startup when another extension still uses it, for example a Hibernate ORM persistence unit with entities. Deactivate that extension too.

To select the one active datasource among several, inject an `InjectableInstance` with `@Any` and call `getActive()`. It throws `AmbiguousResolutionException` when more than one datasource is active:

```java
import io.agroal.api.AgroalDataSource;
import io.quarkus.arc.InjectableInstance;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Any;
import jakarta.inject.Inject;

@ApplicationScoped
public class ActiveDataSourceConsumer {
    @Inject
    @Any
    InjectableInstance<AgroalDataSource> dataSources;

    public AgroalDataSource activeDataSource() {
        return dataSources.getActive();
    }
}
```

A CDI producer that delegates to the active named datasource is another option; check `getHandle().getBean().isActive()` before retrieving a bean.

## Transactions

### Declarative boundaries with `@Transactional`

Use `jakarta.transaction.Transactional` on a method or class of a CDI bean:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.transaction.Transactional;

@ApplicationScoped
public class PaymentService {
    @Transactional
    public void pay() {
        // database work
    }
}
```

Transaction types:

| `TxType` | Behavior |
|----------|----------|
| `REQUIRED` | Default; starts a transaction if none exists, otherwise joins the existing one |
| `REQUIRES_NEW` | Starts a new transaction; suspends an existing transaction |
| `MANDATORY` | Fails if no transaction exists; otherwise joins it |
| `SUPPORTS` | Joins an existing transaction; otherwise runs without one |
| `NOT_SUPPORTED` | Suspends an existing transaction and runs without one |
| `NEVER` | Fails if a transaction exists; otherwise runs without one |

Rollback rules:

- By default, checked exceptions do not mark the transaction for rollback; instances of `RuntimeException` and its subclasses do.
- Override with `@Transactional(rollbackOn = ...)` or `@Transactional(dontRollbackOn = ...)`. Subclasses inherit the rule; if both match, `dontRollbackOn` takes precedence.
- Call `QuarkusTransaction.setRollbackOnly()` or inject `jakarta.transaction.TransactionManager` and call `setRollbackOnly()` to mark the current transaction for rollback.

### Transaction timeout with `@TransactionConfiguration`

Use `@TransactionConfiguration` together with `@Transactional` on the entry method or at class level:

```java
import io.quarkus.narayana.jta.runtime.TransactionConfiguration;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.transaction.Transactional;

@ApplicationScoped
public class TimeoutService {
    @Transactional
    @TransactionConfiguration(timeout = 5, timeoutFromConfigProperty = "app.transfer.timeout")
    public void transfer() {
        // database work
    }
}
```

- `timeout` is in seconds; `-1` means no timeout configured.
- `timeoutFromConfigProperty` names an integer property in seconds. If the property is set at runtime, it overrides the `timeout` fallback.
- A method-level configuration takes precedence over class-level configuration.
- Place the annotation only on the top-level method that starts the transaction; putting it on a nested transactional method throws an exception.
- The timeout is checked by the transaction manager, not by the running code. When it expires, the transaction is rolled back, but a blocked Java call is not interrupted. The next JDBC call fails with `SQLException` ("Failing fast as the transaction has rolled back"), and the transactional boundary throws `jakarta.transaction.RollbackException`.

### Reactive return types

If a `@Transactional` method returns a `CompletionStage`, a Reactive Streams `Publisher`, or a type convertible to either, the transaction stays open until the returned reactive value terminates. An exceptional termination marks the transaction for rollback; commit or rollback happens at termination. Use context propagation when the transaction context must cross a reactive pipeline.

The method itself must start on a worker thread. A REST endpoint that returns `Uni` runs on the event loop, so `@Transactional` fails there with `BlockingOperationNotAllowedException`. Add `@Blocking` (`io.smallrye.common.annotation.Blocking`) to the endpoint. For the reactive SQL clients, use their own transactions, see [../data-reactive/README.md](../data-reactive/README.md).

### Programmatic transactions with `QuarkusTransaction`

`QuarkusTransaction` provides lambda-scoped runners and explicit `begin`/`commit`/`rollback` methods:

```java
import io.quarkus.narayana.jta.QuarkusTransaction;
import io.quarkus.narayana.jta.TransactionExceptionResult;

public class TransactionExample {
    public int runInNewTransaction() {
        return QuarkusTransaction.requiringNew()
                .timeout(10)
                .exceptionHandler(t -> {
                    if (t instanceof IllegalArgumentException) {
                        return TransactionExceptionResult.COMMIT;
                    }
                    return TransactionExceptionResult.ROLLBACK;
                })
                .call(() -> {
                    // do work
                    return 0;
                });
    }

    public void useExplicitBoundary() {
        QuarkusTransaction.begin(QuarkusTransaction.beginOptions().timeout(10));
        try {
            // do work
            QuarkusTransaction.commit();
        } catch (RuntimeException e) {
            QuarkusTransaction.rollback();
            throw e;
        }
    }
}
```

Runner semantics:

| Runner | No active transaction | Active transaction |
|--------|-----------------------|--------------------|
| `joiningExisting()` / `JOIN_EXISTING` | Starts a new transaction | Runs in the existing transaction |
| `requiringNew()` / `REQUIRE_NEW` | Starts a new transaction | Suspends the existing transaction, starts a new one, resumes the old one afterward |
| `disallowingExisting()` / `DISALLOW_EXISTING` | Starts a new transaction | Throws `QuarkusTransactionException` |
| `suspendingExisting()` / `SUSPEND_EXISTING` | No-op | Suspends the transaction and resumes it after the task; combining it with an exception handler is an error |

- Runners offer `run(Runnable)`, `call(Callable)`, `timeout(int seconds)`, and `exceptionHandler(Function<Throwable, TransactionExceptionResult>)`. `QuarkusTransaction.runner(TransactionSemantics)` selects the same semantics explicitly.
- The default exception handler rolls back. Returning `COMMIT` commits a new transaction; with `JOIN_EXISTING`, `ROLLBACK` marks the existing transaction rollback-only and `COMMIT` does nothing.
- The handler still lets the exception propagate. Its only job is deciding commit or rollback.
- Checked exceptions are wrapped in `QuarkusTransactionException`. Runtime exceptions propagate unchanged, except with `suspendingExisting()`, which wraps them in `QuarkusTransactionException` too.
- A transaction started with `begin()` is tied to the CDI request scope. If the request scope ends before commit, the transaction rolls back. This requires an active request scope.
- `beginOptions().commitOnRequestScopeEnd()` commits on request scope destruction instead of rolling back; `beginOptions().timeout(seconds)` sets a timeout.
- `getStatus()` returns a `jakarta.transaction.Status` constant; `isActive()` is deprecated because its name is misleading. `isRollbackOnly()` and `setRollbackOnly()` inspect or set rollback-only state.

The older `run(Runnable)`, `call(Callable)`, and `RunOptions` APIs are deprecated; use the runner methods above.

### Direct JTA APIs

You can inject `jakarta.transaction.UserTransaction` and call `begin()`, `commit()`, and `rollback()` directly. Do not call `UserTransaction` methods inside a transaction started by `@Transactional`. Both `UserTransaction` and `TransactionManager` are CDI beans provided by Narayana JTA.

## Transaction scope and synchronization

### `@TransactionScoped` beans and events

Beans annotated with `jakarta.transaction.TransactionScoped` keep state for the duration of one transaction, including across suspend and resume. All beans that inject it during the transaction see the same instance:

```java
import java.util.ArrayList;
import java.util.List;

import jakarta.transaction.TransactionScoped;

@TransactionScoped
public class ChangedOrders {
    private final List<Long> ids = new ArrayList<>();

    public void add(long id) {
        ids.add(id);
    }

    public List<Long> ids() {
        return List.copyOf(ids);
    }
}
```

`@PostConstruct` runs when the bean is first used in the transaction, and `@PreDestroy` when the transaction ends. A call without a transaction throws `ContextNotActiveException`.

To react to every transaction, observe its scope events:

```java
import org.jboss.logging.Logger;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.context.Destroyed;
import jakarta.enterprise.context.Initialized;
import jakarta.enterprise.event.Observes;
import jakarta.transaction.TransactionScoped;

@ApplicationScoped
public class TransactionLog {
    private static final Logger LOG = Logger.getLogger(TransactionLog.class);

    void begin(@Observes @Initialized(TransactionScoped.class) Object transactionId) {
        LOG.debugf("Begin %s", transactionId);
    }

    void end(@Observes @Destroyed(TransactionScoped.class) Object transactionId) {
        LOG.debugf("End %s", transactionId);
    }
}
```

`@BeforeDestroyed(TransactionScoped.class)` runs before the end. For work after a successful commit, use a transactional observer, see [../cdi-events/patterns.md](../cdi-events/patterns.md).

### `TransactionSynchronizationRegistry`

Inject `jakarta.transaction.TransactionSynchronizationRegistry` to attach completion callbacks and per-transaction resources:

```java
import org.jboss.logging.Logger;

import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.transaction.Status;
import jakarta.transaction.Synchronization;
import jakarta.transaction.TransactionSynchronizationRegistry;

@ApplicationScoped
public class AuditService {
    private static final Logger LOG = Logger.getLogger(AuditService.class);

    @Inject
    TransactionSynchronizationRegistry registry;

    // call inside a transaction
    public void auditOnCompletion(String action) {
        registry.registerInterposedSynchronization(new Synchronization() {
            @Override
            public void beforeCompletion() {
                // still inside the transaction
            }

            @Override
            public void afterCompletion(int status) {
                boolean committed = status == Status.STATUS_COMMITTED;
                LOG.infof("%s %s", action, committed ? "committed" : "rolled back");
            }
        });
    }
}
```

`afterCompletion` receives `Status.STATUS_COMMITTED` or `Status.STATUS_ROLLEDBACK`. The registry also provides `getTransactionKey()`, `putResource`, `getResource`, `getTransactionStatus()`, `setRollbackOnly()`, and `getRollbackOnly()`.

## Multiple resources and XA

`quarkus.datasource[.<name>].jdbc.transactions` accepts:

- `enabled` (default) - integrates the JDBC datasource with the JTA transaction manager.
- `xa` - enables XA transactions; the driver must implement `javax.sql.XADataSource`.
- `disabled` - disables Narayana integration for the datasource.

Without XA, a transaction can include only one datasource. By default (`quarkus.transaction-manager.unsafe-multiple-last-resources=fail`), accessing a second non-XA datasource fails with a `SQLException` whose cause is `Failed to enlist`. The deprecated values `allow` and `warn-first` let both datasources join the transaction without XA coordination. With `xa`, a rollback in one datasource rolls back every datasource enrolled in the transaction. All supported JDBC drivers support XA, but the database server must also allow it. PostgreSQL needs `max_prepared_transactions` above `0`, and its default is `0`. Dev Services set it for you, so a missing setting shows up only on your own server.

If XA is unavailable for exactly one datasource, Last Resource Commit Optimization (LRCO) still allows the transaction. When no datasource rollback coordination is needed, split the work into separate transactions with `QuarkusTransaction.requiringNew()`, `@Transactional(REQUIRES_NEW)`, or `UserTransaction`. XA is not supported for reactive datasources.

## Credentials providers

Implement `io.quarkus.credentials.CredentialsProvider` as an `@ApplicationScoped` CDI bean:

```java
import java.util.HashMap;
import java.util.Map;

import io.quarkus.arc.Unremovable;
import io.quarkus.credentials.CredentialsProvider;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
@Unremovable
public class MyCredentialsProvider implements CredentialsProvider {
    @Override
    public Map<String, String> getCredentials(String credentialsProviderName) {
        Map<String, String> properties = new HashMap<>();
        properties.put(USER_PROPERTY_NAME, "app_user");
        properties.put(PASSWORD_PROPERTY_NAME, System.getenv("DB_PASSWORD"));
        return properties;
    }
}
```

- `USER_PROPERTY_NAME` is `"user"`, `PASSWORD_PROPERTY_NAME` is `"password"`, and `EXPIRATION_TIMESTAMP_PROPERTY_NAME` is `"expires-at"`.
- Implement `getCredentials(String)` for blocking lookups (the default throws `UnsupportedOperationException`); the default `getCredentialsAsync(String)` calls it on a worker thread. Override `getCredentialsAsync(String)` when the lookup is non-blocking.
- `credentialsProviderName` is the value of `quarkus.datasource[.<name>].credentials-provider`, which a provider can use to select configuration.
- Give the bean `@Named` and set `quarkus.datasource[.<name>].credentials-provider-name` when several providers exist.
- Return only properties the consumer understands; Agroal adds all returned properties to its connection configuration, not just username and password.
- Consumers can fetch both username and password from the provider, or only the password while `quarkus.datasource.username` is configured normally.
- Pools do not refresh credentials automatically. For time-limited credentials, set `jdbc.max-lifetime` (and `reactive.max-lifetime` for reactive) shorter than the credential lifetime.

## See Also

- [../data-reactive/README.md](../data-reactive/README.md) - Transactions of the reactive SQL clients and Hibernate Reactive
- [../cdi-events/README.md](../cdi-events/README.md) - Transactional observers for work before or after a commit
