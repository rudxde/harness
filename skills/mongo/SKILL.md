---
name: mongo
description: Implement or review Mongo outbound adapters. Use for Mongo collections, entity models, mappers, migrations, migration locks, indexes, TTL indexes, transactions, health checks, and Mongo config provider wiring.
---

# Mongo

Use this skill when persistence implementation uses Mongo.

## Workflow

1. Read `references/mongo.md`.
2. Keep entity shape in outbound layer.
3. Register migrations with the shared database module.
4. Add indexes through migrations, not ad hoc startup code.
