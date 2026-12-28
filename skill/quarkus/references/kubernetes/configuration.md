# Quarkus Kubernetes Configuration Reference

Use this file for manifest properties, runtime ConfigMap and Secret sources, and Kubernetes client settings. Every `quarkus.kubernetes.*`, `quarkus.openshift.*`, and `quarkus.knative.*` property is build time.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.kubernetes.name` | Application name | Resource and container names differ from `quarkus.application.name`. Not with Flyway or Liquibase [init tasks](./patterns.md#pattern-run-a-database-migration-before-the-rollout) (build time) |
| `quarkus.kubernetes.version` | Application version | The `app.kubernetes.io/version` label must differ (build time) |
| `quarkus.kubernetes.part-of` | - | Set the `app.kubernetes.io/part-of` label (build time) |
| `quarkus.kubernetes.namespace` | - | Resources must carry a namespace (build time) |
| `quarkus.kubernetes.labels."name"` | - | Add a label to every resource (build time) |
| `quarkus.kubernetes.annotations."name"` | - | Add an annotation to every resource (build time) |
| `quarkus.kubernetes.output-directory` | - | Unset: `target/kubernetes`. Write manifests elsewhere, for example for a GitOps directory (build time) |
| `quarkus.kubernetes.idempotent` | `false` | GitOps tools must not see changes on every build (build time) |
| `quarkus.kubernetes.deployment-target` | - | Unset: `kubernetes`. Generate `openshift` or `knative` files, or several targets (build time) |
| `quarkus.kubernetes.deployment-kind` | - | Unset: `Deployment`. `StatefulSet`, `Job`, or `CronJob` is needed (build time) |
| `quarkus.kubernetes.replicas` | `1` | Pod replica count (build time) |
| `quarkus.kubernetes.service-account` | - | Pods must run under an existing ServiceAccount. With Flyway or Liquibase, also [bind the Role `view-jobs`](./patterns.md#pattern-run-a-database-migration-before-the-rollout) to it (build time) |
| `quarkus.kubernetes.image-pull-policy` | `always` | Local clusters need `if-not-present` (build time) |
| `quarkus.kubernetes.image-pull-secrets` | - | Pull secrets already exist in the cluster (build time) |
| `quarkus.kubernetes.generate-image-pull-secret` | `false` | Generate a pull Secret from `quarkus.container-image.username` and `password` (build time) |
| `quarkus.kubernetes.service-type` | `cluster-ip` | Service must be `node-port`, `load-balancer`, or `external-name` (build time) |
| `quarkus.kubernetes.node-port` | - | Pin the NodePort when `service-type` is `node-port` (build time) |
| `quarkus.kubernetes.resources.requests.cpu` | - | Container CPU request (build time) |
| `quarkus.kubernetes.resources.requests.memory` | - | Container memory request (build time) |
| `quarkus.kubernetes.resources.limits.cpu` | - | Container CPU limit (build time) |
| `quarkus.kubernetes.resources.limits.memory` | - | Container memory limit (build time) |
| `quarkus.kubernetes.strategy` | `none` | `RollingUpdate` writes the two limits below into the Deployment. `Recreate` stops all old Pods first (build time) |
| `quarkus.kubernetes.rolling-update.max-surge` | `25%` | Rolling update surge limit. Has no effect without `strategy=RollingUpdate` (build time) |
| `quarkus.kubernetes.rolling-update.max-unavailable` | `25%` | Rolling update unavailability limit. Has no effect without `strategy=RollingUpdate` (build time) |
| `quarkus.kubernetes.node-selector.key` | - | Pin Pods to nodes with a label. Pair with `node-selector.value` (build time) |
| `quarkus.kubernetes.node-selector.value` | - | Label value for `node-selector.key` (build time) |
| `quarkus.kubernetes.deploy` | `false` | Apply the generated manifests to the cluster from the build (build time) |

## Probes

Probe properties follow the pattern `quarkus.kubernetes.<probe>.<field>`, where `<probe>` is `liveness-probe`, `readiness-probe`, or `startup-probe`.

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.kubernetes.readiness-probe.initial-delay` | `5S` | Delay before the first readiness check (build time) |
| `quarkus.kubernetes.readiness-probe.period` | `10S` | Interval between readiness checks (build time) |
| `quarkus.kubernetes.readiness-probe.timeout` | `10S` | Time allowed for one readiness check (build time) |
| `quarkus.kubernetes.readiness-probe.failure-threshold` | `3` | Failed checks before the Pod is unready (build time) |
| `quarkus.kubernetes.<probe>.http-action-path` | - | Path differs from the SmallRye Health path (build time) |
| `quarkus.kubernetes.<probe>.http-action-port-name` | - | Port name differs from `http` (build time) |
| `quarkus.kubernetes.readiness-probe.grpc-action-enabled` | `false` | Probe the gRPC health service directly (build time) |

