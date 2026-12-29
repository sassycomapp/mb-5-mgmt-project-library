---
title: "mb-5-mgmt-f-078-specification"
updated: "2026-12-28"
doc-id: "mb-7c7d1041"
type: feature
tags: ["messages"]
aliases: ["mb-7c7d1041"]
---
# mb-5-mgmt-f-078 — Specification

Rule numbers are those of `scope.md`. The instance's side is [[[default:shared-features/shared-f-007/specification]]](C:/dev/project-library-global/shared-features/shared-f-007/specification.md).

## 1. Behaviour

### 1.1 Instance requests

Each is registered with `register_instance_action` (f-071), for client instances and demo apps. `owner` is true where the user is the client's Owner; Mgmt ignores it for a demo app.

| Action | Data | Result | Refusals |
|---|---|---|---|
| `help_message` | `request_id`, `type`, `subject`, `message`, `screenshot`, `stops_business`, and the details of f-007 rule 2 | The reference | `invalid`, `file_type`, `file_too_large`, `daily_limit` |
| `list_tickets` | `email`, `owner`, `cursor` | 20 tickets, newest first: reference, type, subject, status, date of last reply | — |
| `get_ticket` | `reference`, `email`, `owner` | The ticket and its messages, each with its sender, time, text and whether it carries a screenshot | `not_found` |
| `ticket_reply` | `request_id`, `reference`, `message`, `screenshot`, `owner`, the sender's name, email and role | — | `not_found`, `invalid`, `file_type`, `file_too_large`, `daily_limit` |

1. A screenshot travels as its content type and base64 data.
2. A `request_id` already stored is answered as the first time, and nothing is stored again.
3. A ticket of another instance, or of another user where `owner` is false, is `not_found`.
4. `stops_business` is kept only for a `problem` from a client instance; a demo app's is ignored.

### 1.2 A new ticket or reply

1. The ticket takes the next number from `config` `ticket_number` and is stored with its first message. `waiting_since` is set when a user's message arrives and no earlier one is unanswered.
2. A new business-stopping problem calls `raise_alert(client, "ticket_stopping", "action")` (f-073).
3. A reply from the user sets the status to `open` and clears `closed_at`.

### 1.3 Answering

1. `reply_ticket` stores Mybizz's message, sets the status to `answered`, sets `first_answered_at` and `acknowledged_at` where empty and clears `waiting_since`.
2. It emails the user, in the user's language, fixed wording with the reply's text, and for a client instance calls f-077 `notify_user` with a title and body naming the reference and a link to the ticket in the Help view.
3. `acknowledge_ticket` sends, by the same two ways, a fixed message in the user's language that Mybizz has the problem and is working on it, and sets `acknowledged_at`. The ticket stays `open` and `waiting_since` stays.
4. Mybizz writes a reply as text, in English or in the user's language.
5. `close_ticket`, and the close after 14 days, set `closed_at` and clear `waiting_since`. `reopen_ticket` sets the status to `open` and clears `closed_at`.

### 1.4 The targets

`run_ticket_checks` runs every 15 minutes. It raises each alert below for the client, or without a client for demo tickets, with the references as details, and calls `resolve_alert` when no ticket meets the condition.

| Check | Condition | Severity |
|---|---|---|
| `ticket_stopping` | A business-stopping problem, not closed and not yet acknowledged | Action |
| `ticket_unacknowledged` | The same, after 4 business hours | Action |
| `ticket_unanswered` | `waiting_since` more than 24 hours ago | Warning |
| `ticket_unanswered` | `waiting_since` more than 3 days ago | Action |

Business hours are counted in `Europe/London` (rule 5): a problem arriving at 16:00 is due at 12:00 the next day, and one arriving at 20:00 at 13:00 the next day.

The task also closes each ticket `answered` for 14 days.

### 1.5 Screens

Owner and Staff: **Tickets**, business-stopping and longest waiting first, filtered by client, type, status, tag and demo, each with its age against its target; a ticket, with the client (linked to its f-070 page), the details, the thread, reply, acknowledge, close, reopen and tags; **Feedback**, the feedback tickets by tag.

## 2. Server functions

| Function | Roles | Inputs | Errors |
|---|---|---|---|
| `list_all_tickets`, `get_support_ticket` | Owner, Staff | Filters; reference | `not_allowed`, `not_found` |
| `reply_ticket`, `acknowledge_ticket` | Owner, Staff | Reference, text | `not_allowed`, `not_found`, `invalid` |
| `close_ticket`, `reopen_ticket`, `set_ticket_tags` | Owner, Staff | Reference; tags | `not_allowed`, `not_found` |

Server-only: the four actions of 1.1 and the tasks `run_ticket_checks` and `purge_tickets`, which daily deletes by rule 10; the 24 months apply only to a ticket whose status is `closed`.

## 3. Data flow

| Table | Read | Written |
|---|---|---|
| `tickets`, `ticket_messages` | The screens, the actions, the checks | The actions, the screens, the checks, `purge_tickets` |
| `clients` (f-070) | The actions, the screens, `purge_tickets` | — |
| `config`: `ticket_number` | `help_message` | `help_message` |

## 4. Integrations

- Instances and demo apps: instance requests (f-012 specification 1.3).
- Mgmt's own email sending (f-018); f-077 `notify_user`; f-073 `raise_alert` and `resolve_alert`.

## 5. Security

- **Which instance:** only the token decides; no client named in the data is believed.
- **Which user:** the instance's server names the user and whether the user is the Owner; Mgmt applies rule 2.
- **Uploads:** PNG or JPEG at most 5 MB, checked from the file's content; a body over 8 MB is refused.
- **Misuse:** at most 100 messages a day from a client instance and 200 from a demo app (f-009 `check_rate`), above the instance's limit per user.
- **Text:** shown as plain text on every screen and in every email.
- **Roles:** section 2, checked on the server.

## 6. Text and languages

Mgmt's screens are in English. The fixed wording of emails and notifications exists in English, French, German, Spanish and Italian, in the user's language.

## Links

- **Governs:** [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles).
- **Uses:** [[[default:anvil-docs/external-resources/http-apis/creating-http-endpoints/quickstart]]](C:/dev/project-library-global/anvil-docs/external-resources/http-apis/creating-http-endpoints/quickstart.md) (instance requests); [[[default:shared-features/shared-f-009/specification]]](C:/dev/project-library-global/shared-features/shared-f-009/specification.md) (personal data); [[[default:shared-features/shared-f-018/specification]]](C:/dev/project-library-global/shared-features/shared-f-018/specification.md) (email); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-077/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-077/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md); [[[default:shared-features/shared-f-012/scope]]](C:/dev/project-library-global/shared-features/shared-f-012/scope.md).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-078/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-078/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-078/mb-5-mgmt-f-078-schema]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-078/mb-5-mgmt-f-078-schema.md).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-078/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-078/tests.md).
- **Topics:** messages.
