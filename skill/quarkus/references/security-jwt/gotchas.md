# Quarkus Security JWT Gotchas

Common JWT verification, claim injection, and token-building pitfalls.

## Verification and token source

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Token from another application is accepted | `mp.jwt.verify.issuer` or `mp.jwt.verify.audiences` is not set, so that claim is not checked | Set both properties in every service |
| In dev or test, tokens from another issuer get 401 | Dev and test set the default issuer `https://quarkus.io/issuer` when neither `mp.jwt.verify.issuer` nor `smallrye.jwt.new-token.issuer` is set | Set `mp.jwt.verify.issuer` to the real issuer, or `NONE` to turn the check off |
| Valid-looking token is rejected with 401 | `iss` does not match `mp.jwt.verify.issuer`, or `aud` is missing or not in `mp.jwt.verify.audiences` | Align issuer and audience in both token generation and server config |
| Token is never seen by JWT auth | Token was sent in a cookie or custom header but `mp.jwt.token.header` and `mp.jwt.token.cookie` were not configured | Configure the actual token source |
| Bearer header ignored, 401 returned | `mp.jwt.token.header=Cookie` is set and no cookie named `mp.jwt.token.cookie` is sent. `Authorization` is not checked unless `smallrye.jwt.always-check-authorization=true` | Send the cookie, or set `smallrye.jwt.always-check-authorization=true` |
| Token rejected with 401 although `exp` is in the future | `iat` is older than `mp.jwt.verify.token.age` seconds | Issue a fresh token, or raise `mp.jwt.verify.token.age` |
| Expired token is accepted for up to a minute | `mp.jwt.verify.clock.skew` defaults to 60 seconds | Lower `mp.jwt.verify.clock.skew` if the tolerance is too wide |

## Keys and crypto

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Remote JWKS lookup causes event-loop blocking warnings | Key refresh performs network IO on the authentication path, and `quarkus.smallrye-jwt.blocking-authentication` is `false` | Keep it at the default `true` for HTTP(S) key locations |
| Plain signed token gets 401 after a decryption key is added | A decryption key makes encryption mandatory | Send `innerSign().encrypt()` tokens, or remove the decryption key |
| The service accepts tokens that the issuer did not create | Only `mp.jwt.decrypt.key.location` is set. Anyone can encrypt a token with the public key | Also set the verification key of the issuer, and send `innerSign().encrypt()` tokens (see [configuration.md](./configuration.md#accept-nested-tokens)) |

## CDI and claims

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Claim injection as `String` or another simple type fails | Bean is not `@RequestScoped` | Use `@RequestScoped` for direct claim injection |
| A public endpoint that returns `Uni` gives 500 with `Cannot call getIdentity() from the IO thread when lazy authentication is in use` | With `quarkus.http.auth.proactive=false`, the token is verified when `JsonWebToken` or `SecurityIdentity` is first read, and that would block the event loop | Annotate the endpoint with `@Blocking`, or inject `CurrentIdentityAssociation` and use `getDeferredIdentity()` |

## Dev, test, and operational surprises

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Tests pass without configured keys but prod fails | Dev/test generated temporary RSA keys automatically | Configure real verification/signing keys in production-like tests |
| JWT build output is missing expected issuer or audience | Defaults were not configured and claims were not set on the builder | Set claims explicitly or configure `smallrye.jwt.new-token.*` defaults |
