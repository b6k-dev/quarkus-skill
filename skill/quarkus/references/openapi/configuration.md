# Quarkus OpenAPI Configuration Reference

Use this file for high-value OpenAPI and Swagger UI configuration keys.

## Rules that matter first

- Quarkus exposes the same property families for the default document and named documents: `quarkus.smallrye-openapi.<document-name>.*`.
- `mp.openapi.*` properties apply to all generated documents, not just one named document.
- Most properties below are build time and are marked `(build time)`. Rebuild packaged apps after changing them. The runtime ones are `quarkus.smallrye-openapi.enabled`, `quarkus.smallrye-openapi.servers`, and `quarkus.swagger-ui.enabled`.
- Deprecated keys to avoid, with replacements: `quarkus.smallrye-openapi.enable` -> `quarkus.smallrye-openapi.enabled`, `quarkus.swagger-ui.enable` -> `quarkus.swagger-ui.enabled`, and `quarkus.smallrye-openapi.always-run-filter` -> `@OpenApiFilter(stages = OpenApiFilter.RunStage.RUNTIME_PER_REQUEST)`.

## OpenAPI endpoint and document output

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.smallrye-openapi.management.enabled` | `true` | The management interface is enabled and OpenAPI should or should not be exposed there (build time) |
| `quarkus.smallrye-openapi.enabled` | `true` | The OpenAPI endpoint itself must be disabled entirely |
| `quarkus.smallrye-openapi.path` | `openapi` | The default document should be served from a custom path (build time) |
| `quarkus.smallrye-openapi.<document-name>.path` | `openapi-<document-name>` | A named document needs its own custom path (build time) |
| `quarkus.smallrye-openapi.store-schema-directory` | - | Generated `openapi.yaml` and `openapi.json` files should be kept. They are written at `test` and `package`, not at `compile` (build time) |
| `quarkus.smallrye-openapi.store-schema-file-name` | `openapi` | Stored schema files need a predictable custom base name (build time) |
| `quarkus.smallrye-openapi.ignore-static-document` | `false` | `META-INF/openapi.*` exists but should not be merged (build time) |
| `quarkus.smallrye-openapi.additional-docs-directory` | - | A classpath directory, for example `META-INF/openapi-extra`, whose YAML and JSON fragments should be merged (build time) |
| `quarkus.smallrye-openapi.open-api-version` | `3.1.0` | The served contract must target a specific OpenAPI version (build time) |
| `quarkus.smallrye-openapi.servers` | - | The default document should advertise explicit server URLs |
| `quarkus.smallrye-openapi.<document-name>.servers` | - | A named document should advertise a different server list |

For named documents, use the document-specific form such as `quarkus.smallrye-openapi.user.store-schema-directory=target/openapi`.

## Metadata and generated content

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.smallrye-openapi.info-title` | - | Title should come from config instead of annotations (build time) |
| `quarkus.smallrye-openapi.info-version` | - | Version should be injected by environment or release process (build time) |
| `quarkus.smallrye-openapi.info-description` | - | Top-level description should be set from config (build time) |
| `quarkus.smallrye-openapi.info-terms-of-service` | - | Terms of service should be published in the document (build time) |
| `quarkus.smallrye-openapi.info-contact-name` | - | Contact metadata should be included (build time) |
| `quarkus.smallrye-openapi.info-contact-email` | - | Contact email should be included (build time) |
| `quarkus.smallrye-openapi.info-contact-url` | - | Contact URL should be included (build time) |
| `quarkus.smallrye-openapi.info-license-name` | - | License metadata should be included (build time) |
| `quarkus.smallrye-openapi.info-license-url` | - | License URL should be included (build time) |
| `quarkus.smallrye-openapi.operation-id-strategy` | - | Operation IDs should be generated consistently for client generation (build time) |
| `quarkus.smallrye-openapi.merge-schema-examples` | `true` | You need to preserve deprecated `@Schema(example=...)` behavior instead of merging into `examples` (build time) |
| `quarkus.smallrye-openapi.auto-add-tags` | `true` | Automatic class-name tags should be enabled or disabled (build time) |
| `quarkus.smallrye-openapi.auto-add-operation-summary` | `true` | Method-name-based summaries should be enabled or disabled (build time) |
| `quarkus.smallrye-openapi.auto-add-bad-request-response` | `true` | Quarkus should or should not add default 400 responses for operations with input (build time) |
| `quarkus.smallrye-openapi.auto-add-security-requirement` | `true` | `@RolesAllowed` endpoints should automatically gain security requirements (build time) |
| `quarkus.smallrye-openapi.auto-add-security` | `true` | Generated security requirements should be added from configured schemes (build time) |
| `quarkus.smallrye-openapi.auto-add-server` | unset | A default server entry should be generated when none is provided (build time) |
| `quarkus.smallrye-openapi.auto-add-open-api-endpoint` | `false` | The schema should include the OpenAPI endpoint itself (build time) |
| `quarkus.smallrye-openapi.scan-profiles` | - | Named documents should include only selected profile-tagged operations (build time) |
| `quarkus.smallrye-openapi.scan-exclude-profiles` | - | Named documents should exclude selected profile-tagged operations (build time) |

