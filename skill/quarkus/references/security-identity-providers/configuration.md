# Quarkus Security Identity Providers Configuration Reference

Use this file for the provider-specific properties that usually matter first.

## High-value properties by provider

| Provider | Property | Default | Use when |
|----------|----------|---------|----------|
| JPA | `quarkus.security-jpa.persistence-unit-name` | `<default>` | The user entity lives in a non-default persistence unit |
| JDBC | `quarkus.security.jdbc.enabled` | `false` | The JDBC realm should be active |
| JDBC | `quarkus.security.jdbc.principal-query.sql` | none | You need the main authentication query |
| JDBC | `quarkus.security.jdbc.principal-query.datasource` | default datasource | User data comes from a named datasource |
| JDBC | `quarkus.security.jdbc.principal-query.bcrypt-password-mapper.enabled` | `false` | Passwords are stored as bcrypt hashes |
| JDBC | `quarkus.security.jdbc.principal-query.attribute-mappings.*` | none | SQL result columns should become Quarkus groups or attributes |
| LDAP | `quarkus.security.ldap.enabled` | `false` | The LDAP realm should be active |
| LDAP | `quarkus.security.ldap.dir-context.url` | none | You need to point Quarkus at the directory server |
| LDAP | `quarkus.security.ldap.dir-context.principal` / `password` | none | LDAP searches require a bind identity |
| LDAP | `quarkus.security.ldap.identity-mapping.search-base-dn` | none | User search must start from the correct subtree |
| LDAP | `quarkus.security.ldap.identity-mapping.attribute-mappings.*` | none | LDAP group or attribute lookup should map into Quarkus roles |
| LDAP | `quarkus.security.ldap.cache.enabled` | `false` | You want fewer LDAP roundtrips and can tolerate cache staleness |
| Properties file | `quarkus.security.users.embedded.enabled` | `false` | Users are defined in `application.properties` (build time) |
| Properties file | `quarkus.security.users.embedded.plain-text` | `false` | Embedded passwords are plain text instead of digest hashes |
| Properties file | `quarkus.security.users.embedded.users."users"` | `none` | Maps each username to its password |
| Properties file | `quarkus.security.users.embedded.roles."roles"` | `none` | Maps each username to its comma-separated roles |
| Properties file | `quarkus.security.users.file.enabled` | `false` | Users come from classpath properties files (build time) |
| Properties file | `quarkus.security.users.file.users` | `users.properties` | Classpath file with username-to-password lines (build time) |
| Properties file | `quarkus.security.users.file.roles` | `roles.properties` | Classpath file with username-to-roles lines (build time) |

## JPA

```properties
quarkus.security-jpa.persistence-unit-name=users
```

Use this only when the `@UserDefinition` entity is not in the default persistence unit. Most applications using a single datasource do not need any JPA-specific security property beyond the normal ORM setup.

## JDBC

### Minimal bcrypt-backed query

The complete example is in [api.md](./api.md#jdbc-identity-store).

- Query indexes are 1-based.
- `to=groups` is the usual target for role-based authorization.
- Keep the SQL narrow: password first, only the extra columns you really need.

### Separate roles query

```properties
quarkus.security.jdbc.principal-query.sql=SELECT password FROM app_user WHERE username=?
quarkus.security.jdbc.principal-query.bcrypt-password-mapper.enabled=true
quarkus.security.jdbc.principal-query.bcrypt-password-mapper.password-index=1
quarkus.security.jdbc.principal-query.roles.sql=SELECT role_name FROM user_role WHERE username=?
quarkus.security.jdbc.principal-query.roles.attribute-mappings.0.index=1
quarkus.security.jdbc.principal-query.roles.attribute-mappings.0.to=groups
# Optional: run a query on a named datasource instead of the default one
# quarkus.security.jdbc.principal-query.datasource=users
# quarkus.security.jdbc.principal-query.roles.datasource=permissions
```

Use this when credentials and roles live in different tables. The main `sql` query still provides the password. The `roles` entry is a named query, and its `attribute-mappings` map its columns to groups.

### Non-MCF bcrypt layout

```properties
quarkus.security.jdbc.principal-query.bcrypt-password-mapper.password-index=1
quarkus.security.jdbc.principal-query.bcrypt-password-mapper.salt-index=2
quarkus.security.jdbc.principal-query.bcrypt-password-mapper.iteration-count-index=3
# Hash and salt columns are base64 by default; set each encoding to match its column
quarkus.security.jdbc.principal-query.bcrypt-password-mapper.hash-encoding=hex
quarkus.security.jdbc.principal-query.bcrypt-password-mapper.salt-encoding=hex
```

Leave `salt-index` and `iteration-count-index` at `-1` when the password column already uses Modular Crypt Format.

## Properties-file realms

Examples for embedded users, hashed passwords, and classpath files are in [api.md](./api.md#properties-file-identity-store). The hash includes the realm name, so a change of `quarkus.security.users.embedded.realm-name` (default `Quarkus`) makes stored hashes invalid.

## LDAP

### Core connection and identity mapping

The complete example is in [api.md](./api.md#ldap-identity-store). The settings that matter most are the server URL, the bind identity, the user search base, and the group lookup filter.

### Performance and reliability settings

```properties
quarkus.security.ldap.cache.enabled=true
quarkus.security.ldap.cache.max-age=5m
quarkus.security.ldap.cache.size=1000
quarkus.security.ldap.dir-context.connect-timeout=3s
quarkus.security.ldap.dir-context.read-timeout=10s
```

Enable caching only when a short delay in reflecting directory changes is acceptable. The cache defaults are `60S` max age and 100 entries.

### Recursive search

```properties
quarkus.security.ldap.identity-mapping.search-recursive=true
```

Set this when users are nested below the base DN rather than stored directly under it.

## Safe reading order

1. Confirm the store is enabled.
2. Confirm how Quarkus finds the user record: entity, SQL, or LDAP search base.
3. Confirm how Quarkus verifies the password.
4. Confirm how roles map into `groups`.
5. Add performance tuning only after the basic auth flow works.
