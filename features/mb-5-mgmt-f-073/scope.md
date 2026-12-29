---
title: "mb-5-mgmt-f-073-scope"
updated: "2026-12-28"
doc-id: "mb-d20583ee"
type: feature
tags: ["hosting", "testing"]
aliases: ["mb-d20583ee"]
---
# mb-5-mgmt-f-073 — Scope

The feature's name and number are in [[[default:docs-platform/project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md).

## Purpose

Mgmt receives every instance's heartbeat and events, checks each client's instance, copies, domain and storage, raises an alert when something is wrong or a client may leave, shows the state of every client on one screen, and publishes a status endpoint that UptimeRobot checks every 5 minutes.

## Parts

- .1 Events and heartbeats received
- .2 Scheduled checks and server reports
- .3 Alerts and the Health screen
- .4 The status endpoint

## Rules

### f-073.1 Events and heartbeats

1. An instance is known only by the SHA-256 hash of its event push token; a wrong token and the token of an exited client are refused.
2. Every accepted event is answered 200, including one whose handler refuses it, so that one event never blocks the instance's outbox. An event sent twice is applied once.
3. Each feature registers the events it handles; an event with no handler is stored and nothing else. Stored events are kept 90 days.
4. A heartbeat updates the client's registry record (f-070) and its latest health figures; no history of heartbeats is kept.

### f-073.2 Checks

5. Every 5 minutes each application server sends Mgmt its report (each container's memory and data transfer, each client database's connections and connection limit, and the server's disk), which Mgmt passes to the features that act on it (f-074, f-075).
6. Every day Mgmt checks, for each active or suspended client, the night's copy, the domain and certificate, and the client's Cloudflare storage.
7. Every month one client's latest nightly copy is restored by a scratch instance on the client's own server, into a scratch database in Mybizz's database service, and compared with its manifest. The scratch instance holds no sending, payment or provider credential, writes nothing to the bucket, and is removed with its database when the drill ends. No client's data goes to another instance or application server.

### f-073.3 Alerts

8. Each thing wrong is one open alert per client and check: it messages once when it opens, and closes itself when the condition clears.
9. An alert that needs action is sent to the developer at once; a warning goes into the daily summary (f-080).
10. A client is at risk when no team member has signed in for 14 days, when a product with bookings has had none for 30 days, or when a support ticket has been unanswered for 3 days (f-078). The first two apply to an active client onboarded more than 30 days ago.
11. The client itself is emailed only about what only the client can put right: its domain's registration, its certificate and resolution, and its Cloudflare storage.
12. The Owner and Staff of Mgmt see health and alerts, and mark an alert handled.

### f-073.4 The status endpoint

13. The status endpoint answers fault when Mgmt cannot read its database, when its own checks have stopped running, when an immediate message has been unsent for 30 minutes (f-080), or when an active client's heartbeat is more than 30 minutes old and its heartbeat alert has not been marked handled. It names no client and gives no figure.

### By hand, and on the client page (f-073.2, f-073.3)

14. The Mgmt Owner can start a restore drill for one named running client by hand, with a fresh second factor. It is the same drill and record as the monthly one, and the monthly choice of client is unchanged.
15. A client's page shows its database connections beside their limit, and its container's memory, each with the latest figure and the highest of the last 24 hours, as the client's server read them.

## Limits

- Resizing, servers and the database service are f-074's; fair-use limits, data transfer, database size, email reputation and AI spend are f-075's; tickets are f-078's; the audit record and the messages to the developer are f-080's; company deadlines are f-081's.
- No customer's personal data reaches Mgmt (f-012 rule 7).

## Depends on

- f-008 the copies, `backup_status` and the drill restore; f-012 events and heartbeats; f-014 the demo apps' events; f-018 email; f-070 the registry; f-071 the client's resources; f-080 the audit record and messages.

## Links

- **Uses:** [[[default:shared-features/shared-f-008/scope]]](C:/dev/project-library-global/shared-features/shared-f-008/scope.md) (copies backup status and restore drill); [[[default:shared-features/shared-f-012/scope]]](C:/dev/project-library-global/shared-features/shared-f-012/scope.md) (events and heartbeats); [[[default:shared-features/shared-f-014/scope]]](C:/dev/project-library-global/shared-features/shared-f-014/scope.md) (demo app events); [[[default:shared-features/shared-f-018/scope]]](C:/dev/project-library-global/shared-features/shared-f-018/scope.md) (email); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md) (the registry); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md) (client resources); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/scope.md) (audit record and messages); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-075/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-075/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-078/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-078/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-081/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-081/scope.md).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/tests.md) (acceptance tests).
- **Topics:** hosting; testing.
