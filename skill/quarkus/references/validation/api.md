# Quarkus Validation API Reference

Use this file for Bean Validation annotations and the runtime API of Quarkus Hibernate Validator, with short copy-ready examples. Recipes that combine these are in `patterns.md`.

## Dependencies

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-hibernate-validator</artifactId>
</dependency>
```

- The version comes from the Quarkus BOM.
- Without this extension, the constraint annotations on endpoints, CDI beans, and config mappings are not enforced.
- The REST examples below also need `io.quarkus:quarkus-rest` and `io.quarkus:quarkus-rest-jackson`.

## Constraints

Use the annotations in `jakarta.validation.constraints`, for example `@NotNull`, `@NotBlank`, `@Size`, `@Min`, `@Max`, `@Email`, and `@Pattern`.

## REST endpoint parameters and bodies

```java
import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.ws.rs.Consumes;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.Produces;
import jakarta.ws.rs.QueryParam;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.core.MediaType;

@Path("/books")
public class BookResource {

    @POST
    @Consumes(MediaType.APPLICATION_JSON)
    @Produces(MediaType.APPLICATION_JSON)
    public String create(@NotNull @Valid Book book) {
        return "ok";
    }

    @GET
    @Path("/search")
    @Produces(MediaType.TEXT_PLAIN)
    public String search(@QueryParam("q") @NotBlank String q) {
        return q;
    }
}
```

```java
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;

public class Book {

    @NotBlank
    public String title;

    @Min(1)
    public int pages;
}
```

- A failing constraint on an endpoint parameter, such as a `@Valid` body or a query parameter, returns HTTP 400.
- The response has the header `validation-exception: true` and this body:

```json
{
  "title": "Constraint Violation",
  "status": 400,
  "violations": [
    { "field": "create.book.title", "message": "must not be blank" }
  ]
}
```

- `field` is `<method>.<parameter>.<property>` (`search.q` for the query parameter). Parameter names need compiler `-parameters`, see `web-rest`.
- The body is JSON when the endpoint produces JSON. See `gotchas.md` for `text/plain` endpoints.
- Constraints on the return value of an endpoint are not user input. They return HTTP 500, see below.

## Service method validation

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.validation.Valid;
import jakarta.validation.constraints.NotNull;

@ApplicationScoped
public class BookService {

    public void save(@NotNull @Valid Book book) {
        // business logic
    }
}
```

- Constraints on parameters and return values of CDI bean methods are checked on each call. Call the bean through injection so the CDI proxy runs the check.
- A violation throws `jakarta.validation.ConstraintViolationException`. The REST layer maps it to HTTP 500, unless the caller catches it.
- Return value violations on REST endpoints are also HTTP 500.

## Manual validation

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.validation.ConstraintViolation;
import jakarta.validation.Validator;
import java.util.Set;

@ApplicationScoped
public class BookChecker {

    @Inject
    Validator validator;

    public Set<ConstraintViolation<Book>> check(Book book) {
        return validator.validate(book);
    }
}
```

- Inject `Validator` or `ValidatorFactory` instead of bootstrapping one with `Validation.*`. See [gotchas.md](./gotchas.md) for native builds.
- Use manual validation for rules that are only sometimes needed. For endpoint input, `@Valid` is simpler.

## Groups

- Declare group marker interfaces that extend `jakarta.validation.groups.Default`.
- Assign constraints to groups, and add `@ConvertGroup(to = ...)` next to `@Valid` on the endpoint parameter.
- A constraint that is only in a custom group does not run for `validate(bean)` with the default group.
- Full example: [patterns.md](./patterns.md#pattern-separate-create-and-update-rules).

## Custom constraints with injected beans

```java
import static java.lang.annotation.ElementType.FIELD;

import jakarta.validation.Constraint;
import jakarta.validation.Payload;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target({ FIELD })
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = KnownCategoryValidator.class)
public @interface KnownCategory {
    String message() default "unknown category";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;

@ApplicationScoped
public class KnownCategoryValidator implements ConstraintValidator<KnownCategory, String> {

    @Inject
    CategoryStore store;

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        return value == null || store.exists(value);
    }
}
```

```java
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class CategoryStore {

    public boolean exists(String name) {
        return "books".equals(name);
    }
}
```

- Quarkus uses the CDI bean for a constraint validator when one exists for that class, so injection works.
- Use `@ApplicationScoped` when one instance serves all uses.
- Use `@Dependent` when `initialize(A constraintAnnotation)` reads annotation attributes, so each use gets its own instance.
- Constraints are built at build time. Read runtime configuration through an injected bean, not in `initialize`.

## ValidatorFactory customization

```java
import io.quarkus.hibernate.validator.ValidatorFactoryCustomizer;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.validation.constraints.Email;
import org.hibernate.validator.BaseHibernateValidatorConfiguration;
import org.hibernate.validator.cfg.ConstraintMapping;

@ApplicationScoped
public class EmailValidatorCustomizer implements ValidatorFactoryCustomizer {

    @Override
    public void customize(BaseHibernateValidatorConfiguration<?> configuration) {
        ConstraintMapping mapping = configuration.createConstraintMapping();
        mapping.constraintDefinition(Email.class)
                .includeExistingValidators(false)
                .validatedBy(StrictEmailValidator.class);
        configuration.addMapping(mapping);
    }
}
```

```java
import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;
import jakarta.validation.constraints.Email;

public class StrictEmailValidator implements ConstraintValidator<Email, String> {

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        return value == null || value.matches("[^@\\s]+@[^@\\s]+\\.[a-z]{2,}");
    }
}
```

- Every bean implementing `ValidatorFactoryCustomizer` is applied. Use `@jakarta.annotation.Priority` to order them; higher priority runs first.
- `HibernateValidatorFactoryCustomizer` is deprecated for removal. Implement `ValidatorFactoryCustomizer`.
- Other injectable replacements (`MessageInterpolator`, `ParameterNameProvider`, `ConstraintValidatorFactory`, and others) are declared as beans of their type. Declare only one bean per type.

## Message locales

- Messages are resolved from the `Accept-Language` header of the current REST request, limited to the locales in `quarkus.locales`.
- Without a match, the message uses `quarkus.default-locale`, see [configuration.md](./configuration.md).
- Custom resolution: implement `org.hibernate.validator.spi.messageinterpolation.LocaleResolver` as a CDI bean. Resolvers run by `@Priority`; the first non-null locale wins.
- A locale returned by a resolver must also be listed in `quarkus.locales`. Otherwise the request fails with HTTP 500 and `HV000250: Uninitialized locale`.
- Example: [patterns.md](./patterns.md#pattern-localize-violation-messages).

## Validation of configuration mappings

Constraints on `@ConfigMapping` members are checked at startup. See [patterns.md](./patterns.md#pattern-fail-startup-on-invalid-configuration).

## Entity validation with Hibernate ORM

Hibernate Validator also validates entities on persist and flush, and uses constraints for DDL. Mode settings are in [configuration.md](./configuration.md). Entity example: [patterns.md](./patterns.md#pattern-keep-entity-constraints-in-the-schema-and-at-persist).

## See Also

- [gotchas.md](./gotchas.md) - Status codes and common failures
- [../web-rest/api.md](../web-rest/api.md) - Endpoint and exception mapping APIs
