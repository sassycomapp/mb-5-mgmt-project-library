---
title: "mb-5-mgmt-f-073-specification"
updated: "2026-12-28"
doc-id: "mb-f4d51f4b"
type: feature
tags: ["hosting", "testing"]
aliases: ["mb-f4d51f4b"]
---
# mb-5-mgmt-f-073 — Specification

Rule numbers are those of `scope.md`. The instance's side of both channels is [[[default:shared-features/shared-f-012/specification]]](C:/dev/project-library-global/shared-features/shared-f-012/specification.md).

## 1. Behaviour

### 1.1 The receiver (f-073.1)

1. `POST /_/api/events/receive` takes `Authorization: Bearer` with the event push token and the JSON body `{"kind", "data", "occurred_at"}`. It finds the client whose `event_token_hash` is the token's SHA-256 and whose `state` is not `exited`, or a demo app in `demo_token_hashes`. Anything else returns 401 and counts against `ip:{address}` (f-009).
2. `heartbeat`: `record_heartbeat(client, figures)` (f-070) writes `release`, `last_heartbeat_at`, `last_active` and `database_size`; every other field replaces the client's `client_health` row, and `usage`, when present, replaces its `usage`.
3. Any other kind: an event with the same client, `kind` and `occurred_at` already stored is answered 200 and nothing else. Otherwise it is stored in `client_events`, the handler registered for the kind runs, and a refusal or failure is written to the row's `error`. The answer is 200.
4. A demo app's heartbeats and events are stored under its name; only rule 1.3 applies to it, and it is never counted by the status endpoint.

### 1.2 Scheduled checks (f-073.2)

`run_health_checks` runs every minute; each check runs when its own time is due.

| Check | When | How | Alert |
|---|---|---|---|
| Heartbeat | Every minute | An `active` client whose last heartbeat is more than 30 minutes old, and that has been `active` for more than 30 minutes | Action |
| Server report | On arrival, every 5 minutes | Each runner's report (f-074); handlers registered with `register_server_report_handler` receive it | Action when a server has sent none for 15 minutes, or its disk is over 80% |
| Release | With each heartbeat | The release tag differs from the product's current release (f-072) for more than 24 hours | Warning |
| Nightly copy | Daily | `backup_status` (f-008) on each running instance: the latest copy is dated no earlier than the business's yesterday, lists every table, and holds at least half the rows of the last check | Action |
| Domain and certificate | Daily | The client's domain resolves and answers over HTTPS with a valid certificate; the registration expiry is read through RDAP and shown as unknown where the registry offers none. A Mybizz-FDA address has no registration check | Action for not resolving or an invalid certificate; warning for an expiry within 30 days, with an email to the client's Owners |
| Cloudflare storage | Daily | The bucket's size through the Cloudflare API, with Mybizz's membership of the client's account (f-071) | Warning over 8 GB, with an email to the client's Owners |
| Restore drill | Monthly | 1.3 | Action when it fails |
| At risk | Daily | Scope rule 10, from `last_active` and `usage.last_booking_date` | Warning |

### 1.3 The restore drill (f-073.2)

1. `run_restore_drill` takes the running client drilled longest ago, never-drilled first.
2. Through the runner's `run restore drill`, on the client's own server: it creates a scratch database in Mybizz's database service, starts a container from the client's image with only the database, bucket and management settings and the `restore_drill` platform setting (f-008), calls `restore_drill` on it from inside the server, returns the result to Mgmt, and removes the container and database whatever the outcome.
3. The result, each table's manifest count and loaded count, is stored on the client's `client_health` row; any difference or error fails the drill.
4. **By hand.** The client page's **Run restore drill** calls `start_restore_drill(reference)` (Mgmt Owner, fresh second factor), which starts `run_restore_drill` for that client as a background task and writes the audit record (f-080). It runs steps 2 and 3 and raises or clears the same alert. It refuses `not_found`; `not_active` for a client that is not `active` or `suspended`; `no_copy` while the client has no nightly copy; and `drill_under_way` while a drill of any client runs. The monthly choice of step 1 is unchanged: it still takes the client whose `drill_at` is oldest.

### 1.4 Events that raise alerts (f-073.3)

| Event | Alert |
|---|---|
| `task_failed` | Warning; action at the third for the same task within 24 hours |
| `error_threshold` | Action |
| `vault_opened` and the other Vault events | None; stored for the client page |
| A heartbeat with `events_dropped` above 0 | Warning |
| `usage.card_payments` (f-032) with at least 10 attempts and more than 10% failed | Warning |

### 1.5 Alerts (f-073.3)

1. `raise_alert(client, check, severity, details)` opens a `health_alerts` row, or updates the details of the open one. Only the opening is recorded and messaged (f-080): `action` at once, `warning` in the daily summary. A warning that becomes an action is messaged again.
2. `resolve_alert(client, check)` closes it; each check calls it when its condition is clear, and an event alert closes after 24 hours without a further event.
3. `handle_alert(alert, note)` marks an open alert handled. It stays quiet until it has closed and the condition returns.
4. An alert about a whole server or a demo app carries no client.
5. A suspended client raises no heartbeat or at-risk alert. An exiting or exited client raises none, and its open alerts are closed.

