# Validation Reference

Use this module when the task is about Bean Validation in Quarkus: validating REST request bodies and parameters, validating CDI service methods, custom constraints, validation messages and locales, validating `@ConfigMapping` values, or entity constraints in Hibernate ORM.

## Overview

Quarkus validation is Hibernate Validator behind the `quarkus-hibernate-validator` extension.

- Constraints from `jakarta.validation.constraints` are enforced on REST endpoint parameters and bodies, on CDI bean methods, and on configuration mappings.
- Violations of REST endpoint parameters become HTTP 400 with a JSON violation report. Violations deeper in the same request, for example in a service method, become HTTP 500. GraphQL operations report violations in the `errors` list of the response (see [web-graphql](../web-graphql/api.md#validation)).
- The `ValidatorFactory` is managed by Quarkus. Inject `Validator` or `ValidatorFactory` instead of bootstrapping your own.
- Validator settings (`quarkus.hibernate-validator.*`) and message locales are build-time properties.

## General guidelines

- Put `@NotNull @Valid` on request bodies and `@Valid` on nested objects. Without `@Valid`, constraints of the object are not checked. Without `@NotNull`, an empty JSON body reaches the method as `null`.
- Validate user input at the REST boundary. Treat service-layer violations as programming errors unless you map them yourself.
- Keep constraint validators small. Inject services into `@ApplicationScoped` validators and keep heavy setup out of `isValid`.
- Do not create a `ValidatorFactory` yourself. Configure it with `quarkus.hibernate-validator.*` properties, a `ValidatorFactoryCustomizer`, and CDI beans such as a `ClockProvider` or a `MessageInterpolator`.

## Scope split

- Exception mapping in general, JSON, and status codes belong to `web-rest`. This module only covers the validation violation report.
- Config property names, profiles, and `@ConfigMapping` itself belong to `configuration`.
- CDI scopes and bean discovery for validators belong to `dependency-injection`.
- Entity lifecycle validation and DDL generation are described here, but ORM setup belongs to `data-orm`.

## Quick Routing

1. Annotations, endpoint validation, service methods, manual `Validator`, custom constraints, `ValidatorFactory` customization -> `api.md`
2. Validator and locale properties -> `configuration.md`
3. Groups, localized messages, config validation at startup, entity constraints -> `patterns.md`
4. Unexpected 500s, missing validation, locale and native issues -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Validation annotations, endpoint and service validation, manual validator, custom constraints, factory customization
- [configuration.md](./configuration.md) - Hibernate Validator, locale, and ORM validation mode properties
- [patterns.md](./patterns.md) - Create/update groups, localized messages, startup config validation, entity constraints
- [gotchas.md](./gotchas.md) - Status codes, missing validation, message and native pitfalls

## See Also

- [../web-rest/README.md](../web-rest/README.md) - REST endpoints, JSON, and exception mapping that this module's 400 and 500 responses depend on
- [../web-graphql/README.md](../web-graphql/README.md) - Validation errors in GraphQL responses
- [../configuration/README.md](../configuration/README.md) - `@ConfigMapping`, profiles, and build-time vs runtime properties
- [../dependency-injection/README.md](../dependency-injection/README.md) - CDI scopes for constraint validators and customizers
- [../data-orm/README.md](../data-orm/README.md) - Hibernate ORM entities and schema generation
- [../native-image/README.md](../native-image/README.md) - Native build constraints for the validator
