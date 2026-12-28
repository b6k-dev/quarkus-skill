# Quarkus Mailer Reference

Use this module when the task is sending email from Quarkus over SMTP: `Mailer`, `ReactiveMailer`, mail templates, attachments, several SMTP servers, TLS settings, and mock mode in tests.

## Overview

- `quarkus-mailer` sends mail through SMTP using the Vert.x Mail Client.
- `Mailer` is the blocking API. `ReactiveMailer` returns `Uni<Void>`. Both share one implementation.
- In dev and test mode the default mailer runs in mock mode: mail is printed and kept in `MockMailbox` instead of being sent.
- Named mailers are not mocked by default. In dev and test they send real mail to their SMTP host unless you set `mock=true`.

## General guidelines

- Set `%dev,test.quarkus.mailer.<name>.mock=true` for every named mailer.
- Send mail after the transaction commits. A rollback does not take back a mail that was already sent.
- Do not call the blocking `Mailer` from an event-loop method. Return a `ReactiveMailer` `Uni` there.
- Set a sender on each `Mail` with `setFrom`, or set `quarkus.mailer.from` once.
- A reactive send, and any template `send()`, does nothing until the returned `Uni` is subscribed. Return it from a reactive method or call `sendAndAwait()`.
- Keep SMTP credentials in environment variables or a secret store, not in `application.properties`.
- Assert sent mail in tests with `MockMailbox`, not with a real SMTP server.

## Scope split

- Qute template syntax, template locations, and template expressions belong to `templates`.
- Transactions around the code that sends mail belong to `data-datasources`, transactional observers to `cdi-events`.
- Sending mail from a scheduled job belongs to `scheduling`.
- The `@QuarkusTest` setup belongs to `testing`.

## Quick Routing

1. `Mailer`, `ReactiveMailer`, `Mail`, templates, attachments, named mailers -> `api.md`
2. SMTP host, port, TLS, login, and mock keys -> `configuration.md`
3. Endpoint, template, attachment, and test recipes -> `patterns.md`
4. Mail not sent, sent to the wrong place, or failing connections -> `gotchas.md`

## In This Reference

- [api.md](./api.md) - Mailer APIs, `Mail`, templates, attachments, and named mailers
- [configuration.md](./configuration.md) - SMTP, TLS, authentication, and mock keys
- [patterns.md](./patterns.md) - Sending after a commit, templates, attachments, staging, and tests
- [gotchas.md](./gotchas.md) - Common mail pitfalls and fixes

## See Also

- [../scheduling/README.md](../scheduling/README.md) - Sending mail from scheduled jobs
- [../templates/README.md](../templates/README.md) - Qute syntax, template locations, and type-safe templates
- [../cdi-events/README.md](../cdi-events/README.md) - Events and observers that run after a commit
- [../testing/README.md](../testing/README.md) - `@QuarkusTest` and test resources
- [../data-datasources/README.md](../data-datasources/README.md) - Transactions around business code that sends mail
