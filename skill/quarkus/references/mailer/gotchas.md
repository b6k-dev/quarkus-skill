# Quarkus Mailer Gotchas

Symptoms and fixes for sending mail and for the mailbox in tests.

## Mail not sent

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Template or `ReactiveMailer` call logs nothing and sends nothing | The returned `Uni` was not subscribed, for example `hello.to(...).send();` as a statement | Return it from a reactive method, or call `sendAndAwait()` for a blocking send |
| Named mailer sends real mail in dev or in a test | Named mailers are not mocked by default | Set `%dev,test.quarkus.mailer.<name>.mock=true` |
| `IllegalStateException: The current thread cannot be blocked: vert.x-eventloop-thread-N` | `Mailer.send` or `sendAndAwait()` runs on the event loop, for example inside a method that returns `Uni` | Return the `ReactiveMailer` `Uni`, or move the blocking call off the event loop |
| Mail is printed but not delivered in dev | The default mailer is in mock mode in dev and test | Expected. To send real mail from dev mode, set `%dev.quarkus.mailer.mock=false` and an SMTP host |
| Send succeeds, but some recipients get nothing | `approved-recipients` does not match them. The mailer removes them without an error | Set `quarkus.mailer.log-rejected-recipients=true`, and correct the pattern |
| Customer gets a mail for an order that does not exist | The mail was sent inside a transaction that rolled back later | Send it from an `AFTER_SUCCESS` observer, see [patterns.md](./patterns.md#send-only-after-the-transaction-commits) |

## Addresses and headers

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Mail goes to another address than the one at the start of the recipient text | The mailer accepts `name <address>`, so `alice@example.com <eve@example.org>` goes to `eve@example.org` | Accept only plain addresses from users, for example with `@Email` and `@NotBlank` |
| A mail has headers that your code did not set | A display name from user input contains a line feed, as in `"Bob\nReply-To: ...` in front of `<address>`. The mailer checks only the address | Remove line breaks from names before you build `name <address>` |
| `IllegalArgumentException: Unable to send an email, an email address is invalid` | A recipient is not a valid address. The log shows no address | Validate addresses when the user enters them |
| `IllegalArgumentException: subject contains the LF char` | A subject contains CR or LF. The mailer rejects it | Remove line breaks from user input |
| `IllegalArgumentException: header value contains the LF char` | A header value contains CR or LF. The mailer rejects it | Remove line breaks from user input |

## Sender

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Test asserts a sender and `getFrom()` returns `null` | The default sender from `quarkus.mailer.from` is applied when sending and is not stored on the `Mail` in `MockMailbox` | Use `mailbox.getMailMessagesSentTo(address)`. Its messages contain the applied sender |

## Templates and inline images

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Inline image does not show | HTML references the content ID without `cid:` | Use `src="cid:<content-id>"` with the content ID that was passed to `addInlineAttachment` |

## See Also

- [configuration.md](./configuration.md) - Mock, TLS, and login keys
- [patterns.md](./patterns.md) - Testing with `MockMailbox`
