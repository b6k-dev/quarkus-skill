# Quarkus Data Panache API Reference

Use this file for classic Panache runtime APIs with short, copy-ready examples.

## Extension entry point

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-hibernate-orm-panache</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-jdbc-postgresql</artifactId>
</dependency>
```

Add the JDBC driver extension for your database, for example `quarkus-jdbc-postgresql` or `quarkus-jdbc-h2`.

## Active record with `PanacheEntity`

```java
import jakarta.persistence.Entity;
import io.quarkus.hibernate.orm.panache.PanacheEntity;
import java.time.LocalDate;

@Entity
public class Person extends PanacheEntity {
    public String name;
    public LocalDate birth;
    public Status status; // enum Status { Alive, Deceased }
}
```

`PanacheEntity` gives you a generated `Long id` plus static helpers like `listAll()`, `findById()`, `count()`, and `delete()`. The id comes from the sequence `Person_SEQ`. A Flyway or Liquibase script must create it with an increment of 50 (see [../data-orm/gotchas.md](../data-orm/gotchas.md#sequences)).

Use public fields for mapped attributes and put Jakarta Persistence annotations on them. Use `@Transient` for a field that must not be persisted. For Criteria queries or native SQL, call `Person.getEntityManager()` or `Person.getSession()`.

## Entity field access and bytecode enhancement

Panache enhances entities at build time. It generates missing getters and setters for public fields and rewrites public field reads and writes in enhanced classes to accessor calls, so `person.name` calls `getName()` or `setName()` even when the code accesses the field directly.

```java
import jakarta.persistence.Entity;
import io.quarkus.hibernate.orm.panache.PanacheEntity;

@Entity
public class Person extends PanacheEntity {
    public String name;

    public String getName() {
        return name.toUpperCase();
    }

    public void setName(String name) {
        this.name = name.toLowerCase();
    }
}
```

With these accessors, reading `person.name` returns the uppercase value and assigning `person.name = "MiXeD"` stores `"mixed"`. Entities in external JARs need an empty `META-INF/beans.xml` in that JAR so Quarkus indexes and enhances them.

## Active record with custom IDs: `PanacheEntityBase`

```java
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.Id;
import io.quarkus.hibernate.orm.panache.PanacheEntityBase;

@Entity
public class Person extends PanacheEntityBase {
    @Id
    @GeneratedValue
    public Integer id;

    public String name;
}
```

## Repository pattern with `PanacheRepository`

```java
import jakarta.enterprise.context.ApplicationScoped;
import io.quarkus.hibernate.orm.panache.PanacheRepository;

@ApplicationScoped
public class PersonRepository implements PanacheRepository<Person> {
}
```

## Repository pattern with custom IDs: `PanacheRepositoryBase`

```java
import jakarta.enterprise.context.ApplicationScoped;
import io.quarkus.hibernate.orm.panache.PanacheRepositoryBase;

@ApplicationScoped
public class PersonRepository implements PanacheRepositoryBase<Person, Integer> {
}
```

## Common CRUD helpers

```java
import java.util.List;
import java.util.Optional;

Person p = new Person();
p.name = "Stef";
p.status = Status.Alive;
p.persist();
boolean managed = p.isPersistent();

Person one = Person.findById(1L);
Optional<Person> maybe = Person.findByIdOptional(1L);
List<Person> all = Person.listAll();
List<Person> alive = Person.list("status", Status.Alive);

long total = Person.count();
long aliveCount = Person.count("status", Status.Alive);

boolean deleted = Person.deleteById(1L);
long removed = Person.delete("status", Status.Deceased);
int updated = Person.update("status = ?1 where name = ?2", Status.Alive, "stef");
```

`update(...)` returns `int` and `delete(...)` returns `long`. Both execute bulk HQL mutations that bypass the persistence context: already-loaded entities are not updated or removed. Clear the persistence context or refresh an affected entity after an update before relying on its state.

For an entity with a `@Version` attribute, a plain bulk update leaves the version unchanged. Write `update versioned` in the HQL to increment it:

```java
Item.update("update versioned Item i set i.name = ?1 where i.name = ?2", "new", "old");
```

Write helpers such as `persist()`, `update()`, `delete()`, and `deleteById()` must run inside an active transaction, usually provided by `@Transactional` on the calling method.

## Missing and duplicate results

| Call | No match | More than one match |
|------|----------|---------------------|
| `findById(id)` / `findByIdOptional(id)` | `null` / empty `Optional` | not possible for an ID |
| `find(...).firstResult()` | `null` | first row |
| `find(...).firstResultOptional()` | empty `Optional` | first row |
| `find(...).singleResult()` | `NoResultException` | `NonUniqueResultException` |
| `find(...).singleResultOptional()` | empty `Optional` | `NonUniqueResultException` |

An unmapped exception becomes HTTP 500 in a REST endpoint. For a 404, use the `Optional` methods with `orElseThrow(NotFoundException::new)`; see [patterns.md](./patterns.md#pattern-rest-resource-with-panache).

## Simplified queries

```java
import java.util.Map;

