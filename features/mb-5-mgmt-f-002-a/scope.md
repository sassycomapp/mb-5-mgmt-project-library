---
title: "mb-5-mgmt-f-002-a-scope"
updated: "2026-12-17"
doc-id: "mb-aeeee9d8"
---
# mb-5-mgmt-f-002-a — Scope

Mgmt's adaptation of [[[default:project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/project-suite-scope/mybizz-feature-register.md) f-002, whose design is in `project-library-global/shared-features/shared-f-002/`.

## Rules

1. Mgmt's Vault holds Mybizz's own provider keys: Paddle, Hetzner, Ubicloud, Cloudflare, Amazon (SES and Polly), Groq, FreeAgent and UptimeRobot. No client instance holds any of them.
2. Mgmt's Vault also holds each client's management bearer token and event push token, the copies Mgmt checks against when an instance calls it.
3. Only the Owner opens Mgmt's Vault. The Staff role (the support person) never sees or uses a key.
4. Every Vault access is written to Mgmt's audit record (f-080).
