# Advanced ORM Usage Patterns

Use these patterns for repeatable Hibernate ORM workflows that involve multiple persistence units, multitenancy, or Quarkus-specific extension points.

## Pattern: Split entities across multiple persistence units

When to use:

- Different model areas bind to different datasources.
- You want package-level ownership for entities.

```properties
quarkus.datasource."users".db-kind=postgresql
quarkus.datasource."inventory".db-kind=postgresql
%prod.quarkus.datasource."users".jdbc.url=jdbc:postgresql://db.internal:5432/users
%prod.quarkus.datasource."inventory".jdbc.url=jdbc:postgresql://db.internal:5432/inventory

quarkus.hibernate-orm."users".datasource=users
quarkus.hibernate-orm."users".packages=org.acme.users,org.acme.shared

quarkus.hibernate-orm."inventory".datasource=inventory
quarkus.hibernate-orm."inventory".packages=org.acme.inventory
```

```java
import io.quarkus.hibernate.orm.PersistenceUnit;
import jakarta.inject.Inject;
import jakarta.persistence.EntityManager;

@Inject
@PersistenceUnit("users")
EntityManager usersEm;

@Inject
@PersistenceUnit("inventory")
EntityManager inventoryEm;
```

- Needs `quarkus-jdbc-postgresql` for both datasources.
- To keep the default unit next to the named ones, set `quarkus.hibernate-orm.packages` too.
- Attach dependent types consistently: embeddables, mapped superclasses, and shared model packages must follow the same unit split.
- Transaction setup for each datasource is in [../data-datasources/README.md](../data-datasources/README.md).

## Pattern: Select one active persistence unit at runtime

When to use:

- One artifact must target one of several predeclared backends.

```properties
quarkus.datasource."pg".db-kind=postgresql
quarkus.hibernate-orm."pg".datasource=pg
quarkus.hibernate-orm."pg".packages=org.acme.model.shared
quarkus.hibernate-orm."pg".active=false
quarkus.datasource."pg".active=false

quarkus.datasource."oracle".db-kind=oracle
quarkus.hibernate-orm."oracle".datasource=oracle
quarkus.hibernate-orm."oracle".packages=org.acme.model.shared
quarkus.hibernate-orm."oracle".active=false
quarkus.datasource."oracle".active=false

%pg.quarkus.hibernate-orm."pg".active=true
%pg.quarkus.datasource."pg".active=true
```

