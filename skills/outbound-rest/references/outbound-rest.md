# Outbound REST Reference

Use this for calling external HTTP APIs from application code.

## Adapter Role

Outbound REST adapters should:

- Implement an application port.
- Own generated or hand-written external clients.
- Map external DTOs to application models.
- Map transport errors to application errors.
- Enforce timeouts, retry policy, and URL safety.

Adapters should not:

- Leak external DTOs into use cases.
- Construct business decisions around raw HTTP status in application code.
- Log secrets, tokens, or full URLs with sensitive query params.

## File Shape

```text
outbound/rest/
  external-user.adapter.ts
  external-user.client.ts
  external-user.mapper.ts
  external-user.errors.ts
  external-user.adapter.spec.ts
```

## Port Implementation Pattern

```ts
export class ExternalUserAdapter implements UserLookupPort {
  constructor(
    private readonly client: ExternalUserClient,
    private readonly mapper: ExternalUserMapper,
  ) {}

  async findUser(id: string): Promise<UserLookupResult | null> {
    try {
      const response = await this.client.getUser(id);
      return this.mapper.toResult(response);
    } catch (error) {
      throw mapExternalError(error);
    }
  }
}
```

## HTTP Client Rules

- Set connect and response timeouts.
- Use explicit base URLs from validated config.
- Use keep-alive only when runtime supports it and shutdown is clean.
- Use retry only for idempotent operations unless the remote API supports idempotency keys.
- Add correlation IDs where supported.
- Prefer generated clients when OpenAPI exists.

## URL Safety

When accepting URLs from external data or user input:

- Allow only `http`/`https` as appropriate.
- Reject private IP ranges when fetching public resources.
- Reject localhost unless explicitly allowed for the environment.
- Limit redirects.
- Re-validate each redirect target.
- Limit response size.

## Status Mapping

Map transport outcomes to application-level errors:

| HTTP outcome | Application outcome |
| --- | --- |
| 2xx | Success |
| 400 | External request rejected |
| 401/403 | External auth/config error |
| 404 | Missing external resource, if expected |
| 409 | External conflict |
| 429 | Retryable or rate-limited error |
| 5xx | External unavailable |
| Timeout | External timeout |

Do not expose raw remote error payloads to callers unless they are sanitized.

## Streaming And Files

Rules:

- Stream large responses; avoid buffering whole files.
- Use temporary files only when required by a library.
- Clean up temp files in `finally`.
- Validate content type and size before processing.
- Destroy streams on disabled paths and error paths.

## Tests

Required tests:

- Successful mapping from external response to application result.
- Each important HTTP status maps to intended error.
- Timeout and retry behavior.
- URL safety rejects invalid/private targets.
- Temp file or stream cleanup on success and failure.
