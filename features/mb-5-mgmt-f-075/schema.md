---
title: "mb-5-mgmt-f-075-schema"
updated: "2026-12-23"
doc-id: "mb-58a9d876"
---
# mb-5-mgmt-f-075 — Schema

The table this feature owns, in Mgmt's own database. It follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `client_limits`

One row per client and resource.

| Column | Type | Notes |
|---|---|---|
| `client_id` | link → clients | |
| `resource` | string | `database_size` / `email_marketing` / `email_all` / `email_reputation` / `ai_spend` / `data_transfer` |
| `month` | string | `YYYY-MM`; empty for database size and reputation |
| `value` | number | Bytes, emails or pence; empty for reputation |
| `level`, `level_at` | string, datetime | `none` / `warning` / `limit` |
| `told_level` | string | The highest level told in this month or spell |
| `applied` | string | The value last sent to the instance |
| `applied_at` | datetime | |
| `counter` | simpleObject | Data transfer: server, container and last count |
| `allowance`, `allowance_note` | number, string | Database size only |
| `notice_at`, `notice_note` | datetime, string | Data transfer only; lapses 60 days after `notice_at` unless the client was suspended |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |
