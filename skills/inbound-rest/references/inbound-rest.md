# Inbound REST Reference

Use this for HTTP controllers and request handling. Contract source of truth belongs in `$api`.

## Controller Role

Controllers should:

- Parse protocol input.
- Apply authentication/authorization decorators.
- Map request DTOs to use-case commands.
- Call exactly the intended use case.
- Map use-case results to response DTOs.
- Let exception filters handle known errors.

Controllers should not:

- Contain business rules.
- Build persistence queries.
- Call outbound adapters directly.
- Read raw env values.
- Return domain entities directly.

## File Shape

```text
inbound/rest/
  user.controller.ts
  user-request.dto.ts
  user-response.dto.ts
  user-rest.mapper.ts
  user.controller.spec.ts
```

## Controller Pattern

```ts
@Controller('users')
export class UserController {
  constructor(
    private readonly createUser: CreateUserUseCase,
    private readonly mapper: UserRestMapper,
  ) {}

  @Post()
  async create(@Body() body: CreateUserRequestDto): Promise<UserResponseDto> {
    const command = this.mapper.toCreateCommand(body);
    const result = await this.createUser.execute(command);
    return this.mapper.toResponse(result);
  }
}
```

## DTO Rules

- Use validation decorators for external input.
- Keep DTOs protocol-specific.
- Do not reuse persistence documents as DTOs.
- Use explicit enum values.
- Avoid optional values unless the contract permits absence.
- Validate arrays and nested DTOs explicitly.

## Swagger/OpenAPI Rules

- Add summaries for public endpoints.
- Document path/query/body parameters.
- Document response status codes.
- Document auth requirements.
- Keep examples secret-free and domain-neutral.

## Auth And Tenant Context

Use decorators or guards to inject context:

```ts
async list(@CurrentTenant() tenantId: string, @CurrentUser() user: AuthUser) {}
```

Rules:

- Pass context into commands explicitly.
- Do not re-read auth tokens in use cases.
- Keep tenant isolation checks in application/domain when they are business rules.
- Return `403` for forbidden known resources and avoid leaking existence when required.

## Error Mapping

Map known errors consistently:

| Error type | HTTP status |
| --- | --- |
| Validation | 400 |
| Unauthorized | 401 |
| Forbidden | 403 |
| Not found | 404 |
| Conflict | 409 |
| Rate limited | 429 |
| Unexpected | 500 |

Prefer a global exception filter over per-controller `try/catch`.

## Pagination And Filtering

Rules:

- Use explicit page/limit or cursor contracts.
- Cap maximum page size.
- Define sort fields as an enum.
- Validate filter formats.
- Return stable pagination metadata.

## Tests

Required tests:

- DTO validation rejects invalid requests.
- Controller maps request to command.
- Controller maps result to response.
- Known application errors map to expected HTTP status.
- OpenAPI generation remains valid when the project supports it.
