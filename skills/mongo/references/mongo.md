# Mongo Reference

Use this for Mongo persistence, repositories, health checks, indexes, and migrations. General schema strategy belongs in `$schema`.

## Module Pattern

Centralize Mongo connection setup in an infrastructure module.

```text
infrastructure/mongo/
  database.module.ts
  database.config.ts
  migration-runner.ts
  migrations/
```

Rules:

- Read URI, database name, TLS, auth, and timeout values from validated config.
- Export database/client providers, not raw setup logic.
- Close client connections on shutdown.
- Keep connection creation outside repositories.

## Repository Adapter Pattern

Repositories implement application ports.

```ts
export class MongoUserRepository implements UserRepositoryPort {
  constructor(private readonly collection: Collection<UserDocument>) {}

  async findById(id: string): Promise<User | null> {
    const document = await this.collection.findOne({ _id: id });
    return document ? UserMapper.toDomain(document) : null;
  }
}
```

Rules:

- Keep Mongo documents separate from domain entities.
- Use mappers for document/domain conversion.
- Do not return Mongo driver types from application ports.
- Use explicit projections for read-heavy paths.
- Use transactions only when the consistency requirement justifies them.

## Migrations

Use a migration collection and execution lock.

Migration metadata should include:

- Name.
- Started timestamp.
- Finished timestamp.
- Status.
- Error message for failures.

Lock rules:

- Acquire a migration lock before running.
- Treat stale locks with a clear timeout policy.
- Release locks in `finally` when possible.
- Make migrations idempotent so stale-lock recovery is safe.

Migration interface:

```ts
export interface MongoMigration {
  name: string;
  up(db: Db, session?: ClientSession): Promise<void>;
}
```

## Transactions

Use transactions for multi-document consistency when needed.

Rules:

- Keep transaction work small.
- Do not perform slow external IO inside transactions.
- Retry transient transaction errors only when operation is idempotent.
- Avoid long-running backfills inside one transaction.

## Indexes

Define indexes near the repository or migration that needs them.

Rules:

- Create indexes through migrations or explicit startup index management, not hidden repository side effects.
- Name indexes.
- Use partial indexes for sparse optional fields when useful.
- Use TTL indexes only for data that is safe to expire.
- Check unique index preconditions before creation.

## Health

Health checks should:

- Ping the database.
- Use a short timeout.
- Avoid writes unless explicitly needed.
- Report dependency status without leaking URI credentials.

## Tests

Required tests:

- Repository maps document to domain.
- Repository maps domain to document.
- Missing document behavior.
- Migration records success.
- Migration lock prevents concurrent execution.
- Failed migration can be retried safely.
- Index definitions exist for required query paths.
