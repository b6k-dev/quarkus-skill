# Quarkus Packaging Containers Gotchas

Common container packaging pitfalls, symptoms, and fixes.

## Builder selection and extension mixing

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Build fails because multiple container-image extensions are present | Quarkus cannot infer which builder to use | Remove unused extensions or set `quarkus.container-image.builder` explicitly |

## Image naming and push surprises

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Image is pushed to Docker Hub unexpectedly | `quarkus.container-image.push=true` was set without `quarkus.container-image.registry` | Set the registry explicitly for any non-Docker-Hub workflow |
| `group`, `name`, or `tag` changes seem ignored | `quarkus.container-image.image` is also set | Use either the full image property or the decomposed properties, not both |
| Push fails in CI with auth errors | Registry credentials were not provided in the builder-specific environment | Supply `username` and `password`, or use `quarkus image push --registry-password-stdin` |
| Jib build fails when no Docker daemon runs, or the image appears in `docker images` | With Jib and no push, the image is registered with the local Docker daemon | Set `quarkus.container-image.push=true` to push directly, or make a Docker daemon available |

## Multi-platform caveats

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Docker buildx multi-platform build does not appear in `docker images` | Multi-platform buildx outputs are not loaded into the local daemon like single-platform builds | Push directly as part of the build and inspect the registry manifest instead |
| Jib multi-platform build fails for native packaging expectations | Jib platform manifests do not solve native cross-compilation | Build native binaries per target architecture and package them intentionally |
| Multi-platform build fails before packaging completes | The selected base image does not publish all requested architectures | Choose a manifest-list base image that includes every target platform |

## Docker and Podman build failures

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `Unable to find root of Dockerfile files. Consider adding 'src/main/docker/'` | The project has no `src/main/docker` directory | Create the Dockerfiles, or set `quarkus.docker.dockerfile-jvm-path` (or the Podman equivalent) to an existing file |
| `Unable to find Dockerfile Dockerfile.jvm in ...` | `src/main/docker` exists but has no file with that name. `legacy-jar` looks for `Dockerfile.legacy-jar` | Add the file, or set the dockerfile path property |
| `The project is built with Java 17 or higher, but the selected Dockerfile ... is using a lower Java version` | The `FROM` image in the Dockerfile is older than Java 17. Quarkus checks only the Red Hat images `openjdk-*-runtime` and `ubi-minimal`; with other old images, the container fails with `UnsupportedClassVersionError` | Change the base image to a Java 17+ image that matches the build |
| Image is missing from `docker images` after setting `quarkus.docker.buildx.progress` or `output` | These settings switch to `docker buildx build`. Quarkus adds `--load` only when `buildx.platform` names exactly one platform, and a builder with the `docker-container` driver then keeps the result in its cache | Also set `quarkus.docker.buildx.platform` to one platform, or push the image as part of the build |

## Layout and entrypoint mismatches

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| The Docker or Podman build of an uber-jar fails at `COPY target/quarkus-app/...` | The build uses `Dockerfile.jvm`, which expects the `fast-jar` layout | Use `fast-jar` for images. For an uber-jar, copy `Dockerfile.legacy-jar`, remove the `target/lib` line, and set `quarkus.docker.dockerfile-jvm-path` to the new file |
| Custom Jib entrypoint cannot find `quarkus-run.jar` or launch scripts | The entrypoint assumed the wrong working directory. JVM images use `quarkus.jib.working-directory` (default `/home/jboss`), native images use `/work`. `legacy-jar` and `uber-jar` set no working directory and inherit the base image's (`/home/default` on the default UBI 9 OpenJDK image), with the application under `/app` | Match fast-jar and native entrypoints to their working directory. For `legacy-jar` and `uber-jar`, use absolute `/app` paths |
| Default JVM flags such as the JBoss log manager disappear after setting Jib arguments | `quarkus.jib.jvm-arguments` replaces the default list | Use `quarkus.jib.jvm-additional-arguments` to add flags |
| Container starts but is unreachable | The process is not binding to container-facing interfaces | For native images, keep `-Dquarkus.http.host=0.0.0.0` in the container entrypoint or equivalent runtime args |
| Supporting modules do not get their own Jib layer | `quarkus.bootstrap.workspace-discovery` was set in `application.properties`, which is read too late | Pass it as a system property or build tool property |

## Base image tradeoffs

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Native container is small but missing runtime libraries or utilities | `ubi9-quarkus-micro-image` is intentionally minimal | Add required libraries in a multi-stage Dockerfile or move to `ubi9-minimal` |
| Native executable will not run in a UBI 8 base image | The default builder image is UBI 9, so the binary needs UBI 9 libraries | Use a UBI 9 runtime base, or set `quarkus.native.builder-image` to a UBI 8 builder image |
| JVM image works locally but not after Java target changes | The builder default base image changed with the application's Java level | Pin `base-jvm-image` when the runtime image must stay stable across upgrades |

## AOT-enhanced images

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| No `-aot` image is produced | AOT training did not run. `package` alone writes no `app.aot` (the default phase trains in integration tests), or container image build is off | Run `verify` with `-DskipITs=false` and `quarkus.container-image.build=true` |
| The enhanced image runs but the AOT cache is not used | The JDK in the runtime image differs from the JDK that trained the cache | Use the same JDK version for build and runtime. Check with `-Xlog:aot` |
| Jib AOT image is only in the local Docker daemon, not in the registry | Without `quarkus.container-image.push=true`, Jib writes the enhanced image to the Docker daemon | Enable push, or push the image yourself |
| The original image was overwritten | `quarkus.container-image.aot-image-suffix` is empty, so the AOT image reuses the original name | Keep the default `-aot` suffix unless overwriting is intended |

## Podman-specific environment issues

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Quarkus or related container tooling cannot reach Podman on Linux | `DOCKER_HOST` is not pointed at Podman's user socket | Export `DOCKER_HOST=unix://$(podman info --format '{{.Host.RemoteSocket.Path}}')` |
| Non-interactive pulls stall or fail when using short image names with Podman | Podman prompts for registry resolution | Prefer fully qualified image names. For Testcontainers or Dev Services, set `short-name-mode="disabled"` in `/etc/containers/registries.conf` |

## Buildpack-specific caveat

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Buildpack build recursively triggers during packaging flows | `quarkus.container-image.build=true` is baked into normal project properties | Pass build enablement at command time unless always-on behavior is truly intended |

## See Also

- [./configuration.md](./configuration.md) - The exact properties behind these behaviors
- [./patterns.md](./patterns.md) - Safer builder-selection and CI packaging workflows
- [../tooling/gotchas.md](../tooling/gotchas.md) - CLI-side image and push command pitfalls
