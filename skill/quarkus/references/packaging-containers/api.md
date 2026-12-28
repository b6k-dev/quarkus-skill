# Quarkus Packaging Containers API Reference

Use this file for container-image extension entry points, image build commands, and short examples.

## Extension IDs

Add exactly one of these unless you intentionally need more than one available and will select via configuration:

```text
quarkus-container-image-jib
quarkus-container-image-docker
quarkus-container-image-podman
quarkus-container-image-openshift
quarkus-container-image-buildpack
```

CLI example:

```bash
quarkus ext add quarkus-container-image-jib
```

Build tool equivalents:

```bash
./mvnw quarkus:add-extension -Dextensions='quarkus-container-image-jib'
./gradlew addExtension --extensions='quarkus-container-image-jib'
```

## Generic build trigger

Quarkus performs container packaging when image build or push is enabled.

```properties
quarkus.container-image.build=true
```

The same for one build:

```bash
quarkus image build
./mvnw package -Dquarkus.container-image.build=true
./gradlew build -Dquarkus.container-image.build=true
```

## Generic push trigger

```properties
quarkus.container-image.push=true
```

With no registry configured, pushes default to `docker.io`.

## Full image naming

Use the decomposed form when CI assembles names from separate inputs:

```properties
quarkus.container-image.registry=ghcr.io
quarkus.container-image.group=acme-platform
quarkus.container-image.name=orders-service
quarkus.container-image.tag=1.2.3
quarkus.container-image.additional-tags=latest,stable
```

Use the full form when the registry path is already known:

```properties
quarkus.container-image.image=ghcr.io/acme-platform/orders-service:1.2.3
```

`quarkus.container-image.image` overrides the decomposed properties.

## Quarkus CLI image commands

```bash
quarkus image build
quarkus image build jib
quarkus image build docker
quarkus image build buildpack --builder-image <your builder image>
quarkus image push --registry=ghcr.io --registry-username=<user> --registry-password-stdin
```

Use CLI commands when you want container packaging without permanently changing project extensions.

## Jib examples

Jib is property-driven and does not rely on Dockerfiles for the application image layout.

```properties
quarkus.container-image.builder=jib
quarkus.jib.base-jvm-image=<supported-jvm-runtime-image>
quarkus.jib.base-native-image=<supported-native-runtime-image>
```

Jib copies extra files from:

```text
src/main/jib
```

## Docker and Podman examples

Docker-style builders use Dockerfiles, by default:

```text
src/main/docker/Dockerfile.jvm
src/main/docker/Dockerfile.native
```

Project generation creates these files. The image build does not: a missing Dockerfile fails the build. A `legacy-jar` build reads `src/main/docker/Dockerfile.legacy-jar` when `quarkus.docker.dockerfile-jvm-path` is unset.

Use another file:

```properties
quarkus.container-image.builder=docker
quarkus.docker.dockerfile-jvm-path=src/main/docker/Dockerfile.hardened
```

Podman uses the same keys with the `quarkus.podman.` prefix.

## OpenShift example

```properties
quarkus.container-image.builder=openshift
```

Use this when the cluster should perform the image build.

## Buildpack example

```properties
quarkus.container-image.builder=buildpack
quarkus.buildpack.jvm-builder-image=<builder-image-supported-in-your-environment>
```

The JVM builder defaults to `docker.io/paketobuildpacks/ubi-9-builder`. For native builds, set a native-capable builder image explicitly.

## Native runtime image example

Minimal native Dockerfile that runs as a non-root user:

```dockerfile
FROM quay.io/quarkus/ubi9-quarkus-micro-image:2.0
WORKDIR /work/
RUN chown 1001:root /work && chmod g+rwX /work
COPY --chown=1001:root --chmod=0755 target/*-runner /work/application
EXPOSE 8080
USER 1001
ENTRYPOINT ["./application", "-Dquarkus.http.host=0.0.0.0"]
```

Use `registry.access.redhat.com/ubi9/ubi-minimal` instead when you need package-manager access or extra runtime utilities.

## See Also

- [./configuration.md](./configuration.md) - Property-level control for platforms, credentials, Dockerfiles, and base images
- [./patterns.md](./patterns.md) - How to choose among builders in practice
- [../tooling/api.md](../tooling/api.md) - Quarkus CLI command model and image subcommands
