# Quarkus Redis Client API Reference

Use this file for injecting Redis data sources, calling command groups, codecs, transactions, pub/sub, and raw commands.

## Dependency

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-redis-client</artifactId>
</dependency>
```

## Inject the data sources

```java
import jakarta.inject.Inject;

import io.quarkus.redis.datasource.RedisDataSource;
import io.quarkus.redis.datasource.ReactiveRedisDataSource;

@Inject RedisDataSource redis;             // blocking
@Inject ReactiveRedisDataSource reactive;  // Mutiny
```

A named client uses the `@RedisClientName` qualifier, which is in `io.quarkus.redis.client`:

```java
import io.quarkus.redis.client.RedisClientName;

@Inject @RedisClientName("sessions") RedisDataSource sessions;
```

The low-level Vert.x client is `io.vertx.mutiny.redis.client.RedisAPI`. Inject it like a data source, with or without `@RedisClientName`. Use it only for commands the data sources do not expose:

```java
import io.vertx.mutiny.redis.client.RedisAPI;
import io.vertx.mutiny.redis.client.Response;

@Inject RedisAPI api;
Response response = api.get("user:1").await().indefinitely();
```

## Command groups

Each group is a method on the data source. The blocking and reactive interfaces have the same names.

| Group | Method | Interface (blocking) |
|-------|--------|----------------------|
| String values | `value(Class)` | `ValueCommands<K, V>` |
| Hash | `hash(Class)` | `HashCommands<K, F, V>` |
| Keys | `key()` | `KeyCommands<K>` |
| List | `list(Class)` | `ListCommands<K, V>` |
| Set | `set(Class)` | `SetCommands<K, V>` |
| Sorted set | `sortedSet(Class)` | `SortedSetCommands<K, V>` |
| Stream | `stream(Class)` | `StreamCommands<K, F, V>` |
| Pub/sub | `pubsub(Class)` | `PubSubCommands<V>` |
| JSON (needs RedisJSON) | `json()` | `JsonCommands<K>` |
| Search (needs Redis Stack) | `search(Class)` | `SearchCommands<K>` |

The one-argument methods use `String` keys. Use the two-argument form for other key types, for example `value(UUID.class, Long.class)`.

```java
import io.quarkus.redis.datasource.hash.HashCommands;
import io.quarkus.redis.datasource.value.ValueCommands;

ValueCommands<String, Long> counters = redis.value(Long.class);
HashCommands<String, String, String> profile = redis.hash(String.class);

counters.incrby("visits", 5);
profile.hset("user:1", "name", "Ada");
String name = profile.hget("user:1", "name");
```

Reactive variants return `Uni` or `Multi`. The command runs only when something subscribes, for example because an endpoint returns the `Uni`:

```java
import io.smallrye.mutiny.Uni;

Uni<Integer> removed = reactive.key().del("session:1", "session:2");
```

## Codecs

Built-in codecs handle `String`, `Integer`, `Double`, and `byte[]`. Other types are serialized to JSON with Jackson:

```java
ValueCommands<String, Address> addresses = redis.value(Address.class);
addresses.set("home", new Address("Main", 7));
// stored as {"street":"Main","number":7}
```

Use `TypeReference` for generic types:

```java
import com.fasterxml.jackson.core.type.TypeReference;
import java.util.List;

HashCommands<String, String, List<Address>> lists =
        redis.hash(new TypeReference<List<Address>>() {
        });
```

A custom format is a CDI bean that implements `io.quarkus.redis.datasource.codecs.Codec`. `canHandle` receives the target `Type`, and the bean is found when the Redis client starts:

```java
import java.lang.reflect.Type;
import java.nio.charset.StandardCharsets;

import jakarta.enterprise.context.ApplicationScoped;

import io.quarkus.redis.datasource.codecs.Codec;

@ApplicationScoped
public class PersonCodec implements Codec {

    @Override
    public boolean canHandle(Type clazz) {
        return clazz.equals(Person.class);
    }

    @Override
    public byte[] encode(Object item) {
        Person p = (Person) item;
        return (p.firstName + ";" + p.lastName.toUpperCase()).getBytes(StandardCharsets.UTF_8);
    }

