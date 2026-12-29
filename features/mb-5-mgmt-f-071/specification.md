---
title: "mb-5-mgmt-f-071-specification"
updated: "2026-12-28"
doc-id: "mb-cc89ed2c"
type: feature
tags: ["hosting", "access and roles"]
aliases: ["mb-cc89ed2c"]
---
# mb-5-mgmt-f-071 — Specification

Rule numbers are those of `scope.md`. The platform, the container and its settings are in [[[default:specifications-global/spec-client-instance-hosting]]](C:/dev/project-library-global/specifications-global/spec-client-instance-hosting.md); the checklist of an activation is [[[default:specifications-global/spec-client-activation-runbook]]](C:/dev/project-library-global/specifications-global/spec-client-activation-runbook.md).

## 1. Behaviour

### 1.1 Client jobs

1. New client, exit, withdrawal and credential replacement each run as one `client_jobs` row worked by a background task, `run_client_job`, which records the step it is on.
2. A step checks whether its work already exists before doing it, so a repeat creates nothing twice. A failed step is tried three times; the job then becomes `failed`, keeps the error and messages the developer (f-080). `retry_job` continues from that step.
3. One client has at most one job that is not `done`; an exit ends a waiting or failed job of another kind.

### 1.2 New client (f-071.1)

`start_new_client(client)` runs after `create_client` or `create_test_client` (f-070), which have written the client's `client_resources` row with its Cloudflare account id through `open_client_resources(client, cloudflare_account_id)`. The steps are the same for every kind of client:

