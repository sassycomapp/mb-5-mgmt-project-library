---
title: "mb-5-mgmt-f-002-a-schema"
updated: "2026-12-28"
doc-id: "mb-49ed3b23"
type: feature
tags: ["security", "database"]
aliases: ["mb-49ed3b23"]
---
# mb-5-mgmt-f-002-a — Schema

This adaptation owns no table. It registers the names Mgmt's Vault accepts, in the `vault` table of `shared-f-002` (rule 3 there).

## Vault entries

| Name | Holds | Entered by | Mgmt feature |
|---|---|---|---|
| `client_{reference}_mgmt_bearer_token` | A client's management bearer token | instance | f-071 |
| `client_{reference}_oauth_state_key` | A client's OAuth state key | instance | f-074 |
| `runner_job_key` | The key that encrypts secret job arguments | instance | f-074 |
| `database_admin_address`, `database_provisioning_password` | The database service's host and port, and the password of the database role `mybizz_provisioning` | owner | f-074 |
| `ubicloud_api_key` | Ubicloud API key | owner | f-074 |
| `hetzner_api_key_{product}` | One product's Hetzner API key | owner | f-074 |
| `cloudflare_api_token` | Cloudflare API token | owner | f-071 |
| `mybizz_r2_access_key_id`, `mybizz_r2_secret_access_key` | Keys to Mybizz's own R2 bucket | owner | f-070, f-076 |
| `aws_ses_access_key_id`, `aws_ses_secret_access_key`, `ses_smtp_password` | Amazon SES keys | owner | f-071 |
| `aws_polly_access_key_id`, `aws_polly_secret_access_key` | Amazon Polly keys | owner | f-079 |
| `groq_api_key` | Groq API key | owner | f-079 |
| `paddle_api_key_sandbox`, `paddle_notification_secret_sandbox`, `paddle_api_key_live`, `paddle_notification_secret_live` | Paddle API key and notification secret of each environment | owner | f-076 |
| `google_client_id`, `google_client_secret` | Google calendar client | owner | f-074 |
| `meta_app_id`, `meta_config_id`, `meta_app_secret`, `meta_webhook_verify_token` | Meta app | owner | f-074 |
| `freeagent_client_id`, `freeagent_client_secret` | FreeAgent app | owner | f-081 |
| `freeagent_access_token`, `freeagent_refresh_token` | FreeAgent tokens | instance | f-081 |
| `uptimerobot_api_key` | UptimeRobot API key | owner | f-073 |

## Links

- **Governs:** [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (rules and column types of every table).
- **Uses:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-076/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-076/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-079/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-079/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-081/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-081/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/scope.md).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-002-a/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-002-a/scope.md) (the adaptation's rules).
- **Varies:** [[[default:shared-features/shared-f-002/shared-f-002-schema]]](C:/dev/project-library-global/shared-features/shared-f-002/shared-f-002-schema.md).
- **Topics:** security; database.