The documented built-in operation ID strategies are `method`, `class-method`, and `package-class-method`. `class-method` produces `ProductResource_list` for a `list()` method in `ProductResource`. An explicit `@Operation(operationId = ...)` takes precedence.

## MicroProfile OpenAPI properties

| Property | Default | Use when |
|----------|---------|----------|
| `mp.openapi.scan.disable` | `false` | Only static OpenAPI documents should be served |
| `mp.openapi.filter` | - | A single MicroProfile `OASFilter` should be registered declaratively |
| `mp.openapi.servers` | - | The same server list should apply to all documents |
| `mp.openapi.extensions.smallrye.remove-unused-schemas.enable` | `false` | Unreferenced schemas should be removed from the document |

## Security scheme helpers

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.smallrye-openapi.security-scheme` | - | A standard security scheme should be declared from config (build time) |
| `quarkus.smallrye-openapi.security-scheme-name` | `SecurityScheme` | The generated security scheme needs a stable public name (build time) |
| `quarkus.smallrye-openapi.security-scheme-description` | `Authentication` | The generated scheme needs a better description (build time) |
| `quarkus.smallrye-openapi.security-scheme-extensions."extension-name"` | - | Vendor extensions should be added to the scheme (build time) |
| `quarkus.smallrye-openapi.api-key-parameter-in` | - | `api-key` security needs a `query`, `header`, or `cookie` location (build time) |
| `quarkus.smallrye-openapi.api-key-parameter-name` | - | `api-key` security needs the header/query/cookie name (build time) |
| `quarkus.smallrye-openapi.basic-security-scheme-value` | `basic` | Basic auth scheme text must be customized (build time) |
| `quarkus.smallrye-openapi.jwt-security-scheme-value` | `bearer` | JWT scheme value must be customized (build time) |
| `quarkus.smallrye-openapi.jwt-bearer-format` | `JWT` | JWT bearer format needs a custom value (build time) |
| `quarkus.smallrye-openapi.oauth2-security-scheme-value` | `bearer` | OAuth2 opaque token scheme value must be customized (build time) |
| `quarkus.smallrye-openapi.oauth2-bearer-format` | `Opaque` | OAuth2 bearer format must be customized (build time) |
| `quarkus.smallrye-openapi.oidc-open-id-connect-url` | - | OIDC discovery metadata should be published (build time) |
| `quarkus.smallrye-openapi.oauth2-implicit-authorization-url` | - | OAuth2 implicit flow needs an authorization URL (build time) |
| `quarkus.smallrye-openapi.oauth2-implicit-token-url` | - | OAuth2 implicit flow needs a token URL (build time) |
| `quarkus.smallrye-openapi.oauth2-implicit-refresh-url` | - | OAuth2 implicit flow needs a refresh URL (build time) |

## Swagger UI essentials

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.swagger-ui.path` | `swagger-ui` | Swagger UI should live at a custom path. `/` is rejected at build time (build time) |
| `quarkus.swagger-ui.always-include` | `false` | Swagger UI must be packaged outside dev and test (build time) |
| `quarkus.swagger-ui.enabled` | `true` | Included Swagger UI should still be switchable on or off |
| `quarkus.swagger-ui.urls."name"` | - | The top bar should offer multiple OpenAPI documents (build time) |
| `quarkus.swagger-ui.urls-primary-name` | - | One of the configured document entries should be preselected (build time) |
| `quarkus.swagger-ui.title` | - | The browser page title should be customized (build time) |
| `quarkus.swagger-ui.theme` | - | A non-default Swagger UI theme should be used (build time) |
| `quarkus.swagger-ui.footer` | - | The UI should show a custom footer (build time) |
| `quarkus.swagger-ui.filter` | - | Tag filtering should be enabled (build time) |
| `quarkus.swagger-ui.doc-expansion` | Swagger UI default | Tags and operations should start expanded or collapsed (build time) |
| `quarkus.swagger-ui.display-operation-id` | `false` | Operation IDs should be visible in the UI (build time) |
| `quarkus.swagger-ui.display-request-duration` | Swagger UI default | Try-it-out request duration should be visible (build time) |
| `quarkus.swagger-ui.default-models-expand-depth` | Swagger UI default | Model sidebar depth should be controlled (build time) |
| `quarkus.swagger-ui.default-model-expand-depth` | Swagger UI default | Example/model section depth should be controlled (build time) |
| `quarkus.swagger-ui.default-model-rendering` | Swagger UI default | Example vs model view should be controlled (build time) |
| `quarkus.swagger-ui.operations-sorter` | server order | Operations should be sorted by path or method (build time) |
| `quarkus.swagger-ui.tags-sorter` | Swagger UI default | Tags should be sorted predictably (build time) |
| `quarkus.swagger-ui.supported-submit-methods` | all methods | Try-it-out should be limited to specific HTTP verbs (build time) |
| `quarkus.swagger-ui.try-it-out-enabled` | `false` | Try-it-out should start enabled by default (build time) |
| `quarkus.swagger-ui.query-config-enabled` | `false` | Query parameter tweaking in the UI should be enabled (build time) |
| `quarkus.swagger-ui.persist-authorization` | Swagger UI default | Browser refresh should keep auth state (build time) |
| `quarkus.swagger-ui.validator-url` | swagger.io validator | External schema validation should be redirected or disabled (build time) |

