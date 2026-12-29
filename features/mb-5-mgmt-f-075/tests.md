---
title: "mb-5-mgmt-f-075-tests"
updated: "2026-12-28"
doc-id: "mb-876f7442"
type: test
tags: ["hosting", "testing"]
aliases: ["mb-876f7442"]
---
# mb-5-mgmt-f-075 — Tests

Groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md). Amazon SES and the instances are simulated.

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-075-AT-01 | A client with a 1.1 GiB database | Two checks run | The Owners are emailed once; one audit record; a warning alert | 3, 4 | LG |
| f-075-AT-02 | A client with a 2.1 GiB database | The check runs | Imports are switched off in the instance; the developer is messaged at once | 4, 6 | IN |
| f-075-AT-03 | AT-02's client | The Owner sets a 4 GiB allowance | Imports are switched on; no alert stays open | 6 | LG |
| f-075-AT-04 | 25,000 marketing emails this month | The check runs, then runs on the 1st | `email_pause` is `marketing`, then `none` | 5, 7 | LG |
| f-075-AT-05 | 50,000 emails and 25,000 marketing | The check runs | `email_pause` is `all` | 7 | LG |
| f-075-AT-06 | A tenant with a finding, then paused | Two checks run | A warning, then a limit, each emailed once | 3, 8 | IN |
| f-075-AT-07 | A paused tenant | `resume_sending`, then again with Amazon's status `DISABLED` | The first reinstates; the second returns `aws_review` | 8 | IN |
| f-075-AT-08 | A container's reports, then a move to another server | The reports arrive | The month's figure is the sum of both, counted once | 1, 5 | IN |
| f-075-AT-09 | 510 GB this month | The check runs | The Owners and developer are told; the client is not suspended | 10 | LG |
| f-075-AT-10 | A notice given 13 days ago, then 14 | `suspend_for_fair_use` | `notice_running`, then the client is suspended with `fair_use`, public closed | 11 | LG |
| f-075-AT-11 | Staff signed in | Each Owner action is called | Every call returns `not_allowed` | 12 | SC |
| f-075-AT-12 | An instance not answering | The check runs for a day | The call is retried and the developer messaged once | 6, 7 | IN |
| f-075-AT-13 | A client in each of the five languages | A warning is raised | The email is in the client's language | 3 | LG |
| f-075-AT-14 | AI spend of £5.70, then £16.90 | Two checks run | A warning, then a limit; `limit_for` returns 1,680 to the gateway | 9 | IN |
| f-075-AT-15 | A notice given 61 days ago, the client over the limit again | `suspend_for_fair_use` | `no_notice`; a new notice is accepted | 11 | LG |
| f-075-AT-16 | An active and a suspended client | Advance the clock one hour; deliver one daily usage report; change a tenant's reputation in Amazon SES | Both clients are checked every 15 minutes; the email figures change only with the daily report; the next check reads the new reputation from Amazon SES | 2 | IN |

## Links

- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-075/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-075/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-075/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-075/specification.md).
- **Topics:** hosting; testing.
