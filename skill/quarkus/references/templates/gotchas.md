# Quarkus Templates Gotchas (Qute)

Common Qute pitfalls, symptoms, and fixes.

## Template discovery and validation

| Symptom                                                   | Likely cause                                                                 | Fix                                                                                      |
|-----------------------------------------------------------|------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| Injected template is not found                            | Injection point name does not match the template path                        | Rename the field or add `@Location("...")`                                               |
| A template file is silently ignored                       | File name contains whitespace                                                | Rename the template to a non-whitespace path                                             |
| Build validation is skipped unexpectedly                  | Template comes from a custom `@Locate` locator                               | Keep templates that need validation under `templates/`, and use `@Locate` only for templates from another source |
| A wrong property name inside a loop is found only at rendering | The list has no declaration, so the type of its items is unknown. A loop variable also hides a declared parameter of the same name | Declare the list, for example `{@java.util.List<org.acme.Item> items}` |
| Build fails with a duplicate localized file               | Two files for the same locale in `messages/`, e.g. `msg.properties` and `msg_en.properties` when the default locale is `en` | Keep one file per locale per archive |
| Build fails on a message bundle method                    | The `@Message` method has no value, no `defaultValue`, and no key in a localized file | Add `@Message("...")`, `defaultValue`, or the key in `msg_<locale>.properties` |

## Rendering and expression behavior

| Symptom                                           | Likely cause                                                | Fix                                                                                         |
|---------------------------------------------------|-------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| Rendering fails with `Key "x" not found in the template data map` or `Property "x" not found on the base object` | The value is missing, or an expression continues after a `null` value, while `quarkus.qute.strict-rendering=true` (default) | Pass the value, or give a default with `{x ?: 'n/a'}`. With `quarkus.qute.strict-rendering=false`, the page shows `NOT_FOUND` instead, or what `quarkus.qute.property-not-found-strategy` says |
| Template output has unexpected blank-line changes | Standalone section/comment lines are removed by default     | Set `quarkus.qute.remove-standalone-lines=false` if whitespace matters                      |
| HTML markup prints as escaped text                | HTML/XML content types escape special characters by default | Use `.raw` only for trusted content                                                         |
| JSON output becomes invalid                       | Raw content bypasses JSON escaping                          | Avoid `.raw` inside JSON templates unless you fully control the serialized text             |
| Message shows the default-language text           | No locale set on the template instance                      | Call `setLocale(...)`, or rely on `Accept-Language` with Quarkus REST, or set `quarkus.default-locale` |
| `str:eval` expression does not resolve            | The namespace resolver is not registered automatically      | Register `StrEvalNamespaceResolver` only for trusted template text (see [api.md](./api.md)) |

## Type safety and native executables

| Symptom                                                                  | Likely cause                                                                     | Fix                                                                                                                  |
|--------------------------------------------------------------------------|----------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| Template works on JVM but fails in native with property-not-found errors | Reflection-based resolver is unavailable in native mode                          | Prefer `@CheckedTemplate`, parameter declarations, or `@TemplateData`; use `@RegisterForReflection` only as fallback |
| Inside `{#with item}`, the build rejects `{name}` in a checked template, and does not validate it in a template with `{@...}` declarations | Such a name has no declared type | Use `{#let it=item}` and `{it.name}` |
| Build fails after adding a fragment helper method like `items$row()`     | Checked fragment method does not match a real fragment id or required parameters | Add the fragment to the template or align the method name and parameters                                             |

## REST integration and threading

| Symptom                                                                                 | Likely cause                                                                    | Fix                                                                              |
|-----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| Blocking work runs on the event loop in a resource that returns `TemplateInstance`      | The method has `@NonBlocking`, or the deprecated `quarkus.rest.qute.template-instance-non-blocking-type=true` makes every `TemplateInstance` method non-blocking | Remove `@NonBlocking` and the property so the method runs on a worker thread, or move the blocking work out |
| A response has the type `text/html` but contains the text variant, or the type `application/json` but contains HTML | With several variants, such as `order.html` and `order.txt`, the `Accept` header selects the variant. `@Produces` names only one type, or is missing | Name exactly the types of the existing variants: `@Produces({ MediaType.TEXT_HTML, MediaType.TEXT_PLAIN })`. Other types then get `406` |
| `RestTemplate` lookup succeeds in code but missing template is not caught at build time | `RestTemplate` templates are derived dynamically and not validated              | Prefer injected templates or checked templates for important views               |

## Tags, fragments, and async data

| Symptom                                     | Likely cause                                                                 | Fix                                                                                   |
|---------------------------------------------|------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| User tag cannot see parent data             | Tags are isolated by default                                                 | Pass explicit arguments or use `_unisolated` only when necessary                      |
| A fragment renders nothing in the main page | Fragment was defined as hidden via `capture`, `_hidden`, or `rendered=false` | Include or render the fragment explicitly                                             |
| Side effects of a `Uni` run again on each use | Each `Uni` subscription starts a new subscription to the source            | Memoize the `Uni` before it is used as template data, e.g. `myUni.memoize().indefinitely()` |
| Rendering times out                         | A `Uni` or `CompletionStage` never completes, or the timeout is too low      | Fix the async source first; then tune `quarkus.qute.timeout` if needed                |
| Hard to identify which expression hangs     | Async resolution stalls deep inside the template                             | Enable `TRACE` for `io.quarkus.qute.nodeResolve` and inspect the last unresolved node |
