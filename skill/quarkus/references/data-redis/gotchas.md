# Quarkus Redis Client Gotchas

Use this file when a Redis call returns an unexpected result, a write is missing, or the client fails at startup.

## Transactions

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `withTransaction` returns normally, `discarded()` is `true`, and nothing was written | `tx.discard()` ran, or a key passed to `withTransaction` changed before `EXEC` | Check the code path for `discard()`. For a watched key, read again and retry |
| An exception from the block is rethrown and no command was applied | The block threw before `EXEC`, so the whole transaction was dropped | Expected. Handle the exception, or move side effects that must survive out of the block |
| `hasErrors()` is `true` but other commands in the same transaction were applied | Redis applies each command independently inside `EXEC`. A failed command is reported as a `Throwable` in `get(i)` | Check `get(i)` for each command that matters. There is no rollback of the others |
| `Transactions in Redis cluster disabled` | `quarkus.redis.cluster-transactions` defaults to `disabled` | Set `single-node`, and give all keys of a transaction the same hash tag, such as `{user:1}:name` and `{user:1}:mail` |
| `Redirect inside a transaction: MOVED ...` or `CROSSSLOT Keys in request don't hash to the same slot` | The keys of the transaction are in different hash slots of the cluster | Give them the same hash tag. Redis then hashes only the text in `{}` |
| A command group in a transaction has no `TypeReference` overload | The transactional API accepts only `Class` types | Wrap the generic value in a record, or write it outside the transaction |

