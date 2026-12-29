---
title: "mb-5-mgmt-f-076-scope"
updated: "2026-12-28"
doc-id: "mb-81538e2f"
type: feature
tags: ["payments", "business"]
aliases: ["mb-81538e2f"]
---
# mb-5-mgmt-f-076 — Scope

The feature's name and number are in [[[default:docs-platform/project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md).

## Purpose

Mgmt receives every Paddle billing notification, stores it in Mybizz's own R2 bucket, keeps each paying client's plan and payment state, suspends and then exits a client that does not pay, records every referral and turns confirmed referrals into a discount on the referring client's next annual renewal, and sends each paying client's instance its plan summary.

## Parts

| Part | Does | Rules |
|---|---|---|
| f-076.1 | Paddle's notifications | 1 to 4 |
| f-076.2 | Payments and non-payment | 5 to 9 |
| f-076.3 | Plan changes and the portal | 10 to 12 |
| f-076.4 | Referrals | 13 to 15 |
| f-076.5 | The plan summary | 16 |
| f-076.6 | Paddle's sandbox and live environments | 17 to 20 |

## Rules

The behaviour a client sees is [[[default:shared-features/shared-f-013/scope]]](C:/dev/project-library-global/shared-features/shared-f-013/scope.md)'s; these rules are Mgmt's.

### f-076.1 Paddle's notifications

1. Only a notification signed by Paddle is accepted. It is stored as received in Mybizz's bucket, then answered, then acted on.
2. A notification is acted on once, and an older one never overwrites newer state.
3. An action that fails is retried; after an hour the developer is messaged.
4. Once a day Mgmt compares each paying client's subscription in Paddle with the registry and corrects a difference, so a lost notification changes nothing.

### f-076.2 Payments and non-payment

5. A paying client is created, and provisioned (f-071), when Paddle activates its subscription. A `test` or `own` client (f-070) has no subscription, and nothing in this feature acts on it.
6. Non-payment is counted in days from the first failed payment: suspended on day 7 with the public website open, closed on day 31, subscription cancelled and exit started on day 37.
7. A payment that clears the debt restores the client at once.
8. A chargeback counts as a failed payment from the day Paddle reports it; a payment of the amount, or a reversal of the chargeback, clears it (decision 41).
9. A cancellation by the client starts the exit when it takes effect, at the end of the paid period.

### f-076.3 Plan changes and the portal

10. A change to a longer or larger plan applies at once, with Paddle crediting the unused part; a change to a shorter or smaller plan applies when the paid period ends.
11. A waiting change can be withdrawn by choosing the current plan.
12. Every payment method, invoice and cancellation is handled on Paddle's own pages.

### f-076.4 Referrals

13. Every annual client of a platform application has a referral code. A referral is confirmed by the referred client's first annual payment while the referring client is on the annual plan.
14. Confirmed credits, at most 5 a renewal, are set as one discount on the referring client's next annual renewal.
15. A client that leaves, or moves to the monthly or Enterprise plan, loses its credits (decision 42).

### f-076.5 The plan summary

16. Each paying client's instance receives its plan summary after every change and daily, with amounts exactly as Paddle states them.

### f-076.6 Sandbox and live

17. Mgmt works in one Paddle environment at a time, `sandbox` until the Mgmt Owner changes it. Each environment has its own API key and notification secret in the Vault, and its own client-side token and price ids in the settings. Only the environment in use is called.
18. A notification of the environment not in use is refused.
19. Mgmt goes to live only with a fresh second factor, a complete live set that Paddle accepts, and no paying client left that has not exited.
20. Once a client has been created in live, Mgmt never returns to sandbox.

## Limits

- Registration and the checkout page are f-003's; the Plan and billing tab and the suspended pages are f-013's; suspension, provisioning and exit are f-071's; the Enterprise move is f-074's.
- Mybizz's books and VAT return are outside Mgmt.

## Depends on

f-003, f-012, f-013, f-070, f-071, f-074, f-080

## Links

- **Uses:** [[[default:shared-features/shared-f-003/scope]]](C:/dev/project-library-global/shared-features/shared-f-003/scope.md) (registration); [[[default:shared-features/shared-f-012/scope]]](C:/dev/project-library-global/shared-features/shared-f-012/scope.md) (management channel); [[[default:shared-features/shared-f-013/scope]]](C:/dev/project-library-global/shared-features/shared-f-013/scope.md) (billing); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md) (client registry); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md) (suspension and exit); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/scope.md) (jobs); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/scope.md) (audit record).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-076/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-076/tests.md) (acceptance tests).
- **Topics:** payments; business.