## Swagger UI advanced hooks and auth

Use these when the built-in UI needs runtime customization or OAuth preconfiguration:

- Request/response hooks: `quarkus.swagger-ui.request-interceptor`, `quarkus.swagger-ui.response-interceptor`, `quarkus.swagger-ui.request-curl-options`, `quarkus.swagger-ui.show-mutated-request`
- Rendering/customization: `quarkus.swagger-ui.show-extensions`, `quarkus.swagger-ui.show-common-extensions`, `quarkus.swagger-ui.syntax-highlight`, `quarkus.swagger-ui.layout`, `quarkus.swagger-ui.plugins`, `quarkus.swagger-ui.scripts`, `quarkus.swagger-ui.presets`, `quarkus.swagger-ui.on-complete`
- Browser/network behavior: `quarkus.swagger-ui.with-credentials`, `quarkus.swagger-ui.oauth2-redirect-url`
- OAuth init settings: `quarkus.swagger-ui.oauth-client-id`, `quarkus.swagger-ui.oauth-client-secret`, `quarkus.swagger-ui.oauth-realm`, `quarkus.swagger-ui.oauth-app-name`, `quarkus.swagger-ui.oauth-scope-separator`, `quarkus.swagger-ui.oauth-scopes`, `quarkus.swagger-ui.oauth-additional-query-string-params`, `quarkus.swagger-ui.oauth-use-basic-authentication-with-access-code-grant`, `quarkus.swagger-ui.oauth-use-pkce-with-authorization-code-grant`
- Preauthorization helpers: `quarkus.swagger-ui.preauthorize-basic-auth-definition-key`, `quarkus.swagger-ui.preauthorize-basic-username`, `quarkus.swagger-ui.preauthorize-basic-password`, `quarkus.swagger-ui.preauthorize-api-key-auth-definition-key`, `quarkus.swagger-ui.preauthorize-api-key-api-key-value`

The values of `oauth-client-secret`, `preauthorize-basic-password`, and `preauthorize-api-key-api-key-value` are written into the Swagger UI page. Everyone who can open the page can read them. Use them only in dev, for example with `%dev.`.

## See Also

- [Patterns](./patterns.md) - repeatable OpenAPI and Swagger UI workflows.
