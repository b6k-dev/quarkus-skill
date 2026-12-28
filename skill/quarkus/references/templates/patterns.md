# Quarkus Templates Usage Patterns (Qute)

Use these patterns for repeatable Qute and server-side rendering workflows.

## Pattern: Bootstrap server-side HTML with REST + Qute

When to use:

- You are building HTML endpoints rendered on the server.

Command:

```bash
quarkus create app com.acme:catalog-ui --extension='rest,qute,rest-qute' --no-code
```

If pages should be served directly from `templates/pub`, add `io.quarkiverse.qute.web:quarkus-qute-web`.

## Pattern: Prefer type-safe templates per resource

When to use:

- A resource owns one or more views and you want build-time validation.

Example:

```java
import java.util.List;
import io.quarkus.qute.CheckedTemplate;
import io.quarkus.qute.TemplateInstance;
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/orders")
public class OrderResource {

    @Inject
    OrderService service;

    @CheckedTemplate
    public static class Templates {
        public static native TemplateInstance list(List<OrderView> orders);
        public static native TemplateInstance detail(OrderView order);
    }

    @GET
    public TemplateInstance list() {
        return Templates.list(service.list());
    }
}
```

Place templates under `src/main/resources/templates/OrderResource/`.

## Pattern: Keep templates declarative with extensions

When to use:

- A view needs computed properties or lightweight formatting.

Example:

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import io.quarkus.qute.TemplateExtension;

