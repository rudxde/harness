---
name: architecture
description: Work with project architecture, monorepo structure, hexagonal service layering, domain/inbound/outbound boundaries, ports, use cases, mappers, exceptions, and frontend shared/generated library boundaries. Use when creating or refactoring app or library structure.
---

# Architecture

Use this skill for structural decisions before editing service code.

## Workflow

1. Read `references/architecture.md`.
2. Identify affected layer: domain, inbound, outbound, utils, shared lib, frontend app, generated client.
3. Preserve import direction and mapper boundaries.
4. Move protocol or infrastructure details out of domain.