Person.find("name", name).firstResult();
Person.list("status", Status.Alive);
Person.list("order by name");
Person.find("name = ?1 and status = ?2", name, Status.Alive).list();
Person.find("name = :name and status = :status", Map.of("name", name, "status", Status.Alive)).list();
```

Panache expands short forms into normal HQL; full HQL still works.

- Find: a query starting with `from`, `select`, or `with` is used as written. `order by ...` and `where ...` get `from EntityName` prepended. A query with no spaces or `=` and exactly one parameter gets ` = ?1` appended. Any other query becomes `from EntityName where <query>`.
- Update: a query starting with `update ` is used as written, except legacy `update from ...` has `from` removed. `from ...` becomes `update ...`. Otherwise Panache prefixes `update EntityName set` (or `update EntityName` when the query starts with `set `), after appending ` = ?1` to a query with no spaces or `=` and exactly one parameter.
- Delete: a query starting with `delete ` is used as written, and `from ...` becomes `delete ...`. Otherwise Panache prefixes `delete from EntityName where`, after appending ` = ?1` to a query with no spaces or `=` and exactly one parameter.

Pass parameters by 1-based index (`?1`) with `Object...` or by name with a `Map<String, Object>`. Bind user input as a parameter, never concatenate it into the query string: concatenated input becomes part of the HQL, so a value such as `x' or name <> 'x` changes the query.

```java
Person.find("name = ?1", name).firstResult();
```

## Paging and range queries

```java
import io.quarkus.hibernate.orm.panache.PanacheQuery;
import io.quarkus.panache.common.Page;

PanacheQuery<Person> query = Person.find("status", Status.Alive).page(Page.ofSize(25));

List<Person> first = query.list();
List<Person> second = query.nextPage().list();
int pages = query.pageCount();
long count = query.count();
```

```java
List<Person> firstRange = Person.find("status", Status.Alive)
        .range(0, 24)
        .list();
```

Page indexes start at 0: `Page.of(0, 25)` and `Page.ofSize(25)` both give the first page. `Page` does not limit the size, so clamp client input before `page(...)`; see [patterns.md](./patterns.md#pattern-paging-with-a-limit-and-a-sort-allowlist).

A range includes both start and end indexes. Do not mix `range()` and page-navigation methods on the same query: after `range(...)`, page-dependent methods throw `UnsupportedOperationException` until you call `page(...)`, which clears the range.

## Sorting

```java
import io.quarkus.panache.common.Sort;

List<Person> people = Person.listAll(Sort.by("name").and("birth"));
List<Person> alive = Person.list("status", Sort.by("name"), Status.Alive);
List<Person> nullsFirst = Person.listAll(Sort.by("birth", Sort.NullPrecedence.NULLS_FIRST));
```

Use `listAll(Sort)` or `findAll(Sort)` for sorting without a filter; `list(Sort)` does not exist. Panache puts each column name in backticks, so a sort name cannot inject HQL. It does not check that the name is an attribute: an unknown name, or a name with a direction such as `name desc`, fails at query time with `org.hibernate.query.SemanticException`. Check a sort name from user input against an allowlist. For HQL functions in a sort clause, disable escaping:

```java
List<Person> people = Person.listAll(Sort.by("lower(name)").disableEscaping());
```

`Sort` cannot be combined with a named query; put the `order by` clause in the named query instead.

## Named queries

```java
import jakarta.persistence.Entity;
import jakarta.persistence.NamedQuery;

@Entity
@NamedQuery(name = "Person.byName", query = "from Person where name = ?1")
@NamedQuery(name = "Person.countByName", query = "select count(p) from Person p where p.name = ?1")
@NamedQuery(name = "Person.deleteByName", query = "delete from Person where name = ?1")
public class Person extends PanacheEntity {
    public String name;
}

Person p = Person.find("#Person.byName", "stef").firstResult();
long number = Person.count("#Person.countByName", "stef");
long deleted = Person.delete("#Person.deleteByName", "stef");
```

Prefix the query name with `#`. `count`, `update`, and `delete` each need a named query of their own kind, as above. With `#Person.byName`, they throw an exception. To count the results of a select query, call `Person.find("#Person.byName", "stef").count()`. Named queries can only be declared on entity classes or their superclasses.

## Hibernate filters

```java
import java.util.List;
import java.util.Map;
import org.hibernate.annotations.Filter;
import org.hibernate.annotations.FilterDef;
import org.hibernate.annotations.ParamDef;

@Entity
@FilterDef(name = "byName", defaultCondition = "name = :name",
        parameters = @ParamDef(name = "name", type = String.class))
@Filter(name = "byName")
public class Person extends PanacheEntity {
    public String name;
}

List<Person> people = Person.find("from Person p")
        .filter("byName", Map.of("name", "Stef"))
        .list();
```

