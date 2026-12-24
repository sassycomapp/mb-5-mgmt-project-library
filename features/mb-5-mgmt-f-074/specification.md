---
title: "mb-5-mgmt-f-074-specification"
updated: "2026-12-25"
doc-id: "mb-51c3c4db"
---
# mb-5-mgmt-f-074 — Specification

Rule numbers are those of `scope.md`. The platform is [[[default:specifications-global/spec-client-instance-hosting]]](C:/dev/project-library-global/specifications-global/spec-client-instance-hosting.md); the resizes are decided in [[[default:shared-features/shared-f-011/decisions/adr-automatic-resizing]]](C:/dev/project-library-global/shared-features/shared-f-011/decisions/adr-automatic-resizing.md).

## 1. Behaviour

### 1.1 The runner and its jobs (f-074.1)

1. Other features call `run_on_server(server, function, args)`, which writes a `runner_jobs` row, encrypting secret arguments with a key in Mgmt's Vault, and waits for the result up to the function's time limit.
2. The runner calls `POST /_/api/runner/next` every 10 seconds with its token and receives its oldest waiting job, or nothing; it sends the outcome to `POST /_/api/runner/result`. One job runs at a time on a server. A job with no result within its time limit is `failed`; the caller retries as its own feature sets out.
3. Every 5 minutes the runner sends its server report (each container's memory and the bytes it has sent since it started, and the server's disk) to `POST /_/api/runner/report`, which passes it to the handlers registered with f-073.
4. A server that has not called for 2 minutes is not answering.
5. Functions: create instance, release instance, resize container, suspend instance, resume instance, remove instance, update settings, export settings, approve domain, set database connection limit, create database, refresh test copy, run restore drill and replace token. `update settings` merges the values given into the settings file, restarts the container and returns a new encrypted settings copy. `export settings` returns a client's settings file encrypted to another server's public key.
6. **Joining.** A new server's start-up script holds a one-time token, valid 30 minutes. The runner makes its own key pair, sends the public key to `POST /_/api/runner/join`, and receives its token and the provisioning database role; the one-time token then stops working. The script blocks containers from the server's metadata service.
7. A yearly `replace token` job gives the server a new token; the old one stops at the first call with the new one.

### 1.2 Places and servers (f-074.2)

1. `choose_server(product)` returns a ready shared server of the product with room for the container. When 2 places or fewer would remain in the project it starts `add_server` at once, and waits for it only when no server has room.
2. **Add server:** orders a `CPX42` in `nbg1` through the product's Hetzner API key, with backups, the project's firewall, the developer's SSH key and the start-up script; adds its address to the database firewall through Ubicloud's API; waits for the runner to join. It runs from the Servers screen or from step 1.
3. **Move a container** (`move_client(client, server, size)`): `export settings` on the old server; `suspend instance` there, which stops the container, so that two containers never run on one database; `create instance` on the new one from `client_resources.image_digest`; approve the domain; change the DNS record through Cloudflare; after a passed health check, `remove instance` of the container only, leaving the database; update `client_resources`, `container_size` and the settings copy. Any failure removes the new container and starts the old one again with `resume instance`, restoring the DNS record if it was changed; the old container is removed only after the new one passes its health check.
4. **Resize:** the server report handler acts on a 1 GiB container above 80%: `resize container` to 2 GiB when its server has a free place, else a move at 2 GiB to a server that has. `container_size` is amended and the developer messaged. A 2 GiB or 8 GiB container above 80% raises an action alert (f-073).
5. **Rebuild server** (Owner): Mgmt orders the server (`fsn1` when `nbg1` is down) and waits for its runner to join, then the screen asks the Owner for the backup private key; Mgmt encrypts it at once to the new server's public key and keeps only that until the job ends. For each client of the old server creates the container from its image and settings copy, approves the domain and changes DNS. It reports each client, updates the database firewall and revokes the old server's token. The App Server settings follow f-072 specification 1.6.
6. **Enterprise:** `request_enterprise_move(client, preferred_at)` (f-076) lists the client on the Servers screen with the time the client's Owner chose; the Owner sets the time agreed with the client, and the steps of [[[default:specifications-global/spec-client-instance-hosting]]](C:/dev/project-library-global/specifications-global/spec-client-instance-hosting.md) section 12 run at that time, using step 3. `request_shared_move(client)` does the reverse. `refresh_test_copy` runs when the test copy is made and from the client page. `test_copies(product)` gives f-072 the test copies to release. At exit, f-071 calls `remove_enterprise(client)`.

### 1.3 The database service (f-074.3)

1. A daily task counts the active clients of every product. At 60 and at 130 it schedules the next stage for Sunday 06:00 UK and raises the size of the same service through Ubicloud's API; the developer is messaged before and after.
2. The same task reads the service's storage use and raises an action alert above 80%.
3. **Rebuild** (Owner): after the developer has created the new service and entered its address and provisioning role in Mgmt's Vault, for each client: `create database` with its limits; `update settings` to point the container at it, which restarts it and builds the empty tables; then `restore_from_backup` (f-008) from the latest nightly copy. Each outcome is recorded; a failed client can be retried alone. When all are done, every client's Owners are emailed about the interruption.

### 1.4 Platform keys (f-074.4)

