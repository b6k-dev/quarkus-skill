# Quarkus Kubernetes Gotchas

Use this file for build failures, surprising generated manifests, and runtime config failures in the Kubernetes integration.

## Build failures

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `At least one enabled entry must be active` | `quarkus.kubernetes.deployment-target` names a target whose extension is absent, for example `minikube` without `quarkus-minikube` | Add the extension, or list a target that is present (`kubernetes`, `openshift`, `knative`) |
| `When generating a CronJob resource, you need to specify a schedule CRON expression` | `deployment-kind=CronJob` without a schedule | Set `quarkus.kubernetes.cron-job.schedule` |
| `Failed to start process pipeline` from `KindProcessor` | `quarkus-kind` calls the `kind` CLI after the build and the CLI is not installed | Install `kind`, or remove `quarkus-kind` |

## Generated manifests

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Port-forward to `svc/<app> 8080:8080` fails | The Service exposes port `80` and forwards to container port `8080` | Forward service port `80`: `kubectl port-forward svc/<app> 8080:80` |
| The image name is the application name, not `quarkus.kubernetes.name` | `quarkus.kubernetes.name` changes resource names only | Set `quarkus.container-image.name` and `group` |
| Every build changes the Deployment and Service, GitOps shows a diff | The build timestamp annotation changes with every build | Set `quarkus.kubernetes.idempotent=true`. The resources then have no timestamp annotation and no version label |
| Pods stay in `Init:0/1`, and `wait-for-...-flyway` waits for a Job that does not exist | `quarkus.kubernetes.name` differs from `quarkus.application.name`. The Job is named after the application, but the init container puts the Kubernetes name in front | Set `quarkus.application.name` instead, or turn the tasks off with `quarkus.kubernetes.init-task-defaults.enabled=false` |
| Pods do not leave the `Init` phase, and the init container may not `get` Jobs | `quarkus.kubernetes.service-account` is set, but the generated RoleBinding names the ServiceAccount `<app>` | Add `quarkus.kubernetes.rbac.role-bindings.<name>.role-name=view-jobs`. The new binding names your account |
| `rolling-update.max-surge` and `max-unavailable` are missing in the Deployment | `quarkus.kubernetes.strategy` is not set | Set `quarkus.kubernetes.strategy=RollingUpdate` |
| `kubectl apply` fails with `field is immutable` for the `<app>-flyway-init` Job | Kubernetes does not allow a change to the Pod template of an existing Job | Delete the old Job before you apply. See [patterns.md](./patterns.md#pattern-run-a-database-migration-before-the-rollout) |
| Requests are cut off after 10 seconds during a rollout, although `quarkus.shutdown.timeout` is longer | The generated manifests set `terminationGracePeriodSeconds: 10` | Raise the grace period. See [patterns.md](./patterns.md#pattern-roll-out-without-dropped-requests) |
| The Job container of an init task ignores `quarkus.kubernetes.image-pull-policy` | The generated Job container has no `imagePullPolicy`. Kubernetes then sets `IfNotPresent` for a tag other than `latest` | Use a new tag for each build (`quarkus.container-image.tag`), so the new image is pulled |
| A rebuilt image with the same tag does not reach the cluster | `minikube.yml` sets `IfNotPresent`, and a fixed tag such as `1.0.0-SNAPSHOT` does not change between builds, so the node keeps the cached image. A restart does not pull with `IfNotPresent` either | Give each build a new tag (`quarkus.container-image.tag`) and apply the manifest again |
| The probes fail with connection refused on port `9000` | `quarkus.management.enabled=true` moves the generated probes to the management port, but `quarkus.smallrye-health.management.enabled=false` keeps health on port `8080` | Set `quarkus.kubernetes.liveness-probe.http-action-port=8080`, and the same for `readiness-probe` and `startup-probe` |
| A CronJob or Job Pod never completes, and later runs are skipped | The application has no command entry point, so Quarkus keeps running after startup and the Pod never exits | Add a `@QuarkusMain` class that implements `QuarkusApplication` and returns from `run` (see [patterns.md](./patterns.md)) |
| A value from `quarkus.kubernetes.env.vars` is readable in `target/kubernetes/*.yml` | `env.vars` writes the value, and a `${...}` expression is resolved at build time, into the YAML as plain text | Use `quarkus.kubernetes.env.mapping.<NAME>.from-secret` and `with-key` for a secret value |
| Keys of a Secret are missing from the container | The same Secret is in `env.secrets` and in a `mapping.*.from-secret`, and Quarkus drops its `envFrom` | Remove the Secret from `env.secrets` and keep the `mapping`, or list the other keys in a second Secret in `env.secrets` |
| `port: null` in `knative.yml` | Knative requires httpGet probes without a numeric port | Expected. Do not set probe ports for Knative |
| The Deployment has a `startupProbe` you did not configure | Quarkus generates `liveness`, `readiness`, and `startup` probes from the health extension | Tune `quarkus.kubernetes.startup-probe.*` |
| Custom RBAC removed the `view` permissions | `quarkus-kubernetes-client` adds the RoleBinding to `view` only when no Role, ClusterRole, or RoleBinding is configured under `quarkus.kubernetes.rbac.*` | Bind every permission the application uses through `rbac.role-bindings` |
| Registry password is readable in `target/kubernetes/*.yml` | `generate-image-pull-secret` writes the credentials into a base64 `.dockerconfigjson` Secret in the output | Create the pull Secret with `kubectl` and reference it with `image-pull-secrets` |

## Runtime config from ConfigMaps and Secrets

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `Failed to load config value ... for: <key>` for a key that exists in a Secret | `quarkus.kubernetes-config.secrets.enabled` was not set at build time, so Secret sources are not registered | Set `secrets.enabled=true` in the build environment or profile that packages the application |
| `ConfigMap 'x' not found in namespace 'y'` and the application does not start | `fail-on-missing-config` defaults to `true` | Create the ConfigMap in the namespace, or set `quarkus.kubernetes-config.fail-on-missing-config=false` |
| `Unable to obtain configuration for ConfigMap objects` in tests | The test profile enables the source but no ConfigMap exists in the mock server | Use a profile that sets `fail-on-missing-config=false`, or expect the ConfigMap in the mock server |
| `Forbidden` when reading a Secret | The generated `view` binding does not cover Secrets | Set `quarkus.kubernetes-config.secrets.enabled=true` at build time, which generates a Role and a RoleBinding for Secrets |
| Secret value overrides the ConfigMap value unexpectedly | Secrets have higher priority than ConfigMaps (ordinal 285 to 299 against 270 to 284) | Remove the key from one of the sources, or reorder `secrets` and `config-maps` |
| A key set in `application.properties` is ignored | ConfigMap and Secret values, and environment variables, take priority over `application.properties` | Use an environment variable or the ConfigMap as the single source of the key |

## Kubernetes client and tests

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Dev Services for Kubernetes does not start | A kubeconfig is found, or `api-server-url` is set | Set `quarkus.kubernetes-client.devservices.override-kubeconfig=true`, or unset the URL |
| Dev Services for Kubernetes does not start in tests | `quarkus-test-kubernetes-client` is on the classpath | Expected. Use the mock server in tests |
| Log warns `A running container runtime is required for Dev Services to work` and no cluster starts | No Docker or Podman is running | Start a container runtime |
| Watcher fails at native runtime | The watcher is a generic class such as `ResourceWatcher<T extends HasMetadata>`, so the model class is not known at build time | Give the model class in the class declaration: `class PodWatcher implements Watcher<Pod>` |

## See Also

- [api.md](./api.md) - Extensions and runtime APIs behind these symptoms
- [configuration.md](./configuration.md) - Property names and defaults
- [patterns.md](./patterns.md) - Working recipes
