---
title: "mb-5-mgmt-f-070-tests"
updated: "2026-12-24"
doc-id: "mb-7c7638bc"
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
