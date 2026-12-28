# Quarkus Data Hibernate Patterns

Use this file for task-shaped recipes. Entity, repository, and parameter details are in [api.md](./api.md).

## Pattern: Managed entity with a repository and a transactional service

When to use:

- Writes should be flushed automatically at commit.
- Callers need finder methods without hand-written queries.

Example, using the `Cat` entity and `Cat.Repo` from `api.md`:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.transaction.Transactional;

@ApplicationScoped
public class CatService {
    @Inject
    Cat.Repo repo;

    @Transactional
    public void adopt(String name, Cat.Breed breed) {
        Cat cat = new Cat();
        cat.name = name;
        cat.breed = breed;
        cat.persist();
    }

    @Transactional
    public void rename(String from, String to) {
        Cat cat = repo.findByName(from);
        cat.name = to;
    }
}
```

The `rename` change is written at commit with no `update()` call. When no cat has the name, `findByName` throws `NoResultException`.

## Pattern: Stateless entity with explicit writes

When to use:

- Every write must be visible in the code that makes it.
- The code path is a batch or import that should not track changes.

Example, using `Dog` from `api.md`:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.transaction.Transactional;

@ApplicationScoped
public class DogService {
    @Inject
    Dog.Repo repo;

    @Transactional
    public void add(String name, int weight) {
        Dog dog = new Dog();
        dog.name = name;
        dog.weight = weight;
        dog.insert();
    }

    @Transactional
    public void rename(String from, String to) {
        Dog dog = repo.findByName(from);
        dog.name = to;
        dog.update();
    }
}
```

Without `update()` the new name is not written.

## Pattern: Paginated, sorted REST list

When to use:

- A list endpoint takes `page`, `size`, and `sort` from the query string.
- You want the Jakarta Data parameter types from `api.md` instead of parsing parameters by hand.

Example:

```java
import jakarta.data.Order;
import jakarta.data.page.PageRequest;
import jakarta.ws.rs.BadRequestException;

import java.util.Set;

final class PageRules {

    private static final int MAX_PAGE = 10_000;
    private static final int MAX_SIZE = 100;

    static PageRequest check(PageRequest page, Order<?> order, Set<String> sortable) {
        if (page.page() > MAX_PAGE) {
            throw new BadRequestException("Page number too large");
        }
        if (!order.sorts().stream().allMatch(sort -> sortable.contains(sort.property()))) {
            throw new BadRequestException("Unknown sort field");
        }
        return page.size() > MAX_SIZE ? page.size(MAX_SIZE) : page;
    }
}
```

```java
import jakarta.data.Order;
import jakarta.data.page.PageRequest;
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

import java.util.List;
import java.util.Set;

@Path("cats")
public class CatResource {

    private static final Set<String> SORTABLE = Set.of(Cat_.NAME, Cat_.BIRTH);

    @Inject
    Cat.Repo repo;

    @GET
    public List<Cat> list(PageRequest pageRequest, Order<Cat> order) {
        PageRequest page = PageRules.check(pageRequest, order, SORTABLE);
        return repo.findAll().pages().request(page).sort(order).list();
    }
}
```

Request: `GET /cats?page=2&size=20&sort=name&sort=-birth`. Without the checks in `PageRules`, a client can read the whole table with one large `size`. An unknown `sort` field or a very large `page` is answered with `500`.

To return the paging metadata object, add a `Page<T>` method to the stateless `Dog.Repo` from `api.md`:

```java
import jakarta.data.Order;
import jakarta.data.page.Page;
import jakarta.data.page.PageRequest;
import jakarta.data.repository.Query;

// inside public interface Repo extends RecordRepository<Dog>
@Query("where weight > ?1")
Page<Dog> heavyPage(int minWeight, PageRequest pageRequest, Order<Dog> order);
```

Then return it from a resource, with the same checks. The `totalElements` and `totalPages` fields are omitted when `requestTotal=false`.

```java
import jakarta.data.Order;
import jakarta.data.page.Page;
import jakarta.data.page.PageRequest;
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.QueryParam;

import java.util.Set;

@Path("dogs")
public class DogResource {

    private static final Set<String> SORTABLE = Set.of(Dog_.NAME, Dog_.WEIGHT);

    @Inject
    Dog.Repo repo;

    @GET
    public Page<Dog> list(@QueryParam("minWeight") int minWeight, PageRequest pageRequest, Order<Dog> order) {
        PageRequest page = PageRules.check(pageRequest, order, SORTABLE);
        return repo.heavyPage(minWeight, page, order);
    }
}
```

Request: `GET /dogs?minWeight=10&page=1&size=20&sort=name`.

## Pattern: Reset or seed data at startup in development

When to use:

- A dev or test database should start with known rows.

```java
import io.quarkus.arc.profile.IfBuildProfile;
import io.quarkus.runtime.Startup;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.transaction.Transactional;

@IfBuildProfile(anyOf = {"dev", "test"})
@ApplicationScoped
public class DevDataReset {
    @Startup
    @Transactional
    void reset() {
        Cat_.repo().deleteAll();
    }
}
```

This deletes every `Cat`. `@Startup` runs the method at every start, in production too. A `%dev` or `%test` config profile does not stop it. `@IfBuildProfile` on the bean class leaves the bean out of the production build.

## Pattern: Mock a repository in a test

Add `quarkus-junit-mockito` with test scope. Then:

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.mockito.Mockito.when;

import org.junit.jupiter.api.Test;

import io.quarkus.test.InjectMock;
import io.quarkus.test.junit.QuarkusTest;
import jakarta.inject.Inject;

@QuarkusTest
class CatServiceTest {

    @InjectMock
    Cat.Repo repo;

    @Inject
    CatService service;

    @Test
    void renamesTheCat() {
        Cat tom = new Cat();
        tom.name = "Tom";
        when(repo.findByName("Tom")).thenReturn(tom);

        service.rename("Tom", "Felix");

        assertEquals("Felix", tom.name);
    }
}
```

The service receives the mock. Methods without a stub return the Mockito default, for example `count()` returns `0`.

## Pattern: Move from classic Panache

When to use:

- An application uses `io.quarkus.hibernate.orm.panache` and is moving to this module.

| Classic Panache | Quarkus Data Hibernate |
|-----------------|------------------------|
| `io.quarkus.hibernate.orm.panache.PanacheEntity` | `io.quarkus.data.hibernate.ManagedEntity` (same generated `Long id`) |
| `PanacheEntity` static calls such as `Item.count()` | A nested `Item.Repo` (injected or `Item_.repo()`), then `count()` |
| `PanacheRepository<T>` class | `ManagedRepository<T>` interface nested in the entity |
| `PanacheEntityBase` with a custom ID | `ManagedEntity.CustomId` with `ManagedRepository.CustomId<E, ID>` |
| `find(...)`, `list(...)`, `count(...)` on the entity or repository | Same method names on `ManagedRepository` |

Steps:

1. Change the base class and the import of each entity. Keep the public fields.
2. Add `quarkus-data-hibernate` and the annotation processor from `api.md`.
3. Move finder helpers into the nested repository as `@Find` or `@HQL` methods, or keep the `find(...)` shorthand.
4. Replace static calls on the entity with repository calls.

Classic and new entity types can live in the same application and datasource. An entity still extends one base class.

## See Also

- [configuration.md](./configuration.md) - Datasource and schema settings for these recipes
- [gotchas.md](./gotchas.md) - Import and build failures during migration
- [../data-panache/patterns.md](../data-panache/patterns.md) - The classic Panache recipes this module replaces
