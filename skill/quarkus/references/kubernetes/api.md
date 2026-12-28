# Quarkus Kubernetes API Reference

Use this file for extension choice, the generated manifest files, deployment target and kind selection, and the runtime Kubernetes client and config APIs.

## Dependencies

| Need | Artifact | Notes |
|------|----------|-------|
| Generate Kubernetes, OpenShift, and Knative manifests | `io.quarkus:quarkus-kubernetes` | Manifests are generated at build time. A cluster is needed only for `quarkus.kubernetes.deploy=true` |
| OpenShift target by default | `io.quarkus:quarkus-openshift` | Makes `openshift` the default deployment target and generates `openshift.yml`/`openshift.json` |
| Minikube target | `io.quarkus:quarkus-minikube` | Adds `minikube.yml`/`minikube.json` with a NodePort Service and `IfNotPresent` pull policy |
| Kind target | `io.quarkus:quarkus-kind` | Post-build step loads images with the `kind` CLI, so the `kind` CLI must be installed |
| Probes | `io.quarkus:quarkus-smallrye-health` | Adds liveness, readiness, and startup probes to the generated workload |
| Read ConfigMaps and Secrets at runtime | `io.quarkus:quarkus-kubernetes-config` | Runtime configuration source |
| Fabric8 client, Dev Services | `io.quarkus:quarkus-kubernetes-client` | Injects `KubernetesClient` |
| OpenShift client | `io.quarkus:quarkus-openshift-client` | Injects `OpenShiftClient`. Depends on `quarkus-kubernetes-client` |
| Mock API server in tests | `io.quarkus:quarkus-test-kubernetes-client` | `test` scope. Disables Dev Services for Kubernetes |
| Service binding | `io.quarkus:quarkus-kubernetes-service-binding` | Deprecated. Do not use in new code |

Add an extension with:

```bash
quarkus extension add kubernetes
./mvnw quarkus:add-extension -Dextensions='kubernetes'
./gradlew addExtension --extensions='kubernetes'
```

## Generated files

Manifests land in `target/kubernetes/` (override with `quarkus.kubernetes.output-directory`). Each enabled target writes a YAML and a JSON file with the same content.

| Target | Files | Enabled by |
|--------|-------|------------|
| `kubernetes` | `kubernetes.yml`, `kubernetes.json` | `quarkus-kubernetes`, when the target list is unset or contains `kubernetes` |
| `openshift` | `openshift.yml`, `openshift.json` | `quarkus-openshift`, or a target list that contains `openshift` |
| `knative` | `knative.yml`, `knative.json` | A target list that contains `knative` |
| `minikube` | `minikube.yml`, `minikube.json` | `quarkus-minikube`. Produced even when the target list names another target |

The vanilla `kubernetes` target produces a Service and a Deployment. With `quarkus-kubernetes-client` on the classpath it also produces a ServiceAccount and a RoleBinding to the cluster role `view`. The `view` ClusterRole is not generated and must already exist in the cluster.

## Deployment targets

```properties
quarkus.kubernetes.deployment-target=kubernetes,openshift
```

- The list selects which of `kubernetes`, `openshift`, and `knative` are generated. Unset means `kubernetes`.
- Minikube and Kind files do not depend on the list.
- With `quarkus.kubernetes.deploy=true`, only the first listed target is applied to the cluster.

## Deployment kinds

`quarkus.kubernetes.deployment-kind` (or `quarkus.openshift.deployment-kind`, or `quarkus.knative.deployment-kind`) selects the workload resource.

| Value | Generated resource |
|-------|--------------------|
| `Deployment` (unset) | `apps/v1` Deployment |
| `StatefulSet` | `apps/v1` StatefulSet with `serviceName` set to the application name |
| `Job` | `batch/v1` Job with `restartPolicy: OnFailure` |
| `CronJob` | `batch/v1` CronJob. Requires `quarkus.kubernetes.cron-job.schedule` |
| `DeploymentConfig` | `apps.openshift.io/v1` DeploymentConfig, OpenShift target only. An ImageStream is generated too |

```properties
quarkus.kubernetes.deployment-kind=CronJob
quarkus.kubernetes.cron-job.schedule=0 * * * *
```

## Generated YAML shape

With `quarkus-kubernetes` and `quarkus-smallrye-health`, an application named `kube-probe` produces:

- `Service` `kube-probe` with port `http` on port `80` and `targetPort: 8080`.
- `Deployment` `kube-probe` with one replica, container port `http` on `8080`, and `liveness`, `readiness`, and `startup` probes on `/q/health/live`, `/q/health/ready`, and `/q/health/started`.
- Container image `docker.io/<group>/kube-probe:1.0.0-SNAPSHOT`. The group defaults to the system user name. The image name comes from `quarkus.container-image.name`, not from `quarkus.kubernetes.name`.

Add `quarkus-kubernetes-client` and the same build also writes a `ServiceAccount` `kube-probe` and a `RoleBinding` `kube-probe-view` to ClusterRole `view`.

