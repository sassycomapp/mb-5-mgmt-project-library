---
title: "mb-5-mgmt-f-071-tests"
updated: "2026-12-28"
doc-id: "mb-cf813869"
type: test
tags: ["hosting", "testing"]
aliases: ["mb-cf813869"]
---
# mb-5-mgmt-f-071 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-071-AT-01 | A new Mybizz-CS client record, suppliers in test | New client runs | Every step passes; the Owner gets one welcome email; the client is `active` | 1, 3 | IN |
| f-071-AT-02 | The `email` step set to fail | New client runs, then `retry_job` after the fault is cleared | Three tries, `failed`, developer messaged; the retry finishes with no resource made twice | 1 | LG |
| f-071-AT-03 | Two new clients | Compare their resources and secrets | Nothing is shared; each database user is refused by the other database | 2 | SC |
| f-071-AT-04 | A client stuck in `provisioning` | `withdraw_client` | Everything created is gone, no export, the reason is logged; refused for an `active` client | 4 | LG |
| f-071-AT-05 | A client suspended for abuse | A payment completes; then the payment day count runs | The suspension stays `abuse` | 5, 7 | LG |
| f-071-AT-06 | A client unpaid for 10 days, also suspended for abuse | `lift_suspension` | The payment suspension applies at once | 5, 7 | LG |
| f-071-AT-07 | An active client | `suspend_for_abuse` without, then with, a fresh second factor | Refused; then the public site is closed, the reason recorded and emailed | 6 | SC |
| f-071-AT-08 | The instance not answering | `suspend_for_abuse` | The container is stopped and the developer messaged | 6 | LG |
| f-071-AT-09 | A client that cancelled | Paddle's sandbox ends the subscription | The exit runs: instance closed, export checked, channels disconnected, Owners emailed | 8, 9 | IN |
| f-071-AT-10 | The bucket unreachable | Exit runs | Nothing is removed; developer messaged; retried daily | 9, 10 | LG |
| f-071-AT-11 | An export checked | The Owner opens the link without pressing Confirm; then presses it | Nothing changes on opening; on Confirm the removal runs | 10 | SC |
| f-071-AT-12 | An export checked, no answer | 7, 12 and 14 days pass | Two reminders; removal on day 14 | 10 | LG |
| f-071-AT-13 | Removal complete | Inspect every supplier and Mgmt | Nothing of the client remains but the f-070 records; the bucket holds the export | 11 | IN |
| f-071-AT-14 | A client's credentials 365 days old | `replace_due_credentials` | New credentials work, old are refused, `encryption_key` unchanged | 12 | SC |
| f-071-AT-15 | An exited client's event token; a random token | Call `/_/api/instance/domain_records` | 401, audited | 13 | SC |
| f-071-AT-16 | A domain with its own DMARC and MX records | `domain_records` in `forwarding`, then `mailboxes` | DMARC unchanged both times; MX changed only for `mailboxes` | 14 | IN |
| f-071-AT-17 | A new Mybizz-FDA client | New client runs | The instance answers at `{instance_name}.fda.mybizz.live`; no domain wait | 3 | IN |
| f-071-AT-18 | A client in `provisioning` with no Owner account | Paddle's sandbox ends its subscription | Withdrawn with no second factor; `state` `exited`, `delete_after` set, its token refused | 4 | LG |
| f-071-AT-19 | An abuse-suspended client with its container stopped | Its subscription ends | The container is resumed with the public still closed; the export is written and checked | 6, 9 | SC |
| f-071-AT-20 | An active client with credentials 10 days old | `replace_client_credentials` without, then with, a fresh second factor | Refused; then new credentials work, old are refused, `encryption_key` unchanged | 12 | SC |
| f-071-AT-21 | An AWS account holding 179 clients | Run New client; then add a further account and run it again | The developer is messaged to open another account; the next client's email resources are made in the further account | 2 | BR |
| f-071-AT-22 | A `test` client made by `create_test_client` | New client runs | Every step of a paying client passes, in the same order, and the client is `active` | 15 | IN |
| f-071-AT-23 | An account with the zones `example.com`, `shop.example.com` and `ample.com` | `find_zone` for `test-subs.example.com`, `a.shop.example.com`, `shop.example.com` and `badexample.com` | `example.com`, `shop.example.com`, `shop.example.com`, nothing | 16 | LG |
| f-071-AT-24 | A client whose domain is in no zone of its account, and in a zone of another client's account | New client reaches `dns`; then `domain_records` is called | `no_zone` after three tries, developer messaged, no record written in any account; `zone_unavailable` | 16 | SC |
| f-071-AT-25 | Two `test` clients, `test-subs.example.com` and `test-cs.example.com`, in one account | Remove the first, then the second | After the first, every record, the bucket and the token of the second still work and Mybizz is still a member; after the second, Mybizz has left the account | 17 | IN |
| f-071-AT-26 | An active `test` client that is not named for releases | `remove_test_client` as Staff, then as the Mgmt Owner without and with a fresh second factor | Refused twice; then closed, exported, checked and removed on the same day, with no notice and no wait | 18 | SC |
| f-071-AT-27 | A paying client; the test client instance named for a product's releases | `remove_test_client` on each | `not_test_client`; `is_release_test_client`; nothing changed | 18 | SC |
| f-071-AT-28 | A new client | New client runs; then its container restarts and moves to a later release | The settings file holds `container-secret-key` and `container-live-object-key`; the instance's two key files hold the same values before and after | 12 | SC |
| f-071-AT-29 | A Mybizz-FDA client; a domain the Owner entered | `domain_records` | The SES identity is created in the client's tenant, the records are returned and no DNS record is written | 14 | IN |

## Links

- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/specification.md).
- **Topics:** hosting; testing.
