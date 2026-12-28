# Quarkus Reactive Data Testing Reference

Use this file for testing Hibernate Reactive, reactive Panache, and reactive SQL clients in `@QuarkusTest`.

## Test dependencies

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-junit</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-test-vertx</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-test-hibernate-reactive-panache</artifactId>
    <scope>test</scope>
</dependency>
```

- `quarkus-test-vertx` provides `@io.quarkus.test.vertx.RunOnVertxContext`, `UniAsserter`, and `UniAsserterInterceptor`; it also brings `quarkus-test-common`, which provides `@io.quarkus.test.TestReactiveTransaction`.
- `quarkus-test-hibernate-reactive-panache` provides `io.quarkus.test.hibernate.reactive.panache.TransactionalUniAsserter`.
- Add the `quarkus-test-hibernate-reactive-panache` dependency only when tests use `TransactionalUniAsserter`.

Dev Services starts a database in test mode when no connection is configured, so keep connection properties under `%prod.` as described in [configuration.md](./configuration.md).

## Run a reactive test with `@RunOnVertxContext`

Annotate the test method with `@RunOnVertxContext` and accept a `UniAsserter` parameter. The asserter subscribes to each `Uni` in order and reports assertion failures.

```java
import static org.junit.jupiter.api.Assertions.assertTrue;

import jakarta.inject.Inject;

import org.junit.jupiter.api.Test;

import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.vertx.RunOnVertxContext;
import io.quarkus.test.vertx.UniAsserter;

@QuarkusTest
class GiftServiceTest {

    @Inject
    GiftService gifts;

    @Test
    @RunOnVertxContext
    void createsAndListsGift(UniAsserter asserter) {
        String name = "lego";

        asserter.execute(() -> gifts.create(name));

        asserter.assertThat(
                () -> gifts.list(),
                list -> assertTrue(list.stream().anyMatch(gift -> gift.name.equals(name))));
    }
}
```

`asserter.execute(...)` runs work in sequence. `asserter.assertThat(...)` supplies a `Uni` and a consumer for its result. `asserter.assertEquals(...)`, `assertNull(...)`, `assertTrue(...)`, `assertFailedWith(...)`, `putData(...)`, and `getData(...)` cover other assertions or values passed between steps.

Do not call `assertThat` on a `Uni` outside the asserter or block the Vert.x event loop. Let the asserter subscribe to the chain.

## Per-assertion transactions with `TransactionalUniAsserter`

Use `TransactionalUniAsserter` when each assertion should run in its own reactive transaction. This lets test methods call Panache entity operations directly without placing transaction annotations on test methods.

```java
import org.junit.jupiter.api.Test;

import io.quarkus.test.hibernate.reactive.panache.TransactionalUniAsserter;
import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.vertx.RunOnVertxContext;

@QuarkusTest
class PersonTransactionalTest {

    @Test
    @RunOnVertxContext
    void persistsAndCounts(TransactionalUniAsserter asserter) {
        asserter.execute(() -> Person.deleteAll());
        asserter.execute(() -> new Person().persist());

        asserter.assertEquals(() -> Person.count(), 1L);

        asserter.execute(() -> Person.deleteAll());
    }
}
```

Each asserter operation runs in its own reactive transaction, so entity operations see data committed by earlier steps. Rows committed by other tests stay in the database, so the example deletes before it counts and cleans up after itself.

## Roll back with `@TestReactiveTransaction`

`@TestReactiveTransaction` runs the test method on a Vert.x context, wraps it in a reactive transaction, and rolls that back at the end. `@RunOnVertxContext` is not needed next to it.

```java
import org.junit.jupiter.api.Test;

import io.quarkus.test.TestReactiveTransaction;
import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.vertx.UniAsserter;

@QuarkusTest
class PersonRollbackTest {

    @Test
    @TestReactiveTransaction
    void changesAreRolledBack(UniAsserter asserter) {
        String name = "rolled-back";
        Person person = new Person();
        person.name = name;

        asserter.execute(() -> person.persist());

        asserter.assertEquals(() -> Person.count("name", name), 1L);
    }
}
```

`@WithTransaction` on a service method commits when it owns the transaction, so its changes persist by default. Inside a `@TestReactiveTransaction` test, service `@WithTransaction` calls reuse the test transaction and roll back with it. Use `@TestReactiveTransaction` or explicit cleanup when tests must not leak data.

## Wrap assertions with a custom interceptor

Extend `UniAsserterInterceptor` when you need per-assertion behavior other than the built-in transactional asserter, such as wrapping every assertion in `Panache.withTransaction(...)`.

```java
import java.util.function.Supplier;

import io.quarkus.hibernate.reactive.panache.Panache;
import io.quarkus.test.vertx.UniAsserter;
import io.quarkus.test.vertx.UniAsserterInterceptor;
import io.smallrye.mutiny.Uni;

UniAsserter transactional(UniAsserter asserter) {
    return new UniAsserterInterceptor(asserter) {
        @Override
        protected <T> Supplier<Uni<T>> transformUni(Supplier<Uni<T>> uniSupplier) {
            return () -> Panache.withTransaction(uniSupplier);
        }
    };
}
```

Assign the wrapped asserter before executing assertions in the test method.

## Test a reactive SQL client

For raw SQL tests, inject `Pool` and use the same `UniAsserter` steps. Create and clean tables explicitly unless a migration or schema initialization step runs first.

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import jakarta.inject.Inject;

import org.junit.jupiter.api.Test;

import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.vertx.RunOnVertxContext;
import io.quarkus.test.vertx.UniAsserter;
import io.vertx.mutiny.sqlclient.Pool;
import io.vertx.mutiny.sqlclient.Tuple;

@QuarkusTest
class FruitStoreTest {

    @Inject
    Pool pool;

    @Test
    @RunOnVertxContext
    void insertsFruit(UniAsserter asserter) {
        asserter.execute(() -> pool.query("DELETE FROM fruit").execute());
        asserter.execute(() -> pool.preparedQuery("INSERT INTO fruit (name) VALUES ($1)")
                .execute(Tuple.of("Apple")));
        asserter.assertThat(
                () -> pool.query("SELECT count(*) FROM fruit").execute()
                        .map(rows -> rows.iterator().next().getLong(0)),
                count -> assertEquals(1L, count));
    }
}
```

Use the database-specific placeholder syntax in test SQL. For multiple named clients, inject each pool with its `@ReactiveDataSource` qualifier.

## Reactive test rules

- A `@Test` method that returns `Uni` is not run at all. JUnit logs `must not return a value. It will not be executed` and reports nothing for it. Declare the test `void` and use an asserter.
- In a plain `@Test` method, `await().indefinitely()` works for the SQL client `Pool`. Panache calls and services with `@WithSession` or `@WithTransaction` fail there with `No current Vertx context found`, services with `@Transactional` with a `NullPointerException`.
- A test method that calls Panache entity methods without a service annotation or transactional asserter fails with `No current Mutiny.Session found`. Use a service with `@WithSession` or `@WithTransaction`, `TransactionalUniAsserter`, or `@TestReactiveTransaction`.
- `@RunOnVertxContext` puts the test on a Vert.x context, but it does not start a transaction or open a Hibernate Reactive session by itself.
- Tests share the application and database unless they use transactions or cleanup. Delete or roll back test data to keep test order independent.

## See Also

- [api.md](./api.md) - APIs used by the tests
- [patterns.md](./patterns.md) - Production code shapes to test
- [gotchas.md](./gotchas.md) - Reactive failure modes
- [../testing/README.md](../testing/README.md) - General `@QuarkusTest` setup and profiles
