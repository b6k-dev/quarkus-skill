# JAR Packaging Reference

Use this module when the task is about Quarkus JVM package shape: choosing between `fast-jar`, `uber-jar`, `mutable-jar`, `aot-jar`, or `legacy-jar`, the jlink runtime image, understanding the generated layout, or deciding how that artifact should be launched and delivered.

## Overview

Quarkus can package JVM applications into several JAR-oriented layouts and one runtime image, each with different operational tradeoffs.

- `fast-jar` is the default and the best general-purpose choice.
- `uber-jar` trades layered dependency layout for a single runnable file.
- `mutable-jar` keeps the `fast-jar` layout but adds deployment artifacts needed for re-augmentation and remote dev workflows.
- `aot-jar` keeps the `fast-jar` layout and adds a JVM startup cache. Enabling `quarkus.package.jar.aot.enabled` selects it when no jar type is set.
- `legacy-jar` is deprecated. Use it only for compatibility with scripts that expect the old layout.
- jlink (`quarkus-jlink`, experimental, JDK 25+) adds a custom Java runtime image next to the JAR. Only applications without an HTTP extension start from it.

## General guidelines

- Default to `fast-jar` unless there is a concrete distribution reason not to.
- Choose `uber-jar` only when a single-file handoff matters more than layered layout and dependency separation.
- Choose `mutable-jar` only when post-build re-augmentation or remote dev is a real requirement. Mutable jars cannot be used for native executables.
- Choose the AOT cache when JVM cold start matters and native executables are not an option. The cache file depends on the Java target (see [api.md](./api.md#aot-cache)) and only works with the JDK that wrote it.
- Use jlink only when experimental status is acceptable and the target OS and architecture are known.
- Treat `legacy-jar` as a compatibility escape hatch, not a modern default.

## Quick Routing

1. Package type commands, output shapes, runner names, re-augmentation, AOT, jlink, and SBOM commands -> `api.md`
2. Jar packaging properties and output customization -> `configuration.md`
3. How to choose a package type for real delivery workflows -> `patterns.md`
4. Common packaging mistakes, especially around mutable jars, AOT training, and launch assumptions -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Package types, commands, generated artifact layout, AOT cache, tree-shaking, jlink, and SBOM generation
- [configuration.md](./configuration.md) - High-value jar packaging properties, AOT, tree-shaking, jlink, and SBOM settings
- [patterns.md](./patterns.md) - Repeatable packaging decisions and delivery workflows
- [gotchas.md](./gotchas.md) - Common jar packaging pitfalls and recovery guidance

## See Also

- [../tooling/README.md](../tooling/README.md) - CLI, Maven, and Gradle command selection outside jar-layout decisions
- [../configuration/README.md](../configuration/README.md) - Build-time vs runtime configuration behavior that drives re-augmentation decisions
- [../native-image/README.md](../native-image/README.md) - Native executables, which are not JAR packaging
- [../packaging-containers/README.md](../packaging-containers/README.md) - Wrapping any of these outputs in a container image
