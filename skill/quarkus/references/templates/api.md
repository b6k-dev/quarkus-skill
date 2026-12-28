# Quarkus Templates API Reference (Qute)

Use this file for Qute APIs and copy-ready examples.

## Extension entry points

- `io.quarkus:quarkus-qute`: core templating, `Template`, `TemplateInstance`, type-safe templates. Add `io.quarkus:quarkus-vertx` only to use `io.vertx.core.json.JsonObject` as template data.
- `io.quarkus:quarkus-rest-qute`: renders a returned `TemplateInstance` in Quarkus REST, selecting the variant from `Accept`. Classic RESTEasy uses `quarkus-resteasy-qute`.
- `io.quarkiverse.qute.web:quarkus-qute-web`: serves `templates/pub/*` over HTTP, see [Qute Web](#qute-web-quarkiverse-extension).

## Inject a template

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import io.quarkus.qute.Location;
import io.quarkus.qute.Template;

@ApplicationScoped
class Emails {
    @Inject
    Template welcome;

    @Inject
    @Location("mail/reset-password")
    Template resetPassword;
}
```

Without `@Location`, the injection point name maps to `src/main/resources/templates/<name>.*`.

## Return `TemplateInstance` from REST

```java
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.Produces;
import jakarta.ws.rs.QueryParam;
import jakarta.ws.rs.core.MediaType;
import io.quarkus.qute.Template;
import io.quarkus.qute.TemplateInstance;

@Path("/hello")
public class HelloResource {

    @Inject
    Template hello;

    @GET
    @Produces(MediaType.TEXT_HTML)
    public TemplateInstance get(@QueryParam("name") String name) {
        return hello.data("name", name == null ? "Quarkus" : name);
    }
}
```

## Type-safe templates with `@CheckedTemplate`

```java
import io.quarkus.qute.CheckedTemplate;
import io.quarkus.qute.TemplateInstance;
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.PathParam;

@Path("/items")
public class ItemResource {

    @Inject
    ItemService service;

    @CheckedTemplate
    public static class Templates {
        public static native TemplateInstance page(Item item);
    }

    @GET
    @Path("/{id}")
    public TemplateInstance get(@PathParam("id") long id) {
        return Templates.page(service.find(id));
    }
}
```

This maps to `templates/ItemResource/page.html` and declares `Item item` as a checked parameter. Use `@CheckedTemplate(requireTypeSafeExpressions = false)` to allow expressions whose root is not a declared parameter. A property missing on a declared parameter fails the build in both modes.

## Type-safe template record

```java
import io.quarkus.qute.TemplateContents;
import io.quarkus.qute.TemplateInstance;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.QueryParam;

@Path("/hello")
public class HelloResource {

    @TemplateContents("Hello {name}!")
    record Hello(String name) implements TemplateInstance {
    }

    @GET
    public TemplateInstance get(@QueryParam("name") String name) {
        return new Hello(name);
    }
}
```

Without `@TemplateContents`, the body is read from `templates/HelloResource/Hello.html`.

## Parameter declarations in templates

```html
{@org.acme.Item item}
{@java.util.List<String> tags}

<h1>{item.name}</h1>
<p>{item.price}</p>
```

Expressions rooted at `item` and `tags` are validated at build time. A default follows the key, as in `{@int age=10}`, and applies when the value is null or not found.

## Core sections and expressions

```html
{#if item.inStock}
  <p>{item.name}</p>
{#else}
  <p>Sold out</p>
{/if}

{#for tag in item.tags}
  <span>{tag}</span>
{/for}

{#let label=(item.inStock ? 'In stock' : 'Sold out')}
  <strong>{label}</strong>
{/let}
```

Useful built-ins:

- Elvis/default: `{item.name ?: 'Unknown'}`
- Ternary: `{item.inStock ? 'yes' : 'no'}`
- Safe expression (null when not found, mainly for `{#if}`): `{item.note??}`
- Current data namespace: `{data:item.name}`
- Dates and times from `java.time`: `{course.start.format('d MMM uuuu')}`, or `{course.start.format('d MMM uuuu', locale)}` with a `Locale` parameter
- Unescaped output: `{htmlSnippet.raw}` or `new RawString(html)`

## Layouts with `include` and `insert`

Base template:

```html
<html>
<head><title>{#insert title}Default title{/}</title></head>
<body>{#insert}No body{/}</body>
</html>
```

Child template:

```html
{#include base}
  {#title}Catalog{/title}
  <main>{item.name}</main>
{/include}
```

The content outside of named sections replaces the unnamed `{#insert}`. Its default text shows only when the child has no content and no named sections. For an optional body, use a name: `{#insert body}No body{/}`.

## User tags

Tag template `templates/tags/badge.html`:

```html
<span class="badge badge-{kind}">{it}</span>
```

Usage: `{#badge item.status kind='success' /}`. Tags are isolated from the caller context by default. Pass `_unisolated` only when the tag must see parent data: `{#badge item.status kind='success' _unisolated /}`.

## Fragments

Template:

```html
{#fragment item_row}
<tr>
  <td>{item.name}</td>
  <td>{item.price}</td>
</tr>
{/fragment}
```

```java
import io.quarkus.qute.Template;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
class ItemRows {

    @Inject
    Template item;

    String row(Item row) {
        return item.getFragment("item_row")
                .data("item", row)
                .render();
    }
}
```

- Fragment ids are alphanumeric or underscore, unique per template. `{#capture item_row}`, `rendered=false`, or `_hidden` hide a fragment from the page; `{#include $item_row /}` renders it there.
- In a `@CheckedTemplate` class, a method named `items$item` declares fragment `item` of template `items`.

## Template extension methods

```java
import java.math.BigDecimal;
import io.quarkus.qute.TemplateExtension;

@TemplateExtension
class ItemTemplateExtensions {
    static BigDecimal discountedPrice(Item item) {
        return item.price().multiply(new BigDecimal("0.9"));
    }
}
```

Template use: `{item.discountedPrice}`.

- Extension methods must be static, not private, and not `void`. Matching: `matchName`, `matchNames`, `matchRegex`, or `TemplateExtension.ANY` (the extra `String` parameter then receives the property name). `namespace = "str"` exposes `{str:reverse('hello')}`.

## `@TemplateData` and `@TemplateEnum`

```java
import java.math.BigDecimal;
import io.quarkus.qute.TemplateData;
import io.quarkus.qute.TemplateEnum;

@TemplateData
public class ItemView {
    public String name;
    public BigDecimal price;
}

@TemplateEnum
enum Status {
    DRAFT,
    PUBLISHED
}
```

```html
{#if status == Status:PUBLISHED}Live{/if}
```

Generated resolvers avoid reflection. `@TemplateData` ignores non-public members. `@TemplateData(target = BigDecimal.class)` covers a class you do not own.

## Inject beans directly in templates

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Named;
import java.math.BigDecimal;

@Named
@ApplicationScoped
public class PriceFormatter {
    public String currency(BigDecimal value) {
        return "$" + value;
    }
}
```

```html
{inject:priceFormatter.currency(item.price)}
```

`cdi:` and `inject:` expressions are validated at build time.

## Message bundles

```java
import io.quarkus.qute.i18n.Message;
import io.quarkus.qute.i18n.MessageBundle;

@MessageBundle
interface Messages {
    @Message("Hello {name}!")
    String hello(String name);
}
```

Template use: `{msg:hello(user.name)}`.

- Bundle name defaults to `msg`, keys are method names. Each method needs a template (`@Message("...")`, `defaultValue`, or a localized file key), or the build fails.
- Localize with `messages/msg_de.properties` (`hello=Hallo {name}!`) or a `@Localized("de")` subinterface. Select the locale with `setLocale(...)` or `@Localized("de") Messages`. Otherwise `quarkus.default-locale` applies.

## Programmatic rendering

```java
import java.time.LocalDateTime;

String html = report.data("items", items)
        .data("generatedAt", LocalDateTime.now())
        .render();
```

- `render()` blocks. `renderAsync()` returns `CompletionStage<String>`. `createUni()` and `createMulti()` render on each subscription.

## Per-render attributes

```java
import java.util.Locale;
import io.quarkus.qute.TemplateInstance;
import io.quarkus.qute.Variant;

String html = report.data("items", items)
        .setLocale(Locale.GERMAN)
        .setVariant(new Variant(Locale.GERMAN, "text/html", "UTF-8"))
        .setAttribute(TemplateInstance.TIMEOUT, 30000L) // ms, Long or numeric String
        .render();
```

## Cached section

```html
{#cached key=currentUser.username}
  User-specific result: {inject:reports.findResult(currentUser)}
{/cached}
```

- `{#cached}` needs `quarkus-cache`, which registers it with the cache `qute-cache`. Without `key`, all clients share one entry.
- `currentUser` is template data. `reports` is a bean with `@Named("reports")`. Call the slow method inside the section, because values that you pass as template data are computed on every request.

## Global variables

```java
import io.quarkus.qute.TemplateGlobal;

@TemplateGlobal
class Globals {

    static int age = 40;

    @TemplateGlobal(name = "currentUser")
    static String user() {
        return "Mia";
    }
}
```

Template use: `{currentUser}` and `{global:age}`.

## Dynamic and custom templates

`str:eval` and `{#eval}` are not registered by default, because they parse template text at render time. Register them only for trusted strings, in the same observer:

```java
import jakarta.enterprise.event.Observes;
import io.quarkus.qute.EngineBuilder;
import io.quarkus.qute.EvalSectionHelper;
import io.quarkus.qute.StrEvalNamespaceResolver;

class DynamicTemplateSetup {
    void configureEngine(@Observes EngineBuilder builder) {
        builder.addNamespaceResolver(new StrEvalNamespaceResolver());
        builder.addSectionHelper(new EvalSectionHelper.Factory());
    }
}
```

## Testing rendered output

Injected and type-safe templates record renders in the `RenderedResults` CDI bean (`getResults(templateId)`).

## Engine customization

Components added by observing `EngineBuilder` are not checked at build time. Use `@EngineConfiguration` on a `SectionHelperFactory`, `ValueResolver`, `NamespaceResolver`, or `ParserHook` CDI bean for build-time validation. Custom locators are `@Locate("...")` CDI beans; matching templates skip build-time validation.

## Qute Web (Quarkiverse extension)

`quarkus-qute-web` is a Quarkiverse extension. Its version comes from the Quarkus platform BOM. Templates in `src/main/resources/templates/pub/` are served without Java code: `pub/foo.html` answers on `/foo` and `/foo.html`. Use `{http:param('name', 'Quarkus')}` for query values. Static assets and web bundling belong to [../web-http/README.md](../web-http/README.md).

## See Also

- [../web-http/README.md](../web-http/README.md) - Static files and web bundling
