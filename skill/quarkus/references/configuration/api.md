# Quarkus Configuration API Reference (MicroProfile Config / SmallRye)

Use this file for runtime config APIs with short, copy-ready examples.

## `@ConfigProperty`

```java
import jakarta.enterprise.context.ApplicationScoped;
import org.eclipse.microprofile.config.inject.ConfigProperty;

import java.util.Optional;

@ApplicationScoped
class GreetingConfig {
    @ConfigProperty(name = "greeting.message")
    String message;

    @ConfigProperty(name = "greeting.suffix", defaultValue = "!")
    String suffix;

    @ConfigProperty(name = "greeting.name")
    Optional<String> name;
}
```

- Use it for a few single keys; group related keys with `@ConfigMapping`.
- Missing required keys fail startup.
- `defaultValue` is used when the key is missing.
- `Optional<T>` allows missing keys.
- `@Inject` is optional on `@ConfigProperty` members.

## Programmatic access

```java
import io.smallrye.config.SmallRyeConfig;
import org.eclipse.microprofile.config.ConfigProvider;

import java.util.Optional;

SmallRyeConfig cfg = ConfigProvider.getConfig().unwrap(SmallRyeConfig.class);
String db = cfg.getValue("database.name", String.class);
Optional<String> maybeDb = cfg.getOptionalValue("database.name", String.class);
```

Do not use `System.getProperty` or `System.getenv` to read configuration; they bypass config sources, profiles, and expressions.

## `@ConfigMapping` (recommended)

A mapping is an interface annotated with `@io.smallrye.config.ConfigMapping`.

```java
import io.smallrye.config.ConfigMapping;
import io.smallrye.config.WithDefault;
import io.smallrye.config.WithName;

@ConfigMapping(prefix = "server")
interface ServerConfig {
    String host();
    int port();
    Log log();

    interface Log {
        @WithDefault("false")
        boolean enabled();

        @WithName("file-suffix")
        @WithDefault(".log")
        String suffix();
    }
}
```

```java
import jakarta.inject.Inject;

@Inject
ServerConfig server;
```

- `server.host` -> `host()`
- `server.log.file-suffix` -> `log().suffix()`
- Method names map to kebab-case by default (`theHost()` -> `server.the-host`). Change with `@ConfigMapping(prefix = "server", namingStrategy = ConfigMapping.NamingStrategy.VERBATIM)` or `SNAKE_CASE`.
- `@WithName` overrides a member name; `@WithParentName` lets a group inherit its parent prefix instead of its method name.

```java
import io.smallrye.config.ConfigMapping;
import io.smallrye.config.WithParentName;

@ConfigMapping(prefix = "server")
interface ServerWithParent {
    @WithParentName
    HostAndPort hostAndPort();

    interface HostAndPort {
        String host();
        int port();
    }
}
```

This maps `server.host` and `server.port` to `hostAndPort()`.

- A missing required member fails startup with `NoSuchElementException`. Use `Optional<T>`, `OptionalInt`, an optional group `Optional<Group>`, or `@WithDefault`.
- Unknown keys under a mapping prefix fail startup validation by default; set `quarkus.config.mapping.validate-unknown=false` to allow them.
- Retrieve outside CDI with `ConfigProvider.getConfig().unwrap(SmallRyeConfig.class).getConfigMapping(ServerConfig.class)`. This works only for a mapping that is also injected somewhere in the application. Otherwise it fails with `SRCFG00027`.

## Collections, maps, converters

```java
import io.smallrye.config.ConfigMapping;
import io.smallrye.config.WithConverter;
import org.eclipse.microprofile.config.spi.Converter;

import java.util.List;
import java.util.Map;

@ConfigMapping(prefix = "app")
interface AppConfig {
    List<String> origins();
    Map<String, String> labels();

    @WithConverter(UpperCaseConverter.class)
    String mode();
}

public class UpperCaseConverter implements Converter<String> {
    @Override
    public String convert(String value) {
        return value.toUpperCase();
    }
}
```

```properties
app.origins[0]=https://a.example
app.labels.team=payments
app.mode=dev
```

- Collections map from comma-separated values or indexed names (`app.origins[0]`). Indexes are sorted and gaps are ignored. `List` keeps order; `Set` does not. When one source has both forms of the same name, the indexed values win. Otherwise the source with the higher ordinal decides, so `APP_ORIGINS=a,b` in the environment replaces `app.origins[0]` from `application.properties`.
- A `Map` adds one key segment (`app.labels.team` -> key `team`). `@WithParentName` on a map removes the method name segment; `@WithUnnamedKey("key")` omits one key segment so values at the map path populate the named key.
- `@WithDefaults` on a map of groups returns a default group built from `@WithDefault` values for missing keys.
- A custom converter for one member goes in `@WithConverter`; an application-wide converter goes in `META-INF/services/org.eclipse.microprofile.config.spi.Converter`. In both cases the converter class and its no-arg constructor must be public.
- An application-wide converter also reads Quarkus' own settings of that type, so register one only for your own types. For `Duration`, `Path`, `Locale`, and other types with a Quarkus converter, it is ignored unless its `@Priority` is above `200`.

## Validation on mappings

Requires `quarkus-hibernate-validator`.

```java
import io.smallrye.config.ConfigMapping;
import jakarta.validation.constraints.Max;
import jakarta.validation.constraints.Size;

@ConfigMapping(prefix = "server")
interface ValidatedServerConfig {
    @Size(min = 2, max = 20)
    String host();

    @Max(10000)
    int port();
}
```