    @Override
    public Object decode(byte[] item) {
        String[] parts = new String(item, StandardCharsets.UTF_8).split(";");
        return new Person(parts[0], parts[1]);
    }
}
```

The transactional command groups accept only `Class` types, not `TypeReference`.

## Transactions

`withTransaction` runs a block inside `MULTI`/`EXEC`. Commands in the block return `void` (`Uni<Void>` in the reactive API). Their results are available only from the returned `TransactionResult` after the block completes.

```java
import io.quarkus.redis.datasource.hash.TransactionalHashCommands;
import io.quarkus.redis.datasource.transactions.TransactionResult;

TransactionResult result = redis.withTransaction(tx -> {
    TransactionalHashCommands<String, String, String> hash = tx.hash(String.class);
    hash.hset("user:1", "name", "Ada");
    hash.hset("user:1", "role", "admin");
});
```

| Outcome | Result |
|---------|--------|
| Block returns normally | Commands execute. Individual commands may still fail: check `hasErrors()` and `get(i)`, which holds a `Throwable` for a failed command. |
| Block throws | Nothing executes. The exception is rethrown. |
| `tx.discard()` called | `discarded()` returns `true`. Nothing executes. |
| A watched key changed before `EXEC` | `discarded()` returns `true`. Nothing executes. |

The reactive variant takes a function that returns `Uni<Void>`:

```java
import io.quarkus.redis.datasource.hash.ReactiveTransactionalHashCommands;

Uni<TransactionResult> result = reactive.withTransaction(tx -> {
    ReactiveTransactionalHashCommands<String, String, String> hash = tx.hash(String.class);
    return hash.hset("user:1", "name", "Ada")
            .chain(() -> hash.hset("user:1", "role", "admin"));
});
```

Passing key names after the block makes the transaction conditional: it is discarded if one of those keys changes before `EXEC`.

```java
TransactionResult result = redis.withTransaction(tx -> {
    tx.hash(String.class).hset("user:1", "role", "admin");
}, "user:1");
```

Transactions cannot contain pub/sub commands: `TransactionalRedisDataSource` has no `pubsub()` method.

## Optimistic locking

For a write that depends on a read, use the overload that runs a pre-transaction block on the same connection first. Its result is passed to the transactional block with the watched keys:

```java
import io.quarkus.redis.datasource.transactions.OptimisticLockingTransactionResult;

OptimisticLockingTransactionResult<Boolean> result = redis.withTransaction(
        ds -> ds.hash(String.class).hexists("user:1", "name"),
        (exists, tx) -> {
            if (exists) {
                tx.hash(String.class).hset("user:1", "name", "Grace");
            } else {
                tx.discard();
            }
        },
        "user:1");
```

`getPreTransactionResult()` returns the value produced by the pre-transaction block. See [patterns.md](./patterns.md) for a retry loop built on this call.

## Pub/sub

```java
import io.quarkus.redis.datasource.pubsub.PubSubCommands;

PubSubCommands<String> pubsub = redis.pubsub(String.class);

PubSubCommands.RedisSubscriber subscriber =
        pubsub.subscribe("prices", message -> Log.infof("New price: %s", message)); // io.quarkus.logging.Log

pubsub.publish("prices", "12");
subscriber.unsubscribe();
```

- `subscribe` blocks until the subscription is active, and fails with a `TimeoutException` after `quarkus.redis.timeout` (10 seconds by default). `unsubscribe()` with no arguments drops every channel of that subscriber.
- The overload `subscribe(channel, onMessage, onEnd, onException)` reports the end of the subscription. `onEnd` runs when the connection is lost and after `unsubscribe()`. The client does not subscribe again by itself, see [patterns.md](./patterns.md#pattern-notify-subscribers-after-a-write).
- Pattern variants are `subscribeToPattern` and `subscribeToPatterns`.
- The reactive `ReactivePubSubCommands` returns `Uni<ReactiveRedisSubscriber>` from `subscribe`, and `Multi<V>` from `subscribe(String...)`.

## Raw commands

```java
import io.vertx.mutiny.redis.client.Response;

Response response = redis.execute("GET", "visits");
```

`execute` takes the command name followed by string arguments. The reactive variant returns `Uni<Response>`.

## See Also

- [configuration.md](./configuration.md) - Hosts, topology, timeouts, and pool sizes
- [patterns.md](./patterns.md) - Counters, conditional writes, notifications, and test isolation
- [gotchas.md](./gotchas.md) - Transaction results and pub/sub threading
- [../caching/api.md](../caching/api.md) - `@CacheResult` and the Redis cache backend
