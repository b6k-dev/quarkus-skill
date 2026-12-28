# Quarkus Redis Client Configuration Reference

Use this file for connection, topology, TLS, pool, timeout, and preload properties of the Redis client. Property names apply to the default client. For a named client, insert the name after `quarkus.redis.`, for example `quarkus.redis.sessions.hosts`.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.redis.hosts` | - | Connection URLs in the form `redis://[:password@]host[:port][/db]`. List several for sentinel and cluster |
| `quarkus.redis.password` | - | Password kept out of the URL. Environment variable `QUARKUS_REDIS_PASSWORD` |
| `quarkus.redis.client-type` | `standalone` | Topology: `standalone`, `sentinel`, `cluster`, or `replication` |
| `quarkus.redis.replicas` | `never` | Send read commands to replicas in cluster or replication mode: `never`, `share`, or `always` |
| `quarkus.redis.timeout` | `10S` | Upper bound for a blocking data source call or a blocking command |
| `quarkus.redis.max-pool-size` | `6` | More concurrent commands from one client |
| `quarkus.redis.max-pool-waiting` | `24` | Commands allowed to wait for a connection. Further commands fail at once with `ConnectionPoolTooBusyException` |
| `quarkus.redis.tls-configuration-name` | - | Take certificates and host name verification from the TLS registry (`quarkus.tls.<name>.*`). Needs a `rediss://` URL |
| `quarkus.redis.tls.hostname-verification-algorithm` | `NONE` | Verify the server name when no `tls-configuration-name` is set. Set `HTTPS` |
| `quarkus.redis.active` | `true` | Set `false` to deactivate a client at runtime. A client without `hosts` is inactive too |
| `quarkus.redis.cluster-transactions` | `disabled` | Allow `MULTI`/`EXEC` in cluster mode: `single-node`. All keys of a transaction must share one hash slot |
| `quarkus.redis.master-name` | `mymaster` | Sentinel master set name |
| `quarkus.redis.load-script` | `import.redis` in dev and test, `no-file` otherwise | Files with commands to run at startup (build time) |
| `quarkus.redis.flush-before-load` | `true` | Run `FLUSHALL` on every start before loading scripts. Set `false` where data must survive (build time) |
| `quarkus.redis.load-only-if-empty` | `true` | Skip the script when a key exists. Read only when `flush-before-load` is `false` (build time) |
| `quarkus.redis.health.enabled` | `true` | Publish the Redis readiness check when SmallRye Health is present (build time) |
| `quarkus.redis.devservices.enabled` | `true` | Start a Redis container in dev and test when no hosts are set (build time) |
| `quarkus.redis.devservices.image-name` | `docker.io/library/redis:7` | Image for Dev Services, for example `redis/redis-stack` for the JSON and search modules (build time) |

## Production hosts

```properties
%prod.quarkus.redis.hosts=redis://redis.internal:6379/0
```

A `hosts` value without a profile prefix also applies in dev and test, and that switches off Dev Services for Redis there. Always write connection settings with `%prod.`, or in a profile of your own.

## Password

```properties
%prod.quarkus.redis.password=${REDIS_PASSWORD}
```

The password can also come from the URL. Keep it in an environment variable or a secret.

## Sentinel

```properties
%prod.quarkus.redis.client-type=sentinel
%prod.quarkus.redis.hosts=redis://sentinel-1:26379,redis://sentinel-2:26379,redis://sentinel-3:26379
%prod.quarkus.redis.master-name=orders
```

The URLs point to the sentinels. The client asks a sentinel for the current master. `role=master` is the default, and `sentinel` as a role makes commands run against the sentinel itself.

## Cluster

```properties
%prod.quarkus.redis.client-type=cluster
%prod.quarkus.redis.hosts=redis://node-1:7000,redis://node-2:7001
%prod.quarkus.redis.replicas=share
```

Two or three nodes are enough. The client loads the full topology from them. Replica reads are asynchronous, so a read after a write can return the older value.

## Named clients

```properties
quarkus.redis.sessions.devservices.enabled=true
%prod.quarkus.redis.sessions.hosts=redis://sessions.internal:6379

quarkus.redis.reports.devservices.enabled=true
quarkus.redis.reports.timeout=30s
%prod.quarkus.redis.reports.hosts=redis://reports.internal:6379
```

Each name gets its own pool and timeout. The `devservices.enabled` line is required here: Dev Services start only for named clients that have a build-time property without a profile prefix. With `%prod.` lines alone, the client is inactive in dev and test mode, and the start fails when a bean injects it.

## TLS

```properties
%prod.quarkus.redis.hosts=rediss://redis.internal:6380
%prod.quarkus.redis.tls-configuration-name=redis
%prod.quarkus.tls.redis.trust-store.pem.certs=/etc/certs/redis-ca.pem
%prod.quarkus.tls.redis.hostname-verification-algorithm=HTTPS
```

- The `rediss://` scheme turns TLS on. With `redis://`, the named TLS configuration is ignored, and the connection is not encrypted.
- `hostname-verification-algorithm` is required in the named TLS configuration. Without it, every command fails with `Missing hostname verification algorithm`.
- For a server certificate from a public authority, use only the `rediss://` URL and `quarkus.redis.tls.hostname-verification-algorithm=HTTPS`. The default `NONE` accepts a certificate for any host name.

## Pool and timeout

```properties
quarkus.redis.max-pool-size=20
quarkus.redis.max-pool-waiting=500
quarkus.redis.timeout=2s
```

A blocking application runs up to 200 requests at the same time on worker threads, and more on virtual threads. With the defaults, 30 parallel commands are the limit. Set `max-pool-waiting` above the highest number of parallel commands. Blocking commands such as `blpop` hold their connection while they wait.

## Preload scripts

```properties
%prod.quarkus.redis.load-script=seed/reference-data.redis
%prod.quarkus.redis.flush-before-load=false
%prod.quarkus.redis.load-only-if-empty=false
```

Load scripts run at startup. Each line is one Redis command. A `MULTI` ... `EXEC` block in the file applies as one transaction.

- `flush-before-load` defaults to `true`: every start runs `FLUSHALL` (all databases) before the script. Set it to `false` wherever the data must survive a restart.
- `load-only-if-empty` defaults to `true`: with `flush-before-load=false`, the script is skipped without a message when Redis holds any key. The check runs `KEYS *`, which blocks a large Redis.
- With both set to `false`, as above, the script runs at every start of every instance. Use `SET` for values that the file owns, and `SETNX` to keep values that changed since.

The `import.redis` default in dev and test applies only when that file exists in the application.

## Health

```properties
quarkus.redis.health.enabled=false
```

Turn off the readiness check for a Redis that is not needed to serve traffic.

## See Also

- [api.md](./api.md) - Command groups and the data source API
- [gotchas.md](./gotchas.md) - Symptoms of wrong topology, TLS, and preload settings
- [../dev-services/README.md](../dev-services/README.md) - Dev Services image, sharing, and container settings
