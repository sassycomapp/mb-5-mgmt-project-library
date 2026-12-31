---
title: "AGENTS"
doc-id: "mb-93a59662"
updated: "2026-12-31"
---
# AGENTS.md — mb-5-mgmt project library

This file adds the rules for this project library. The global rules in `~/.claude/CLAUDE.md` and `C:\mybizz\mybizz-os-docs\os-reference-docs\projects-reference.md` apply in full.

## What this library is

The project library of Mgmt (`mb-5-mgmt`), the Mybizz management app, with which Mybizz manages every client instance of every product. Mgmt is not sold. It holds every document, decision and PDLF record of the project. It holds no application code. It is a public repository. Its folders and main documents are listed in `mb-5-mgmt-project-library-readme.md`.

- `mb-5-mgmt`, App 5, the Anvil app: one app, its own project, managing every client of every project: provisioning, health monitoring, billing automation and release distribution (`spec-five-app-architecture-model.md` in `project-library-global`).
- App 4, each client's own instance, is created by Mgmt's New client action from a project's release image. It runs on a Mybizz Hetzner application server, with its own database in Mybizz's Ubicloud service.
- The four products are `mb-1-fda`, `mb-2-subs`, `mb-3-cs` and `mb-4-ecom`. Mgmt shares no code or design with them; it works with each product only through the interfaces their global designs define in `project-library-global`.
- The order in which Mgmt is scoped and built is in `mybizz-suite-design.md`, section 3, in `project-library-global`.

## Rules

1. **`anvil.yaml` is changed only by the `anvil-yaml` skill.** David then checks the listed changes and resolves the schema in Anvil.
2. **Code and documents are never mixed.** Documents go here. Code goes in `mb-5-mgmt`, and only during building.
3. **No application is ever multi-tenant.** Mgmt manages client instances from outside them. One app and one database per client, always.
4. **Only this project's own repositories are saved in a run.** In a PDLF run the Orchestrator saves them with `pdlf-commit.sh`, and in no other way. David saves everything else with `commit-all.sh`; App 2 and release tags are David's. A PDLF run closes each step itself and stops for David at its planned stops.
5. **Only the Librarian searches.** The Librarian looks first in the project's saved Librarian files, `pdlf-outputs\{step}\librarian\` of every step, then in the catalogue, then in GBrain with `search`. In a PDLF task the worker and the QC work from the Librarian's files, the job sheet and the documents the job sheet names under `full` (`spec-execution-discipline`).
6. **Write with approval.** David's word to start or continue a PDLF run is the permission up to the next planned stop. Outside a run, one approval covers a whole named list of files until that work is done. A removal is always asked separately. Auto mode is never used.
7. **Nothing secret is committed.** This repository is public. No key, password, token, client data or Paddle account detail is ever written here.
8. **Every document goes in its folder.** `mb-5-mgmt-project-library-readme.md` says what belongs in each. A document with no folder goes in `wip\` until it has one.
9. **A skill's output goes to the skill's own place.** Inside a PDLF step, a copy also goes to `pdlf-outputs\{step}\`. Outside a PDLF step, a skill's report goes to `reports-local\{family}\`.
10. **Reference material is never committed.** A reference platform's source and reference material stay in `reference-platform-local\`, which git ignores.
11. **A global feature is built from its one design.** The project's own features, and its adaptations of shared features, each have one folder in `features\` ([[[default:docs-standard-global/docstd-feature-organisation]]](C:/dev/project-library-global/docs-standard-global/docstd-feature-organisation.md); `projects-learnings.md`, L13): `mb-5-mgmt-f-nnn\` for a project feature, `mb-5-mgmt-f-nnn-a\` for an adaptation, holding only what the project adds. An `adr-local` records only a decision about the project as a whole.
12. **One home for every fact.** Product, brand and build facts live only in this library. Business and marketing documents live only in `data-mybizz-mgt`, in `business\` and `marketing\`. A document that needs a fact from the other side links to the fact's source document as `[[source-id:page-name]]` and never restates it. Finished marketing material, such as a post or an outreach message, is the one exception: it is written from the source when it is made and is never used as a source.
13. **The design system records choices, never values.** Every colour, font, size, spacing, shape and motion value lives in `m3-custom-theme` (`--m3x-*` tokens, colour roles, type roles). `docs-local\DESIGN.md` names choices with the theme's tokens; it never states a value. Using an Anvil canonical built-in component (`ColumnPanel`, `FlowPanel`, `GridPanel`, `LinearPanel`, `DataGrid`, `RepeatingPanel`, `Timer`, `Spacer`) where the theme has no component is not a departure and is never recorded as one.
14. **Paddle belongs to Mgmt alone.** Mybizz's own billing of its clients runs through Paddle in Mgmt. No product app uses Paddle.
15. **The project's hard rules apply.** They are in section 5 of [[[mb-5-mgmt-project-library:docs-local/mb-5-mgmt-concept]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/docs-local/mb-5-mgmt-concept.md).

## Vocabulary

- Use every domain term exactly as `project-library-global\specifications-global\GLOSSARY.md` defines it, never a synonym.
- Client = a business subscribing to Mybizz. Owner = the client's top role. "User" names a signed-in person; name the role where one role is meant.
- "Team member" for the whole team; Staff is one role.

## Where things go

| What | Where |
|---|---|
| Planned work, one file per task | `planned-work\` |
| The concept and other documents about the project as a whole | `docs-local\` |
| The domain glossary | `docs-local\GLOSSARY.md` |
| A run's design doc, test plan, access matrix and threat model | `docs-local\design\{run}\`, where `{run}` is `mgmt` or the feature's short name |
| Research on a reference platform | `docs-local\reference-platform-research.md` |
| The design system | `docs-local\DESIGN.md` |
| Standard documents | `docs-standard-local\` |
| Features and adaptations, one folder each | `features\` |
| Screen requirements | the feature folder's `screens.md`, written by PDLF Step 22 (`docstd-feature-organisation`) |
| Specifications about the project as a whole | `specifications-local\` |
| Decisions about the project as a whole | `adr-local\adr-{kebab-case-name}.md` |
| Feature tickets | `pdlf-tickets\{run}\{ticket-slug}.md` |
| Everything a PDLF step produces | `pdlf-outputs\{step}\`, named `mb-5-mgmt-{step}-{run}-{name}` |
| Reports from skills outside PDLF | `reports-local\{family}\{skill}-{topic}-{yyyy-mm-dd}.md` |
| Session pages | `sessions\{yyyy-mm-dd}-{short-slug}.md` |

## Agent skills

PDLF Step 11 sets up these skills and writes their files in `docs\agents\`. The rules below apply now.

### Issue tracker

Tickets are local markdown files in `pdlf-tickets\`.

### Triage labels

The five standard labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`.

### Domain docs

Single context: the glossary is `docs-local\GLOSSARY.md` and the decisions are in `adr-local\`; a decision about one feature is in that feature's `decisions\`.
