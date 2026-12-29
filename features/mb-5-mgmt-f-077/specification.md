---
title: "mb-5-mgmt-f-077-specification"
updated: "2026-12-28"
doc-id: "mb-22025c32"
type: feature
tags: ["messages"]
aliases: ["mb-22025c32"]
---
# mb-5-mgmt-f-077 — Specification

Rule numbers are those of `scope.md`. The instance's side is [[[default:specifications-global/spec-mastertemplate-notification-system]]](C:/dev/project-library-global/specifications-global/spec-mastertemplate-notification-system.md) section 6.

## 1. Behaviour

### 1.1 Composing and sending (f-077.1)

1. Messages → New: title and body in English, an optional link, an optional expiry, the target (one client; a group picked by product, country, plan or by hand; every client), the send time and whether to email the Owners.
2. `draft_translations(message_id)` fills French, German, Spanish and Italian through Mgmt's AI (f-079); each stays editable. `send_message` refuses `translation_missing` until all five are filled.
3. At the send time the target is resolved to the clients then `active` or `suspended`, never `exiting` or `exited`, and one `message_deliveries` row is written per client.
4. `deliver_messages` runs every 5 minutes and calls each pending client's management action `push_notification` (f-012) with the message id, the five texts, the audience, the link and the expiry. A success marks the delivery `delivered` and, where asked, emails the Owners.
5. A call not answered is retried every 15 minutes; 7 days after the send time the delivery is `failed` and listed in the daily summary (f-080). The email to the Owners is sent at the first attempt, whether or not the instance answers.
6. `notify_user(client, email, texts, link)`, server-only, sends a message with that one user as audience, by the same deliveries. `notify_owners(clients, texts)`, server-only, does the same with the Owners of those clients as audience and no email (f-080 incidents).

### 1.2 Platform settings (f-077.2)

1. `PLATFORM_SETTINGS`, in code, lists each key and its type: `whatsapp_available` (bool). Each is a `config` key marked "Mgmt only" in f-004.
2. `set_platform_setting(key, value)` stores the value and calls each instance's management action `set_platform_config` (f-004), for `active` and `suspended` clients, retried every 15 minutes until answered.
3. f-071 New client calls `apply_platform_settings(client)` in its `settings` step.
4. `resend_platform_settings` runs daily for every `active` and `suspended` client.

### 1.3 Screens

Owner only: **Messages** (drafts, scheduled, sent; per message the delivery of each client, with attempts and error, and Retry) and **Platform settings** (each key, its value, and how many instances hold it).

## 2. Server functions

| Function | Roles | Inputs | Errors |
|---|---|---|---|
| `list_messages`, `get_message` | Owner | Filters; id | `not_allowed` |
| `save_message`, `draft_translations` | Owner | Message; id | `not_allowed`, `invalid`, `ai_failed` |
| `send_message`, `cancel_message` | Owner, fresh second factor | Id | `not_allowed`, `translation_missing`, `already_sent` |
| `retry_delivery` | Owner | Delivery id | `not_allowed`, `not_found` |
| `list_platform_settings` | Owner | — | `not_allowed` |
| `set_platform_setting` | Owner, fresh second factor | Key, value | `not_allowed`, `invalid` |

Server-only: `notify_user` (f-078), `notify_owners` (f-080), `apply_platform_settings` (f-071), and the tasks `deliver_messages`, `resend_platform_settings` and `purge_platform_messages`, which daily deletes messages over 12 months old with their deliveries.

## 3. Data flow

| Table | Read | Written |
|---|---|---|
| `clients` (f-070), Vault bearer tokens (f-002-a) | Targeting, delivery | — |
| `platform_messages` | Screens, delivery | Compose, `notify_user`, `notify_owners` |
| `message_deliveries` | Screens, delivery | Send, delivery |
| `config`: `platform_settings` | Settings screen, push, new client | `set_platform_setting` |

## 4. Integrations

- Instances: management actions `push_notification` and `set_platform_config`.
- Mgmt's AI (f-079) for translation drafts; Mgmt's own email sending (f-018) for Owners' emails.

## 5. Security

- Sending and setting need the Owner and a fresh second factor, and are audited (f-080).
- Each call carries only that client's bearer token and no data of another client.
- Title, body and link are shown in the instance as plain text and a link to an `https` address or a page of the application.

## 6. Text and languages

Mgmt's screens are in English. Every message is delivered in English, French, German, Spanish or Italian.

## Links

- **Governs:** [[[default:specifications-global/spec-mastertemplate-notification-system]]](C:/dev/project-library-global/specifications-global/spec-mastertemplate-notification-system.md) (notification rules); [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles).
- **Uses:** [[[default:anvil-docs/server/scheduled-tasks]]](C:/dev/project-library-global/anvil-docs/server/scheduled-tasks.md) (send at a set time); [[[default:shared-features/shared-f-002/specification]]](C:/dev/project-library-global/shared-features/shared-f-002/specification.md) (Mgmt keys); [[[default:shared-features/shared-f-018/specification]]](C:/dev/project-library-global/shared-features/shared-f-018/specification.md) (email); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-078/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-078/specification.md) (ticket replies); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-079/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-079/scope.md); [[[default:shared-features/shared-f-012/scope]]](C:/dev/project-library-global/shared-features/shared-f-012/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/scope.md); [[[default:shared-features/shared-f-004/scope]]](C:/dev/project-library-global/shared-features/shared-f-004/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-077/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-077/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-077/mb-5-mgmt-f-077-schema]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-077/mb-5-mgmt-f-077-schema.md).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-077/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-077/tests.md).
- **Topics:** messages.
