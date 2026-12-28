# Quarkus Web GraphQL API Reference

Use this file for GraphQL server annotations, client interfaces, and runtime helpers.

## Dependencies

Server:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-smallrye-graphql</artifactId>
</dependency>
```

Typesafe and dynamic client:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-smallrye-graphql-client</artifactId>
</dependency>
```

Role checks need `quarkus-security`. Test `@TestSecurity` needs `quarkus-test-security` with test scope.

## Queries and mutations

```java
import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;

import org.eclipse.microprofile.graphql.GraphQLApi;
import org.eclipse.microprofile.graphql.Mutation;
import org.eclipse.microprofile.graphql.Name;
import org.eclipse.microprofile.graphql.Query;

@GraphQLApi
public class FilmApi {

    private final List<Film> films = new CopyOnWriteArrayList<>();
    private final List<Hero> heroes = new CopyOnWriteArrayList<>();

    @Query
    public Film film(@Name("filmId") int id) {
        return films.get(id);
    }

    @Mutation
    public Hero createHero(NewHero hero) {
        Hero created = new Hero(hero.name);
        heroes.add(created);
        return created;
    }
}
```

- `@Query` and `@Mutation` use the method name as the operation name unless a value is given: `@Query("allFilms")`.
- `@Name` on a parameter sets the GraphQL argument name. Without it the Java parameter name is used.
- `@Description` on a method adds the schema description.
- `@DefaultValue` on a parameter sets the argument default in the schema.
- A class used as a parameter becomes an input type with the suffix `Input`: `NewHero` becomes `input NewHeroInput`, and a class that is already called `HeroInput` becomes `HeroInputInput`. Choose the name with `@Input("HeroInput")`.
- Output types use the class name. Rename with `@Type("Name")`.
- `@Input` and `@Type` are in `org.eclipse.microprofile.graphql`, like the other annotations.

## Subscriptions

A subscription is a method that returns a `Multi`. Inject this bean into `FilmApi`, and call `publish(created)` in `createHero`:

```java
import org.eclipse.microprofile.graphql.GraphQLApi;

import io.smallrye.graphql.api.Subscription;
import io.smallrye.mutiny.Multi;
import io.smallrye.mutiny.operators.multi.processors.BroadcastProcessor;
import io.smallrye.mutiny.operators.multi.processors.SerializedProcessor;

@GraphQLApi
public class HeroEvents {

    private final BroadcastProcessor<Hero> created = BroadcastProcessor.create();
    private final SerializedProcessor<Hero, Hero> publisher = created.serialized();

    @Subscription
    public Multi<Hero> heroCreated() {
        return created.onOverflow().buffer(256);
    }

    void publish(Hero hero) {
        publisher.onNext(hero);
    }
}
```

