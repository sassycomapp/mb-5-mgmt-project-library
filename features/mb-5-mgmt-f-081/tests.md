---
title: "mb-5-mgmt-f-081-tests"
updated: "2026-12-28"
doc-id: "mb-f89886aa"
type: test
tags: ["business", "testing"]
aliases: ["mb-f89886aa"]
---
# mb-5-mgmt-f-081 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-081-AT-01 | A FreeAgent sandbox company, connected | Run `check_company` | Deadlines, figures and the bank feed are read; the request log holds only `GET` to the API | 1 | IN |
| f-081-AT-02 | A deadline 45 days away | Advance to 30 days, then move its date | One reminder, then another for the new date | 2 | LG |
| f-081-AT-03 | A Corporation Tax return marked filed | Run the check | No filing reminder | 2 | LG |
| f-081-AT-04 | The three dates entered | Advance to each lead time | One reminder each | 3 | LG |
| f-081-AT-05 | No Wise transaction for 7 days | Run twice | One message | 4 | LG |
| f-081-AT-06 | A consent ending in 8 days | Advance one day, renew the consent, advance to 7 days before the new end | One message, then one for the new date | 4 | LG |
| f-081-AT-07 | 19 active paying clients, two `test` clients and one `own` client | Onboard the 20th paying client and then up to the 25th | One message at 20 and one at 25, never repeated | 5 | LG |
| f-081-AT-08 | No insurance date entered | Send the summary | It shows the month's figures, the deadlines within 30 days and the missing date | 6 | LG |
| f-081-AT-09 | FreeAgent approval revoked | Run the check twice in a day | One message; stored deadlines still remind | 7 | IN |
| f-081-AT-10 | Signed in as Staff | Call each function of section 2 | All refused | 8 | SC |
| f-081-AT-11 | Two products, each with the eight dates of its Step 45 entered | Advance the clock through a year, marking each check done on its date | Every monthly, quarterly and yearly check of each product is reminded once per date, naming its product; none for the restore drill | 9 | LG |
| f-081-AT-12 | A product with a completed release and no dates; then a call of `set_check_dates` with one check missing | Send the summary | The summary names the product's missing dates; the call is refused `invalid` and nothing is written | 9 | LG |
| f-081-AT-13 | A monthly, a quarterly and a yearly check | Advance to 7, 14 and 30 days before each; leave the monthly one undone 5 days past its date | One reminder each at its lead time; the undone check is in each of the 5 summaries | 10 | LG |
| f-081-AT-14 | A monthly check due 28 January | Mark it done on 31 January | The next date is the last day of February | 10 | LG |

## Links

- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-081/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-081/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-081/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-081/specification.md).
- **Topics:** business; testing.
