---
title: "mb-5-mgmt-f-079-tests"
updated: "2026-12-28"
doc-id: "mb-cb12afa7"
type: test
tags: ["AI and voice", "testing"]
aliases: ["mb-cb12afa7"]
---
# mb-5-mgmt-f-079 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-079-AT-01 | An active client | Call `ai_text` | An answer returns; `ai_spend_month` rises by the tokens' cost | 1, 2, 7 | IN |
| f-079-AT-02 | The same | Call `ai_transcribe` with a 3-second clip in French, no language set | The text and `fr` return; 10 seconds are counted | 2, 7 | IN |
| f-079-AT-03 | The same | Call `ai_speak` in German, then with an English voice for German | MP3 returns, then `invalid_voice` | 2 | IN |
| f-079-AT-04 | After calls of each kind | Search Mgmt's tables and logs for their words | Nothing is found | 3 | SC |
| f-079-AT-05 | A client | Make 21 calls within a minute | The 21st is `rate_limited` | 4 | LG |
| f-079-AT-06 | A client at 1,680 pence | Call each action, then run `reset_ai_spend` and call again | `capped` without a call to the provider, then an answer | 5 | LG |
| f-079-AT-07 | A demo app at 50 pence today | Call `ai_text`, then again the next day | `capped`, then an answer | 6 | LG |
| f-079-AT-08 | No valid token | Call `ai_text` | 401; no call is made | 1 | SC |
| f-079-AT-09 | Groq unreachable | Make 10 calls, then restore Groq and call | `provider_error` each time and an action alert; the alert closes; failures cost nothing | 1 | IN |
| f-079-AT-10 | A platform message | Draft the translations | Four drafts; the cost is under `mybizz` and no client's figure changes | 8 | IN |
| f-079-AT-11 | Signed in as Staff | Open Gateway | Refused | — | SC |
| f-079-AT-12 | HMRC publishes 1.25 dollars to the pound for this month | Run `fetch_usd_rate`, then make HMRC unreachable and run it in a new month | The rate is 0.8 for this month; the last rate stays, and after 3 days an alert opens | 7 | IN |

## Links

- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-079/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-079/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-079/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-079/specification.md).
- **Topics:** AI and voice; testing.