| Step | Does |
|---|---|
| `server` | Chooses the product's server with a free place; f-074 `choose_server` adds a server when 2 places or fewer remain |
| `database` | Through the runner, creates the database and database user with their three limits ([[[default:specifications-global/spec-client-instance-hosting]]](C:/dev/project-library-global/specifications-global/spec-client-instance-hosting.md) section 4) |
| `storage` | Accepts the client's Cloudflare invitation where it is still pending (f-003 specification 1.1 step 4); creates the bucket, its lock rules, its one CORS rule (f-008 specification 1.1) and a token for that bucket only; writes a test object |
| `email` | Creates the client's SES tenant and configuration set, domain identity, receipt rule, SNS topics and their dead-letter queue, S3 prefix and scoped AWS keys (f-018 specification 1.1), all in the newest AWS account; records the tenant ARN and the account. Mybizz-FDA has no client domain identity here: its reply address is on the shared identity `reply.fda.mybizz.live`, which Mgmt creates once, and the client's keys may send only from its own address on it. When that account reaches 180 clients the developer is messaged to open another |
| `secrets` | Creates `encryption_key`, the two container keys, `mgmt_bearer_token` and `event_push_token`; saves the management token in Mgmt's Vault and the event token's SHA-256 hash in the registry; takes the instance's platform values from f-074 `platform_values` |
| `container` | Through the runner, writes the settings file, with the lines and permissions of f-074 specification 1.1 step 8, and creates the container from the product's current release image (f-072 specification 1.6), recording its digest; stores the runner's encrypted copy of the settings file |
| `dns` | Finds the zone (below) and records it; approves the domain on the runner; writes the website record, proxied, with the firewall, DDoS protection and bot blocking on, and the sending records (DKIM, MAIL FROM, SPF, DMARC where none exists). Mybizz-FDA: writes only `{instance_name}.fda.mybizz.live` in Mybizz's own zone, with no sending records, which the shared identity already holds |
| `start` | Starts the container and waits for `health` to answer through the management endpoint |
| `settings` | Writes `mgmt_endpoint`, `r2_bucket` and `ses` (f-004) with `set_platform_config` and creates the wizard steps (`create_wizard_steps`, with the client's `trade` and `language`); sends the platform settings (f-077 `apply_platform_settings`) |
| `domain_ready` | Waits until SES reports the domain verified, checking every 5 minutes; after 24 hours the developer is messaged and the job stays `waiting`. Skipped for Mybizz-FDA |
| `owner` | Calls `create_owner_account`, which sends the welcome email with the set-password link (f-001) |
| `finish` | Sets `base_url`, `domain`, `container_size`, `onboarded_at` and `state` `active` through `amend_client`; sets `client_resources.credentials_replaced_at` |

**The zone of an address.** `find_zone(cloudflare_account_id, address)` reads every page of the zones of that one account. A zone matches when its name equals the address, or when the address ends with a full stop and the zone's name, compared in lower case. Of several matches it returns the longest: `test-subs.example.com` is found in `test-subs.example.com` where that zone exists, else in `example.com`, and never in `ample.com`. No match returns nothing, and then:

- `dns` fails with `no_zone`: no record is written, the step is tried three times, and the job stops and messages the developer;
- `create_test_client` (f-070) and `register_check_cloudflare` (f-003) answer `domain_not_in_account`;
- `domain_records` answers `zone_unavailable`.

Another account is never searched. The address of a Mybizz-FDA client is found the same way in Mybizz's own account.

### 1.3 Suspension (f-071.2)

1. `suspend_client(client, reason, public, note)` refuses `outranked` when the client is suspended for a higher reason. It calls the instance's `suspend` (f-012), then sets `state`, `suspend_reason` and `public_open`; the note is kept in the amendment. An exiting client's `state` stays `exiting`.
2. `unsuspend_client(client, reason)` does nothing unless the current reason is `reason`; it calls `unsuspend` and sets `state` `active`.
3. `suspend_for_abuse(reference, note)` (Mgmt Owner, fresh second factor) suspends with `abuse` and `public` closed, and emails the client's Owners the reason. When the instance does not answer, the runner's `suspend instance` stops the container and the developer is messaged.
4. `lift_suspension(reference)` (Mgmt Owner, fresh second factor) lifts an `abuse` suspension, resuming a stopped container first; f-072 then moves it to the current release, and f-076 applies the payment day count at once.
5. A `payment` or `fair_use` call that the instance does not answer is retried every hour; after a day the developer is messaged.

### 1.4 Exit (f-071.3)

`start_exit(client, cause)` is called by f-076 with `cause` `cancelled` or `unpaid`, and by `remove_test_client` with `mybizz`. It first checks for the Owner account: a client with none yet is withdrawn by Mgmt itself (1.5), with no second factor. Otherwise it sets `state` `exiting`.

| Step | Does |
|---|---|
| `close` | A stopped container is first resumed by the runner's `resume instance` with `management_only` on, which keeps the public closed: only the management endpoint answers. Then `suspend_client` with reason `exit` and `public` closed, retried until the instance answers |
| `export` | Calls `exit_export` (f-008), which returns a checked manifest; a failure is retried daily and the developer is messaged. The exit goes no further without it |
| `disconnect` | Calls `exit_disconnect` (f-012), which runs the WhatsApp and SMS disconnects (f-046, f-047); a provider's failure is recorded and does not stop the exit |
| `notify` | Emails every Owner where the export is, a link to confirm it, and the removal date, 14 days ahead |
| `wait` | Reminds on days 7 and 12; ends when `confirm_exit` is called or the date is reached |
| `remove` | 1.6 |

**A `test` or `own` client.** `remove_test_client(reference, note)` (Mgmt Owner, fresh second factor) refuses `not_test_client` for a paying client, `is_release_test_client` for one named in f-072's `release_test_client`, and `not_active` unless the client is `active` or `suspended`; one still `provisioning` is withdrawn (1.5). It calls `start_exit(client, "mybizz")`, which runs `close`, `export`, `disconnect` and `remove` and leaves out `notify` and `wait`. The note is kept in the amendment. The bucket with its export stays in its Cloudflare account, and the registry record is kept as f-070 rule 7 sets out.

`confirm_exit(token)`: the link opens a page with a Confirm button; the button records `confirmed_at`.

### 1.5 Withdrawal (f-071.1)

`withdraw_client(reference, note)` (Mgmt Owner, fresh second factor) is refused `not_provisioning` for any other state. It ends the New client job, removes what that job created, including the bucket, records the reason in the amendment log, and ends by setting `state` `exited` and `exited_at` through `amend_client`, so f-070 sets `delete_after` and the instance's token is refused. `start_exit` runs the same steps, without the second factor, for a client whose subscription ends before its Owner account exists. A refund is made in Paddle (f-076).

### 1.6 Removal

1. Before anything, an exit checks again that the manifest's files are in the bucket; a missing file returns the job to `export`.
2. In order: the DNS records Mgmt wrote; the runner's `remove instance` (container, settings file, domain approval, database, database user); an Enterprise client's test copy and server (f-074); the SES tenant, identity, receipt rule, SNS topics, dead-letter queue and AWS keys, and the client's S3 prefix; the bucket token; Mybizz's membership of the client's Cloudflare account, unless the `client_resources` row of another client holds the same account; the management token and the OAuth state key in the Vault. The DNS records are deleted by the ids in `dns_record_ids`, in the zone `cloudflare_zone_id`, so no other client's record in a shared zone is touched.
3. It then deletes the client's `release_instances` (f-072), `client_moves` (f-074), `client_limits` (f-075), `client_resources`, `client_settings_backups`, `client_health`, `client_events`, `health_alerts` (f-073) and earlier `client_jobs` rows, clears the current job's manifest and token hash, and sets `state` `exited` and `exited_at` (f-070 sets `delete_after`).
4. It emails every Owner that the exit is complete and what the client must still do: change the Stripe keys and remove the webhook endpoint in Stripe; cancel in Stripe any recurring charge to its customers, which otherwise continues; keep the decrypted Vault file safe; and point the domain's website and email records elsewhere.

### 1.7 Platform credentials (f-071.4)

The task `replace_due_credentials`, daily at 02:00 UTC, starts a job for each client whose `credentials_replaced_at` is over 364 days old: new management and event tokens, OAuth state key, AWS keys, SMTP password and bucket token; the runner's `update settings` writes them and restarts the container; after a passed health check Mgmt stores the new token and hash, then revokes the old keys. A failed health check restores the old settings. When a credential is exposed, `replace_client_credentials(reference)` starts the same job for that client at once.

### 1.8 Instance requests (f-071.4)

1. Mgmt serves `POST /_/api/instance/{action}` (f-012 specification 1.3). It hashes the bearer token, finds the client by `event_token_hash`, or for an action registered for demo apps a demo app in `demo_token_hashes` (f-073), and answers 401 when none is found or the client has exited, 404 for an action not registered, and otherwise 200 or 409.
2. Each Mgmt feature registers its actions with `register_instance_action(name, fn, demo=False)`; `fn` receives the client, or the demo app's name, and the request's data.
3. `domain_records` (`mode` `forwarding` or `mailboxes`) writes the sending records, and for `mailboxes` the MX record to Amazon SES, leaving an existing DMARC record. It refuses `zone_unavailable` when Mybizz cannot reach the zone. For Mybizz-FDA it takes the domain the Owner entered, creates that domain's identity in the client's SES tenant, allows the client's keys to send from it, writes no DNS record and returns the records for the Owner to add at the client's DNS provider.

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `get_jobs` | Owner, Staff | Reference | The client's jobs and steps | `not_found` |
| `retry_job` | Owner | Job | — | `not_allowed`, `not_failed` |
| `withdraw_client` | Owner (fresh second factor) | Reference, reason | — | `not_allowed`, `not_provisioning` |
| `remove_test_client` | Owner (fresh second factor) | Reference, reason | — | `not_allowed`, `not_found`, `not_test_client`, `is_release_test_client`, `not_active` |
| `suspend_for_abuse` | Owner (fresh second factor) | Reference, reason | — | `not_allowed`, `outranked` |
| `replace_client_credentials` | Owner (fresh second factor) | Reference | — | `not_allowed`, `not_active` |
| `lift_suspension` | Owner (fresh second factor) | Reference | — | `not_allowed`, `not_suspended_for_abuse` |
| `confirm_exit` | Anyone with the link | Token | — | `link_invalid`, `already_confirmed` |

Server-only: `start_new_client` (f-070, f-076), `open_client_resources` (f-070), `find_zone` (f-003, f-070), `start_exit` (f-076), `suspend_client` and `unsuspend_client` (f-075, f-076), `register_instance_action`, `run_client_job`, `replace_due_credentials`, the endpoint of 1.8.

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `client_jobs` | Client page, the job task | The job task, `confirm_exit` |
| `client_resources` | Removal, replacement, f-074 | `open_client_resources`, the New client and replacement jobs; f-074 on a move |
| `client_settings_backups` | f-074 (server rebuild) | The New client and replacement jobs; f-074 after a settings change |
| `clients` (f-070) | Every job | Through `amend_client` |
| Mgmt's Vault | The calls to instances | The New client, replacement and removal steps |

## 4. Integrations

| Service | Use | On failure |
|---|---|---|
| The provisioning runner (f-074 jobs) | Database, container, domain approval, settings, removal | The step is retried, then the job fails |
| Cloudflare API | Invitation, zones, bucket, token, DNS records, leaving the account | The same; an exit whose export cannot be written removes nothing |
| AWS (SES, SNS, SQS, S3, IAM) | The client's email resources | The same |
| The instance's management endpoint | Health, settings, wizard steps, Owner account, suspend, export, disconnect | As 1.3 and 1.4 |
| Mgmt's email (f-018) | Exit, confirmation, abuse and completion emails | Retried; the failure is in `error_log` |

## 5. Security

- Tokens and keys are generated for one client only; Mgmt keeps the management token in its Vault, the event token as a hash, and the settings file only as a copy it cannot read ([[[default:specifications-global/spec-client-instance-hosting]]](C:/dev/project-library-global/specifications-global/spec-client-instance-hosting.md) section 3).
- `withdraw_client`, `remove_test_client`, `suspend_for_abuse`, `replace_client_credentials` and `lift_suspension` need the Owner and a fresh second factor, and are audited (f-080).
- The confirmation token is 32 random bytes, stored as a SHA-256 hash, and dies with the job. A GET changes nothing.
- The instance request endpoint is rate limited (f-009); a refused call is audited.

## 6. Text and languages

Mgmt's screens are in English (`mb-5-mgmt-f-006-a`). The emails to a client's Owners and the confirmation page are in the client's `language` (f-070): English, French, German, Spanish or Italian.

## Links

- **Governs:** [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles).
- **Uses:** [[[default:anvil-docs/server/background-tasks/defining-and-running]]](C:/dev/project-library-global/anvil-docs/server/background-tasks/defining-and-running.md) (long jobs); [[[default:shared-features/shared-f-006/specification]]](C:/dev/project-library-global/shared-features/shared-f-006/specification.md) (languages); [[[default:shared-features/shared-f-009/specification]]](C:/dev/project-library-global/shared-features/shared-f-009/specification.md) (personal data); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/specification.md) (alerts); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-075/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-075/specification.md) (limits); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-077/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-077/specification.md) (notifications); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/scope.md); [[[default:shared-features/shared-f-003/scope]]](C:/dev/project-library-global/shared-features/shared-f-003/scope.md); [[[default:shared-features/shared-f-008/scope]]](C:/dev/project-library-global/shared-features/shared-f-008/scope.md); [[[default:shared-features/shared-f-018/scope]]](C:/dev/project-library-global/shared-features/shared-f-018/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-072/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-072/scope.md); [[[default:shared-features/shared-f-004/scope]]](C:/dev/project-library-global/shared-features/shared-f-004/scope.md); [[[default:shared-features/shared-f-001/scope]]](C:/dev/project-library-global/shared-features/shared-f-001/scope.md); [[[default:shared-features/shared-f-012/scope]]](C:/dev/project-library-global/shared-features/shared-f-012/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-076/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-076/scope.md); [[[default:shared-features/shared-f-046/scope]]](C:/dev/project-library-global/shared-features/shared-f-046/scope.md); [[[default:shared-features/shared-f-047/scope]]](C:/dev/project-library-global/shared-features/shared-f-047/scope.md).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/mb-5-mgmt-f-071-schema]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/mb-5-mgmt-f-071-schema.md).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/tests.md).
- **Topics:** hosting; access and roles.
