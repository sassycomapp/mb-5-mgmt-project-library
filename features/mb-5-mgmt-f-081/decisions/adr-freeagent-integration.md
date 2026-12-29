---
title: "adr-freeagent-integration"
doc-id: "mb-284cb388"
updated: "2026-12-28"
type: feature
tags: ["business", "outside services"]
aliases: ["mb-284cb388"]
---
# FreeAgent Integration

Status: Accepted

---

## Context

Mybizz-Live Ltd keeps its accounts in FreeAgent, which files its VAT returns, annual accounts and company tax return. FreeAgent calculates every tax and accounts deadline and receives every bank transaction from the Wise account through a bank feed. Mgmt sends the developer the reminders and the daily summary, so it needs FreeAgent's deadlines and figures without the developer copying them across.

FreeAgent's API signs in with OAuth and has no read-only permission: a connection can do anything the approving FreeAgent user can do.

---

## Decision

1. **Mgmt connects to FreeAgent's API through its own FreeAgent user,** created by the developer at the lowest access level that reads the tax timeline (Tax, Accounting and Users). The developer approves the connection once, signed in as that user.

2. **Mgmt only reads.** Mgmt's code calls only read requests on the FreeAgent API. No request that creates, changes or deletes anything in FreeAgent exists in Mgmt.

3. **What Mgmt reads:**

| FreeAgent data | Use in Mgmt |
|---|---|
| Tax timeline | Every tax and accounts deadline, read daily; a reminder to the developer 30 days before each one |
| Corporation Tax returns | The amount due and the filing and payment status |
| Bank transactions of the Wise account | The daily bank feed check: a message to the developer when no Wise transaction has arrived for 7 days |
| Monthly income and costs | The figures in the developer's daily summary |
| Bank feeds | When the Wise feed's consent ends |

4. **Credentials.** The OAuth tokens are stored in Mgmt's Vault and are never shown or logged.

5. **Failure.** When a FreeAgent request fails, or the connection's approval has lapsed, Mgmt sends the developer an immediate message naming the failure and what to do.

6. **Bank feed consent.** FreeAgent's access to the Wise account must be renewed every 90 days. Mgmt reminds the developer 7 days before each 90-day consent ends.

---

## Rationale

1. A separate FreeAgent user for Mgmt limits what a leaked token can reach to that user's access level, and can be removed without affecting the developer's own access.
2. Building only read requests into Mgmt makes "read only" a property of the code, since FreeAgent's API offers no read-only permission.
3. Reading deadlines from FreeAgent keeps one source of truth for every date FreeAgent calculates.
4. A missing bank transaction for 7 days is the earliest sign that the bank feed has stopped and the books are falling behind.

---

## Consequences

- Mgmt carries the FreeAgent connection, the deadline reminders, the bank feed check and the daily figures ([[[default:shared-features/shared-f-012/decisions/adr-mybizz-management-visibility]]](C:/dev/project-library-global/shared-features/shared-f-012/decisions/adr-mybizz-management-visibility.md)).
- The test suite tests the connection against a FreeAgent sandbox company and confirms that no write is made ([[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md)).

---

## Related Documents

- [[[data-mybizz-mgt:business/mybizz-live/adr-company-compliance]]](C:/data-mybizz-mgt/business/mybizz-live/adr-company-compliance.md)
- [[[default:shared-features/shared-f-012/decisions/adr-mybizz-management-visibility]]](C:/dev/project-library-global/shared-features/shared-f-012/decisions/adr-mybizz-management-visibility.md)
- [[[default:shared-features/shared-f-002/specification]]](C:/dev/project-library-global/shared-features/shared-f-002/specification.md)
- [[[default:specifications-global/spec-integration]]](C:/dev/project-library-global/specifications-global/spec-integration.md)

## Links

- **Governs:** [[[default:specifications-global/spec-integration]]](C:/dev/project-library-global/specifications-global/spec-integration.md) (outside service rules).
- **Uses:** [[[default:shared-features/shared-f-002/specification]]](C:/dev/project-library-global/shared-features/shared-f-002/specification.md) (where the key is held); [[[default:shared-features/shared-f-012/decisions/adr-mybizz-management-visibility]]](C:/dev/project-library-global/shared-features/shared-f-012/decisions/adr-mybizz-management-visibility.md) (what Mgmt sees); [[[data-mybizz-mgt:business/mybizz-live/adr-company-compliance]]](C:/data-mybizz-mgt/business/mybizz-live/adr-company-compliance.md) (company compliance); [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md) (tests).
- **Topics:** business; outside services.
