# Quarkus Redis Client Patterns

Use this file for task-shaped Redis workflows. Single calls and their signatures are in [api.md](./api.md).

## Pattern: Count events with a null-safe read

When to use:

- A counter must read as zero before its first increment.

Example:

```java
import jakarta.enterprise.context.ApplicationScoped;

import io.quarkus.redis.datasource.RedisDataSource;
import io.quarkus.redis.datasource.value.ValueCommands;

@ApplicationScoped
public class PageViews {

    private final ValueCommands<String, Long> counters;

    public PageViews(RedisDataSource redis) {
        this.counters = redis.value(Long.class);
    }

    public void record(String page) {
        counters.incr("views:" + page);
    }

    public long total(String page) {
        Long value = counters.get("views:" + page);
        return value == null ? 0L : value;
    }
}
```

`get` returns `null` for a key that does not exist. `incr` creates the key with the value `1`.

## Pattern: Read through with an expiry

When to use:

- The same computed value is requested often and may be stale after a fixed time.
- Annotations are not an option, for example when the loader needs a per-call argument that is not a key. For annotation-based caching see [../caching/README.md](../caching/README.md).

Example:

```java
import java.util.function.Function;

import jakarta.enterprise.context.ApplicationScoped;

import io.quarkus.redis.datasource.RedisDataSource;
import io.quarkus.redis.datasource.value.ValueCommands;

@ApplicationScoped
public class QuoteCache {

    private final ValueCommands<String, Quote> quotes;

    public QuoteCache(RedisDataSource redis) {
        this.quotes = redis.value(Quote.class);
    }

    public Quote get(String symbol, Function<String, Quote> loader) {
        String key = "quote:" + symbol;
        Quote cached = quotes.get(key);
        if (cached != null) {
            return cached;
        }
        Quote fresh = loader.apply(symbol);
        quotes.setex(key, 30, fresh);
        return fresh;
    }
}
```

`setex` takes the time to live in seconds. The `Quote` class is stored as JSON.

## Pattern: Update a field only when it exists, retrying on conflict

When to use:

- A write depends on a read, and another client may change the watched key in between.

Example:

```java
import jakarta.enterprise.context.ApplicationScoped;

import io.quarkus.redis.datasource.RedisDataSource;
import io.quarkus.redis.datasource.transactions.OptimisticLockingTransactionResult;

@ApplicationScoped
public class ProfileNames {

    private final RedisDataSource redis;

    public ProfileNames(RedisDataSource redis) {
        this.redis = redis;
    }

    public boolean rename(String key, String newName, int attempts) {
        for (int i = 0; i < attempts; i++) {
            OptimisticLockingTransactionResult<Boolean> result = redis.withTransaction(
                    ds -> ds.hash(String.class).hexists(key, "name"),
                    (exists, tx) -> {
                        if (exists) {
                            tx.hash(String.class).hset(key, "name", newName);
                        } else {
                            tx.discard();
                        }
                    },
                    key);
            if (!result.getPreTransactionResult()) {
                return false;
            }
            if (!result.discarded()) {
                return true;
            }
        }
        throw new IllegalStateException("Too many conflicting updates of " + key);
    }
}
```

- `false` means that the field does not exist.
- A `discarded()` result after the field was found means another client changed `key` before `EXEC`. The loop runs the read again.
- After the last attempt, the method throws an exception, so the caller can tell a conflict from a missing field.

## Pattern: Process an event only once

When to use:

- A webhook or a message can arrive more than once, and several application instances receive it.

Example:

```java
import java.time.Duration;

import jakarta.enterprise.context.ApplicationScoped;

import io.quarkus.redis.datasource.RedisDataSource;
import io.quarkus.redis.datasource.value.SetArgs;
import io.quarkus.redis.datasource.value.ValueCommands;

@ApplicationScoped
public class ProcessedEvents {

    private final ValueCommands<String, String> values;
    private final RedisDataSource redis;

    public ProcessedEvents(RedisDataSource redis) {
        this.redis = redis;
        this.values = redis.value(String.class);
    }

    public boolean claim(String eventId) {
        return values.setAndChanged("event:" + eventId, "claimed",
                new SetArgs().nx().ex(Duration.ofDays(1)));
    }

    public void release(String eventId) {
        redis.key().del("event:" + eventId);
    }
}
```

