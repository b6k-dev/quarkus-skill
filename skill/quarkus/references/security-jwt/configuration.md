# Quarkus Security JWT Configuration Reference

Use this file for high-value SmallRye JWT verification, decryption, signing, and encryption settings.

## High-value verification properties

| Property | Default | Use when |
|----------|---------|----------|
| `mp.jwt.verify.publickey.location` | - | The verification key should come from classpath, filesystem, or remote JWKS/JWK location |
| `mp.jwt.verify.publickey` | - | The public key should be provided inline instead of by location |
| `mp.jwt.verify.publickey.algorithm` | `RS256` | Verification uses EC signatures such as `ES256` |
| `mp.jwt.verify.issuer` | - | Only tokens from a specific issuer should be accepted |
| `mp.jwt.verify.audiences` | - | The token audience must match one of the allowed values |
| `mp.jwt.verify.clock.skew` | `60` | Validation should tolerate bounded clock drift |
| `mp.jwt.verify.token.age` | - | Tokens older than a fixed age must be rejected |
| `mp.jwt.decrypt.key.location` | - | The service accepts nested tokens, which are signed and then encrypted. Set it only together with a verification key (see [Accept nested tokens](#accept-nested-tokens)) |
| `mp.jwt.token.header` | `Authorization` | The token arrives in a non-default header or via cookies |
| `mp.jwt.token.cookie` | - | The token is carried in a named cookie |

Set both `mp.jwt.verify.issuer` and `mp.jwt.verify.audiences` in every service. A missing property turns off that claim check. Then a token signed with the same key but with another `iss` or `aud` is accepted.

## High-value SmallRye verification properties

| Property | Default | Use when |
|----------|---------|----------|
| `smallrye.jwt.verify.key.location` | `NONE` | A single location should cover either public or symmetric verification keys |
| `smallrye.jwt.verify.algorithm` | - | Symmetric verification must use `HS256`, `HS384`, or `HS512` |
| `smallrye.jwt.verify.key-format` | `ANY` | Key loading should be constrained to PEM, JWK, or another known format |
| `smallrye.jwt.verify.key-provider` | `DEFAULT` | Keys are resolved dynamically, for example from AWS ALB |
| `smallrye.jwt.verify.secretkey` | - | A symmetric key is supplied directly as config |
| `quarkus.smallrye-jwt.blocking-authentication` | `true` for HTTP(S) key locations, otherwise `false` | Remote key resolution can block and should move off the event loop (set `false` to keep it on the event loop) |
| `quarkus.smallrye-jwt.silent` | `false` | Another mechanism, such as form login, should answer requests that have no `Authorization` header. To use form login for pages and tokens for an API, assign the mechanisms by path (see [../security-core/patterns.md](../security-core/patterns.md#pattern-combine-form-login-for-pages-with-bearer-tokens-for-an-api)) |

## High-value token build properties

| Property | Default | Use when |
|----------|---------|----------|
| `smallrye.jwt.sign.key.location` | - | `sign()` or `innerSign()` should load a signing key automatically |
| `smallrye.jwt.sign.key` | - | The signing key value comes from a secret manager or config source |
| `smallrye.jwt.encrypt.key.location` | - | `encrypt()` should load the encryption key automatically |
| `smallrye.jwt.encrypt.key` | - | The encryption key value comes from a secret manager or config source |
| `smallrye.jwt.new-token.signature-algorithm` | `RS256` | New tokens should default to a different signing algorithm |
| `smallrye.jwt.new-token.key-encryption-algorithm` | `RSA-OAEP` | New encrypted tokens should use a different key management algorithm |
| `smallrye.jwt.new-token.content-encryption-algorithm` | `A256GCM` | New encrypted tokens should use a different content encryption algorithm |
| `smallrye.jwt.new-token.lifespan` | `300` | Default token lifetime should change |
| `smallrye.jwt.new-token.issuer` | - | New tokens should get a default `iss` claim |
| `smallrye.jwt.new-token.audience` | - | New tokens should get a default `aud` claim |
| `smallrye.jwt.new-token.add-default-claims` | `true` | Automatic `iat`, `exp`, and `jti` claims should be disabled |

## Typical local verification setup

```properties
mp.jwt.verify.publickey.location=publicKey.pem
mp.jwt.verify.issuer=https://example.com/issuer
mp.jwt.verify.audiences=orders-api
quarkus.native.resources.includes=publicKey.pem
```

## Typical remote JWKS verification setup

```properties
%prod.mp.jwt.verify.publickey.location=https://idp.example.com/realms/app/protocol/openid-connect/certs
%prod.mp.jwt.verify.issuer=https://idp.example.com/realms/app
mp.jwt.verify.audiences=orders-api
```

With `%prod.`, dev and test use generated keys, so a test can build its own token with `Jwt`. Such a token needs the audience too. See [Dev and test behavior](#dev-and-test-behavior).

## Verify with a symmetric JWK set

```properties
smallrye.jwt.verify.key.location=/run/secrets/verify-keys.json
smallrye.jwt.verify.algorithm=HS256
```

The JWK set lists one or more `oct` keys with a `kid`. A token selects its key by the `kid` header. The file holds secret keys, so keep it out of `src/main/resources`. `mp.jwt.verify.publickey.location` is ignored when `smallrye.jwt.verify.key.location` is set.

## Read the token from a cookie

```properties
mp.jwt.token.header=Cookie
mp.jwt.token.cookie=jwt
```

With `Cookie` as the header, the `Authorization` header is not checked unless `smallrye.jwt.always-check-authorization=true`. That property makes JWT auth fall back to `Authorization` when the cookie is absent.

## Map groups from a nested claim

```properties
smallrye.jwt.path.groups=realm/roles
```

Use this when the roles are not in the top-level `groups` claim, for example `{"realm": {"roles": ["User"]}}`. A string value at the path is split with `smallrye.jwt.groups-separator` (default: space).

## Accept nested tokens

```properties
mp.jwt.verify.publickey.location=issuer-public-key.pem
mp.jwt.decrypt.key.location=/run/secrets/jwt-decrypt-key.pem
```

With both keys, a token must be signed by the issuer and then encrypted for this service. Tokens that are only signed or only encrypted get 401.

Never set only the decryption key of an RSA or EC key pair. The service then accepts every token that is encrypted with its public key, so anyone who has the public key can create a token with any user name and any role.

## Configure token building

```properties
smallrye.jwt.sign.key.location=/run/secrets/jwt-private-key.pem
smallrye.jwt.encrypt.key.location=publicKey.pem
smallrye.jwt.new-token.issuer=https://example.com/issuer
smallrye.jwt.new-token.lifespan=900
```

## Dev and test behavior

Dev and test mode only: Quarkus generates a temporary RSA key pair when no verification, decryption, signing, or encryption key is configured. Tokens built with `Jwt` are accepted by the endpoints in that mode.

Dev and test mode also sets the issuer `https://quarkus.io/issuer` as `mp.jwt.verify.issuer` and as `smallrye.jwt.new-token.issuer`. It applies only when neither property is set, even when a key is configured. Tokens built with `Jwt` then carry this `iss`. Set `mp.jwt.verify.issuer=NONE` to turn the default and the issuer check off. Setting only `smallrye.jwt.new-token.issuer` also turns off the default verify issuer, so `iss` is then not checked in dev and test. This is convenient for tests but should not be relied on for production behavior.
