# Quarkus Mailer Configuration Reference

Use this file for the SMTP, TLS, authentication, and mock-mode keys of the mailer.

## High-value properties

| Property | Default | Use when |
|----------|---------|----------|
| `quarkus.mailer.host` | `localhost` | Pointing at the SMTP server |
| `quarkus.mailer.port` | `25`, also with TLS | The server uses another port, usually 587 for STARTTLS and 465 for TLS from the start |
| `quarkus.mailer.username` | - | Authenticating with SMTP |
| `quarkus.mailer.password` | - | Authenticating with SMTP. Use an environment variable |
| `quarkus.mailer.from` | - | Setting one sender for all mail that has no `setFrom` |
| `quarkus.mailer.mock` | dev and test: `true` for the default mailer, `false` otherwise | Forcing mock mode on or off |
| `quarkus.mailer.approved-recipients` | - | Sending only to addresses that match a pattern, for example in staging |
| `quarkus.mailer.log-rejected-recipients` | `false` | Logging the recipients that `approved-recipients` removed |
| `quarkus.mailer.tls` | - | Connecting with TLS from the start (SMTPS) |
| `quarkus.mailer.start-tls` | `OPTIONAL` | Upgrading a plain connection with STARTTLS: `DISABLED`, `OPTIONAL`, `REQUIRED` |
| `quarkus.mailer.tls-configuration-name` | - | Using a named TLS configuration from the TLS registry |
| `quarkus.mailer.login` | `NONE` | Choosing when to log in: `NONE` logs in if the server supports it and credentials are set, `DISABLED` never logs in, `REQUIRED` fails when login is not possible, `XOAUTH2` uses Gmail OAuth2 tokens |
| `quarkus.mailer.auth-methods` | - | Limiting the SMTP authentication methods |
| `quarkus.mailer.timeout` | `60S` | Changing how long a blocking `Mailer.send` waits |
| `quarkus.mailer.max-pool-size` | `10` | Limiting open SMTP connections |
| `quarkus.mailer.cache-attachments` | `false` | Buffering attachment streams to a temporary file (build time) |

Named mailers use `quarkus.mailer."<name>".*` with the same keys. The mock default for a named mailer is `false`, so a named mailer sends real mail in dev and test unless you set `mock=true`.

With the defaults, the mailer connects without TLS, sends `STARTTLS` when the server advertises it, and logs in when `username` and `password` are set.

## Production SMTP with STARTTLS

The connection starts without TLS and upgrades before the login. With `start-tls=REQUIRED`, sending fails if the server does not offer the upgrade.

```properties
%prod.quarkus.mailer.host=${SMTP_HOST}
%prod.quarkus.mailer.port=587
%prod.quarkus.mailer.start-tls=REQUIRED
%prod.quarkus.mailer.login=REQUIRED
%prod.quarkus.mailer.username=${SMTP_USER}
%prod.quarkus.mailer.password=${SMTP_PASSWORD}
%prod.quarkus.mailer.from=${MAIL_FROM}
```

If you also set `tls-configuration-name`, add `quarkus.mailer.tls=false`. Otherwise the connection uses TLS from the start.

## Production SMTP over TLS from the start

```properties
%prod.quarkus.mailer.host=${SMTP_HOST}
%prod.quarkus.mailer.port=465
%prod.quarkus.mailer.tls=true
%prod.quarkus.mailer.username=${SMTP_USER}
%prod.quarkus.mailer.password=${SMTP_PASSWORD}
```

## Custom trust store for a private certificate

```properties
%prod.quarkus.mailer.tls-configuration-name=my-mailer
%prod.quarkus.tls.my-mailer.trust-store.p12.path=/etc/certs/mailer-truststore.p12
%prod.quarkus.tls.my-mailer.trust-store.p12.password=${TRUSTSTORE_PASSWORD}
```

## Gmail with an app password

```properties
%prod.quarkus.mailer.host=smtp.gmail.com
%prod.quarkus.mailer.port=587
%prod.quarkus.mailer.start-tls=REQUIRED
%prod.quarkus.mailer.auth-methods=DIGEST-MD5 CRAM-SHA256 CRAM-SHA1 CRAM-MD5 PLAIN LOGIN
%prod.quarkus.mailer.username=${GMAIL_USER}
%prod.quarkus.mailer.password=${GMAIL_APP_PASSWORD}
```

Requires an app password from the Google account security page.

## See Also

- [api.md](./api.md) - `Mailer`, `Mail`, and named mailer injection
- [patterns.md](./patterns.md) - Testing with `MockMailbox`
- [gotchas.md](./gotchas.md) - Mail that fails to send or is not visible in tests