- `nx()` writes only when the key does not exist, so exactly one caller gets `true`. Check and write are one command.
- Process the event when `claim` returns `true`, and call `release` when the processing fails, so that a later delivery can try again.
- If the instance stops between both steps, the event stays claimed until the key expires. When that is not acceptable, store the event ID in the database, in the same transaction as the result.
- Do not check with `exists` and write with `set` afterwards. Two instances can both see a missing key.

## Pattern: Notify subscribers after a write

When to use:

- Several beans in one application must react to a change written to Redis.

Example:

```java
import jakarta.annotation.PreDestroy;
import jakarta.enterprise.context.ApplicationScoped;

import io.quarkus.logging.Log;
import io.quarkus.redis.datasource.RedisDataSource;
import io.quarkus.redis.datasource.pubsub.PubSubCommands;
import io.quarkus.redis.datasource.value.ValueCommands;
import io.quarkus.scheduler.Scheduled;

@ApplicationScoped
public class PriceBoard {

    private final ValueCommands<String, String> prices;
    private final PubSubCommands<String> pubsub;

    public PriceBoard(RedisDataSource redis) {
        this.prices = redis.value(String.class);
        this.pubsub = redis.pubsub(String.class);
    }

    public void update(String symbol, String price) {
        prices.set("price:" + symbol, price);
        pubsub.publish("price-updates", symbol + "=" + price);
    }
}

@ApplicationScoped
public class PriceListener {

    private final PubSubCommands<String> pubsub;
    private volatile PubSubCommands.RedisSubscriber subscriber;

    public PriceListener(RedisDataSource redis) {
        this.pubsub = redis.pubsub(String.class);
    }

    @Scheduled(every = "5s", concurrentExecution = Scheduled.ConcurrentExecution.SKIP)
    void ensureSubscribed() {
        if (subscriber == null) {
            subscriber = pubsub.subscribe("price-updates", this::handle,
                    () -> subscriber = null,
                    failure -> Log.warn("Price subscription failed", failure));
        }
    }

    private void handle(String message) {
        Log.infof("Price update: %s", message);
    }

    @PreDestroy
    void stop() {
        if (subscriber != null) {
            subscriber.unsubscribe();
        }
    }
}
```

- The scheduled method needs `quarkus-scheduler`. It subscribes at startup. After a lost connection, `onEnd` clears the field, and the next run subscribes again.
- The application also starts when Redis is down. The failed attempt is logged and repeated.
- Messages sent while no subscription exists are lost.
- `handle` runs on a Vert.x event loop thread. Hand slow work to another executor.

## Pattern: Isolate tests from each other

When to use:

- Tests share one Redis instance from Dev Services and must not see each other's keys.

Example:

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import jakarta.inject.Inject;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import io.quarkus.redis.datasource.RedisDataSource;
import io.quarkus.test.junit.QuarkusTest;

@QuarkusTest
class PageViewsTest {

    @Inject
    RedisDataSource redis;

    @Inject
    PageViews views;

    @BeforeEach
    void clean() {
        redis.flushall();
    }

    @Test
    void countsPerPage() {
        views.record("home");
        views.record("home");

        assertEquals(2L, views.total("home"));
    }
}
```

`flushall` removes every key on the server. Use it only against a Dev Services or test instance.

## See Also

- [api.md](./api.md) - Signatures for the calls used above
- [gotchas.md](./gotchas.md) - Why a transaction can be discarded and where subscriber code runs
- [../caching/patterns.md](../caching/patterns.md) - Annotation-based caching recipes
- [../dev-services/README.md](../dev-services/README.md) - Dev Services used by the test pattern
