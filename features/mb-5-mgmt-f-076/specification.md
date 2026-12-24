---
title: "mb-5-mgmt-f-076-specification"
updated: "2026-12-24"
doc-id: "mb-62b83a7c"
---
# mb-5-mgmt-f-076 — Specification

Rule numbers are those of `scope.md`. The client's side, the notification list and the day table are [[[default:shared-features/shared-f-013/specification]]](C:/dev/project-library-global/shared-features/shared-f-013/specification.md) sections 1.3 to 1.6; this file does not repeat them.

## 1. Behaviour

### 1.1 The receiver (f-076.1)

1. `POST /_/api/paddle` checks `Paddle-Signature` (`ts=…;h1=…`): HMAC-SHA256 of `ts`, a colon and the raw body with the notification secret, `ts` no more than 5 minutes old, body at most 256 KB. A failure returns 401 and is logged.
2. An `event_id` already in `paddle_events` returns 200. Otherwise the raw body is written to `paddle/YYYY-MM/{event_id}.json` and the row added as `pending`; 200 is returned within Paddle's 5 seconds. A failed write returns 500, so Paddle sends again.
3. `process_paddle_events` is launched by the receiver and runs every minute. It takes pending events in `occurred_at` order. A `subscription` event older than `client_billing.state_at` changes no status, price or period. Payment and adjustment events are not held to `state_at`; they are ordered against each other by their own `occurred_at`, so a failure older than the last completed payment sets nothing and a payment older than the failure clears nothing. An event for a client not yet created waits.
4. A failure leaves the event `failed`; it is retried every 15 minutes and after an hour the developer is messaged (f-080).
5. `reconcile_billing` runs daily: it reads each client's subscription from Paddle and applies a different status, price, period or cancellation as its notification would; a `past_due` subscription with no `payment_failed_at` gets the date the unpaid transaction was billed.

### 1.2 Activation

1. `subscription.activated` carries the registration id in `custom_data`: f-070 `create_client`, then `plan`, `price_currency`, `assisted_setup`, the `client_billing` row, a `pending` referral where `referred_by` is set, and f-071 `start_new_client`. Assisted setup messages the developer.
2. An unknown registration id messages the developer.

### 1.3 Payments and non-payment (f-076.2)

1. The debt is cleared only when no chargeback is open and Paddle's current status for the subscription is not `past_due`: `payment_failed_at` is then emptied and f-071 `unsuspend_client` called with `payment`. `transaction.payment_failed` sets `payment_failed_at` to its date, unless already set. `transaction.completed` sets `paid_until` to the billing period's end where later, and applies the clearing rule.
2. `run_payment_steps` runs hourly and applies the day table of f-013 1.6 to every `active` or `suspended` client with `payment_failed_at`, never an `exiting` or `exited` one: `suspend_client` with `payment`; on day 37 it cancels the subscription in Paddle at once and calls `start_exit(client, "unpaid")`. `apply_payment_state(client)` does the same for one client under the same condition, for f-071 `lift_suspension`.
3. An approved `adjustment` with action `chargeback` sets `payment_failed_at` to its date, unless already set, and adds its amount to the open chargebacks. `chargeback_reverse` takes that chargeback out, and completion of the transaction of step 4 takes all of them out; each then applies the clearing rule of step 1.
4. While a chargeback is open, `portal_link` returns a Paddle checkout for a one-off transaction of the open chargebacks' total, made with the client's customer id and `custom_data` holding the reference.
5. Any other approved refund or adjustment of a client's payment is recorded and messages the developer.
6. `subscription.canceled` with `payment_failed_at` empty calls `start_exit(client, "cancelled")`; otherwise the day count continues. A cancellation Mgmt made itself does nothing.

Paddle's payment recovery is set to retry for 30 days and then leave the subscription `past_due`, so the client can pay until day 37.

### 1.4 Plan changes and the portal (f-076.3)

