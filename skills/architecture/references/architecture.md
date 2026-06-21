# Architecture Reference

Use these conventions for service structure, boundaries, and dependency direction.

## Repository Shape

Use a monorepo layout that keeps deployable apps, shared libraries, generated contracts, and deployment configuration separate:

```text
apps/
  <service>/
  <frontend>/
libs/
  <bounded-context>/
    application/
    domain/
    inbound/
    outbound/
    infrastructure/
openapi-spec/
helm/
tools/
```

Prefer a bounded-context library over generic shared buckets. Shared libraries are allowed only for stable infrastructure primitives, generated clients, and cross-cutting framework glue.

## Backend Layers

| Layer | Owns | Must Not Own |
| --- | --- | --- |
| Domain | Entities, value objects, domain errors, domain rules | Framework decorators, HTTP/Kafka/Mongo clients |
| Application | Use cases, ports, orchestration, transactions by abstraction | Transport DTOs, persistence schemas |
| Inbound | Controllers, gateways, consumers, schedulers, request mappers | Business decisions |
| Outbound | Repositories, API clients, producers, storage adapters | Use-case orchestration |
| Infrastructure | Nest modules, providers, framework wiring | Domain rules |

Dependency direction: inbound/outbound/infrastructure depend on application/domain. Application depends on domain and ports. Domain depends on nothing project-specific.

## Ports

Represent external dependencies as explicit ports in the application layer.

```ts
export abstract class UserRepositoryPort {
  abstract findById(userId: string): Promise<User | null>;
  abstract save(user: User): Promise<void>;
}
```

Rules:

- One responsibility per port.
- Use domain types or application DTOs, not transport DTOs.
- Keep framework-specific errors inside adapters; map to domain/application errors.
- Avoid optional methods on ports; split capabilities when behavior differs.

## Use Cases

Use cases are the application boundary for business actions.

```ts
export class CreateUserUseCase {
  constructor(private readonly users: UserRepositoryPort) {}

  async execute(command: CreateUserCommand): Promise<CreateUserResult> {
    const user = User.create(command);
    await this.users.save(user);
    return { id: user.id };
  }
}
```

Rules:

- One use case per externally meaningful action.
- Accept command/query objects.
- Return result objects or domain entities, not framework responses.
- Perform authorization decisions here when they are business rules.
- Keep retries and low-level transport recovery inside adapters unless the retry is a business workflow.

## Mappers

Use mappers at every boundary:

- Transport DTO to command/query.
- Domain/application result to response DTO.
- Persistence entity/document to domain entity.
- External client response to application model.

Keep mappers deterministic and test them with edge cases. Do not hide IO or repository calls inside mappers.

## Error Model

Use typed domain/application errors and map them at the inbound boundary.

```ts
export class UserNotFoundError extends Error {
  constructor(readonly userId: string) {
    super(`User not found: ${userId}`);
  }
}
```

Inbound adapters map errors to protocol-specific output:

- REST: HTTP status and error response.
- Kafka: retry, dead-letter, ignore, or poison-message behavior.
- WebSocket: typed error message or disconnect.
- Cron: log and continue, unless startup should fail.

## NestJS Module Pattern

Structure each deployable service around feature modules plus infrastructure modules.

```text
apps/<service>/src/app/
  app.module.ts
  config/
  modules/
    users/
      users.module.ts
      inbound/
      outbound/
      application/
      domain/
```

Provider rules:

- Bind ports to adapter classes in module providers.
- Export ports only when another module legitimately consumes them.
- Keep global modules rare.
- Avoid importing a module only for side effects.

## Frontend Boundary

For Angular or similar frontends:

- Generated API clients live in generated libraries.
- Feature libraries own UI state and orchestration.
- UI components do not construct raw backend URLs.
- Runtime environment values come from config services or injected tokens.
- Avoid duplicating backend DTOs manually when generated contracts exist.

## Naming

Use consistent suffixes:

- `*UseCase` for application actions.
- `*Port` for abstractions.
- `*Adapter` for outbound implementations.
- `*Controller`, `*Gateway`, `*Consumer`, `*Scheduler` for inbound adapters.
- `*Mapper` for conversion-only code.
- `*Document` or `*Entity` for persistence representations.

## Review Checklist

- Domain has no framework imports.
- Use cases have no transport or persistence DTOs.
- Adapters implement ports instead of being called directly from use cases.
- Mappers are explicit and tested.
- Runtime values come through config ports/services.
- New capabilities are placed in a bounded context, not a generic shared bucket.
