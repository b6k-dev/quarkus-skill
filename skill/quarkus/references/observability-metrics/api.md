# Quarkus Observability Metrics API Reference

Use this file for Micrometer runtime APIs, automatic binder hooks, metrics endpoints, and the Micrometer-to-OpenTelemetry bridge.

## Default path: Micrometer

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-micrometer-registry-prometheus</artifactId>
</dependency>
```

This is the default Quarkus metrics path. It gives you:

- Micrometer APIs for custom application metrics
- automatic binders for HTTP, JVM, and many Quarkus extensions
- a scrape endpoint, usually `/q/metrics`

If you need Micrometer APIs but OTLP export instead of a Micrometer registry endpoint, see the bridge section below.

## Default endpoint behavior

- Metrics are exposed on the main HTTP server by default
- Prometheus/OpenMetrics endpoint: `/q/metrics`
- JSON export is optional and disabled by default
- Metrics appear lazily; many series do not exist until the code path runs

When the management interface is enabled, metrics can be served there instead of the main application interface.

## Inject `MeterRegistry`

```java
import io.micrometer.core.instrument.MeterRegistry;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/orders")
class OrderResource {
    private final MeterRegistry registry;

    OrderResource(MeterRegistry registry) {
        this.registry = registry;
    }

    @GET
    public String list() {
        registry.counter("orders.requests", "operation", "list").increment();
        return "ok";
    }
}
```

Use CDI injection instead of the global registry unless you have a strong reason not to.

## Create a counter

```java
registry.counter("orders.created", "channel", "api").increment();
```

Use counters for values that only increase. Prometheus exposes the counter as `<name>_total`, here `orders_created_total`.

## Create a timer

```java
import io.micrometer.core.instrument.Timer;

Timer.Sample sample = Timer.start(registry);
Order order = service.create(command);
sample.stop(registry.timer("orders.create", "result", "success"));
```

Use timers for latency. In Prometheus output, timers become `_seconds_count`, `_seconds_sum`, and `_seconds_max` style series.

## Create a gauge

```java
import io.micrometer.core.instrument.Tags;
import java.util.ArrayList;
import java.util.List;

List<String> queue = registry.gaugeCollectionSize("orders.queue.size", Tags.empty(), new ArrayList<>());
```

Use gauges for values observed at scrape time, such as queue size or cache size. Avoid them when a counter or timer models the signal better.

Micrometer does not hold observed objects strongly. Keep a strong reference in your own code, or the gauge reports `NaN` or disappears.

## Create a distribution summary

```java
registry.summary("orders.payload.size", "format", "json").record(payloadBytes);
```

Use a distribution summary for non-time values such as payload size. Prometheus exposes `_count`, `_sum`, and `_max` series without a unit suffix, here `orders_payload_size_count`.

## Use annotations

```java
import io.micrometer.core.annotation.Counted;
import io.micrometer.core.annotation.Timed;

@Timed(value = "orders.calculate", extraTags = {"stage", "pricing"})
@Counted(value = "orders.calculate.calls")
public Price calculate(OrderCommand command) {
    return service.calculate(command);
}
```

`@Timed` and `@Counted` are CDI interceptors. They apply to methods of CDI beans, not to objects created with `new`.

Micrometer annotations are convenient, but they still need the same low-cardinality discipline as manual meters.

## Add tags from parameters with `@MeterTag`

```java
import io.micrometer.core.aop.MeterTag;
import io.micrometer.core.annotation.Timed;

@Timed(value = "orders.lookup")
public Order lookup(@MeterTag(key = "source") String source) {
    return service.lookup(source);
}
```

The tag becomes a label on the timer series, here `orders_lookup_seconds_count{source="..."}`. Only use bounded values. Do not tag with user input unless the set is small and controlled.

- `key` sets the tag name. `value` is the same attribute.
- `resolver` names a bean class that implements `io.micrometer.common.annotation.ValueResolver`, for example to turn an enum into its ordinal.
- `expression` needs a bean that implements `io.micrometer.common.annotation.ValueExpressionResolver`. Micrometer does not evaluate expressions itself.

## Automatic binders and built-in metrics

Quarkus Micrometer automatically instruments common areas including:

- HTTP server requests
- HTTP client requests
- JVM and system metrics
- Vert.x and Netty internals
- many Quarkus extensions such as REST, ORM, messaging, scheduler, cache, and Redis

HTTP server request timing is usually the first metric family you will inspect.

Common Prometheus series include:

- `http_server_requests_seconds_count`
- `http_server_requests_seconds_sum`
- `http_server_requests_seconds_max`

Typical labels include `uri`, `method`, `status`, and `outcome`.

## Control emitted tags and distributions with `MeterFilter`

```java
import io.micrometer.core.instrument.config.MeterFilter;
import io.micrometer.core.instrument.distribution.DistributionStatisticConfig;
import jakarta.enterprise.inject.Produces;
import jakarta.inject.Singleton;

