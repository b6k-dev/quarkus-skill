# Quarkus Configuration Gotchas

Common configuration pitfalls, symptoms, and fixes.

## Source Priority and Overrides

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| The log shows `Unrecognized configuration key "quarkus...." was provided; it will be ignored` | Typo, renamed property, or the extension that owns the property is missing | Fix the name, or add the extension. Renamed properties are listed in [SKILL.md](../../SKILL.md#names-that-changed) |
| Value in `application.properties` appears ignored | Higher-priority source (`-D`, env var, `.env`, `$PWD/config`, `application.yaml`) overrides it | Review higher-priority sources first |
| Runtime value differs from local dev expectation | Dev run picks up `.env` or shell vars unexpectedly | Inspect and clean local `.env`/env vars, then rerun |
| Values from a file in `quarkus.config.locations` never apply | The path has no scheme and does not exist, or the file does not end in `.properties`. Both are ignored without a message | Correct the path. Use `file:` when a missing file must stop the application |
| Build fails with `SRCFG00035: Failed to load resource file:/...` | `application.properties` names a `file:` location that exists only on the server. The build reads it too, also with `%prod.` | Leave out `file:`, or set `QUARKUS_CONFIG_LOCATIONS` on the server |
| `SRCFG00033: Scheme classpath not supported` | `quarkus.config.locations` contains `classpath:` | Write the resource name without a scheme |
| `System.getenv` returns null for a key set in `.env` | `.env` is a separate config source, not process environment | Read it through config injection or `ConfigProvider` |
| `application.properties` value ignored with YAML present | YAML takes precedence over properties | Keep the value in one format or override in YAML |

## Environment Variable Naming Pitfalls

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| An environment variable does not override a property | The name is converted wrongly. Only characters that are not letters or digits become `_`: `acme.max-size` is `ACME_MAX_SIZE`, but `acme.maxSize` is `ACME_MAXSIZE` | Convert the property name exactly |
| Profile-specific `.env` value is ignored | Profile key not prefixed with `_PROFILE_` style | Use `_DEV_...`, `_TEST_...`, etc. for profile-scoped dotenv keys |
| The environment variable for a named datasource such as `my-ds` is ignored | Quarkus cannot tell which name `MY_DS` stands for | Declare the key, or use a simple name (see [names with user-defined segments](./configuration.md#names-with-user-defined-segments)) |

## Profile Resolution Pitfalls

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `%dev` values do not apply in dev mode | `quarkus.profile` is set in `application.properties` and replaces the `dev` profile | Remove it and activate custom profiles with `QUARKUS_PROFILE` or `-Dquarkus.profile` |
| `%dev` values do not apply in the packaged application | It runs with the `prod` profile | Use `%prod.` values, or start it with the profile you need |
| Profile file values seem to "win" over inline profile keys | `application-{profile}.properties` has higher precedence than `%profile.` entries | Keep one source of truth per key per profile |
| Profile-aware file is ignored | Base `application.properties` or `application.yaml` is missing in the same location, or extensions differ | Add the base file (it can be empty) with the matching extension |
| Multiple profiles resolve unexpectedly | Last profile in `quarkus.profile=a,b,c` has highest priority | Order profiles intentionally and document the priority |
| Startup behavior is unstable across profiles | `quarkus.profile`, `quarkus.test.profile`, or `quarkus.config.profile.parent` is set in a profile-aware file | Set profile activation only in base sources, not profile-aware files |
| Runtime uses a different profile than expected | Default runtime profile is the profile used at build time | Build with the intended profile or set `quarkus.profile` at runtime |

## Mapping and Validation Pitfalls

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Startup fails with missing config mapping value | Required `@ConfigMapping` member has no value and no default | Add key, switch to optional type or optional group, or add `@WithDefault` |
| Mapping validation fails for unknown fields | Unknown-key validation is enabled for mapping | Remove unknown keys or set `quarkus.config.mapping.validate-unknown=false` |
| Validation annotations are ignored | Hibernate Validator extension missing | Add `quarkus-hibernate-validator` |
| `@InjectMock` fails for config mapping | Mapping implementation is not a normal CDI proxy bean | Mock via producer methods (for example `@io.quarkus.test.Mock`) |

## Build-Time vs Runtime Pitfalls

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Property change has no effect until rebuild | Property is build-time-fixed | Rebuild/repackage after changing the key |
| Runtime overrides never take effect | `quarkus.config.fixed-at-build-time=true` freezes all external config | Disable the setting or rebuild with the intended values |
| Startup fails with `A runtime config property value differs from the value that was injected` | A bean read the value during static init, for example in an observer of `@Initialized(ApplicationScoped.class)`, and a source without `@StaticInitSafe` changed it afterwards | Read the value in a `StartupEvent` observer, or annotate the source with `@StaticInitSafe`. The annotation on the injected field only accepts the difference |
| Hard to detect why artifact behavior changed | Build-time config drift not tracked | Enable `quarkus.config-tracking.enabled` and compare builds |

## Expressions and Defaults Pitfalls

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `${key:default}` default is not used | Key exists but is explicitly empty | Decide whether empty should be valid; if not, avoid setting empty value |
| Startup fails with `SRCFG00040` although `@ConfigProperty` has a `defaultValue` | The key exists with an empty value, which counts as `null`. The default applies only to a missing key | Remove the key, set a value, or inject `Optional<String>` |
| Startup fails on expression resolution | Nested expression references unresolved key | Verify all referenced keys and fallback chain |
| Secret expression fails to decrypt | Missing `smallrye-config-crypto`, unknown handler name, or missing encryption key | Add the dependency and configure matching `smallrye.config.secret-handler.*` handler settings |

## Custom Sources, Interceptors, and Converters

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Custom `ConfigSource` is missing during static init | Implementation is not marked `@StaticInitSafe` | Annotate it only if it is safe at static init |
| Custom source or interceptor is ignored | Class not registered via ServiceLoader | Add the fully qualified class name to `META-INF/services/org.eclipse.microprofile.config.spi.ConfigSource` or the matching SmallRye service file |
| `ServiceConfigurationError: ... Unable to get public no-arg constructor` for a registered converter, or `NoSuchMethodError` or `IllegalAccessError` for one in `@WithConverter` | The converter class or its no-arg constructor is not public | Make both public |
| A custom converter for `Duration` has no effect | Quarkus has its own converter for this type with priority `200`. The default for yours is `100` | Put `@WithConverter` on the member. A registered converter with `@Priority` above `200` works too, but then also reads Quarkus' own settings, such as `30s` |

## Namespace Pitfalls

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| App settings conflict with framework behavior | Application keys use reserved `quarkus.` prefix | Move app keys to your own namespace (for example `acme.*`) |
