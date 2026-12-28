# Quarkus OpenAPI API Reference

Use this file for runtime OpenAPI annotations, filter hooks, and built-in endpoint behavior.

## Extension entry point

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-smallrye-openapi</artifactId>
</dependency>
```

The extension generates the OpenAPI document and includes Swagger UI support.

## Default endpoints

- OpenAPI document: `/q/openapi`
- JSON format: `/q/openapi?format=json`
- Swagger UI: `/q/swagger-ui` in dev and test by default

In a packaged application, `/q/openapi` is served and Swagger UI is not: `/q/swagger-ui/` returns 404 unless `quarkus.swagger-ui.always-include=true` is set at build time. Use `configuration.md` for path overrides.

## Application-level metadata

```java
import jakarta.ws.rs.core.Application;
import org.eclipse.microprofile.openapi.annotations.OpenAPIDefinition;
import org.eclipse.microprofile.openapi.annotations.info.Contact;
import org.eclipse.microprofile.openapi.annotations.info.Info;
import org.eclipse.microprofile.openapi.annotations.tags.Tag;

@OpenAPIDefinition(
    info = @Info(
        title = "Catalog API",
        version = "1.0.0",
        description = "Operations for product catalog management",
        contact = @Contact(name = "API Support", email = "support@example.com")
    ),
    tags = @Tag(name = "catalog", description = "Catalog operations")
)
public class ApiApplication extends Application {
}
```

Use configuration instead when titles or URLs differ by environment.

## Documenting an operation

```java
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import java.util.List;
import org.eclipse.microprofile.openapi.annotations.Operation;
import org.eclipse.microprofile.openapi.annotations.responses.APIResponse;
import org.eclipse.microprofile.openapi.annotations.tags.Tag;

@Path("/products")
@Tag(name = "products")
public class ProductResource {

    @Inject
    ProductService service;

    @GET
    @Operation(summary = "List products", operationId = "listProducts")
    @APIResponse(responseCode = "200", description = "Products returned")
    public List<Product> list() {
        return service.findAll();
    }
}
```

`@Operation(hidden = true)` leaves an endpoint out of the document.

Prefer explicit `operationId` values when clients will be generated from the schema. Without one, the operation has no `operationId` unless `operation-id-strategy` is set (see `configuration.md`).

## Request and response schemas

The request schema comes from the parameter type, and the schema of the `200` response from the return type. Annotate other status codes:

```java
import jakarta.ws.rs.POST;
import jakarta.ws.rs.core.MediaType;
import org.eclipse.microprofile.openapi.annotations.media.Content;
import org.eclipse.microprofile.openapi.annotations.media.Schema;
import org.eclipse.microprofile.openapi.annotations.responses.APIResponse;
import org.jboss.resteasy.reactive.ResponseStatus;

@POST
@ResponseStatus(201)
@APIResponse(
    responseCode = "201",
    description = "Product created",
    content = @Content(
        mediaType = MediaType.APPLICATION_JSON,
        schema = @Schema(implementation = Product.class)
    )
)
public Product create(CreateProduct command) {
    return service.create(command);
}
```

- `@APIResponse` only describes the response. `@ResponseStatus(201)` sets the real status. Without it, the endpoint answers with `200`.
- The document does not read `@ResponseStatus`. Without `@APIResponse`, it shows `200`.
- Set `mediaType`, or put `@Produces` on the method or class. Otherwise the response has an empty `content` in the document.

## Schema hints on models

```java
import org.eclipse.microprofile.openapi.annotations.media.Schema;

@Schema(name = "Product", description = "Catalog product returned by the API")
public class Product {
    @Schema(examples = {"sku-123"})
    public String sku;

    @Schema(examples = {"Coffee mug"})
    public String name;
}
```

`examples` renders as an `examples` array in the schema, for example `"examples": ["sku-123"]`.

Bean Validation annotations on fields shape the schema when the `jakarta.validation` API is on the classpath, for example through `quarkus-hibernate-validator`. `@NotNull` marks the property as `required`, `@Size` sets `minLength` and `maxLength` on a string, and `@Min` sets `minimum` on a number.

## Security metadata

```java
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.openapi.annotations.Operation;
import org.eclipse.microprofile.openapi.annotations.enums.SecuritySchemeType;
import org.eclipse.microprofile.openapi.annotations.security.SecurityRequirement;
import org.eclipse.microprofile.openapi.annotations.security.SecurityScheme;

@SecurityScheme(
    securitySchemeName = "bearerAuth",
    type = SecuritySchemeType.HTTP,
    scheme = "bearer",
    bearerFormat = "JWT"
)
@Path("/profile")
public class ProfileResource {

    @Inject
    ProfileService service;

    @GET
    @Operation(summary = "Read current profile")
    @SecurityRequirement(name = "bearerAuth")
    public Profile me() {
        return service.currentProfile();
    }
}
```

Put `@SecurityScheme` on a JAX-RS resource class or on the `Application` subclass. A plain class with `@SecurityScheme` is ignored. `@OpenAPIDefinition(components = @Components(securitySchemes = ...))` also works on the `Application` subclass.

`@RolesAllowed` operations gain a security requirement and `401`/`403` responses automatically.

Use `configuration.md` or `patterns.md` when the security scheme should be declared centrally from properties.

## OpenAPI filters

```java
import io.quarkus.smallrye.openapi.OpenApiFilter;
import org.eclipse.microprofile.openapi.OASFactory;
import org.eclipse.microprofile.openapi.OASFilter;
import org.eclipse.microprofile.openapi.models.OpenAPI;

@OpenApiFilter(stages = OpenApiFilter.RunStage.BUILD)
public class BuildTimeFilter implements OASFilter {
    @Override
    public void filterOpenAPI(OpenAPI openAPI) {
        openAPI.addTag(OASFactory.createTag().name("orders").description("Order operations"));
    }
}
```

Use `RUNTIME_PER_REQUEST` only when the schema truly needs request-specific changes. It runs on every request for every document it applies to.

- Set `stages` explicitly. Without it, the filter uses the deprecated `RUN` stage.
- In a `BUILD` filter, `openAPI.getInfo()` is `null`. Set the title, version, and description with `quarkus.smallrye-openapi.info-*`.
- Without `documentNames`, a filter applies to every document. Each name in `documentNames` must match a configured named document, or the build fails.

## Static documents

Supported contract file locations include:

- `src/main/resources/META-INF/openapi.yml`
- `src/main/resources/META-INF/openapi.yaml`
- `src/main/resources/META-INF/openapi.json`

Static content is merged with generated content by default. Set `mp.openapi.scan.disable=true` for static-only output, or `quarkus.smallrye-openapi.ignore-static-document=true` to skip the file (see `configuration.md`).
