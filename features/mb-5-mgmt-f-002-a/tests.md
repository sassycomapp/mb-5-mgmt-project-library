---
title: "mb-5-mgmt-f-002-a-tests"
updated: "2026-12-28"
doc-id: "mb-b4a6865e"
type: test
tags: ["security", "testing"]
aliases: ["mb-b4a6865e"]
---
# mb-5-mgmt-f-002-a — Acceptance tests

The tests this adaptation adds to those of `shared-f-002`. Rule numbers are those of this folder's `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-002-a-AT-01 | Mgmt set up; a client instance beside it | List the entry names of Mgmt's Vault; search the instance's settings and code for Mybizz's provider keys | Each provider key of rule 1 is in Mgmt's Vault; the instance holds only the Google calendar client and the Meta app id and configuration id | 1 | SC |
| f-002-a-AT-02 | New client run for reference `cs00042` | Read the entry names of Mgmt's Vault and the client's registry row | The entry `client_cs00042_mgmt_bearer_token` exists; the registry holds only the hash of the event push token | 2 | SC |
| f-002-a-AT-03 | Staff signed in to Mgmt | Try to open the Vault and call each Vault function | Every one is refused | 3 | SC |
| f-002-a-AT-04 | The Owner opens Mgmt's Vault and replaces an entry | Read `activity_log` | One row for the opening and one for the change; neither holds a value | 4 | SC |
| f-002-a-AT-05 | Mgmt set up, with its platform settings entered | List the entry names of Mgmt's Vault | None of the five settings of rule 5 is an entry, and `vault_save` under such a name is refused `unknown_name` | 5 | SC |

## Links

- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-002-a/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-002-a/scope.md) (the adaptation's rules).
- **Varies:** [[[default:shared-features/shared-f-002/tests]]](C:/dev/project-library-global/shared-features/shared-f-002/tests.md).
- **Topics:** security; testing.
