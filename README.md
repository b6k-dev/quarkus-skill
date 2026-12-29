# Quarkus Skill for AI Coding Assistants

[![skills.sh installs](https://skills.sh/b/b6k-dev/quarkus-skill)](https://skills.sh/b6k-dev/quarkus-skill)

Quarkus agent skill for Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode, and other AI coding assistants. It gives the assistant reference docs for the Quarkus platform.

Use this repository to get concise, example-first guidance for building and troubleshooting Quarkus applications. The references are verified against Quarkus 3.40 (LTS).

## Why use it

Quarkus renames extensions and properties between versions, and AI assistants often write the names they learned from older code. A removed extension fails the build. A removed property is only ignored with a warning. The skill gives the assistant the current names:

| Older name | Current name |
|------------|--------------|
| `quarkus-resteasy-reactive` | `quarkus-rest` |
| `quarkus-smallrye-reactive-messaging-kafka` | `quarkus-messaging-kafka` |
| `quarkus.hibernate-orm.database.generation` | `quarkus.hibernate-orm.schema-management.strategy` |
| `quarkus.http.cors=true` | `quarkus.http.cors.enabled=true` |

Each module has an API reference, configuration, usage patterns, and known pitfalls. The assistant reads only the modules that the task needs.

## Coverage

| Area | Topics |
|------|--------|
| Core | CDI and lifecycle, configuration, threading and Mutiny, scheduling, mail, command-line apps |
| Web | REST, HTTP server, validation, WebSockets, GraphQL, OpenAPI, Qute templates |
| Data | Datasources, Hibernate ORM, Panache, Quarkus Data, reactive SQL, migrations, search, MongoDB, Redis, caching |
| Messaging and events | Kafka, AMQP, RabbitMQ, Pulsar, MQTT, CDI events, Vert.x event bus, Signals |
| Service communication | REST and gRPC clients, fault tolerance |
| Security | OIDC, token propagation, JWT, identity stores, passkeys, security tests |
| Observability | Logging, health, metrics, tracing |
| Build and deploy | CLI, Maven, Gradle, testing, Dev Services, jars, native image, containers, Kubernetes |

[`skill/quarkus/SKILL.md`](skill/quarkus/SKILL.md) routes a task to the right reference module.

Not covered: extension development, Kotlin, the Spring compatibility extensions, and serverless functions.

## Install

```bash
npx skills add b6k-dev/quarkus-skill
```

The [skills CLI](https://github.com/vercel-labs/skills) finds the coding assistants on your machine and installs the skill for the current project. Add `-g` to install it for all your projects, or `-a <agent>` to choose the assistant yourself.

### Claude Code plugin

In Claude Code, you can install the skill as a plugin instead:

```text
/plugin marketplace add b6k-dev/quarkus-skill
/plugin install quarkus@quarkus-skill
```

Use one of the two methods, not both. Otherwise Claude Code lists the skill twice.

## Usage

Once installed, the skill appears in your AI coding assistant's list of available skills. The assistant loads it automatically when it works on a Quarkus task. You can also ask for it by name:

```text
Use the quarkus skill to add a REST API with validation and OpenAPI docs
```

## Update

```bash
npx skills update quarkus
```

For the Claude Code plugin:

```bash
claude plugin marketplace update quarkus-skill
claude plugin update quarkus@quarkus-skill
```

If you installed an earlier version with `install.sh`, delete `.opencode/skills/quarkus` and `.opencode/command/quarkus.md` first, then install the skill as shown above. A global installation has both below `~/.config/opencode`.

## Related projects

- [Quarkus Agent MCP](https://quarkus.io/guides/agent-mcp) is the official MCP server for Quarkus. It creates and runs applications, searches the documentation, and connects the assistant to Dev MCP. It needs JBang. This skill is plain Markdown without a server, and you can use both together.
- [quarkusio/skills](https://github.com/quarkusio/skills) has official skills for specific tasks, such as platform updates and migration from Spring Boot.

This is a community project. It is not affiliated with the Quarkus project.

## License

MIT - see [LICENSE](LICENSE)
