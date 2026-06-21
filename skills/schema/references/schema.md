# Schema Strategy Reference

Use this for data evolution policy across persistence stores and contracts. Use `$mongo` for concrete Mongo implementation details.

## Ownership

- Each service owns its database schema.
- Other services consume public APIs or events, not private collections.
- Shared schemas must be explicit contracts, versioned, and reviewed like APIs.
- Do not couple deployment of two services through hidden database assumptions.

## Change Classes

### Additive

Safe by default:

- New nullable field.
- New collection.
- New optional index.
- New event field that consumers can ignore.

Deployment order:

1. Deploy readers that tolerate field absence.
2. Deploy writers that populate the new field.
3. Backfill if needed.
4. Make required only after all data and consumers are ready.

### Backfill

Use for derived or newly required values.

Rules:

- Make backfills idempotent.
- Batch large collections.
- Record progress when work can exceed deployment time.
- Keep reads compatible during the backfill window.
- Avoid full-collection locks.

### Destructive

Dangerous:

- Removing fields.
- Renaming fields.
- Tightening required constraints.
- Changing ID formats.
- Rebuilding critical indexes.

Deployment order:

1. Stop writing old shape.
2. Deploy readers that accept old and new shape.
3. Backfill/migrate data.
4. Confirm no old producers/consumers remain.
5. Remove old reads/writes in a later release.

### Index

Indexes are schema changes.

Rules:

- Build indexes in the background or with store-specific online options.
- Add indexes before deploying code that depends on performance.
- Drop indexes only after verifying query plans and traffic.
- Keep unique indexes behind data-cleanup checks.

## Compatibility Rules

- Readers tolerate unknown fields.
- Readers tolerate missing newly added fields.
- Writers do not emit new required shapes before readers are ready.
- Contracts never change meaning without a new version.
- Migrations are repeatable and safe after partial failure.

## Migration Metadata

Track every migration with:

- Stable name or timestamp.
- Execution status.
- Started and finished timestamps.
- Error details when failed.
- Version of the code that attempted it when available.

Use an advisory lock or equivalent to prevent concurrent migration execution.

## Rollout Pattern

Use expand-migrate-contract:

1. Expand schema to support old and new behavior.
2. Deploy compatible application code.
3. Migrate/backfill data.
4. Verify runtime metrics and data checks.
5. Contract old schema in a later deployment.

## Event Schema Strategy

Events are external contracts. Treat them like APIs:

- Use explicit event names.
- Include version in event type or topic when breaking.
- Keep `occurredAt`, producer identity, and correlation metadata.
- Avoid reusing old event names with new semantics.
- Prefer additive payload changes.

## Testing

Required tests:

- Migration up path.
- Re-running migration after success.
- Re-running migration after simulated partial failure.
- Reader compatibility with old and new documents.
- Writer output shape.
- Index creation intent where testable.

## Review Checklist

- Does the change require old/new app versions to run at the same time?
- Is rollback possible after migration starts?
- Is the migration idempotent?
- Can the migration run while traffic continues?
- Are generated clients/events compatible?
- Are dashboards or health checks needed during rollout?
