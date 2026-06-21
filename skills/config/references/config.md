# Config Reference

Use this for runtime configuration, value layering, validation, and secrets. Concrete Helm/ArgoCD manifests belong in `$gitops`.

## Principles

- Validate config at startup and fail fast.
- Keep parsing and defaults centralized.
- Expose config through typed providers or ports.
- Treat secrets as runtime values, never source-controlled values.
- Keep app code independent from Helm value names where practical.
- Prefer explicit environment variables over implicit framework magic.

## Value Layers

Order from lowest to highest precedence:

1. Code defaults for safe non-secret values only.
2. Base environment values.
3. Environment-specific overrides.
4. Secret-store material.
5. Emergency runtime overrides, only when platform policy allows.

Do not put secrets in code defaults, test snapshots, generated docs, or logs.

## Config Model Pattern

Use a typed class with transform and validation decorators.

```ts
import { Transform, Type } from 'class-transformer';
import { IsBoolean, IsInt, IsString, Min } from 'class-validator';

export class ServiceConfig {
  @IsString()
  serviceName!: string;

  @Type(() => Number)
  @IsInt()
  @Min(1)
  port = 3000;

  @Transform(({ value }) => value === 'true' || value === true)
  @IsBoolean()
  enableWorker = false;
}
```

Rules:

- Use `@Type(() => Number)` for numeric env values.
- Use explicit boolean transforms; never rely on JavaScript truthiness for strings.
- Prefer arrays from comma-separated values only when the parser trims and rejects empty invalid entries.
- Fail startup if required values are missing.
- Log only config keys and non-sensitive validation errors.

## Config Service Pattern

Centralize loading:

```ts
export function loadConfig(env: NodeJS.ProcessEnv): ServiceConfig {
  const config = plainToInstance(ServiceConfig, env, {
    enableImplicitConversion: false,
    exposeDefaultValues: true,
  });

  const errors = validateSync(config, { whitelist: true });
  if (errors.length > 0) {
    throw new Error(formatConfigErrors(errors));
  }

  return config;
}
```

Rules:

- Never let partial invalid config reach modules.
- Keep config validation synchronous where possible so startup is deterministic.
- In NestJS, expose config through injectable services or abstract ports.
- Avoid calling `process.env` outside the config layer, except in bootstrap code.

## Config Ports

Use ports when application code needs runtime values.

```ts
export abstract class TokenConfigPort {
  abstract getIssuer(): string;
  abstract getAccessTokenTtlSeconds(): number;
}
```

Adapter modules bind a concrete implementation backed by validated config.

## Naming

Use stable, searchable env names:

```text
SERVICE_NAME
HTTP_PORT
MONGO_URI
KAFKA_BROKERS
KAFKA_CLIENT_ID
S3_BUCKET
MAIL_FROM
FEATURE_X_ENABLED
```

Rules:

- Prefix only when collision risk is real.
- Use seconds or milliseconds in names when values are durations.
- Use singular names for one value and plural names for lists.
- Do not encode environment names in variable names.

## Secrets

Secrets include API keys, private keys, passwords, signing secrets, encryption keys, tokens, and webhook secrets.

Rules:

- Store secrets in the platform secret store or external secret system.
- Mount secrets as env vars or files based on library needs.
- Validate presence and shape, not value content.
- Redact secrets in logs and error messages.
- Rotate by supporting overlapping keys when the protocol needs it.

## Feature Flags

Use config flags only for operationally useful switches.

Rules:

- Default to the safer behavior.
- Document removal criteria.
- Avoid long-lived business logic forks.
- Test both branches when behavior differs.

## Testing

Required tests:

- Valid minimal config passes.
- Missing required values fail.
- Invalid numbers/booleans/lists fail.
- Defaults are applied intentionally.
- Secret values are never printed by error formatting.

## Handoff To GitOps

When config changes:

- Add validation and typed access in app code.
- Document required env names in the app or chart values.
- Add values and secret references in `$gitops`.
- Keep generated examples secret-free.
