---
title: "mb-5-mgmt-f-080-scope"
updated: "2026-12-28"
doc-id: "mb-69b29d91"
type: feature
tags: ["security", "messages"]
aliases: ["mb-69b29d91"]
---
# mb-5-mgmt-f-080 — Scope

The feature's name and number are in [[[default:docs-platform/project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md).

## Purpose

Mgmt writes every automatic action, warning and limit reached to its audit record, records each security incident with its timeline, and tells the Mgmt Owner by email: one daily summary of routine actions and an immediate message for anything that needs a decision.

## Parts

f-080 has no parts.

## Rules

1. Every automatic action, warning and limit reached is written to the audit record with the client, the trigger, the action and the time. The record is f-001's audit trail (`mb-5-mgmt-f-001-a`), kept 2 years.
2. Messages to the Mgmt Owner go by email to the Owner's sign-in address, in English.
3. Anything that needs a decision is sent at once. An email that fails is sent again until it goes; one still unsent after 30 minutes makes the status endpoint report a fault.
4. A summary is sent every day at 07:00 UK time, including a day with nothing to report.
5. A security incident is recorded with its timeline: detected, contained, insurer called, Information Commissioner's Office reported, clients notified and closed, each with its time, and every note and change. Nothing in the timeline's history is changed or removed.
6. Opening an incident tells the Mgmt Owner to call the insurer's incident line before engaging any outside supplier.
7. For a breach of personal data that Mybizz controls, the Mgmt Owner is reminded 24 and 48 hours after detection until the report to the Information Commissioner's Office, or the reason no report is needed, is recorded; the time limit is 72 hours.
8. Affected clients are told from the incident: every listed client's Owners by email, whatever the client's state, and an active or suspended client also by a notice in the application (f-077).
9. A closed incident is reviewed within 14 days, and is kept 6 years after it closes.
10. Only the Mgmt Owner sees incidents and messages.

## Limits

- Alerts are f-073's; the company reminders and the FreeAgent figures of the summary are f-081's.
- The order of the steps in an incident is each project's incident response plan.

## Depends on

f-001, f-018, f-070, f-073, f-077

## Links

- **Uses:** [[[default:shared-features/shared-f-001/scope]]](C:/dev/project-library-global/shared-features/shared-f-001/scope.md) (audit); [[[default:shared-features/shared-f-018/scope]]](C:/dev/project-library-global/shared-features/shared-f-018/scope.md) (email); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md) (client registry); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/scope.md) (alerts); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-077/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-077/scope.md) (platform messages); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-081/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-081/scope.md).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/tests.md) (acceptance tests).
- **Topics:** security; messages.
