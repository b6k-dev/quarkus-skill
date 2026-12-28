# Quarkus Web REST Usage Patterns

Use these patterns for repeatable HTTP API implementation workflows.

## Pattern: Bootstrap a JSON API

When to use:

- You are starting a new JSON-first service.

Command:

```bash
quarkus create app com.acme:catalog-service --extension='rest-jackson' --no-code
```

## Pattern: Keep endpoint return types concrete

When to use:

- You want native-friendly serialization and clearer API contracts.

Example:

```java
import java.util.List;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.jboss.resteasy.reactive.RestPath;
import org.jboss.resteasy.reactive.RestResponse;

@Path("/fruits")
class FruitResource {
    @GET
    public List<Fruit> list() {
        return List.of(new Fruit());
    }

    @GET
    @Path("{id}")
    public RestResponse<Fruit> byId(@RestPath String id) {
        return RestResponse.ok(new Fruit());
    }
}
```

Prefer this over returning raw `Response` unless dynamic payload typing is required.

## Pattern: Map service exceptions with a Jakarta REST ExceptionMapper

When to use:

- Service-layer exceptions should map to stable HTTP responses.
- You prefer a standard Jakarta REST `@Provider` over an annotation-based mapper.

Example:

```java
import jakarta.ws.rs.core.Response;
import jakarta.ws.rs.ext.ExceptionMapper;
import jakarta.ws.rs.ext.Provider;

@Provider
class UnknownFruitMapper implements ExceptionMapper<UnknownFruitException> {
    @Override
    public Response toResponse(UnknownFruitException exception) {
        return Response.status(Response.Status.NOT_FOUND)
                .entity(exception.getMessage())
                .build();
    }
}
```

## Pattern: Return `application/problem+json` errors

When to use:

- Clients expect one standard error format (RFC 9457) for application, validation, and security errors.

Dependency, next to `quarkus-rest-jackson` or `quarkus-rest-jsonb`:

```xml
<dependency>
    <groupId>io.quarkiverse.httpproblem</groupId>
    <artifactId>quarkus-http-problem</artifactId>
</dependency>
```

Example:

```java
import io.quarkiverse.httpproblem.HttpProblem;
import jakarta.ws.rs.core.Response;

class OutOfStockProblem {
    static HttpProblem of(String sku) {
        return HttpProblem.builder()
                .withTitle("Out of stock")
                .withStatus(Response.Status.CONFLICT)
                .withDetail("No stock left for " + sku)
                .with("sku", sku)
                .build();
    }
}
```

Throw the result, `throw OutOfStockProblem.of(sku);`. In a `@ServerExceptionMapper` method, return `problem.toResponse()`. The extension also maps common exceptions such as `NotFoundException`, `ConstraintViolationException`, and authentication failures, so most `ExceptionMapper` classes become unnecessary. For these exceptions, your own `@ServerExceptionMapper` runs only after you switch off the built-in one, for example with `quarkus.http-problem.mapper.constraint-violation-exception.enabled=false` (build time). To change every problem in one place, add a `ProblemPostProcessor` bean.

## Pattern: Upload file + JSON metadata in one request

When to use:

- Clients submit binary data and structured metadata together.

Example:

```java
import jakarta.ws.rs.BadRequestException;
import jakarta.ws.rs.Consumes;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.core.MediaType;
import org.jboss.resteasy.reactive.PartType;
import org.jboss.resteasy.reactive.RestForm;
import org.jboss.resteasy.reactive.multipart.FileUpload;

@Path("/uploads")
class UploadResource {
    static class Metadata {
        public String owner;
    }

    @POST
    @Consumes(MediaType.MULTIPART_FORM_DATA)
    public void upload(@RestForm("file") FileUpload file,
                @RestForm @PartType(MediaType.APPLICATION_JSON) Metadata metadata) {
        if (file == null || metadata == null) {
            throw new BadRequestException("The parts file and metadata are required");
        }
        // Move file.uploadedFile() to durable storage before the request ends.
    }
}
```

A part that the request does not contain is `null`.

## Pattern: Stream Server-Sent Events

When to use:

- Clients consume a continuous stream of named events.

Example:

```java
import io.smallrye.mutiny.Multi;
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.core.MediaType;
import jakarta.ws.rs.sse.OutboundSseEvent;
import jakarta.ws.rs.sse.Sse;
import org.jboss.resteasy.reactive.RestStreamElementType;

@Path("/books")
class BookStreamResource {
    @Inject
    Sse sse;

    @GET
    @RestStreamElementType(MediaType.TEXT_PLAIN)
    public Multi<OutboundSseEvent> stream() {
        return Multi.createFrom().items("Dune", "Neuromancer")
                .map(title -> sse.newEventBuilder()
                        .name("book")
                        .data(title)
                        .build());
    }
}
```

