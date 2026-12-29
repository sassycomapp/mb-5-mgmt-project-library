---
title: "mb-5-mgmt-f-081-scope"
updated: "2026-12-28"
doc-id: "mb-8343167c"
type: feature
tags: ["business", "outside services"]
aliases: ["mb-8343167c"]
---
# mb-5-mgmt-f-081 — Scope

The feature's name and number are in [[[default:docs-platform/project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md).

## Purpose

Mgmt reads Mybizz-Live Ltd's tax timeline, Corporation Tax returns, bank feed and monthly figures from FreeAgent, read only, and reminds the Mgmt Owner of every company deadline, a stopped bank feed, bank feed consent, the Cyber Essentials certificate, business insurance renewal, the staffing and insurance steps at clients 20 and 25, and the periodic security checks of each product.

## Parts

f-081 has no parts.

## Rules

1. Mgmt only reads from FreeAgent ([[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-081/decisions/adr-freeagent-integration]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-081/decisions/adr-freeagent-integration.md)).
2. Every deadline on FreeAgent's tax timeline is read daily and reminded 30 days before it, or at once when it first appears closer than that. A deadline that moves is reminded again.
3. The Mgmt Owner enters the confirmation statement's review date, the Cyber Essentials certificate's dates and the insurance policy's expiry. Reminders go 30 days before the confirmation statement is due, 60 days before the certificate expires and 30 days before the policy expires.
4. A message goes when no Wise transaction has reached FreeAgent for 7 days, and 7 days before the bank feed consent ends.
5. When active and suspended paying clients (f-070) first reach 20, a message says to buy employers' liability insurance and then engage part-time support; when they first reach 25, to raise the insurance covers.
6. The daily summary carries the month's income, costs and profit, every deadline due within 30 days and every date not yet entered.
7. A failed read or a lapsed FreeAgent approval is messaged, at most once a day, with what to do.
8. Only the Mgmt Owner sees these screens.
9. Mgmt reminds the Mgmt Owner of every periodic check of each product and of Mgmt itself that a person must do: monthly the dependency audit, the Vault access review and the retention check; quarterly the ages of secrets and the review of who has access; yearly the penetration test, each client's GDPR scope and the policy review (RL-11 of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md)). The first dates are those a release's Step 45 of PDLF gives, entered by the Mgmt Owner.
10. A monthly check is reminded 7 days before its date, a quarterly one 14 days and a yearly one 30 days. A check marked done takes its next date from the day it was done. One not done stays in every daily summary until it is.

## Limits

- The messages and the summary are f-080's.
- Mgmt files, pays and renews nothing.
- Mgmt reminds of the periodic checks and records when each was done; it does not do them. The monthly restore drill and the daily backup check run by themselves in f-073 and have no reminder here.
- PDLF gives the dates and does not wait for the checks.
- The client domains' and keys' expiry are f-073's and f-074's.

## Depends on

f-002, f-070, f-072, f-073, f-080

## Links

- **Uses:** [[[default:shared-features/shared-f-002/scope]]](C:/dev/project-library-global/shared-features/shared-f-002/scope.md) (the FreeAgent key); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md) (client registry); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-072/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-072/scope.md) (image findings); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/scope.md) (alerts); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/scope.md) (daily summary); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/scope.md).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-081/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-081/tests.md) (acceptance tests).
- **Topics:** business; outside services.