With `quarkus.management.enabled=true`, the generated probes use port `9000`, the management port. The generator does not check `quarkus.smallrye-health.management.enabled`. When that flag is `false`, health stays on port `8080`, so set `quarkus.kubernetes.liveness-probe.http-action-port=8080`, and the same for `readiness-probe` and `startup-probe` (build time).

## Exposure

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.kubernetes.ingress.expose` | `false` | Generate an Ingress (build time) |
| `quarkus.kubernetes.ingress.host` | - | Host name for the default rule (build time) |
| `quarkus.kubernetes.ingress.target-port` | `http` | Named service port to route to, for example `grpc` (build time) |
| `quarkus.kubernetes.ingress.ingress-class-name` | - | Select an ingress controller (build time) |
| `quarkus.kubernetes.ingress.rules."name".host` | - | Additional host rule (build time) |
| `quarkus.kubernetes.ingress.rules."name".path` | `/` | Path of an additional rule (build time) |
| `quarkus.kubernetes.ingress.rules."name".path-type` | `Prefix` | Path matching mode of an additional rule (build time) |
| `quarkus.kubernetes.ingress.tls."secret".enabled` | `false` | TLS termination with the named Secret (build time) |
| `quarkus.kubernetes.ingress.tls."secret".hosts` | - | Hosts covered by the TLS Secret (build time) |

## Environment variables and volumes

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.kubernetes.env.vars."name"` | - | Literal environment variable. `my-env-var` becomes `MY_ENV_VAR`. The value is written into the YAML as plain text, so use `mapping` for secrets (build time) |
| `quarkus.kubernetes.env.secrets` | - | Import every key of the listed Secrets as `envFrom` (build time). A Secret that is also a `mapping.*.from-secret` source drops out of `envFrom` |
| `quarkus.kubernetes.env.configmaps` | - | Import every key of the listed ConfigMaps as `envFrom` (build time) |
| `quarkus.kubernetes.env.mapping."name".from-secret` | - | One environment variable from one Secret key. Pair with `with-key` (build time) |
| `quarkus.kubernetes.env.mapping."name".from-configmap` | - | One environment variable from one ConfigMap key. Pair with `with-key` (build time) |
| `quarkus.kubernetes.env.mapping."name".with-key` | - | Key within the Secret or ConfigMap (build time) |
| `quarkus.kubernetes.env.fields."name"` | - | Environment variable from a field path such as `metadata.name` (build time) |
| `quarkus.kubernetes.env.using-prefix."PREFIX".for-secret` | - | Secret name whose keys get the prefix `PREFIX` as `envFrom` (build time) |
| `quarkus.kubernetes.env.using-prefix."PREFIX".for-configmap` | - | ConfigMap name whose keys get the prefix `PREFIX` as `envFrom` (build time) |
| `quarkus.kubernetes.app-secret` | - | Mount a Secret at `/mnt/app-secret` and add it to `SMALLRYE_CONFIG_LOCATIONS` (build time) |
| `quarkus.kubernetes.app-config-map` | - | Mount a ConfigMap at `/mnt/app-config-map` and add it to `SMALLRYE_CONFIG_LOCATIONS` (build time) |
| `quarkus.kubernetes.secret-volumes."name".secret-name` | - | Mount a Secret as a volume (build time) |
| `quarkus.kubernetes.config-map-volumes."name".config-map-name` | - | Mount a ConfigMap as a volume (build time) |
| `quarkus.kubernetes.mounts."name".path` | - | Container path for the volume `name` (build time) |
| `quarkus.kubernetes.mounts."name".sub-path` | - | Subpath of the volume to mount (build time) |
| `quarkus.kubernetes.mounts."name".read-only` | `false` | Mount read-only (build time) |

