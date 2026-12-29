---
title: "mb-5-mgmt-f-079-schema"
updated: "2026-12-28"
doc-id: "mb-eaed0ad9"
type: feature
tags: ["database", "AI and voice"]
aliases: ["mb-eaed0ad9"]
---
# mb-5-mgmt-f-079 — Schema

The table this feature owns, in Mgmt's own database. It follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `gateway_usage`

One row per client, demo app or Mybizz, per UK day; kept 13 months; no content of any call.

| Column | Type | Notes |
|---|---|---|
| `client_id` | link → clients | Empty for a demo app or Mybizz |
| `source` | string | The client's reference, the demo app's name or `mybizz` |
| `day` | date | |
| `text_calls`, `transcribe_calls`, `speech_calls` | number | |
| `input_tokens`, `output_tokens`, `audio_seconds`, `characters` | number | |
| `groq_pence`, `polly_pence` | number | |
| `refused`, `failed` | number | |
| `last_failed_at` | datetime | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

## Settings

| `config` key | Notes |
|---|---|
| `usd_to_gbp` | `rate` (pounds for one US dollar, an exact string) and `month`; written by `fetch_usd_rate` |
| `gateway_health` | `last_success_at`, and `failures`, the times of the provider failures of the last 15 minutes; no content |

## Links

- **Governs:** [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (rules and column types of every table); [[[default:security-global/requirements/sec-requirements-data-table-creation]]](C:/dev/project-library-global/security-global/requirements/sec-requirements-data-table-creation.md) (who may read and write a new table).
- **Uses:** [[[default:anvil-docs/data-tables/data-security]]](C:/dev/project-library-global/anvil-docs/data-tables/data-security.md) (tables closed to client code).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-079/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-079/scope.md).
- **Topics:** database; AI and voice.
