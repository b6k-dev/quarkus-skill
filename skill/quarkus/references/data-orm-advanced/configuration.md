# Advanced ORM Configuration Reference

Use this file for selected high-value Hibernate ORM properties that matter once you move beyond the default persistence unit.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.hibernate-orm."name".datasource` | - | A named persistence unit must bind to a datasource (build time) |
| `quarkus.hibernate-orm."name".packages` | - | Entities should be attached to a specific named unit by package (build time) |
| `quarkus.hibernate-orm."name".active` | `true` when the unit has entity types or an active datasource, otherwise `false` | A unit should be selected at runtime or disabled by default |
| `quarkus.hibernate-orm.persistence-xml.ignore` | `false` | A transitive `persistence.xml` is present but should be ignored (build time) |
| `quarkus.hibernate-orm.mapping-files` | `META-INF/orm.xml` if it exists, otherwise `no-file` | XML mappings should be loaded explicitly or disabled with `no-file` (build time) |
| `quarkus.hibernate-orm.multitenant` | - (not set means `NONE`) | A unit uses `SCHEMA`, `DATABASE`, or `DISCRIMINATOR` multitenancy (build time) |
| `quarkus.hibernate-orm.datasource` | default datasource | Database multitenancy needs one datasource as the dialect/version reference (build time) |
| `quarkus.hibernate-orm.database.start-offline` | `false` | App startup must not connect to the database |
| `quarkus.hibernate-orm.cache."region".memory.object-count` | `10000` | A cache region needs a tighter or larger entry bound (build time) |
| `quarkus.hibernate-orm.cache."region".memory.maximum-weight` | - | Entries vary too much in size for a count bound (build time, excludes `object-count`) |
| `quarkus.hibernate-orm.cache."region".expiration.max-idle` | `100s` | Cached data should expire sooner or remain warm longer (build time) |
| `quarkus.hibernate-orm.statistics` | - | Hibernate statistics are needed, for example cache hit counts (build time) |
| `quarkus.hibernate-orm.metrics.enabled` | `false` | Micrometer should expose Hibernate ORM metrics (build time) |
| `quarkus.hibernate-orm.request-scoped.enabled` | `true` | Read-only request-scoped session access without transactions should be disabled |

## Named persistence units

```properties
quarkus.datasource."users".db-kind=postgresql
%prod.quarkus.datasource."users".jdbc.url=jdbc:postgresql://db.internal:5432/users

quarkus.hibernate-orm."users".datasource=users
quarkus.hibernate-orm."users".packages=org.acme.user,org.acme.shared
%prod.quarkus.hibernate-orm."users".schema-management.strategy=validate
```

- Quote the unit name when using dotted property syntax.
- A named unit needs `datasource`. Use `<default>` to point it at the default datasource.
- If the default unit stays in use next to a named one, set `quarkus.hibernate-orm.packages` for it as well. Without it, the default unit is missing, or its entities belong to no unit.
- Several units can point at the same datasource.
- Keep connection settings under a profile such as `%prod.`. Without one, the setting also applies in dev and test mode, where Dev Services would otherwise start a database.
- Credentials and pool settings are in [../data-datasources/README.md](../data-datasources/README.md).

## Runtime activation

```properties
quarkus.hibernate-orm."pg".active=false
quarkus.datasource."pg".active=false

quarkus.hibernate-orm."oracle".active=false
quarkus.datasource."oracle".active=false

%pg.quarkus.hibernate-orm."pg".active=true
%pg.quarkus.datasource."pg".active=true

%oracle.quarkus.hibernate-orm."oracle".active=true
%oracle.quarkus.datasource."oracle".active=true
```

- Select the profile at startup with `-Dquarkus.profile=prod,pg` or `QUARKUS_PROFILE=prod,pg`. Do not set `quarkus.profile` inside `application.properties`.
- Set both flags. A unit with entities stays active when only its datasource is inactive, and the start then fails. Extensions that consume the unit must be deactivated too.

## XML mapping

Register mapping files explicitly:

```properties
quarkus.hibernate-orm.mapping-files=META-INF/orm.xml,META-INF/legacy/order.hbm.xml
```

Disable the implicit `META-INF/orm.xml` pickup:

```properties
quarkus.hibernate-orm.mapping-files=no-file
```

Ignore an unwanted `persistence.xml` in the classpath:

```properties
quarkus.hibernate-orm.persistence-xml.ignore=true
```

## Multitenancy modes

Schema multitenancy:

```properties
quarkus.hibernate-orm.multitenant=SCHEMA
quarkus.hibernate-orm.schema-management.strategy=none
```

Database multitenancy:

```properties
quarkus.hibernate-orm.multitenant=DATABASE
quarkus.hibernate-orm.datasource=base
quarkus.hibernate-orm.schema-management.strategy=none
```

Discriminator multitenancy:

```properties
quarkus.hibernate-orm.multitenant=DISCRIMINATOR
```

Guidance:

- Use `SCHEMA` when tenants share one database but isolate data by schema.
- Use `DATABASE` when each tenant has a dedicated datasource/database. The tenant list is fixed at build time.
- Use `DISCRIMINATOR` when isolation is row-level. Entities carry a `@TenantId` field, and Hibernate fills and filters it.
- For `SCHEMA` and `DATABASE`, manage the schema with an external tool such as Flyway. See [../data-migrations/README.md](../data-migrations/README.md).

## Offline startup

```properties
quarkus.hibernate-orm.database.start-offline=true
quarkus.hibernate-orm.schema-management.strategy=none
```

- `schema-management.strategy` must be unset or `none`. Any other value fails startup with `PersistenceException`.
- Hibernate does not connect to the database during boot. Create or migrate the schema before the application serves traffic.

## Cache region tuning

```properties
quarkus.hibernate-orm.cache."org.acme.Country".memory.object-count=2000
quarkus.hibernate-orm.cache."org.acme.Country".expiration.max-idle=30m
quarkus.hibernate-orm.cache."default-query-results-region".expiration.max-idle=5m
```

For a named unit, put the unit name before `cache`:

```properties
quarkus.hibernate-orm."users".cache."org.acme.users.Account".memory.object-count=500
```

- Region names containing dots must be quoted.
- Entity regions use the entity FQCN. Collection regions use `OwnerEntity#collectionField`.
- All cached queries share the `default-query-results-region` region by default.
- Use `memory.maximum-weight` with `memory.weigher-class` (a Caffeine `Weigher`) for entries with very different sizes. Do not combine it with `object-count` on the same region.
- Durations use `java.time.Duration` syntax or a number with a unit: a bare number means seconds, `ms`, `s`, `m`, `h`, and `d` are also accepted.

## Statistics and metrics

Hibernate statistics are needed for cache hit counts:

```properties
quarkus.hibernate-orm.statistics=true
```

Micrometer exposes Hibernate ORM metrics when a metrics extension is present:

```properties
quarkus.hibernate-orm.metrics.enabled=true
```

Without Micrometer, log session metrics for each Hibernate session at `DEBUG`:

```properties
quarkus.hibernate-orm.statistics=true
quarkus.log.category."org.hibernate.session.metrics".level=DEBUG
```

## See Also

- [../data-migrations/README.md](../data-migrations/README.md) - Migration tooling for multitenancy and offline startup
- [../configuration/README.md](../configuration/README.md) - Profiles and runtime configuration sourcing
- [../data-datasources/README.md](../data-datasources/README.md) - Credentials, connection pools, and several datasources
