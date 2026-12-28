# Quarkus Security Identity Providers Gotchas

Common identity-store pitfalls, symptoms, and fixes.

## JPA identity store

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Application fails to initialize the JPA identity provider | More than one entity is annotated with `@UserDefinition` | Keep `@UserDefinition` on exactly one entity |
| SQL error on the user table | The table is named `user`, which is a restricted keyword in most databases | Use a safer table name such as `app_user` |
| HTTP 500 with `ELY08003: Unknown crypt string algorithm` during login | The stored password is plain text but `@Password` uses the default bcrypt (Modular Crypt Format) handling | Store bcrypt hashes, or use `@Password(PasswordType.CLEAR)` for test data |
| HTTP 500 with a `NullPointerException` in `JpaIdentityProviderUtil.addRoles` during login | The `String` field with `@Roles` is `null` | Store an empty string for users without roles, and make the column `NOT NULL` |
| Login accepts a long password with a wrong ending | Bcrypt ignores everything after the first 72 bytes | Refuse passwords with more than 72 bytes in UTF-8 when a user chooses one |
| Build fails with `Missing @RoleValue annotation on (non-String) role element type` | The `@Roles` field is a collection of entities, and the role entity has no `@RolesValue` field | Mark the `String` field with the role name in the role entity with `@RolesValue` |

## JDBC identity store

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Startup fails with `COM00001: Parameter 'hashColumn' must not be less than 1`, or login gives HTTP 500 with `ELY01052` | `password-index` is `0`, or it points to another column | Count the columns of the query from 1 |
| Roles never satisfy `@RolesAllowed` | SQL columns were not mapped to `groups` | Add `attribute-mappings.*.to=groups` for role columns |
| Bcrypt verification fails against an existing schema | Salt and iteration count are stored outside the password column but mapper still assumes MCF | Set `salt-index` and `iteration-count-index`, and `hash-encoding` and `salt-encoding` to the column encoding (a mismatch gives HTTP 500), or move to MCF storage |
| Startup succeeds but no users can authenticate | `quarkus.security.jdbc.enabled` was not set | Enable the JDBC realm explicitly |

## LDAP identity store

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Bind works but users are never found | `search-base-dn` or `rdn-identifier` does not match the directory layout | Verify the user subtree and identifier attribute |
| Users authenticate but have no roles | Group filter or filter base DN does not match the directory structure | Recheck `attribute-mappings.*.filter` and `filter-base-dn` |
| Role changes take time to appear | LDAP cache is enabled | Reduce `cache.max-age` or disable the cache |
| Auth is slow under load | Every request hits LDAP directly | Enable cache and tune connect/read timeouts after correctness is confirmed |

## Properties-file realms

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| 401 for a user whose password is correct, with a hashed embedded password | The stored hash was computed from the password alone, or with a different algorithm than `quarkus.security.users.embedded.algorithm` | Hash `username:realm:password` with the same algorithm and the realm name from `quarkus.security.users.embedded.realm-name` |

## Cross-provider choices

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| The setup feels overly complex for a simple user table | LDAP or custom SQL was chosen too early | Use JPA when auth data is app-owned, or JDBC when only a simple existing schema matters |
| Local testing depends on external infrastructure | Production identity source is reused in dev without a lighter profile | Add `%dev` or `%test` fixtures for JPA/JDBC, or a dedicated LDAP test server |
| Basic auth sends the password with every request | Plain HTTP exposes the password | Serve the application over TLS and set `quarkus.http.insecure-requests=disabled` in production |
| Password guesses are not limited | Quarkus identity stores do not lock accounts or count failed logins | Add rate limiting at a proxy or in the application |
