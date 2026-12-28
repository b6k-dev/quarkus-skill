# Quarkus Validation Configuration Reference

Use this file for Hibernate Validator, message locale, and ORM validation-mode settings. All properties here are fixed at build time, so set them in `application.properties` or as build-time system properties.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.hibernate-validator.fail-fast` | `false` | Stop at the first constraint violation instead of collecting all of them (build time) |
| `quarkus.hibernate-validator.method-validation.allow-overriding-parameter-constraints` | `false` | An overriding method must declare its own parameter constraints instead of failing with `ConstraintDefinitionException` (build time) |
| `quarkus.hibernate-validator.method-validation.allow-parameter-constraints-on-parallel-methods` | `false` | A method implementing several parallel types declares parameter constraints (build time) |
| `quarkus.hibernate-validator.method-validation.allow-multiple-cascaded-validation-on-return-values` | `false` | More than one type in a hierarchy marks the same return value for cascaded validation (build time) |
| `quarkus.hibernate-validator.expression-language.constraint-expression-feature-level` | `bean-properties` | Restrict the EL features allowed in static `message` attributes: `default`, `none`, `variables`, `bean-properties`, `bean-methods` (build time) |
| `quarkus.locales` | Set containing the build system locale | List the locales that `Accept-Language` may select for messages. `all` includes every locale and adds at least 23 MB to a native executable. A locale returned by a `LocaleResolver` must be listed here too (build time) |
| `quarkus.default-locale` | JVM default locale | Choose the message locale when no `Accept-Language` value matches. Native executables default to `en-US` on GraalVM for JDK 24 and later (build time) |
| `quarkus.hibernate-orm.validation.mode` | `auto` | Choose `callback` (lifecycle validation), `ddl` (constraints in DDL), or `none`. `auto` enables both `callback` and `ddl` when the validator extension is present (build time) |

`quarkus.hibernate-orm.validation.enabled` is deprecated. Use `quarkus.hibernate-orm.validation.mode`.

## Typical setups

Locales for `Accept-Language` messages:

```properties
quarkus.locales=en-US,fr-FR
quarkus.default-locale=en-US
```

Stop at the first violation:

```properties
quarkus.hibernate-validator.fail-fast=true
```

Use constraints for the schema only, without entity lifecycle validation:

```properties
quarkus.hibernate-orm.validation.mode=ddl
```

## See Also

- [api.md](./api.md) - Annotations and validator APIs these settings affect
- [patterns.md](./patterns.md) - Localized messages and entity constraints
- [../configuration/configuration.md](../configuration/configuration.md) - Build-time vs runtime property rules
