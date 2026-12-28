# Quarkus Packaging Containers Configuration Reference

Use this file for high-value container image properties in Quarkus.

## Core image properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.container-image.build` | - | The build should also produce a container image |
| `quarkus.container-image.push` | - | The image should be pushed during the build. Without a registry, pushes go to `docker.io` |
| `quarkus.container-image.builder` | - | More than one container-image extension is present (required in that case) or you want explicit selection |
| `quarkus.container-image.registry` | - | Images should be pushed to a registry other than `docker.io` |
| `quarkus.container-image.group` | Lowercased OS `user.name` | Set it in CI. Unset, the repository path depends on the build machine's user, for example `gitlab-runner/orders-service` |
| `quarkus.container-image.name` | `${quarkus.application.name:unset}` | The image name should differ from the application name |
| `quarkus.container-image.tag` | - | The main tag should be explicit. Unset: the application version |
| `quarkus.container-image.additional-tags` | - | The same image should also be published as `latest`, `stable`, or similar |
| `quarkus.container-image.image` | - | You want to set the full image reference in one property. It overrides `group`, `name`, `registry`, and `tag`. `additional-tags` still apply |
| `quarkus.container-image.username` | - | Registry authentication should be provided through Quarkus |
| `quarkus.container-image.password` | - | Registry password. Pass it as `QUARKUS_CONTAINER_IMAGE_PASSWORD`, not in a committed file |
| `quarkus.container-image.insecure` | `false` | The target registry is insecure and you accept that tradeoff |
| `quarkus.container-image.labels."name"` | - | OCI labels or metadata should be attached to the image |
| `quarkus.container-image.aot-image-suffix` | `-aot` | AOT-enhanced images get this suffix. An empty value rebuilds the original image name instead (see `patterns.md`) |

## Builder selection

```properties
quarkus.container-image.builder=jib
```

Supported builder values in this module's scope:

- `jib`
- `docker`
- `podman`
- `openshift`
- `buildpack`

Set this whenever multiple container-image extensions are present. Quarkus fails the build otherwise.

## Jib properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.jib.base-jvm-image` | - | The JVM runtime image must be pinned or replaced. Unset: Quarkus picks a UBI OpenJDK runtime image from the compiled Java version |
| `quarkus.jib.base-native-image` | `quay.io/quarkus/ubi9-quarkus-micro-image:2.0` | Native runtime image should be customized |
| `quarkus.jib.base-registry-username` | - | The base image is pulled from a registry that needs login |
| `quarkus.jib.base-registry-password` | - | Password for the base image registry. Pass it as an environment variable |
| `quarkus.jib.jvm-entrypoint` | - | You need a fully custom JVM entrypoint. `INHERIT` keeps the base image entrypoint |
| `quarkus.jib.native-entrypoint` | - | You need a fully custom native entrypoint. `INHERIT` keeps the base image entrypoint |
| `quarkus.jib.jvm-arguments` | `-Djava.util.logging.manager=org.jboss.logmanager.LogManager` | You want to replace the default JVM flags. Used by the generated entrypoint and by `INHERIT` |
| `quarkus.jib.jvm-additional-arguments` | - | Extra JVM flags should be appended to `jvm-arguments` |
| `quarkus.jib.native-arguments` | - | Startup arguments for the native binary |
| `quarkus.jib.environment-variables."name"` | - | Environment variables should be baked into the image |
| `quarkus.jib.platforms` | - | A JVM image manifest should target more than one platform |
| `quarkus.jib.working-directory` | `/home/jboss` | The base image layout or a custom entrypoint needs a different workdir. See the layout note |
| `quarkus.jib.user` | - | The image should run as a user other than the base image default |

Layout note:

- JVM images (`fast-jar`, `mutable-jar`, `aot-jar`): Jib copies the application to `quarkus.jib.working-directory`, so `quarkus-run.jar` lives there. The default is `/home/jboss`, not `/work`.
- Native images: Jib copies the binary to `/work/application` and uses `/work` as the working directory. This path is fixed.
- `legacy-jar` and `uber-jar`: the application goes under `/app`. Quarkus sets no working directory, so the base image's working directory applies (`/home/default` on the default UBI 9 OpenJDK image). Use absolute `/app` paths in a custom entrypoint.

## Docker properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.docker.dockerfile-jvm-path` | `src/main/docker/Dockerfile.jvm` | The JVM Dockerfile lives elsewhere. Unset with `legacy-jar`: `Dockerfile.legacy-jar` is read from the same directory |
| `quarkus.docker.dockerfile-native-path` | `src/main/docker/Dockerfile.native` | The native Dockerfile lives elsewhere |
| `quarkus.docker.build-args."name"` | - | Build args should flow into `docker build` |
| `quarkus.docker.additional-args` | - | Extra runtime-specific flags are needed |
| `quarkus.docker.executable-name` | - | Docker-compatible runtime detection must be overridden |
| `quarkus.docker.buildx.platform` | - | Docker buildx should target one or more platforms |
| `quarkus.docker.buildx.progress` | - | CI logs should show plain buildx output (`plain`). Setting it forces buildx |

