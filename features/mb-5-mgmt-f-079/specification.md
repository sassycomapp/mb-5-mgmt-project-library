---
title: "mb-5-mgmt-f-079-specification"
updated: "2026-12-28"
doc-id: "mb-479135c3"
type: feature
tags: ["AI and voice", "outside services"]
aliases: ["mb-479135c3"]
---
# mb-5-mgmt-f-079 — Specification

Rule numbers are those of `scope.md`. The instance's side is [[[default:shared-features/shared-f-022/specification]]](C:/dev/project-library-global/shared-features/shared-f-022/specification.md) and [[[default:shared-features/shared-f-023/specification]]](C:/dev/project-library-global/shared-features/shared-f-023/specification.md).

## 1. Behaviour

### 1.1 Instance requests

Each is registered with `register_instance_action` (f-071), for client instances and demo apps (f-012 specification 1.3). Audio travels as base64 data with its content type.

| Action | Data | Result | Refusals |
|---|---|---|---|
| `ai_text` | `messages`, at most 60,000 characters in all | `text`, `model`, `input_tokens`, `output_tokens` | `invalid`, `rate_limited`, `capped`, `provider_error` |
| `ai_transcribe` | `audio`, at most 5 MB; `language`, or none for Groq to detect it | `text`, `language` | `invalid`, `file_type`, `file_too_large`, `rate_limited`, `capped`, `provider_error` |
| `ai_speak` | `text`, at most 3,000 characters; `language`; `voice` | `audio` (MP3) | `invalid`, `invalid_voice`, `rate_limited`, `capped`, `provider_error` |

### 1.2 One call

1. `check_rate("gateway:" + the client's reference or the demo app's name, 20, 1 minute)` (f-009), else `rate_limited` (rule 4).
2. The cap, else `capped`: for a client, `clients.ai_spend_month` at or above the hard figure of f-075 `limit_for(client, "ai_spend")`; for a demo app, the day's cost at or above 50 pence.
3. The call to the provider:
   - `ai_text`: Groq chat completions, the model of rule 2, `reasoning_effort` `low`, at most 4,000 output tokens;
   - `ai_transcribe`: Groq transcription, `verbose_json`, whose duration and language are read;
   - `ai_speak`: Polly `SynthesizeSpeech`, neural, with a voice from the table in code of the neural voices of the five languages (f-023 specification 1.8).
4. The cost is added, in one transaction, to the day's `gateway_usage` row and, for a client, to `clients.ai_spend_month`. A call that the provider did not answer costs nothing and counts as a failure. `config` `gateway_health` records it: each success sets `last_success_at`, and each failure adds its time to `failures`, which keeps only the last 15 minutes.
5. A call is checked before it runs and counted after it, so calls already running can pass the limit by their own cost.

### 1.3 Prices

