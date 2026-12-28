# Quarkus Validation Usage Patterns

Use these patterns for validation tasks that combine several APIs. Single annotations and signatures are in `api.md`.

## Pattern: Separate create and update rules

When to use:

- One class is posted and put, and the identifier must be null on create but set on update.

Model:

```java
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Null;

public class Item {

    @Null(groups = Item.Post.class)
    @NotNull(groups = Item.Put.class)
    public Long id;

    @NotBlank
    public String title;

    public interface Post extends jakarta.validation.groups.Default {
    }

    public interface Put extends jakarta.validation.groups.Default {
    }
}
```

Resource:

```java
import jakarta.validation.Valid;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.groups.ConvertGroup;
import jakarta.ws.rs.Consumes;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.PUT;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.Produces;

@Path("/items")
public class ItemResource {

    @POST
    @Consumes("application/json")
    @Produces("application/json")
    public String create(@NotNull @Valid @ConvertGroup(to = Item.Post.class) Item item) {
        return "created";
    }

    @PUT
    @Consumes("application/json")
    @Produces("application/json")
    public String update(@NotNull @Valid @ConvertGroup(to = Item.Put.class) Item item) {
        return "updated";
    }
}
```

- `POST` with an `id` returns HTTP 400 with `create.item.id` set to `must be null`.
- `PUT` without an `id` returns HTTP 400 with `update.item.id` set to `must not be null`.
- The `Post` and `Put` groups extend `Default`, so unannotated constraints such as `title` apply to both.
- Without `@ConvertGroup`, the endpoint validates the `Default` group only, and the group-specific constraints do not run.

## Pattern: Localize violation messages

When to use:

- API clients send `Accept-Language` and expect messages in their language.

Properties:

```properties
quarkus.locales=en-US,fr-FR
quarkus.default-locale=en-US
```

Request and response:

```bash
curl -X POST http://localhost:8080/books \
  -H 'Content-Type: application/json' \
  -H 'Accept-Language: fr-FR' \
  -d '{"title":"","pages":0}'
```

```json
{
  "title": "Constraint Violation",
  "status": 400,
  "violations": [
    { "field": "create.book.title", "message": "ne doit pas être vide" }
  ]
}
```

- Only locales listed in `quarkus.locales` are selected. Without `fr-FR` there, the default message is used.
- Messages written as fixed strings in the annotation (`message = "Title may not be blank"`) are not translated. Use a message key instead, as below.
- The lookup only runs inside a REST request. Outside one, the default locale applies.

Translated message key:

```java
import jakarta.validation.constraints.NotBlank;

public class Book {

    @NotBlank(message = "{book.title.blank}")
    public String title;
}
```

```properties
# src/main/resources/ValidationMessages.properties (default bundle)
book.title.blank=Title may not be blank
```

```properties
# src/main/resources/ValidationMessages_de.properties
book.title.blank=Titel fehlt
```

- Keep `ValidationMessages.properties`. Without it, requests for the default locale fail with HTTP 500 and `HV000250`.
- Add a file for each language, and list each language in `quarkus.locales`.

## Pattern: Fail startup on invalid configuration

When to use:

- A service must not start with an out-of-range or malformed setting.

Mapping:

```java
import io.smallrye.config.ConfigMapping;
import jakarta.validation.constraints.Max;
import jakarta.validation.constraints.Size;

@ConfigMapping(prefix = "server")
public interface ServerConfig {

    @Size(min = 2, max = 20)
    String host();

    @Max(10)
    int port();
}
```

Properties:

```properties
server.host=localhost
server.port=20
```

Startup fails with a message like this:

```text
io.smallrye.config.ConfigValidationException: Configuration validation failed:
	server.port must be less than or equal to 10
```

- The check needs `quarkus-hibernate-validator`. Without it, the constraints are not checked.
- Property names and the mapping rules are in `configuration`.

## Pattern: Keep entity constraints in the schema and at persist

When to use:

- Constraints on an entity must also limit the database columns, and invalid entities must not reach the database.

Entity:

```java
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.Id;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Size;

@Entity
public class MyEntity {

    @Id
    @GeneratedValue
    public Long id;

    @NotNull
    @Size(max = 50)
    public String name;

    public String note;
}
```

- The default validation mode `auto` runs the callback and DDL checks. No setting is needed.
- With Hibernate generating the schema, `@NotNull` makes `name` NOT NULL and `@Size(max = 50)` sets its length to 50. `note` keeps the default 255 length.
- Do not name a column `value`. H2 reserves that word, and schema generation fails.
- `callback` validation throws `jakarta.validation.ConstraintViolationException` on persist or flush.
- A `ConstraintViolationException` raised outside an endpoint parameter becomes HTTP 500. See [gotchas.md](./gotchas.md).
- ORM setup and schema management are in `data-orm`.

## See Also

- [api.md](./api.md) - Annotations, endpoint validation, and the custom constraint API
- [configuration.md](./configuration.md) - Locale and validator properties
- [gotchas.md](./gotchas.md) - Status codes and common failures
- [../configuration/patterns.md](../configuration/patterns.md) - Configuration mapping workflows
- [../data-orm/README.md](../data-orm/README.md) - Entities and schema generation
