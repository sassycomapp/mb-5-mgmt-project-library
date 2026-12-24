---
title: "mb-5-mgmt-f-074-tests"
updated: "2026-12-24"
doc-id: "mb-02d05293"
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
| f-074-AT-15 | Signed in as Staff | Call `list_servers` and `add_server` | Both refused | 16 | SC |