Start with `-Dquarkus.profile=prod,pg` to pick the unit. Look up the active unit through `InjectableInstance`, as described in [api.md](./api.md#choosing-one-unit-at-runtime).

Avoid static injection of `Session` or `EntityManager` for a unit that may start inactive. Static injection fails startup with `InactiveBeanException`.

## Pattern: Produce a default session from the active named unit

When to use:

- Most code should inject one unqualified `Session`.

```java
import io.quarkus.arc.InjectableInstance;
import io.quarkus.hibernate.orm.PersistenceUnit;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.inject.Produces;
import jakarta.inject.Inject;
import org.hibernate.Session;

@ApplicationScoped
public class SessionProducer {
    @Inject @PersistenceUnit("pg") InjectableInstance<Session> pg;
    @Inject @PersistenceUnit("oracle") InjectableInstance<Session> oracle;

    @Produces
    @ApplicationScoped
    Session session() {
        if (pg.getHandle().getBean().isActive()) {
            return pg.get();
        }
        if (oracle.getHandle().getBean().isActive()) {
            return oracle.get();
        }
        throw new IllegalStateException("No active persistence unit");
    }
}
```

Consumers inject `Session` directly. The producer is the only class that knows which unit is active.

## Pattern: Schema multitenancy with Flyway-managed schemas

When to use:

- Tenants share one database and isolate by schema.

```properties
app.tenants=base,mycompany

quarkus.datasource.db-kind=postgresql
%prod.quarkus.datasource.jdbc.url=jdbc:postgresql://db.internal:5432/app

quarkus.hibernate-orm.multitenant=SCHEMA
quarkus.hibernate-orm.schema-management.strategy=none

quarkus.flyway.locations=classpath:schema
```

Hibernate does not create tenant schemas, and `quarkus.flyway.migrate-at-start` migrates only one schema. Run Flyway once per tenant at startup. Each run creates the schema if it is missing:

```java
import java.util.List;

import org.eclipse.microprofile.config.inject.ConfigProperty;
import org.flywaydb.core.Flyway;

import io.quarkus.runtime.Startup;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class TenantSchemaMigration {

    @Inject
    Flyway flyway;

    @ConfigProperty(name = "app.tenants")
    List<String> tenants;

    @Startup
    void migrate() {
        for (String tenant : tenants) {
            Flyway.configure()
                    .configuration(flyway.getConfiguration())
                    .schemas(tenant)
                    .load()
                    .migrate();
        }
    }
}
```

- Add `quarkus-flyway`, and put the migrations in `src/main/resources/schema`.
- Write a `TenantResolver` that returns one of the values of `app.tenants`. See [api.md](./api.md#tenant-resolution).

## Pattern: Database multitenancy with named datasources

When to use:

- Tenants need separate databases and the list is fixed at build time.

```properties
quarkus.hibernate-orm.multitenant=DATABASE
quarkus.hibernate-orm.datasource=base
quarkus.hibernate-orm.schema-management.strategy=none

quarkus.datasource.base.db-kind=postgresql
%prod.quarkus.datasource.base.jdbc.url=jdbc:postgresql://db.internal:5432/base

quarkus.datasource.mycompany.db-kind=postgresql
%prod.quarkus.datasource.mycompany.jdbc.url=jdbc:postgresql://db.internal:5432/mycompany

quarkus.flyway.base.locations=classpath:database/base
quarkus.flyway.base.migrate-at-start=true
quarkus.flyway.mycompany.locations=classpath:database/mycompany
quarkus.flyway.mycompany.migrate-at-start=true
```

- The tenant id returned by the resolver must match a datasource name such as `base` or `mycompany`. See [api.md](./api.md#tenant-resolution).
- All datasources behind one unit must have the same database kind and version.
- For tenant lists that change at runtime, implement `TenantConnectionResolver` instead. See [api.md](./api.md#programmatic-tenant-connections).

## Pattern: Run a job for every tenant

When to use:

- A scheduled job, a message consumer, or a startup task works with tenant data. No user is signed in, so the resolver cannot find the tenant.

Keep the tenant of the job in a request-scoped bean:

```java
import jakarta.enterprise.context.RequestScoped;
import java.util.Optional;

@RequestScoped
public class JobTenant {
    private String id;

    public void set(String id) {
        this.id = id;
    }

    public Optional<String> id() {
        return Optional.ofNullable(id);
    }
}
```

Let the resolver from [api.md](./api.md#tenant-resolution) ask this bean first:

```java
@Inject JobTenant jobTenant;

@Override
public String resolveTenantId() {
    return jobTenant.id().orElseGet(this::tenantOfUser);
}
```

Do the work for one tenant in one transaction, and call it for each tenant:

```java
import io.quarkus.logging.Log;
import io.quarkus.scheduler.Scheduled;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.context.control.ActivateRequestContext;
import jakarta.inject.Inject;
import jakarta.persistence.EntityManager;
import jakarta.transaction.Transactional;
import java.util.List;
import org.eclipse.microprofile.config.inject.ConfigProperty;

@ApplicationScoped
public class TenantReport {
    @Inject JobTenant jobTenant;
    @Inject EntityManager em;

    @ActivateRequestContext
    @Transactional
    public void createFor(String tenant) {
        jobTenant.set(tenant);
        long articles = em.createQuery("select count(a) from Article a", Long.class).getSingleResult();
        Log.infof("%s has %d articles", tenant, articles);
    }
}

@ApplicationScoped
class TenantReportJob {
    @Inject TenantReport report;
    @ConfigProperty(name = "app.tenants") List<String> tenants;

    @Scheduled(cron = "0 0 5 * * ?")
    void run() {
        for (String tenant : tenants) {
            try {
                report.createFor(tenant);
            } catch (RuntimeException e) {
                Log.errorf(e, "Report failed for tenant %s", tenant);
            }
        }
    }
}
```

- Set the tenant before the first query. Hibernate asks for it once, when the transaction opens its session.
- Use one transaction per tenant. An open session keeps its tenant.
- Pass only tenant ids from the configuration to `set`, never a value from a request.

## Pattern: Add SQL diagnostics with a statement inspector

When to use:

- You need SQL tagging or tracing without touching repository code.

Register a `StatementInspector` with `@PersistenceUnitExtension("name")`. See [api.md](./api.md#statement-inspector).

Use an interceptor instead when you need entity lifecycle hooks. See [api.md](./api.md#interceptor).

## Pattern: Start offline and let migrations own schema setup

When to use:

- The database is unreachable during app boot.

```properties
quarkus.hibernate-orm.database.start-offline=true
quarkus.hibernate-orm.schema-management.strategy=none
```

- Run Flyway or another external migration tool before the app serves traffic.
- Offline startup does not connect to the database during boot. The schema must already exist when queries run.
- Set dialect-specific options per unit when the dialect cannot be detected. See [configuration.md](./configuration.md).

## See Also

- [../data-migrations/README.md](../data-migrations/README.md) - Migration ownership for schemas and tenant provisioning
- [../data-datasources/README.md](../data-datasources/README.md) - Datasource and transaction setup for each unit
- [../dependency-injection/README.md](../dependency-injection/README.md) - Producer and dynamic lookup techniques for active-unit routing
- [../scheduling/README.md](../scheduling/README.md) - Scheduled methods that run the tenant jobs
- [../data-search/patterns.md](../data-search/patterns.md#pattern-search-and-reindex-with-several-tenants) - Search index with several tenants