Secret and ConfigMap volumes default to `default-mode` `0600` and `optional` `false`.

## RBAC

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.kubernetes.rbac.roles."name".policy-rules.N.api-groups` | - | API groups of the rule `N` (build time) |
| `quarkus.kubernetes.rbac.roles."name".policy-rules.N.resources` | - | Resources of the rule `N` (build time) |
| `quarkus.kubernetes.rbac.roles."name".policy-rules.N.verbs` | - | Verbs of the rule `N` (build time) |
| `quarkus.kubernetes.rbac.role-bindings."name".role-name` | - | Bind a Role to the application ServiceAccount (build time) |
| `quarkus.kubernetes.rbac.cluster-roles."name".policy-rules.N.verbs` | - | Cluster-wide permissions (build time) |
| `quarkus.kubernetes.rbac.cluster-role-bindings."name".role-name` | - | Bind a ClusterRole (build time) |
| `quarkus.kubernetes-client.generate-rbac` | `true` | Generate the default `view` RoleBinding when no custom RBAC is defined (build time) |

## Jobs, CronJobs, and init tasks

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.kubernetes.cron-job.schedule` | - | Required with `deployment-kind=CronJob`. Cron expression (build time) |
| `quarkus.kubernetes.cron-job.concurrency-policy` | `allow` | Overlapping runs must be `forbid` or `replace` (build time) |
| `quarkus.kubernetes.job.restart-policy` | `on-failure` | Restart policy of a `Job` (build time) |
| `quarkus.kubernetes.job.backoff-limit` | - | Retries before the Job fails (build time) |
| `quarkus.kubernetes.arguments` | - | Container arguments. A `@QuarkusMain` class receives them in `run(String...)` (build time) |
| `quarkus.kubernetes.init-task-defaults.enabled` | `true` | Turn init task generation off for all tasks (build time) |
| `quarkus.kubernetes.init-tasks."task".enabled` | `true` | Turn init task generation off for one task, for example `flyway` (build time) |
| `quarkus.kubernetes.init-task-defaults.wait-for-container.image` | `groundnuty/k8s-wait-for:no-root-v1.7` | Replace the image that waits for the Job (build time) |
| `quarkus.kubernetes.init-task-defaults.wait-for-container.image-pull-policy` | `always` | Pull policy of the wait-for container (build time) |
| `quarkus.kubernetes.init-containers."name".image` | - | Custom init container (build time) |

