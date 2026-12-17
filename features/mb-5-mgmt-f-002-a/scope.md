---
title: "mb-5-mgmt-f-002-a-scope"
updated: "2026-12-17"
doc-id: "mb-aeeee9d8"
---
# mb-5-mgmt-f-002-a — Scope

Mgmt's adaptation of [[[default:project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/project-suite-scope/mybizz-feature-register.md) f-002, whose design is in `project-library-global/shared-features/shared-f-002/`.

## Rules

1. Mgmt's Vault holds Mybizz's own provider keys: Paddle, Hetzner, Ubicloud, Cloudflare, Amazon (SES and Polly), Groq, FreeAgent and UptimeRobot, and each application server's Uplink key. No client instance holds any of them.
2. Mgmt's Vault also holds each client's management bearer token and event push token, the copies Mgmt checks against when an instance calls it, written by Mgmt itself as `instance` entries at New client and at each yearly replacement. Their registered names are `client_{reference}_mgmt_bearer_token` and `client_{reference}_event_push_token`, with the client's reference number.
3. Only the Owner opens Mgmt's Vault. The Staff role (the support person) never sees or uses a key.
4. Every Vault event is written to Mgmt's `activity_log` (`mb-5-mgmt-f-001-a`).

## Limits

- Mgmt pushes no Vault event to itself: rule 10's push to Mgmt does not arise.
- Mgmt has no platform credentials of its own from another Mybizz app: rules 2 and 18 do not arise for Mgmt itself.
