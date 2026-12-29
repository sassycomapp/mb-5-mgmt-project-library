---
title: "mb-5-mgmt-f-070-tests"
updated: "2026-12-28"
doc-id: "mb-7c7638bc"
type: test
tags: ["business", "testing"]
aliases: ["mb-7c7638bc"]
---
# mb-5-mgmt-f-070 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-070-AT-01 | A registration at `cloudflare_ready` for Mybizz-CS; 41 CS clients so far | Paddle's sandbox sends `subscription.activated` | Client `cs00042`, `provisioning`; a `registered` amendment; the registration row deleted | 1, 2 | IN |
| f-070-AT-02 | AT-01 done | The same notification again | No second client | 1 | LG |
| f-070-AT-03 | A client exited | A new client of the same product | The next number; the exited client's number never reused | 2 | IN |
| f-070-AT-04 | Any client | Read the `clients` row and its amendments | No management bearer token; the event push token only as a hash | 3 | SC |
| f-070-AT-05 | An active client | f-073 calls `amend_client` with `plan` | Refused `not_owner`; nothing written | 4 | SC |
| f-070-AT-06 | An instance adds a second Owner | The `owners_changed` event arrives | `owner_emails` has both; one amendment with the earlier and new lists | 4, 6 | IN |
| f-070-AT-07 | `currency_fixed` received | A second `currency_fixed` with another currency | Refused `already_fixed`; values unchanged | 4 | LG |
| f-070-AT-08 | 96 heartbeats in a day | Read the amendment log | No heartbeat amendments; the record shows the last figures | 6 | IN |
| f-070-AT-09 | Staff signed in | Open a client page | Identity, instance, onboarding and health only; the response holds no billing field | 5 | SC |
| f-070-AT-10 | Any amendment row | Try to change or delete it through any server function | No function allows it | 6 | SC |
| f-070-AT-11 | A client exited 10 years and 1 day ago | `purge_exited_clients` runs | The client, its amendments, referrals and billing row deleted; one audit row with the reference | 7 | IN |
| f-070-AT-12 | A client exited 9 years ago | `purge_exited_clients` runs | Kept | 7 | LG |
| f-070-AT-13 | Normal day | `copy_records` runs | `records/{date}.json.gz` written; no Vault value in it; files older than 35 days deleted | 8 | IN |
| f-070-AT-14 | R2 unreachable | `copy_records` runs twice | The developer messaged once | 8 | LG |
| f-070-AT-15 | Mgmt holding clients | `restore_records` | `not_empty`; nothing changed | 9 | LG |
| f-070-AT-16 | An empty Mgmt | `restore_records` with a fresh second factor | Every table as in the copy | 9 | IN |
| f-070-AT-17 | Search for an Owner's email | List clients | The client found | 5 | LG |
| f-070-AT-18 | A `test` and a `paying` client | Any feature calls `amend_client` with `kind` | Refused `kind_fixed`; nothing written | 10 | SC |
| f-070-AT-19 | A product with a reported image, registration `closed` | Call `create_test_client` signed out, as Staff, and as the Mgmt Owner without a fresh second factor; then with one | The first three refused and audited, nothing written; then a `test` client in `provisioning` with the next reference, one audit row, one message to the developer, and New client running | 11 | SC |
| f-070-AT-20 | The same | Call it with a used instance name, a country outside the markets, an account Mybizz cannot reach, and a domain in no zone of the account | `instance_name_taken`, `country_not_served`, `account_not_reachable`, `domain_not_in_account`; no row and no reference used | 11 | LG |
| f-070-AT-21 | An active `test`, `own` and `paying` client | `reconcile_billing` and `run_payment_steps` run | Paddle is asked about the `paying` client only; the other two keep empty Paddle, plan and referral fields and are never suspended for payment | 12 | IN |
| f-070-AT-22 | A product with no completed release | `create_test_client` with `own`, then with `test` | `no_release`; then the `test` client is made | 13 | LG |

## Links

- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/specification.md).
- **Topics:** business; testing.
