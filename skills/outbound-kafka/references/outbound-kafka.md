# Outbound Kafka Reference

Use this for producing Kafka events. Event naming and compatibility belong in `$api`.

## Producer Role

Producers should:

- Implement an application event port.
- Map domain/application events to Kafka event contracts.
- Validate event payloads before publishing.
- Serialize consistently.
- Set keys, headers, and topic names intentionally.

Producers should not:

- Publish raw domain entities.
- Hide business decisions in event mappers.
- Change event shape without contract review.

## File Shape

```text
outbound/kafka/
  user-event.producer.ts
  user-event.mapper.ts
  user-event.dto.ts
  user-event.producer.spec.ts
```

## Producer Pattern

```ts
export class UserEventProducer implements UserEventPort {
  constructor(
    private readonly kafka: KafkaProducerPort,
    private readonly mapper: UserEventMapper,
    private readonly config: EventTopicConfig,
  ) {}

  async userCreated(event: UserCreated): Promise<void> {
    const message = this.mapper.toUserCreatedMessage(event);
    await validateMessage(message);
    await this.kafka.send({
      topic: this.config.userEventsTopic,
      key: event.userId,
      value: JSON.stringify(message),
      headers: this.mapper.toHeaders(event),
    });
  }
}
```

## Event Shape

Use an envelope:

```ts
export interface EventEnvelope<TPayload> {
  eventId: string;
  eventType: string;
  eventVersion: number;
  occurredAt: string;
  correlationId?: string;
  causationId?: string;
  tenantId?: string;
  payload: TPayload;
}
```

## Key Rules

- Use the aggregate ID as key when ordering per aggregate matters.
- Use tenant/context key only when ordering by aggregate does not matter.
- Do not use random keys unless ordering is irrelevant.
- Keep key format stable across versions when possible.

## Headers

Use headers for operational metadata:

- Correlation ID.
- Causation ID.
- Producer name/version.
- Schema or event version when useful.
- Content type.

Do not put sensitive payload data in headers.

## Tombstones

For compacted topics:

- Define tombstone events explicitly.
- Use `value: null` only when consumers and topic policy expect it.
- Keep tombstone key stable.
- Test consumer behavior for tombstones.

## Validation

Validate before publish:

- Required envelope fields.
- Supported event type.
- Supported event version.
- Payload constraints.
- Serializable JSON.

Fail fast locally rather than publishing invalid contracts.

## Metrics And Logging

Capture:

- Publish success count by topic/event type.
- Publish failure count by topic/error class.
- Send latency.
- Serialized message size when available.

Logs should include event type, version, topic, key hash or safe key, and correlation ID. Do not log full sensitive payloads.

## Tests

Required tests:

- Domain event maps to exact contract.
- Validation rejects missing required fields.
- Topic/key/header selection.
- Producer serializes JSON once.
- Producer surfaces retryable send failures.
- Tombstone behavior when used.
