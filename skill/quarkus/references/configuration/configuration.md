# Quarkus Configuration Settings Reference

Use this file for source precedence, profile controls, and high-value Quarkus config keys.

## Config source priority (high to low)

| Source | Typical location | Ordinal |
|--------|------------------|---------|
| System properties | `-Dkey=value` | `400` |
| Environment variables | shell/container env | `300` |
| Dotenv file | `$PWD/.env` | `295` |
| Working directory config | `$PWD/config/application.properties` | `260` |
| Classpath app config | `src/main/resources/application.properties` | `250` |
| MicroProfile default file | `META-INF/microprofile-config.properties` | `100` |

If the same key exists in multiple sources, the highest-priority source wins.

- Each `application.properties` on the classpath, including one in a dependency jar, is a separate source; overrides are per property.
- In dev mode, `config/application.properties` must be under the build tool output directory (`target/config/application.properties` for Maven, `build/classes/java/main/config/application.properties` for Gradle); a clean removes it.

## High-value Quarkus configuration keys

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.profile` | `prod` (outside dev/test) | You need to activate one or more custom profiles |
| `quarkus.config.profile.parent` | - | Profile values should fall back to a parent profile |
| `quarkus.config.locations` | - | Config must be loaded from extra files/URIs |
| `quarkus.config.fixed-at-build-time` | `false` | Freeze all runtime configuration to build-time values (build time) |
| `quarkus.config.sources.system-only` | `false` | Read runtime config only from system properties and environment variables (build time; superseded by `fixed-at-build-time`) |
| `quarkus.config.mapping.validate-unknown` | - | Set to `false` to allow unmapped keys under a `@ConfigMapping` prefix; validation is enabled by default |
| `quarkus.config.log.values` | - | You need diagnostics for resolved config values at DEBUG in the `io.smallrye.config` category |
| `quarkus.config.build-time-mismatch-at-runtime` | `warn` | Set to `fail` to refuse startup when build-time config values differ at runtime |
| `quarkus.config-tracking.enabled` | `false` | You want build-time config tracking artifacts (build time) |
| `quarkus.config-tracking.directory` | - | Tracking output should go to a custom directory; default `${project.basedir}/.quarkus` (build time) |
| `quarkus.config-tracking.file-prefix` | `quarkus` | Tracking filename prefix must be customized (build time) |
| `quarkus.config-tracking.file-suffix` | `-config-dump` | Tracking filename suffix must be customized (build time) |
| `quarkus.config-tracking.file` | - | Tracking output should use a fixed path; overrides prefix/suffix and overrides directory unless it is a relative path (build time) |
| `quarkus.config-tracking.exclude` | - | Specific properties should be excluded from tracking (build time) |
| `quarkus.config-tracking.hash-options` | - | Tracked option values should be hashed with SHA-512 (build time) |
| `quarkus.config-tracking.use-user-home-alias-in-paths` | `true` | Set to `false` to keep absolute home paths instead of replacing the home directory with `~` (build time) |

## External configuration locations

Load additional configuration files:

```properties
quarkus.config.locations=/etc/acme/app.properties,tenant-defaults.properties
```

| Location | Where Quarkus looks | When it is missing |
|----------|---------------------|--------------------|
| Path without a scheme, absolute or relative to the working directory | File system and classpath | Ignored |
| `file:/etc/acme/app.properties`, only absolute | File system | Build or startup fails with `SRCFG00035` |
| `http:`, `https:`, or `jar:` URL | That URL | Build or startup fails with `SRCFG00035` |

- There is no `classpath:` scheme. It fails with `SRCFG00033`. Write the resource name without a scheme.
- A path can name a directory. Quarkus then loads all configuration files in it.
- Only `.properties` files are read, and `.yaml` or `.yml` files with `quarkus-config-yaml`. Other files are ignored without a message.
- When `application.properties` contains the setting, the build reads the locations too, even with a `%prod.` prefix. Leave out the scheme when a file exists only on the server.
- The loaded files get the ordinal of the source that declares the setting. Declared in `application.properties`, they override `application.properties` itself, but not environment variables. Set `config_ordinal` inside a file to change its ordinal. When two files contain the same key, the one listed first wins.

## Configuration from external systems

| Source | Extension |
|--------|-----------|
| Kubernetes ConfigMaps and Secrets, read through the API server | `io.quarkus:quarkus-kubernetes-config` |
| Kubernetes Service Binding | `io.quarkus:quarkus-kubernetes-service-binding` |
| Spring Cloud Config Server | `io.quarkus:quarkus-spring-cloud-config-client` |
| Consul key-value store | `io.quarkiverse.config:quarkus-config-consul` |
| HashiCorp Vault | `io.quarkiverse.vault:quarkus-vault` |

## YAML configuration

Add the `quarkus-config-yaml` extension to use `application.yaml` (or `application.yml`):

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-config-yaml</artifactId>
</dependency>
```

Precedence and syntax rules:

- If both properties and YAML files are present, YAML wins.
- If both extensions exist, `.yaml` wins over `.yml`.
- Profile keys must be quoted in double quotes: `"%test"`, `"%staging"`.
- A YAML `~` null key lets one property be both a value and a parent: `one.two` and `one.two.three`.
- An external `config/application.yaml` in the working directory overrides the classpath file.
- Profile-aware files (`application-{profile}.yaml`) require the matching base `application.yaml` (even empty) in the same location, and all files must use the same extension.
- Expressions use the same syntax; reference nested values with a dot, for example `${x.factor}`.

