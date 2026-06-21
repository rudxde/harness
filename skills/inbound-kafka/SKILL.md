---
name: inbound-kafka
description: Implement or review inbound Kafka consumers. Use for consumer registration, topic subscription, consumer group behavior, Kafka message parsing, tombstone handling, domain mapping, idempotency, retries, and consumer health.
---

# Inbound Kafka

Use this skill when a service consumes Kafka messages.

## Workflow

1. Read `references/inbound-kafka.md`.
2. Register consumers during provider construction/bootstrap.
3. Parse messages through an injected mapper.
4. Call one domain use case per consumed event.