1. The Keys screen lists each Hetzner, Ubicloud, Paddle and Groq API key and the Polly keys with the date it was set and its due date, 365 days on. A daily task raises an action alert 14 days before.
2. After replacing a key in the Vault the Owner presses **Replaced**; Mgmt makes a read call with the new key and, only if it succeeds, sets the new dates.
3. Mybizz's Google calendar client, Meta app secret, app id, configuration id and webhook verify token are held in Mgmt's Vault. `platform_values(client)` returns what an instance needs for its product: the Google client id and secret and the client's own `oauth_state_key`, and the Meta app id and configuration id. f-071 writes them into the instance's settings file at New client; `push_platform_values()` writes a changed value to every instance with `update settings`, one client at a time.

### 1.5 The relay (f-074.5)

Served at `connect.mybizz.live`, a custom domain of Mgmt.

1. **Google** — `GET /_/api/google/callback`: `state` is `base64url(JSON {instance, user, nonce, expires})`, a full stop, and `base64url(HMAC-SHA256)` of the first part. Mgmt finds the client whose `base_url` is `instance` and whose state is `active` or `suspended`, checks the signature with that client's `oauth_state_key` and the expiry, posts `code` and `state` to the instance's management action `connect_calendar_code`, and redirects the browser to the instance. A failed check shows a plain "Connection failed" page and forwards nothing.
2. **WhatsApp check** — `GET /_/api/whatsapp/webhook` answers Meta's challenge when the verify token is right.
3. **WhatsApp events** — `POST /_/api/whatsapp/webhook`: checks `X-Hub-Signature-256` with the app secret, splits the body's entries by account and phone number, and posts each client's entries to its `whatsapp_event` action. It answers 200 only when every known client accepted, so Meta retries; entries for an unknown number or an exited client are dropped, and entries of contact and history synchronisation are answered and dropped.
4. **Connect** — instance request `whatsapp_connect`: exchanges the code for the business token, confirms with that token that the phone number belongs to the account, refuses `number_in_use` when another client holds it, subscribes Mybizz's app, registers the number except on the coexistence path, where it asks Meta for the contact and history synchronisations (f-046 specification 1.1 step 3), records both ids in the registry (`whatsapp_changed`) and returns the token without keeping it. `whatsapp_disconnect` clears the ids.
5. **WhatsApp connect page** — `GET /_/api/whatsapp/connect` checks the `state` as the Google relay does and shows a page that runs Meta's Embedded Signup; `connect.mybizz.live` is listed in Mybizz's Meta app. `POST /_/api/whatsapp/connect` checks the `state` again, posts the code, ids and sign-up path to the instance's management action `connect_whatsapp_code` and returns the browser to the instance; it stores nothing.

### 1.6 Screens

Owner only: **Servers** (each server with project, type, places used, memory, disk and last call; Add server, Rebuild server; pending Enterprise moves), **Database** (stage, clients, storage; Rebuild) and **Keys** (1.4).

## 2. Server functions

| Function | Roles | Does |
|---|---|---|
| `list_servers`, `get_database_status`, `list_keys` | Owner | 1.6 |
| `add_server`, `rebuild_server`, `supply_backup_key`, `rebuild_database`, `schedule_move`, `confirm_key_replaced`, `push_platform_values` | Owner, fresh second factor | 1.2 to 1.4 |
| `refresh_test_copy` | Owner | 1.2 step 6 |

Server-only: `run_on_server` and `choose_server` (f-071, f-072, f-073), `move_client`, `request_enterprise_move` and `request_shared_move` (f-076), `remove_enterprise` (f-071), `test_copies` (f-072), `platform_values` (f-071), the five runner endpoints and relay endpoints, the instance requests of 1.5, and the daily task `run_capacity_checks`.

## 3. Data flow

| Table | Read | Written |
|---|---|---|
| `servers` | Every step above, f-073 | Add, rebuild, join |
| `runner_jobs` | The runner | `run_on_server`, the result endpoint |
| `client_moves` | Servers screen, the move task | `request_*`, `schedule_move`, the move |
| `platform_keys` | Keys screen, the daily task | `confirm_key_replaced` |
| `client_resources` (f-071), `clients` (f-070) | Placement, rebuild, relay | Moves, resizes, WhatsApp ids |

## 4. Integrations

- Hetzner Cloud API, one key per project; Ubicloud API for size, storage and firewall.
- Cloudflare API for a moved client's DNS record.
- Meta Graph API and webhooks; Google's OAuth redirect.
- Each instance: management actions `restore_from_backup`, `connect_calendar_code`, `whatsapp_event`.

## 5. Security

- **Runner:** per-server token over TLS, compared by hash, rate limited; a server can read only its own jobs, which carry only its own clients' data. A broken server cannot read Mgmt's tables or Vault.
- **Secrets:** encrypted in waiting jobs and erased after; settings files travel encrypted to one server's key; the backup private key is never stored.
- **Relay:** public endpoints that act only on a right signature; no code, token or message is stored.
- **Roles:** section 2, checked on the server.

## 6. Text and languages

Mgmt's screens are in English. The interruption email after Rebuild and the relay's failure page are in English, French, German, Spanish and Italian; the email uses the client's `language`, the page the browser's.
