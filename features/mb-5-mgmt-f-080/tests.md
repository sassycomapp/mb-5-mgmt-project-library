---
title: "mb-5-mgmt-f-080-tests"
updated: "2026-12-28"
doc-id: "mb-35e282e4"
type: test
tags: ["security", "testing"]
aliases: ["mb-35e282e4"]
---
# mb-5-mgmt-f-080 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-080-AT-01 | A client at a fair-use limit | Run the limit check | One audit row shows the client, trigger, action and time | 1 | LG |
| f-080-AT-02 | An audit row 2 years and a day old | Run `purge_audit_log` | It is gone; a newer row stays | 1 | LG |
| f-080-AT-03 | Email sending working | Raise an `action` alert | The Owner receives one email at once | 2, 3 | IN |
| f-080-AT-04 | Email sending broken | Raise an `action` alert, wait 30 minutes, restore | The status endpoint answers a fault, then the email goes and the fault clears | 3 | IN |
| f-080-AT-05 | A day with no action | 07:00 UK | A summary arrives saying so | 4 | LG |
| f-080-AT-06 | One summary section failing | Send the summary | The rest is sent and the section is named as failed | 4 | LG |
| f-080-AT-07 | No incident | Open one | The insurer message is sent | 5, 6 | LG |
| f-080-AT-08 | An open incident | Correct `detected_at` | The timeline shows the old and new value | 5 | SC |
| f-080-AT-09 | A breach of Mybizz's data, unreported | Advance 24 and 48 hours; then record the report and advance | Two reminders, then none | 7 | LG |
| f-080-AT-10 | An incident with an active and an exited client | Notify clients and send | Both clients' Owners receive the email, the active client also the notice; `clients_notified_at` is set and the timeline holds the text and both clients | 8 | IN |
| f-080-AT-11 | An incident with no insurer call recorded | Close it | `steps_missing` | 5 | LG |
| f-080-AT-12 | Signed in as Staff | Call each function of section 2 | All refused | 10 | SC |
| f-080-AT-13 | An incident just closed; another closed 6 years and a day ago | Run `check_incidents` | The new one's review is due 14 days after closing; the old one is deleted | 9 | LG |

## Links

- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/specification.md).
- **Topics:** security; testing.
