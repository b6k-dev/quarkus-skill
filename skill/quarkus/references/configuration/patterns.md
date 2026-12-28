# Quarkus Configuration Usage Patterns

Use these patterns for repeatable configuration workflows.

## Pattern: Group Related Keys with `@ConfigMapping`

When to use:

- Multiple related keys belong to one domain concept.

Example:

```java
import io.smallrye.config.ConfigMapping;
import io.smallrye.config.WithDefault;

@ConfigMapping(prefix = "payments")
interface PaymentsConfig {
    String host();

    @WithDefault("30S")
    java.time.Duration timeout();

    Retry retry();

    interface Retry {
        @WithDefault("3")
        int maxAttempts();
    }
}
```

Prefer this over many scattered `@ConfigProperty` fields.

## Pattern: Environment-Specific Overrides with Profiles

When to use:

- Port, endpoint, or feature behavior differs by environment.

Example:

```properties
quarkus.http.port=9090
%dev.quarkus.http.port=8181
%staging.quarkus.http.port=8088
```

`dev`, `test`, and `prod` activate automatically. Activate other profiles from outside, with `QUARKUS_PROFILE=staging` or `-Dquarkus.profile=staging`.

Use profile-aware files when overrides become large:

- `application-staging.properties`
- `application-tenant-a.properties`

## Pattern: Layered Runtime Overrides for Deployments

When to use:

- Base config lives in the artifact but deploy-time values must stay external.

Example:

```properties
quarkus.config.locations=/etc/acme/app.properties
```

Without a scheme the file is optional, so the build, dev mode, and tests run without it. To make it mandatory on the server, set `QUARKUS_CONFIG_LOCATIONS=file:/etc/acme/app.properties` there.

Deployment override examples:

```bash
java -Dacme.api.host=api.internal -jar target/quarkus-app/quarkus-run.jar
export ACME_API_HOST=api.internal
```

## Pattern: Fallback Chains with Property Expressions

When to use:

- A key should resolve from runtime env first, then app defaults.

Example:

```properties
remote.host=quarkus.io
application.host=${HOST:${remote.host}}
application.url=https://${application.host}
```

`HOST` wins when it is set, otherwise `remote.host` is used.

## Pattern: Local Secret Handling with `.env`

When to use:

- Developers need local credentials without committing secrets.

Example (`.env`):

```properties
ACME_API_KEY=dev-secret
QUARKUS_DATASOURCE_PASSWORD=dev-password
```

Add `.env` to `.gitignore` and use real secret stores in production.

## Pattern: Encrypt Configuration Values

When to use:

- A secret must be stored in `application.properties` without plaintext.

Add the `smallrye-config-crypto` dependency (managed by the Quarkus BOM):

```xml
<dependency>
    <groupId>io.smallrye.config</groupId>
    <artifactId>smallrye-config-crypto</artifactId>
</dependency>
```

Encrypt a value with the Quarkus CLI:

```bash
quarkus config set --encrypt my.secret 1234
```

This writes `${aes-gcm-nopadding::...}` and, if missing, sets `smallrye.config.secret-handler.aes-gcm-nopadding.encryption-key` in `application.properties`. The default handler uses `AES/GCM/NoPadding`. The same encryption key is required wherever the value is decrypted.

Move the key out of `application.properties`, for example to an environment variable. A key next to the encrypted value protects nothing.

## Pattern: Store Secrets in a KeyStore

When to use:

- Secrets must not appear in `application.properties` at all.

Add both dependencies (managed by the Quarkus BOM). `smallrye-config-crypto` decrypts the values:

```xml
<dependency>
    <groupId>io.smallrye.config</groupId>
    <artifactId>smallrye-config-source-keystore</artifactId>
</dependency>
<dependency>
    <groupId>io.smallrye.config</groupId>
    <artifactId>smallrye-config-crypto</artifactId>
</dependency>
```

Create PKCS12 keystores for the encrypted values and the encryption key:

```bash
echo DLTb_9zxThxeT5iAQqswEl5Dn1ju4FdM9hIyVip35t5V | keytool -importpass -alias my.secret -keystore properties -storepass arealpassword -storetype PKCS12 -v
echo DDne5obnfH1RSeTg71xSZg | keytool -importpass -alias smallrye.config.secret-handler.aes-gcm-nopadding.encryption-key -keystore key -storepass anotherpassword -storetype PKCS12 -v
```

Configure both keystores in `config/application.properties`, in the directory where the deployed application starts:

```properties
smallrye.config.source.keystore."properties".path=properties
smallrye.config.source.keystore."properties".password=${PROPERTIES_KEYSTORE_PASSWORD}
smallrye.config.source.keystore."properties".handler=aes-gcm-nopadding

smallrye.config.source.keystore."key".path=key
smallrye.config.source.keystore."key".password=${KEY_KEYSTORE_PASSWORD}
```

Do not put these settings in `src/main/resources/application.properties`. The build reads that file too, and fails without the passwords (`SRCFG00014`).

The KeyStore alias is the config property name. The `handler` decrypts values from that keystore. Relative paths start in the working directory. Restrict access to the keystore files.

## Pattern: Validate Configuration at Startup

When to use:

- Invalid config should fail fast before serving traffic.

Example:

```java
import io.smallrye.config.ConfigMapping;
import jakarta.validation.constraints.Max;
import jakarta.validation.constraints.Min;

@ConfigMapping(prefix = "api")
interface ApiConfig {
    @Min(500)
    @Max(3000)
    int requestTimeoutMillis();
}
```

Requires `quarkus-hibernate-validator`.

## Pattern: Track Build-Time Configuration Drift

When to use:

- You need to detect build-time config changes between CI builds.

Example:

```properties
quarkus.config-tracking.enabled=true
```

```bash
./mvnw process-resources quarkus:track-config-changes
```

Each package build writes the dump `.quarkus/quarkus-prod-config-dump`. Keep it between builds, for example in the CI cache. The goal compares it with the current configuration and logs `Option ... has changed since the last build`. Without `process-resources`, it does not see the current `application.properties`. See `configuration.md` for the output files. Use `quarkus.config-tracking.hash-options` to hash sensitive values (SHA-512) and `quarkus.config-tracking.exclude` to omit keys.
