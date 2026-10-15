> **Rendered documentation:** [docs.utpro.dev](https://docs.utpro.dev/uTPro.Feature.JobMonitor/) is the canonical, always-current home of this page.

# Reference

[â† Back to README](../README.md)

## Management API

Base route: `/umbraco/management/api/v1/utpro/job-monitor`. All endpoints require Settings access.

| Method | Route | Returns |
|---|---|---|
| `GET` | `jobs` | `JobListResponse` â€” jobs, count, current server role, whether the role runs jobs, storage mode. |
| `GET` | `jobs/{key}/history` | Recent `ExecutionRecordViewModel[]` for one job. |
| `POST` | `jobs/{key}/run` | `202` started / `409` already-running / `409` role-not-permitted / `404` not found. |

## Discovery internals

- Modern jobs are found by scanning registered `IHostedService`s for
  `RecurringBackgroundJobHostedService<T>` wrappers and unwrapping the inner
  `IRecurringBackgroundJob` (also supplemented by any directly-registered `IRecurringBackgroundJob`).
- Legacy jobs are the `RecurringHostedServiceBase` derivations that are not modern-job wrappers.
- Plain `IHostedService`s are excluded.
- Each job gets a stable `JobKey` (full type name); results are de-duplicated and cached briefly.

## Database schema (durable storage only)

See [Telemetry & Storage â†’ the `uTProJobExecution` table](telemetry-and-storage.md#the-utprojobexecution-table).

## Configuration

See [Configuration](configuration.md) â€” section `uTPro:Feature:JobMonitor`.
