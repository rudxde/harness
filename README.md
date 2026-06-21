# Coding Agent Harness

Reusable skills for agents working in Nx, NestJS, Angular, OpenAPI, Mongo, Kafka, WebSocket, Helm, and ArgoCD style projects.

## Skills

- `harness`: route to the correct topic skill.
- `architecture`: monorepo, hexagonal architecture, layer boundaries, mappers, ports and use cases.
- `config`: runtime config models, env parsing, validation, config providers, value layering policy.
- `schema`: schema evolution, migrations, backfills, service-owned persistence.
- `api`: REST, generated clients, Kafka events, WebSocket message contracts.
- `inbound-rest`: controllers, DTOs, validation, filters, permissions, OpenAPI annotations.
- `outbound-rest`: external HTTP clients, request/response mappers, error mapping, temporary file handling.
- `inbound-kafka`: consumers, topic subscriptions, message mappers, consumer lifecycle.
- `outbound-kafka`: producers, event schemas, keys, topic names, validation.
- `websocket`: gateways, sessions, socket lifecycle, scheduled delivery.
- `cron`: scheduler providers, intervals, non-overlap, shutdown.
- `mongo`: Mongo adapters, entities, collections, migrations, indexes, locks.
- `mail`: mail adapters, templates, localization, config, testing.
- `crypto`: hashing, random generation, signatures, encryption, key handling.
- `kubernetes`: app-level Kubernetes watchers and resource adapters.
- `s3`: object storage adapters, keys, metadata, encryption, retries.
- `deployment`: version promotion and marker-driven release flow.
- `gitops`: Helm charts, Kubernetes manifests, ArgoCD apps and overlays.
- `tooling`: `AGENTS.md` generation, workspace commands, Nx and test resource limits.

## Use

Install or reference the `skills/` directory from your agent environment. Start with:

```text
Use $harness to choose the right project skill for this task.
```

For focused work, invoke the specific skill directly:

```text
Use $mongo to add a migration and adapter changes.
Use $gitops to update a chart and ArgoCD application.
Use $tooling to create AGENTS.md for this repository.
```

## Repo Rules

- Root stays small: this `README.md` and `skills/`.
- Skills contain only `SKILL.md` and `references/`.
- No copied target-project templates.
- No UI metadata files.
- No project-specific names or source repository paths in shipped files.