`PanacheQuery.filter(name, parameters)` enables a Hibernate filter while fetching that query's results and removes it afterwards. Use `filter(name)` for a filter without parameters. Declare the filter with `@FilterDef` on an entity or package and apply it to the entity with `@Filter`. Enabling filters modifies the Hibernate `Session` while results are fetched; filters enabled on the session outside this API are not preserved.

## Projections

```java
import io.quarkus.runtime.annotations.RegisterForReflection;

@RegisterForReflection
public record PersonName(String name) {
}

List<PersonName> names = Person.find("status", Status.Alive)
        .project(PersonName.class)
        .list();
```

`project(Class)` builds a DTO projection using constructor parameters. The compiler must retain parameter names (`<maven.compiler.parameters>true</maven.compiler.parameters>`, enabled by default for projects generated with the Quarkus Maven archetype). `@RegisterForReflection` keeps the DTO available in native mode.

If the query already has a `select` clause, the DTO needs a constructor matching the selected values and can have multiple constructors. A `select new` query cannot be combined with `.project(Class)`.

When a DTO has multiple constructors, Panache picks the constructor annotated with `@ProjectedConstructor`; failing that, a constructor with a `@ProjectedFieldName` parameter; failing that, the first non-parameterless constructor. Annotate the intended constructor to avoid ambiguity:

```java
import io.quarkus.hibernate.orm.panache.common.ProjectedConstructor;
import io.quarkus.runtime.annotations.RegisterForReflection;

@RegisterForReflection
public class PersonView {
    public final String name;

    @ProjectedConstructor
    public PersonView(String name) {
        this.name = name;
    }

    public PersonView(String name, String alias) {
        this(name);
    }
}
```

Use `@ProjectedFieldName` for a path into a referenced entity or for an HQL expression, including aggregates:

```java
import io.quarkus.hibernate.orm.panache.common.ProjectedFieldName;
import io.quarkus.runtime.annotations.RegisterForReflection;

@RegisterForReflection
public record DogWeightTotal(
        @ProjectedFieldName("owner.name") String ownerName,
        @ProjectedFieldName("SUM(weight)") Double totalWeight) {
}

List<DogWeightTotal> totals = Dog.find(
        "FROM Dog d JOIN d.owner o GROUP BY o.name")
        .project(DogWeightTotal.class)
        .list();
```

Use `@NestedProjectedClass` on a nested DTO class to project an `@Embedded`, `@ManyToOne`, or `@OneToOne` association as a nested object. It does not support `@OneToMany` or `@ManyToMany` relations:

```java
import io.quarkus.hibernate.orm.panache.common.NestedProjectedClass;
import io.quarkus.runtime.annotations.RegisterForReflection;

@RegisterForReflection
public class DogOwnerView {
    public String name;
    public OwnerView owner;

    public DogOwnerView(String name, OwnerView owner) {
        this.name = name;
        this.owner = owner;
    }

    @NestedProjectedClass
    public static class OwnerView {
        public String name;

        public OwnerView(String name) {
            this.name = name;
        }
    }
}

PanacheQuery<DogOwnerView> dogs = Dog.findAll().project(DogOwnerView.class);
```

## Flush helpers

```java
import jakarta.transaction.Transactional;

@Transactional
void create(Person p) {
    p.persistAndFlush();
}
```

`flush()` and `persistAndFlush()` send pending changes to the database. The transaction still has to commit. Use them only for early feedback, see [patterns.md](./patterns.md#pattern-early-flush-for-fast-failure).

## Locking

```java
import jakarta.persistence.LockModeType;

Person locked = Person.findById(id, LockModeType.PESSIMISTIC_WRITE);

Person alsoLocked = Person.find("name", name)
        .withLock(LockModeType.PESSIMISTIC_WRITE)
        .firstResult();
```

Lock queries must run inside a transaction. The lock is released when the transaction ends, so annotate the method that acquires the lock with `@Transactional`.

## Streams

```java
try (Stream<Person> stream = Person.streamAll()) {
    return stream.map(p -> p.name).toList();
}
```

`stream*` methods mirror the `list*` methods. A stream needs an active request context or a transaction. A REST method, a test method, and a `@Scheduled` method can stream without `@Transactional`. A plain thread throws `ContextNotActiveException`; annotate the CDI bean method that runs the stream with `@ActivateRequestContext` (`jakarta.enterprise.context.control.ActivateRequestContext`). Close the stream with try-with-resources to release its `ResultSet`.

## One persistence unit per Panache entity

A Panache entity can belong to only one persistence unit. Panache resolves the right `EntityManager` for that entity automatically. For multiple persistence units, see [../data-orm-advanced/README.md](../data-orm-advanced/README.md).

## See Also

- [../data-orm-advanced/README.md](../data-orm-advanced/README.md) - Several persistence units and multitenancy
