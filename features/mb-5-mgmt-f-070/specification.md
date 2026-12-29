---
title: "mb-5-mgmt-f-070-specification"
updated: "2026-12-28"
doc-id: "mb-550a40ea"
type: feature
tags: ["business", "database"]
aliases: ["mb-550a40ea"]
---
# mb-5-mgmt-f-070 — Specification

Rule numbers are those of `scope.md`.

## 1. Behaviour

### 1.1 Creating the record (f-070.1)

1. On Paddle's `subscription.activated` for a registration id (f-013 specification 1.3, handled by f-076), `create_client(registration, paddle_customer_id, paddle_subscription_id)` runs in one transaction: it raises the product's `client_counters` row, makes the reference from the product code and the new value padded to five digits, writes the `clients` row from the `registrations` row (f-003) with `kind` `paying` and `state` `provisioning`, `referred_by` from the registration's referral code, and the Paddle ids, writes the `registered` amendment, keeps the registration's Cloudflare account id with f-071 `open_client_resources`, and deletes the registration row. f-076 then records the referral and f-071 runs New client.
2. A second `subscription.activated` for the same registration id finds the client by `paddle_subscription_id` and does nothing.
3. New client (f-071) writes `base_url`, `event_token_hash`, `container_size`, `onboarded_at` and `state` `active` through `amend_client`.

#### A client that pays nothing (rules 10 to 13)

`create_test_client(product, kind, details)` is called from the Clients screen by the Mgmt Owner with a fresh second factor. `details` holds the business name, trade (not for `mb-1-fda`), country, language, the Owner's full name and email, the instance name, the domain (not for `mb-1-fda`) and the id of the Cloudflare account that holds the client's storage.

1. It refuses `invalid_kind` for any kind but `test` and `own`, and makes the checks of f-003 rule 2 on the country, instance name and email. The state of the product's registration is not asked.
2. It refuses `no_release` when f-072 `current_release(product)` gives no image, and for `own` also while the product has no `completed` release.
3. It refuses `account_not_reachable` when Mybizz's Cloudflare user is neither a member of the account nor invited to it; it accepts a waiting invitation. Where a domain is needed, it refuses `domain_not_in_account` when f-071 `find_zone` finds none.
4. In one transaction it makes the reference from the product's `client_counters` row, writes the `clients` row with the kind, `state` `provisioning` and empty Paddle, plan and referral fields, keeps the account id with `open_client_resources`, and writes the `registered` amendment with source `mgmt_user` and the user. A refusal or failure writes nothing.
5. It writes the audit record and messages the developer (f-080), then calls f-071 `start_new_client`. The steps are those of every client.

`paying_clients()` gives the clients of kind `paying`. Every count or task about money uses it: f-076's billing tasks and screens, and f-081's client steps.

### 1.2 Changing the record (f-070.1, f-070.2)

1. Every change goes through `amend_client(client, changes, kind, source, user)`, server-only: it checks that each field is one the calling feature owns (schema column "Written by"), refuses `not_owner` otherwise and `kind_fixed` for `kind`, writes the fields and one `client_amendments` row with the earlier and new values in the same transaction. A change that changes nothing writes nothing.
2. Heartbeat figures (`release`, `last_heartbeat_at`, `last_active`, `database_size`) and `ai_spend_month` are written by `record_heartbeat(client, figures)` (f-073) and f-079's counter, with no amendment row.
3. f-070 registers handlers with f-073's event receiver for the instance events it owns:

| Event (f-012) | Change |
|---|---|
| `owners_changed` (f-001) | `owner_emails` |
| `business_name_changed` (f-004) | `business_name` |
| `legal_acknowledged` (f-026) | `legal_ack_at` |
| `currency_fixed` (f-034) | `tax_country`, `system_currency`; refused `already_fixed` once set |
| `onboarding_completed` (f-003) | `onboarding_completed_at` |

4. The Mgmt Owner may correct `business_name`, `owner_full_name` and `language` on the client page, as kind `field_changed`, source `mgmt_user`; every other field is changed only by its owning feature.

### 1.3 Screens (f-070.1)

1. Clients lists every client with reference, product, kind, business name, state, plan and heartbeat age, filtered by product, kind and state and searched by reference, business name, Owner email or domain.
2. The client page shows the record in groups (identity, instance, billing, onboarding, health, WhatsApp) and its amendment log, newest first. A `test` or `own` client shows its kind and no billing group. The Mgmt Owner's button **New test client** opens the form of `create_test_client`.
3. Staff sees the list and the identity, instance, onboarding and health groups only; `get_client` leaves out the billing, Paddle and referral fields for Staff.

### 1.4 Retained records (f-070.2)

1. When f-071 sets `state` `exited`, it sets `exited_at`; `amend_client` sets `delete_after` to 10 years later (decision 34; [[[default:specifications-global/spec-regulatory-compliance-baseline]]](C:/dev/project-library-global/specifications-global/spec-regulatory-compliance-baseline.md), Standard Data Retention Periods).
2. The task `purge_exited_clients`, daily at 04:00 UTC, deletes each client past `delete_after` with its amendment rows, its remaining `client_jobs` rows (f-071) and its `referrals` and `client_billing` rows (f-076), and writes one row to Mgmt's audit record (f-080) with the reference only.

