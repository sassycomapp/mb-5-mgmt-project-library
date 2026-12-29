---
title: "mb-5-mgmt-f-078-schema"
updated: "2026-12-28"
doc-id: "mb-9a7442ed"
type: feature
tags: ["database", "messages"]
aliases: ["mb-9a7442ed"]
---
# mb-5-mgmt-f-078 — Schema

The tables this feature owns, in Mgmt's own database. They follow the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `tickets`

Deleted as scope rule 10 sets out.

| Column | Type | Notes |
|---|---|---|
| `reference` | string | `T-` and six digits |
| `client_id` | link → clients | Empty for a demo app |
| `demo_app` | string | The demo app's name; empty for a client |
| `type` | string | `problem` / `feedback` |
| `subject` | string | |
| `stops_business` | bool | |
| `user_name`, `user_email`, `user_role`, `language` | string | The sender of the first message |
| `page`, `product`, `release` | string | |
| `status` | string | `open` / `answered` / `closed` |
| `tags` | simpleObject | List of strings |
| `waiting_since`, `acknowledged_at`, `first_answered_at`, `last_reply_at`, `closed_at` | datetime | |
| `created_at`, `updated_at` | datetime | |

## `ticket_messages`

| Column | Type | Notes |
|---|---|---|
| `ticket_id` | link → tickets | |
| `request_id` | string | From the instance; empty for Mybizz's messages |
| `sender_name`, `sender_email`, `sender_role` | string | Empty for Mybizz's messages |
| `author` | link → users | The Mgmt user; empty for a client's message |
| `text` | string | |
| `screenshot` | media | |
| `created_at` | datetime | |

## Settings

| `config` key | Notes |
|---|---|
| `ticket_number` | The last ticket number used |

## Links

- **Governs:** [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (rules and column types of every table); [[[default:security-global/requirements/sec-requirements-data-table-creation]]](C:/dev/project-library-global/security-global/requirements/sec-requirements-data-table-creation.md) (who may read and write a new table).
- **Uses:** [[[default:anvil-docs/data-tables/data-security]]](C:/dev/project-library-global/anvil-docs/data-tables/data-security.md) (tables closed to client code).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-078/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-078/scope.md).
- **Topics:** database; messages.