@TemplateExtension
public class MoneyExtensions {
    public static String currency(BigDecimal value) {
        return "$" + value.setScale(2, RoundingMode.HALF_UP);
    }
}
```

```html
{order.total.currency}
```

Prefer this over embedding formatting logic into template sections. When `total` can be `null`, give a default, because an expression on a `null` value fails with a `TemplateException`: `{order.total.currency ?: 'n/a'}`.

## Pattern: Share layouts with `include` and tags

When to use:

- Multiple pages reuse the same shell, header, or repeated component.

Example:

```html
{#include layout/base}
  {#title}Orders{/title}
  <main>
    {#orderTable orders=orders /}
  </main>
{/include}
```

Use `include` for page layout inheritance and `templates/tags/*` for reusable components. This page needs two more files: `templates/layout/base.html` with `{#insert title}` and `{#insert}` (see [api.md](./api.md#layouts-with-include-and-insert)), and `templates/tags/orderTable.html`, which reads its parameter as `{orders}`.

## Pattern: Show validation errors next to the form fields

When to use:

- An HTML form is processed on the server. Invalid input should show the same page again, with the entered values and a message at each wrong field.

Add `quarkus-hibernate-validator`. Do not put `@Valid` on the parameter: it would answer with an error report instead of the page. Call the `Validator` in the method:

```java
import io.quarkus.qute.CheckedTemplate;
import io.quarkus.qute.TemplateInstance;
import jakarta.inject.Inject;
import jakarta.validation.ConstraintViolation;
import jakarta.validation.Validator;
import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import jakarta.ws.rs.BeanParam;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.core.Response;
import java.net.URI;
import java.util.Map;
import java.util.stream.Collectors;
import org.jboss.resteasy.reactive.RestForm;

@Path("/register")
public class RegistrationPage {
    public static class RegistrationForm {
        @RestForm
        @NotBlank
        @Email
        public String email;

        @RestForm
        @NotBlank
        @Size(min = 12, max = 100)
        public String password;
    }

    @CheckedTemplate
    static class Templates {
        static native TemplateInstance register(RegistrationForm form, Map<String, String> errors);
    }

    @Inject
    Validator validator;

    @GET
    public TemplateInstance show() {
        return Templates.register(new RegistrationForm(), Map.of());
    }

    @POST
    public Response submit(@BeanParam RegistrationForm form) {
        Map<String, String> errors = validator.validate(form).stream()
                .collect(Collectors.toMap(
                        violation -> violation.getPropertyPath().toString(),
                        ConstraintViolation::getMessage,
                        (first, second) -> first));
        if (!errors.isEmpty()) {
            return Response.status(Response.Status.BAD_REQUEST)
                    .entity(Templates.register(form, errors))
                    .build();
        }
        // store the account, then redirect
        return Response.seeOther(URI.create("/login")).build();
    }
}
```

`src/main/resources/templates/RegistrationPage/register.html`:

```html
<form action="/register" method="post">
    <input type="hidden" name="{inject:csrf.parameterName}" value="{inject:csrf.token}">

    <label>E-mail <input name="email" value="{form.email ?: ''}"></label>
    {#if errors.email??}<p class="error">{errors.email}</p>{/if}

    <label>Password <input name="password" type="password"></label>
    {#if errors.password??}<p class="error">{errors.password}</p>{/if}

    <button>Register</button>
</form>
```

- The hidden field needs `quarkus-rest-csrf` (see [../security-core/patterns.md](../security-core/patterns.md#pattern-protect-forms-and-ajax-requests-with-csrf-tokens)). Leave it out without that extension.
- Report errors that only the database can find, such as a duplicate name, the same way: put a message for the field into the map.
- The messages follow the browser's language when `quarkus.locales` lists it (see [../validation/README.md](../validation/README.md)).

## Pattern: Render partial updates with fragments

When to use:

- An endpoint returns only a part of a page, for example for htmx or `fetch()`.

Example, `templates/OrderResource/list.html`:

```html
<table>
{#for order in orders}
{#fragment row}
<tr><td>{order.id}</td><td>{order.status}</td></tr>
{/fragment}
{/for}
</table>
```

The page and the fragment share one checked template class. The method name is `<template>$<fragment>`:

```java
import io.quarkus.qute.CheckedTemplate;
import io.quarkus.qute.TemplateInstance;
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.PathParam;
import jakarta.ws.rs.Produces;
import jakarta.ws.rs.core.MediaType;
import java.util.List;

@Path("/orders")
@Produces(MediaType.TEXT_HTML)
public class OrderResource {

    @Inject
    OrderService service;

    @CheckedTemplate
    public static class Templates {
        public static native TemplateInstance list(List<OrderView> orders);
        public static native TemplateInstance list$row(OrderView order);
    }

    @GET
    public TemplateInstance list() {
        return Templates.list(service.list());
    }

    @GET
    @Path("/{id}/row")
    public TemplateInstance row(@PathParam("id") long id) {
        return Templates.list$row(service.find(id));
    }
}
```

## Pattern: Render emails, reports, and exports outside HTTP

When to use:

- Output is generated in schedulers, jobs, messaging consumers, or services.

Example:

```java
import java.util.List;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import io.quarkus.qute.Location;
import io.quarkus.qute.Template;

@ApplicationScoped
class ReportService {

    @Inject
    @Location("reports/daily")
    Template daily;

    String render(List<LineItem> items) {
        return daily.data("items", items).render();
    }
}
```

Return `String` when you need to persist, email, or attach the rendered output. Sending the mail is covered by [../mailer/README.md](../mailer/README.md).

## Pattern: Localize copy with message bundles

When to use:

- UI strings must support more than one locale.

Declare the bundle interface with the default texts (see [api.md](./api.md#message-bundles)). Add one file per locale, for example `src/main/resources/messages/msg_de.properties`:

```properties
hello=Hallo {name}!
```

A `TemplateInstance` returned from a REST resource uses the `Accept-Language` header. Everywhere else, call `setLocale(...)` on the instance.

## See Also

- [../validation/README.md](../validation/README.md) - Constraints, custom messages, and message languages
- [../security-core/README.md](../security-core/README.md) - Form login and CSRF protection
- [../mailer/README.md](../mailer/README.md) - Mail templates, attachments, and delivery
