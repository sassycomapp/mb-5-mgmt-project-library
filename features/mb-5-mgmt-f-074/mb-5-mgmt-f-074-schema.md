---
title: "mb-5-mgmt-f-074-schema"
updated: "2026-12-28"
doc-id: "mb-6196bbb4"
type: feature
tags: ["database", "hosting"]
aliases: ["mb-6196bbb4"]
---
# mb-5-mgmt-f-074 — Schema

The tables this feature owns, in Mgmt's own database. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `servers`

| Column | Type | Notes |
|---|---|---|
| `product` | string | The Hetzner project |
| `name`, `ip_address`, `location` | string | |
| `hetzner_id` | string | |
| `kind` | string | `shared` / `enterprise` |
| `state` | string | `building` / `ready` / `failed` / `removed` |
| `join_token_hash` | string | Until joined |
| `token_hash` | string | SHA-256 |
| `token_set_at`, `last_call_at`, `created_at` | datetime | |
| `public_key` | string | The server's `age` public key |
| `runner_version` | string | The version the server's runner gave in its last call |
| `updated_at` | datetime | When the row was last changed |

## `runner_jobs`

Kept 90 days.

| Column | Type | Notes |
|---|---|---|
| `server_id` | link → servers | |
| `client_id` | link → clients | Empty for a server job |
| `function` | string | |
| `args` | simpleObject | No secret |
| `secret_args` | string | Encrypted; cleared when the job ends |
| `state` | string | `waiting` / `taken` / `done` / `failed` |
| `result` | simpleObject | No secret |
| `created_at`, `taken_at`, `ended_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |

## `client_moves`

| Column | Type | Notes |
|---|---|---|
| `client_id` | link → clients | |
| `kind` | string | `resize` / `enterprise` / `shared` |
| `move_at` | datetime | Empty until the Owner sets it |
| `state` | string | `requested` / `running` / `done` / `failed` |
| `error` | string | |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |

## `platform_keys`

| Column | Type | Notes |
|---|---|---|
| `name` | string | The Vault name of the key |
| `set_at`, `due_at` | datetime | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

## Settings

| `config` key | Notes |
|---|---|
| `runner_release` | The package servers install: `version`, `digest` (SHA-256), `set_at` |
| `backup_public_key`, `developer_ssh_public_key`, `developer_ip_addresses`, `mybizz_r2_endpoint`, `mybizz_r2_bucket` | The platform settings of `specification.md` 1.8; strings |

## Vault entries

`client_{reference}_oauth_state_key`, in Mgmt's Vault, one per client.

## Links

- **Governs:** [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (rules and column types of every table); [[[default:security-global/requirements/sec-requirements-data-table-creation]]](C:/dev/project-library-global/security-global/requirements/sec-requirements-data-table-creation.md) (who may read and write a new table).
- **Uses:** [[[default:anvil-docs/data-tables/data-security]]](C:/dev/project-library-global/anvil-docs/data-tables/data-security.md) (tables closed to client code).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/scope.md).
- **Topics:** database; hosting.