## Podman properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.podman.dockerfile-jvm-path` | `src/main/docker/Dockerfile.jvm` | Podman should use a different JVM Dockerfile |
| `quarkus.podman.dockerfile-native-path` | `src/main/docker/Dockerfile.native` | Podman should use a different native Dockerfile |
| `quarkus.podman.build-args."name"` | - | Build args should flow into `podman build` |
| `quarkus.podman.executable-name` | - | The podman binary name or path must be overridden |
| `quarkus.podman.platform` | - | Podman should build for one or more platforms |
| `quarkus.podman.tls-verify` | `true` | Registry TLS verification must be relaxed (for example, a registry with a self-signed certificate) |

## OpenShift properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.openshift.build-strategy` | `binary` | You need to switch between OpenShift binary and Docker strategies |
| `quarkus.openshift.base-jvm-image` | Quarkus-selected UBI builder image (by Java target) | The cluster-side JVM builder image must change |
| `quarkus.openshift.base-native-image` | `quay.io/quarkus/ubi9-quarkus-native-binary-s2i:2.0` | The cluster-side native builder image must change |
| `quarkus.openshift.jvm-dockerfile` | `src/main/docker/Dockerfile.jvm` | OpenShift should build from a custom JVM Dockerfile |
| `quarkus.openshift.native-dockerfile` | `src/main/docker/Dockerfile.native` | OpenShift should build from a custom native Dockerfile |
| `quarkus.openshift.build-timeout` | `5M` | Cluster builds need more time |
| `quarkus.openshift.image-push-secret` | - | OpenShift should push to an external registry |

## Buildpack properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.buildpack.jvm-builder-image` | `docker.io/paketobuildpacks/ubi-9-builder` | JVM images should use a specific builder |
| `quarkus.buildpack.native-builder-image` | - | Native packaging needs a native-capable builder. Set it explicitly |
| `quarkus.buildpack.run-image` | - | The runtime image must be pinned. Unset: the builder decides |
| `quarkus.buildpack.use-daemon` | `true` | Set `false` to write layers straight to a registry. That needs registry credentials |
| `quarkus.buildpack.registry-user."registry-host"` | - | Registry login for the push |
| `quarkus.buildpack.registry-password."registry-host"` | - | Registry password for the push. Pass it as an environment variable |
| `quarkus.buildpack.docker-host` | - | Automatic `DOCKER_HOST` detection picks the wrong socket |

Avoid keeping `quarkus.container-image.build=true` permanently in properties with buildpacks unless that nesting behavior is intentional.

## Base image guidance

For JVM packaging:

- Jib and OpenShift default to Quarkus-selected UBI OpenJDK images that follow the application's Java target.
- Docker and Podman use whatever the chosen Dockerfile declares.

For native packaging:

- Default to `quay.io/quarkus/ubi9-quarkus-micro-image:2.0` for small runtime images.
- Use `registry.access.redhat.com/ubi9/ubi-minimal` when the runtime image needs package installation or more shell-level utilities.
- If the native binary needs extra shared libraries, solve that in the Dockerfile or by choosing a less minimal base image.
- A native executable built with the default UBI 9 builder image needs a UBI 9 runtime base. See `gotchas.md`.

## Multi-platform settings

Use one platform property family per builder:

```properties
quarkus.docker.buildx.platform=linux/amd64,linux/arm64
quarkus.podman.platform=linux/amd64,linux/arm64
quarkus.jib.platforms=linux/amd64,linux/arm64
```

Important limits:

- Jib multi-platform support applies to JVM images, not native cross-compilation.
- Docker buildx multi-platform builds are normally push-oriented.
- Multi-platform base images must themselves publish all requested platforms.

## Podman environment note

On Linux rootless setups, enable the user socket and point Quarkus and related tooling at it:

```bash
systemctl --user enable podman.socket --now
export DOCKER_HOST=unix://$(podman info --format '{{.Host.RemoteSocket.Path}}')
```

This matters even when using Docker-compatible APIs against Podman.

## See Also

- [./patterns.md](./patterns.md) - Recommended property combinations by builder and deployment style
- [./gotchas.md](./gotchas.md) - Platform, registry, and layout caveats behind these settings
- [../configuration/README.md](../configuration/README.md) - Broader configuration and profile organization guidance
