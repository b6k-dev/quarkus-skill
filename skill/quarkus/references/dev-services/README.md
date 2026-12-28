# Quarkus Dev Services Reference

Use this module when the task is about the services Quarkus starts for you in dev mode and tests, the Compose file that describes them, or the Dev UI and Dev MCP endpoints of a running dev-mode application.

## Overview

- A Dev Service starts a backing service, usually a container through Testcontainers, when an extension that supports it is present and its connection is not configured. Quarkus then sets the connection properties for the application.
- Dev Services run only in dev and test modes. They are part of the deployment side of Quarkus and do not change a production build.
- Compose Dev Services let you describe your own services in a Compose file. Extensions use those services instead of starting their defaults.
- Dev UI (`/q/dev-ui`) shows the running application and its Dev Services. Dev MCP (`/q/dev-mcp`, experimental) exposes selected Dev UI actions to AI agents. Both exist in dev mode only.

## General guidelines

- Most Dev Services need a container runtime (Docker or Podman, local or remote). Without one, configure the service explicitly.
- Keep production connection settings under `%prod.` so dev and test keep using Dev Services.
- Read connection values from configuration instead of hard-coding the random port of a Dev Service.
- Keep Dev UI and Dev MCP on localhost. Enable the Dev UI SQL and HQL pages only for local development.
- Dev mode is not a production mode and must not run in production.

## Scope split

- Starting `quarkus dev`, Maven or Gradle goals, remote dev, and dev console keys are in `tooling`.
- Writing tests, test profiles, and test resources are in `testing`. This module covers only how Dev Services behave in tests.
- Service-specific settings belong to the owning module; the table in `api.md` lists them.
- Writing Dev UI pages or Dev MCP tools for an extension is extension development and is not covered here.

## Quick Routing

1. Which services start, how to switch one off, pin a port or image, keep data -> `configuration.md`, `patterns.md`
2. Compose file discovery, labels, profiles, readiness -> `patterns.md`, `api.md`, `gotchas.md`
3. Dev UI access, enabling Dev MCP, default MCP tools -> `api.md`, `patterns.md`
4. Symptoms and traps -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Dev Services by extension, runtime surfaces, Compose labels, and Dev MCP tools
- [configuration.md](./configuration.md) - Global, per-service, Compose, Dev UI, Dev MCP, and live reload properties
- [patterns.md](./patterns.md) - Dev Service and Compose setups, data reuse, and enabling Dev MCP
- [gotchas.md](./gotchas.md) - Symptom tables for starting, reuse, Compose, and Dev UI or Dev MCP access

## See Also

- [../configuration/README.md](../configuration/README.md) - Profiles and build-time vs runtime properties
- [../data-datasources/README.md](../data-datasources/README.md) - Datasource connection settings and database Dev Services
- [../testing/README.md](../testing/README.md) - Writing tests that use Dev Services
- [../tooling/README.md](../tooling/README.md) - Starting dev mode, remote dev, and dev console
- [../security-oidc/README.md](../security-oidc/README.md) - Keycloak and standalone OIDC Dev Services
- [../messaging-kafka/README.md](../messaging-kafka/README.md) - Kafka Dev Services and broker settings
- [../observability/README.md](../observability/README.md) - Grafana LGTM Dev Services
