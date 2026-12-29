---
title: "mb-5-mgmt-f-074-specification"
updated: "2026-12-28"
doc-id: "mb-51c3c4db"
type: feature
tags: ["hosting", "security"]
aliases: ["mb-51c3c4db"]
---
# mb-5-mgmt-f-074 — Specification

Rule numbers are those of `scope.md`. The platform is [[[default:specifications-global/spec-client-instance-hosting]]](C:/dev/project-library-global/specifications-global/spec-client-instance-hosting.md); the resizes are decided in [[[default:shared-features/shared-f-011/decisions/adr-automatic-resizing]]](C:/dev/project-library-global/shared-features/shared-f-011/decisions/adr-automatic-resizing.md).

## 1. Behaviour

### 1.1 The runner and its jobs (f-074.1)

1. Other features call `run_on_server(server, function, args)`, which writes a `runner_jobs` row, encrypting secret arguments with a key in Mgmt's Vault, and waits for the result up to the function's time limit.
2. The runner calls `POST /_/api/runner/next` every 10 seconds with its token and receives its oldest waiting job, or nothing; it sends the outcome to `POST /_/api/runner/result`. One job runs at a time on a server. A job with no result within its time limit is `failed`; the caller retries as its own feature sets out.
3. Every 5 minutes the runner sends its server report (each container's memory and the bytes it has sent since it started, the server's disk, and for each client its database's connections and limit) to `POST /_/api/runner/report`, which passes it to the handlers registered with f-073. The runner reads the connections every 10 seconds, as `mybizz_provisioning` on the database service's own port (`database_admin_address`), from `pg_stat_activity` counted by database, and the limit from `pg_roles.rolconnlimit`; the report gives for each client the latest count, the highest since the last report and the limit. A failed read leaves these out of the report and nothing else.
4. A server that has not called for 2 minutes is not answering.
5. Functions: create instance, release instance, resize container, suspend instance, resume instance, remove instance, update settings, export settings, approve domain, set database connection limit, create database, refresh test copy, run restore drill, replace token and update runner (1.7). `update settings` merges the values given into the settings file, restarts the container and returns a new settings copy encrypted to the key of setting `backup_public_key` (1.8), which Mgmt passes in the job. `export settings` returns a client's settings file encrypted to another server's public key.
6. **Joining.** A new server's start-up script (1.7) holds a one-time token, valid 30 minutes, and no other secret. The runner makes its own key pair, sends the public key to `POST /_/api/runner/join`, and receives its token, the database address and the database role `mybizz_provisioning` with its password (Vault `database_admin_address`, `database_provisioning_password`); the one-time token then stops working. The script blocks containers from the server's metadata service.
7. A yearly `replace token` job gives the server a new token; the old one stops at the first call with the new one.
8. **Settings files.** Each client's settings file ([[[default:specifications-global/spec-client-instance-hosting]]](C:/dev/project-library-global/specifications-global/spec-client-instance-hosting.md) section 3) holds its two container keys on the lines `container-secret-key` and `container-live-object-key`, each a quoted string. It sits in a directory only the system administrator account can enter (`root`, mode 0700), belongs to `root` with group 10900 and has mode 0640. The release image puts the App Server's account in group 10900, and no account of the server belongs to that group. Every job that writes the file keeps these.
9. **Release images.** Before `create instance` or `release instance` starts a container, the runner verifies the image by its digest with `cosign`: issuer `https://token.actions.githubusercontent.com`, identity `https://github.com/sassycomapp/{product}-deploy/.github/workflows/build.yml@refs/tags/v` followed by a release number, `{product}` being one of `mb-1-fda`, `mb-2-subs`, `mb-3-cs` and `mb-4-ecom`. The issuer and the identity are written in the runner, and no job changes them. A failed check starts nothing and answers `signature_invalid`.

### 1.2 Places and servers (f-074.2)

1. `choose_server(product)` returns a ready shared server of the product with room for the container. When 2 places or fewer would remain in the project it starts `add_server` at once, and waits for it only when no server has room.
2. **Add server:** orders a `CPX42` in `nbg1` through the product's Hetzner API key, with backups, the project's firewall, the SSH key of setting `developer_ssh_public_key` and the start-up script of the version in `runner_release`, refused `no_runner_version` while none is named, `settings_missing` while a setting of 1.8 is empty, and `firewall_mismatch` when the firewall does not allow exactly ports 80 and 443 from anywhere and port 22 from the addresses of `developer_ip_addresses`; adds its address to the database firewall through Ubicloud's API; waits for the runner to join. It runs from the Servers screen or from step 1.
3. **Move a container** (`move_client(client, server, size)`): `export settings` on the old server; `suspend instance` there, which stops the container, so that two containers never run on one database; `create instance` on the new one from `client_resources.image_digest`; approve the domain; change the DNS record through Cloudflare, in the client's zone `cloudflare_zone_id` (f-071); after a passed health check, `remove instance` of the container only, leaving the database; update `client_resources`, `container_size` and the settings copy. Any failure removes the new container and starts the old one again with `resume instance`, restoring the DNS record if it was changed; the old container is removed only after the new one passes its health check.
4. **Resize:** the server report handler acts on a 1 GiB container above 80%: `resize container` to 2 GiB when its server has a free place, else a move at 2 GiB to a server that has. `container_size` is amended and the developer messaged. A 2 GiB or 8 GiB container above 80% raises an action alert (f-073).
5. **Rebuild server** (Owner): Mgmt orders the server (`fsn1` when `nbg1` is down) and waits for its runner to join, then the screen asks the Owner for the backup private key; Mgmt encrypts it at once to the new server's public key and keeps only that until the job ends. For each client of the old server creates the container from its image and settings copy, approves the domain and changes DNS. It reports each client, updates the database firewall and revokes the old server's token. The App Server settings follow f-072 specification 1.6.
6. **Enterprise:** `request_enterprise_move(client, preferred_at)` (f-076) lists the client on the Servers screen with the time the client's Owner chose; the Owner sets the time agreed with the client, and the steps of [[[default:specifications-global/spec-client-instance-hosting]]](C:/dev/project-library-global/specifications-global/spec-client-instance-hosting.md) section 12 run at that time, using step 3. `request_shared_move(client)` does the reverse. `refresh_test_copy` runs when the test copy is made and from the client page. `test_copies(product)` gives f-072 the test copies to release. At exit, f-071 calls `remove_enterprise(client)`.

### 1.3 The database service (f-074.3)

1. A daily task counts the active clients of every product, `test` and `own` clients included, because each holds a database. At 60 and at 130 it schedules the next stage for Sunday 06:00 UK and raises the size of the same service through Ubicloud's API; the developer is messaged before and after.
2. The same task reads the service's storage use and raises an action alert above 80%.
3. **Rebuild** (Owner): `rebuild_database(emergency_reason)` refuses `emergency_only` when f-070 `paying_clients()` holds a client that has not exited and no reason is given; the reason is audited and messaged to the developer. After the developer has created the new service and its provisioning role, entered its address and role password in Mgmt's Vault, and given the Ubicloud token access to it, Mgmt first finds the service whose host is that of `database_admin_address` and adds to its firewall, through Ubicloud's API, the address of every `ready` server of every product, then reads the firewall back; a failure refuses `firewall_failed` and restores nothing. Then, for each client: `create database` with its limits; `update settings` to point the container at it, which restarts it and builds the empty tables; then `restore_from_backup` (f-008) from the latest nightly copy. Each outcome is recorded; a failed client can be retried alone. When all are done, every client's Owners are emailed about the interruption.

### 1.4 Platform keys (f-074.4)

1. The Keys screen lists each Hetzner, Ubicloud and Groq API key, the Paddle API key of each environment entered (f-076) and the Polly keys with the date it was set and its due date, 365 days on. A daily task raises an action alert 14 days before.
2. After replacing a key in the Vault the Owner presses **Replaced**; Mgmt makes a read call with the new key (a Paddle key against its own environment's address) and, only if it succeeds, sets the new dates.
3. Mybizz's Google calendar client, Meta app secret, app id, configuration id and webhook verify token are held in Mgmt's Vault. `platform_values(client)` returns what an instance needs for its product: the Google client id and secret and the client's own `oauth_state_key`, and the Meta app id and configuration id. f-071 writes them into the instance's settings file at New client; `push_platform_values()` writes a changed value to every instance with `update settings`, one client at a time.

### 1.5 The relay (f-074.5)

Served at `mgmt.mybizz.live`, the address of Mgmt.

1. **Google** — `GET /_/api/google/callback`: `state` is `base64url(JSON {instance, user, nonce, expires})`, a full stop, and `base64url(HMAC-SHA256)` of the first part. Mgmt finds the client whose `base_url` is `instance` and whose state is `active` or `suspended`, checks the signature with that client's `oauth_state_key` and the expiry, posts `code` and `state` to the instance's management action `connect_calendar_code`, and redirects the browser to the instance. A failed check shows a plain "Connection failed" page and forwards nothing.
2. **WhatsApp check** — `GET /_/api/whatsapp/webhook` answers Meta's challenge when the verify token is right.
3. **WhatsApp events** — `POST /_/api/whatsapp/webhook`: checks `X-Hub-Signature-256` with the app secret, splits the body's entries by account and phone number, and posts each client's entries to its `whatsapp_event` action. It answers 200 only when every known client accepted, so Meta retries; entries for an unknown number or an exited client are dropped, and entries of contact and history synchronisation are answered and dropped.
4. **Connect** — instance request `whatsapp_connect`: exchanges the code for the business token, confirms with that token that the phone number belongs to the account, refuses `number_in_use` when another client holds it, subscribes Mybizz's app, registers the number except on the coexistence path, where it asks Meta for the contact and history synchronisations (f-046 specification 1.1 step 3), records both ids in the registry (`whatsapp_changed`) and returns the token without keeping it. `whatsapp_disconnect` clears the ids.
5. **WhatsApp connect page** — `GET /_/api/whatsapp/connect` checks the `state` as the Google relay does and shows a page that runs Meta's Embedded Signup; `mgmt.mybizz.live` is listed in Mybizz's Meta app. `POST /_/api/whatsapp/connect` checks the `state` again, posts the code, ids and sign-up path to the instance's management action `connect_whatsapp_code` and returns the browser to the instance; it stores nothing.

### 1.6 Screens

Owner only: **Servers** (each server with project, type, places used, memory, disk, runner version and last call; the version named; Name version, Update runner, Add server, Rebuild server; pending Enterprise moves, and the platform settings of 1.8), **Database** (stage, clients, storage; Rebuild) and **Keys** (1.4).

### 1.7 The runner's software (f-074.1)

**The repository `mb-5-mgmt-deploy`** holds:

| Part | What it is |
|---|---|
| The provisioning runner | The Python service of 1.1, with its Python packages fixed by version and hash |
| The start-up script | What a new server runs once: it installs Docker, Caddy and the runner, and joins the server to Mgmt |
| The Caddy settings | The web server's settings: the security headers, and the question to the runner before a certificate is obtained |
| The tests | Every job of the runner, its refusals included, run against Docker on the developer's computer |
| The workflow | Tests, builds, publishes and signs the package |

It holds no key, token, address of a server or client data. A secret scan runs in the workflow and stops it on a finding.

**Publishing.**

1. The workflow publishes only for a version tag `vMAJOR.MINOR.PATCH`, which the developer puts on the repository. Servers are protected by the digest Mgmt names and by the signature (step 2 of the check below), so nothing depends on the tag staying in place. Where the GitHub plan allows a tag ruleset on the repository, one that lets nobody move or delete a version tag is added as well. The workflow's own building blocks are fixed by commit.
2. It runs the tests, then builds one package from the files of that tag and stores it in GitHub's container registry as `ghcr.io/sassycomapp/mb-5-mgmt-runner`, beside the release images. The package only carries files and is never run as a container. An existing version is never published again.
3. It signs the package's digest with `cosign`, the tool that signs the release images, using the identity GitHub gives the running workflow. So there is no signing key to keep, lose or steal. It then checks its own signature as a server would and shows the version and digest on its result page.

**Naming the version.** `set_runner_version(version, digest)` (Mgmt Owner, fresh second factor) takes both from that page. Mgmt reads the package from the registry by its digest, checks that the content gives that digest and that the registry's tag for the version points to it, refuses `package_not_found` or `digest_mismatch` otherwise, and stores `runner_release`. From then on **Add server** gives a new server the start-up script Mgmt reads out of that package by the same digest.

**The check before every install,** made by the start-up script on a new server and by the runner in `update runner`:

1. The script first installs `cosign` 3.1.7, the version that signs the release images, the one version written in the script and stops unless the file has the SHA-256 written beside it.
2. It fetches the package by its digest, never by its tag.
3. `cosign` must confirm that the signature belongs to that digest, that GitHub's identity service issued the signer's identity, and that the identity is the publishing workflow of `mb-5-mgmt-deploy` at the tag of exactly the version named. The repository, workflow and issuer are written in the script and the runner, and Mgmt cannot change them by a job.
4. Only then are the files unpacked and installed, owned and readable by the system administrator account.
5. Any failure installs nothing. A new server does not join: its one-time token expires, its state becomes `failed` and the developer is messaged. A running server keeps its runner and answers `signature_invalid`.

**The job `update runner`** takes only a version and a digest. The runner:

1. refuses `older_version` for a version lower than its own, and does nothing for its own version;
2. makes the check above, installs the new version beside the old one, and tests the new Caddy settings before using them;
3. reloads Caddy without closing connections and restarts only the runner; the containers keep running;
4. starts, before the restart, a timer of the server itself: unless the new runner has reached Mgmt with the server's token within 3 minutes, the timer puts the earlier runner and Caddy settings back and starts them. The new runner stops the timer and sends the job's result.

**Moving the servers.** `update_runners()` (Mgmt Owner, fresh second factor) refuses `no_runner_version`, and `update_under_way` while an update runs. A background task takes every `ready` server whose `runner_version` is not the named one, first the server of a test client instance, then the others, one at a time. A server passes when, within 10 minutes, its runner has called with the new version, a server report has arrived after the update listing every container of the report before it, and each running client on the server answers `health`. The next server starts only then. Otherwise the task stops, records the server and the reason, and messages the developer; the servers not yet reached are unchanged. Pressing **Update runner** again continues with the servers still to do. When none is left it answers that there is nothing to do.

The update waits for a job already running on the server, and other jobs of that server wait for the update. Every call of the runner carries its version, which Mgmt keeps in `servers.runner_version`.

### 1.8 Platform settings (f-074.2)

`set_infrastructure_setting(key, value)` writes one of these to `config` and records it in the audit record (f-080); `get_infrastructure_settings()` returns them for the Servers screen. None is secret. Server code reads them with `infrastructure_setting(key)`, which raises `settings_missing` when the value is empty.

| `config` key | What it is | Accepted value | Read by |
|---|---|---|---|
| `backup_public_key` | The `age` public key settings copies are encrypted with; its private half is only in the developer's password manager | Starts `age1` | The jobs that return a settings copy: f-071 New client and credential replacement; 1.1 step 5 |
| `developer_ssh_public_key` | The public key a new server lets the developer in with | One OpenSSH public key line | `add_server`, `rebuild_server` |
| `developer_ip_addresses` | The addresses port 22 of a server is open to | IP addresses, separated by commas | `add_server`, `rebuild_server` |
| `mybizz_r2_endpoint` | The S3 address of Mybizz's own R2 bucket | Starts `https://` | f-070 `copy_records` and `restore_records`; f-076's store of Paddle notifications |
| `mybizz_r2_bucket` | The bucket's name | A bucket name | The same |

## 2. Server functions

| Function | Roles | Does |
|---|---|---|
| `list_servers`, `get_database_status`, `list_keys` | Owner | 1.6 |
| `add_server`, `rebuild_server`, `supply_backup_key`, `rebuild_database`, `schedule_move`, `confirm_key_replaced`, `push_platform_values` | Owner, fresh second factor | 1.2 to 1.4 |
| `refresh_test_copy` | Owner | 1.2 step 6 |
| `get_infrastructure_settings` | Owner | 1.8. Errors: `not_allowed` |
| `set_infrastructure_setting` | Owner, fresh second factor | 1.8. Errors: `not_allowed`, `invalid` |
| `set_runner_version` | Owner, fresh second factor | 1.7. Errors: `not_allowed`, `invalid`, `package_not_found`, `digest_mismatch` |
| `update_runners` | Owner, fresh second factor | 1.7. Errors: `not_allowed`, `no_runner_version`, `update_under_way` |

Server-only: `infrastructure_setting` (f-070, f-071, f-076), `run_on_server` and `choose_server` (f-071, f-072, f-073), `move_client`, `request_enterprise_move` and `request_shared_move` (f-076), `remove_enterprise` (f-071), `test_copies` (f-072), `platform_values` (f-071), the five runner endpoints and relay endpoints, the instance requests of 1.5, the daily task `run_capacity_checks` and the task that moves the servers' runners (1.7). `add_server` also refuses `no_runner_version`, `settings_missing` and `firewall_mismatch`, and `rebuild_database` refuses `emergency_only` and `firewall_failed`.

## 3. Data flow

| Table | Read | Written |
|---|---|---|
| `servers` | Every step above, f-073 | Add, rebuild, join; the runner endpoints (`runner_version`, `last_call_at`) |
| `config`: `runner_release` (f-070's table) | Add server, `update_runners` | `set_runner_version` |
| `config`: the keys of 1.8 | The readers named there | `set_infrastructure_setting` |
| `runner_jobs` | The runner | `run_on_server`, the result endpoint |
| `client_moves` | Servers screen, the move task | `request_*`, `schedule_move`, the move |
| `platform_keys` | Keys screen, the daily task | `confirm_key_replaced` |
| `client_resources` (f-071), `clients` (f-070) | Placement, rebuild, relay | Moves, resizes, WhatsApp ids |

## 4. Integrations

- Hetzner Cloud API, one key per project; Ubicloud API for size, storage and firewall.
- Cloudflare API for a moved client's DNS record.
- GitHub's container registry: the runner's package, public, read without a credential. When it cannot be reached, no version is named, no server is added and no runner is updated; running servers are not affected.
- GitHub Actions and `cosign`: the signed package. When signing fails, nothing is usable: no server accepts an unsigned package.
- Meta Graph API and webhooks; Google's OAuth redirect.
- Each instance: management actions `restore_from_backup`, `connect_calendar_code`, `whatsapp_event`.

## 5. Security

- **Runner:** per-server token over TLS, compared by hash, rate limited; a server can read only its own jobs, which carry only its own clients' data. A broken server cannot read Mgmt's tables or Vault.
- **The runner's software:** two separate things must agree before a server changes: the Mgmt Owner names the version and digest with a fresh second factor, and the signature proves the workflow built it. Someone who controls Mgmt alone cannot make a server install anything but a package that workflow signed, nor an older one. Someone who changes a file in the registry fails the digest and the signature. What remains is a change made through the repository itself, so the repository is private, its account needs a second factor, a server installs only the digest the Mgmt Owner named, and the developer puts on each tag in person. `set_runner_version`, `update_runners` and each server's outcome are audited (f-080).
- **Secrets:** encrypted in waiting jobs and erased after; settings files travel encrypted to one server's key; the backup private key is never stored.
- **Relay:** public endpoints that act only on a right signature; no code, token or message is stored.
- **Roles:** section 2, checked on the server.

## 6. Text and languages

Mgmt's screens are in English. The interruption email after Rebuild and the relay's failure page are in English, French, German, Spanish and Italian; the email uses the client's `language`, the page the browser's.

## Links

- **Governs:** [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles).
- **Uses:** [[[default:anvil-docs/external-resources/http-apis/making-http-requests/quickstart]]](C:/dev/project-library-global/anvil-docs/external-resources/http-apis/making-http-requests/quickstart.md) (provider APIs); [[[default:anvil-docs/deployment/dependencies]]](C:/dev/project-library-global/anvil-docs/deployment/dependencies.md) (the images run); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-076/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-076/specification.md) (billing state); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-072/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-072/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md); [[[default:shared-features/shared-f-008/scope]]](C:/dev/project-library-global/shared-features/shared-f-008/scope.md); [[[default:shared-features/shared-f-046/scope]]](C:/dev/project-library-global/shared-features/shared-f-046/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/scope.md).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/mb-5-mgmt-f-074-schema]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/mb-5-mgmt-f-074-schema.md).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/tests.md).
- **Topics:** hosting; security.