No `metadata.namespace` is written unless `quarkus.kubernetes.namespace` is set. `kubectl apply -n <ns>` then chooses the namespace.

## Merging hand-written manifests

Files in `src/main/kubernetes/` are merged into the generated output by file name:

| File | Merged into |
|------|-------------|
| `kubernetes.yml` or `.json` | `kubernetes.yml` and `.json` only |
| `openshift.yml` or `.json` | `openshift.*` only |
| `knative.yml` or `.json` | `knative.*` only |
| `minikube.yml` or `.json` | `minikube.*` only |
| `common.yml` or `.json` | Every generated target |

A resource with the same kind and name as a generated one is merged onto it. Existing `replicas`, labels, and `env` entries are kept. The generated image replaces the image in the file, and the generated container port is added next to the hand-written ones. Other resources in the file, such as a Secret or ConfigMap, are appended.

## Kubernetes client

Inject `KubernetesClient`. Quarkus configures it from `quarkus.kubernetes-client.*` and the kubeconfig.

```java
import java.util.List;

import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

import io.fabric8.kubernetes.client.KubernetesClient;

@Path("/pods")
public class Pods {

    private final KubernetesClient client;

    public Pods(KubernetesClient client) {
        this.client = client;
    }

    @GET
    @Path("/{namespace}")
    public List<String> names(String namespace) {
        return client.pods().inNamespace(namespace).list().getItems().stream()
                .map(pod -> pod.getMetadata().getName())
                .toList();
    }
}
```

This needs `quarkus-rest-jackson` and `quarkus-kubernetes-client`. Return selected fields instead of `Pod` objects, because a Pod contains its environment variables.

OpenShift clusters use the same settings. `quarkus-openshift-client` brings `io.fabric8:openshift-client-api`, which holds `OpenShiftClient`. Inject it in a bean:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

import io.fabric8.openshift.client.OpenShiftClient;

@ApplicationScoped
public class RouteLister {

    @Inject
    OpenShiftClient openShiftClient;
}
```

### Customization hooks

| Type | Method or annotation | Use |
|------|----------------------|-----|
| `io.quarkus.kubernetes.client.KubernetesConfigCustomizer` | `void customize(io.fabric8.kubernetes.client.Config config)` | Change the Fabric8 `Config` after Quarkus applies `quarkus.kubernetes-client.*` |
| `io.quarkus.kubernetes.client.KubernetesClientObjectMapperCustomizer` | `void customize(com.fasterxml.jackson.databind.ObjectMapper mapper)` | Change the mapper the client uses for Kubernetes model classes |
| `io.quarkus.kubernetes.client.KubernetesClientObjectMapper` | Qualifier annotation | Marks a producer that replaces the client's default `ObjectMapper` |

Use the customizer beans instead of the static `io.fabric8.kubernetes.client.utils.Serialization` helper, which is deprecated.

## Dev Services for Kubernetes

With `quarkus-kubernetes-client` on the classpath, dev and test runs start a Kubernetes API server in a container. The default flavor is `api-only`. Set `quarkus.kubernetes-client.devservices.flavor` to `kind` or `k3s` when Pods must run. Dev Services does not start when:

- `quarkus.kubernetes-client.devservices.enabled=false`.
- `quarkus.kubernetes-client.api-server-url` is set.
- A kubeconfig file is found, unless `quarkus.kubernetes-client.devservices.override-kubeconfig=true`.
- `quarkus-test-kubernetes-client` is on the classpath.

A container runtime is required. See [../dev-services/README.md](../dev-services/README.md).

## Runtime config from ConfigMaps and Secrets

Add `quarkus-kubernetes-config` and enable it in a profile that runs against a cluster:

```properties
%prod.quarkus.kubernetes-config.enabled=true
%prod.quarkus.kubernetes-config.namespace=my-namespace
%prod.quarkus.kubernetes-config.config-maps=app-cm
%prod.quarkus.kubernetes-config.secrets=app-secret
%prod.quarkus.kubernetes-config.secrets.enabled=true
```

- Each ConfigMap or Secret is a configuration source. Literal keys and `application.properties` (or YAML) files stored in them both work.
- Priority, highest first: system properties; environment variables; Secrets, later entries first; ConfigMaps, later entries first; `application.properties`.
- Source ordinals: system properties 400, environment variables 300, Secrets 285 to 299, ConfigMaps 270 to 284, `application.properties` 250. A key present in both a ConfigMap and a Secret resolves to the Secret value.
- `secrets.enabled` is a build-time property. Secret keys resolve only when it is set at build time.

## See Also

- [configuration.md](./configuration.md) - Property names, defaults, and phases
- [patterns.md](./patterns.md) - Recipes built from these APIs
- [gotchas.md](./gotchas.md) - Symptoms when these APIs are misconfigured
- [../dev-services/README.md](../dev-services/README.md) - Container runtime setup and shared containers
