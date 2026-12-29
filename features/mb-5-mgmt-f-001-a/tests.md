---
title: "mb-5-mgmt-f-001-a-tests"
updated: "2026-12-28"
doc-id: "mb-82dbf672"
type: test
tags: ["access and roles", "testing"]
aliases: ["mb-82dbf672"]
---
# mb-5-mgmt-f-001-a — Acceptance tests

The tests this adaptation adds to those of `shared-f-001`. Rule numbers are those of this folder's `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-001-a-AT-01 | A new Mgmt with no user | Set Mgmt up and follow the set-password link | One Owner account, with a password set by its holder; no password in any email | 1 | IN |
| f-001-a-AT-02 | Mgmt runs an automatic action | Read `activity_log` | One row with actor `system` | 2 | IN |
| f-001-a-AT-03 | An `activity_log` row 60 days old | Run the nightly tasks | The row is still in Mgmt's database and in the day's copy in Mybizz's R2 bucket | 3 | IN |

## Links

- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-001-a/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-001-a/scope.md) (the adaptation's rules).
- **Varies:** [[[default:shared-features/shared-f-001/tests]]](C:/dev/project-library-global/shared-features/shared-f-001/tests.md).
- **Topics:** access and roles; testing.
