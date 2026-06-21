---
name: outbound-rest
description: Implement or review outbound HTTP/REST adapters. Use for external service clients, generated or manual clients, request mappers, response mappers, retry and timeout handling, status-code mapping, temporary download files, and safe cleanup.
---

# Outbound REST

Use this skill when a service calls another HTTP API.

## Workflow

1. Read `references/outbound-rest.md`.
2. Keep protocol clients behind outbound domain ports.
3. Map expected remote statuses to domain exceptions or results.
4. Treat unexpected transport failures as infrastructure errors.
