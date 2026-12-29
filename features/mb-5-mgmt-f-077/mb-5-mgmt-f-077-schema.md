---
title: "mb-5-mgmt-f-077-schema"
updated: "2026-12-28"
doc-id: "mb-d84a4531"
type: feature
tags: ["database", "messages"]
aliases: ["mb-d84a4531"]
---
# mb-5-mgmt-f-077 — Schema

The tables this feature owns, in Mgmt's own database. They follow the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `platform_messages`

Kept 12 months.

| Column | Type | Notes |
|---|---|---|
| `texts` | simpleObject | Title and body per language |
| `link` | string | |
| `audience` | string | `owners`, or one user's email |
| `target` | simpleObject | One client, the group's filter or picks, or all active |
| `email_owners` | bool | |
| `send_at`, `expires_at` | datetime | |
| `status` | string | `draft` / `scheduled` / `sent` / `cancelled` |
| `created_by` | link → users | Empty for a feature's message |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |

## `message_deliveries`

| Column | Type | Notes |
|---|---|---|
| `message_id` | link → platform_messages | |
| `client_id` | link → clients | |
| `status` | string | `pending` / `delivered` / `failed` |
| `attempts`, `error` | number, string | |
| `delivered_at`, `emailed_at` | datetime | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

## Settings

| `config` key | Notes |
|---|---|
| `platform_settings` | The value of each platform setting |

## Links

- **Governs:** [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (rules and column types of every table); [[[default:security-global/requirements/sec-requirements-data-table-creation]]](C:/dev/project-library-global/security-global/requirements/sec-requirements-data-table-creation.md) (who may read and write a new table).
- **Uses:** [[[default:anvil-docs/data-tables/data-security]]](C:/dev/project-library-global/anvil-docs/data-tables/data-security.md) (tables closed to client code).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-077/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-077/scope.md).
- **Topics:** database; messages.