### 1.6 Screens (f-073.3)

1. Health (Owner and Staff): open alerts, action first then oldest, each with its client, check, details and time, and Mark handled; below, every client with state, heartbeat age, release, errors in 15 minutes, open alerts and last team sign-in, filtered by product and by alert; and each server with memory and disk in use.
2. The client page (f-070) gains a health group: the latest health figures, the last check of each kind, the last restore drill with the Owner's button **Run restore drill** (1.3 step 4), and the last 50 events. It shows **Database connections** as the latest figure and the highest of the last 24 hours beside the limit, and **Memory** as the latest and the highest of the last 24 hours, each with the time of the report. f-073's handler of the server report writes them to `client_health`: a figure replaces the highest when it is higher or the highest is over 24 hours old.
3. The Demo tokens panel (Owner, fresh second factor): `set_demo_token(app)` makes a token, stores its hash and shows it once, to be put in the demo app's settings.

### 1.7 The status endpoint (f-073.4)

`GET /_/api/status` returns 200 `{"ok": true}`, or 503 `{"ok": false}` when the database cannot be read, when `health_checks_last_run` is more than 10 minutes old, when an immediate message has been unsent for 30 minutes (f-080), or when the heartbeat condition of 1.2 holds for any client whose open heartbeat alert is not marked handled; a handled client counts again once that alert has closed and a new one opens. It needs no token, is rate limited per address (f-009) and changes nothing.

## 2. Server functions

| Function | Roles | Does |
|---|---|---|
| `list_health`, `list_alerts`, `get_client_health` | Owner, Staff | 1.6 |
| `handle_alert` | Owner, Staff | 1.5 step 3 |
| `set_demo_token` | Owner, fresh second factor | 1.6 step 3 |
| `start_restore_drill` | Owner, fresh second factor | 1.3 step 4. Errors: `not_allowed`, `not_found`, `not_active`, `no_copy`, `drill_under_way` |

Server-only: `register_event_handler(kind, fn)` (f-070 and every Mgmt feature that takes an event), `register_server_report_handler(fn)` (f-074, f-075), `raise_alert` and `resolve_alert` (every Mgmt feature), the receiver, the status endpoint and the tasks `run_health_checks` and `purge_health_records`.

`purge_health_records` runs daily: it deletes `client_events` over 90 days old and closed `health_alerts` over 12 months old.

## 3. Data flow

| Table | Read | Written |
|---|---|---|
| `clients` (f-070) | The receiver, every check | `record_heartbeat` |
| `client_health` | The screens, the checks | The receiver, the checks |
| `client_events` | The client page, 1.4 | The receiver |
| `health_alerts` | The screens | `raise_alert`, `resolve_alert`, `handle_alert` |
| `server_health` | Health screen | The server report |

## 4. Integrations

- Each instance: the event push and heartbeat (f-012); `backup_status` through the management endpoint (f-008).
- Each server's provisioning runner: its server report and `run restore drill` (f-074).
- Cloudflare API, in the client's account; public DNS, HTTPS and RDAP.
- UptimeRobot: calls the status endpoint every 5 minutes and emails the developer.

## 5. Security

- **Receiver:** the token's hash is compared, never the token stored; refusals are counted per address; bodies over 64 KB are refused.
- **Status endpoint:** public and read-only, with no name, count or reason.
- **Restore drill:** the client's data stays on its own server and in Mybizz's database service; the scratch instance has no route from the web, so only the runner calls it, inside the server; it holds no credential that can send or charge; it holds the bucket credential to read the copy, and `r2_service` refuses every write and delete while `restore_drill` is on.
- **Roles:** section 2, checked on the server.

## 6. Text and languages

Mgmt's screens are in English. Emails to a client's Owners are in the client's `language`, in English, French, German, Spanish and Italian.

## Links

- **Governs:** [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles).
- **Uses:** [[[default:anvil-docs/external-resources/http-apis/creating-http-endpoints/quickstart]]](C:/dev/project-library-global/anvil-docs/external-resources/http-apis/creating-http-endpoints/quickstart.md) (receiving heartbeats); [[[default:anvil-docs/server/scheduled-tasks]]](C:/dev/project-library-global/anvil-docs/server/scheduled-tasks.md) (checks); [[[default:shared-features/shared-f-009/specification]]](C:/dev/project-library-global/shared-features/shared-f-009/specification.md) (personal data); [[[default:shared-features/shared-f-032/specification]]](C:/dev/project-library-global/shared-features/shared-f-032/specification.md) (payment status); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-072/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-072/specification.md) (releases); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/specification.md) (runner reports); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-075/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-075/specification.md) (limit alerts); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md); [[[default:shared-features/shared-f-008/scope]]](C:/dev/project-library-global/shared-features/shared-f-008/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/scope.md).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/mb-5-mgmt-f-073-schema]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/mb-5-mgmt-f-073-schema.md).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/tests.md).
- **Topics:** hosting; testing.
