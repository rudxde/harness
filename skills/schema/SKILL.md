---
name: schema
description: Plan and implement schema evolution. Use for service-owned persistence, migrations, backfills, indexes, entity/domain separation, compatibility between old and new shapes, and rollout-safe data changes.
---

# Schema

Use this skill before changing persisted data shape or query assumptions.

## Workflow

1. Read `references/schema.md`.
2. Decide if change is additive, backfilled, destructive, or index-only.
3. Keep domain shape separate from persistence entity shape.
4. Use adapter-specific skills such as `$mongo` for concrete implementation.
