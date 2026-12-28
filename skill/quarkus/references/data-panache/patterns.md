# Quarkus Data Panache Usage Patterns

Use these patterns for repeatable classic Panache implementation workflows.

## Pattern: CRUD with active record

When to use:

- The entity owns straightforward persistence behavior.
- Static query helpers keep the feature easier to navigate.

Example:

```java
import java.util.List;
import jakarta.persistence.Entity;
import jakarta.transaction.Transactional;
import io.quarkus.hibernate.orm.panache.PanacheEntity;

@Entity
public class Person extends PanacheEntity {
    public String name;
    public Status status;

    public static List<Person> findAlive() {
        return list("status", Status.Alive);
    }
}

@Transactional
void create(String name) {
    Person p = new Person();
    p.name = name;
    p.status = Status.Alive;
    p.persist();
}
```

## Pattern: CRUD with repository style

When to use:

- You want injected collaborators, instance methods, or clearer separation from the entity class.

Example:

```java
import java.util.List;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.transaction.Transactional;
import io.quarkus.hibernate.orm.panache.PanacheRepository;

@ApplicationScoped
public class PersonRepository implements PanacheRepository<Person> {
    public List<Person> findAlive() {
        return list("status", Status.Alive);
    }
}

@ApplicationScoped
public class PersonService {
    @Inject
    PersonRepository people;

    @Transactional
    public void create(Person person) {
        people.persist(person);
    }
}
```

## Pattern: REST resource with Panache

When to use:

- You want small CRUD endpoints without a large service layer.

Example:

```java
import java.net.URI;
import jakarta.transaction.Transactional;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.NotFoundException;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.PUT;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.PathParam;
import jakarta.ws.rs.core.Response;

@Path("/persons")
public class PersonResource {
    public record PersonInput(String name) {
    }

    public record PersonView(long id, String name) {
    }

    @GET
    @Path("/{id}")
    public PersonView get(@PathParam("id") long id) {
        Person person = Person.<Person>findByIdOptional(id).orElseThrow(NotFoundException::new);
        return new PersonView(person.id, person.name);
    }

    @POST
    @Transactional
    public Response create(PersonInput input) {
        Person person = new Person();
        person.name = input.name();
        person.status = Status.Alive;
        person.persist();
        return Response.created(URI.create("/persons/" + person.id)).build();
    }

    @PUT
    @Path("/{id}")
    @Transactional
    public void rename(@PathParam("id") long id, PersonInput input) {
        Person person = Person.<Person>findByIdOptional(id).orElseThrow(NotFoundException::new);
        person.name = input.name();
    }
}
```