To push events to all connected clients as they happen, build the `Multi` as in [../concurrency/patterns.md](../concurrency/patterns.md#pattern-send-live-events-to-many-subscribers).

## Pattern: Hide sensitive JSON fields by role

When to use:

- A returned POJO contains fields that only some roles may see.

Example:

```java
import io.quarkus.resteasy.reactive.jackson.EnableSecureSerialization;
import io.quarkus.resteasy.reactive.jackson.SecureField;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.Produces;
import jakarta.ws.rs.core.MediaType;
import org.jboss.resteasy.reactive.RestPath;

class User {
    public String name;
    @SecureField(rolesAllowed = "admin")
    public String email;
}

@Path("/users/{id}")
@Produces(MediaType.APPLICATION_JSON)
@EnableSecureSerialization
class UserResource {
    @GET
    public User get(@RestPath String id) {
        return new User();
    }
}
```

`@SecureField` is provided by `quarkus-rest-jackson`, and role expressions are validated at startup. Quarkus decides at build time, from the declared return type, whether a method needs the check. Where it does not apply, every caller sees the field:

| Declared return type | Field is hidden |
|----------------------|-----------------|
| `User`, `Uni<User>`, `RestResponse<User>`, `List<User>`, `Map<String, User>`, or a class with fields of these types | Yes |
| `Response`, `Uni<Response>`, `Object` | Only with `@Produces(MediaType.APPLICATION_JSON)` |
| `Optional<User>`, `Uni<RestResponse<User>>`, `Iterable<User>`, `Map<String, List<User>>`, or a generic `Page<User>` with a `List<T>` field | Only with `@EnableSecureSerialization` |
| `User[]`, raw `List`, `Multi<User>`, and any type with a media type such as `application/vnd.acme+json` | No |

The body of an exception mapper is protected only when the failing endpoint is. Set both annotations on the resource class, as in the example, and test every endpoint as a caller without the role.

## Pattern: Generate CRUD resources with REST Data with Panache

When to use:

- You need generated CRUD endpoints for a Hibernate ORM Panache entity or repository.

Dependencies:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-hibernate-orm-rest-data-panache</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-jdbc-postgresql</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-rest-jackson</artifactId>
</dependency>
```

Example:

```java
import io.quarkus.hibernate.orm.panache.PanacheEntity;
import jakarta.persistence.Entity;

@Entity
public class Person extends PanacheEntity {
    public String name;
    public int age;
}
```

```java
import io.quarkus.hibernate.orm.rest.data.panache.PanacheEntityResource;
import io.quarkus.rest.data.panache.MethodProperties;
import io.quarkus.rest.data.panache.ResourceProperties;

@ResourceProperties(path = "people")
public interface PeopleResource extends PanacheEntityResource<Person, Long> {
    @MethodProperties(exposed = false)
    boolean delete(Long id);
}
```

List endpoints accept `page` (0-based, default `0`), `size` (default `20`, rejected with HTTP 400 above `quarkus.rest-data-panache.max-page-size`), `sort` (comma-separated direct fields, `-` for descending), and `namedQuery`. Field-name query parameters filter by direct `String`, primitive, wrapper, `Boolean`, `Character`, `Double`, `Float`, `Integer`, `Long`, `Short`, or `Byte` fields. An unknown parameter gives HTTP 400, and `@SecureField` fields cannot be used as a filter or in `sort`. Do not name an entity field `page`, `size`, `sort`, or `namedQuery`: the parameter then pages and filters at the same time, so `?size=50` returns only rows whose `size` is 50. `page` has no upper limit, and a very large value gives HTTP 500. For repository-backed resources extend `PanacheRepositoryResource<PersonRepository, Person, Long>`. Add extra default methods to the interface, use `@ResourceProperties`/`@MethodProperties` to customize exposure, paths, paging, HAL, and roles, and implement `io.quarkus.hibernate.orm.rest.data.panache.RestDataResourceMethodListener<Person>` to hook before/after add, update, and delete.

## Pattern: Run blocking work off the event loop

When to use:

- A method returns `Uni` but performs blocking calls or JTA work.

Example:

```java
import io.smallrye.common.annotation.Blocking;
import io.smallrye.mutiny.Uni;
import jakarta.inject.Inject;
import jakarta.persistence.EntityManager;
import jakarta.transaction.Transactional;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/orders")
class OrderResource {
    @Inject
    EntityManager entityManager;

    @GET
    @Path("/count")
    @Blocking
    @Transactional
    public Uni<Long> count() {
        Long count = entityManager
                .createQuery("select count(o) from PurchaseOrder o", Long.class)
                .getSingleResult();
        return Uni.createFrom().item(count);
    }
}
```

`@Blocking` keeps the JTA work off the event loop. For virtual threads, return a plain value and annotate the endpoint with `@RunOnVirtualThread` instead.

## See Also

- [../concurrency/README.md](../concurrency/README.md) - Thread selection, virtual threads, and live events for many subscribers
