# Harness Routing

Use this skill as the entry point. Load only the skills needed for the requested change, then read their `references/*.md` files as needed.

## Default Flow

1. Classify the task by system area.
2. Load the narrowest matching skill.
3. Add adjacent skills only when the task crosses boundaries.
4. Keep source-project names, branding, and domain terms out of generated output unless the target project already owns them.
5. Prefer existing project conventions over these defaults when a project has stronger local instructions.

## Routing Table

| Task | Load |
| --- | --- |
| Overall service/module design | `$architecture` |
| Runtime env/config/secrets policy | `$config` |
| Database evolution strategy | `$schema` |
| REST/OpenAPI/Kafka/WebSocket contracts | `$api` |
| New or changed inbound HTTP endpoint | `$api`, `$inbound-rest` |
| Calling an external HTTP service | `$outbound-rest`, `$config` |
| Consuming Kafka messages | `$api`, `$inbound-kafka`, `$config` |
| Publishing Kafka messages | `$api`, `$outbound-kafka`, `$config` |
| WebSocket gateway/session/message flow | `$api`, `$websocket` |
| Scheduled/background loop | `$cron`, `$config` |
| Mongo persistence/migrations | `$schema`, `$mongo` |
| Email templates/delivery | `$mail`, `$config` |
| Passwords, tokens, signatures, encryption | `$crypto`, `$config` |
| Kubernetes API integration from app code | `$kubernetes`, `$config` |
| Object storage | `$s3`, `$config` |
| Release/promotion/version bump flow | `$deployment` |
| Helm/ArgoCD/manifests/runtime wiring | `$gitops`, `$config` |
| Agent instructions, commands, monorepo tooling | `$tooling` |

## Boundary Rules

- `$api` defines interface contracts. Adapter skills implement those contracts.
- `$schema` defines data-evolution strategy. `$mongo` implements Mongo-specific persistence and migration mechanics.
- `$config` defines runtime value semantics. `$gitops` defines concrete manifest wiring and environment overlays.
- `$deployment` defines promotion/versioning. `$gitops` defines desired Kubernetes state.
- `$tooling` owns generated agent guidance and command safety.
- `$harness` never contains implementation details beyond routing.

## Common Skill Bundles

### New Backend Feature

Load `$architecture`, then add the relevant inbound/outbound adapter skills. Add `$api` when contracts change, `$schema` and `$mongo` when persistence changes, `$config` when runtime values are needed, and `$gitops`/`$deployment` only when rollout changes.

### New External Integration

Load `$outbound-rest` or `$s3`/`$mail`/`$kubernetes`, then `$config`. Add `$api` only if the integration creates public contracts or generated clients.

### New Event Flow

Load `$api`, `$inbound-kafka`, and/or `$outbound-kafka`. Add `$schema` only when events drive persisted state changes that need migration/backfill.

### Production Rollout

Load `$deployment`, `$gitops`, and `$config`. Add `$architecture` only if rollout requires code-structure decisions.

### New Project Bootstrap

Load `$architecture`, `$tooling`, `$config`, `$api`, `$schema`, `$deployment`, and `$gitops`. Then add adapter skills only for actually used capabilities.
