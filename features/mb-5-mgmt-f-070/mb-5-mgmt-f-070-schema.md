---
title: "mb-5-mgmt-f-070-schema"
updated: "2026-12-28"
doc-id: "mb-613e17ef"
type: feature
tags: ["database", "business"]
aliases: ["mb-613e17ef"]
---
# mb-5-mgmt-f-070 — Schema

The tables this feature owns, in Mgmt's own database. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `clients`

One row per client of every product: the client registry.

| Column | Type | Written by | Notes |
|---|---|---|---|
| `reference` | string | f-070 | Unique; `{product code}{five digits}`: `fda`, `subs`, `cs`, `ecom` |
| `product` | string | f-070 | `mb-1-fda` / `mb-2-subs` / `mb-3-cs` / `mb-4-ecom` |
| `kind` | string | f-070 | `paying` / `test` / `own`; written once, when the row is made |
| `business_name` | string | f-070, event `business_name_changed` (f-004) | |
| `country` | string | f-070 | ISO 3166-1 alpha-2, from registration |
| `language` | string | f-070 | The language chosen at registration: Mgmt's emails to the Owners, and the instance's first business language |
| `trade` | string | f-070 | From registration (f-003), passed to the instance at New client; empty for `mb-1-fda` |
| `owner_full_name` | string | f-070 | The registering Owner |
| `owner_emails` | simpleObject | f-070, event `owners_changed` (f-001) | List of every active Owner's email |
| `instance_name` | string | f-070 | Unique |
| `domain` | string | f-070, f-071 | Empty for `mb-1-fda` |
| `base_url` | string | f-071 | The instance's address for the management endpoint |
| `event_token_hash` | string | f-071 | SHA-256 of the instance's event push token; unique |
| `state` | string | f-070, f-071 | `provisioning` / `active` / `suspended` / `exiting` / `exited` |
| `suspend_reason` | string | f-071 | `payment` / `abuse` / `fair_use` / `exit`; empty unless `suspended`, `exiting` or `exited` |
| `public_open` | bool | f-071 | While suspended: whether the public website stays open |
| `plan` | string | f-076 | `monthly` / `annual` / `enterprise_monthly` / `enterprise_annual` |
| `price_currency` | string | f-076 | ISO 4217 of the Paddle price |
| `assisted_setup` | bool | f-076 | |
| `requested_change` | string | f-076 | The plan change waiting for the end of the paid period; empty when none |
| `referral_code` | string | f-076 | The client's own code, from its first annual payment; unique |
| `referred_by` | link → clients | f-070 | The client whose code was entered at registration |
| `paddle_customer_id`, `paddle_subscription_id` | string | f-070 | Empty for a `test` or `own` client |
| `paid_until` | datetime | f-076 | |
| `payment_failed_at` | datetime | f-076 | Empty when paid up |
| `terms_accepted_at` | datetime | f-070 | Mybizz's Terms of Service and Privacy Policy, from registration; empty for a `test` or `own` client |
| `legal_ack_at` | datetime | event `legal_acknowledged` (f-026) | |
| `tax_country`, `system_currency` | string | event `currency_fixed` (f-034) | Fixed once received |
| `onboarded_at` | datetime | f-071 | When New client finished |
| `onboarding_completed_at` | datetime | event `onboarding_completed` (f-003) | |
| `container_size` | string | f-071, f-074 | `1g` / `2g` / `8g` |
| `release` | string | f-073 | From the last heartbeat |
| `last_heartbeat_at` | datetime | f-073 | |
| `last_active` | datetime | f-073 | The latest team member sign-in |
| `database_size` | number | f-073 | Bytes |
| `ai_spend_month` | number | f-079 | Pence, this calendar month |
| `whatsapp_phone_number_id`, `whatsapp_account_id` | string | f-074 | Empty when not connected (f-046) |
| `exited_at` | datetime | f-071 | |
| `delete_after` | datetime | f-070 | 10 years after `exited_at` |
| `created_at` | datetime | | |
| `updated_at` | datetime | | |

## `client_amendments`

The amendment log: one row per change to a `clients` row, except a heartbeat's figures. Append-only.

| Column | Type | Notes |
|---|---|---|
| `client_id` | link → clients | |
| `kind` | string | `registered`, `state_changed`, `plan_changed`, `owners_changed`, `business_name_changed`, `legal_acknowledged`, `currency_fixed`, `onboarding_completed`, `whatsapp_changed`, `token_replaced`, `field_changed` |
| `before` | simpleObject | The changed fields' earlier values |
| `after` | simpleObject | Their new values |
| `source` | string | `registration` / `event` / `paddle` / `mgmt_user` / `automatic` |
| `user_id` | link → users | The Mgmt user, for `mgmt_user` |
| `created_at` | datetime | UTC |

## `client_counters`

| Column | Type | Notes |
|---|---|---|
| `product` | string | One row per product |
| `last_value` | number | Raised by one, inside the transaction that creates the client |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

## `config`

Mgmt's own settings, kept as keys. It has the columns of the products' `config` table (f-004), which Mgmt does not have.

| Column | Type | Notes |
|---|---|---|
| `key` | string | Unique; a key listed under "Settings" in the schema of the feature that keeps it |
| `value` | simpleObject | |
| `category` | string | `platform` |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |
| `updated_by` | link → users | Empty when written by a task |

## Settings

| `config` key | Notes |
|---|---|
| `records_copy_last_run` | The date of the last successful daily copy |

## Links

- **Governs:** [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (rules and column types of every table); [[[default:security-global/requirements/sec-requirements-data-table-creation]]](C:/dev/project-library-global/security-global/requirements/sec-requirements-data-table-creation.md) (who may read and write a new table).
- **Uses:** [[[default:anvil-docs/data-tables/data-security]]](C:/dev/project-library-global/anvil-docs/data-tables/data-security.md) (tables closed to client code); [[[default:shared-features/shared-f-004/scope]]](C:/dev/project-library-global/shared-features/shared-f-004/scope.md); [[[default:shared-features/shared-f-003/scope]]](C:/dev/project-library-global/shared-features/shared-f-003/scope.md); [[[default:shared-features/shared-f-001/scope]]](C:/dev/project-library-global/shared-features/shared-f-001/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-076/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-076/scope.md); [[[default:shared-features/shared-f-026/scope]]](C:/dev/project-library-global/shared-features/shared-f-026/scope.md); [[[default:shared-features/shared-f-034/scope]]](C:/dev/project-library-global/shared-features/shared-f-034/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-079/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-079/scope.md); [[[default:shared-features/shared-f-046/scope]]](C:/dev/project-library-global/shared-features/shared-f-046/scope.md).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md).
- **Topics:** database; business.
