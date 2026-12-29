---
title: "mb-5-mgmt-f-073-tests"
updated: "2026-12-28"
doc-id: "mb-465fc962"
type: test
tags: ["hosting", "testing"]
aliases: ["mb-465fc962"]
---
# mb-5-mgmt-f-073 — Tests

Groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-073-AT-01 | A client's instance | It sends a heartbeat; then a call with a wrong token | The registry and `client_health` hold the figures; the wrong call returns 401 and stores nothing | 1, 4 | SC |
| f-073-AT-02 | `currency_fixed` already set | The event arrives again with a new time, then the same event twice | Each is answered 200; the registry is unchanged, the refusal is on the row, and the repeat adds no row | 2, 3 | IN |
| f-073-AT-03 | An active client | No heartbeat for 31 minutes, then one arrives | The status endpoint returns 503 and one action message is sent; then 200 and the alert is closed | 8, 9, 13 | IN |
| f-073-AT-04 | A suspended and an exiting client, both silent | Call the status endpoint | 200 | 13 | LG |
| f-073-AT-05 | Every client healthy | Call the status endpoint without a token | 200 with `{"ok": true}` and nothing else | 13 | SC |
| f-073-AT-06 | An instance whose night's copy is missing, and one whose copy has 40% of the last rows | The daily check | An action alert for each | 6 | IN |
| f-073-AT-07 | A client with a nightly copy | Run the restore drill | The counts match; the scratch container and database are gone; no email, event or bucket write came from the drill | 7 | IN |
| f-073-AT-08 | A domain expiring in 20 days and a bucket of 9 GB | The daily checks, twice | One warning each and one email each to the Owners, in the client's language | 8, 11 | LG |
| f-073-AT-09 | An active client onboarded 40 days ago with no team sign-in for 15 days | The daily check, then the Owner signs in | An at-risk warning in the daily summary, then closed | 10 | LG |
| f-073-AT-10 | The same task fails three times in a day | The three events arrive | One warning, then one action message | 9 | LG |
| f-073-AT-11 | An open heartbeat alert | Staff marks it handled and the silence continues; later the client recovers and falls silent again | No further message and the status endpoint returns 200; after the new silence, a new message and 503 | 8, 12, 13 | LG |
| f-073-AT-12 | A server report with a container at 85% memory | The report arrives | f-074's handler receives it | 5 | IN |
| f-073-AT-13 | Two active clients with nightly copies, the second drilled longest ago, and one with no copy | The Owner starts a drill for the first; Staff, and the Owner without a fresh second factor, try; then start one for the client with no copy; then the monthly drill runs | The first's `drill_at`, result and alert are written as by the monthly drill and the audit record holds the start; the two tries are refused; `no_copy`; the monthly drill takes the second | 14 | IN |
| f-073-AT-14 | A client with 2 open database connections and a limit of 3, after a report of 3 | A server report arrives; then one a day later | The page shows 2, highest 3, limit 3, and memory the same way; after 24 hours the highest is the newer figure | 15 | IN |

## Links

- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/specification.md).
- **Topics:** hosting; testing.
