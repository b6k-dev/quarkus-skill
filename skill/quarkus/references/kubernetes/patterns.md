# Quarkus Kubernetes Patterns

Use this file for task-shaped recipes. Property names and defaults are in `configuration.md`. Generated file names and API signatures are in `api.md`.

## Pattern: Generate a deployable Deployment with probes

When to use:

- A Quarkus service must run in a cluster with health probes and a Service.

Example:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-kubernetes</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-smallrye-health</artifactId>
</dependency>
```

```properties
quarkus.kubernetes.name=todo-rest
quarkus.kubernetes.namespace=todo
quarkus.kubernetes.replicas=2
quarkus.kubernetes.resources.requests.cpu=250m
quarkus.kubernetes.resources.limits.memory=512Mi
quarkus.kubernetes.readiness-probe.initial-delay=20S
```

Run `./mvnw package`. Apply `target/kubernetes/kubernetes.yml` with `kubectl apply -f`.

## Pattern: Roll out without dropped requests

When to use:

- Running requests must finish when Kubernetes replaces a Pod.

```properties
quarkus.shutdown.delay-enabled=true
quarkus.shutdown.delay=5S
quarkus.shutdown.timeout=30S
```

During the delay, the application still answers, but the readiness check of `quarkus-smallrye-health` is down, so the Service stops sending traffic to the Pod. Then Quarkus waits for running requests until the timeout.

The generated manifests set `terminationGracePeriodSeconds: 10`, after which Kubernetes kills the Pod. No property changes this value. Set it in `src/main/kubernetes/kubernetes.yml`, longer than delay plus timeout. Quarkus merges the file into the generated Deployment of the same name:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: todo-rest
spec:
  template:
    spec:
      terminationGracePeriodSeconds: 45
```

## Pattern: Expose over HTTPS with an Ingress

When to use:

- The service must be reachable from outside the cluster with TLS.

```properties
quarkus.kubernetes.ingress.expose=true
quarkus.kubernetes.ingress.host=todo.example.com
quarkus.kubernetes.ingress.tls."todo-tls".enabled=true
quarkus.kubernetes.ingress.tls."todo-tls".hosts=todo.example.com
```

The Secret `todo-tls` must exist in the namespace and hold the certificate and key. The generated Ingress references it by name.

