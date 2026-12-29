---
title: "mb-5-mgmt-f-081-specification"
updated: "2026-12-28"
doc-id: "mb-93a6499a"
type: feature
tags: ["business", "outside services"]
aliases: ["mb-93a6499a"]
---
# mb-5-mgmt-f-081 — Specification

Rule numbers are those of `scope.md`.

## 1. Behaviour

### 1.1 Connecting FreeAgent

1. **Connect** starts FreeAgent's OAuth approval with a one-use `state`; the Mgmt Owner approves it signed in as Mgmt's own FreeAgent user (the ADR).
2. `/_/api/freeagent/callback` checks `state`, exchanges the code and stores the tokens in the Vault. A refreshed token replaces the stored one.
3. `freeagent_get(path, params)` is the only code that calls the API, and sends `GET` only.

### 1.2 The daily reading

`check_company` runs at 06:00 UK time:

| Reads | Does |
|---|---|
| `company/tax_timeline` | Writes each item to `deadlines`; a new or moved date clears `reminded_at`. After a successful read, a row dated today or later that is no longer on the timeline is deleted |
| `corporation_tax_returns` | Adds the amount and the filing and payment status to the matching deadline; a filed or paid one is not reminded |
| `bank_accounts`, `bank_transactions` | Finds the newest transaction uploaded to the Wise account; none for 7 days sends one message, and another only after transactions have arrived and stopped again |
| `bank_feeds` | Reads `sca_expires_at` of the Wise feed; where FreeAgent gives none, the date the Mgmt Owner entered is used |

It then sends the reminders due under rules 2 to 5, 9 and 10 through f-080 `message_developer`, each once per date: `reminded_at` or `client_steps_told` records it. Each reminder names the deadline, its date, the amount where known and where it is dealt with (FreeAgent, Companies House, the certification body or the insurer). The client steps of rule 5 count f-070 `paying_clients()` that are `active` or `suspended`.

Every run also deletes `deadlines` rows more than 2 years past their date. Any change of a `company_dates` `due_on`, read from FreeAgent, entered or moved on by **Filed**, clears its `reminded_at`.

A failed read leaves the stored deadlines, and their reminders still go (rule 7).

### 1.3 Entered dates

1. The confirmation statement is due 14 days after its review date. **Filed** moves the review date on one year.
2. A new certificate or policy replaces the old dates.

#### Periodic checks (rules 9 and 10)

1. Step 45 of a release writes the product's checks with their dates into the security calendar of its project library. The Mgmt Owner enters them on the Company screen: `set_check_dates(product, dates)` takes a date for each of the eight checks of `periodic_checks`, and refuses `invalid` for an unknown product or check, a missing check or a date in the past, writing nothing.
2. A date entered again replaces the one held, and `reminded_at` is emptied. The change is audited with the old and new date, so a later release never moves a check unseen.
3. `check_company` sends one reminder for each check when its lead time is reached, or at once when a date is entered closer than that. It names the product, the check, the date and the calendar that describes it.
4. `mark_check_done(product, check, done_on)` sets `last_done_on`, and `due_on` one month, three months or one year after `done_on`, on the last day of a month too short for the day. It refuses `invalid` for a date in the future.
5. The restore drill is not in the list: f-073 runs it monthly and raises an alert when it fails.

### 1.4 The summary

`register_summary_section("company", company_section)` (f-080) returns the month to date from `accounting/profit_and_loss/summary`, the deadlines and periodic checks due within 30 days, every check past its date, and the dates not entered. A product's checks count as not entered once it has a completed release (f-072); Mgmt's own always do.

### 1.5 The screen

Owner only: **Company**, the FreeAgent connection and its last successful read, each deadline with its date, amount and reminder, the entered dates, the periodic checks by product with the last and next date and a **Done** button, and the month's figures.

## 2. Server functions

| Function | Roles | Inputs | Errors |
|---|---|---|---|
| `get_company` | Owner | — | `not_allowed` |
| `set_company_date`, `mark_statement_filed` | Owner | Kind, dates | `not_allowed`, `invalid` |
| `set_check_dates` | Owner | Product, a date for each check | `not_allowed`, `invalid` |
| `mark_check_done` | Owner | Product, check, date done | `not_allowed`, `not_found`, `invalid` |
| `connect_freeagent` | Owner, fresh second factor | — | `not_allowed` |

Server-only: `freeagent_get`, the callback, `company_section` and the task `check_company`.

## 3. Data flow

| Table | Read | Written |
|---|---|---|
| `deadlines` | The screen, the summary | `check_company` |
| `company_dates` | The screen, `check_company` | The Mgmt Owner, `check_company` |
| `periodic_checks` | The screen, the summary, `check_company` | The Mgmt Owner, `check_company` (`reminded_at`) |
| `releases` (f-072) | The summary | — |
| `clients` (f-070) | The client steps | — |
| `config`: `client_steps_told`, `freeagent_status` | `check_company`, the screen | `check_company` |
| Vault (f-002): the FreeAgent app secret and tokens | Every read | The callback, token refresh |

## 4. Integrations

| Service | Use | On failure |
|---|---|---|
| FreeAgent API (120 requests a minute) | 1.2, 1.4 | A message; stored deadlines still remind; the summary says the figures could not be read |

## 5. Security

- FreeAgent's API has no read-only permission, so reading only is held by code: `freeagent_get` is the one caller and sends `GET` (RL-21).
- Tokens and the app secret are in the Vault and are never shown or logged.
- The callback accepts only a current `state` made by a signed-in Owner.
- **Audited (f-080):** every date entered and every check marked done, with who did it.
- **Roles:** section 2, checked on the server.

## 6. Text and languages

Mgmt's screens and messages are in English.

## Links

- **Governs:** [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles).
- **Uses:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-081/decisions/adr-freeagent-integration]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-081/decisions/adr-freeagent-integration.md) (the integration decision); [[[default:anvil-docs/external-resources/http-apis/making-http-requests/quickstart]]](C:/dev/project-library-global/anvil-docs/external-resources/http-apis/making-http-requests/quickstart.md) (FreeAgent calls); [[[default:anvil-docs/server/scheduled-tasks]]](C:/dev/project-library-global/anvil-docs/server/scheduled-tasks.md) (reminders); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-072/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-072/scope.md); [[[default:shared-features/shared-f-002/scope]]](C:/dev/project-library-global/shared-features/shared-f-002/scope.md).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-081/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-081/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-081/mb-5-mgmt-f-081-schema]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-081/mb-5-mgmt-f-081-schema.md).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-081/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-081/tests.md).
- **Topics:** business; outside services.
