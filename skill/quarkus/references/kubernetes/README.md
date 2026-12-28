# Quarkus Kubernetes Reference

Use this module when the task is about generating Kubernetes, OpenShift, Knative, or Minikube manifests from a Quarkus build, tuning those manifests, reading ConfigMaps and Secrets at runtime, or calling the Kubernetes API from application code.

## Overview

- `quarkus-kubernetes` writes manifests to `target/kubernetes/` on each package build. No cluster is needed to generate them.
- Target extensions (`quarkus-openshift`, `quarkus-minikube`, `quarkus-kind`) add their own manifest sets and defaults.
- `quarkus-kubernetes-config` reads ConfigMaps and Secrets as configuration sources at runtime, through the API server.
- `quarkus-kubernetes-client` injects a Fabric8 `KubernetesClient` and provides a mock API server for tests.
- Image name, tag, and registry come from the container-image extension. See [../packaging-containers/README.md](../packaging-containers/README.md).

## General guidelines

- Manifest properties (`quarkus.kubernetes.*`, `quarkus.openshift.*`, `quarkus.knative.*`) are read at build time. Change them in `application.properties` or on the build command line, then rebuild.
- Reference Secrets by name (`env.secrets`, `env.mapping.*.from-secret`, `app-secret`). A value set in `quarkus.kubernetes.env.vars` is written into the generated YAML as plain text, so never put a secret value there.
- Run schema migrations in the generated init task, not in every replica, and delete the old Job before each rollout. See [patterns.md](./patterns.md#pattern-run-a-database-migration-before-the-rollout).
- Inspect the generated files in `target/kubernetes/` before you apply them. The YAML is the source of truth for what the cluster receives.
- Probes come from SmallRye Health. Add the health extension rather than writing probe YAML by hand.

## Quick Routing

1. Extension choice, target names, generated file names, deployment kinds -> `api.md`
2. Property names, defaults, build vs runtime -> `configuration.md`
3. Task recipes: probes, ingress, jobs, env from Secrets, init tasks, OpenShift, Knative, mock-server tests -> `patterns.md`
4. Build errors, missing values, unexpected generated YAML -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Extensions, generated files, deployment targets, Kubernetes client and config APIs
- [configuration.md](./configuration.md) - High-value manifest, runtime config, and client properties
- [patterns.md](./patterns.md) - Task-shaped recipes for manifests, config, migrations, and tests
- [gotchas.md](./gotchas.md) - Build failures, surprising manifests, and runtime config traps

## See Also

- [../packaging-containers/README.md](../packaging-containers/README.md) - Building the image that the generated manifests reference
- [../observability-health/README.md](../observability-health/README.md) - Health endpoints behind the generated liveness, readiness, and startup probes
- [../observability-metrics/README.md](../observability-metrics/README.md) - Micrometer registry that drives Prometheus annotations and ServiceMonitor generation
- [../data-migrations/README.md](../data-migrations/README.md) - Flyway and Liquibase, which feed the init task mechanism
- [../command-mode/README.md](../command-mode/README.md) - `@QuarkusMain` applications for Jobs and CronJobs
- [../configuration/README.md](../configuration/README.md) - Config sources, profiles, and build vs runtime properties
- [../dev-services/README.md](../dev-services/README.md) - Dev Services, including the Kubernetes cluster started in dev and test mode
- [../service-communication-rest/README.md](../service-communication-rest/README.md) - Stork service discovery with Kubernetes services
- [../service-communication-grpc/README.md](../service-communication-grpc/README.md) - gRPC services exposed through Kubernetes ingress
- [../native-image/README.md](../native-image/README.md) - Native build behaviour for the Kubernetes client
- [../testing/README.md](../testing/README.md) - `@QuarkusTest` setup that the mock server tests build on
