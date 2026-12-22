---
title: "mb-5-mgmt-f-001-a-tests"
updated: "2026-12-22"
doc-id: "mb-8d4fc294"
---
# mb-5-mgmt-f-001-a — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md). The shared tests of f-001 apply as well, except those of rules this adaptation sets aside.

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-001-a-AT-01 | A new Mgmt | Set it up | The developer receives the set-password link and signs in as Owner | 1 | SC |
| f-001-a-AT-02 | An automatic action | Open the audit view | The row is in `activity_log` with actor `system` | 2 | LG |
| f-001-a-AT-03 | An audit row 31 days old in Mgmt | Run the nightly tasks and the daily copy | It is still in Mgmt's database, not moved as f-001 rule 22 does, and is in the copy | 3 | DM |