`GATEWAY_PRICES`, in code, holds the US dollar prices, checked at each release: `gpt-oss-120b` $0.33 a million input tokens and $0.71 a million output tokens; `whisper-large-v3` $0.111 an audio hour, at least 10 seconds a call; Polly neural $16 a million characters. `config` `usd_to_gbp` turns dollars into pounds. The task `fetch_usd_rate` runs daily and, when the current month's rate is not yet stored, reads HMRC's monthly USD rate through the UK Trade Tariff API (the source of f-034 `hmrc_monthly`), which is dollars to the pound, and stores one divided by it, with the month. Until the first fetch the rate is 0.745 (f-013's planning rate). A failed fetch keeps the last rate and is retried the next day; after 3 days of a month without its rate it calls `raise_alert(None, "exchange_rate_stale", "action")` (f-073), and the next successful fetch resolves it.

### 1.4 The month and the failures

1. `reset_ai_spend` runs at 00:00 UK time on the 1st and sets every client's `ai_spend_month` to 0.
2. Groq's organisation spend limit answers `blocked_api_access`: the call is `provider_error` and `raise_alert(None, "gateway_blocked", "action")` (f-073).
3. Ten times in `gateway_health` `failures` within 15 minutes call `raise_alert(None, "gateway_errors", "action")`. `check_gateway` runs every 15 minutes and calls `resolve_alert` for each of the two alerts when `last_success_at` is within the last 15 minutes and later than every time in `failures`.
4. `check_gateway` also deletes `gateway_usage` rows over 13 months old and those of exited clients.

### 1.5 Mybizz's own calls

`translate_message(title, body)`, server-only, asks `ai_text`'s model for the French, German, Spanish and Italian versions for f-077 `draft_translations`, and counts the cost under `mybizz`.

### 1.6 The screen

Owner only: **Gateway**, this month's cost in total and by provider, today's cost of each demo app against 50 pence, the failures of the last 24 hours, and the exchange rate with its month. Each client's figure against its limits is on f-075's screen.

## 2. Server functions

| Function | Roles | Inputs | Errors |
|---|---|---|---|
| `get_gateway_usage` | Owner | Month | `not_allowed` |

Server-only: the three actions of 1.1, `translate_message`, and the tasks `reset_ai_spend`, `check_gateway` and `fetch_usd_rate`.

## 3. Data flow

| Table | Read | Written |
|---|---|---|
| `gateway_usage` | The screen, the demo cap, the checks | Each call, `check_gateway` |
| `clients` (f-070): `ai_spend_month` | The cap, f-075 | Each call, `reset_ai_spend` |
| `client_limits` (f-075) | The cap, through `limit_for` | — |
| `config`: `usd_to_gbp` | Each call, the screen | `fetch_usd_rate` |
| `config`: `gateway_health` | `check_gateway`, the screen | Each call |
| Vault (f-002): the Groq key and the Polly keys | Each call | The Mgmt Owner |

## 4. Integrations

| Service | Use | On failure |
|---|---|---|
| Groq | AI text, speech to text | `provider_error`; the instance's page works without it |
| HMRC rates, UK Trade Tariff API | The monthly USD rate | The last rate stays; alert after 3 days |
| Amazon Polly, `eu-west-1` | Spoken answers | `provider_error`; the device's own voice speaks |

## 5. Security

- **Which instance:** only the token decides whose call it is.
- **Keys:** the Groq key and the Polly keys are in Mgmt's Vault; the Polly keys belong to an IAM user whose only permission is `polly:SynthesizeSpeech`. Both are replaced every year (f-074).
- **Content:** no request or answer is written to any table, log or error report.
- **Uploads:** audio is checked by type from its content.
- **Roles:** section 2, checked on the server.

## 6. Text and languages

Mgmt's screen is in English. The gateway returns codes; the instance shows the words in the user's language.

## Links

- **Governs:** [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles).
- **Uses:** [[[default:anvil-docs/external-resources/http-apis/making-http-requests/quickstart]]](C:/dev/project-library-global/anvil-docs/external-resources/http-apis/making-http-requests/quickstart.md) (Groq and Polly calls); [[[default:anvil-docs/data-tables/transactions]]](C:/dev/project-library-global/anvil-docs/data-tables/transactions.md) (spend counting); [[[default:shared-features/shared-f-002/specification]]](C:/dev/project-library-global/shared-features/shared-f-002/specification.md) (Mybizz keys); [[[default:shared-features/shared-f-013/specification]]](C:/dev/project-library-global/shared-features/shared-f-013/specification.md) (plan limits); [[[default:shared-features/shared-f-023/specification]]](C:/dev/project-library-global/shared-features/shared-f-023/specification.md) (AI uses); [[[default:shared-features/shared-f-034/specification]]](C:/dev/project-library-global/shared-features/shared-f-034/specification.md) (currency rate); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/specification.md) (key upkeep); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-077/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-077/specification.md) (notices); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md); [[[default:shared-features/shared-f-012/scope]]](C:/dev/project-library-global/shared-features/shared-f-012/scope.md); [[[default:shared-features/shared-f-009/scope]]](C:/dev/project-library-global/shared-features/shared-f-009/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-075/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-075/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-079/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-079/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-079/mb-5-mgmt-f-079-schema]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-079/mb-5-mgmt-f-079-schema.md).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-079/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-079/tests.md).
- **Topics:** AI and voice; outside services.