- The input record lists the fields that a client may set. With the entity as the request body, a client could also set `id` and `status`.
- `rename` needs no `persist()`. Hibernate ORM writes changes of a loaded entity at commit.
- If another request deletes the row before that commit, `rename` fails with an `OptimisticLockException`, also without `@Version`. Add the `ConflictMapper` from [../data-orm/api.md](../data-orm/api.md#optimistic-locking) to answer with `409` instead of `500`.
- The view record decides what the client sees. An entity in the response also loads its lazy associations. See [gotchas.md](./gotchas.md#entities-in-rest-responses).
- For a list, see the next pattern.

## Pattern: Paging with a limit and a sort allowlist

When to use:

- The table can grow beyond a small dataset.
- The client chooses the page, size, or sort field.

Example:

```java
import java.util.List;
import java.util.Set;
import jakarta.ws.rs.BadRequestException;
import jakarta.ws.rs.DefaultValue;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.QueryParam;
import io.quarkus.panache.common.Page;
import io.quarkus.panache.common.Sort;
import io.quarkus.runtime.annotations.RegisterForReflection;

@Path("/persons")
public class PersonPageResource {
    private static final Set<String> SORTABLE = Set.of("name");

    @RegisterForReflection
    public record PersonRow(Long id, String name) {
    }

    @GET
    public List<PersonRow> page(
            @QueryParam("index") @DefaultValue("0") int index,
            @QueryParam("size") @DefaultValue("20") int size,
            @QueryParam("sort") @DefaultValue("name") String sort) {
        if (index < 0 || index > 10_000 || !SORTABLE.contains(sort)) {
            throw new BadRequestException();
        }
        int pageSize = Math.max(1, Math.min(size, 100));
        return Person.findAll(Sort.by(sort).and("id"))
                .page(Page.of(index, pageSize))
                .project(PersonRow.class)
                .list();
    }
}
```

- The allowlist and the limit are required. Panache does not check the sort name or limit the page size; see [api.md](./api.md#paging-and-range-queries).
- The upper limit for `index` stops requests that skip millions of rows. It also prevents an overflow: Panache computes `index * size` as an `int`, and a negative result is answered with `500`.
- `and("id")` gives rows with the same name a fixed order. Without it, a row can appear on two pages or on none.
- Use `listAll()` and `streamAll()` only for tables that stay small.

## Pattern: Projection for read models

When to use:

- The endpoint only needs a subset of columns.
- You want to avoid returning the full entity graph.

Example:

```java
import java.util.List;
import io.quarkus.runtime.annotations.RegisterForReflection;

@RegisterForReflection
public record PersonSummary(String name) {
}

List<PersonSummary> summaries = Person.find("status", Status.Alive)
        .project(PersonSummary.class)
        .list();
```

Use records when possible; they make projection constructors explicit and compact.

## Pattern: Early flush for fast failure

When to use:

- You need to catch a persistence failure before the transaction finishes.

Example:

```java
import org.hibernate.exception.ConstraintViolationException;
import jakarta.transaction.Transactional;

@Transactional
void register(Person person) {
    try {
        person.persistAndFlush();
    } catch (ConstraintViolationException e) {
        throw new NameTakenException(person.name, e);
    }
}
```

Without the flush, the insert can run at commit, after the `try` block. `NameTakenException` is your own `RuntimeException`, so the transaction still rolls back. Do not continue with the same session after the failure.

## Pattern: Testing active record code

When to use:

- Your feature calls static Panache methods on entities, and the test needs a result that is hard to create in the database.

Example, for a bean with `boolean isOpen() { return Person.count() < 100; }`:

```java
import static org.junit.jupiter.api.Assertions.assertFalse;
import io.quarkus.panache.mock.PanacheMock;
import io.quarkus.test.junit.QuarkusTest;
import jakarta.inject.Inject;
import org.junit.jupiter.api.Test;
import org.mockito.Mockito;

@QuarkusTest
class RegistrationTest {
    @Inject
    Registration registration;

    @Test
    void closesWhenFull() {
        PanacheMock.mock(Person.class);
        Mockito.when(Person.count()).thenReturn(100L);

        assertFalse(registration.isOpen());
        PanacheMock.verify(Person.class).count();
    }
}
```

Add `io.quarkus:quarkus-panache-mock` in test scope. `PanacheMock` covers static methods, including custom static methods, and resets after each test. Call `PanacheMock.verify(...)` and `PanacheMock.do*` for static methods, not `Mockito.verify`.

Mocks do not run HQL. Test queries against a Dev Services database, see [../testing/README.md](../testing/README.md).

## Pattern: Testing repository code

When to use:

- Your feature injects a Panache repository bean.

Example, for a bean with `boolean isOpen() { return people.count() < 100; }`:

```java
import static org.junit.jupiter.api.Assertions.assertFalse;
import io.quarkus.test.InjectMock;
import io.quarkus.test.junit.QuarkusTest;
import jakarta.inject.Inject;
import org.junit.jupiter.api.Test;
import org.mockito.Mockito;

@QuarkusTest
class RegistrationTest {
    @InjectMock
    PersonRepository people;

    @Inject
    Registration registration;

    @Test
    void closesWhenFull() {
        Mockito.when(people.count()).thenReturn(100L);

        assertFalse(registration.isOpen());
    }
}
```

Add `io.quarkus:quarkus-junit-mockito` in test scope. `@InjectMock` replaces the repository bean for that test class.

## See Also

- [../quarkus-data/README.md](../quarkus-data/README.md) - Experimental alternative with Jakarta Data repositories
- [../testing/README.md](../testing/README.md) - Mocks, test transactions, and test profiles
