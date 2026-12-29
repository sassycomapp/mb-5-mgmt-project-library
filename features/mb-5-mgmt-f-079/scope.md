---
title: "mb-5-mgmt-f-079-scope"
updated: "2026-12-28"
doc-id: "mb-c16da2a1"
type: feature
tags: ["AI and voice", "outside services"]
aliases: ["mb-c16da2a1"]
---
# mb-5-mgmt-f-079 — Scope

The feature's name and number are in [[[default:docs-platform/project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md).

## Purpose

Mgmt holds Mybizz's Groq and Amazon Polly access and carries every AI and voice call on Mybizz's keys from the client instances and demo apps. It counts each client's spend and stops the calls at the fair-use hard limit. No Mybizz AI or voice key is held in a client instance.

## Parts

f-079 has no parts.

## Rules

1. The gateway carries three kinds of call: AI text, speech to text and spoken answers.
2. AI text runs on Groq `openai/gpt-oss-120b`, speech to text on Groq `whisper-large-v3`, spoken answers on Amazon Polly's neural voices in `eu-west-1`.
3. The gateway keeps no request or answer, neither stored nor logged; it records counts and cost only. Groq's Zero Data Retention and the AWS AI services opt-out policy are on for Mybizz's accounts.
4. A client makes at most 20 calls a minute.
5. A client's calls stop at the AI and voice hard limit of [[[default:adr-global/adr-fair-use-limits]]](C:/dev/project-library-global/adr-global/adr-fair-use-limits.md) until the first day of the next month.
6. Each demo app's calls stop for the day at 50 pence (decision 44).
7. Spend is counted in pence from each provider's US dollar price and the official exchange rate that Mgmt fetches itself.
8. Mybizz's own calls, such as the translation drafts of f-077, are counted as Mybizz's and belong to no client.

## Limits

- The assists, the voice view and the usage rows in the instance are f-022's, f-023's and f-045's.
- The limit, its warning and its emails are f-075's; the alerts are f-073's.
- Mybizz-FDA's AI writing runs on the client's own key and never reaches the gateway.

## Depends on

f-009, f-012, f-022, f-070, f-071, f-073, f-075

## Links

- **Uses:** [[[default:shared-features/shared-f-009/scope]]](C:/dev/project-library-global/shared-features/shared-f-009/scope.md) (personal data); [[[default:shared-features/shared-f-012/scope]]](C:/dev/project-library-global/shared-features/shared-f-012/scope.md) (instance channel); [[[default:shared-features/shared-f-022/scope]]](C:/dev/project-library-global/shared-features/shared-f-022/scope.md) (AI assists); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md) (client registry); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md) (client state); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/scope.md) (alerts); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-075/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-075/scope.md) (fair-use limits); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-077/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-077/scope.md); [[[default:shared-features/shared-f-023/scope]]](C:/dev/project-library-global/shared-features/shared-f-023/scope.md); [[[default:shared-features/shared-f-045/scope]]](C:/dev/project-library-global/shared-features/shared-f-045/scope.md).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-079/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-079/tests.md) (acceptance tests).
- **Topics:** AI and voice; outside services.
