---
title: "mb-5-mgmt-f-002-a-scope"
updated: "2026-12-28"
doc-id: "mb-aeeee9d8"
type: feature
tags: ["security"]
aliases: ["mb-aeeee9d8"]
---
# mb-5-mgmt-f-002-a — Scope

Mgmt's adaptation of [[[default:docs-platform/project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md) f-002, whose design is in `project-library-global/shared-features/shared-f-002/`.

## Rules

1. Mgmt's Vault holds Mybizz's own provider keys: Paddle, Hetzner, Ubicloud, Cloudflare, Amazon (SES and Polly), Groq, FreeAgent, UptimeRobot, the Google calendar client and the Meta app. A client instance holds none of them except the Google calendar client and the Meta app id and configuration id, as platform credentials (`mb-5-mgmt` f-074).
2. Mgmt's Vault also holds each client's management bearer token, which Mgmt sends when it calls the instance, written by Mgmt itself as an `instance` entry at New client and at each yearly replacement, under the registered name `client_{reference}_mgmt_bearer_token`, with the client's reference number. Mgmt keeps only the SHA-256 hash of each client's event push token, in its client registry, because Mgmt only checks that token ([[[default:shared-features/shared-f-012/scope]]](C:/dev/project-library-global/shared-features/shared-f-012/scope.md) rule 6).
3. Only the Owner opens Mgmt's Vault. The Staff role (the support person) never sees or uses a key.
4. Every Vault event is written to Mgmt's `activity_log` (`mb-5-mgmt-f-001-a`).
5. Mgmt's Vault holds secret values only. The backup public key, the developer's SSH public key and addresses, and the address and name of Mybizz's own R2 bucket are settings of `mb-5-mgmt` f-074, not Vault entries.

## Limits

- Mgmt pushes no Vault event to itself: rule 10's push to Mgmt does not arise.
- Mgmt has no platform credentials of its own from another Mybizz app: rules 2 and 18 do not arise for Mgmt itself.

## Links

- **Uses:** [[[default:shared-features/shared-f-012/scope]]](C:/dev/project-library-global/shared-features/shared-f-012/scope.md) (keys sent to instances); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/scope.md).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-002-a/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-002-a/tests.md) (acceptance tests).
- **Varies:** [[[default:shared-features/shared-f-002/scope]]](C:/dev/project-library-global/shared-features/shared-f-002/scope.md).
- **Topics:** security.
