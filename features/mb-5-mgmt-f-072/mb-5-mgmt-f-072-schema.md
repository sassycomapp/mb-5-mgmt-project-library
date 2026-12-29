---
title: "mb-5-mgmt-f-072-schema"
updated: "2026-12-28"
doc-id: "mb-183d28fa"
type: feature
tags: ["database", "hosting"]
aliases: ["mb-183d28fa"]
---
# mb-5-mgmt-f-072 — Schema

The tables this feature owns, in Mgmt's own database. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `releases`

One row per built image.

| Column | Type | Notes |
|---|---|---|
| `product` | string | `mb-1-fda` / `mb-2-subs` / `mb-3-cs` / `mb-4-ecom` |
| `tag`, `digest` | string | `digest` unique |
| `state` | string | `built` / `testing` / `tested` / `rolling_out` / `completed` / `rolled_back` |
| `stage` | string | `test` / `ten_percent` / `all` |
| `notes`, `action_required` | simpleObject | Text per language |
| `end_of_life` | simpleObject | From the latest report |
| `schema_fingerprint` | string | From the test client instance |
| `tests_confirmed_at`, `smoke_test_confirmed_at` | datetime | |
| `start_at`, `completed_at`, `notes_sent_at` | datetime | |
| `failure` | string | Why the release was rolled back |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |

## `release_instances`

| Column | Type | Notes |
|---|---|---|
| `release_id` | link → releases | |
| `client_id` | link → clients | |
| `stage` | string | |
| `state` | string | `waiting` / `moved` / `healthy` / `failed` / `rolled_back` / `skipped` |
| `previous_digest` | string | |
| `baseline_errors` | number | |
| `moved_at` | datetime | |
| `error` | string | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

## `image_findings`

| Column | Type | Notes |
|---|---|---|
| `product`, `vulnerability_id`, `package` | string | Unique together |
| `severity` | string | |
| `digests` | simpleObject | The images whose latest report lists it |
| `fix_released_at`, `first_reported_at`, `due_at`, `resolved_at` | datetime | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

## Settings

| `config` key | Notes |
|---|---|
| `release_test_client` | Per product: the test client instance's reference, of kind `test` (f-070) |
| `build_token_hash` | Per product: SHA-256 of the report token |

## Links

- **Governs:** [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (rules and column types of every table); [[[default:security-global/requirements/sec-requirements-data-table-creation]]](C:/dev/project-library-global/security-global/requirements/sec-requirements-data-table-creation.md) (who may read and write a new table).
- **Uses:** [[[default:anvil-docs/data-tables/data-security]]](C:/dev/project-library-global/anvil-docs/data-tables/data-security.md) (tables closed to client code); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-072/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-072/scope.md).
- **Topics:** database; hosting.
