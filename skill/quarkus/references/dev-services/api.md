# Quarkus Dev Services API Reference

Use this file to find which extension starts which service, the Compose labels an application can rely on, and where Dev UI and Dev MCP are served. Dev Services have no Java API. Connection values reach the application as ordinary configuration.

## Dependencies

- A JDBC or reactive SQL extension such as `io.quarkus:quarkus-jdbc-postgresql` starts a PostgreSQL Dev Service when no URL is configured.
- Compose Dev Services need no Java artifact. They need the Docker or Podman CLI with Compose V2 on `PATH`.
- Dev UI and Dev MCP need no dependency of their own. An application with an HTTP extension such as `quarkus-rest` has them in dev mode. Dev MCP is experimental.

## Platform Dev Services by extension

| Service | Starts when | Owning module |
|---------|-------------|---------------|
| Databases: PostgreSQL, MySQL, MariaDB, Db2, MSSQL, Oracle, H2 | A JDBC or reactive SQL datasource is present and no URL is configured | [../data-datasources/README.md](../data-datasources/README.md) |
| Redis | `quarkus-redis-client` and no server address | [../data-redis/README.md](../data-redis/README.md) |
| MongoDB | `quarkus-mongodb-client` and no server address | [../data-mongodb/README.md](../data-mongodb/README.md) |
| Elasticsearch or OpenSearch | Elasticsearch client or Hibernate Search Elasticsearch, no server address | [../data-search/README.md](../data-search/README.md) |
| Infinispan | `quarkus-infinispan-client` and no server address | [../caching/README.md](../caching/README.md) |
| Kafka (upstream, Redpanda, Strimzi) | `quarkus-kafka-client` and no bootstrap servers | [../messaging-kafka/README.md](../messaging-kafka/README.md) |
| Apicurio Registry | `quarkus-apicurio-registry-avro` and no registry URL | [../messaging-kafka/README.md](../messaging-kafka/README.md) |
| AMQP (ActiveMQ Artemis), RabbitMQ, Pulsar, MQTT | The matching messaging extension and no broker address configured | [../messaging/README.md](../messaging/README.md) |
| Keycloak, or standalone OIDC | `quarkus-oidc` and no server address; standalone OIDC is the default when no container runtime is available | [../security-oidc/README.md](../security-oidc/README.md) |
| Kubernetes cluster | `quarkus-kubernetes-client` and no kubeconfig | [../kubernetes/README.md](../kubernetes/README.md) |
| Grafana LGTM | `quarkus-observability-devservices-lgtm` is present, in dev mode only | [../observability/README.md](../observability/README.md) |
| LRA coordinator | `quarkus-narayana-lra` and no coordinator URL | - |

## Runtime surfaces

| Surface | Address | Notes |
|---------|---------|-------|
| Dev UI | `http://localhost:8080/q/dev-ui` | Press `d` in the dev console to open it. |
| Dev MCP | `http://localhost:8080/q/dev-mcp` | Streamable HTTP, protocol version `2025-03-26`. Off until enabled. |

Port `8080` and the `/q` prefix are defaults (`quarkus.http.port`, `quarkus.http.non-application-root-path`).

