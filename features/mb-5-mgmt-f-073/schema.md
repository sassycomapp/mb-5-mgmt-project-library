---
title: "mb-5-mgmt-f-073-schema"
updated: "2026-12-22"
doc-id: "mb-39c4d0be"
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
| `memory_percent`, `transfer_month` | number | From the server report |
| `checks` | simpleObject | Per daily check: time, result and figures |
| `drill_at` | datetime | |
| `drill_result` | simpleObject | Per table: manifest count and loaded count, or the error |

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

## `server_health`

| Column | Type | Notes |
|---|---|---|
| `server_id` | link → the server row (f-074) | One row per server |
| `report` | simpleObject | The latest server report |
| `reported_at` | datetime | |
| `failures` | number | Reports missed in a row |

## Settings

| `config` key | Notes |
|---|---|
| `health_checks_last_run` | Read by the status endpoint |
| `demo_token_hashes` | Per demo app: SHA-256 of its event push token |
