# Quarkus Mailer API Reference

Use this file for the mailer APIs, `Mail`, mail templates, attachments, and named mailers.

## Dependencies

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-mailer</artifactId>
</dependency>
```

Add `quarkus-qute` for mail templates:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-qute</artifactId>
</dependency>
```

## Mailer and ReactiveMailer

```java
import io.quarkus.mailer.Mail;
import io.quarkus.mailer.Mailer;
import io.quarkus.mailer.reactive.ReactiveMailer;
import io.smallrye.mutiny.Uni;
import jakarta.inject.Inject;

@Inject
Mailer mailer;

@Inject
ReactiveMailer reactiveMailer;

mailer.send(Mail.withText("to@example.com", "Order received", "Your order was received."));

Uni<Void> sent = reactiveMailer.send(Mail.withText("to@example.com", "Order received", "Your order was received."));
```

- `Mailer.send(Mail...)` returns `void` and blocks until the SMTP server accepts the message.
- `ReactiveMailer.send(Mail...)` returns `Uni<Void>`. Nothing is sent until the `Uni` is subscribed.
- Several `Mail` objects in one call are sent concurrently, in no fixed order. If one fails, the call fails, but the others can still be delivered. Send them one by one when you must know which mail failed.
- When the server cannot be reached or rejects the mail, `Mailer.send` throws a `CompletionException` with the cause, for example `ConnectException` or `SMTPException`. The mailer does not retry.

## Creating `Mail`

```java
Mail mail = Mail.withHtml("to@example.com", "Invoice", "<p>See attached.</p>")
        .setFrom("billing@example.com")
        .addCc("finance@example.com")
        .setReplyTo("support@example.com")
        .addHeader("X-Request-Id", requestId);
```

- `Mail.withText(to, subject, body)` and `Mail.withHtml(to, subject, body)` create the message.
- `setFrom` overrides `quarkus.mailer.from`.
- `addTo`, `addCc`, `addBcc` and `setReplyTo` take addresses.

## Attachments

```java
Mail mail = Mail.withHtml("to@example.com", "Report", "<img src=\"cid:logo@example.com\"/>")
        .addAttachment("report.pdf", new File("report.pdf"), "application/pdf")
        .addInlineAttachment("logo.png", logoBytes, "image/png", "logo@example.com");
```

- `addAttachment(name, byte[] | File, contentType)` adds a file. Files are resolved from the working directory.
- `addInlineAttachment(name, bytes | File, contentType, contentId)` embeds the file in HTML. Reference it as `cid:` plus the content ID without angle brackets.
- Content IDs without angle brackets are wrapped in `<` and `>` automatically.

## Qute templates

A template produces the body. Templates are in `src/main/resources/templates/`. When both `<name>.txt` and `<name>.html` exist, the mail has a text and an HTML body.

Type-safe template. Each `static native` method of a `@CheckedTemplate` class returns a `MailTemplateInstance`. The template location is the enclosing class name and the method name, here `templates/OrderMailer/confirmation.txt`:

```java
import jakarta.enterprise.context.ApplicationScoped;

import io.quarkus.mailer.MailTemplate.MailTemplateInstance;
import io.quarkus.qute.CheckedTemplate;
import io.smallrye.mutiny.Uni;

@ApplicationScoped
public class OrderMailer {

    @CheckedTemplate
    static class Templates {
        static native MailTemplateInstance confirmation(String orderId);
    }

    public Uni<Void> sendConfirmation(String to, String orderId) {
        return Templates.confirmation(orderId)
                .to(to)
                .subject("Order " + orderId)
                .send();
    }
}
```

Record template. A record nested in a class defines the template and its parameters through its components. The template is `templates/RecordMailing/hello.txt`:

```java
import io.quarkus.mailer.MailTemplate.MailTemplateInstance;
import jakarta.enterprise.context.ApplicationScoped;

@ApplicationScoped
public class RecordMailing {

    public record hello(String name) implements MailTemplateInstance {
    }

    public void greet(String to, String name) {
        new hello(name).to(to).subject("Greeting").sendAndAwait();
    }
}
```

Injected template. `@Location` names the template file, and `data` adds parameters. The template is `templates/hello.txt`:

```java
import io.quarkus.mailer.MailTemplate;
import io.quarkus.qute.Location;

@Inject
@Location("hello")
MailTemplate hello;

hello.to("to@example.com")
        .subject("Greeting")
        .data("name", "John")
        .sendAndAwait();
```

- `send()` returns `Uni<Void>` and sends only when subscribed. A bare `hello.to(...).send();` statement sends nothing. Return the `Uni` or call `sendAndAwait()`.
- Qute escapes values in `.html` templates, so a `<` in user input cannot add markup. Values in `.txt` templates are not escaped.

## Named mailers

Each named mailer has its own `quarkus.mailer.<name>.*` keys and is selected with `@MailerName`:

```java
import io.quarkus.mailer.MailerName;

@Inject
@MailerName("aws")
Mailer awsMailer;

@Inject
@MailerName("aws")
@Location("hello")
MailTemplate awsHello;
```

Inject `Mailer`, `ReactiveMailer`, `MailTemplate`, and `MockMailbox` with the qualifier. The unqualified injection is the default mailer. For the configuration, including mock mode, see [patterns.md](./patterns.md#several-smtp-servers).

## Sent mail event

The mailer fires a `SentMail` CDI event after each mail that was sent, also in mock mode. Use it for an audit log:

```java
import io.quarkus.mailer.SentMail;
import jakarta.enterprise.event.Observes;

void onSent(@Observes SentMail mail) {
    audit.record(mail.to(), mail.subject());
}
```

## MockMailbox

```java
import io.quarkus.mailer.MockMailbox;

@Inject
MockMailbox mailbox;

mailbox.getMailsSentTo("to@example.com");         // List<Mail>, as your code created it
mailbox.getMailMessagesSentTo("to@example.com");  // List<io.vertx.ext.mail.MailMessage>, with the default sender applied
mailbox.getTotalMessagesSent();                   // counts recipients: one mail to two addresses gives 2
mailbox.clear();
```

Only a mailer in mock mode fills its `MockMailbox`. See [patterns.md](./patterns.md#testing-sent-mail).

## See Also

- [configuration.md](./configuration.md) - SMTP and mock keys
- [patterns.md](./patterns.md) - Full recipes for services, templates, and tests
- [gotchas.md](./gotchas.md) - Mail that is not sent or not visible in tests
