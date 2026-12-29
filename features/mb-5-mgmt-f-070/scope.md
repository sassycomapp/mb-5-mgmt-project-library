---
title: "mb-5-mgmt-f-070-scope"
updated: "2026-12-28"
doc-id: "mb-1f182489"
type: feature
tags: ["business", "database"]
aliases: ["mb-1f182489"]
---
# mb-5-mgmt-f-070 — Scope

The feature's name and number are in [[[default:docs-platform/project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md).

## Purpose

Mgmt keeps one registry record for every client of every product, the one place that says who the client is, where its instance runs and how it stands; an append-only amendment log of every change to it; the records Mybizz must keep after a client leaves; and a daily copy of all of Mgmt's records in Mybizz's own R2 bucket. It also makes the clients that pay nothing: the test clients and Mybizz's own.

## Parts

- .1 The client registry
- .2 The amendment log and retained records
- .3 The daily copy

## Rules

### f-070.1 The client registry

1. Every client has one registry record, created when its first payment is confirmed (f-003, f-013) or, for a client that pays nothing, by rule 10, and holding its client reference number, product, business name, country, Owners' emails, instance name, domain and address, the hash of its event push token, its state, its plan and billing position, its referral, its fixed onboarding values, its latest heartbeat figures and its WhatsApp ids.
2. The client reference number is issued once, in the form `{product code}{five digits}` (for example `cs00042`), numbered per product, and is never reused.
3. The management bearer token is never in the registry; it is in Mgmt's Vault (`mb-5-mgmt-f-002-a`). The registry holds only the SHA-256 hash of the event push token, by which Mgmt knows the instance (f-012 rule 6).
4. Each field is written only by the feature that owns it: billing by f-076, the lifecycle by f-071, heartbeats by f-073, WhatsApp ids by f-074, the Owners' emails, business name and fixed onboarding values by the instance's events (f-001, f-003, f-004, f-026, f-034).
5. The Owner of Mgmt sees and searches every record; Staff sees each client's identity, state and health, never its billing, Paddle or referral fields.

### f-070.2 The amendment log and retained records

6. Every change to a registry record, except a heartbeat's figures, writes one amendment log row in the same transaction: what changed, from what to what, the source and the time. No one can change or delete a log row.
7. After a client's exit, its registry record, amendment log, referrals and billing record (`client_billing`, f-076) are kept 10 years, Mybizz's one period for transaction records (decision 34), and are then deleted together; nothing else about the client is kept.

### f-070.3 The daily copy

8. Every day Mgmt writes a copy of all its tables, except the Vault, to Mybizz's own R2 bucket, keeps 35 days of copies, and tells the developer when a copy fails.
9. A copy can be read back only into an empty Mgmt, by the Owner with a fresh second factor.

### Clients that pay nothing (f-070.1)

10. Every client is of one kind, fixed when its record is made: `paying`, `test` (a test client instance of a product) or `own` (Mybizz's own use of a product, such as its front desk). No function changes a client's kind.
11. Only the Mgmt Owner, with a fresh second factor, makes a `test` or `own` client. Mgmt audits it and messages the developer. The details pass the same checks as a registration, whether or not the product's registration is open (f-003), and New client then runs as for every client.
12. A `test` or `own` client has no Paddle customer, subscription, plan or referral. Billing, `reconcile_billing`, the payment steps and the count of paying clients leave it out. Releases, health checks, backups, fair-use limits and the database stages treat it like every other client.
13. Before the product's first completed release, only a `test` client can be made (f-072).

## Limits

- No client business data: no customer, booking, order or message of a client (concept rule 9).
- Removing a `test` or `own` client is f-071's. Naming the test client instance of a product's releases is f-072's.
- The `referrals` table is f-076's; the Vault is `mb-5-mgmt-f-002-a`'s; the audit record of Mgmt's actions is f-080's.

## Depends on

- f-001 the Owners' emails; f-002 Mgmt's Vault; f-003 registration and fixed confirmations; f-004 business name; f-012 events and heartbeats; f-013 billing; f-026 the legal acknowledgement; f-034 the fixed tax country and currency; f-046 WhatsApp ids; Mgmt's f-071, f-072, f-073, f-074, f-076, f-080.

## Links

- **Uses:** [[[default:shared-features/shared-f-001/scope]]](C:/dev/project-library-global/shared-features/shared-f-001/scope.md) (the Owners emails); [[[default:shared-features/shared-f-002/scope]]](C:/dev/project-library-global/shared-features/shared-f-002/scope.md) (Mgmt Vault); [[[default:shared-features/shared-f-003/scope]]](C:/dev/project-library-global/shared-features/shared-f-003/scope.md) (registration and confirmations); [[[default:shared-features/shared-f-004/scope]]](C:/dev/project-library-global/shared-features/shared-f-004/scope.md) (business name); [[[default:shared-features/shared-f-012/scope]]](C:/dev/project-library-global/shared-features/shared-f-012/scope.md) (events and heartbeats); [[[default:shared-features/shared-f-013/scope]]](C:/dev/project-library-global/shared-features/shared-f-013/scope.md) (billing); [[[default:shared-features/shared-f-026/scope]]](C:/dev/project-library-global/shared-features/shared-f-026/scope.md) (legal acknowledgement); [[[default:shared-features/shared-f-034/scope]]](C:/dev/project-library-global/shared-features/shared-f-034/scope.md) (fixed tax country and currency); [[[default:shared-features/shared-f-046/scope]]](C:/dev/project-library-global/shared-features/shared-f-046/scope.md) (WhatsApp ids); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md) (provisioning); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-072/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-072/scope.md) (releases); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/scope.md) (monitoring); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/scope.md) (servers); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-076/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-076/scope.md) (billing state); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/scope.md) (audit and messages).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/tests.md) (acceptance tests).
- **Topics:** business; database.
