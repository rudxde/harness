---
name: api
description: Manage API and message contracts across interfaces. Use for REST/OpenAPI contracts, generated clients, Kafka event schemas, WebSocket DTOs, operation IDs, contract versioning, generated output paths, and client regeneration flow.
---

# API

Use this skill when changing a boundary contract, not just an internal adapter implementation.

## Workflow

1. Read `references/contracts.md`.
2. Identify contract type: REST, generated client, Kafka event, WebSocket message.
3. Update source-of-truth contract first.
4. Regenerate or update consumers in the same change.
