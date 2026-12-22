---
title: "mb-5-mgmt-f-002-a-tests"
updated: "2026-12-22"
doc-id: "mb-3e1ae1af"
---
# mb-5-mgmt-f-002-a — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md). The shared tests of f-002 apply as well, except those of rules this adaptation sets aside.

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-002-a-AT-01 | Mgmt and a client instance | List the keys each holds | The provider keys are in Mgmt's Vault only, apart from the Google calendar client | 1 | SC |
| f-002-a-AT-02 | A new client | Run New client | The management token is in Mgmt's Vault under `client_{reference}_mgmt_bearer_token`; only the event token's hash is stored | 2 | IN |
| f-002-a-AT-03 | Signed in as Staff | Open the Vault | Refused | 3 | SC |
| f-002-a-AT-04 | The Owner | Open a Vault entry | An `activity_log` row records it and nothing is pushed | 4 | LG |
