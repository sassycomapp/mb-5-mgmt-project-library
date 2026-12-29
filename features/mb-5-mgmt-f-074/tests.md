---
title: "mb-5-mgmt-f-074-tests"
updated: "2026-12-28"
doc-id: "mb-02d05293"
type: test
tags: ["hosting", "testing"]
aliases: ["mb-02d05293"]
---
# mb-5-mgmt-f-074 — Tests

Groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-074-AT-01 | Two joined servers | Server A asks for work with its token, and reads server B's job by id | It receives only its own job; B's is refused; a wrong token returns 401 | 1, 2 | SC |
| f-074-AT-02 | A job with a secret argument | It completes | `secret_args` is empty and no secret is in the row or any log | 3, 4 | SC |
| f-074-AT-03 | A joined server | Use its one-time token again, and call the metadata service from a container | Both refused | 2, 5 | SC |
| f-074-AT-04 | A project with 3 free places | A New client takes one | A server is being added and the client is placed without waiting | 6 | LG |
| f-074-AT-05 | A 1 GiB container at 85% on a full server | The server report | It moves at 2 GiB to a server with room, database and domain unchanged, developer messaged | 7, 8 | LG |
| f-074-AT-06 | A move whose new container fails its health check | Run the move | The old container was stopped before the new one ran; the new one is removed and the old one serves again | 8 | IN |
| f-074-AT-07 | A server with two clients, switched off | Rebuild server with the backup key | Both clients answer on the new server; the key is in no row or log | 9 | IN |
| f-074-AT-08 | A client on a shared server | Request and schedule the Enterprise move, then the move back | Dedicated server and test copy made, then removed; data unchanged | 10 | IN |
| f-074-AT-09 | 59 active clients | One more activates | A stage is scheduled for Sunday 06:00 UK and messaged; losing clients later changes nothing | 11 | LG |
| f-074-AT-10 | The test client's nightly copy | Run Rebuild into a new service | The client is restored, row counts match, and its Owners are emailed in its language | 12 | LG |
| f-074-AT-11 | A key set 351 days ago | The daily task; then Replaced with a wrong key | An action alert; the dates are unchanged | 13 | LG |
| f-074-AT-12 | A calendar connection | Send the callback a changed instance, an expired state and a right state | Only the right one is forwarded; nothing is stored | 14 | SC |
| f-074-AT-13 | Two connected clients | Meta posts one body with an entry for each, then one with a wrong signature | Each instance receives only its own entry; the second is refused | 15 | SC |
| f-074-AT-14 | A number connected to client A | Client B connects it | Refused with `number_in_use` | 15 | SC |
| f-074-AT-15 | Signed in as Staff | Call `list_servers`, `add_server`, `set_runner_version` and `update_runners`; then the last two as the Mgmt Owner without a fresh second factor | All refused | 16, 19 | SC |
| f-074-AT-16 | The repository `mb-5-mgmt-deploy` | Push without a tag; push a version tag; publish the same version again; move the tag to a changed file and run the workflow, then add a server | No package; one signed package whose signature verifies; the version is not published again, and the new server installs only the digest Mgmt named; the secret scan finds nothing in the repository or the package | 17 | SC |
| f-074-AT-17 | A signed package | Offer a new server, and a joined one, in turn: an unsigned package, one signed by another repository's workflow, one signed for another version, one with a changed file, and a `cosign` file with a wrong SHA-256 | Every one refused; nothing installed; the new server never joins and the developer is messaged; the joined one keeps its runner | 18 | SC |
| f-074-AT-18 | The right package | Add a server | It verifies the signature, installs and joins, and shows the version | 18 | IN |
| f-074-AT-19 | Three servers on one version, one with the test client instance, each with running containers | Name a new version, press Update runner | One server at a time, the test client's first; each passes its check before the next starts; no container restarted | 19 | IN |
| f-074-AT-20 | A new version whose runner cannot reach Mgmt | Update runner on three servers | The first server returns to its earlier version by itself within 3 minutes and works; the update stops; the other two are unchanged; the developer is messaged | 19 | LG |
| f-074-AT-21 | A joined server | An `update runner` job with a lower version | Refused `older_version` | 19 | SC |
| f-074-AT-22 | Mgmt with every platform key entered | Search the audit record, messages, error log, job rows and the repository for each key's value | None is found; the only way in is the Vault screen | 20 | SC |
| f-074-AT-23 | One `test` client only; then a paying client as well | `rebuild_database` with no reason; again after the paying client is active; then with a reason | Runs; refused `emergency_only`; runs, with the reason audited and messaged | 21 | LG |
| f-074-AT-24 | One platform setting empty; then all entered | `add_server` each time; `set_infrastructure_setting` as Staff, without a fresh second factor, and with a wrong value | Refused `settings_missing`, then runs; the three changes are refused | 22, 16 | SC |
| f-074-AT-25 | All settings entered | Run New client, `copy_records` and `add_server` | The settings copy decrypts only with the backup private key; the records file is in the named bucket; the server accepts the developer's SSH key | 22 | IN |
| f-074-AT-26 | A project firewall that opens port 22 to any address; then the right one | `add_server` each time | Refused `firewall_mismatch` with no server ordered; then runs | 23 | SC |
| f-074-AT-27 | A joined server | Read the role it uses, and try with it to read another client's database | The role is `mybizz_provisioning`, with only sign-in, create database and create role; the read is refused | 24 | SC |
| f-074-AT-28 | A server with two clients | As a server account other than the administrator, read a settings file; in one client's container, look for the other's | Refused; only the client's own file is there, `root`, group 10900, mode 0640, and its App Server has started from it | 5 | SC |
| f-074-AT-29 | A server with two clients, one with 2 connections open | The server report; then the same with the read refused | Each client's count, highest and limit arrive; the runner's role has no new right; the second report arrives without them | 25 | IN |
| f-074-AT-30 | Two ready servers and a new database service with no firewall rule; then the same with Ubicloud refusing one address | `rebuild_database` each time | Both addresses are in the new firewall before the first client is restored; the second is refused `firewall_failed` and no client is changed | 26 | IN |

## Links

- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/specification.md).
- **Topics:** hosting; testing.
