# Quarkus Dev Services Usage Patterns

Use these patterns for repeatable Dev Services and Compose setups, data reuse, and enabling Dev MCP. Property tables are in [configuration.md](./configuration.md).

## Pattern: Pin a database image and seed it with SQL

When to use: dev and test need the same database version as production, plus a known starting schema or data.

```properties
quarkus.datasource.db-kind=postgresql
quarkus.datasource.devservices.image-name=postgres:16
quarkus.datasource.devservices.init-script-path=db/init.sql
```

`init-script-path` reads `src/main/resources/db/init.sql` from the classpath. It works only for container databases. H2 ignores it. For schema evolution, use a migration tool instead; see [../data-migrations/README.md](../data-migrations/README.md).

## Pattern: Keep dev data between sessions

When to use: the database content should survive a restart of `quarkus dev`.

Hibernate ORM recreates the schema of a Dev Services database on every start. Switch that off in dev mode, and create the schema with a migration tool; see [../data-migrations/README.md](../data-migrations/README.md):

```properties
%dev.quarkus.hibernate-orm.schema-management.strategy=none
```

Then choose one way to keep the data:

- Map the data directory to a folder on the host. The container is removed when the application stops, and the files stay:

  ```properties
  quarkus.datasource.devservices.image-name=postgres:17
  %dev.quarkus.datasource.devservices.volumes."/absolute/path/to/pgdata"=/var/lib/postgresql/data
  ```

  From PostgreSQL 18 on, the image keeps its data below `/var/lib/postgresql`, so map that path instead. Pin the image version so that the path stays right. The `%dev.` prefix keeps tests away from this data.
- Reuse the container. Set `testcontainers.reuse.enable=true` in `~/.testcontainers.properties`, once per machine. The container keeps running after the application stops, so remove old containers yourself.

## Pattern: Run two independent instances of one service

When to use: two applications on the same machine must not share a broker, cache, or database container.

```properties
quarkus.kafka.devservices.shared=false
```

Each application then starts its own container. Alternatively, give one application a different `service-name` so the two do not find each other's container by label:

```properties
quarkus.redis.devservices.service-name=orders-redis
```

Database Dev Services have no `shared` or `service-name` key. For a database, set `quarkus.datasource.devservices.reuse=false` in one of the two applications. Two applications with identical database settings share one container only when reuse is on; see [gotchas.md](./gotchas.md).

## Pattern: Describe a custom stack with Compose Dev Services

When to use: the application needs several services, a specific version of a service, or a dependency between them, and the default Dev Services are not enough.

Quarkus runs Compose only when the application has an extension with Dev Services, such as a datasource, Redis, Kafka, or OIDC.

Create `compose-devservices.yml` in the project root:

```yaml
services:
  db:
    image: postgres:16
    healthcheck:
      test: pg_isready -U myuser -d mydb
      interval: 5s
      timeout: 3s
      retries: 3
    ports:
      - '5432'
    environment:
      POSTGRES_USER: myuser
      POSTGRES_PASSWORD: mypassword
      POSTGRES_DB: mydb
  cache:
    image: redis:7
    ports:
      - '6379'
    depends_on:
      - db
```

Leave the connection settings of both services unset. With `quarkus-jdbc-postgresql`, Quarkus finds `db` by the image name `postgres` and port 5432. It then sets the username, password, database name, and JDBC URL. With `quarkus-redis-client`, it finds `cache` the same way. The names that each extension looks for are in [api.md](./api.md#compose-discovery-order).

`db` defines a `healthcheck`, so Quarkus waits for that check only. `cache` has no healthcheck, so Quarkus waits until port 6379 accepts connections.

## Pattern: Select Compose services per profile

When to use: dev needs a service that test does not, or the other way round.

```yaml
services:
  db:
    image: postgres:16
    ports:
      - '5432'
    environment:
      POSTGRES_USER: myuser
      POSTGRES_PASSWORD: mypassword
      POSTGRES_DB: mydb
  cache:
    image: redis:7
    ports:
      - '6379'
    profiles:
      - dev
```

```properties
%dev.quarkus.compose.devservices.profiles=dev
```

A service with `profiles` starts only when one of its profiles is active. A service without `profiles` always starts. Here `cache` runs in dev mode only, while `db` runs in dev and test.

## Pattern: Use Compose services started outside Quarkus

When to use: a shared stack is started with `docker compose` or `podman compose` and the application should only discover it.

```properties
quarkus.compose.devservices.project-name=shop
quarkus.compose.devservices.start-services=false
quarkus.compose.devservices.stop-services=false
quarkus.compose.devservices.reuse-project-for-tests=true
```

Start the stack under the same project name, then run the application:

```bash
docker compose -p shop -f compose-devservices.yml up -d
```

- Discovery uses the project name. Without `project-name`, Quarkus discovers nothing when there are no compose files in the root.
- Tests ignore `project-name` unless `reuse-project-for-tests=true` is set. They look for a new name with a random suffix, and the build fails with `Services named [...] do not exist`.

## Pattern: Let an AI agent use a running dev application through Dev MCP

When to use: an agent should inspect the running application, run its tests, or change its configuration, files, and extensions.

1. Start the application in dev mode. Dev MCP is off by default.
2. Enable the server with one of these:
   - Open `http://localhost:8080/q/dev-ui`, open Settings, select the Dev MCP tab, and enable it. This choice is stored in `~/.quarkus/dev-mcp.properties`.
   - Set the environment variable for a single run: `QUARKUS_DEV_MCP_ENABLED=true`.
3. Connect the client to `http://localhost:8080/q/dev-mcp`. The client must support Streamable HTTP, protocol version `2025-03-26`.
4. Decide what the agent may do. The methods that change files, configuration, and extensions are on by default. Turn methods on or off on the Dev MCP tools page in Dev UI, or in `~/.quarkus/dev-mcp.properties`, which applies to all projects of the user:

```properties
enabled=true
devui-workspace_saveWorkspaceItemContent=false
devui-configuration_updateProperty=false
devui-extensions_addExtension=false
devui-extensions_removeExtension=false
```

A disabled method is missing from `tools/list`, and a call to it fails with `Method [...] not found`. The default set is in [api.md](./api.md#dev-mcp-tools).

## See Also

- [../tooling/README.md](../tooling/README.md) - Starting dev mode and remote dev
- [../testing/README.md](../testing/README.md) - Tests that use Dev Services
- [../data-migrations/README.md](../data-migrations/README.md) - Schema creation when Hibernate does not manage it
