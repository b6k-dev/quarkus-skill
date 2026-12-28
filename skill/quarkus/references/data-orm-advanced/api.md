# Advanced ORM API Reference

Use this file for advanced Hibernate ORM entry points in Quarkus with short, copy-ready examples.

## Dependencies

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-hibernate-orm</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-jdbc-postgresql</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-rest</artifactId>
</dependency>
```

Add one JDBC extension per database kind. `quarkus-rest` provides the HTTP request that `CurrentVertxRequest` reads in the tenant examples. Panache is not required for the APIs below.

## `@PersistenceUnit` injection

```java
import io.quarkus.hibernate.orm.PersistenceUnit;
import jakarta.inject.Inject;
import jakarta.persistence.EntityManager;

@Inject
@PersistenceUnit("users")
EntityManager em;
```

- Use `io.quarkus.hibernate.orm.PersistenceUnit`. `jakarta.persistence.PersistenceUnit` is not the Quarkus qualifier.
- Without the qualifier, injection targets the default persistence unit.
- The same qualifier works for `EntityManager`, `Session`, `SessionFactory`, and `jakarta.persistence.Cache`.
- `EntityManager` and `Session` are proxies. Writes need a transaction. Reads inside a request work without one while `quarkus.hibernate-orm.request-scoped.enabled` is `true` (the default).

## Attaching entities to a unit

Attach packages with the `packages` property (see [configuration.md](./configuration.md)), or with a package-level annotation in `package-info.java`:

```java
@PersistenceUnit("users")
package org.acme.user;

import io.quarkus.hibernate.orm.PersistenceUnit;
```

- The annotation applies to the package and its subpackages.
- Use one attachment strategy. If any unit sets `packages`, the package-level annotations are ignored, and every named unit needs `packages` too. Otherwise the build fails with `Packages must be configured for persistence unit '...'`.
- The default unit needs its own `packages` once a named unit exists. See [configuration.md](./configuration.md#named-persistence-units).
- Panache entities can belong to one unit only.

## Choosing one unit at runtime

Inject an inactive unit by qualifier and check it before use:

```java
import io.quarkus.arc.InjectableInstance;
import jakarta.inject.Inject;
import jakarta.persistence.EntityManager;
import io.quarkus.hibernate.orm.PersistenceUnit;

@Inject
@PersistenceUnit("archive")
InjectableInstance<EntityManager> archive;

EntityManager archiveEm() {
    return archive.getActive();
}
```

- For an inactive unit, `isResolvable()` still returns `true`. `archive.getHandle().getBean().isActive()` returns `false`, and `getActive()` throws `UnsatisfiedResolutionException`.
- `@Any InjectableInstance<Session>.getActive()` throws `AmbiguousResolutionException` when two matching units are active. Qualify the unit with `@PersistenceUnit("name")` instead.
- Configuration that activates a unit is in [configuration.md](./configuration.md).

## `@PersistenceUnitExtension`

Annotate a CDI bean with `@PersistenceUnitExtension` to register it with the default unit, or with `@PersistenceUnitExtension("name")` for a named unit. Quarkus discovers these beans for these types:

- `org.hibernate.Interceptor`
- `org.hibernate.resource.jdbc.spi.StatementInspector`
- `org.hibernate.type.format.FormatMapper` (with `@JsonFormat` or `@XmlFormat`)
- `io.quarkus.hibernate.orm.runtime.tenant.TenantResolver`
- `io.quarkus.hibernate.orm.runtime.tenant.TenantConnectionResolver`
- `org.hibernate.boot.model.FunctionContributor`
- `org.hibernate.boot.model.TypeContributor`

## Tenant resolution

```java
import io.quarkus.hibernate.orm.PersistenceUnitExtension;
import io.quarkus.hibernate.orm.runtime.tenant.TenantResolver;
import io.quarkus.security.ForbiddenException;
import io.quarkus.security.identity.SecurityIdentity;
import jakarta.enterprise.context.RequestScoped;
import jakarta.inject.Inject;
import java.util.List;
import org.eclipse.microprofile.config.inject.ConfigProperty;

@PersistenceUnitExtension
@RequestScoped
public class TenantFromUser implements TenantResolver {
    @Inject SecurityIdentity identity;

    @ConfigProperty(name = "app.tenants") List<String> tenants;

    @Override
    public String getDefaultTenantId() {
        return tenants.get(0);
    }

