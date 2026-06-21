---
name: inbound-rest
description: Implement or review inbound REST adapters. Use for NestJS controllers, inbound DTOs, validation decorators, mappers, auth/tenant decorators, exception filters, Swagger/OpenAPI annotations, and mapping domain errors to HTTP responses.
---

# Inbound REST

Use this skill when changing controllers or REST request/response models.

## Workflow

1. Read `references/inbound-rest.md`.
2. Keep controller thin: validate, map, call use case, map result.
3. Preserve stable OpenAPI metadata.
4. Use `$api` if contract generation or generated clients change.
