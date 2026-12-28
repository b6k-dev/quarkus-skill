# Quarkus Security Identity Providers Usage Patterns

Use these patterns to choose and apply the right username/password identity store.

## Pattern: Keep auth data in your ORM model with JPA

When to use:

- The application already uses Hibernate ORM.
- User records belong to the same relational model as the rest of the app.
- You want entity mapping rather than SQL configuration.

Example:

```java
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.Id;
import jakarta.persistence.ManyToMany;
import jakarta.persistence.Table;

import io.quarkus.security.jpa.Password;
import io.quarkus.security.jpa.Roles;
import io.quarkus.security.jpa.RolesValue;
import io.quarkus.security.jpa.UserDefinition;
import io.quarkus.security.jpa.Username;

@Entity
@Table(name = "app_user")
@UserDefinition
public class User {
    @Id
    @GeneratedValue
    public Long id;

    @Username
    public String username;

    @Password
    public String password;

    @ManyToMany
    @Roles
    public java.util.List<Role> roles;
}

@Entity
public class Role {
    @Id
    @GeneratedValue
    public Long id;

    @RolesValue
    public String name;
}
```

This is the most natural fit when authentication data is application-owned and the team already understands JPA.

## Pattern: Authenticate against an existing schema with JDBC

When to use:

- The schema already exists and you should not remodel it as entities.
- Authentication needs only one or two SQL queries.
- You want the smallest integration surface.

Steps:

1. Write one query that takes the login name as its only parameter and returns the password hash and the role, for example `SELECT password, role FROM legacy_users WHERE login=?`.
2. Configure the realm as in [api.md](./api.md#jdbc-identity-store). Map the role column to `groups`.
3. If the roles are in another table, add a [separate roles query](./configuration.md#separate-roles-query).
4. If the salt and the iteration count have their own columns, describe the [bcrypt layout](./configuration.md#non-mcf-bcrypt-layout).

Prefer JDBC when the identity schema is stable, simple, and already managed outside the application model.

## Pattern: Delegate identity to LDAP

When to use:

- Users and groups are managed centrally in a directory.
- The application must not store passwords locally.
- Group membership should be resolved from LDAP rather than relational tables.

Steps:

1. Configure the connection, the bind identity, and the user search as in [api.md](./api.md#ldap-identity-store). Use `ldaps://`, because the bind password and the user passwords travel over this connection.
2. Map the groups with a filter that matches your directory layout, and check one user with and one without the group.
3. If users are nested below the base DN, turn on the [recursive search](./configuration.md#recursive-search).
4. Add the [cache](#pattern-cache-ldap-lookups-carefully) only after logins work.

Prefer LDAP when identity lifecycle belongs to enterprise infrastructure, not the app database.

## Pattern: Normalize external roles to application roles

When to use:

- Store-specific roles differ from the role names used in code.
- You want stable `@RolesAllowed` values even if LDAP groups or DB role names change.

Configuration:

```properties
quarkus.http.auth.roles-mapping."standardRole"=user
quarkus.http.auth.roles-mapping."admins"=admin
```

This keeps authorization annotations stable and avoids leaking directory or schema naming into resource code.

## Pattern: Seed local users for JPA or JDBC development

When to use:

- You want a fast local loop with disposable user data.
- The provider is JPA or JDBC and local testing should not depend on shared infrastructure.

Approach:

1. Use `%dev` or `%test` datasource settings plus `import.sql` or startup fixtures.
2. Store hashed passwords, typically bcrypt.
3. Keep `%prod` pointed at the real user store.

This gives repeatable local auth tests without weakening production password handling.

## Pattern: Cache LDAP lookups carefully

When to use:

- LDAP latency is noticeable.
- The app does many repeated authentications for the same users.

Configuration:

```properties
quarkus.security.ldap.cache.enabled=true
quarkus.security.ldap.cache.max-age=30s
quarkus.security.ldap.cache.size=500
```

Start with a short max age. Increase it only after confirming the staleness tradeoff is acceptable.

## Pattern: Use properties-file users for local development

When to use:

- You need a few fixed users for a demo or for `@QuarkusTest`.
- No database or directory should be needed.

Define the users as in [api.md](./api.md#properties-file-identity-store), and keep the realm in `%dev` and `%test` only. For tests that only need an identity, not a login, `@TestSecurity` is simpler; see [../security-testing/README.md](../security-testing/README.md).

## See Also

- [`../data-orm/README.md`](../data-orm/README.md) - ORM setup details behind JPA-backed identity entities
- [`../data-panache/README.md`](../data-panache/README.md) - Panache variants for JPA-backed user models
- [../security-testing/README.md](../security-testing/README.md) - Test identities without a login