    @Override
    public String resolveTenantId() {
        return tenantOfUser();
    }

    private String tenantOfUser() {
        return tenants.stream()
                .filter(identity::hasRole)
                .findFirst()
                .orElseThrow(() -> new ForbiddenException("The user belongs to no tenant"));
    }
}
```

- In this example the user has a role with the name of the tenant. A user without such a role and an anonymous caller get HTTP 403. With tokens, a claim can carry the tenant instead.
- If a user can belong to several tenants, the request must name one, for example in a header. Check it with `identity.hasRole(tenant)`. Without the check, any caller can read the data of every tenant.
- Do not take the tenant from `request().path()`. It is the raw path, but Quarkus checks permissions on the normalized path, so the two can name different tenants. With OIDC tenants, use `identity.getAttribute("tenant-id")`, see [Secure multiple tenants](../security-oidc/patterns.md#pattern-secure-multiple-tenants).
- `CurrentVertxRequest.getCurrent()` gives access to the HTTP request, for example to its host name. It returns `null` when the resolver runs without a request, for example in a scheduled job, an async observer, or a test.
- Code without a signed-in user, such as a scheduled job, needs another source for the tenant. See [patterns.md](./patterns.md#pattern-run-a-job-for-every-tenant).
- `resolveTenantId()` must not return `null`. Hibernate rejects it with `IllegalStateException`.
- `getDefaultTenantId()` must not return `null`.
- `isRoot(String)` defaults to `false`. Override it to return `true` for a tenant id that can access all partitions.
- Reject unknown tenants. With `SCHEMA`, an unknown schema name leads to a missing table and HTTP 500.
- The tenant id is a datasource name for `DATABASE`, a schema name for `SCHEMA`, and a value of the `@TenantId` field for `DISCRIMINATOR`. Choose the default accordingly.
- Use `@RequestScoped` so each request resolves its own tenant. On a plain thread with no request context, Quarkus does not call the resolver. Hibernate then throws `HibernateException` ("no tenant identifier specified"). Run such code inside an `@ActivateRequestContext` method.
- The discriminator strategy uses this resolver with `@TenantId` fields. Configuration is in [configuration.md](./configuration.md).

## Programmatic tenant connections

Implement `TenantConnectionResolver` and annotate it with `@PersistenceUnitExtension` to replace the default `DataSourceTenantConnectionResolver`:

| Member | Contract |
|--------|----------|
| `ConnectionProvider resolve(String tenantId)` | `org.hibernate.engine.jdbc.connections.spi.ConnectionProvider` for the tenant |

- Connection providers you create are not known to Quarkus integrations, so health checks and other extensions do not see them. Configure those integrations by hand.
- Use this only when tenant JDBC details are not fixed at build time. See [patterns.md](./patterns.md) for the database multitenancy setup that uses configured datasources.

## Interceptor

```java
import io.quarkus.hibernate.orm.PersistenceUnitExtension;
import jakarta.enterprise.context.Dependent;
import java.io.Serializable;
import org.hibernate.Interceptor;
import org.hibernate.type.Type;
import org.jboss.logging.Logger;

@PersistenceUnitExtension("users")
@Dependent
public class AccountAudit implements Interceptor, Serializable {
    private static final Logger LOG = Logger.getLogger(AccountAudit.class);

    @Override
    public boolean onPersist(Object entity, Object id, Object[] state, String[] propertyNames, Type[] types) {
        LOG.infof("inserting %s", entity.getClass().getSimpleName());
        return false;
    }
}
```

- Override only the `Interceptor` callbacks you need. All methods have defaults.
- Interceptors are application-scoped by default, so one instance serves all entity managers. Keep them thread-safe.
- `@Dependent` creates one instance per entity manager, for example when each transaction needs its own fields. Quarkus does not destroy the instance when the entity manager closes. If the class has a `@PreDestroy` method, or injects an `Instance` or a `@Dependent` bean with a `@PreDestroy` method, all instances even stay in memory until shutdown.

## Statement inspector

```java
import io.quarkus.hibernate.orm.PersistenceUnitExtension;
import jakarta.enterprise.context.ApplicationScoped;
import org.hibernate.resource.jdbc.spi.StatementInspector;

