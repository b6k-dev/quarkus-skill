# Quarkus Web REST Configuration Reference

Use this file for high-value REST, JSON, multipart, and endpoint behavior settings. HTTP server settings such as compression, CORS, TLS, and static resources belong to `web-http`.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.rest.path` | - | Set a base path for REST endpoints when no `@ApplicationPath` exists; resolved relative to `quarkus.http.root-path` (build time) |
| `quarkus.rest.fail-on-duplicate` | `true` | Set to `false` so duplicate endpoints warn instead of failing the build (build time) |
| `quarkus.rest.exception-mapping.disable-mapper-for` | - | Disable a built-in mapper so a custom parent-type mapper handles all subtypes (build time) |
| `quarkus.rest.default-produces` | `true` | Set to `false` to stop defaulting application classes and `Collection`/`List`/`Set`/`Map` to `application/json` when a JSON extension is active (build time) |
| `quarkus.rest.single-default-produces` | `true` | Set to `false` so `String` endpoints negotiate `[text/plain, */*]` instead of defaulting to `text/plain` (build time) |
| `quarkus.rest.removes-trailing-slash` | `true` | Set to `false` to keep trailing slashes instead of removing them automatically (build time) |
| `quarkus.rest.jackson.optimization.enable-reflection-free-serializers` | `false` | Enable build-time reflection-free Jackson serializers/deserializers (Technology Preview; not generated for Kotlin classes) (build time) |
| `quarkus.jackson.fail-on-unknown-properties` | `false` | Fail request deserialization on unknown JSON fields (build time) |
| `quarkus.jackson.write-dates-as-timestamps` | `false` | Serialize date/time values as numeric timestamps instead of ISO-8601 (build time) |
| `quarkus.rest.multipart.input-part.default-charset` | `UTF-8` | Change the default charset used for multipart input parts |
| `quarkus.http.limits.max-body-size` | `10240K` | Allow larger requests, including file uploads |
| `quarkus.http.limits.max-form-attribute-size` | `2048` | Allow larger form fields and non-file multipart parts, for example JSON metadata |
| `quarkus.http.limits.max-form-fields` | `256` | Allow multipart requests with more form fields |
| `quarkus.http.body.delete-uploaded-files-on-end` | `true` | Set to `false` to keep uploaded temp files after the response ends (they remain as UUID-named files in the uploads directory) |
| `quarkus.http.body.uploads-directory` | `${java.io.tmpdir}/uploads` | Store upload temp files in a specific directory |
| `quarkus.rest-data-panache.max-page-size` | `100` | Change generated REST Data with Panache maximum `size` (runtime) |
| `quarkus.jaxb.exclude-classes` | - | Exclude same-named JAXB model classes that break default `JAXBContext` build; used excluded classes get a cached custom context (build time) |

## Base path

```properties
quarkus.http.root-path=/service
quarkus.rest.path=/api
```

With this setup, `@Path("/fruits")` is served from `/service/api/fruits`.

## JSON behavior

```properties
# Fail instead of ignoring unknown JSON fields
quarkus.jackson.fail-on-unknown-properties=true
```

```properties
# Serialize dates as numeric timestamps instead of ISO-8601
quarkus.jackson.write-dates-as-timestamps=true
```

## Reflection-free Jackson

```properties
# Technology Preview; not generated for Kotlin classes
quarkus.rest.jackson.optimization.enable-reflection-free-serializers=true
```

## Duplicate endpoints

```properties
quarkus.rest.fail-on-duplicate=false
```

## Exception mapping

```properties
# Let a custom JsonMappingException mapper also handle MismatchedInputException
quarkus.rest.exception-mapping.disable-mapper-for=io.quarkus.resteasy.reactive.jackson.runtime.mappers.BuiltinMismatchedInputExceptionMapper
```

## Multipart controls

```properties
# Allow larger file uploads
quarkus.http.limits.max-body-size=100M
```

```properties
# Allow larger non-file parts
quarkus.http.limits.max-form-attribute-size=20K
```

```properties
# Store uploads in a dedicated directory
quarkus.http.body.uploads-directory=/var/tmp/uploads
```

```properties
# Keep uploaded temp files after the response ends
quarkus.http.body.delete-uploaded-files-on-end=false
```

Keeping uploads leaves UUID-named files without metadata in the uploads directory; move files to durable storage in application code.

## Diagnostics logging

```properties
quarkus.log.category."org.jboss.resteasy.reactive.server.handlers.ParameterHandler".level=DEBUG
quarkus.log.category."org.jboss.resteasy.reactive.common.core.AbstractResteasyReactiveContext".level=DEBUG
quarkus.log.category."WebApplicationException".level=DEBUG
```
