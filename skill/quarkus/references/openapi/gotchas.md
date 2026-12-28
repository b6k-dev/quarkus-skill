# Quarkus OpenAPI Gotchas

Common OpenAPI and Swagger UI pitfalls, symptoms, and fixes.

## Paths and visibility

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Swagger UI works in dev but is missing in production | `quarkus.swagger-ui.always-include` defaults to `false` | Set `quarkus.swagger-ui.always-include=true` before building and secure access intentionally |
| OpenAPI or Swagger UI path is not where expected | Relative paths are resolved under Quarkus' non-application root | Use an absolute path starting with `/` when you need an exact public URL |
| Build fails with `quarkus.swagger-ui.path was set to "/", this is not allowed` | `/` is reserved, because the UI would block every other endpoint | Use a sub-path such as `docs`, served at `/q/docs/` |

## Generated vs static documents

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Static YAML is present but generated endpoints still appear | Static documents are merged with generated output by default | Set `mp.openapi.scan.disable=true` for static-only mode |
| A checked-in static contract unexpectedly changes the main document | `META-INF/openapi.*` is being auto-loaded | Remove the file, move it to an additional docs directory, or set `quarkus.smallrye-openapi.ignore-static-document=true` |

## Filters and rebuilds

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Filter runs only once even though the document should be dynamic | Filter stage is `BUILD` or `RUNTIME_STARTUP` | Use `@OpenApiFilter(stages = OpenApiFilter.RunStage.RUNTIME_PER_REQUEST)` |
| Filter without `stages` runs only at startup | `stages` defaults to the deprecated `RUN` stage | Set `stages` explicitly |
| Build fails with "misconfigured documentNames value" | A `documentNames` entry names a document that is not configured | Configure the document, for example `quarkus.smallrye-openapi.order.scan-profiles=order`, or correct the name |
| Packaged app ignores Swagger UI visibility changes | `quarkus.swagger-ui.always-include` is a build-time property | Rebuild the application after changing it |
| Per-request filter logic is expensive | Dynamic filter runs on every schema request | Move work to `BUILD` or `RUNTIME_STARTUP` unless request-specific data is required |

## Multiple documents

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Named documents still share some settings unexpectedly | `mp.openapi.*` properties apply to all documents | Use `quarkus.smallrye-openapi.<document-name>.*` when a setting should affect only one named document |
| Operation appears in the wrong named document | Profile extension is missing or mismatched | Verify `@Extension(name = "x-smallrye-profile-...")` values and matching `scan-profiles` config |
| Class-level and method-level profile extensions do not combine | Method extensions override class extensions for that operation | Put the full intended profile set on the method when it needs custom routing |

## Contract quality

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Generated client method names are unstable | Operation IDs are omitted or derived from renamed Java methods | Set explicit `@Operation(operationId = ...)` values or configure an operation ID strategy |
| Secured endpoints look public in the contract | Security scheme metadata or requirements are missing | Define a `@SecurityScheme` or matching config and add `@SecurityRequirement` where needed |
| `@RolesAllowed` operation references a scheme missing from `components` | No security scheme is declared, so the automatic requirement uses the default name `SecurityScheme` | Declare a scheme with `quarkus.smallrye-openapi.security-scheme=jwt` (plus `security-scheme-name`), or with `@SecurityScheme` on a resource class |
| `@SecurityScheme` on a plain class does not appear in `components` | The class is neither a JAX-RS resource nor the `Application` subclass, the only places the scanner reads it from | Put `@SecurityScheme` on a JAX-RS resource class or on the `Application` subclass |
| A split document contains schemas of the other documents | Classes with `@Schema` go into every document, used or not | Set `mp.openapi.extensions.smallrye.remove-unused-schemas.enable=true` |
| The document shows `200` for an endpoint that returns `201` | The document does not read `@ResponseStatus` | Add `@APIResponse(responseCode = "201", ...)` |
| A response has no schema in the document | `@Content` has no `mediaType`, and the endpoint has no `@Produces` | Set `mediaType` in `@Content`, or add `@Produces` |
