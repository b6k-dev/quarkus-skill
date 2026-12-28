# Quarkus Packaging Containers Usage Patterns

Use these patterns for repeatable container packaging workflows in Quarkus.

## Pattern: Choose the lightest viable builder

When to use:

- You are starting container packaging for a service and need a default.

Use the builder chooser in [README.md](./README.md#builder-chooser).

- JVM service in normal CI: start with `jib`.
- Custom OS package or filesystem setup required: switch to `docker` or `podman`.

## Pattern: Build a JVM image with Jib for fast iterative pushes

When to use:

- The app runs on the JVM and CI should push efficiently with stable dependency layers.

Setup:

```properties
quarkus.container-image.builder=jib
quarkus.container-image.registry=ghcr.io
quarkus.container-image.group=acme
quarkus.container-image.name=orders-service
quarkus.container-image.tag=${quarkus.application.version}
```

Jib puts dependencies in their own layers, so small code changes push fewer bytes. With `quarkus.container-image.push=true`, Jib pushes without a Docker daemon. Without it, Jib registers the image with the local Docker daemon.

Use a Dockerfile-based builder instead when startup scripts, package installation, or OS-level customization belong in the image definition.

## Pattern: Keep Docker or Podman packaging Dockerfile-first

When to use:

- The image needs explicit OS package installation, custom users, extra copied assets, or multi-stage assembly.

Workflow:

1. Keep the Dockerfiles that project generation created: `src/main/docker/Dockerfile.jvm` and `src/main/docker/Dockerfile.native`. The build does not create them.
2. Choose `docker` or `podman` as the builder.
3. Evolve the Dockerfile for base image, package installation, copied files, and entrypoint behavior.
4. Build through Quarkus so image naming and tag properties stay centralized.

## Pattern: Package native apps with an explicit runtime-base decision

When to use:

- The service is built as a native executable and container size vs runtime convenience matters.

Recommended decision:

1. Start with the current supported Quarkus micro runtime image for a small, purpose-built runtime base. The Dockerfile is in [api.md](./api.md#native-runtime-image-example).
2. Move to a minimal-but-less-restricted base image if you need extra tools, package installation, or easier runtime library management.
3. If the native binary depends on additional shared objects, use a multi-stage Dockerfile or a less minimal base image.

## Pattern: Build a native executable straight into a container image

When to use:

- You want the native executable built in a Linux container, without GraalVM installed locally, and packaged in the same command.

Command:

```bash
./mvnw package -Dnative -Dquarkus.native.container-build=true -Dquarkus.container-image.build=true
```

Notes:

- `quarkus.native.container-build=true` builds a Linux executable in the builder image. Add it only when GraalVM is missing locally or the local OS is not Linux.
- Use `quarkus.native.remote-container-build=true` instead when the Docker daemon is remote.
- Builder image choice and native flags belong to [../native-image/README.md](../native-image/README.md).

## Pattern: Treat multi-platform builds as publish-time builds

When to use:

- You need `linux/amd64` and `linux/arm64` images from one pipeline.

Workflow:

1. Confirm the chosen base image publishes all target architectures.
2. Configure the builder-specific platform property.
3. Build and push in the same pipeline step.
4. Verify the resulting manifest in the registry, not just local image listings.

Notes:

- Docker buildx cannot load a multi-platform result into the local daemon the same way it can for a single-platform build.
- Jib multi-platform support is for JVM images only.
- Native packaging still depends on how the binary itself is produced for each target architecture.

## Pattern: Use OpenShift when the cluster owns the build

When to use:

- Source artifacts can be uploaded, but image builds must run inside OpenShift.

Setup:

```properties
quarkus.container-image.builder=openshift
quarkus.container-image.build=true
```

Notes:

- The Quarkus Kubernetes/OpenShift integration creates the needed `BuildConfig` and `ImageStream` resources.
- This is a deployment-platform pattern, not just a local packaging choice. Manifests and deployment are covered in [../kubernetes/README.md](../kubernetes/README.md).

## Pattern: Use Buildpacks for standardized platform-curated images

When to use:

- The platform team standardizes on builder and run images, and Dockerfile ownership should stay low.

Setup:

```properties
quarkus.container-image.builder=buildpack
quarkus.buildpack.jvm-builder-image=<builder-image-approved-for-your-platform>
```

Guidelines:

- Pass `quarkus.container-image.build=true` at build time instead of hardcoding it in application properties.
- Treat builder and run image selection as part of platform policy.

## Pattern: Podman as a Docker-compatible runtime with a few extra checks

When to use:

- The team runs Podman locally or in CI and wants Quarkus image builds to behave predictably.

Guidance:

1. If Docker-compatible behavior is enough, the Docker extension can still work against Podman.
2. Use the Podman extension when you need Podman-specific platform flags or Podman-specific settings.
3. On Linux rootless setups, export `DOCKER_HOST` to Podman's socket.
4. Prefer fully qualified image names to avoid short-name registry prompts in non-interactive tooling.

## Pattern: Make CI image names explicit

When to use:

- The same project builds in multiple branches, registries, or environments.

Example:

```properties
quarkus.container-image.image=${CI_REGISTRY_IMAGE}:${CI_COMMIT_REF_SLUG}
quarkus.container-image.additional-tags=latest
```

Without a tag in `image`, the main tag is `latest`. `image` overrides `tag`, so put the tag in `image`. CI sets the repository path and the project hardcodes no registry path.

## Pattern: Build an AOT-enhanced image

When to use:

- A JVM service needs faster startup in the container. The AOT cache needs a build with JDK 25 or newer, and the exact same JDK version at runtime.

Command (Maven, with the Jib, Docker, or Podman extension):

```bash
./mvnw verify -Dquarkus.package.jar.aot.enabled=true -Dquarkus.container-image.build=true -DskipITs=false
```

Steps:

1. `aot.enabled` selects the `aot-jar` layout. Training happens in the integration tests, so keep `-DskipITs=false` (projects generated by the tooling skip them by default). `package` alone writes no `app.aot`.
2. The integration tests train the AOT cache.
3. The Quarkus Maven plugin goal `quarkus:build-enhanced-artifact` runs in the `post-integration-test` phase and builds the enhanced image.
4. The result is the base image with a `-aot` suffix, for example `acme/orders-service:1.2.3-aot`. The base image is kept.

What the enhanced image contains:

- `app.aot` in the container working directory.
- `JAVA_TOOL_OPTIONS=-XX:AOTCache=app.aot`. Jib sets it as an environment variable. Docker and Podman write it into a generated `Dockerfile.aot`.

Gradle equivalent:

```bash
./gradlew build quarkusIntTest buildAotEnhancedImage -Dquarkus.package.jar.aot.enabled=true -Dquarkus.container-image.build=true
```

Training settings (phase, extra recording args, type) belong to [../packaging-jars/README.md](../packaging-jars/README.md).

## Pattern: Keep dependencies in their own Jib layer in multi-module builds

When to use:

- A Quarkus application is one module of a multi-module build, and the other modules change more often than third-party dependencies.

Command:

```bash
./mvnw package -Dquarkus.container-image.build=true -Dquarkus.bootstrap.workspace-discovery=true
```

Notes:

- Pass `quarkus.bootstrap.workspace-discovery` as a system property or build tool property. It is read too early for `application.properties`.
- This layering applies to the Jib builder only.

## See Also

- [./configuration.md](./configuration.md) - Property keys used by these workflows
- [./gotchas.md](./gotchas.md) - Failure modes to check before adopting a pattern
- [../tooling/patterns.md](../tooling/patterns.md) - CLI-oriented build and push workflows
- [../packaging-jars/README.md](../packaging-jars/README.md) - Artifact shapes and AOT cache training
- [../native-image/README.md](../native-image/README.md) - Native builds and builder images
- [../kubernetes/README.md](../kubernetes/README.md) - Manifests and deployment
