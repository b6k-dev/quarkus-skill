# Quarkus CDI Events Usage Patterns

Use these patterns for repeatable in-process event choreography.

## Pattern: Publish a Local Domain Event After a Successful Transaction

When to use:

- One business action triggers several same-process side effects without hard-coding direct dependencies.

Example:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.enterprise.event.Event;
import jakarta.enterprise.event.Observes;
import jakarta.enterprise.event.TransactionPhase;
import jakarta.inject.Inject;
import jakarta.transaction.Transactional;

record UserRegistered(String username) {
}

@ApplicationScoped
class UserService {
    @Inject
    Event<UserRegistered> events;

    @Inject
    UserRepository repository;

    @Transactional
    void register(String username) {
        repository.save(username);
        events.fire(new UserRegistered(username));
    }
}

@ApplicationScoped
class AuditListener {
    @Inject
    AuditTrail audit;

    void onRegistered(@Observes(during = TransactionPhase.AFTER_SUCCESS) UserRegistered event) {
        audit.write(event.username());
    }
}
```

The audit write runs only if the registration commits. Fired outside a transaction, the same observer runs immediately, so keep the firing method transactional. `@Transactional` comes with `quarkus-hibernate-orm` and `quarkus-agroal`. Without a database, add `quarkus-narayana-jta`.

Use CDI events for local choreography. Move to `messaging` when the event must leave the service.

## Pattern: Start with CDI Events, Then Escalate to an Outbox

When to use:

- A local event flow later needs reliability across process boundaries.

Example:

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.inject.Inject;
import jakarta.transaction.Transactional;

@ApplicationScoped
class UserService {
    @Inject
    UserRepository userRepository;

    @Inject
    OutboxRepository outbox;

    @Transactional
    void register(String username) {
        userRepository.save(username);
        outbox.save("user-registered", username);
    }
}
```

Persist the outbox record in the same transaction as the business write, then publish it to a broker from a separate background component.

## See Also

- [api.md](./api.md) - Observer, async, and transaction phase APIs used above
- [../messaging/README.md](../messaging/README.md) - Broker-backed delivery for the outbox publisher
