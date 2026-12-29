---
title: "mb-5-mgmt-f-081-schema"
updated: "2026-12-28"
doc-id: "mb-7e106844"
type: feature
tags: ["database", "business"]
aliases: ["mb-7e106844"]
---
# mb-5-mgmt-f-081 — Schema

The tables this feature owns, in Mgmt's own database. They follow the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `deadlines`

A row is deleted 2 years after its date.

| Column | Type | Notes |
|---|---|---|
| `key` | string | The timeline item's description and period |
| `description` | string | |
| `due_on`, `reminded_at` | date, datetime | |
| `amount` | number | Pence, where known |
| `done` | bool | Filed or paid |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | |

## `company_dates`

| Column | Type | Notes |
|---|---|---|
| `kind` | string | `confirmation_statement` / `cyber_essentials` / `insurance` / `bank_consent` |
| `issued_on`, `due_on` | date | For the confirmation statement, the review date and the date it is due |
| `reminded_at` | datetime | |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | |

## `periodic_checks`

One row per product and check.

| Column | Type | Notes |
|---|---|---|
| `product` | string | `mb-1-fda` / `mb-2-subs` / `mb-3-cs` / `mb-4-ecom` / `mb-5-mgmt` |
| `check` | string | `dependency_audit` / `vault_access` / `retention` (monthly); `secret_ages` / `access_review` (quarterly); `penetration_test` / `gdpr_scope` / `policy_review` (yearly). Unique with `product` |
| `due_on` | date | The next date |
| `last_done_on` | date | Empty until first done |
| `reminded_at` | datetime | Emptied when `due_on` changes |
| `created_at` | datetime | When the row was created |
| `updated_at` | datetime | When the row was last changed |

## Settings

| `config` key | Notes |
|---|---|
| `client_steps_told` | Which of the steps at 20 and 25 clients have been messaged |
| `freeagent_status` | The last successful read, the last failure message, and whether a bank feed gap has been messaged |

## Links

- **Governs:** [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (rules and column types of every table); [[[default:security-global/requirements/sec-requirements-data-table-creation]]](C:/dev/project-library-global/security-global/requirements/sec-requirements-data-table-creation.md) (who may read and write a new table).
- **Uses:** [[[default:anvil-docs/data-tables/data-security]]](C:/dev/project-library-global/anvil-docs/data-tables/data-security.md) (tables closed to client code).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-081/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-081/scope.md).
- **Topics:** database; business.
