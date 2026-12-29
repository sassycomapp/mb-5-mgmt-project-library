---
title: "mb-5-mgmt-f-072-tests"
updated: "2026-12-28"
doc-id: "mb-f70a4aea"
type: test
tags: ["hosting", "testing"]
aliases: ["mb-f70a4aea"]
---
# mb-5-mgmt-f-072 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-072-AT-01 | A product's report token | A build report; the same with a wrong token | A `built` release; the second refused 401 | 1 | SC |
| f-072-AT-02 | A release with one language of notes missing, then with a high finding fixed 20 days ago | `start_test_release` | Refused `not_ready` naming the check | 2 | LG |
| f-072-AT-03 | A ready release | Start it without, then with, a fresh second factor; start a second release of the product | Refused; started; the second refused | 3 | SC |
| f-072-AT-04 | 20 client instances and the test client | Release, confirm the smoke test | Test client, then 2 clients, then 18, each on the new digest; no client moved before the confirmation | 4, 6 | IN |
| f-072-AT-05 | One instance whose bucket refuses writes | Release | That instance is not moved, the developer is messaged, the others move | 5 | LG |
| f-072-AT-06 | One instance in the 10% logs 5 errors after the move | Release | Every moved instance returns to its previous image; the release is `rolled_back`; no notes sent | 6, 7 | IN |
| f-072-AT-07 | A healthy release | It completes | Each Owner gets the notes in their language | 8 | IN |
| f-072-AT-08 | A completed release | `roll_back`, then start the same image again | Instances on the previous release with no table lost; a notice sent; the second start refused | 9, 10 | IN |
| f-072-AT-09 | An abuse-stopped instance during a release; a product with a `built` release and no completed one | `lift_suspension` afterwards; `align_instances` runs for the second product | The instance is moved to the current release; the second product's test client is not moved | 11 | LG |
| f-072-AT-10 | A high finding with its fix released today | Advance 7, 10 and 15 days | Messages on days 7 and 10, then daily from day 15; resolved when a report no longer lists it | 13 | LG |
| f-072-AT-11 | An image in use older than the last three | The workflow's clean-up runs | The image is kept | 1 | IN |
| f-072-AT-12 | A client `exiting`, on an older release, during a release and after a rollback | Run the stages, `roll_back` and `align_instances` | The exiting client's instance is never restarted or moved | 12 | LG |
| f-072-AT-13 | A product with no completed release; images reported in the order `v1.0.0`, `v0.9.1`, `v0.9.0` | Report `v1.0.0` again with the same digest; read `current_release`; make a `test` client | `v0.9.0`; the client runs it by digest | 14 | IN |
| f-072-AT-14 | `v0.9.0` completed, then `v0.9.1` completed and rolled back, with `v1.0.0` still `built` | Read `current_release` | `v0.9.0` | 14 | LG |
| f-072-AT-15 | A product whose only instance is the test client instance, on a tested release | `start_rollout` | Both stages pass at once and the release is `completed` | 15 | LG |
| f-072-AT-16 | The same with one further client | `start_rollout` | The client is moved and health-checked in the 10% stage; the All stage passes at once | 15 | IN |
| f-072-AT-17 | A paying client, an `own` client, and a `test` client of another product | `set_test_client` with each, then with an active `test` client of the product as Staff and as the Mgmt Owner | The first three refused `not_test_client`; Staff refused; then named | 16 | SC |
| f-072-AT-18 | A product's report token | A build report with the keys of specification 1.1, one finding with an empty `fix_released_at` and one end-of-life entry | Stored as sent; the finding is due 14 days after the report; the answer holds `digests_in_use` with every instance's current and previous digest | 1 | IN |
| f-072-AT-19 | A joined server | Release a digest that is unsigned, then one signed by another repository's workflow, then one built by the product's `build.yml` | The first two are refused and no container changes; the third is started by its digest | 2 | SC |

## Links

- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-072/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-072/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-072/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-072/specification.md).
- **Topics:** hosting; testing.
