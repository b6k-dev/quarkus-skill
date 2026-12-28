# Quarkus Security JWT Usage Patterns

Use these patterns for repeatable bearer-token verification and token-building workflows.

## Pattern: Secure a service with locally verified bearer tokens

When to use:

- The service receives JWT bearer tokens and only needs local signature and claim verification.
- Browser login redirects and token acquisition are out of scope.

Command:

```bash
quarkus create app com.acme:orders --extension='rest,smallrye-jwt' --no-code
```

Configuration:

```properties
mp.jwt.verify.publickey.location=publicKey.pem
mp.jwt.verify.issuer=https://example.com/issuer
mp.jwt.verify.audiences=orders-api
```

Endpoint:

```java
import jakarta.annotation.security.RolesAllowed;
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.jwt.JsonWebToken;

@Path("/orders")
public class OrderResource {
    @Inject
    JsonWebToken jwt;

    @GET
    @RolesAllowed("User")
    public String list() {
        return jwt.getName();
    }
}
```

## Pattern: Inject claims directly in request scope

When to use:

- Endpoint code only needs a small number of claims as typed fields.

Example:

```java
import jakarta.enterprise.context.RequestScoped;
import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.jwt.Claim;
import org.eclipse.microprofile.jwt.Claims;

@Path("/profile")
@RequestScoped
public class ProfileResource {
    @Inject
    @Claim(standard = Claims.birthdate)
    String birthdate;

    @GET
    public String get() {
        return birthdate;
    }
}
```

Use `JsonWebToken` instead when request scope is inconvenient or many claims are needed.

## Pattern: Parse a token that is outside standard bearer auth

When to use:

- The token is in a payload, cookie, message, or custom integration boundary.

Example:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import io.smallrye.jwt.auth.principal.JWTParser;

@ApplicationScoped
public class CookieTokenService {
    @Inject
    JWTParser parser;

    String subject(String token) throws Exception {
        return parser.parse(token).getName();
    }
}
```

If the token uses a per-request secret or key, call `parser.verify(...)` or `parser.decrypt(...)` with that key.

## Pattern: Issue signed service tokens

When to use:

- Tests, internal tools, or token-issuing services need to mint JWTs directly.

Configuration:

```properties
smallrye.jwt.sign.key.location=/run/secrets/jwt-private-key.pem
smallrye.jwt.new-token.issuer=https://example.com/issuer
smallrye.jwt.new-token.lifespan=900
```

Example:

```java
import java.util.Set;

import io.smallrye.jwt.build.Jwt;

String token = Jwt.upn("jdoe@quarkus.io")
        .groups(Set.of("User"))
        .claim("tenant", "acme")
        .sign();
```

The issuer comes from `smallrye.jwt.new-token.issuer` when the builder does not set `iss`. See [api.md](./api.md) for the builder calls.

## Pattern: Rotate symmetric keys with a JWK set

When to use:

- Several symmetric keys must verify tokens during a key rollover.
- Each key has a `kid` in a JWK set.

Configuration:

```properties
smallrye.jwt.verify.key.location=/run/secrets/verify-keys.json
smallrye.jwt.verify.algorithm=HS256
```

Each token selects its verification key by the `kid` header. Sign with a key by setting `smallrye.jwt.sign.key.location` to the JWK file, `smallrye.jwt.sign.key.id` to its `kid`, and `smallrye.jwt.new-token.signature-algorithm=HS256` for symmetric keys. Or call `.jws().algorithm(SignatureAlgorithm.HS256).keyId("k2")` on the builder. See [configuration.md](./configuration.md) for the JWK set format.

## Pattern: Sign first, then encrypt sensitive claims

When to use:

- Claims are sensitive and the receiver must validate both integrity and confidentiality.

Configuration:

```properties
smallrye.jwt.sign.key.location=/run/secrets/jwt-private-key.pem
smallrye.jwt.encrypt.key.location=service-public-key.pem
```

Example:

```java
import io.smallrye.jwt.build.Jwt;

String token = Jwt.claim("ssn", "123-45-6789")
        .issuer("https://example.com/issuer")
        .innerSign()
        .encrypt();
```

Do not send tokens that are only encrypted with a public key. The receiver cannot know who created them (see [configuration.md](./configuration.md#accept-nested-tokens)).

## Pattern: Stay on JWT, move to OIDC only when needed

When to use:

- You are deciding between local JWT verification and a full identity-provider integration.

Choose SmallRye JWT when:

- The service validates self-contained JWTs with configured keys and claims.
- Service-to-service bearer auth is enough.

Move to OIDC when:

- The app needs authorization code flow, provider discovery, opaque token introspection, logout, or richer IdP-managed lifecycle behavior.