### 1.5 The daily copy (f-070.3)

1. The task `copy_records`, daily at 03:00 UTC, reads every Mgmt table except the Vault's values, writes them as one gzip-compressed JSON file to Mybizz's own R2 bucket at `records/{YYYY-MM-DD}.json.gz`, sets `records_copy_last_run`, and deletes files in `records/` older than 35 days.
2. A failure is retried once after 30 minutes; a second failure is an immediate message to the developer (f-080). A day with no successful copy by 06:00 UTC is reported in the daily summary.
3. `restore_records(date)` (Owner, fresh second factor) reads that day's file into Mgmt only while Mgmt holds no `clients` and no `registrations` row, else refuses `not_empty`; the rows made since set-up are replaced by the file's. The Vault is not in the copy: the Owner enters Mybizz's keys again, and `restore_records` starts the replacement job of `mb-5-mgmt-f-071` 1.7 for every client with a `client_resources` row; a job that fails because a key is not yet entered is continued with `retry_job`.

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `list_clients` | Owner, Staff | Filters, search | Clients | — |
| `get_client` | Owner, Staff | Reference | Record and amendments; Staff without billing fields | `not_found` |
| `correct_client` | Owner | Reference, field, value | Record | `not_allowed`, `invalid` |
| `create_test_client` | Owner (fresh second factor) | Product, kind, details (1.1) | Reference | `not_allowed`, `invalid_kind`, `no_release`, `country_not_served`, `instance_name_invalid`, `instance_name_taken`, `email_invalid`, `account_not_reachable`, `domain_not_in_account` |
| `restore_records` | Owner (fresh second factor) | Date | — | `not_empty`, `not_found` |

Server-only: `create_client` (f-076), `paying_clients` (f-076, f-081), `amend_client` (Mgmt's features), `record_heartbeat` (f-073), the event handlers, the tasks `copy_records` and `purge_exited_clients`.

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `registrations` (f-003) | `create_client` | f-003; deleted by `create_client` |
| `clients` | Every Mgmt feature | `create_client`, `create_test_client`, `amend_client`, `record_heartbeat` |
| `client_amendments` | Client page | `amend_client`, `create_client`, `create_test_client` |
| `client_counters` | `create_client`, `create_test_client` | `create_client`, `create_test_client` |
| `client_resources` (f-071) | — | Through `open_client_resources` |
| `releases` (f-072) | `create_test_client`, through `current_release` | — |
| Mybizz's R2 bucket `records/` | `restore_records` | `copy_records` |

## 4. Integrations

| Service | Use | On failure |
|---|---|---|
| Cloudflare R2, Mybizz's own bucket | The daily copy | Retried once; then the developer is messaged |
| Cloudflare API | The account and domain checks of `create_test_client` | Refused `account_not_reachable`; nothing is written |

## 5. Security

- The registry holds no credential: the management bearer token is in Mgmt's Vault, the event push token only as its SHA-256 hash.
- `create_test_client` makes a working instance without a payment, so it is never public and never automatic: the server checks the Mgmt Owner's role and the fresh second factor before anything else, a refused call is audited too, and each success messages the developer. The kind is written by `create_client` and `create_test_client` alone, so no client moves out of billing.
- `client_amendments` has no update or delete function; only `purge_exited_clients` deletes rows, after the retention period.
- The R2 token used by `copy_records` reaches only Mybizz's bucket, and is held in Mgmt's Vault.
- Staff never receives billing, Paddle or referral fields from the server.

## 6. Text and languages

Mgmt's screens are in English (`mb-5-mgmt-f-006-a`).

## Links

- **Governs:** [[[default:specifications-global/spec-regulatory-compliance-baseline]]](C:/dev/project-library-global/specifications-global/spec-regulatory-compliance-baseline.md) (records and retention); [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles).
- **Uses:** [[[default:anvil-docs/server/scheduled-tasks]]](C:/dev/project-library-global/anvil-docs/server/scheduled-tasks.md) (daily copy); [[[default:shared-features/shared-f-006/specification]]](C:/dev/project-library-global/shared-features/shared-f-006/specification.md) (languages); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-079/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-079/specification.md) (AI spend); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-081/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-081/specification.md) (deadlines); [[[default:shared-features/shared-f-013/scope]]](C:/dev/project-library-global/shared-features/shared-f-013/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-076/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-076/scope.md); [[[default:shared-features/shared-f-003/scope]]](C:/dev/project-library-global/shared-features/shared-f-003/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-072/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-072/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/scope.md); [[[default:shared-features/shared-f-012/scope]]](C:/dev/project-library-global/shared-features/shared-f-012/scope.md); [[[default:shared-features/shared-f-001/scope]]](C:/dev/project-library-global/shared-features/shared-f-001/scope.md); [[[default:shared-features/shared-f-004/scope]]](C:/dev/project-library-global/shared-features/shared-f-004/scope.md); [[[default:shared-features/shared-f-026/scope]]](C:/dev/project-library-global/shared-features/shared-f-026/scope.md); [[[default:shared-features/shared-f-034/scope]]](C:/dev/project-library-global/shared-features/shared-f-034/scope.md).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/mb-5-mgmt-f-070-schema]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/mb-5-mgmt-f-070-schema.md).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/tests.md).
- **Topics:** business; database.