1. The instance request `change_plan` (registered with f-071 `register_instance_action`) takes `plan` and `move_at`. It refuses `plan_not_offered`, and `not_active` for a client that is not `active`.
2. At once: monthly to annual, and any plan to Enterprise except Enterprise annual to Enterprise monthly. Mgmt replaces the subscription's price with `proration_billing_mode` `prorated_immediately` and `on_payment_failure` `prevent_change`; a refused charge returns `payment_failed`. A move to Enterprise then calls f-074 `request_enterprise_move(client, move_at)`.
3. At period end: every other change is stored as `requested_change`. The current plan chosen again clears it. Two hours before `next_billed_at`, `apply_plan_changes` (every 15 minutes) replaces the price with `do_not_bill`, keeping the renewal date, so Paddle bills the new price then; a move away from Enterprise then calls `request_shared_move(client)` for the period end. A `past_due` subscription waits until paid. A failure messages the developer at once.
4. `portal_link` creates a Paddle customer portal session for the client's customer and subscription and returns its address; it is not kept.

### 1.5 Referrals (f-076.4)

1. A client's code, 8 characters without look-alikes, is made at its first annual payment. `check_referral_code(code)`, for f-003, accepts a code whose client is `active` on an annual plan of a platform application. `/r/{code}` opens registration for that client's product with the code filled in; the visitor may choose another product.
2. The referred client's first annual payment, the referring client being on the annual plan, sets `confirmed`; if it is not, `void`. An approved refund or chargeback of that payment returns `confirmed` to `pending`, and a chargeback's reversal confirms it again; a `used` referral stays used.
3. A referred client that leaves while `pending` is `void`. A referring client that leaves or moves to the monthly or Enterprise plan has its `confirmed` referrals made `void`, when the change applies.
4. After every change to the credits or the plan, `set_referral_discount(client)` sets on the subscription one flat, non-recurring discount of `min(5, confirmed)` times the client's monthly price in its currency, `effective_from` `next_billing_period`; or removes it when there are no credits, the client is not annual, or a change to monthly waits.
5. A completed renewal carrying that discount marks the oldest that many `confirmed` referrals `used`.

### 1.6 The plan summary (f-076.5)

1. `write_plan_summary(client)` runs after every change and daily, and calls the management action `plan_summary` (f-012).
2. `renews_on` is Paddle's `next_billed_at`. Every amount is a formatted string from Paddle's `POST /pricing-preview` for the client's customer and currency. On the annual plan the monthly price gives each line: 12 months, the saving (2 months), one line per credit (1 month) and the total (10 months less the credits).

### 1.7 Screens

1. **Billing** (Owner): clients with a payment overdue and their day, open chargebacks, waiting plan changes, failed events with Retry, and the Paddle price ids per product and plan.
2. The client page (f-070) gains a billing group, Owner only: plan, paid until, payment state and referrals. No amount or state is edited by hand.

## 2. Server functions

| Function | Roles | Inputs | Errors |
|---|---|---|---|
| `list_billing`, `get_client_billing` | Owner | Filters; reference | `not_allowed` |
| `retry_paddle_event` | Owner | Event id | `not_allowed`, `not_found` |
| `set_paddle_prices` | Owner, fresh second factor | Product, plan, price id | `not_allowed`, `invalid` |

Instance requests: `change_plan`, `portal_link`. Server-only: `check_referral_code` (f-003), `apply_payment_state` (f-071), the receiver, and the tasks `process_paddle_events`, `run_payment_steps`, `apply_plan_changes`, `reconcile_billing`, `write_summaries` (daily) and `purge_paddle_events`, which daily deletes `paddle_events` rows over 12 months old.

## 3. Data flow

| Table | Read | Written |
|---|---|---|
| `clients` (f-070) | Every step | `amend_client`: `plan`, `price_currency`, `requested_change`, `referral_code`, `paid_until`, `payment_failed_at` |
| `client_billing` | Screens, tasks | Events, plan changes, referrals |
| `paddle_events` | Processing, Billing screen | Receiver, processing |
| `referrals` | Discount, summary | Activation, events |

## 4. Integrations

- Paddle Billing: notifications; subscriptions, discounts, transactions, pricing preview and portal sessions, with the API key in Mgmt's Vault, replaced yearly (f-074).
- Mybizz's R2 bucket, `paddle/`.
- Instances: management action `plan_summary`.

## 5. Security

- The notification secret and API key are in Mgmt's Vault only; the signature is checked on the raw body in constant time.
- A repeated or replayed notification changes nothing.
- No card data reaches Mgmt; portal and checkout addresses are not stored or logged.
- An instance request acts only on the client whose token sent it (f-071).
- Billing screens are Owner only, checked on the server; price changes are audited (f-080).

## 6. Text and languages

Mgmt's screens are in English. Paddle's emails and pages are Paddle's; the client's pages are f-013's.
