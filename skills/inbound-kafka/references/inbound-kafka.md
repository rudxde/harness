# Inbound Kafka Reference

Use this for Kafka consumers and message handling. Event contracts belong in `$api`.

## Consumer Role

Consumers should:

- Subscribe/register through a shared Kafka consumer abstraction.
- Parse and validate messages.
- Map event payloads to use-case commands.
- Call application use cases.
- Define retry, ignore, or dead-letter behavior.

Consumers should not:

- Contain business rules.
- Write to repositories directly.
- Emit new events directly unless the use case owns that workflow.
- Assume every message is valid JSON unless the contract says so.

## File Shape

```text
inbound/kafka/
  user-created.consumer.ts
  user-created.mapper.ts
  user-created.event.ts
  user-created.consumer.spec.ts
```

## Registration Pattern

Register consumers during module startup or construction through a shared abstraction:

```ts
export class UserCreatedConsumer {
  constructor(
    consumer: KafkaConsumerPort,
    private readonly mapper: UserCreatedMapper,
    private readonly useCase: HandleUserCreatedUseCase,
    config: EventConfig,
  ) {
    consumer.register({
      topic: config.userCreatedTopic,
      groupId: config.consumerGroupId,
      handler: (message) => this.handle(message),
    });
  }
}
```

## Handler Pattern

```ts
async handle(message: KafkaMessage): Promise<void> {
  const event = this.mapper.fromMessage(message);
  const command = this.mapper.toCommand(event);
  await this.useCase.execute(command);
}
```

## Message Rules

- Validate key presence when partitioning or idempotency depends on it.
- Define tombstone behavior for compacted topics.
- Treat malformed JSON as poison input, not transient failure.
- Validate `eventType` and `eventVersion`.
- Preserve correlation and causation IDs.
- Use idempotency keys when handlers can be retried.

## Retry Policy

Classify failures:

| Failure | Behavior |
| --- | --- |
| Malformed message | Dead-letter or log-and-skip based on policy |
| Unsupported version | Dead-letter or ignore if intentionally forward-compatible |
| Temporary downstream outage | Retry |
| Business conflict already handled | Ack/ignore |
| Unknown error | Retry with bounded policy, then dead-letter |

Do not retry invalid input forever.

## Health And Metrics

Expose:

- Consumer registration status.
- Last successful message timestamp.
- Processing failures by topic and error class.
- Dead-letter counts.
- Lag if available from platform metrics.

## Tests

Required tests:

- Valid message calls use case with expected command.
- Invalid JSON follows poison-message policy.
- Unsupported version behavior.
- Tombstone behavior.
- Use-case retryable error propagates or is classified correctly.
- Idempotent duplicate handling when the use case requires it.