@Singleton
class MetricsConfig {
    @Produces
    @Singleton
    MeterFilter ordersLatencyBuckets() {
        return new MeterFilter() {
            @Override
            public DistributionStatisticConfig configure(
                    io.micrometer.core.instrument.Meter.Id id,
                    DistributionStatisticConfig config) {
                if (id.getName().equals("orders.create")) {
                    return DistributionStatisticConfig.builder()
                            .percentilesHistogram(true)
                            .build()
                            .merge(config);
                }
                return config;
            }
        };
    }
}
```

Use `MeterFilter` for common tags, selective histogram enablement, renaming, and denial rules. Apply one only to a registry type with `@MeterFilterConstraint(applyTo = PrometheusMeterRegistry.class)` on the producer method.

## Percentiles, histograms, and SLOs

```java
import io.micrometer.core.annotation.Timed;

@Timed(value = "orders.lookup", histogram = true)
public Order lookup(String id) {
    return service.lookup(id);
}
```

- `percentiles` precomputes values per instance. They cannot be aggregated across instances.
- `histogram = true` (or `percentilesHistogram(true)` in a `MeterFilter`) emits buckets. Prometheus can aggregate them with `histogram_quantile`.
- `serviceLevelObjectives` adds SLO boundary buckets.

## Add HTTP tags with contributor hooks

- `io.quarkus.micrometer.runtime.HttpServerMetricsTagsContributor`: `Tags contribute(Context context)`. The server `Context` has `request()` (an `HttpServerRequest`, so use `request().path()` for the path) and `response()` (an `Optional`).
- `io.quarkus.micrometer.runtime.HttpClientMetricsTagsContributor`: `Tags contribute(Context context)`. The client `Context` has `request()` and `response()`.

These CDI hooks let you add request-derived tags. Keep values bounded.

## Customize registries

- `io.quarkus.micrometer.runtime.MeterRegistryCustomizer`: `void customize(MeterRegistry registry)`. It runs for every active registry unless the bean has `@MeterRegistryCustomizerConstraint(applyTo = ...)`.
- custom `@Produces` method returning a specific `MeterRegistry`

Use these when the registry itself needs custom initialization, backend-specific options, or registry-scoped behavior.

## Quarkiverse registries

Backends such as Datadog, InfluxDB, Stackdriver, and StatsD come as Quarkiverse artifacts, for example `io.quarkiverse.micrometer.registry:quarkus-micrometer-registry-stackdriver`. The Quarkus BOM does not manage them, so add an explicit version. Any other Micrometer registry: depend on `io.quarkus:quarkus-micrometer` and produce the `MeterRegistry` yourself.

## Management interface placement

Metrics live on the main HTTP interface by default. If `quarkus.management.enabled=true`, metrics can be served from the management port and root path instead.

Typical result:

- main interface stays focused on application traffic
- operations tooling scrapes metrics from the management interface

Use `configuration.md` for path and export property combinations. For the general management interface, see [../observability/README.md](../observability/README.md).

## Exemplars

When `quarkus-opentelemetry` is on the classpath (the bridge includes it), the Prometheus registry attaches the current trace and span IDs to recorded values as exemplars. No property enables this. Traces themselves are in [../observability-tracing/README.md](../observability-tracing/README.md).

## Micrometer to OpenTelemetry bridge

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-micrometer-opentelemetry</artifactId>
</dependency>
```

Use this when you want to:

- keep Micrometer APIs and Quarkus automatic Micrometer instrumentation
- export metrics through the OpenTelemetry SDK and OTLP pipeline
- unify metrics with OpenTelemetry traces and logs

Important bridge behavior:

- the extension is preview
- Micrometer APIs still work normally
- OpenTelemetry SDK handles metric export
- the bridge is active unless `quarkus.otel.metrics.enabled=false` or the metrics exporter is `none`
- it sets `quarkus.otel.instrument.http-server-metrics` and `quarkus.otel.instrument.jvm-metrics` to `false` by default, because Micrometer already produces those metrics
- some Micrometer instruments map to different OpenTelemetry instrument shapes; for example, a Micrometer `Timer` becomes a histogram plus a max gauge on the OpenTelemetry side

## Direct OpenTelemetry metrics

Direct OpenTelemetry metrics are advanced and secondary in Quarkus. They need `quarkus-opentelemetry` and the build-time setting `quarkus.otel.metrics.enabled=true`. Without the setting there is no `Meter` bean, and the build fails.

```java
import io.opentelemetry.api.metrics.LongCounter;
import io.opentelemetry.api.metrics.Meter;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;

@Path("/orders")
public class OrderResource {
    private final LongCounter counter;

    OrderResource(Meter meter) {
        this.counter = meter.counterBuilder("orders.processed")
                .setDescription("Processed orders")
                .build();
    }

    @POST
    public void process() {
        counter.add(1);
    }
}
```

Use this path only when you intentionally want OpenTelemetry-native instruments and exporter behavior. For most Quarkus metrics work, prefer Micrometer or the Micrometer-to-OpenTelemetry bridge.

## See Also

- [../observability/README.md](../observability/README.md) - Choosing between health, logs, metrics, and traces, and the shared management interface
- [../observability-tracing/README.md](../observability-tracing/README.md) - Traces and spans that exemplars point to
