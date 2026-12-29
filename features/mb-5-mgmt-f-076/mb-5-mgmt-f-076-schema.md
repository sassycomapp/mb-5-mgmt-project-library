---
title: "mb-5-mgmt-f-076-schema"
updated: "2026-12-28"
doc-id: "mb-f660b162"
type: feature
tags: ["database", "payments"]
aliases: ["mb-f660b162"]
---
# mb-5-mgmt-f-076 — Schema

The tables this feature owns, in Mgmt's own database. They follow the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md). The plan and payment columns of `clients` are f-070's schema.

## `client_billing`

One row per paying client (f-070).

| Column | Type | Notes |
|---|---|---|
| `client_id` | link → clients | |
| `status` | string | Paddle's subscription status |
| `state_at` | datetime | `occurred_at` of the newest event applied |
| `next_billed_at` | datetime | |
| `requested_move_at` | datetime | The Enterprise time the Owner chose |
| `discount_id`, `discount_credits` | string, number | The discount set for the next renewal |
| `chargebacks` | simpleObject | Per charged-back transaction: amount in minor units, currency, date, and whether open, reversed or paid |
| `payment_completed_at` | datetime | `occurred_at` of the newest completed payment |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

## `paddle_events`

Kept 12 months; the notification itself stays in the bucket.

| Column | Type | Notes |
|---|---|---|
| `event_id` | string | Unique |
| `type` | string | |
| `client_id` | link → clients | |
| `occurred_at`, `received_at` | datetime | |
| `r2_key` | string | |
| `status` | string | `pending` / `done` / `failed` |
| `attempts`, `error` | number, string | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

## `referrals`

One row per referral.

| Column | Type | Notes |
|---|---|---|
| `referrer_id`, `client_id` | link → clients | The referring and the referred client |
| `state` | string | `pending` / `confirmed` / `used` / `void` |
| `first_transaction_id` | string | The referred client's first annual payment |
| `used_transaction_id` | string | The renewal that used the credit |
| `created_at`, `updated_at` | datetime | |

## Settings

| `config` key | Notes |
|---|---|
| `paddle_environment` | `sandbox` / `live`; no value is `sandbox` |
| `paddle_prices` | Per environment: Paddle price id per product and plan, and assisted setup |
| `paddle_client_token_sandbox`, `paddle_client_token_live` | The client-side token each environment's checkout and price preview use. Not secret |
| `paddle_live_client_at` | When the first client was created in live; never emptied |

## Links

- **Governs:** [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (rules and column types of every table); [[[default:security-global/requirements/sec-requirements-data-table-creation]]](C:/dev/project-library-global/security-global/requirements/sec-requirements-data-table-creation.md) (who may read and write a new table).
- **Uses:** [[[default:anvil-docs/data-tables/data-security]]](C:/dev/project-library-global/anvil-docs/data-tables/data-security.md) (tables closed to client code); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-076/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-076/scope.md).
- **Topics:** database; payments.