## Pub/sub

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Later messages are delayed or the event loop logs a blocking warning | The subscriber consumer runs on a Vert.x event loop thread, and the consumer blocked | Move slow work to a worker executor inside the consumer |
| A message published before the listener started is missing | The subscription was created after the publish | Subscribe at startup (`@Startup`) before the first publish |
| `subscribe` fails now and then with a `TimeoutException`, and the log shows `No handler waiting for message: [subscribe, ...]` | The confirmation from Redis arrived before the client was ready to read it. This happens mostly when several subscriptions start at once | Call `subscribe` again. The connection of the failed call is closed, so no message arrives twice |
| No more messages after Redis restarted or the network failed, and no error | The subscription ended with its connection. The client calls `onEnd` and does not subscribe again | Subscribe again when `onEnd` runs, see [patterns.md](./patterns.md#pattern-notify-subscribers-after-a-write) |
| Messages are missing after a gap | Redis does not store pub/sub messages | Use a stream (`redis.stream(...)`) or a message broker when every message counts |
| A pub/sub call inside a transaction does not compile | `TransactionalRedisDataSource` has no `pubsub()` method | Publish after the transaction returns |

## Startup and topology

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Dev mode or a test fails to start with `InactiveBeanException`, `Redis Client '<name>' was deactivated automatically` | The named client has only `%prod.` settings, so Dev Services do not know it, and it has no `hosts` | Add `quarkus.redis.<name>.devservices.enabled=true` without a profile prefix |
| Startup fails with `InactiveBeanException` for a client with `active=false` | A bean injects the inactive client directly | Inject `InjectableInstance<RedisDataSource>` with `@RedisClientName`, and check `getHandle().getBean().isActive()` before use |
| Application fails to start with `Connection refused` from a Redis call | A `@Startup` bean calls Redis in its constructor (for example `subscribe`), and Redis is down | Remove `@Startup`, or move the call to a method that runs on first use |
| Readiness reports `DOWN` after the default client becomes unreachable | The Redis readiness check is on by default when SmallRye Health is present | Restore connectivity, or set `quarkus.redis.health.enabled=false` if Redis is optional |
| Readiness is `UP` while a named client is unreachable | The check covers every client, and each client sets the overall status in turn, so the last one checked decides | Set `quarkus.redis.health.enabled=false` and check the named client in your own health check |
| Some keys work, others fail with `MOVED 15495 <host>:<port>` | The server is a cluster, and the client uses the default `standalone` mode | Set `quarkus.redis.client-type=cluster` |
| With Sentinel, commands fail with `ERR unknown command 'set'` | `quarkus.redis.role=sentinel` sends them to the sentinel | Keep the default `master`, and list the sentinel URLs in `hosts` |
| `Cannot connect to any of the provided endpoints` with `No such master with that name` | `quarkus.redis.master-name` differs from the name in the sentinel configuration | Set the name that the sentinels monitor. The default is `mymaster` |
| `READONLY You can't write against a read only replica` | `hosts` names a replica in `standalone` mode, or `role=replica` is set | Use the URL of the master, or set `client-type=replication` or `sentinel`, which find it |
| Replica reads return an older value than the last write | Replica reads are asynchronous (`replicas=share` or `always`) | Read from the master when the value must be current |

## Preload and data

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Existing keys in dev or test disappear at startup | `flush-before-load` defaults to `true`, and the load script runs in dev and test | Set `quarkus.redis.flush-before-load=false`, or keep the load script in a separate test profile |
| Existing keys in production disappear at startup after a load script is set | `flush-before-load` defaults to `true`, so every start runs `FLUSHALL` | Set `%prod.quarkus.redis.flush-before-load=false` with the load script |
| Seed data is missing in production | `load-script` defaults to `no-file` outside dev and test | Set `%prod.quarkus.redis.load-script` to the file and `%prod.quarkus.redis.flush-before-load=false`, or the start erases the server first |
| Seed data is still missing with `load-script` set, and nothing is logged | With `flush-before-load=false`, the script is skipped when Redis holds any key | Set `%prod.quarkus.redis.load-only-if-empty=false`, and use commands that can run at every start, such as `SETNX` (see [configuration.md](./configuration.md#preload-scripts)) |
| A generic collection value does not deserialize into the element type you expect | `value(Class)` and `hash(Class)` cannot express type parameters | Use the `TypeReference` overload |
| A class stored with a custom codec comes back as JSON | No `Codec` bean matches the type, or `canHandle` compares a different class | Make the codec `@ApplicationScoped`, and make `canHandle` match the exact class |

## Timeouts and TLS

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `ConnectionPoolTooBusyException: Connection pool reached max wait queue size of 24` under load | More than 30 commands run at once: 6 on connections and 24 waiting | Raise `quarkus.redis.max-pool-waiting` and `quarkus.redis.max-pool-size` |
| A blocking call fails with `TimeoutException` after 10 seconds | `quarkus.redis.timeout` defaults to `10S`, and the server accepted the connection but did not reply in time | Lower the timeout so that callers fail fast, and raise it only for the client that needs it |
| A blocking call fails at once with `CompletionException` caused by `Connection refused` | The host is not reachable. The connect error is reported without waiting for the timeout | Fix the host, port, or network path |
| A blocking call fails with `IllegalStateException: The current thread cannot be blocked` | `RedisDataSource` is called on a Vert.x event-loop thread | Call it from a worker thread (`@Blocking` on the endpoint), or use `ReactiveRedisDataSource` |
| TLS connects to a server whose certificate does not match the host name | `quarkus.redis.tls.hostname-verification-algorithm` defaults to `NONE` | Set it to `HTTPS` |
| `Missing hostname verification algorithm` with `tls-configuration-name` | The named TLS configuration does not set one | Set `quarkus.tls.<name>.hostname-verification-algorithm=HTTPS` |
| `CONNECTION_CLOSED` or `Connection reset`, and the log has `Disabling TLS` | `tls-configuration-name` is set, but the URL starts with `redis://` | Use `rediss://` |
| `PKIX path building failed` | The certificate comes from a private authority | Add its CA with `quarkus.tls.<name>.trust-store.pem.certs` |

## See Also

- [api.md](./api.md) - Transaction, pub/sub, and codec signatures
- [configuration.md](./configuration.md) - Topology, timeout, TLS, and preload properties
- [../concurrency/README.md](../concurrency/README.md) - Event loop and worker threads
- [../caching/gotchas.md](../caching/gotchas.md) - Redis as a cache backend
