---
title: "mb-5-mgmt-f-075-specification"
updated: "2026-12-28"
doc-id: "mb-957b828a"
type: feature
tags: ["hosting", "business"]
aliases: ["mb-957b828a"]
---
# mb-5-mgmt-f-075 — Specification

Rule numbers are those of `scope.md`.

## 1. Behaviour

### 1.1 The check (f-075.1)

1. `run_limit_checks` runs every 15 minutes over every `active` and `suspended` client. The limits are one table in code, `LIMITS`, holding the figures of `adr-fair-use-limits`; `limit_for(client, resource)` returns them, with the client's database allowance where one is set.

| Resource | Figure from | Warning | Limit |
|---|---|---|---|
| `database_size` | `clients.database_size` (f-073) | 1 GiB | 2 GiB |
| `email_marketing` | `usage.email_volume` (f-018) | 20,000 | 25,000 |
| `email_all` | `usage.email_volume` (f-018) | 40,000 | 50,000 |
| `ai_spend` | `clients.ai_spend_month` (f-079) | 560 pence | 1,680 pence |
| `data_transfer` | The server report (1.2) | 150 GB | 500 GB |
| `email_reputation` | Amazon SES (1.3) | 1.3 | 1.3 |

2. Each client and resource has one `client_limits` row with the figure, the month and the level (`none`, `warning`, `limit`). An email figure for an earlier month counts as nothing.
3. A rise to `warning` or `limit` not already told this month (database size and reputation: since the level was last `none`) emails the client's Owners, records it (f-080) and raises `fair_use:{resource}` through f-073 `raise_alert`: severity `warning`, or `action` at a limit. A fall below the warning level calls `resolve_alert`.

### 1.2 Data transfer

1. f-075 registers with f-073 `register_server_report_handler`. The report gives, per container, the bytes sent since the container started.
2. The increase since the last report is added to the month's figure. When the server or container differs from the last one, or the count is lower than the last, the whole count is the increase.

### 1.3 Email reputation

1. For each client the check reads the SES tenant's reputation entity (`GetReputationEntity`, tenant ARN from `client_resources`).
2. `SendingStatusAggregate` `DISABLED` is the limit. Otherwise a `ReputationImpact` other than `NONE` is the warning.
3. A failed or throttled read leaves the level as it was; after a day of failures the developer is messaged.

### 1.4 Actions (f-075.2)

1. After the levels are set, each client's wanted state is: `import_pause` true while `database_size` is at `limit`, else false; `email_pause` `all` while `email_all` is at `limit`, else `marketing` while `email_marketing` is at `limit`, else `none`.
2. A wanted value that differs from the one last applied is sent through the instance's management action (f-012 `import_pause`, f-018 `email_pause`). Every value is also sent once a day, so a restored instance holds it again. A call not answered is retried at the next check; after a day the developer is messaged.
3. `set_database_allowance(reference, bytes, note)` sets a limit above 2 GiB and a warning at half of it, or clears both.
4. `resume_sending(reference, note)` calls `UpdateReputationEntityCustomerManagedStatus` with `REINSTATED`. Where `AwsSesManagedStatus` is `DISABLED` it refuses `aws_review`, and the screen says a case in the AWS Support Center is needed.

### 1.5 Suspension (f-075.3)

1. `give_fair_use_notice(reference, note)` is accepted while the client's `data_transfer` is at `limit`, else `not_over_limit`. It emails the client's Owners the figure and the date 14 days on from which the instance may be suspended, and records `notice_at`.
2. `suspend_for_fair_use(reference, note)` refuses `no_notice` or, within 14 days of the notice, `notice_running`. It calls f-071 `suspend_client` with reason `fair_use` and `public` closed, and emails the Owners.
3. `withdraw_fair_use_notice(reference, note)` clears the notice. `lift_fair_use_suspension(reference, note)` calls f-071 `unsuspend_client` with `fair_use` and clears the notice.
4. A notice stays in force across months until withdrawn or lifted. One not used lapses 60 days after it is given; a suspension then needs a new notice.

### 1.6 Screens

1. **Limits** (Owner and Staff): every client at a warning or limit, with resource, figure, limit and since when; filtered by product and resource.
2. The client page (f-070) gains a limits group: every resource's figure against its limit, the allowance and any notice. The Owner's actions of 1.4 and 1.5 are here.

## 2. Server functions

| Function | Roles | Inputs | Errors |
|---|---|---|---|
| `list_limits`, `get_client_limits` | Owner, Staff | Filters; reference | `not_allowed` |
| `set_database_allowance` | Owner, fresh second factor | Reference, bytes, note | `not_allowed`, `invalid` |
| `resume_sending` | Owner, fresh second factor | Reference, note | `not_allowed`, `not_paused`, `aws_review` |
| `give_fair_use_notice`, `withdraw_fair_use_notice` | Owner, fresh second factor | Reference, note | `not_allowed`, `not_over_limit`, `no_notice` |
| `suspend_for_fair_use`, `lift_fair_use_suspension` | Owner, fresh second factor | Reference, note | `not_allowed`, `no_notice`, `notice_running`, `outranked`, `not_suspended_for_fair_use` |

Server-only: `limit_for` (f-079), the server report handler, and the task `run_limit_checks`.

## 3. Data flow

| Table | Read | Written |
|---|---|---|
| `clients` (f-070), `client_health` (f-073), `client_resources` (f-071) | The check | — |
| `client_limits` | Screens, f-079 through `limit_for` | The check, the report handler, the Owner's actions |

## 4. Integrations

- Instances: management actions `import_pause` and `email_pause`.
- Amazon SES v2: `GetReputationEntity` and `UpdateReputationEntityCustomerManagedStatus`, with Mgmt's AWS key.
- Email to client Owners through Mgmt's own sending (f-018).

## 5. Security

- Every action that changes a limit, a client's sending or a client's state needs the Owner and a fresh second factor, checked on the server, and is audited with its note (f-080).
- The check takes no input from a browser; a server report reaches only its own server's containers (f-074).

## 6. Text and languages

Mgmt's screens are in English. Emails to a client's Owners are in the client's `language`, in English, French, German, Spanish and Italian.

## Links

- **Governs:** [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles).
- **Uses:** [[[default:anvil-docs/server/scheduled-tasks]]](C:/dev/project-library-global/anvil-docs/server/scheduled-tasks.md) (measuring); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/scope.md); [[[default:shared-features/shared-f-018/scope]]](C:/dev/project-library-global/shared-features/shared-f-018/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-079/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-079/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/scope.md); [[[default:shared-features/shared-f-012/scope]]](C:/dev/project-library-global/shared-features/shared-f-012/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/scope.md).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-075/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-075/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-075/mb-5-mgmt-f-075-schema]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-075/mb-5-mgmt-f-075-schema.md).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-075/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-075/tests.md).
- **Topics:** hosting; business.
