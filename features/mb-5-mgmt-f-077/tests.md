---
title: "mb-5-mgmt-f-077-tests"
updated: "2026-12-28"
doc-id: "mb-bfbb9a7e"
type: test
tags: ["messages", "testing"]
aliases: ["mb-bfbb9a7e"]
---
# mb-5-mgmt-f-077 — Tests

Groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-077-AT-01 | An active, a suspended and an exited client | Send to every client, then to the suspended one alone | The active and suspended ones receive them; the exited one gets none | 2 | LG |
| f-077-AT-02 | A scheduled message | Cancel it; schedule another and wait | The first never goes; the second goes at its time | 2 | LG |
| f-077-AT-03 | A message with English only | `send_message`; then draft, check and send | `translation_missing`, then sent | 3 | LG |
| f-077-AT-04 | Two Owners with different languages, one with notifications off | Deliver | Each sees it in their own language in the feed; no Staff sees it | 4 | LG |
| f-077-AT-05 | A help reply | `notify_user` | Only that user sees it | 5 | LG |
| f-077-AT-06 | A message with email asked | Send | Each client's Owners receive it in the client's language | 6 | LG |
| f-077-AT-07 | An instance not answering | Advance 7 days; repeat, answering on day 2 | `failed` and in the summary; then `delivered` | 7 | IN |
| f-077-AT-08 | A delivered message | Deliver it again | One notification per user | 8 | IN |
| f-077-AT-09 | `whatsapp_available` off | Set it on; create a client; restore another from a copy | All three hold `true` after the daily send | 9, 10, 11 | IN |
| f-077-AT-10 | Staff signed in; a wrong bearer token | Call each function; push to an instance | Refused; nothing changes | 9 | SC |
| f-077-AT-11 | A message 13 months old with its deliveries | The daily purge runs | Both are gone; newer ones stay | — | IN |
| f-077-AT-12 | The released code of Mgmt | List every caller of `send_message`, `notify_user` and `notify_owners` | `send_message` is called only from the Messages screen, by the Mgmt Owner; `notify_user` only by f-078 and `notify_owners` only by f-080; no marketing feature calls either | 1 | LG |

## Links

- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-077/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-077/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-077/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-077/specification.md).
- **Topics:** messages; testing.