Dev UI and Dev MCP accept only `localhost` and `127.0.0.1` by default. For other host names, see [Other host names](./configuration.md#other-host-names).

## Compose discovery order

Discovery runs in this order for each Dev Service:

1. Running containers with a matching shared service label, set by each service's `service-name` property. Database Dev Services have no such property.
2. Services of the Compose project, matched by image name and exposed port.
3. The default Dev Service, which starts a Testcontainers container.

The image name keywords and ports per extension:

| Extension | Image name contains | Exposed port |
|-----------|---------------------|--------------|
| PostgreSQL | `postgres` | 5432 |
| MySQL | `mysql` | 3306 |
| MariaDB | `maria` | 3306 |
| MSSQL | `mssql` | 1433 |
| Oracle | `oracle` | 1521 |
| Db2 | `db2` | 50000 |
| Kafka | `kafka`, `strimzi`, `redpanda` | 9092 |
| Redis | `redis` | 6379 |
| MongoDB | `mongo` | 27017 |
| RabbitMQ | `rabbitmq` | 5672 |
| AMQP | `amqp`, `activemq-artemis`, `amq-broker`, `rabbitmq` | 5672 |
| Pulsar | `pulsar` | 6650 |
| Keycloak | `keycloak` | 8080 |
| Infinispan | `infinispan`, `datagrid` | 11222 |
| Elasticsearch | `elasticsearch`, `opensearch` | 9200 |
| Observability | `lgtm`, or the value of `quarkus.observability.lgtm.service-name` | - |

The observability lookup does not check ports.

## Compose labels

Labels go on a service in the Compose file under `labels:`.

| Label | Value | Effect |
|-------|-------|--------|
| `io.quarkus.devservices.compose.ignore` | `true` | Exclude the service from discovery |
| `io.quarkus.devservices.compose.jdbc.parameters` | `key=value&key2=value2` | Append parameters to the discovered JDBC URL |
| `io.quarkus.devservices.compose.config_map.env.<ENV_NAME>` | Property name | Set the property from the environment variable value |
| `io.quarkus.devservices.compose.config_map.port.<container-port>` | Property name | Set the property to the mapped host port |
| `io.quarkus.devservices.compose.exposed_ports` | Path inside the container | Write `PORT_<containerPort>=<hostPort>` lines to that file |
| `io.quarkus.devservices.compose.wait_for.logs` | Regex | Wait until a matching log line appears |
| `io.quarkus.devservices.compose.wait_for.logs.<N>` | Regex | Wait until the line appeared `N` times |
| `io.quarkus.devservices.compose.wait_for.logs.timeout` | Duration such as `30S` | Timeout for the log wait |
| `io.quarkus.devservices.compose.wait_for.ports.disable` | `true` | Skip the wait for exposed ports |
| `io.quarkus.devservices.compose.wait_for.ports.timeout` | Duration such as `30S` | Timeout for the port wait |

Use the `config_map` labels for a service that no Quarkus extension knows. Quarkus runs Compose only when the application has an extension with Dev Services, such as a datasource, Redis, Kafka, or OIDC. This example puts the random host port of a mock server into the property `payment.port`, for a REST client with the `configKey` `payment-api`:

```yaml
services:
  payment-mock:
    image: wiremock/wiremock:3.9.1
    ports:
      - '8080'
    labels:
      io.quarkus.devservices.compose.config_map.port.8080: payment.port
```

```properties
%dev.quarkus.rest-client.payment-api.url=http://localhost:${payment.port}
%test.quarkus.rest-client.payment-api.url=http://localhost:${payment.port}
%prod.quarkus.rest-client.payment-api.url=${PAYMENT_API_URL}
```

## Dev MCP tools

Dev MCP exposes JSON-RPC methods of Dev UI that have a description. The server is off until enabled (see [patterns.md](./patterns.md)). Once it is on, each method is either on or off:

| Method group | On by default | Purpose |
|--------------|---------------|---------|
| Workspace: list, read, and **write** files of the project | Yes | Read and change source files |
| Configuration: search keys, list one extension's keys, **change a property** | Yes | Find keys, write to `application.properties` |
| Extensions: list installable ones, **add**, **remove** | Yes | Change the dependencies in the build file |
| Tests: run all, affected, or one test; cancel; reset | Yes | Check a change |
| Application: restart, last exception, HTTP endpoints, Dev Services with their containers and configuration | Yes | Inspect the running application |
| Logs: list loggers, get one logger, **change a log level** | Yes | Read and change logger levels |
| MCP tools and resources: list tools, list resources, read a resource | Yes | Discover the rest of the Dev MCP surface |
| Methods of other extensions | Only if the extension enables them (`@DevMCPEnableByDefault`) | Enable each one on the Dev MCP tools page in Dev UI |

By default an agent can therefore change the project, not only read it. To limit it, see [patterns.md](./patterns.md#pattern-let-an-ai-agent-use-a-running-dev-application-through-dev-mcp).

The method names an agent sees come from `tools/list`. Methods without a description are not exposed through Dev MCP.

## See Also

- [../configuration/README.md](../configuration/README.md) - Profiles and build-time vs runtime properties
- [../testing/README.md](../testing/README.md) - Tests that use Dev Services
- [../tooling/README.md](../tooling/README.md) - Starting dev mode and remote dev
