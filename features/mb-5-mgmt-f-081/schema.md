---
title: "mb-5-mgmt-f-081-schema"
updated: "2026-12-23"
doc-id: "mb-7e106844"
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

## Settings

| `config` key | Notes |
|---|---|
| `client_steps_told` | Which of the steps at 20 and 25 clients have been messaged |
| `freeagent_status` | The last successful read, the last failure message, and whether a bank feed gap has been messaged |
