---
title: "mb-5-mgmt-f-001-a-scope"
updated: "2026-12-28"
doc-id: "mb-f5900df1"
type: feature
tags: ["access and roles"]
aliases: ["mb-f5900df1"]
---
# mb-5-mgmt-f-001-a — Scope

Mgmt's additions to f-001. The shared feature is in [[[default:shared-features/shared-f-001/scope]]](C:/dev/project-library-global/shared-features/shared-f-001/scope.md); its rules for a client instance (rules 6.1, 22 and 23, and rule 19's report to Mgmt) do not arise in Mgmt.

## Purpose

Mgmt is not a client instance: no Mgmt creates it, and it has no client R2 bucket. This adaptation says how Mgmt's own first account is made, which roles Mgmt uses, and where Mgmt's audit rows go.

## Rules

1. Mgmt's Owner account, held by the developer, is created when Mgmt is first set up, from the set-password link of shared rule 7.
2. Mgmt's audit record (f-080) is f-001's `activity_log`. Mgmt's automatic actions are written with actor `system`; f-080 adds the incident timeline and the messages to the developer.
3. Mgmt's audit rows stay in Mgmt's own database for the audit log period of [[[default:specifications-global/spec-regulatory-compliance-baseline]]](C:/dev/project-library-global/specifications-global/spec-regulatory-compliance-baseline.md), and are copied with Mgmt's records daily to Mybizz's own R2 bucket (f-070).

## Limits

- Mgmt uses the Owner and Staff roles only: no Manager, Admin or Customer accounts. Shared rule 19's report to Mgmt does not arise in Mgmt.

## Depends on

f-070, f-080.

## Links

- **Uses:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md) (the registry); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/scope.md) (audit record).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-001-a/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-001-a/tests.md) (acceptance tests).
- **Varies:** [[[default:shared-features/shared-f-001/scope]]](C:/dev/project-library-global/shared-features/shared-f-001/scope.md).
- **Topics:** access and roles.
