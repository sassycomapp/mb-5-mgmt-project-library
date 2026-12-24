---
title: "mb-5-mgmt-f-070-specification"
updated: "2026-12-24"
doc-id: "mb-550a40ea"
---
# mb-5-mgmt-f-070 — Specification

Rule numbers are those of `scope.md`.

## 1. Behaviour

### 1.1 Creating the record (f-070.1)

1. On Paddle's `subscription.activated` for a registration id (f-013 specification 1.3, handled by f-076), `create_client(registration, paddle_customer_id, paddle_subscription_id)` runs in one transaction: it raises the product's `client_counters` row, makes the reference from the product code and the new value padded to five digits, writes the `clients` row from the `registrations` row (f-003) with `state` `provisioning`, `referred_by` from the registration's referral code, and the Paddle ids, writes the `registered` amendment, and deletes the registration row. f-076 then records the referral and f-071 runs New client.
2. A second `subscription.activated` for the same registration id finds the client by `paddle_subscription_id` and does nothing.
3. New client (f-071) writes `base_url`, `event_token_hash`, `container_size`, `onboarded_at` and `state` `active` through `amend_client`.

### 1.2 Changing the record (f-070.1, f-070.2)

1. Every change goes through `amend_client(client, changes, kind, source, user)`, server-only: it checks that each field is one the calling feature owns (schema column "Written by"), refuses `not_owner` otherwise, writes the fields and one `client_amendments` row with the earlier and new values in the same transaction. A change that changes nothing writes nothing.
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

1. Clients lists every client with reference, product, business name, state, plan and heartbeat age, filtered by product and state and searched by reference, business name, Owner email or domain.
2. The client page shows the record in groups (identity, instance, billing, onboarding, health, WhatsApp) and its amendment log, newest first.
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
| `restore_records` | Owner (fresh second factor) | Date | — | `not_empty`, `not_found` |

Server-only: `create_client` (f-076), `amend_client` (Mgmt's features), `record_heartbeat` (f-073), the event handlers, the tasks `copy_records` and `purge_exited_clients`.

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `registrations` (f-003) | `create_client` | f-003; deleted by `create_client` |
| `clients` | Every Mgmt feature | `create_client`, `amend_client`, `record_heartbeat` |
| `client_amendments` | Client page | `amend_client`, `create_client` |
| `client_counters` | `create_client` | `create_client` |
| Mybizz's R2 bucket `records/` | `restore_records` | `copy_records` |

## 4. Integrations

| Service | Use | On failure |
|---|---|---|
| Cloudflare R2, Mybizz's own bucket | The daily copy | Retried once; then the developer is messaged |

## 5. Security

- The registry holds no credential: the management bearer token is in Mgmt's Vault, the event push token only as its SHA-256 hash.
- `client_amendments` has no update or delete function; only `purge_exited_clients` deletes rows, after the retention period.
- The R2 token used by `copy_records` reaches only Mybizz's bucket, and is held in Mgmt's Vault.
- Staff never receives billing, Paddle or referral fields from the server.

## 6. Text and languages

Mgmt's screens are in English (`mb-5-mgmt-f-006-a`).
