---
title: "mb-5-mgmt-f-080-specification"
updated: "2026-12-28"
doc-id: "mb-19112c1d"
type: feature
tags: ["security", "messages"]
aliases: ["mb-19112c1d"]
---
# mb-5-mgmt-f-080 — Specification

Rule numbers are those of `scope.md`.

## 1. Behaviour

### 1.1 The audit record

1. `record_action(action_type, client, trigger, details)` calls f-001 `write_audit` with actor `system`, the client's reference as the object, and the trigger in the description. Every Mgmt task that acts, warns or reaches a limit calls it, in the same transaction as its change.
2. A person's actions are audited by f-001 as in every application.
3. `purge_audit_log` deletes rows over 2 years old, daily.

### 1.2 Immediate messages

1. `message_developer(subject, text, link)` writes a `developer_messages` row and launches its sending. f-073 `raise_alert` calls it for every `action` alert, and each feature calls it where its specification says the developer is messaged.
2. `send_developer_messages` runs every 5 minutes and sends each unsent row again.
3. The status endpoint (f-073) answers a fault while an immediate message has been unsent for 30 minutes.

### 1.3 The daily summary

`send_daily_summary` runs at 07:00 UK time and sends, for the time since the last summary:

1. the automatic actions, counted by kind, with the clients of each;
2. the open `warning` alerts and the alerts closed since;
3. messages that could not be sent;
4. incidents still open, and reviews due;
5. each section registered with `register_summary_section(name, fn)`: tickets waiting more than 24 hours (f-078), undelivered platform messages (f-077), a day with no successful copy of Mgmt's records (f-070), and the month's income and costs (f-081).

A section whose function fails says so and does not stop the summary.

### 1.4 Incidents

1. The Mgmt Owner opens an incident by hand, from an alert or from a report: title, what was seen, when it was detected, whether personal data is involved and whether Mybizz controls it, and the affected clients. It takes a reference `INC-` and three digits.
2. Opening sends the message of rule 6.
3. Each step's time is set or corrected on the incident; `insurer_called_at`, `ico_reported_at` and the others are set when the step is done, not when it is entered. Every set, change and note adds an `incident_entries` row with the old and new value.
4. **Notify clients:** the Mgmt Owner writes the title and body, with drafts of the other four languages (f-079 `translate_message`), and sends. Every listed client's Owners are emailed in the client's language, from the registry's Owners' emails, whatever the client's state; each `active` or `suspended` client also gets an f-077 message through `notify_owners`, without a second email. Sending sets `clients_notified_at` and adds an `incident_entries` row holding the text and the clients it went to, which outlasts f-077's 12 months.
5. `check_incidents` runs every hour: the reminders of rule 7; a reminder 24 hours after detection when clients are listed and not yet notified; and it deletes incidents closed more than 6 years.
6. An incident closes when contained, the insurer call is recorded, and each notification is recorded or marked not needed with its reason. The review is then due in 14 days.

### 1.5 Screens

Owner only: **Incidents** (open first, each with its timeline, its notes and the time left to report); **Messages to me** (immediate messages and summaries, with send state); the audit record is f-001's view, filtered by client, action and date.

## 2. Server functions

| Function | Roles | Inputs | Errors |
|---|---|---|---|
| `list_incidents`, `get_incident` | Owner | Filters; reference | `not_allowed`, `not_found` |
| `open_incident`, `update_incident`, `add_incident_note` | Owner | Fields; reference | `not_allowed`, `not_found`, `invalid` |
| `close_incident` | Owner, fresh second factor | Reference | `not_allowed`, `not_found`, `steps_missing` |
| `notify_incident_clients` | Owner | Reference, the texts | `not_allowed`, `not_found`, `no_clients`, `translation_missing` |
| `list_developer_messages` | Owner | Filters | `not_allowed` |

Server-only: `record_action`, `message_developer`, `register_summary_section`, and the tasks `send_developer_messages`, `send_daily_summary`, `check_incidents` and `purge_audit_log`, the last also deleting messages over 90 days old.

## 3. Data flow

| Table | Read | Written |
|---|---|---|
| `activity_log` (f-001) | The audit view, the summary | `write_audit`, `purge_audit_log` |
| `developer_messages` | The screen, the status endpoint | `message_developer`, the sending tasks, the purge |
| `incidents`, `incident_entries` | The screens, the summary, `check_incidents` | The incident functions, `check_incidents` |
| `health_alerts` (f-073), `clients` (f-070) | The summary, the incident screen | — |

## 4. Integrations

- Mgmt's own email sending (f-018); f-077 platform messages; UptimeRobot through f-073's status endpoint.

## 5. Security

- **Roles:** Owner only for incidents and messages, checked on the server.
- **History:** `incident_entries` and `activity_log` have no update or delete function; only the retention tasks delete.
- **Content:** a message or audit row carries no password, key or card data, and names a client by reference and business name.
- **Email:** text is sent as plain text; a link opens a Mgmt screen that needs a sign-in.

## 6. Text and languages

Mgmt's screens and messages are in English. A notice to clients follows f-077.

## Links

- **Governs:** [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles).
- **Uses:** [[[default:anvil-docs/server/scheduled-tasks]]](C:/dev/project-library-global/anvil-docs/server/scheduled-tasks.md) (daily summary); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-078/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-078/specification.md) (tickets); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-079/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-079/specification.md) (AI spend alerts); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-081/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-081/specification.md) (deadline reminders); [[[default:shared-features/shared-f-001/scope]]](C:/dev/project-library-global/shared-features/shared-f-001/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-077/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-077/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md); [[[default:shared-features/shared-f-018/scope]]](C:/dev/project-library-global/shared-features/shared-f-018/scope.md).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/mb-5-mgmt-f-080-schema]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/mb-5-mgmt-f-080-schema.md).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/tests.md).
- **Topics:** security; messages.
