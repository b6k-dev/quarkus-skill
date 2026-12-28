# Quarkus MongoDB Testing Reference

Use this file for test dependencies and mocking of MongoDB repositories and active-record entities in `@QuarkusTest`.

## Test dependencies

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-junit-mockito</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-panache-mock</artifactId>
    <scope>test</scope>
</dependency>
```

- `quarkus-junit-mockito` provides `@InjectMock` for CDI beans such as repositories.
- `quarkus-panache-mock` provides `PanacheMock` for static methods of active-record entities. Add it only when the tests mock those statics.

## Test data and services

Dev Services starts a MongoDB container for tests when no connection is configured. Container sharing is off in test mode. See [configuration.md](./configuration.md#dev-services). Mock the repository when a test only needs the resource logic.

## Mock a repository

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.api.Test;
import org.mockito.Mockito;
import io.quarkus.test.InjectMock;
import io.quarkus.test.junit.QuarkusTest;

@QuarkusTest
class PersonRepositoryMockTest {

    @InjectMock
    PersonRepository persons;

    @Test
    void returnsStubbedCount() {
        Mockito.when(persons.count()).thenReturn(23L);

        long count = persons.count();

        assertEquals(23L, count);
    }
}
```

- `@InjectMock` replaces the CDI bean for the test. The repository class needs `@ApplicationScoped` as in [api.md](./api.md#repository-pattern-panachemongorepository).

## Mock an active-record entity

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.api.Test;
import org.mockito.Mockito;
import io.quarkus.panache.mock.PanacheMock;
import io.quarkus.test.junit.QuarkusTest;

@QuarkusTest
class PersonEntityMockTest {

    @Test
    void mocksStaticCount() {
        PanacheMock.mock(Person.class);
        Mockito.when(Person.count()).thenReturn(23L);

        long count = Person.count();

        assertEquals(23L, count);
    }
}
```

- Call `PanacheMock.mock(Entity.class)` before stubbing. The stubbed call never reaches MongoDB, so the test needs no database.
- Use `PanacheMock.verify(Entity.class)` to verify calls on the entity. `Mockito.verify` cannot see the static call.
- `PanacheMock` resets after each test.

## See Also

- [../testing/README.md](../testing/README.md) - `@QuarkusTest`, test profiles, and general test resources
- [../dev-services/README.md](../dev-services/README.md) - how Dev Services containers are started and shared
