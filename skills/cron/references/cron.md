# Cron Reference

Use this for scheduled jobs, polling loops, and background maintenance tasks.

## Scheduler Role

Schedulers should:

- Trigger application use cases on a schedule.
- Prevent unintended overlap.
- Handle errors without killing the process unless startup must fail.
- Shut down cleanly.
- Read interval/enabled flags from validated config.

Schedulers should not:

- Contain business rules.
- Call repositories directly when a use case exists.
- Hide long-running migrations or one-off admin tasks.

## Preferred Loop Pattern

For simple recurring work, schedule the next run after the current run settles.

```ts
export class CleanupScheduler implements OnApplicationBootstrap, OnModuleDestroy {
  private timeout?: NodeJS.Timeout;
  private stopped = false;

  onApplicationBootstrap(): void {
    this.scheduleNext(0);
  }

  onModuleDestroy(): void {
    this.stopped = true;
    if (this.timeout) clearTimeout(this.timeout);
  }

  private scheduleNext(delayMs: number): void {
    if (this.stopped) return;
    this.timeout = setTimeout(() => void this.runOnce(), delayMs);
  }

  private async runOnce(): Promise<void> {
    try {
      await this.useCase.execute();
    } finally {
      this.scheduleNext(this.config.intervalMs);
    }
  }
}
```

This avoids overlapping runs when execution time exceeds the interval.

## Config

Use explicit config:

```text
JOB_CLEANUP_ENABLED=true
JOB_CLEANUP_INTERVAL_MS=60000
JOB_CLEANUP_INITIAL_DELAY_MS=0
```

Rules:

- Support disabling non-critical jobs.
- Validate minimum interval to avoid accidental tight loops.
- Use jitter when many replicas run the same job.
- Use leader election or external locks when only one replica may execute.

## Failure Policy

Classify failures:

| Failure | Behavior |
| --- | --- |
| Expected empty work | Debug log or no log |
| Transient dependency failure | Warn/error log, retry next tick |
| Invalid config | Fail startup |
| Data corruption risk | Stop job and raise alert |
| Unexpected exception | Log with correlation/job metadata, continue if safe |

## Idempotency

Scheduled jobs should be idempotent because they may rerun after crashes, deploys, or retries.

Rules:

- Use stable job item IDs.
- Mark progress after successful item processing.
- Make partial failure recoverable.
- Avoid processing unbounded data in one tick.
- Use pagination/batching for large work sets.

## Observability

Emit:

- Last run timestamp.
- Last success timestamp.
- Failure count by job.
- Duration per run.
- Items processed per run.

Expose health only for jobs that are critical to service correctness.

## Tests

Required tests:

- Scheduler calls use case on bootstrap.
- No overlap when use case is still running.
- Failure is logged and next run is scheduled when policy says continue.
- Disabled job does not run.
- Destroy clears timers or completes stop signal.
