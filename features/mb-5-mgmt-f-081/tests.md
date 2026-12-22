---
title: "mb-5-mgmt-f-081-tests"
updated: "2026-12-22"
doc-id: "mb-f89886aa"
---
# mb-5-mgmt-f-081 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-081-AT-01 | A FreeAgent sandbox company, connected | Run `check_company` | Deadlines, figures and the bank feed are read; the request log holds only `GET` to the API | 1 | IN |
| f-081-AT-02 | A deadline 45 days away | Advance to 30 days, then move its date | One reminder, then another for the new date | 2 | BR |
| f-081-AT-03 | A Corporation Tax return marked filed | Run the check | No filing reminder | 2 | BR |
| f-081-AT-04 | The three dates entered | Advance to each lead time | One reminder each | 3 | BR |
| f-081-AT-05 | No Wise transaction for 7 days | Run twice | One message | 4 | BR |
| f-081-AT-06 | A consent ending in 8 days | Advance one day, renew the consent, advance to 7 days before the new end | One message, then one for the new date | 4 | BR |
| f-081-AT-07 | 19 active clients | Onboard the 20th and then up to the 25th | One message at 20 and one at 25, never repeated | 5 | BR |
| f-081-AT-08 | No insurance date entered | Send the summary | It shows the month's figures, the deadlines within 30 days and the missing date | 6 | BR |
| f-081-AT-09 | FreeAgent approval revoked | Run the check twice in a day | One message; stored deadlines still remind | 7 | IN |
| f-081-AT-10 | Signed in as Staff | Call each function of section 2 | All refused | 8 | SC |
