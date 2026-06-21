# API Contract Reference

Use this for public and internal interface contracts: REST/OpenAPI, Kafka event schemas, generated clients, and WebSocket DTOs. Adapter implementation belongs in inbound/outbound skills.

## Contract Ownership

- The producer owns the contract source of truth.
- Consumers should use generated clients or typed DTO packages where available.
- Contract changes must be reviewed with compatibility and rollout order.
- Avoid manually duplicated DTOs across apps.

## REST/OpenAPI

Use OpenAPI as the stable contract for HTTP APIs.

Recommended layout:

```text
openapi-spec/
  <service>.yaml
libs/
  generated/
    <service>-client/
```

Rules:

- Keep operation IDs stable and descriptive.
- Use explicit request and response schemas.
- Document non-2xx responses.
- Avoid `any` and free-form objects unless the API truly accepts arbitrary data.
- Use ISO timestamps for dates.
- Use string IDs unless all clients safely support larger numeric IDs.
- Regenerate clients after spec changes.

## Generated Clients

Keep generated code separate from hand-written code.

Rules:

- Do not hand-edit generated clients.
- Put custom wrappers around generated clients when ergonomics or error mapping is needed.
- Commit generated code only when the repository convention requires it.
- Verify generated clients compile after spec changes.

Example generator responsibilities:

- Backend client library for service-to-service calls.
- Frontend client library for UI calls.
- E2E client library for black-box tests.

## REST Versioning

Prefer additive changes within a version:

- Add optional request fields.
- Add response fields that clients can ignore.
- Add new endpoints.

Use a new version when:

- Removing or renaming fields.
- Changing field meaning.
- Changing required request semantics.
- Changing auth semantics.

## Kafka Event Contracts

Events are contracts, not internal implementation details.

Event naming:

```text
<context>.<aggregate>.<event>.v1
```

Topic naming:

```text
<environment>.<context>.<stream>.v1
```

Payload baseline:

```ts
export interface DomainEvent<TPayload> {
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

Rules:

- Keep event IDs globally unique.
- Use stable keys for partitioning.
- Include enough metadata for tracing and idempotency.
- Add payload fields only as optional or defaultable.
- Never change event meaning without a new version.
- Define tombstone semantics explicitly when using compacted topics.

## WebSocket DTOs

Treat WebSocket messages as contracts.

Message envelope:

```ts
export interface SocketMessage<TPayload> {
  type: string;
  version: number;
  requestId?: string;
  payload: TPayload;
}
```

Rules:

- Use typed server-to-client and client-to-server messages.
- Include version when message meaning can evolve.
- Define error messages explicitly.
- Avoid sending raw domain entities.
- Keep reconnect/resume semantics documented.

## Compatibility Checklist

- Can old clients read new responses?
- Can new clients tolerate old server responses during rollout?
- Are generated clients updated?
- Are event consumers tolerant of new fields?
- Are WebSocket clients tolerant of unknown message types?
- Is rollback safe after publishing new messages?

## Contract Test Minimum

- OpenAPI generation or validation passes.
- Generated clients compile.
- Controller DTOs match documented examples.
- Event serialization validates required fields.
- WebSocket message mapper tests cover each message type.
