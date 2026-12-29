---
title: "mb-5-mgmt-f-073-schema"
updated: "2026-12-28"
doc-id: "mb-39c4d0be"
type: feature
tags: ["database", "hosting"]
aliases: ["mb-39c4d0be"]
---
# mb-5-mgmt-f-073 — Schema

The tables this feature owns, in Mgmt's own database. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `client_health`

One row per client or demo app: its latest figures.

| Column | Type | Notes |
|---|---|---|
| `client_id` | link → clients | Empty for a demo app |
| `demo_app` | string | |
| `heartbeat_at` | datetime | |
| `figures` | simpleObject | The heartbeat fields that are not registry fields |
| `usage`, `usage_at` | simpleObject, datetime | The latest daily usage figures |
| `memory_percent` | number | From the server report |
| `memory_peak_percent`, `memory_peak_at` | number, datetime | The highest of the last 24 hours |
| `db_connections`, `db_connection_limit` | number, number | From the server report |
| `db_connections_peak`, `db_connections_peak_at` | number, datetime | The highest of the last 24 hours |
| `checks` | simpleObject | Per daily check: time, result and figures |
| `drill_at` | datetime | |
| `drill_result` | simpleObject | Per table: manifest count and loaded count, or the error |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

## `client_events`

Kept 90 days.

| Column | Type | Notes |
|---|---|---|
| `client_id` | link → clients | Empty for a demo app |
| `demo_app` | string | |
| `kind` | string | |
| `data` | simpleObject | As received |
| `occurred_at`, `received_at` | datetime | |
| `error` | string | A handler's refusal or failure |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

## `health_alerts`

| Column | Type | Notes |
|---|---|---|
| `client_id` | link → clients | Empty for a server or demo app |
| `subject` | string | The server or demo app, when no client |
| `check` | string | |
| `severity` | string | `action` / `warning` |
| `details` | simpleObject | |
| `opened_at`, `closed_at`, `handled_at` | datetime | |
| `handled_by` | link → users | |
| `note` | string | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

## `server_health`

| Column | Type | Notes |
|---|---|---|
| `server_id` | link → servers | One row per server |
| `report` | simpleObject | The latest server report |
| `reported_at` | datetime | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

## Settings

| `config` key | Notes |
|---|---|
| `health_checks_last_run` | Read by the status endpoint |
| `demo_token_hashes` | Per demo app: SHA-256 of its event push token |

## Links

- **Governs:** [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (rules and column types of every table); [[[default:security-global/requirements/sec-requirements-data-table-creation]]](C:/dev/project-library-global/security-global/requirements/sec-requirements-data-table-creation.md) (who may read and write a new table).
- **Uses:** [[[default:anvil-docs/data-tables/data-security]]](C:/dev/project-library-global/anvil-docs/data-tables/data-security.md) (tables closed to client code).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/scope.md).
- **Topics:** database; hosting.
