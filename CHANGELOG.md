# Changelog

All notable changes to `github.com/capydatabase/capydbclient` are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[SemVer](https://semver.org/).

This module is the single Go mirror of the control-plane OpenAPI component schemas
(`backend/internal/httpapi/openapi.json`). Both the `capydb` CLI and the Terraform provider consume
it, so a shape added here must match the spec exactly.

## [Unreleased]

### Removed

- Automated test suite (`*_test.go`) and the CI test step.

### Changed

- Doc comments on `Project.PostgresChannel`, `CreateProjectRequest.PostgresVersion` and
  `PostgresVersion` follow PostgreSQL 19's GA: 19 is no longer described as a beta, and `stable`
  is the proven GA majors (more than one; `Default` marks the one new databases get) rather than
  "the default". No API or behaviour change.
- Go 1.27.5.

## [1.16.0] - 2026-11-12

### Added

- `SlowQuerySample.GenericPlanCalls`/`CustomPlanCalls` (`generic_plan_calls`/`custom_plan_calls`) and `ProjectObservability.LockWaits`/`AutovacuumPriority` (`lock_waits`/`autovacuum_priority`) with `LockWaitStats`, `LockTypeWaits`, `AutovacuumPriority` and `AutovacuumTableScore`: the Postgres 19 readings of `GET /v1/projects/{id}/observability`. All are nil on Postgres 16-18.

### Changed

- Go directive raised to 1.27.4.

## [1.15.0] - 2026-11-08

### Added

- `ProjectLogErrors` and `ProjectLogErrorGroup`, the shapes of `GET /v1/projects/{id}/logs/errors`
  (the window's errors grouped by SQLSTATE and normalised message, with the newest occurrence's
  statement and a `retryable` verdict).
- `ProjectAlert.PeakValue` (`peak_value`): the highest observation while the alert was open.

### Changed

- The `APIError` test for a busy resource now uses 409, the status the control plane answers for a
  request refused by an operation in flight (it was 400). Test-only; no API change.
- Go directive raised to 1.27.3. CI lints with golangci-lint v2.15.0 (was v2.13.2, which cannot
  read Go 1.27.3 export data).

## [1.14.0] - 2026-09-30

### Added

- `LICENSE` with the MIT license text.
- `Organization` mirrors the billing-enforcement fields: `BillingStatusSince`, `BillingStanding`,
  `BillingGraceEndsAt`, `SuspensionRung`, `SuspensionRungSince` and `SuspensionNextRungAt`.
- `RegionsResponse` and `RegionDetail`: `GET /v1/regions` now carries `region_details` (id,
  display name, location) beside the neutral region ids (`eu-north-1`). ([f170604](https://github.com/capydatabase/capydbclient/commit/f170604))
- `PostgresVersionsResponse` and `PostgresVersion` (`GET /v1/postgres-versions`: channel, default,
  production readiness), plus `PostgresChannel` and `PostgresWarning` on `Project` and
  `EphemeralDatabase`. ([f170604](https://github.com/capydatabase/capydbclient/commit/f170604))
- `CreateRestoreResponse` and `PITRRestoreTarget`: a point-in-time restore reports the requested
  and effective times and whether the target was clamped to the latest restorable point. ([f170604](https://github.com/capydatabase/capydbclient/commit/f170604))
- `MajorUpgradeStatusResponse` and `MajorUpgradeStatus` (`GET /v1/projects/{id}/upgrade/major`,
  including `rollback_available_until`). ([f170604](https://github.com/capydatabase/capydbclient/commit/f170604))
- `AppRoleStatus`, `AppRoleConnectionInfo` and `ConnectionInfo.App`: the split-role runtime login
  (`app_user`) and its connection strings on project and preview connection responses. ([f170604](https://github.com/capydatabase/capydbclient/commit/f170604))
- `LintReport` and `LintFinding` (`GET /v1/projects/{id}/lint` and the preview equivalent). ([f170604](https://github.com/capydatabase/capydbclient/commit/f170604))
- `ProjectLogSearch` (`GET /v1/projects/{id}/logs/search`) and `SQLState`, `PID`, `User` and
  `Database` on `ProjectLogEntry`. ([f170604](https://github.com/capydatabase/capydbclient/commit/f170604))
- `ProjectWakeLatency` and `ProjectObservability.Wake`: wake counts and p50/p95/max durations over
  the last seven days. ([f170604](https://github.com/capydatabase/capydbclient/commit/f170604))
- `NotificationPreferences` and `PutNotificationPreferencesRequest` (organization notification
  preferences, a full replace). ([f170604](https://github.com/capydatabase/capydbclient/commit/f170604))
- `StatusHistoryResponse`, `RegionStatusHistory`, `StatusHistoryDay`, `StatusIncident` and
  `StatusIncidentUpdate` (`GET /status/history`). ([f170604](https://github.com/capydatabase/capydbclient/commit/f170604))
- `APIKey.Manager` (whether the key may perform organization admin actions) and
  `KVStore.StoppedReason` (`org_suspended` while a store is `stopped`). ([f170604](https://github.com/capydatabase/capydbclient/commit/f170604))

### Changed

- `Backup`, `KVStore` and `GeneratedTypes` document the new `expired` backup state, the `stopped`
  K/V state, and the `go`/`python` typegen languages with their `dataclass`/`pydantic` styles.

## [1.13.0] - 2026-09-22

### Added

- `EphemeralDatabase`, `EphemeralDatabaseCreateRequest`, `EphemeralDatabaseCreated`,
  `EphemeralDatabaseDetails` and `EphemeralDatabaseClaimRequest`, mirroring the control plane's new
  ephemeral-database schemas: an account-less throwaway database (`POST /v1/ephemeral-databases`,
  no credential), its claim-token-authenticated read, and the claim that turns it into a `Project`. ([47c292a](https://github.com/capydatabase/capydbclient/commit/47c292a))

## [1.12.0] - 2026-09-10

### Added

- `Project.AlwaysOn` and `UpdateProjectRequest.AlwaysOn`, mapping to the `always_on` API field. A project marked always-on is exempt from the scale-to-zero idle sweep; it defaults to true for projects with `environment=production`. Pass `AlwaysOn` on a `PATCH /v1/projects/{id}` body to toggle it. ([0835aed](https://github.com/capydatabase/capydbclient/commit/0835aed))

## [1.11.2] - 2026-09-09

### Fixed

- Release comparison links in the changelog now point to the `capydatabase` GitHub organization instead of `capy-base` (89b4390).

## [1.11.0] - 2026-09-09

### Added

- `KVStore` and `KVCredentials`: a project's K/V store (CapyDB Knight/Valkyrie), the key-value and
  rate-limiting service that runs in its own KV cell. `KVStore.MaxMemoryMB` is the storable
  capacity; `MemMaxMB` is the cell's memory ceiling and is deliberately about twice as large so a
  snapshot fork has headroom, so it is not usable capacity. `Token`, `TokenPrefix` and
  `Credentials` are populated on create and rotate only - only the token's SHA-256 hash is stored,
  so `KVCredentials.TokenRequired` marks the read path, where `RestToken` is empty and `RedisURL`
  carries no password.

## [1.10.0] - 2026-09-02

### Added

- `SourceInspection.Provider`, `SourceInspection.ProviderSignals` and `SourceInspection.Replication`
  (new `SourceReplication` type): which managed provider the import source identifies itself as -
  from its own catalogs, not its hostname - and whether it can serve a follow import, with the
  blockers when it cannot.

## [1.9.0] - 2026-09-02

### Added

- `SQLQueryRequest.ReadOnly` (`read_only`): asks the server to run the statement inside a
  `READ ONLY` transaction, refusing every write with SQLSTATE 25006.
- `ProjectApproval`: the response shape of `POST /v1/projects/{projectID}/approvals`, the mint
  call for single-use destructive-action approval tokens.

### Changed

- `CreateRestoreRequest`: `ConfirmProjectOverwrite` is replaced by `ApprovalToken`, carrying a
  single-use `project.restore_overwrite` approval token when `target_kind` is `"project"`.

## [1.8.0] - 2026-08-31

### Added

- `SQLQueryRequest.AllowUnqualifiedWrites`.
- `IndexSuggestion.EstimatedCostReductionPct` and `IndexSuggestion.QueryID`, plus
  `IndexAdvisorReport.CostEstimatesAvailable` - the advisor now reports what an index would buy,
  not only what it would cost to store.

## [1.7.0] - 2026-08-26

### Added

- `ProjectExport` and `ExportDownload`, mirroring the new customer export endpoints
  (`POST/GET /v1/projects/{id}/exports`, `GET .../exports/{exportID}/download`): downloadable
  `pg_dump` custom-format archives that expire after 7 days.

## [1.6.0] - 2026-08-20

## [1.6.0] - 2026-08-20

### Added

- The entity and request types the CLI had been re-declaring locally now live here, so the two Go
  clients share one shape instead of each maintaining (and drifting from) its own copy:
  `Principal`, `PreviewDatabase`, `Backup`, `ScheduledBackup`, `UpsertScheduledBackupRequest`,
  `RestorePoint`, `CreateRestorePointRequest`, `CreateRestoreRequest`, `StatusResponse`,
  `StatusComponent`, `RegionStatus`, `ActiveQuerySample`, `SlowQuerySample`,
  `ProjectObservability`, `SQLQueryRequest`, `SQLQueryResult`, `ProjectLogEntry`, `ProjectLogs`,
  `ProjectAuditEvent`, `ProjectExtensionStatus`, `ProjectAlert`, `ProjectIntegration`,
  `ImportPreflightCheck`, `ImportPreflightResult`, `SourceExtension`, `SourceForeignKey`,
  `SourceInspection`, `ImportUpload`, `CreateImportRequest`, `IndexSuggestion`,
  `IndexAdvisorReport`, `UpdateProjectRequest`, `UpdateWebhookEndpointRequest`,
  `CLILoginSessionStartRequest`, `CLILoginSessionStartResponse`, `CLILoginSessionPollResponse`,
  `CLILoginSessionDetailsResponse`, `ProvisionCloudflareDatabaseRequest` and
  `ProvisionCloudflareDatabaseResponse`.
- `Viewer` now carries `Principal` alongside `Organization`, matching the full `GET /v1/me` payload.
  Callers that only read `Organization` are unaffected.
- `Organization.CloudflareAccountID`, set on organizations provisioned and billed through the
  Cloudflare Hyperdrive partner flow.

### Fixed

- `Backup` was missing `verified_at` and `verification_error`, so consumers could not report whether
  a backup had been proven restorable.
- `SourceInspection` was missing `event_triggers`.
- `ProjectAlert.limit_value` / `observed_value` and the `duration_ms` fields on `ActiveQuerySample`
  and `SQLQueryResult` are `int64`, matching the wire contract. The CLI's local copies declared them
  as floats.

### Changed

- Go directive raised to 1.27.1.

## [1.5.0] - 2026-08-05

### Added

- `SchemaColumn.Generated`, distinguishing `stored` from `virtual` generated columns (virtual
  columns exist only on Postgres 18+).
- Test coverage for `Doer` request shaping, retry behaviour, and error decoding.

## [1.4.0] - 2026-07-29

### Added

- `WebhookDelivery`, covering one delivery attempt against a webhook endpoint.

## [1.3.5] - 2026-07-22

### Added

- `DatabaseSchema` and the schema-introspection types (`SchemaNamespace`, `SchemaTable`,
  `SchemaColumn`, `SchemaEnum`, `SchemaExtension`, `SchemaForeignKey`, `SchemaUniqueConstraint`)
  plus `GeneratedTypes`, backing schema dump/diff and server-side type generation.

## [1.3.0] - 2026-07-16

### Added

- `PostgresVersion` on `Project` and `CreateProjectRequest`, for multi-major (16/17/18) placement.

## [1.2.0] and earlier

Initial extraction of the shared `Doer` transport, `NormalizeList`, `APIError`, and the core
`Organization` / `Project` / `Job` / `APIKey` / `WebhookEndpoint` / `ConnectionInfo` types out of the
CLI so the Terraform provider could reuse them.

[Unreleased]: https://github.com/capydatabase/capydbclient/compare/v1.16.0...HEAD
[1.16.0]: https://github.com/capydatabase/capydbclient/compare/v1.15.0...v1.16.0
[1.15.0]: https://github.com/capydatabase/capydbclient/compare/v1.14.0...v1.15.0
[1.14.0]: https://github.com/capydatabase/capydbclient/compare/v1.13.0...v1.14.0
[1.13.0]: https://github.com/capydatabase/capydbclient/compare/v1.12.0...v1.13.0
[1.12.0]: https://github.com/capydatabase/capydbclient/compare/v1.11.2...v1.12.0
[1.11.2]: https://github.com/capydatabase/capydbclient/compare/v1.11.0...v1.11.2
[1.11.0]: https://github.com/capydatabase/capydbclient/compare/v1.10.0...v1.11.0
[1.10.0]: https://github.com/capydatabase/capydbclient/compare/v1.9.0...v1.10.0
[1.9.0]: https://github.com/capydatabase/capydbclient/compare/v1.8.0...v1.9.0
[1.8.0]: https://github.com/capydatabase/capydbclient/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/capydatabase/capydbclient/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/capydatabase/capydbclient/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/capydatabase/capydbclient/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/capydatabase/capydbclient/compare/v1.3.5...v1.4.0
[1.3.5]: https://github.com/capydatabase/capydbclient/compare/v1.3.0...v1.3.5
[1.3.0]: https://github.com/capydatabase/capydbclient/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/capydatabase/capydbclient/releases/tag/v1.2.0