@PersistenceUnitExtension("users")
@ApplicationScoped
public class UsersSqlTag implements StatementInspector {
    @Override
    public String inspect(String sql) {
        return sql + " /* users */";
    }
}
```

- The returned string is the SQL Hibernate executes. To see it in the log, turn on SQL logging for the same unit: `quarkus.hibernate-orm."users".log.sql=true`.
- Use an interceptor when you need entity lifecycle hooks.

## Functions, types, and format mappers

| Bean type | Qualifiers | Method to implement |
|-----------|------------|---------------------|
| `FunctionContributor` | `@PersistenceUnitExtension` | `void contributeFunctions(FunctionContributions)` |
| `TypeContributor` | `@PersistenceUnitExtension` | `void contribute(TypeContributions, ServiceRegistry)` |
| `FormatMapper` | `@PersistenceUnitExtension` plus `@JsonFormat` or `@XmlFormat` | `fromString(...)` and `toString(...)` |

- Use `io.quarkus.hibernate.orm.JsonFormat` or `io.quarkus.hibernate.orm.XmlFormat`, not the Jackson annotation with the same name.
- A unit can have at most one JSON mapper and one XML mapper. Two mappers of the same kind raise an exception.
- Without a custom mapper, Quarkus uses the global Jackson `ObjectMapper` when Jackson is present, otherwise JSON-B.

## `persistence.xml` and XML mappings

Use `META-INF/persistence.xml` mainly for migrating existing code:

```xml
<persistence-unit name="default">
    <mapping-file>META-INF/orm.xml</mapping-file>
</persistence-unit>
```

- Units in `persistence.xml` always use the default datasource.
- Quarkus does not set the dialect for `persistence.xml` units. Set `hibernate.dialect` yourself.
- Do not mix it with `quarkus.hibernate-orm.*` properties. A build-time property stops the build, and runtime properties are ignored with only an INFO message.
- Register mapping files in Quarkus config with `quarkus.hibernate-orm.mapping-files` (see [configuration.md](./configuration.md)).
- `META-INF/orm.xml` is included automatically when it exists.

## Second-level cache

```java
import jakarta.persistence.Cacheable;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.Id;
import jakarta.persistence.OneToMany;
import java.util.List;
import org.hibernate.annotations.Cache;
import org.hibernate.annotations.CacheConcurrencyStrategy;

@Entity
@Cacheable
public class Country {
    @Id @GeneratedValue Long id;

    @OneToMany
    @Cache(usage = CacheConcurrencyStrategy.READ_ONLY)
    List<City> cities;
}
```

- `@Cacheable` caches the entity's own fields. Collections and relations to other entities are not cached unless they carry `@org.hibernate.annotations.Cache`.
- Each unit has its own cache. Inject the cache of a named unit with `@PersistenceUnit("users") jakarta.persistence.Cache`.
- Cache a query by setting `query.setHint("org.hibernate.cacheable", Boolean.TRUE);`, or on a `@NamedQuery` with `hints = @QueryHint(name = "org.hibernate.cacheable", value = "true")`.

## Static metamodel and Jakarta Data

The static metamodel (`Entity_` classes) and Jakarta Data repositories need the `io.quarkus:quarkus-data-processor` annotation processor; for the build setup, see [../quarkus-data/api.md](../quarkus-data/api.md#dependencies). Jakarta Data also needs its API:

```xml
<dependency>
    <groupId>jakarta.data</groupId>
    <artifactId>jakarta.data-api</artifactId>
</dependency>
```

A repository is a CDI bean. For a unit other than the default one, set `dataStore`:

```java
import java.util.List;

import jakarta.data.repository.CrudRepository;
import jakarta.data.repository.Query;
import jakarta.data.repository.Repository;

@Repository(dataStore = "users")
public interface AccountRepository extends CrudRepository<Account, Long> {

    @Query("where email like :pattern")
    List<Account> search(String pattern);
}
```

## Envers and Spatial

- Envers: add `io.quarkus:quarkus-hibernate-envers`. It has no extra configuration properties.
- Spatial: add `org.hibernate.orm:hibernate-spatial`. Quarkus manages the version.

## See Also

- [../data-orm/README.md](../data-orm/README.md) - Everyday entity mapping and transactions
- [../data-datasources/README.md](../data-datasources/README.md) - Datasource setup that persistence units bind to
- [../quarkus-data/README.md](../quarkus-data/README.md) - Static metamodel and Jakarta Data repositories
- [../dependency-injection/README.md](../dependency-injection/README.md) - CDI qualifiers, producers, and dynamic lookup
- [../security-oidc/README.md](../security-oidc/README.md) - OIDC tenants and the tenant of the signed-in user
