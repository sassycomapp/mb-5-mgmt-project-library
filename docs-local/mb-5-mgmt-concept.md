---
title: "mb-5-mgmt-concept"
updated: "2026-12-28"
doc-id: "mb-63d17505"
type: project
tags: ["business", "hosting"]
aliases: ["mb-63d17505"]
---
# Mybizz Management App (Mgmt) — Concept

**The application that looks after every client instance of every Mybizz product**

---

## Purpose of this document

This document is the concept of `mb-5-mgmt`, the Mybizz management app (Mgmt): what Mgmt is, who uses it, what it does, how it works with each product, and the rules Mgmt never breaks. Every statement in this document is a decision.

Mgmt's features carry the numbers of the suite feature register ([[[default:docs-platform/project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md)). Its own features are scoped in their feature folders, `features/mb-5-mgmt-f-nnn/`; the shared features it uses itself are in its column of the register; what each product's client instance gives Mgmt is stated in the `scope.md` of the global feature that gives it.

---

## 1. What Mgmt Is

Mgmt is App 5 of the five-app structure ([[[default:specifications-global/spec-five-app-architecture-model]]](C:/dev/project-library-global/specifications-global/spec-five-app-architecture-model.md)): one Anvil application, its own project, with the slug `mb-5-mgmt`, managing every client of every Mybizz product. Mgmt is not sold. It is Mybizz's own operating tool.

Mgmt creates, releases to, resizes, suspends and removes client instances; watches their health; bills every paying client through Paddle; carries Mybizz's AI and voice to the instances; receives support tickets; and tells the developer what happened and what needs a decision.

**Promise:** one person runs every client instance of every product without watching a supplier console.

---

## 2. The Problem Mgmt Solves

- Mybizz is run by one person. Up to a hundred and more client instances, each with its own container, database, domain, backups and keys, cannot be watched by hand.
- Every recurring operation (releases, resizing, backup checks, renewals, failed payments, fair-use limits, certificate and key expiry, company deadlines) must happen on time without the developer starting it.
- The developer needs one place that shows the state of every client and one daily summary, with an immediate message only for what needs a decision.
- Each product needs a test client instance before it has any client, and its registration must stay closed until the developer opens it.

---

## 3. Who Uses Mgmt

- **The developer, David,** holds the Owner role in Mgmt and is its only user until the part-time support person starts (at client 20, f-081).
- **The part-time support person** holds the Staff role: support tickets and health monitoring only; no billing, server, key or suspension action.
- **No client ever signs in to Mgmt.** A client meets Mgmt only through its own instance: the Help button, the Plan and billing page, platform notifications and the emails Mgmt sends.

---

## 4. Parties

| Party | Role toward Mgmt |
|---|---|
| Mybizz | Owns and runs Mgmt; Mybizz-Live Ltd is the legal party (`mybizz-live-business-plan.md` in `data-mybizz-mgt`) |
| Client | A business subscribing to a Mybizz product; Mgmt holds its registry record and manages its instance |
| Owner | The client's top role; receives Mgmt's emails about the client's plan, limits and instance |
| Paddle | Sells every subscription and notifies Mgmt of every billing event |
| Hetzner | Application servers, one Hetzner project per product |
| GitHub | Holds the release images and the signed package of the provisioning runner |
| Ubicloud | The database service holding every client's database |
| Cloudflare | Mybizz's own R2 bucket; each client's R2 bucket and DNS, in the client's own account |
| Amazon | SES email for every instance; Polly voices |
| Groq | Speech-to-text and AI writing on Mybizz's keys |
| FreeAgent | Mybizz-Live Ltd's accounts, read by Mgmt |
| UptimeRobot | Checks Mgmt's status endpoint |

---

## 5. Hard Rules

