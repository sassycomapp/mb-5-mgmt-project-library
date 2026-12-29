---
title: "mb-5-mgmt-f-078-tests"
updated: "2026-12-28"
doc-id: "mb-f68ffb91"
type: test
tags: ["messages", "testing"]
aliases: ["mb-f68ffb91"]
---
# mb-5-mgmt-f-078 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-078-AT-01 | An active client | Send `help_message` with a screenshot | A `T-` reference returns; the ticket shows the client, page, user and screenshot | 1, 3 | IN |
| f-078-AT-02 | An accepted message | Send it again with the same `request_id` | The same reference returns; one ticket exists | 3 | IN |
| f-078-AT-03 | Clients A and B with tickets | A asks for a ticket of B | `not_found` | 2 | SC |
| f-078-AT-04 | Tickets of two users | Ask as one user with `owner` false, then true | Own tickets only, then both | 2 | SC |
| f-078-AT-05 | A demo app with two prospects' tickets | Ask as one prospect with `owner` true | Only that prospect's tickets | 2 | SC |
| f-078-AT-06 | An open ticket | Reply in Mgmt | Status `answered`; the user gets an email and a notification in their language | 1, 4 | IN |
| f-078-AT-07 | A closed ticket | The user replies | The ticket is `open` again | 4 | LG |
| f-078-AT-08 | A ticket answered 14 days ago | Run the checks | It is `closed` | 4 | LG |
| f-078-AT-09 | A business-stopping problem arriving at 16:00 on a Saturday | Advance to 11:59 and then 12:00 on Sunday | `ticket_stopping` opens on arrival; `ticket_unacknowledged` opens at 12:00, not before | 5, 6, 7 | LG |
| f-078-AT-10 | The same problem | Acknowledge it | The user is told in their language; both alerts close; the ticket stays `open` | 6, 8 | LG |
| f-078-AT-11 | A ticket waiting for an answer | Advance 24 hours, then 3 days | A warning, then an action alert | 7 | LG |
| f-078-AT-12 | Signed in as Staff | Reply, close, reopen and tag a ticket | Each succeeds; a signed-out call is refused | 8, 9 | SC |
| f-078-AT-13 | A ticket closed 24 months ago, a client just exited, a demo ticket quiet 30 days | Run `purge_tickets` | All three are gone, with their messages | 10 | LG |
| f-078-AT-14 | A client instance | Send a 6 MB image, an SVG, then 101 messages in a day | `file_too_large`, `file_type`, then `daily_limit` | 2 | SC |
| f-078-AT-15 | A business-stopping problem, unacknowledged and waiting | Close it, then run the checks | Its alerts close and none opens | 4, 7 | LG |
| f-078-AT-16 | A demo app | Send a problem with `stops_business` true | No business-stopping alert opens | 6 | SC |

## Links

- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-078/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-078/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-078/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-078/specification.md).
- **Topics:** messages; testing.