Validation runs automatically when the mapping is created.

## Property expressions

Supported forms: `${key}`, `${key:default}`, `${outer${inner}}` (inner expressions resolve first), and multiple expressions in one value. Lookups span all config sources.

- Expressions resolve when the property is read: at build time for build-time properties, at runtime for runtime-overridable properties.
- If an expression cannot expand and has no default, resolution throws `NoSuchElementException`.

See `patterns.md` for a fallback-chain example.

## Secret key expressions

```properties
my.secret=${aes-gcm-nopadding::ENCRYPTED_VALUE}
smallrye.config.secret-handler.aes-gcm-nopadding.encryption-key=${CONFIG_ENCRYPTION_KEY}
```

A value of the form `${handler::value}` is decoded by the `io.smallrye.config.SecretKeysHandler` named `handler`. Quarkus supports the handler of `io.smallrye.config:smallrye-config-crypto`. Keep the encryption key itself out of the file. See `patterns.md` for encryption and KeyStore setup.

## Static init safe mappings

```java
import io.quarkus.runtime.annotations.StaticInitSafe;
import io.smallrye.config.ConfigMapping;

@StaticInitSafe
@ConfigMapping(prefix = "bootstrap")
interface BootstrapConfig {
    String region();
}
```

A mapping used during static initialization requires `@StaticInitSafe`; custom `ConfigSource` classes have the same requirement. `@StaticInitSafe` can also annotate an injected `@ConfigProperty` field or parameter when a static-init/runtime value mismatch is intentional.

## Custom `ConfigSource`

Implement `org.eclipse.microprofile.config.spi.ConfigSource` (or `ConfigSourceProvider`) and register the class in `META-INF/services/org.eclipse.microprofile.config.spi.ConfigSource` (or the provider service file).

```java
package org.acme.config;

import io.quarkus.runtime.annotations.StaticInitSafe;
import org.eclipse.microprofile.config.spi.ConfigSource;

import java.util.Map;
import java.util.Set;

@StaticInitSafe
public class InMemoryConfigSource implements ConfigSource {
    private final Map<String, String> values = Map.of("acme.mode", "fast");

    @Override
    public int getOrdinal() {
        return 275;
    }

    @Override
    public Set<String> getPropertyNames() {
        return values.keySet();
    }

    @Override
    public String getValue(String propertyName) {
        return values.get(propertyName);
    }

    @Override
    public String getName() {
        return InMemoryConfigSource.class.getSimpleName();
    }
}
```

- The ordinal decides the priority; `275` is between `.env` and `application.properties` (see `configuration.md`).
- Without `@StaticInitSafe` the source is skipped during static init and only used at runtime init. Leave the annotation out if the source needs runtime services such as a database.

## `ConfigSourceFactory`

Use `io.smallrye.config.ConfigSourceFactory` when a source needs values from the current configuration. Register it in `META-INF/services/io.smallrye.config.ConfigSourceFactory`.

```java
package org.acme.config;

import io.smallrye.config.ConfigSourceContext;
import io.smallrye.config.ConfigSourceFactory;
import io.smallrye.config.ConfigValue;
import io.smallrye.config.PropertiesConfigSource;
import org.eclipse.microprofile.config.spi.ConfigSource;

import java.io.IOException;
import java.net.URI;
import java.util.Collections;
import java.util.OptionalInt;

public class UrlConfigSourceFactory implements ConfigSourceFactory {
    @Override
    public Iterable<ConfigSource> getConfigSources(ConfigSourceContext context) {
        ConfigValue value = context.getValue("acme.config.url");
        if (value == null || value.getValue() == null) {
            return Collections.emptyList();
        }

        try {
            return Collections.singletonList(new PropertiesConfigSource(URI.create(value.getValue()).toURL()));
        } catch (IOException e) {
            throw new IllegalStateException("Cannot load " + value.getValue(), e);
        }
    }

    @Override
    public OptionalInt getPriority() {
        return OptionalInt.of(290);
    }
}
```

`ConfigSourceFactory` priority sorts factories; it does not change the `ConfigSource` ordinal. The context reads values from the sources that are already initialized. Do not configure one factory with values from the sources of another factory: during the build they are missing.

## Config interceptors

Implement `io.smallrye.config.ConfigSourceInterceptor` and register it in `META-INF/services/io.smallrye.config.ConfigSourceInterceptor`. The chain intercepts name resolution before value conversion.

```java
package org.acme.config;

import io.smallrye.config.ConfigSourceInterceptor;
import io.smallrye.config.ConfigSourceInterceptorContext;
import io.smallrye.config.ConfigValue;

public class UpperCaseModeInterceptor implements ConfigSourceInterceptor {
    @Override
    public ConfigValue getValue(ConfigSourceInterceptorContext context, String name) {
        ConfigValue value = context.proceed(name);
        if (value != null && value.getValue() != null && name.endsWith(".mode")) {
            return value.withValue(value.getValue().toUpperCase());
        }
        return value;
    }
}
```

Call `context.proceed(name)` to continue the chain; return a `ConfigValue` to short-circuit it. Use `io.smallrye.config.ConfigSourceInterceptorFactory` (registered in `META-INF/services/io.smallrye.config.ConfigSourceInterceptorFactory`) when the interceptor needs the current chain or a priority.