1. **Never multi-tenant.** Mgmt manages client instances from outside them. One application and one database per client, always.
2. **No client's core work depends on Mgmt.** If Mgmt stops, every instance keeps working. Only what passes through Mgmt waits: AI and voice on Mybizz's keys (each instance falls back as f-022 and suite design section 5.2 set out), incoming WhatsApp messages (Meta sends them again), new WhatsApp and Google Calendar connections, Help messages (kept in the instance and sent later), plan changes, the Paddle portal link and domain record requests.
3. **Instances never depend on Mgmt in code, and Mgmt never depends on them.** They talk only through the bearer-token endpoints, the event push and the heartbeat of f-012.
4. **One token per client.** A compromised instance reaches nothing of any other client.
5. **Paddle belongs to Mgmt alone.** No product application uses Paddle.
6. **Mybizz's AI and voice keys stay in Mgmt.** No Mybizz AI or voice key is held in a client instance (f-079).
7. **FreeAgent is read only.** Mgmt holds no request that creates, changes or deletes anything in FreeAgent.
8. **Mgmt never reduces a size.** Every automatic resize raises; a reduction is the developer's decision.
9. **No client business data.** Mgmt holds the client's registry record, the legally retained records and encrypted copies of the instance's settings file, never the client's customers, bookings, orders or messages.
10. **Every automatic action is recorded** in Mgmt's audit record and reported to the developer.
11. **Only Mgmt creates, moves, rolls back or removes a client instance,** the test client instance included (f-071).
12. **Only the developer opens a product's registration.** It is closed until then, and no release opens it (f-003).
13. **Only signed software runs on a server:** the release images (f-072) and the provisioning runner (f-074).

---

## 6. The Features

### 6.1 Mgmt's own features

| No. | Feature | Folder |
|---|---|---|
| f-070 | Client registry and Mybizz's records | `mb-5-mgmt-f-070` |
| f-071 | Client lifecycle: new client, suspension, removal and exit | `mb-5-mgmt-f-071` |
| f-072 | Releases | `mb-5-mgmt-f-072` |
| f-073 | Health monitoring and the status endpoint | `mb-5-mgmt-f-073` |
| f-074 | Servers, capacity and platform access keys | `mb-5-mgmt-f-074` |
| f-075 | Fair-use limits | `mb-5-mgmt-f-075` |
| f-076 | Subscription billing and referrals by Paddle | `mb-5-mgmt-f-076` |
| f-077 | Platform notifications and settings pushed to instances | `mb-5-mgmt-f-077` |
| f-078 | Support tickets and feedback | `mb-5-mgmt-f-078` |
| f-079 | AI and voice gateway | `mb-5-mgmt-f-079` |
| f-080 | Audit record, incident record and messages to the developer | `mb-5-mgmt-f-080` |
| f-081 | Company operations | `mb-5-mgmt-f-081` |

### 6.2 Shared features Mgmt uses itself

Which shared features Mgmt builds into itself, and which it adapts, are in its column of the register. Mgmt's adaptations are in `features/mb-5-mgmt-f-nnn-a/`.

---

## 7. How Mgmt Works With Each Product

### 7.1 One interface for every product

Every client instance of every product gives Mgmt the same things, through the same global features:

| Global feature | What the instance gives Mgmt |
|---|---|
| f-001 | The first Owner account created at New client; the latest team member sign-in in the heartbeat; adapted in `mb-5-mgmt-f-001-a` |
| f-002 | Each client's platform credentials, created and replaced by Mgmt; every Vault event of a client instance; Mgmt's own Vault, adapted in `mb-5-mgmt-f-002-a` |
| f-003 | Registration with the client reference number, which the developer opens and closes for each product; the onboarding record for Mgmt's amendment log |
| f-004 | Mgmt's address and the settings Mgmt sets for every instance |
| f-007 | Every support ticket and piece of feedback from the Help button |
| f-008 | The nightly copy in the client's R2 bucket, the restore drill, the exit handover |
| f-009 | Error-threshold and background-task failure events |
| f-011 | The provisioning runner on every application server |
| f-012 | The management endpoints, the event push and the heartbeat |
| f-013 | The Plan and billing page fed by Mgmt; the suspended state |
| f-018 | The SES tenant Mgmt sets up; bounce and complaint rates |
| f-022 | Every AI and voice call on Mybizz's keys, through Mgmt's gateway |

Each rule is stated in that feature's `scope.md`, under Rules.

### 7.2 Differences by product

