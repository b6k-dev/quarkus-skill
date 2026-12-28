# Quarkus Mailer Patterns

Use this file for task-shaped recipes. API details are in [api.md](./api.md); keys are in [configuration.md](./configuration.md).

## Send a confirmation from a service

```java
import io.quarkus.mailer.Mail;
import io.quarkus.mailer.Mailer;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;

@ApplicationScoped
public class OrderMailer {

    @Inject
    Mailer mailer;

    public void sendConfirmation(String to, String orderId) {
        mailer.send(Mail.withText(to, "Order " + orderId, "Your order " + orderId + " was received."));
    }
}
```

`Mailer` blocks until the SMTP server accepts the message. In reactive code, use `ReactiveMailer` and return its `Uni`.

## Send only after the transaction commits

A mail sent inside a transaction goes out even when the transaction rolls back later. Fire an event instead, and send from an observer that runs after the commit:

```java
import io.quarkus.mailer.Mail;
import io.quarkus.mailer.Mailer;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Event;
import jakarta.enterprise.event.Observes;
import jakarta.enterprise.event.TransactionPhase;
import jakarta.inject.Inject;
import jakarta.transaction.Transactional;

public record OrderPlaced(String email, String orderId) {
}

@ApplicationScoped
public class OrderService {

    @Inject
    Event<OrderPlaced> placed;

    @Transactional
    public void place(String email, String orderId) {
        // save the order
        placed.fire(new OrderPlaced(email, orderId));
    }
}

@ApplicationScoped
public class OrderNotifications {

    @Inject
    Mailer mailer;

    void onOrderPlaced(@Observes(during = TransactionPhase.AFTER_SUCCESS) OrderPlaced order) {
        mailer.send(Mail.withText(order.email(), "Order " + order.orderId(), "Your order was received."));
    }
}
```

`@Transactional` comes with `quarkus-hibernate-orm` and `quarkus-agroal`. The order stays committed when the mail fails, and nobody retries the mail. If it must not get lost, store it in a table and send it from a [scheduled job](../scheduling/README.md).

## Send a Qute template from a reactive endpoint

Return the `Uni` of the template from the endpoint, so that Quarkus subscribes to it. `OrderMailer` is the type-safe template bean from [api.md](./api.md#qute-templates):

```java
import io.smallrye.mutiny.Uni;
import jakarta.inject.Inject;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;

@Path("/orders/{id}/confirmation")
public class ConfirmationResource {

    @Inject
    OrderRepository orders;

    @Inject
    OrderMailer mailer;

    @POST
    public Uni<Void> resend(String id) {
        return orders.findEmail(id)
                .chain(email -> mailer.sendConfirmation(email, id));
    }
}
```

## Attachments and an inline image

Pass the bytes or the file and set the content type. Reference the inline image from HTML with `cid:`:

```java
Mail mail = Mail.withHtml(to, "Report", "<p>Logo:</p><img src=\"cid:logo@example.com\"/>")
        .addAttachment("report.csv", reportBytes, "text/csv")
        .addInlineAttachment("logo.png", logoBytes, "image/png", "logo@example.com");

mailer.send(mail);
```

## Several SMTP servers

Configure a second mailer with its own keys, then inject it with `@MailerName`. Turn on mock mode for it, because only the default mailer is mocked in dev and test:

```properties
%prod.quarkus.mailer.aws.host=${SES_HOST}
quarkus.mailer.aws.from=alerts@example.com
%dev,test.quarkus.mailer.aws.mock=true
```

```java
import io.quarkus.mailer.Mailer;
import io.quarkus.mailer.MailerName;
import jakarta.inject.Inject;

@Inject
@MailerName("aws")
Mailer alerts;
```

In a test, inject `MockMailbox` with the same qualifier to see the mails of that mailer.

## Real mail in staging, but only to your team

```properties
%staging.quarkus.mailer.approved-recipients=.*@example\\.com
%staging.quarkus.mailer.log-rejected-recipients=true
```

The mailer removes every other recipient. If none is left, it sends nothing. In both cases the call succeeds.

## Testing sent mail

Assert on `MockMailbox`. Clear it before each test:

```java
import static org.junit.jupiter.api.Assertions.assertEquals;

import java.util.List;

import jakarta.inject.Inject;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import io.quarkus.mailer.Mail;
import io.quarkus.mailer.MockMailbox;
import io.quarkus.test.junit.QuarkusTest;

@QuarkusTest
class OrderMailerTest {

    static final String TO = "buyer@example.com";

    @Inject
    MockMailbox mailbox;

    @Inject
    OrderMailer orderMailer;

    @BeforeEach
    void clear() {
        mailbox.clear();
    }

    @Test
    void sendsConfirmation() {
        orderMailer.sendConfirmation(TO, "42");

        List<Mail> sent = mailbox.getMailsSentTo(TO);

        assertEquals(1, sent.size());
        assertEquals("Order 42", sent.get(0).getSubject());
    }
}
```

A method that returns a `Uni` sends nothing until someone subscribes. In the test, call `orderMailer.sendConfirmation(TO, "42").await().indefinitely()`.

`Mail` does not contain the default sender from `quarkus.mailer.from`. To check the sender, use `mailbox.getMailMessagesSentTo(TO).get(0).getFrom()`.

## See Also

- [../cdi-events/README.md](../cdi-events/README.md) - Transaction phases of observers
- [../testing/README.md](../testing/README.md) - `@QuarkusTest` setup and test profiles
- [../templates/README.md](../templates/README.md) - Qute template syntax for mail bodies
- [../scheduling/README.md](../scheduling/README.md) - Recurring jobs, for example to send stored mail again
