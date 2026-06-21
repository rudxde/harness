---
name: outbound-kafka
description: Implement or review outbound Kafka producers. Use for event schema classes, payload validation, topic naming, event versioning, message keys, headers, producer metrics, and domain-to-event mappers.
---

# Outbound Kafka

Use this skill when a service publishes Kafka events.

## Workflow

1. Read `references/outbound-kafka.md`.
2. Map domain model to versioned event schema.
3. Validate payload before producing.
4. Use stable message keys for ordering and compaction.
