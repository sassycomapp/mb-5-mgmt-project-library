---
title: "mb-5-mgmt-f-075-scope"
updated: "2026-12-28"
doc-id: "mb-bd8042ff"
type: feature
tags: ["hosting", "business"]
aliases: ["mb-bd8042ff"]
---
# mb-5-mgmt-f-075 — Scope

The feature's name and number are in [[[default:docs-platform/project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md).

## Purpose

Mgmt measures each client against the fair-use limits, tells the client's Owners and the developer at each warning level and hard limit, and acts at each hard limit.

## Parts

| Part | Does | Rules |
|---|---|---|
| f-075.1 | Measuring and notices | 1 to 5 |
| f-075.2 | Actions at the limits | 6 to 9 |
| f-075.3 | Fair-use suspension | 10 to 12 |

## Rules

### f-075.1 Measuring and notices

1. The limits are those of [[[default:adr-global/adr-fair-use-limits]]](C:/dev/project-library-global/adr-global/adr-fair-use-limits.md). This feature measures database size, marketing email, all email, email reputation, AI and voice spend and data transfer, for every `active` or `suspended` client.
2. Mgmt checks the figures every 15 minutes. Email counts arrive once a day from each instance; email reputation is read from Amazon SES.
3. At a warning level and at a hard limit the client's Owners are emailed the figure and the limit, once each per resource per month; for database size and email reputation, once each until the figure has dropped below the level.
4. Every warning and every limit is recorded and reaches the developer: a warning in the daily summary, a limit at once (f-080).
5. Email, AI and voice spend and data transfer are counted by calendar month and start again on the 1st. The Mgmt Owner and the support person see every client's figures against its limits.

### f-075.2 Actions at the limits

6. Database at its limit: bulk imports are switched off in the instance until the size is below the limit. The Mgmt Owner may set a client a larger database allowance, with a note.
7. Email at a hard limit: marketing email, or all email but sign-in, waits until the next month.
8. Email reputation: Amazon SES pauses that client's sending alone. The Mgmt Owner resumes it once the cause is fixed; a pause made by Amazon's own review is lifted only through Amazon.
9. AI and voice spend is stopped at the limit by the gateway (f-079), which reads the limit from this feature.

### f-075.3 Fair-use suspension

10. A client above the data transfer limit is contacted to agree a way forward. No limit suspends a client automatically.
11. Where no way forward is agreed, the Mgmt Owner may give the client written notice and, 14 days or more later, suspend the client for fair use (f-071). The notice is withdrawn when a way forward is agreed, and one not used lapses 60 days after it is given.
12. Only the Mgmt Owner lifts a fair-use suspension.

## Limits

- Database connections and query times are held by PostgreSQL (f-074 `create database`); the AI request rate by f-079; website images by the instance (f-029); container memory is f-074's; the client's Cloudflare storage is f-073's.
- The abuse suspension is f-071's; audit records and messages to the developer are f-080's.

## Depends on

f-012, f-018, f-070, f-071, f-073, f-074, f-079, f-080

## Links

- **Uses:** [[[default:shared-features/shared-f-012/scope]]](C:/dev/project-library-global/shared-features/shared-f-012/scope.md) (management actions); [[[default:shared-features/shared-f-018/scope]]](C:/dev/project-library-global/shared-features/shared-f-018/scope.md) (email); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md) (client registry); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md) (provisioning); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/scope.md) (monitoring); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/scope.md) (servers); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-079/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-079/scope.md) (AI usage); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/scope.md) (audit record); [[[default:shared-features/shared-f-029/scope]]](C:/dev/project-library-global/shared-features/shared-f-029/scope.md).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-075/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-075/tests.md) (acceptance tests).
- **Topics:** hosting; business.
