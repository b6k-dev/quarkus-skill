# Quarkus Skill for AI Coding Assistants

Quarkus platform reference docs and installable skill for AI coding assistants, including OpenCode, Codex, Cursor, Claude Code, Gemini CLI, and GitHub Copilot.

Use this repository to get concise, example-first guidance for building and troubleshooting Quarkus applications. The references are verified against Quarkus 3.40 (LTS).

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

### AI Agents

Add the skill to your AI coding assistant for richer context:

```bash
npx skills add b6k-dev/quarkus-skill
```

This works with many different tools including: Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, Goose, OpenCode, Windsurf.


### Opencode 

Local installation (current project only):

```bash
curl -fsSL https://raw.githubusercontent.com/b6k-dev/quarkus-skill/main/install.sh | bash
```

Global installation (available in all projects):

```bash
curl -fsSL https://raw.githubusercontent.com/b6k-dev/quarkus-skill/main/install.sh | bash -s -- --global
```

## Usage

Once installed, the skill appears in OpenCode's `<available_skills>` list. The agent can load it automatically when working on Quarkus tasks.

Use the `/quarkus` command to load the skill and get contextual guidance:

```text
/quarkus add REST API with validation and OpenAPI docs
```

### Updating

To update to the latest version:

```text
/quarkus --update-skill
```

## License

MIT - see [LICENSE](LICENSE)