## Debugging, metrics, and Knative

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.kubernetes.remote-debug.enabled` | `false` | Expose a JDWP port in the Pod and the Service (build time) |
| `quarkus.kubernetes.remote-debug.address-port` | `5005` | JDWP port (build time) |
| `quarkus.kubernetes.prometheus.annotations` | `true` | Add `prometheus.io/*` annotations when a Micrometer Prometheus registry is present (build time) |
| `quarkus.kubernetes.prometheus.generate-service-monitor` | `true` | Generate a Prometheus Operator ServiceMonitor (build time) |
| `quarkus.openshift.route.expose` | `false` | Generate an OpenShift Route (build time) |
| `quarkus.openshift.route.host` | - | Route host (build time) |
| `quarkus.openshift.route.tls.termination` | - | Route TLS termination, for example `passthrough` or `edge` (build time) |
| `quarkus.knative.name` | - | Knative service name (build time) |
| `quarkus.knative.namespace` | - | Knative service namespace (build time) |

## Runtime sources

These properties are read at runtime, unless the row says build time.

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.kubernetes-config.enabled` | `false` | Read ConfigMaps and Secrets from the API server at startup |
| `quarkus.kubernetes-config.config-maps` | - | ConfigMaps to read, in priority order (later wins) |
| `quarkus.kubernetes-config.secrets` | - | Secrets to read. Higher priority than ConfigMaps |
| `quarkus.kubernetes-config.namespace` | Client namespace | ConfigMaps and Secrets live in another namespace |
| `quarkus.kubernetes-config.fail-on-missing-config` | `true` | Start even when a listed ConfigMap or Secret is absent, by setting `false` |
| `quarkus.kubernetes-config.secrets.enabled` | `false` | Read Secrets at all. Build time (see the note below the table) |
| `quarkus.kubernetes-config.secrets-role-config.generate` | `true` | Generate the Role that allows reading Secrets. Build time |
| `quarkus.kubernetes-client.api-server-url` | - | Explicit API server. Disables Dev Services for Kubernetes |
| `quarkus.kubernetes-client.namespace` | - | Default namespace for client calls |
| `quarkus.kubernetes-client.ca-cert-file` | - | CA certificate of an API server with a private CA |
| `quarkus.kubernetes-client.trust-certs` | - | Local test clusters only. `true` accepts any API server certificate |
| `quarkus.kubernetes-client.kubeconfig-file` | - | Read the client configuration from this kubeconfig |
| `quarkus.kubernetes-client.token` | - | Bearer token for the API server. Provide it through `QUARKUS_KUBERNETES_CLIENT_TOKEN` |
| `quarkus.kubernetes-client.request-timeout` | - | Timeout for one API request |

`quarkus.kubernetes-config.secrets.enabled` is build time. Set it in the build environment, not only as a runtime variable.

## Dev Services for Kubernetes

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.kubernetes-client.devservices.enabled` | `true` | Turn off the dev cluster (build time) |
| `quarkus.kubernetes-client.devservices.flavor` | - | Unset: `api-only`. `kind` or `k3s` when Pods must run. Needs a privileged container runtime (build time) |
| `quarkus.kubernetes-client.devservices.api-version` | Latest for the flavor | Pin the Kubernetes API version (build time) |
| `quarkus.kubernetes-client.devservices.manifests` | - | Manifest files applied to the dev cluster at startup (build time) |
| `quarkus.kubernetes-client.devservices.override-kubeconfig` | `false` | Start the dev cluster even when a kubeconfig exists (build time) |
| `quarkus.kubernetes-client.devservices.service-name` | `kubernetes` | Name of a shared dev cluster (build time) |
| `quarkus.kubernetes-client.devservices.shared` | `true` | Share one dev cluster between applications (build time) |

## Typical setups

Production manifests with a Secret-backed database password, without a literal password in the file:

```properties
quarkus.kubernetes.name=todo-rest
quarkus.kubernetes.replicas=2
quarkus.kubernetes.resources.requests.memory=256Mi
quarkus.kubernetes.resources.limits.memory=512Mi
quarkus.kubernetes.env.mapping.DB_PASSWORD.from-secret=todo-db
quarkus.kubernetes.env.mapping.DB_PASSWORD.with-key=password
```

Read configuration from the cluster at runtime, only in the production profile:

```properties
%prod.quarkus.kubernetes-config.enabled=true
%prod.quarkus.kubernetes-config.config-maps=todo-app-config
%prod.quarkus.kubernetes-config.secrets=todo-db
%prod.quarkus.kubernetes-config.secrets.enabled=true
```

## See Also

- [api.md](./api.md) - Extensions, generated files, and client APIs
- [patterns.md](./patterns.md) - Recipes that combine these properties
- [../configuration/README.md](../configuration/README.md) - Profiles and build vs runtime rules
