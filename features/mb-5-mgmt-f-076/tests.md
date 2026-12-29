---
title: "mb-5-mgmt-f-076-tests"
updated: "2026-12-28"
doc-id: "mb-b1eebabf"
type: test
tags: ["payments", "testing"]
aliases: ["mb-b1eebabf"]
---
# mb-5-mgmt-f-076 — Tests

Groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md). Paddle's sandbox or a simulated Paddle. The client-facing tests are [[[default:shared-features/shared-f-013/tests]]](C:/dev/project-library-global/shared-features/shared-f-013/tests.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-076-AT-01 | A signed, a wrongly signed and an hour-old notification | Send each | Only the first is stored and acted on | 1 | SC |
| f-076-AT-02 | One notification | Send it twice, then an older one | It acts once; the older one changes no state | 2 | IN |
| f-076-AT-03 | An action that fails | Wait an hour | It is retried and the developer messaged once | 3 | IN |
| f-076-AT-04 | A cancellation whose notification is lost | The daily comparison runs | The exit starts | 4, 9 | IN |
| f-076-AT-05 | A completed checkout, the payment notification first | Both arrive | One client is created and provisioned, with `paid_until` set | 5 | IN |
| f-076-AT-06 | A failed renewal | Advance to days 7, 31 and 37; repeat, paying on day 33 | Each step happens once; the payment restores at once | 6, 7 | LG |
| f-076-AT-07 | An approved chargeback | Advance to day 7; pay through the portal link; repeat with a reversal | Suspended; the payment or reversal restores the client; with a renewal also unpaid, or a second chargeback open, it stays suspended | 8 | LG |
| f-076-AT-08 | An annual client | Change to monthly, withdraw, change again; advance to renewal | Paddle bills the monthly price on the renewal date only | 10, 11 | LG |
| f-076-AT-09 | An instance token of client A | Request `portal_link` | Only A's portal opens; no address is stored | 12 | SC |
| f-076-AT-10 | An annual client with 7 confirmed referrals | The renewal completes | One discount of 5 months; 5 used, 2 confirmed | 13, 14 | LG |
| f-076-AT-11 | An annual client with 3 credits | Move to Enterprise | The discount is removed and the credits are void | 15 | LG |
| f-076-AT-12 | A client on each plan | A summary is written | Each amount equals Paddle's formatted string | 16 | IN |
| f-076-AT-13 | Staff signed in | Call each Billing function and open a client page | Refused; no billing field is returned | — | SC |
| f-076-AT-14 | A client in each of the five languages is suspended for non-payment | Open its pages | Each shows the f-013 text in its language | 6 | LG |
| f-076-AT-15 | A failed renewal whose `subscription.updated` arrives before `transaction.payment_failed`, then a late `transaction.completed` | Deliver each; repeat with the failure notification lost | The day count starts either way; the payment restores | 2, 4, 6 | IN |
| f-076-AT-16 | A referred client's first annual payment is charged back, then reversed | Deliver both | The referral is `pending`, then `confirmed` | 13 | LG |
| f-076-AT-17 | An exited client | A chargeback arrives and the hourly task runs | It is recorded; nothing is suspended or cancelled | 6, 8 | LG |
| f-076-AT-18 | An active `test`, `own` and paying client | Run `reconcile_billing`, `run_payment_steps` and `write_summaries`; send `change_plan` and `portal_link` from each instance | Paddle is asked about the paying client only, and only its instance gets a summary; the other two are refused `no_subscription` and keep their state | 4, 5, 16 | IN |
| f-076-AT-19 | Sandbox in use, both sets entered | Run a checkout, a portal link and `reconcile_billing`; then switch to live and repeat | Each call goes to the environment in use, with its key, token and prices | 17 | IN |
| f-076-AT-20 | Each environment in use in turn | Send a correctly signed notification of the other | 401; nothing is stored or acted on | 18 | SC |
| f-076-AT-21 | Sandbox in use | Switch to live: without a fresh second factor; with one price missing; with a wrong key; with an active sandbox client; then with all right | Refused each time (`not_allowed`, `incomplete_set`, `key_rejected`, `sandbox_clients`); then live, audited, messaged, and unpaid registrations deleted | 19 | LG |
| f-076-AT-22 | Live with no client yet; then one created in live and exited | Switch to sandbox each time | The first runs; the second is refused `live_clients_exist` | 20 | LG |

## Links

- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-076/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-076/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-076/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-076/specification.md).
- **Topics:** payments; testing.
