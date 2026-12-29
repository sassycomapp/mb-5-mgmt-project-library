---
title: "mb-5-mgmt-f-010-a-tests"
updated: "2026-12-28"
doc-id: "mb-8ed4fea4"
type: test
tags: ["screens", "testing"]
aliases: ["mb-8ed4fea4"]
---
# mb-5-mgmt-f-010-a — Acceptance tests

The tests this adaptation adds to those of `shared-f-010`. Rule numbers are those of this folder's `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-010-a-AT-01 | Mgmt starts | Open any page; look for a palette choice | The page shows `professional_blue`; no palette choice exists | 1 | LG |
| f-010-a-AT-02 | The device in dark mode, then light mode | Open the same page in each | The page follows the device; every colour pair reaches WCAG 2.2 AA contrast | 2 | LG |

## Links

- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-010-a/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-010-a/scope.md) (the adaptation's rules).
- **Varies:** [[[default:shared-features/shared-f-010/tests]]](C:/dev/project-library-global/shared-features/shared-f-010/tests.md).
- **Topics:** screens; testing.
