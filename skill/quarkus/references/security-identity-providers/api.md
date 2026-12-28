# Quarkus Security Identity Providers API Reference

Use this file for copy-ready JPA, JDBC, LDAP, and properties-file identity-store examples.

## Extension entry points

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-security-jpa</artifactId>
</dependency>

<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-elytron-security-jdbc</artifactId>
</dependency>

<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-elytron-security-ldap</artifactId>
</dependency>

<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-elytron-security-properties-file</artifactId>
</dependency>
```

The reactive JPA identity store is `quarkus-security-jpa-reactive`. It uses the same annotations and configuration as `quarkus-security-jpa`.

Pick one store first unless you have a clear need for multiple realms.

## JPA identity store

```java
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

import io.quarkus.elytron.security.common.BcryptUtil;
import io.quarkus.security.jpa.Password;
import io.quarkus.security.jpa.Roles;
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

    @Roles
    @Column(nullable = false)
    public String roles;

    public static User create(String username, String rawPassword, String roles) {
        User user = new User();
        user.username = username;
        user.password = BcryptUtil.bcryptHash(rawPassword);
        user.roles = roles;
        return user;
    }
}
```

- `@UserDefinition` must appear on exactly one entity.
- `@Roles` can map a comma-separated `String` or a role collection. Store an empty string for a user without roles. With `null`, the login fails with HTTP 500.
- Bcrypt uses only the first 72 bytes of a password. Refuse longer ones when a user chooses a password.
- Default `@Password` expects bcrypt hashes in Modular Crypt Format. Use `@Password(PasswordType.CLEAR)` for plain-text values in tests.

## JDBC identity store

```properties
quarkus.security.jdbc.enabled=true
quarkus.security.jdbc.principal-query.sql=SELECT password, role FROM app_user WHERE username=?
quarkus.security.jdbc.principal-query.bcrypt-password-mapper.enabled=true
quarkus.security.jdbc.principal-query.bcrypt-password-mapper.password-index=1
quarkus.security.jdbc.principal-query.attribute-mappings.0.index=2
quarkus.security.jdbc.principal-query.attribute-mappings.0.to=groups
```

The principal query must take exactly one parameter and return the password plus any role or attribute columns you want to map.

## LDAP identity store

```properties
quarkus.security.ldap.enabled=true
%prod.quarkus.security.ldap.dir-context.url=ldaps://ldap.example.com:636
%prod.quarkus.security.ldap.dir-context.principal=uid=admin,ou=system
%prod.quarkus.security.ldap.dir-context.password=${LDAP_BIND_PASSWORD}
quarkus.security.ldap.identity-mapping.rdn-identifier=uid
quarkus.security.ldap.identity-mapping.search-base-dn=ou=Users,dc=example,dc=com
quarkus.security.ldap.identity-mapping.attribute-mappings."cn".from=cn
quarkus.security.ldap.identity-mapping.attribute-mappings."cn".filter=(member=uid={0},ou=Users,dc=example,dc=com)
quarkus.security.ldap.identity-mapping.attribute-mappings."cn".filter-base-dn=ou=Roles,dc=example,dc=com
```

LDAP needs a bind context plus identity mapping. `{0}` in the group filter is substituted with the resolved user identifier.

## Properties-file identity store

Embedded users in `application.properties`, for development and tests. The realm is build-time, so prefix it with the profiles. Without a prefix, the users are part of the production build:

```properties
%dev,test.quarkus.security.users.embedded.enabled=true
%dev,test.quarkus.security.users.embedded.plain-text=true
%dev,test.quarkus.security.users.embedded.users.carol=${CAROL_PASSWORD:carol}
%dev,test.quarkus.security.users.embedded.roles.carol=admin,user
```

Hashed passwords are the default (`plain-text=false`). The stored value is the hex digest of `username:realm:password` with the algorithm in `quarkus.security.users.embedded.algorithm` (default `digest-sha-512`). Generate it with `echo -n 'carol:Quarkus:<password>' | sha512sum | cut -d ' ' -f 1`, where `Quarkus` is the realm name.

Users from classpath files, `users.properties` (`username=password`) and `roles.properties` (`username=role1,role2`):

```properties
%dev,test.quarkus.security.users.file.enabled=true
%dev,test.quarkus.security.users.file.plain-text=true
```

The `quarkus.security.users.file.*` keys are fixed at build time.

## Using loaded roles

```java
import jakarta.annotation.security.RolesAllowed;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.core.Context;
import jakarta.ws.rs.core.SecurityContext;

@Path("/me")
public class MeResource {
    @GET
    @RolesAllowed("user")
    public String me(@Context SecurityContext securityContext) {
        return securityContext.getUserPrincipal().getName();
    }
}
```

Every provider fills the authenticated principal and the role set that Quarkus authorization uses.
