---
title: "mb-5-mgmt-f-072-tests"
updated: "2026-12-24"
doc-id: "mb-f70a4aea"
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
