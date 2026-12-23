---
title: "mb-5-mgmt-f-080-schema"
updated: "2026-12-23"
doc-id: "mb-5f042ee5"
---
# mb-5-mgmt-f-080 — Schema

The tables this feature owns, in Mgmt's own database. They follow the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md). The audit record is `activity_log` (f-001).

## `developer_messages`

Kept 90 days.

| Column | Type | Notes |
|---|---|---|
| `kind` | string | `immediate` / `summary` |
| `subject`, `text`, `link` | string | |
| `attempts`, `error` | number, string | |
| `created_at`, `sent_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |

## `incidents`

Kept 6 years after closing.

| Column | Type | Notes |
|---|---|---|
| `reference` | string | `INC-` and three digits |
| `title`, `description` | string | |
| `personal_data`, `mybizz_controls` | bool | |
| `clients` | simpleObject | List of client references |
| `detected_at`, `contained_at`, `insurer_called_at`, `ico_reported_at`, `clients_notified_at`, `closed_at`, `reviewed_at` | datetime | |
| `ico_not_needed_reason`, `clients_not_needed_reason`, `review` | string | |
| `created_at`, `updated_at` | datetime | |

## `incident_entries`

| Column | Type | Notes |
|---|---|---|
| `incident_id` | link → incidents | |
| `text` | string | A note, or the field with its old and new value |
| `author` | link → users | |
| `created_at` | datetime | |
