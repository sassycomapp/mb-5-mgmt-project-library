---
title: "mb-5-mgmt-f-071-schema"
updated: "2026-12-28"
doc-id: "mb-e2db9656"
type: feature
tags: ["database", "hosting"]
aliases: ["mb-e2db9656"]
---
# mb-5-mgmt-f-071 — Schema

The tables this feature owns, in Mgmt's own database. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `client_jobs`

| Column | Type | Notes |
|---|---|---|
| `client_id` | link → clients | |
| `kind` | string | `new` / `exit` / `withdraw` / `replace_credentials` |
| `step` | string | The step being worked (specification 1.2, 1.4) |
| `status` | string | `running` / `waiting` / `failed` / `done` |
| `attempts` | number | Of the current step |
| `error` | string | The last failure |
| `cause` | string | Exit: `cancelled` / `unpaid` / `mybizz` (a `test` or `own` client removed by the Mgmt Owner) |
| `export_manifest` | simpleObject | Exit: the checked files and their sizes |
| `confirm_token_hash` | string | Exit: SHA-256 |
| `confirmed_at` | datetime | |
| `remove_after` | datetime | Exit: 14 days after the export |
| `created_at` | datetime | |
| `updated_at` | datetime | |

## `client_resources`

One row per client: what was created, so that it can be changed and removed.

| Column | Type | Notes |
|---|---|---|
| `client_id` | link → clients | |
| `server_id` | link → servers | |
| `database_name`, `database_user` | string | |
| `container_name` | string | |
| `image_digest` | string | The release image the container runs; written at New client and by f-072 |
| `previous_digest` | string | The image before the last move; written by f-072 |
| `cloudflare_account_id`, `bucket_name`, `r2_token_id` | string | |
| `cloudflare_zone_id` | string | The zone `find_zone` gave at New client; every later change of the client's records uses it. For Mybizz-FDA, Mybizz's own zone |
| `ses_tenant_arn`, `ses_identity`, `ses_config_set`, `receipt_rule`, `aws_access_key_id` | string | Identifiers only, no secret |
| `sns_topic_arns` | simpleObject | |
| `sqs_queue_url` | string | The client's dead-letter queue |
| `aws_account_id` | string | The AWS account that holds the client's email resources |
| `dns_record_ids` | simpleObject | Every record Mgmt wrote |
| `credentials_replaced_at` | datetime | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

## `client_settings_backups`

| Column | Type | Notes |
|---|---|---|
| `client_id` | link → clients | One row per client, replaced at each settings change |
| `ciphertext` | string | The settings file, encrypted with Mybizz's backup public key |
| `created_at` | datetime | |

## Links

- **Governs:** [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (rules and column types of every table); [[[default:security-global/requirements/sec-requirements-data-table-creation]]](C:/dev/project-library-global/security-global/requirements/sec-requirements-data-table-creation.md) (who may read and write a new table).
- **Uses:** [[[default:anvil-docs/data-tables/data-security]]](C:/dev/project-library-global/anvil-docs/data-tables/data-security.md) (tables closed to client code); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-072/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-072/scope.md).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md).
- **Topics:** database; hosting.