| Product | What differs for Mgmt |
|---|---|
| `mb-1-fda` | Monthly plan only; no referrals; no Enterprise plan. AI writing runs on the client's own OpenRouter key and never through Mgmt; speech-to-text and Polly voices run through Mgmt's gateway |
| `mb-2-subs`, `mb-3-cs`, `mb-4-ecom` | Monthly and annual plans; referrals; the Enterprise plan on a dedicated server; AI writing, speech-to-text and Polly voices through Mgmt's gateway |

Each product has its own release image and its own Hetzner project, so Mgmt holds one Hetzner API key per product and releases each product separately.

---

## 8. What Mgmt Is Not

- Not sold, and not a product feature of any client.
- Not a shared hub for clients' work: no client's bookings, sales, email or website pass through Mgmt.
- Not a helpdesk product: support tickets are Mybizz's own.
- Not a place for client business data (hard rule 9).

---

## 9. Architectural Parameters

- Mgmt runs on Mybizz's Anvil Business account, as Apps 1, 2 and 3 do ([[[default:specifications-global/spec-client-instance-hosting]]](C:/dev/project-library-global/specifications-global/spec-client-instance-hosting.md)).
- Mgmt reaches client instances through f-012's endpoints and each provisioning runner calls Mgmt for its work ([[[default:shared-features/shared-f-012/decisions/adr-mybizz-management-visibility]]](C:/dev/project-library-global/shared-features/shared-f-012/decisions/adr-mybizz-management-visibility.md)).
- The provisioning runner, the server's start-up script and the Caddy settings are kept in their own repository, `mb-5-mgmt-deploy`, beside `mb-5-mgmt` and `mb-5-mgmt-project-library`. Its workflow publishes them as one signed package, and each server checks the signature before it installs (f-074).
- A client is `paying`, `test` or `own`. The developer makes the last two by hand; they are never billed (f-070).
- Mgmt's design follows `m3-custom-theme`, as every Mybizz application does.

---

## 10. How Mgmt Is Built

1. Mgmt's features are scoped in full after the shared features they depend on, in stage 4 of `planned-work/scoping-operation.md` in `project-library-global`.
2. Mgmt enters PDLF at Step 8, entry point `create-management-app`, once the four products are built and audited (suite design section 3, stage 6), and is built before the first client is onboarded.

---

## 11. Risks and How Mgmt Answers Them

| Risk | Answer |
|---|---|
| Mgmt itself stops, so nothing is noticed | Mgmt's status endpoint is checked by UptimeRobot every 5 minutes, which emails the developer (f-073) |
| Mgmt's database is lost | Mgmt copies its own records daily to Mybizz's own R2 bucket (f-070) |
| One client instance is compromised | One token per client; Mybizz's AI and voice keys are never in an instance (hard rules 4 and 6) |
| A platform access key leaks or expires | Each key is scoped to one purpose, held in Mgmt's Vault, and its expiry is warned 14 days ahead (f-074) |
| Someone alters the software of the servers | Each server installs only a package signed by the workflow of `mb-5-mgmt-deploy`, for the version the developer named (f-074) |
| The gateway stops | AI and voice fall back in each instance; no core work depends on them (hard rule 2) |

---

*End of `mb-5-mgmt-concept`*

## Links

- **Governs:** [[[default:shared-features/shared-f-012/decisions/adr-mybizz-management-visibility]]](C:/dev/project-library-global/shared-features/shared-f-012/decisions/adr-mybizz-management-visibility.md) (what Mybizz sees).
- **Uses:** [[[default:docs-platform/project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md) (feature numbers); [[[default:specifications-global/spec-five-app-architecture-model]]](C:/dev/project-library-global/specifications-global/spec-five-app-architecture-model.md) (the five apps); [[[default:specifications-global/spec-client-instance-hosting]]](C:/dev/project-library-global/specifications-global/spec-client-instance-hosting.md) (client instances); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md) (client registry); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md) (provisioning); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-072/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-072/scope.md) (releases); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/scope.md) (monitoring); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/scope.md) (servers); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-075/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-075/scope.md) (fair use); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-076/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-076/scope.md) (billing); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-077/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-077/scope.md) (notifications); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-078/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-078/scope.md) (tickets); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-079/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-079/scope.md) (AI gateway); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/scope.md) (audit); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-081/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-081/scope.md) (company deadlines).
- **Topics:** business; hosting.