Behind the Ingress the application receives plain HTTP. To build correct `https` URLs, for example OIDC redirects, enable proxy address forwarding as described in [../web-http/configuration.md](../web-http/configuration.md#reverse-proxy-and-host-validation).

## Pattern: Run a database migration before the rollout

When to use:

- Flyway or Liquibase must run before the application starts, and not in every replica.

Add `quarkus-flyway` (or `quarkus-liquibase`) and enable migration at start, as described in [../data-migrations/README.md](../data-migrations/README.md). The build then generates:

- A `batch/v1` Job named `<app>-flyway-init`. It runs the application image with `QUARKUS_INIT_AND_EXIT=true` and `QUARKUS_FLYWAY_ACTIVE=true`.
- An init container `wait-for-flyway` in the Deployment. It waits for that Job.
- The application container with `QUARKUS_FLYWAY_ACTIVE=false`.
- A Role `view-jobs` with `get` on `batch` `jobs`, and a RoleBinding to the ServiceAccount.

`<app>` is `quarkus.application.name`. Leave `quarkus.kubernetes.name` unset, so that it has the same value. With another value, the init container waits for a Job that does not exist, and the Pods never start. To rename the resources, change `quarkus.application.name`.

Kubernetes does not allow a change to the Pod template of an existing Job, so applying the next version fails with `field is immutable`. With an unchanged image tag, the finished Job does not run again. Delete the old Job before each rollout:

```bash
kubectl delete job todo-rest-flyway-init --ignore-not-found
kubectl apply -f target/kubernetes/kubernetes.yml
```

If the Pods run under your own ServiceAccount, also bind the generated Role to it. Otherwise the init container cannot read the Job, and the Pods never start:

```properties
quarkus.kubernetes.service-account=todo-runner
quarkus.kubernetes.rbac.role-bindings.wait-for-migration.role-name=view-jobs
```

To skip the generated init task for one extension:

```properties
quarkus.kubernetes.init-tasks.flyway.enabled=false
```

With another `quarkus.kubernetes.name`, this key has no effect. Use `quarkus.kubernetes.init-task-defaults.enabled=false` then.

## Pattern: Run the application as a CronJob

When to use:

- A periodic batch command runs the same image.

The application needs a command entry point. Without one, Quarkus keeps running until it is stopped, so the Pod never exits. The Job then never completes, and `concurrency-policy=forbid` skips every later run.

```java
package org.acme;

import io.quarkus.runtime.QuarkusApplication;
import io.quarkus.runtime.annotations.QuarkusMain;

@QuarkusMain
public class DailyJob implements QuarkusApplication {

    @Override
    public int run(String... args) {
        // batch work; args holds the values of quarkus.kubernetes.arguments
        return 0;
    }
}
```

```properties
quarkus.kubernetes.deployment-kind=CronJob
quarkus.kubernetes.cron-job.schedule=0 2 * * *
quarkus.kubernetes.cron-job.concurrency-policy=forbid
quarkus.kubernetes.arguments=--daily
```

With Flyway or Liquibase, the CronJob also gets the init container that waits for the [migration Job](#pattern-run-a-database-migration-before-the-rollout).

## Pattern: Feed Secret values into environment variables

When to use:

- A password or key must reach the application as an environment variable, while the value stays in the cluster.

```properties
quarkus.kubernetes.env.mapping.DB_PASSWORD.from-secret=todo-db
quarkus.kubernetes.env.mapping.DB_PASSWORD.with-key=password
quarkus.kubernetes.env.configmaps=todo-app-config
```

The application reads `${DB_PASSWORD}` as usual. Do not place the password itself in `application.properties`.

## Pattern: Mount application configuration from a Secret or ConfigMap

When to use:

- The application should read a whole `application.properties` stored in the cluster, and no runtime API call is wanted.

```properties
quarkus.kubernetes.app-secret=todo-app-secret
```

This adds the Secret as a volume at `/mnt/app-secret` and sets `SMALLRYE_CONFIG_LOCATIONS` for the container. Use `quarkus.kubernetes.app-config-map` for a ConfigMap. Use this or the runtime source in `api.md`, not both for the same keys.

## Pattern: Give the application more rights on the API server

When to use:

- Code uses `KubernetesClient` for something that the default `view` role does not allow, such as starting a Job.

```properties
quarkus.kubernetes.rbac.roles.job-starter.policy-rules.0.api-groups=batch
quarkus.kubernetes.rbac.roles.job-starter.policy-rules.0.resources=jobs
quarkus.kubernetes.rbac.roles.job-starter.policy-rules.0.verbs=get,list,create
quarkus.kubernetes.rbac.role-bindings.job-starter-binding.role-name=job-starter
```

The build generates the Role, the ServiceAccount of the application, and a RoleBinding between them. Set `role-bindings.<name>.subjects.*` only to bind another subject.

Once custom RBAC is defined, the default `view` RoleBinding is not generated. List every permission the application needs.

## Pattern: Minikube or local cluster deployment

When to use:

- The image is built into the local cluster and exposed as a NodePort.

Add `quarkus-minikube`. The build produces `minikube.yml` and `minikube.json` with `IfNotPresent` pulls and a NodePort Service. Apply them to Minikube:

```bash
eval $(minikube -p minikube docker-env)
./mvnw package
kubectl apply -f target/kubernetes/minikube.yml
minikube service list
```

Use `quarkus.kubernetes.node-port` to fix the port. Without it, a port is chosen automatically.

## Pattern: OpenShift Route

When to use:

- The application runs on OpenShift and must be reachable through a Route.

Add `quarkus-openshift`, or set `quarkus.kubernetes.deployment-target=openshift` with `quarkus-kubernetes`:

```properties
quarkus.openshift.route.expose=true
quarkus.openshift.route.target-port=http
quarkus.openshift.route.tls.termination=edge
```

The build writes `openshift.yml`, which contains the Route. Apply it with `oc apply -f target/kubernetes/openshift.yml`. To generate a `DeploymentConfig` instead of a Deployment in `openshift.yml`, set `quarkus.openshift.deployment-kind=DeploymentConfig`.

## Pattern: Knative service

When to use:

- The application should scale to zero as a Knative service.

```properties
quarkus.kubernetes.deployment-target=knative
```

The build writes `knative.yml` with a `serving.knative.dev/v1` Service. Knative probes carry `port: null` by design, so do not set probe ports for them.

## Pattern: GitOps-friendly output

When to use:

- A GitOps controller applies the generated files and must not see a diff on every build.

```properties
quarkus.kubernetes.idempotent=true
quarkus.kubernetes.output-directory=deploy/kubernetes
```

The output directory is relative to the project. Commit the generated files there.

## Pattern: Scrape metrics with Prometheus

When to use:

- A Prometheus server scrapes the application.

Add `quarkus-micrometer-registry-prometheus`. The generated Deployment and Service get `prometheus.io/scrape`, `prometheus.io/path` (`/q/metrics`), `prometheus.io/port`, and `prometheus.io/scheme` annotations. A `ServiceMonitor` is generated for the Prometheus Operator. Set `quarkus.kubernetes.prometheus.generate-service-monitor=false` when the operator is not installed.

## Pattern: Debug a running Pod

When to use:

- A remote JDWP debugger must attach to a Pod.

```properties
quarkus.kubernetes.remote-debug.enabled=true
```

The Pod starts the JVM with `JAVA_TOOL_OPTIONS=-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5005`. Forward the port and attach the IDE:

```bash
kubectl port-forward svc/todo-rest 5005:5005
```

## Pattern: Test code that calls the Kubernetes API

When to use:

- A test must exercise a REST resource that uses `KubernetesClient`, without a cluster.

Dependencies: `quarkus-test-kubernetes-client` (test scope), `quarkus-junit` (test scope), and `io.rest-assured:rest-assured` (test scope).

The `Pods` resource from [api.md](./api.md#kubernetes-client) is the code under test. In CRUD mode, the default, the mock server stores objects created through the client:

```java
import static org.hamcrest.Matchers.contains;

import jakarta.inject.Inject;

import org.junit.jupiter.api.Test;

import io.fabric8.kubernetes.api.model.PodBuilder;
import io.fabric8.kubernetes.client.KubernetesClient;
import io.quarkus.test.junit.QuarkusTest;
import io.quarkus.test.kubernetes.client.WithKubernetesTestServer;
import io.restassured.RestAssured;

@QuarkusTest
@WithKubernetesTestServer
class PodsTest {

    @Inject
    KubernetesClient client;

    @Test
    void listsPodNames() {
        String namespace = "test";
        String podName = "pod1";

        client.pods()
                .resource(new PodBuilder()
                        .withNewMetadata()
                        .withName(podName)
                        .withNamespace(namespace)
                        .endMetadata()
                        .build())
                .create();

        RestAssured.when()
                .get("/pods/" + namespace)
                .then()
                .statusCode(200)
                .body("$", contains(podName));
    }
}
```

To return fixed responses instead, for example an error status, use `@WithKubernetesTestServer(crud = false)`. Declare a field `@KubernetesTestServer KubernetesServer server` (both in `io.quarkus.test.kubernetes.client`) and call `server.expect().get().withPath("/api/v1/namespaces/test/pods").andReturn(200, podList).once()` in the test.

## See Also

- [configuration.md](./configuration.md) - Property names and defaults used above
- [api.md](./api.md) - Generated files, targets, and client APIs
- [gotchas.md](./gotchas.md) - Failures that these recipes can run into
- [../data-migrations/README.md](../data-migrations/README.md) - Migration setup behind the init task pattern
- [../command-mode/README.md](../command-mode/README.md) - Arguments and exit codes of `@QuarkusMain` applications
- [../web-http/README.md](../web-http/README.md) - Graceful shutdown and proxy settings of the HTTP server
- [../testing/README.md](../testing/README.md) - Quarkus test setup