Mutations run in parallel, so publish through `serialized()` and keep the buffer. Without them, subscribers miss events or get one twice, and a subscription can end with an error (see [../concurrency/patterns.md](../concurrency/patterns.md#pattern-send-live-events-to-many-subscribers)).

Clients connect to `/graphql` over WebSocket with the `graphql-transport-ws` subprotocol. No other extension is needed.

## Field resolvers (`@Source`)

A method with a `@Source` parameter adds a field to the type of that parameter. It is not annotated itself.

```java
import org.eclipse.microprofile.graphql.Source;

public List<Hero> heroes(@Source Film film) {
    return heroRepository.findByFilm(film.episodeID);
}
```

It runs once for each `Film` returned by the parent operation. Query `film { heroes { name } }` calls it once. Query `allFilms { heroes { name } }` calls it once per film.

Batch form: take a `List` of parents and return one list per parent, in the same order.

```java
public List<List<Film>> films(@Source List<Studio> studios) {
    return studios.stream().map(studio -> filmsOf(studio)).toList();
}
```

With three studios in the result, the batch method runs once and receives all three.

For a field with a single value, return one value per parent. A `Uni` lets the method start all remote calls at the same time:

```java
import io.smallrye.mutiny.Uni;

public Uni<List<Integer>> stock(@Source List<Product> products) {
    return stockGateway.stockOf(products.stream().map(product -> product.sku).toList());
}
```

- The result needs exactly one entry per parent. Use `null` for a missing value. With a different size, the field fails for every parent.
- One batch method is enough. It also serves queries that return a single parent.

## Errors

| Exception | Message the client gets by default |
|-----------|------------------------------------|
| Checked exception (`IOException`, `org.eclipse.microprofile.graphql.GraphQLException`) | Its message, unless listed in `hide-checked-exception-message` |
| Runtime exception, including the denial of a `@RolesAllowed` check | `System error`, or the `default-error-message` value |
| Runtime exception listed in `show-runtime-exception-message` | Its message |

Map a business error to a code with `@ErrorCode`:

```java
import io.smallrye.graphql.api.ErrorCode;

@ErrorCode("FILM_NOT_FOUND")
public class MissingFilm extends RuntimeException {
    public MissingFilm(String message) {
        super(message);
    }
}
```

The code appears as `extensions.code` only when `error-extension-fields` contains `code`. See [configuration.md](./configuration.md).

## Validation

With `quarkus-hibernate-validator`, constraints on the parameters of an operation are checked before the method runs:

```java
import jakarta.validation.Valid;
import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;

public class NewHero {
    @NotBlank
    public String name;

    @Email
    public String email;
}
```

In the `@GraphQLApi` class:

```java
@Mutation
public Hero createHero(@Valid NewHero hero) {
    return heroService.create(hero);
}
```

- The client gets HTTP 200 with an error such as `validation failed: createHero.hero.name must not be blank`. No further configuration is needed.
- `extensions.violations` holds `message`, `propertyPath`, and `invalidValue` for each violation. `invalidValue` is the rejected input, so check passwords and other secrets inside the method instead.
- `@NotNull`, `@NotEmpty`, and `@NotBlank` also make the field or argument mandatory in the schema (`name: String!`).

## Context

Declare a parameter of type `io.smallrye.graphql.api.Context` on a resolver to read the current operation. It does not appear in the schema:

```java
import io.smallrye.graphql.api.Context;

@Query
public String fieldName(Context context) {
    return context.getFieldName();
}
```

Other methods: `getArguments()`, `getSelectedFields()`, `getPath()`, `getOperationType()`. Use `context.unwrap(DataFetchingEnvironment.class)` for the graphql-java environment (`graphql.schema.DataFetchingEnvironment`).

## Transactions

When a JTA transaction manager is present (Hibernate ORM or `quarkus-narayana-jta`), blocking operations run as if annotated with `@Transactional`. A mutation commits its writes when it returns and rolls them back when it throws a runtime exception.

Reactive return types (`Uni`, `Multi`, `CompletionStage`) and `@NonBlocking` methods are not wrapped. A blocking database call in a `Uni` runs on the event loop and fails. An explicit `@Transactional` on the method wins. Opt out with `@Transactional(Transactional.TxType.NOT_SUPPORTED)` (`jakarta.transaction.Transactional`).

## Execution threads

| Method declaration | Thread |
|--------------------|--------|
| Plain method | Worker thread (`executor-thread-N`) |
| `@NonBlocking` or return type `Uni` | Event loop (`vert.x-eventloop-thread-N`) |
| `@RunOnVirtualThread` | Virtual thread |

`io.smallrye.common.annotation.NonBlocking` and `io.smallrye.common.annotation.RunOnVirtualThread` are the annotations. Do not block inside an event loop method.

## Authorization

```java
import jakarta.annotation.security.RolesAllowed;

@Query
@RolesAllowed("admin")
public String secret() {
    return "s3cret";
}
```

Access denied returns HTTP 200 with an `errors` entry and the generic message `System error` (see Errors). `@Authenticated` (`io.quarkus.security.Authenticated`) gives the same result for an anonymous caller.

## Schema and UI endpoints

| Path | Content |
|------|---------|
| `/graphql` | Query endpoint (POST) |
| `/graphql/schema.graphql` | Generated schema |
| `/q/graphql-ui` | GraphiQL, enabled in dev and test |

## Typesafe client

```java
import java.util.List;

import io.smallrye.graphql.client.typesafe.api.GraphQLClientApi;
import org.eclipse.microprofile.graphql.Mutation;

@GraphQLClientApi(configKey = "galaxy")
public interface GalaxyClient {

    Film film(int filmId);

    List<Film> allFilms();

    @Mutation
    Hero createHero(NewHero hero);

    String secret();
}
```

- Inject with `@Inject GalaxyClient galaxy;`.
- Method name is the operation name. Parameter names become argument names, so compile with `-parameters`.
- Mutations need `@Mutation` on the client method. Without it the request is sent as a query and fails with `FieldUndefined`.
- A plain return type throws `GraphQLClientException` on errors.

```java
import io.smallrye.graphql.client.GraphQLClientException;

try {
    galaxy.film(1);
} catch (GraphQLClientException e) {
    String message = e.getErrors().get(0).getMessage();
}
```

## Dynamic client

```java
import java.util.List;

import io.smallrye.graphql.client.GraphQLClient;
import io.smallrye.graphql.client.GraphQLError;
import io.smallrye.graphql.client.Response;
import io.smallrye.graphql.client.dynamic.api.DynamicGraphQLClient;
import jakarta.inject.Inject;
import jakarta.json.JsonObject;

@Inject
@GraphQLClient("galaxy")
DynamicGraphQLClient dynamic;

Response response = dynamic.executeSync("{ film(filmId: 2) { title heroes { name } } }");
JsonObject data = response.getData();
List<GraphQLError> errors = response.getErrors();
```

- `executeSync(String)` blocks. `executeAsync(String)` returns `Uni<Response>`.
- `getErrors()` returns `io.smallrye.graphql.client.GraphQLError` entries, with `getMessage()` and `getCode()`.
- The DSL (`Document`, `Operation`, `Field`) builds the query without strings. Import the static factories from `io.smallrye.graphql.client.core.Document.document`, `Field.field`, and `Operation.operation`.

Client URL and headers are set in configuration. See [configuration.md](./configuration.md).

## See Also

- [configuration.md](./configuration.md) - Endpoint, error visibility, and client keys
- [patterns.md](./patterns.md) - Complete resolver and client recipes
- [gotchas.md](./gotchas.md) - Symptoms and causes
- [../web-rest/README.md](../web-rest/README.md) - REST endpoints and exception mapping
- [../validation/README.md](../validation/README.md) - Constraints, custom validators, and messages
- [../concurrency/README.md](../concurrency/README.md) - Combining several `Uni` calls and sending live events