Example with a profile:

```yaml
quarkus:
  http:
    port: 8081
"%staging":
  quarkus:
    http:
      port: 8082
```

## Profiles and precedence controls

Activate profiles from outside the application:

```bash
QUARKUS_PROFILE=staging,tenant-a java -jar target/quarkus-app/quarkus-run.jar
./mvnw quarkus:dev -Dquarkus.profile=staging
```

Setting `quarkus.profile` in `application.properties` also replaces the `dev` profile in dev mode, so `%dev.` values no longer apply. Set `quarkus.config.profile.parent=common` there if all profiles share a parent.

Inline profile-specific keys:

```properties
quarkus.http.port=9090
%dev.quarkus.http.port=8181
%staging.quarkus.http.port=8088
```

Profile-aware files: `application-dev.properties`, `application-staging.properties`.

Rules that affect resolution order:

- Profile-aware files override inline `%profile.` entries in `application.properties`.
- For multiple active profiles, the last profile listed has highest priority; Quarkus checks profiles in reverse order.
- A profile-specific key can list several profiles, for example `%prod,dev.my.prop=1234`; the property with the most specific profile wins.
- When `quarkus.config.profile.parent` is set, a property absent from the active profile falls back to the parent profile.
- Profile-aware files require the base `application.properties` (even empty) in the exact same location to be included.
- Do not set `quarkus.profile`, `quarkus.test.profile`, or `quarkus.config.profile.parent` inside profile-aware files; the profile must be known before those files load.
- In `.env`, profile keys use the `_{PROFILE}_` prefix, for example `_DEV_QUARKUS_HTTP_PORT=8181`.
- The default runtime profile is the profile used at build time (`prod` unless changed); override it at runtime with `quarkus.profile`.

## Environment variable and dotenv usage

Runtime env var example:

```bash
export QUARKUS_DATASOURCE_PASSWORD=secret
```

Run with `java -jar target/quarkus-app/quarkus-run.jar` for a runner JAR or `./target/myapp-runner` for a native executable.

Dotenv example (`$PWD/.env`):

```properties
QUARKUS_DATASOURCE_PASSWORD=secret
_DEV_QUARKUS_HTTP_PORT=8181
```

Keep `.env` files local and out of version control. In dev mode, `.env` can be in the project root. Variables from `.env` are not visible through `System.getenv(String)`.

### Environment variable name conversion

For a property like `foo.BAR.baz`, config checks these env names:

1. `foo.BAR.baz` (exact)
2. `foo_BAR_baz` (replace non-alphanumeric/non-underscore chars with `_`)
3. `FOO_BAR_BAZ` (same replacement, then uppercase)

SmallRye Config adds additional conversions:

| Property name | Env var name |
|---------------|--------------|
| `foo."bar".baz` | `FOO__BAR__BAZ` |
| `foo.bar-baz` | `FOO_BAR_BAZ` |
| `foo.bar[0]` | `FOO_BAR_0_` |
| `foo.bar[0].baz` | `FOO_BAR_0__BAZ` |

### Names with user-defined segments

In `QUARKUS_DATASOURCE_MY_DS_JDBC_URL`, the part `MY_DS` could stand for `my-ds`, `my.ds`, or `myDs`. Quarkus compares it with the keys that other sources declare. Without a match it reads `my.ds`, and the datasource `my-ds` stays inactive.

- A name of lowercase letters, such as `orders`, always works: `QUARKUS_DATASOURCE_ORDERS_JDBC_URL`.
- For other names, read a variable of your own:

```properties
quarkus.datasource."my-ds".db-kind=postgresql
%prod.quarkus.datasource."my-ds".jdbc.url=${MY_DS_URL}
```

- Or declare the key with an empty value, `%prod.quarkus.datasource."my-ds".jdbc.url=`. A quoted name matches a variable with double underscores, here `QUARKUS_DATASOURCE__MY_DS__JDBC_URL`. The key `db-kind` alone is not enough, because it is a build-time property.
- REST client names need no declaration: `QUARKUS_REST_CLIENT_STOCK_API_URL` sets `quarkus.rest-client.stock-api.url`.

## Reserved prefixes and lifecycle

- The `quarkus.` prefix is reserved for Quarkus core/extensions.
- Use your own namespace (for example `acme.*`) for application keys.
- Build-time-fixed properties require rebuild to take effect.
- During the build, Quarkus records configuration into the artifact; system properties, environment variables, `.env`, and build system sources are excluded from recording.

## Freeze configuration at build time

Set `quarkus.config.fixed-at-build-time=true` to bake `application.properties` values into the artifact at highest priority. At runtime, external sources (properties files, `.env`, system properties, environment variables) no longer affect configuration. Only `java.io.tmpdir`, `user.home`, and `user.dir` are resolved at runtime for `@WithDefault` expressions. `@WithDefault` and recorder values still work. This setting supersedes `quarkus.config.sources.system-only`.

## Build-time configuration tracking

Enable tracking:

```properties
quarkus.config-tracking.enabled=true
```

Then compare changes between builds with the Maven goal:

```bash
./mvnw process-resources quarkus:track-config-changes
```

The build records the options it read in a dump file under `.quarkus/`. The goal logs options that changed since that dump and writes the current values to `target/quarkus-prod-config-check`; without a dump it does nothing. It also writes all dependencies to `target/quarkus-prod-dependencies.txt`. Use `hash-options` for a comma-separated list of property names whose values are hashed with SHA-512, and `exclude` for names to omit from the report.
