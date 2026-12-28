# Quarkus Dev Services Gotchas

Symptoms and traps for Dev Services, Compose Dev Services, Dev UI, and Dev MCP.

## Starting and switching off

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| No Dev Service starts and the application connects to a server you did not expect | A connection setting such as a datasource URL or a messaging bootstrap address is set, which turns the Dev Service off | Remove the setting in dev and test, or move it under a profile such as `%prod.` |
| Startup fails with a Docker or Podman error | No container runtime is reachable | Start Docker or Podman, or point Testcontainers at a reachable daemon. Without a runtime, configure the service explicitly |
| Startup fails with a timeout while a container starts | Image pull or container start takes longer than the timeout | Pull the image before starting, or raise `quarkus.devservices.timeout` |
| MSSQL or DB2 fails to start with a license message | The license is not accepted for the image | Accept it: set `container-env.ACCEPT_EULA=Y` (MSSQL) or `container-env.LICENSE=accept` (DB2) on the datasource, or list the image name in `src/main/resources/container-license-acceptance.txt` |
| Kafka Dev Service starts although every channel sets `bootstrap.servers` | Only `kafka.bootstrap.servers` or `quarkus.kafka.devservices.enabled=false` stop the Kafka Dev Service | Set `kafka.bootstrap.servers` in dev and test, or set `quarkus.kafka.devservices.enabled=false`. Channel-level `bootstrap.servers` does not stop it |
| No Compose service and no Dev Service start after setting one flag | `quarkus.devservices.enabled=false` disables every Dev Service, including Compose | Remove the global flag and disable only the service that should stay off |

## Reuse, sharing, and data

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| A database container keeps running after the application stopped | Testcontainers reuse is enabled in `~/.testcontainers.properties` and `reuse` is `true` (the default) | Stop and remove the container manually, or set `quarkus.datasource.devservices.reuse=false` for that datasource |
| Two applications with the same database settings see the same container and data | Testcontainers reuse hands the same container to both runs when reuse is enabled and `reuse` is `true` | Set `quarkus.datasource.devservices.reuse=false` in one application |
| A mapped volume with data is emptied on every start | With no schema-management strategy set, Quarkus forces `drop-and-create` on a Dev Services database | Set `quarkus.hibernate-orm.schema-management.strategy` to `none` or `validate`. An explicit value turns the forcing off |
| Two applications see the same messaging broker, cache, or search service | `shared` is `true` by default, so a container with the same `service-name` label is reused in dev mode | Set `shared=false`, or give each application its own `service-name` |
| Data in a mapped PostgreSQL folder is gone after a restart | The image version and the mapped path do not fit | Map `/var/lib/postgresql/data` up to PostgreSQL 17, and `/var/lib/postgresql` from 18 on |
| Init script in `init-script-path` has no effect | The database is not a container, as with H2, or the file is not on the classpath | Use a container database and put the script under `src/main/resources` |
| Volume mapped from `classpath:` is read-only | Classpath volumes get read permission only | Use a file system path if the container must write |
| A host tool cannot reach the database on the default port | Dev Services use a random host port unless `port` is set | Read the port from `docker ps`, or set `quarkus.datasource.devservices.port` |

## Compose Dev Services

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| The Compose file is ignored and the default Dev Service starts | Auto-discovery only reads project-root files whose name starts with `compose-devservice` or `docker-compose-devservice` and ends in `.yml` or `.yaml` | Rename the file to `compose-devservices.yml`, or list it in `quarkus.compose.devservices.files` (paths are relative to the project root) |
| The Compose file is correct, but no service starts, and a property from a `config_map` label is missing. `compose` is not in the list of installed features | The application has no extension with Dev Services, such as a datasource, Redis, Kafka, or OIDC. Then Quarkus does not run Compose at all | Start the stack with `docker compose` and set the property yourself |
| Compose fails with `invalid interpolation format` | An image is written as a variable such as `${postgres.image}`. Quarkus does not define such variables | Write the image name, for example `image: postgres:16` |
| A Compose service is running but an extension does not use it | Its image name does not contain the keyword in the table in [api.md](./api.md) (`valkey/valkey` does not match `redis`), or the expected port is not exposed | Use an image that matches the keyword and expose the container port |
| `wait_for.*` labels on a service have no effect | The service defines a `healthcheck`; Quarkus then waits for the health check only and ignores the labels and the port wait | Remove the `healthcheck` if the labels should decide readiness, or drop the labels |
| Port wait times out for one service | The container does not listen on an exposed port | Fix the port mapping, raise `io.quarkus.devservices.compose.wait_for.ports.timeout`, or set `wait_for.ports.disable` to `true` |
| Services are gone after restarting the application | `remove-volumes` defaults to `true`, and `compose down` removes named volumes | Set `quarkus.compose.devservices.remove-volumes=false`, or keep the stack running with `stop-services=false` |
| Tests start a second copy of the stack | Tests use a fresh project with a random suffix by default | Set `quarkus.compose.devservices.reuse-project-for-tests=true` if tests should reuse the dev-mode services |
| Compose Dev Services fail to start the stack | Docker or Podman Compose V2 is missing from `PATH` | Install Compose V2. Compose V1 is not supported |

## Dev UI

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Dev UI or Dev MCP returns 400 with an empty body for a host name other than `localhost` or `127.0.0.1` | HTTP host validation rejects the host name by default in dev mode | Set both `quarkus.http.host-validation.allowed-hosts` and `quarkus.dev-ui.hosts`; see [Other host names](./configuration.md#other-host-names) |
| Dev UI or Dev MCP returns 403 with the status text `Dev UI: Only localhost is allowed - Invalid host` | The host name passes HTTP host validation but is not in `quarkus.dev-ui.hosts` | Add the host name to `quarkus.dev-ui.hosts` |
| The SQL or HQL box refuses to run statements | `quarkus.datasource.dev-ui.allow-sql` and `quarkus.hibernate-orm.dev-ui.allow-hql` default to `false` | Enable them only for local development, since they run statements against the database |
| The Dev UI datasource page is missing | `quarkus.datasource.dev-ui.enabled` is `false` | Set it to `true` |

## Dev MCP

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| The agent cannot reach `/q/dev-mcp` or sees no tools | The Dev MCP server is off by default | Enable it in Dev UI settings, or set `QUARKUS_DEV_MCP_ENABLED=true` |
| A method an extension provides is missing for the agent | The method has no description, or it is off by default | Add a description to the method (extension side), then enable it on the Dev MCP tools page |
| The agent changes source files, `application.properties`, the build file, or a log level | These methods are on by default once the server is enabled | Disable them when the agent should only read (see [patterns.md](./patterns.md#pattern-let-an-ai-agent-use-a-running-dev-application-through-dev-mcp)) |
| `quarkus.dev-mcp.enabled` does not match the Dev UI toggle | The configuration property overrides the value stored in `~/.quarkus/dev-mcp.properties` | Remove the property to use the stored choice, or keep the setting in one place only |

## See Also

- [../configuration/README.md](../configuration/README.md) - Build-time vs runtime properties
- [../testing/README.md](../testing/README.md) - Tests and Dev Services
