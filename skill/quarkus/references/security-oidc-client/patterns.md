# Security OIDC Client Usage Patterns

Use these patterns to keep outbound token acquisition and propagation explicit at the service boundary. Single API calls are in [api.md](./api.md), settings in [configuration.md](./configuration.md).

## Pattern: Service calls another service as itself

When to use:

- The downstream API authorizes the caller as a workload or backend service.
- No end-user identity should be forwarded.

Example:

Add `quarkus-rest-client-oidc-filter`, then configure the OIDC client and the REST client:

```properties
%prod.quarkus.oidc-client.auth-server-url=https://idp.example.com/realms/acme
%prod.quarkus.oidc-client.client-id=orders-service
%prod.quarkus.oidc-client.credentials.secret=${OIDC_CLIENT_SECRET}
%prod.quarkus.rest-client.catalog-api.url=https://catalog.example.com
```

```java
import io.quarkus.oidc.client.filter.OidcClientFilter;
import io.smallrye.mutiny.Uni;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@Path("/catalog")
@RegisterRestClient(configKey = "catalog-api")
@OidcClientFilter
public interface CatalogClient {
    @GET
    Uni<String> get();
}
```

The default grant, `client_credentials`, gives a token that represents the calling service, not a user. Prefer `@OidcClientFilter` over manual header assembly when the token source is always the same.

## Pattern: Different downstreams need different clients

When to use:

- Downstreams require different scopes, audiences, or credentials.

Steps:

1. Define one named OIDC client per downstream. See [configuration.md](./configuration.md#named-clients).
2. Name it on the REST client of that downstream: `@OidcClientFilter("inventory")`, `@OidcClientFilter("payments")`.
3. In your own code, inject `Tokens` or `OidcClient` with `@NamedOidcClient("payments")`.

## Pattern: Refresh the token after a downstream 401 for one REST client

When to use:

- A downstream can reject a token before it expires, for example after a key change. The filter below marks the token as invalid after a `401`, so the next call gets a new one.

Example:

```java
import io.quarkus.oidc.client.reactive.filter.runtime.AbstractOidcClientRequestReactiveFilter;
import jakarta.annotation.Priority;
import jakarta.ws.rs.Priorities;

@Priority(Priorities.AUTHENTICATION)
public class RefreshOnUnauthorizedFilter extends AbstractOidcClientRequestReactiveFilter {
    @Override
    protected boolean refreshOnUnauthorized() {
        return true;
    }
}
```

```java
import io.smallrye.mutiny.Uni;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import org.eclipse.microprofile.rest.client.annotation.RegisterProvider;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@Path("/inventory")
@RegisterRestClient(configKey = "inventory-api")
@RegisterProvider(RefreshOnUnauthorizedFilter.class)
public interface InventoryClient {
    @GET
    Uni<String> get();
}
```

Register the custom filter instead of enabling `quarkus.rest-client-oidc-filter.refresh-on-unauthorized` globally.

The call that got the `401` still fails. To repeat it with the new token, add `quarkus-smallrye-fault-tolerance` and retry once in the class that uses the client:

```java
import io.smallrye.faulttolerance.api.RetryWhen;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.ws.rs.WebApplicationException;
import java.util.function.Predicate;
import org.eclipse.microprofile.faulttolerance.Retry;
import org.eclipse.microprofile.rest.client.inject.RestClient;

@ApplicationScoped
public class InventoryGateway {
    @Inject
    @RestClient
    InventoryClient client;

    @Retry(maxRetries = 1)
    @RetryWhen(exception = Unauthorized.class)
    public Uni<String> stock() {
        return client.get();
    }

    public static class Unauthorized implements Predicate<Throwable> {
        @Override
        public boolean test(Throwable failure) {
            return failure instanceof WebApplicationException e && e.getResponse().getStatus() == 401;
        }
    }
}
```

Without the filter, the retry sends the same token again. Parallel calls that fail together share the new token.

## Pattern: Inspect token endpoint responses

When to use:

- Token endpoint responses need custom logging or body adjustments before Quarkus reads them.

Example:

```java
import io.quarkus.arc.Unremovable;
import io.quarkus.oidc.common.OidcEndpoint;
import io.quarkus.oidc.common.OidcEndpoint.Type;
import io.quarkus.oidc.common.OidcResponseFilter;
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;
import org.jboss.logging.Logger;

@ApplicationScoped
@Unremovable
@OidcEndpoint(Type.TOKEN)
public class TokenResponseLogger implements OidcResponseFilter {
    private static final Logger LOG = Logger.getLogger(TokenResponseLogger.class);

    @Override
    public Uni<Void> filter(OidcResponseFilterContext responseContext) {
        if (responseContext.statusCode() == 200) {
            LOG.debugf("Token response content type: %s", responseContext.responseHeaders().get("Content-Type"));
        }
        return Uni.createFrom().voidItem();
    }
}
```

The example logs at debug level, so set the level of its log category to `DEBUG` to see the output. Restrict the filter with `@OidcEndpoint` and use `responseContext.requestProperties()` for request data such as the grant type.

## Pattern: Forward the current user token to one downstream hop

When to use:

- The downstream must act on behalf of the currently authenticated caller.
- The propagated token is meant for that downstream boundary.

Steps:

1. Protect the endpoint that makes the call, for example with `quarkus-oidc`, so that a user token exists. Without one, the REST client call fails with `401` and nothing is sent. See [../security-oidc/README.md](../security-oidc/README.md).
2. Add `quarkus-rest-client-oidc-token-propagation`, and put `@AccessToken` on the REST client. See [api.md](./api.md#propagate-the-incoming-access-token).
3. Check that the downstream accepts the audience of the token. If it expects a token of its own, exchange the token instead.

## Pattern: Exchange before forwarding in multi-hop service chains

When to use:

- `Client -> Service A -> Service B` should not reuse the exact same bearer token end to end.
- Service B must receive a token with a new audience, issuer context, or reduced scope.

Steps:

1. In the identity provider, allow the client of Service A to exchange tokens.
2. Configure a named OIDC client with `grant.type=exchange` and the audience of Service B. See [configuration.md](./configuration.md#exchange-token-setup-for-multi-hop-calls).
3. Name that client on the REST client: `@AccessToken(exchangeTokenClient = "ledger-exchange")`. See [api.md](./api.md#exchange-a-propagated-token-before-forwarding-it).

Prefer exchange over raw propagation for internal service chains where trust boundaries matter.

## Pattern: Keep token logic in the integration adapter

When to use:

- Application services should not know how tokens are fetched, refreshed, or forwarded.

Example:

```java
import io.smallrye.mutiny.Uni;
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import org.eclipse.microprofile.rest.client.inject.RestClient;

@ApplicationScoped
public class LedgerGateway {
    @Inject
    @RestClient
    LedgerClient client;

    public Uni<String> entries() {
        return client.entries();
    }
}
```

Hide `Tokens`, `OidcClient`, and propagation annotations inside the gateway layer so domain code stays transport- and auth-light.

## Pattern: Use manual token passing only when token choice is per call

When to use:

- The token depends on runtime data such as tenant, user, or an explicit exchange result.

Example:

```java
return tokensHelper.getTokens(client)
        .onItem().transformToUni(tokens -> downstream.get("Bearer " + tokens.getAccessToken()));
```

Manual header passing is a deliberate escape hatch, not the default for a stable client boundary.

## See Also

- [../security-oidc/README.md](../security-oidc/README.md) - Verification of the user token that is passed on
- [../fault-tolerance/README.md](../fault-tolerance/README.md) - Retries, timeouts, and circuit breakers around the client
