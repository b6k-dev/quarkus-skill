# Native and Packaging Routing

Use this file when a packaging-related request is still ambiguous and you need to route to the right leaf reference quickly.

## Route to `native-image`

Start with `native-image` when the main issue is one of these:

- Build or test commands using `-Dnative`, `quarkus.native.enabled`, or builder images
- Reflection, resources, proxies, `@RegisterForReflection`, or class-initialization failures
- Native-only SSL, trust store, heap, GC, diagnostics, or runtime differences from JVM mode
- Native executable validation with `@QuarkusIntegrationTest`

Typical prompts:

- "Why does my Quarkus app fail only in native mode?"
- "How do I include resources or reflection metadata in the native build?"
- "Should I build native locally or in a container?"

## Route to `packaging-jars`

Start with `packaging-jars` when the main issue is artifact shape rather than native compilation:

- Choosing between `fast-jar`, `uber-jar`, `mutable-jar`, `aot-jar`, or `legacy-jar`
- AOT cache generation (`quarkus.package.jar.aot.*`, `app.aot`, AppCDS) and the `aot-jar` layout
- jlink runtime images (`quarkus-jlink`, experimental, not for web applications)
- Tree shaking (`quarkus.package.jar.tree-shake.*`) and SBOM generation (`quarkus-cyclonedx`)
- Understanding `quarkus-app/` layout and what must be shipped together
- Runner JAR naming, output directory customization, or optional dependency filtering
- Re-augmentation and mutable-jar operational tradeoffs

Typical prompts:

- "Should I ship `fast-jar` or `uber-jar`?"
- "Why does `java -jar target/quarkus-app/quarkus-run.jar` fail after copying only one file?"
- "When do I need `mutable-jar`?"
- "How do I generate an AOT cache for a JVM build?"
- "Can I ship a jlink image instead of a JAR?"

## Route to `kubernetes`

Start with `kubernetes` when the output is a deployment description rather than an artifact:

- Kubernetes or OpenShift manifests, Deployments, Services, Routes, or init tasks
- Kubernetes or OpenShift client and config usage
- Deploying the image produced by a container builder

Typical prompts:

- "How do I generate a Deployment for my image?"
- "Where do I set the OpenShift route host?"

## Route to `packaging-containers`

Start with `packaging-containers` when the main issue is image construction or publishing:

- Choosing Jib vs Docker vs Podman vs OpenShift vs Buildpacks
- Registry naming, tagging, pushing, and multi-platform build behavior
- Dockerfile-based packaging, base image selection, or native runtime base images
- Image entrypoint/layout issues caused by `fast-jar`, `uber-jar`, or native outputs

Typical prompts:

- "Which Quarkus container-image extension should I use?"
- "How do I build and push a multi-arch image?"
- "What base image should I use for a native executable?"

## Route to `tooling` instead

Use `tooling` instead of this area when the packaging choice is already known and the user mostly needs:

- CLI vs Maven vs Gradle command equivalents
- Project creation, extension management, or dev-mode commands
- General build automation guidance that is not packaging-specific

## Mixed Requests

- If the request starts with native compilation and ends with containerizing the native binary, start in `native-image`, then cross-link to `packaging-containers`.
- If the request starts with `mutable-jar` or re-augmentation and later mentions Docker, start in `packaging-jars`, then cross-link to `packaging-containers`.
- An AOT-enhanced container image needs both: training and the `aot-jar` layout in `packaging-jars`, the image build in `packaging-containers`.
- If the request starts with a container image and ends with a Kubernetes deployment, start in `packaging-containers`, then cross-link to `kubernetes`.
- If the request is "what should I choose?", keep the first answer decision-oriented and avoid dumping all three modules at once.
