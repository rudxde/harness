# WebSocket Reference

Use this for gateways, sessions, message DTOs, delivery loops, and reconnect behavior. Message contracts belong in `$api`.

## Gateway Role

Gateways should:

- Authenticate connections.
- Create and track socket sessions.
- Map socket messages to application commands.
- Emit typed server messages.
- Clean up sessions on disconnect.

Gateways should not:

- Store long-lived business state only in memory.
- Return raw domain entities.
- Bypass application use cases.
- Mix unrelated message protocols in one namespace.

## File Shape

```text
inbound/websocket/
  session.gateway.ts
  session-message.dto.ts
  session.mapper.ts
  session-registry.ts
  session.scheduler.ts
  session.gateway.spec.ts
```

## Gateway Pattern

```ts
@WebSocketGateway({ namespace: '/sessions', path: '/ws' })
export class SessionGateway {
  private readonly sessions = new Map<string, SessionState>();

  async handleConnection(socket: Socket): Promise<void> {
    const session = await this.createSession(socket);
    this.sessions.set(socket.id, session);
  }

  async handleDisconnect(socket: Socket): Promise<void> {
    const session = this.sessions.get(socket.id);
    if (session) await this.closeSession(session);
    this.sessions.delete(socket.id);
  }
}
```

## Session Rules

- Assign a server-side session ID separate from socket ID.
- Track authenticated principal, tenant/context, capabilities, and last activity.
- Remove session state on disconnect and timeout.
- Do not trust client-provided session IDs unless resume semantics are explicitly designed.
- For horizontal scaling, store resumable state outside process memory or use sticky sessions.

## Message Rules

- Use typed envelopes with `type`, `version`, optional `requestId`, and `payload`.
- Validate client messages before use-case execution.
- Return typed errors for expected failures.
- Include request ID in responses when the client sent one.
- Ignore or reject unknown message types consistently.

## Delivery Loop

Use a scheduler when the server pushes periodic or queued updates.

Rules:

- Use one loop per logical capability, not per message type if avoidable.
- Prevent overlapping executions.
- Stop loops on module destroy.
- Handle partial failures per session so one bad session does not stop all delivery.
- Bound the amount of queued work per tick.

RxJS-style pattern:

```ts
interval(refreshMs)
  .pipe(takeUntil(stop$), concatMap(() => refreshActiveSessions()))
  .subscribe();
```

## Reconnect And Resume

Define explicitly:

- Whether reconnect creates a fresh session.
- Whether pending messages are replayed.
- How long resume tokens remain valid.
- Whether duplicate client commands are idempotent.
- What the client should do after version mismatch.

## Security

- Authenticate on connect or first message before privileged actions.
- Re-check authorization for long-lived sessions when permissions can change.
- Rate-limit high-cost messages.
- Avoid leaking resource existence in error messages when policy requires it.
- Do not put secrets in query strings when headers or cookies are available.

## Tests

Required tests:

- Connect creates expected session state.
- Disconnect cleans up state.
- Valid client message calls use case.
- Invalid message emits typed error or disconnects by policy.
- Scheduler emits expected messages and stops cleanly.
- Timeout removes idle sessions.
