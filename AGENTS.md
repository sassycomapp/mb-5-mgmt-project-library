---
title: "AGENTS"
updated: "2026-12-23"
doc-id: "mb-93a59662"
---
# AGENTS.md — mb-5-mgmt project library

This file adds the rules for this project library. The global rules in `~/.claude/CLAUDE.md` and `C:\mybizz\mybizz-os-docs\os-reference-docs\projects-reference.md` apply in full.

## What this library is

The project library of `mb-5-mgmt`, the Mybizz management app (`spec-five-app-architecture-model.md` in `project-library-global`). It holds every document, decision and planned task for Mgmt. It holds no application code. It is a public repository.

- `mb-5-mgmt`, the Anvil app: one app, its own project, managing every client of every project: provisioning, health monitoring, billing automation and release distribution.
- App 4, each client's own instance, is created by Mgmt's New client action from a project's release image. It runs on a Mybizz Hetzner application server, with its own database in Mybizz's Ubicloud service.
- The four products are `mb-1-fda`, `mb-2-subs`, `mb-3-cs` and `mb-4-ecom`. Mgmt shares no code or design with them; it works with each product only through the interfaces their global designs define in `project-library-global`.
- The order in which Mgmt is scoped and built is in `mybizz-suite-design.md`, section 3, in `project-library-global`.

## Rules

1. **`anvil.yaml` is changed only by the `anvil-yaml` skill.** David then checks the listed changes and resolves the schema in Anvil.
2. **Code and documents are never mixed.** Documents go here. Code goes in `mb-5-mgmt`, and only during building, with David's permission each time.
3. **No application is ever multi-tenant.** Mgmt manages client instances from outside them. One app and one database per client, always.
4. **Paddle belongs to Mgmt alone.** Mybizz's own billing of its clients runs through Paddle in Mgmt. No product app uses Paddle.
5. **The agent never commits or pushes.** David commits this library with `commit-all.sh`, and the `mb-5-mgmt` app folder inside that folder (`projects-learnings.md`, L6).
6. **Search, read, apply.** Search GBrain first, then read the actual file each result points to before applying it.
7. **Read freely, write with approval.** The agent writes only with David's approval.
8. **Nothing secret is committed.** This repository is public. No key, password, token, client data or Paddle account detail is ever written here.
9. **Every document goes in its folder.** The folders and what belongs in each are listed under Standard folders in [[[pdlf:app-factory/phase-b-discover-and-define/b11-config|Step 11 Configuration]]](C:/pdlf/app-factory/phase-b-discover-and-define/b11-config.md).
10. **A global feature is built from its one design.** Mgmt's own features, and its adaptations of shared features, each have one folder in `features\` ([[[default:docs-standard-global/docstd-feature-organisation]]](C:/dev/project-library-global/docs-standard-global/docstd-feature-organisation.md); `projects-learnings.md`, L13): `mb-5-mgmt-f-nnn\` for a Mgmt feature, `mb-5-mgmt-f-nnn-a\` for an adaptation, holding only what Mgmt adds. An `adr-local` records only a decision about Mgmt as a whole.
11. **One home for every fact.** Product and build facts of Mgmt live only in this library. Business documents live only in `data-mybizz-mgt\business\`. A document that needs a fact from the other side links to its source document as `[[source-id:page-name]]` and never restates it.
12. **The design system records choices, never values.** Every colour, font, size, spacing, shape and motion value lives in `m3-custom-theme`.

## Vocabulary

- Use every domain term exactly as `project-library-global\specifications-global\GLOSSARY.md` defines it, never a synonym.
- Client = a business subscribing to Mybizz. Owner = the client's top role. Name the role where one role is meant.

## Where things go

| What | Where |
|---|---|
| Planned work, one file per task | `planned-work\` |
| Mgmt's features and adaptations, one folder each | `features\` |
| Mgmt's concept and documents about Mgmt as a whole | `docs-local\` |
| Specifications about Mgmt as a whole | `specifications-local\` |
| Decisions about Mgmt as a whole | `adr-local\adr-{kebab-case-name}.md` |
| Everything a PDLF step produces | `pdlf-outputs\{step}\`, named `mb-5-mgmt-{step}-{run}-{name}` |
| Reports from skills outside PDLF | `reports-local\{family}\{skill}-{topic}-{yyyy-mm-dd}.md` |
