# Quarkus Native Image Usage Patterns

Use these patterns for repeatable native build, metadata, and runtime-tuning workflows in Quarkus.

## Pattern: Default to local native builds on matching Linux hosts

When to use:

- Developers or CI already have Mandrel or GraalVM installed.
- The produced binary runs on the same OS and architecture as the build machine.

Example:

```bash
quarkus build --native
```

This keeps the workflow simple and usually gives the fastest edit-build-debug loop.

## Pattern: Use container builds for Linux targets from non-Linux hosts

When to use:

- Developers build on macOS or Windows but deploy Linux-native binaries.
- The team wants builder-version consistency without local GraalVM installs.

Configuration:

```properties
quarkus.native.container-build=true
quarkus.native.builder-image=mandrel
```

This produces a Linux executable that may not run on the host machine, which is expected.
To build with GraalVM CE instead of Mandrel, add `-Dquarkus.native.builder-image=graalvm`.

## Pattern: Split Java compilation from native-image in CI

When to use:

- One CI stage has Java and Maven only, and a later stage has GraalVM or Mandrel.

Steps:

```bash
./mvnw clean package -Dnative -Dquarkus.native.sources-only=true
cd target/native-sources
native-image $(cat native-image.args)
```

- The first command stops before `native-image` runs and writes `native-image.args` and `graalvm.version` to `target/native-sources`. `sources-only` has no effect without `-Dnative`.
- Add `-Dquarkus.native.container-build=true` to the first command to also get `native-builder.image`, the builder image name for the second step.
- Run the second step with the GraalVM version listed in `graalvm.version`.

## Pattern: Compress the executable with UPX

When to use:

- The binary is a CLI tool or a small container image, and disk size matters more than build time and memory use.

Configuration:

```properties
quarkus.native.compression.level=5
```

- Compression runs after the native build and replaces the executable.
- Full setup, requirements, and the container path are in [configuration.md](./configuration.md#compression-with-upx).

## Pattern: Keep mutable singleton state out of static initialization

When to use:

- A singleton caches timestamps, random seeds, or environment-derived values.

Example:

```java
import jakarta.inject.Singleton;

@Singleton
class StartupClock {
    final long startedAt = System.currentTimeMillis();
}
```

Static fields and enums run at image build time unless their class is delayed. A `static final long` assigned from `System.currentTimeMillis()` returns the build-time value after every restart. CDI singletons create the value at runtime.

## Pattern: Delay runtime-sensitive class initialization

When to use:

- Native build fails with `Random/SplittableRandom` image-heap errors.
- Static initialization captures values that should change at runtime.
- Security or crypto code initializes too early.

Steps:

1. Find the class that creates the object. The first build error names the object and its field. Add the tracing flag for that type:

   ```bash
   ./mvnw package -DskipTests -Dnative \
       -Dquarkus.native.additional-build-args=--trace-object-instantiation=java.security.SecureRandom
   ```

   The trace can point to a library class that is not the real cause. Use it as a guide and read the source.

2. Prefer moving the work into the method that serves the request, so it runs at runtime. A `static` block that calls `KeyPairGenerator.initialize(...)` is a common case.
3. If the code cannot change, delay the class with `--initialize-at-run-time` (see [configuration.md](./configuration.md#additional-native-image-arguments) for escaping).
4. Add `-H:+PrintClassInitialization` to see which classes are initialized at build time.

## Pattern: Turn on reports before deep native debugging

When to use:

- You need to explain why code is reachable, why the image grew, or why analysis fails.

```bash
./mvnw package -DskipTests -Dnative -Dquarkus.native.enable-reports=true
```

- Reports are written to `target/<app>-<version>-native-image-source-jar/reports/`.
- `used_packages`, `used_classes`, and `used_methods` are text files that help compare two builds.
- `call_tree` CSV files can be imported into a graph database to query why a method is included.
- For a quick check without reports, add `--native-image-info` to `quarkus.native.additional-build-args`. It prints the target platform, toolchain, and C library.

## Pattern: Build a debug-friendly binary on purpose

When to use:

- You need `gdb`, `perf`, or source-aware backtraces.

```bash
./mvnw package -DskipTests -Dnative \
    -Dquarkus.native.debug.enabled=true \
    -Dquarkus.native.additional-build-args=-H:-OmitInlinedMethodDebugLineInfo
```

Then debug with:

```bash
gdb -ex 'directory ./target/<app>-<version>-native-image-source-jar/sources' ./target/<app>-<version>-runner
```

- The build needs more memory than a normal one. If it stops with `OutOfMemoryError: Java heap space`, raise `quarkus.native.native-image-xmx`.
- Debug symbols need `objcopy` for the separate `.debug` file. Install `binutils` if it is missing.
- `-H:-OmitInlinedMethodDebugLineInfo` keeps inlined methods in the backtrace.
- Run `mvn dependency:sources` first if you want library sources in the debugger's source cache.
- Keep this for diagnosis builds rather than every production artifact.

## Pattern: Collect JFR and dumps from a native executable

When to use:

- Production or staging needs deeper diagnostics without switching back to JVM mode.

Build with the monitoring features you plan to use:

```bash
./mvnw package -DskipTests -Dnative -Dquarkus.native.monitoring=jfr,heapdump,threaddump
```

Run with the JFR flags when you want a recording:

```bash
./target/<app>-<version>-runner -XX:+FlightRecorder -XX:StartFlightRecording="filename=recording.jfr"
```

- `kill -SIGQUIT <pid>` prints a thread dump when `threaddump` monitoring is enabled. Quarkus installs no signal handler of its own on GraalVM or Mandrel 25.
- `kill -SIGUSR1 <pid>` writes a heap dump when `heapdump` monitoring is enabled.

## Pattern: Tune build and runtime memory

When to use:

- The native build is killed or runs out of memory on the CI host.
- The running executable uses more memory than expected.

Build side:

```properties
quarkus.native.native-image-xmx=5g
```

Runtime side:

```bash
./target/<app>-<version>-runner -XX:+PrintGC -XX:+VerboseGC -Xmx256m
```

- `-XX:+PrintGC` prints one line per GC cycle. `-XX:+VerboseGC` adds heap sizes and timings.
- Always limit the heap at runtime as well, with `-Xmx` or `-XX:MaximumHeapSizePercent`.

The garbage collector is chosen at build time. The default is Serial GC with the adaptive policy:

```properties
quarkus.native.additional-build-args=-H:InitialCollectionPolicy=com.oracle.svm.core.genscavenge.CollectionPolicy$BySpaceAndTime
```

- This example selects the `space/time` policy. On the command line, put the argument in single quotes because of the `$`.
- For very short-lived jobs such as serverless functions, use `--gc=epsilon` instead. Epsilon never reclaims memory, so the process ends when the heap is full.

## See Also

- [testing.md](./testing.md) - Running native tests and generating configuration with the tracing agent
- [../packaging-containers/README.md](../packaging-containers/README.md) - Container images built from the native executable
- [../native-and-packaging/README.md](../native-and-packaging/README.md) - Choosing between JVM, AOT, and native packaging
