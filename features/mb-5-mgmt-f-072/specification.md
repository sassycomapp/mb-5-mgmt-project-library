---
title: "mb-5-mgmt-f-072-specification"
updated: "2026-12-28"
doc-id: "mb-736735f1"
type: feature
tags: ["hosting", "security"]
aliases: ["mb-736735f1"]
---
# mb-5-mgmt-f-072 — Specification

Rule numbers are those of `scope.md`. The release workflow is [[[default:specifications-global/spec-deployment]]](C:/dev/project-library-global/specifications-global/spec-deployment.md) sections 2 to 5; the image is [[[default:specifications-global/spec-client-app-and-deploy]]](C:/dev/project-library-global/specifications-global/spec-client-app-and-deploy.md) section 4; why releases work this way is [[[default:adr-global/adr-dependency-update-model]]](C:/dev/project-library-global/adr-global/adr-dependency-update-model.md).

## 1. Behaviour

### 1.1 Build reports (f-072.1)

1. Mgmt serves `POST /_/api/build/report`. It hashes the bearer token, finds the product by the hash, and answers 401 otherwise.
2. The body holds `kind` (`build` / `scan`), `tag`, `digest`, `findings` (each `id`, `package`, `severity`, `cvss_score`, `fix_released_at`, the last empty where the scanner gives no date) and `end_of_life` (each `name`, `version`, `ended`). The workflow sends only findings the vendor has fixed. A `build` report of a new digest creates a `releases` row, state `built`; a `scan` report updates the findings of that digest.
3. The answer holds `digests_in_use`, a list of image digests: each instance's current and previous digest. The workflow's registry clean-up never deletes these.
4. `new_build_token(product)` makes a new token, shows it once for the developer to enter as the workflow's GitHub Actions secret, and stores its SHA-256 hash.

### 1.2 Release notes and checks (f-072.1)

1. `set_release_notes(release, notes, action_required)` takes plain text for each of the five languages.
2. `start_test_release(release, tests_confirmed)` refuses `not_ready` with the failing checks of rule 2, `already_rolled_back` for a `rolled_back` release, and `release_under_way` while another release of the product is `testing`, `tested` or `rolling_out`.

### 1.3 Moving one instance

The one method used by every stage, rollback and catch-up. None of them moves a client whose `state` is `exiting`, so that no export is interrupted:

1. Ask the instance's `health` (f-012) and keep `errors_15m` + `task_failures_15m` as the baseline.
2. Call `pre_release_backup` (f-008), except for an Enterprise test copy, which holds no key to a bucket (f-011).
3. Through the server's runner, `release instance` with the digest; the runner verifies the image's signature, sets `auto-migrate` on and `ignore-invalid-schema` off, and restarts the container.
4. Store the previous and new digest in `client_resources` (f-071); for an Enterprise test copy, store the previous digest in its `release_instances` row only.

An instance whose container is stopped, or that fails step 1 or 2, is not moved: it is retried hourly during the release, the developer is messaged, and rule 11 moves it later. Instances move one at a time on each server, the servers side by side.

### 1.4 Stages (f-072.2)

1. **Test:** `start_test_release` sets `testing` and moves the test client instance, then each Enterprise test copy (f-074). A test copy that fails is reported and does not fail the stage. When the test client passes the health check, its schema fingerprint becomes the release's and the state is `tested`.
2. **Ten per cent:** `start_rollout(release, smoke_test_passed, start_at)` sets `rolling_out` and, at `start_at` or at once, moves a random 10% of the product's running client instances, rounded up.
3. **All:** every other running client instance, including any provisioned meanwhile.
4. **Health check,** 30 minutes after a stage's last move: each moved instance's digest (runner) is the release's; `health` gives the release tag and schema fingerprint; `errors_15m` + `task_failures_15m` is less than the baseline plus 5 (f-012's error threshold); and a heartbeat has arrived since the move (`last_heartbeat_at`).
5. **An empty stage:** when no running client instance of the product falls in the 10% or the All stage, that stage passes as soon as it is reached, with no move and no 30-minute wait. An instance that is there but could not be moved (1.3) does not make a stage empty. With one client besides the test client instance, the 10% stage moves it and the All stage is empty; with none, `start_rollout` completes the release at once, at `start_at` where one is given.
6. After the last stage the state is `completed`; the release is the product's current release; each Owner is emailed the notes in the client's `language`.

### 1.5 Rollback (f-072.3)

1. A failed health check, or `roll_back(release)` on the current release, moves every instance the release moved back to its previous digest, by 1.3 step 3 with `auto-migrate` off and `ignore-invalid-schema` on, without a backup and whatever its health. The state becomes `rolled_back`.
2. The product's current release is then the one before. Clients that had received the release notes are emailed a short notice that the previous version is back.
3. `stop_release(release)` during a release under way does the same.

### 1.6 The current release and catching up (f-072.3)

1. A product's **current release** is the `completed` release with the latest `completed_at`. Before the first one, it is the release whose image was reported last: the newest `created_at`, whatever its tag, leaving out `rolled_back`; a second report of a known digest does not change the order. Only `test` clients can then be created (f-070 `create_test_client`). With no release at all, `current_release` gives nothing. New client (f-071), server rebuild (f-074) and `align_instances` use it with the App Server settings of 1.3 step 3 or, from a rollback until the next release, with `auto-migrate` off and `ignore-invalid-schema` on.
2. The task `align_instances`, daily at 03:30 UTC, does nothing until the product has a `completed` release; then it moves by 1.3, with the settings of step 1, and health-checks every running client instance whose digest is not the current release's. f-071 runs it for one client after `lift_suspension`. A failed check moves that instance back and messages the developer.
3. `set_test_client(product, reference)` names the product's test client instance. It refuses `not_test_client` unless the client is of kind `test` (f-070), of that product and `active`, and `release_under_way` while a release of the product is `testing`, `tested` or `rolling_out`. An empty reference clears the name. The named instance is counted in no percentage; any other `test` or `own` client is moved in the stages like every client.

### 1.7 Image findings (f-072.4)

1. Each high, critical or unrated finding of a report is one `image_findings` row per product, vulnerability and package; `due_at` is 14 days after the date of the vendor's fix, or after the first report where no date is given.
2. The task `check_image_findings`, daily at 06:00 UTC, sends the messages of rule 13 (f-080).
3. A finding is resolved when a report for the current release no longer lists it.

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `list_releases`, `get_release` | Owner, Staff | Product / release | Releases, stages, instances | `not_found` |
| `list_findings` | Owner, Staff | Product | Open findings and due dates | — |
| `set_release_notes` | Owner | Release, notes | — | `not_allowed`, `language_missing` |
| `start_test_release` | Owner (fresh second factor) | Release, tests confirmed | — | `not_allowed`, `not_ready`, `already_rolled_back`, `release_under_way`, `no_test_client` |
| `start_rollout` | Owner (fresh second factor) | Release, smoke test passed, start time | — | `not_allowed`, `test_stage_not_passed`, `smoke_test_not_confirmed` |
| `stop_release`, `roll_back` | Owner (fresh second factor) | Release | — | `not_allowed`, `not_under_way`, `not_current` |
| `set_test_client` | Owner | Product, reference | — | `not_allowed`, `not_found`, `not_test_client`, `release_under_way` |
| `new_build_token` | Owner (fresh second factor) | Product | The token, once | `not_allowed` |

Server-only: the endpoint of 1.1, the release background task, `align_instances`, `check_image_findings`, `current_release(product)`.

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `releases`, `release_instances` | Release screens, the release task | The endpoint, the Owner's functions, the release task |
| `image_findings` | Release screens, the checks | The endpoint, `check_image_findings` |
| `client_resources` (f-071) | The release task, the endpoint | 1.3 step 4 |
| `clients` (f-070) | The release task | — |

## 4. Integrations

| Service | Use | On failure |
|---|---|---|
| The product's image build workflow | Build and scan reports | The workflow fails and says so; the release does not appear |
| The provisioning runner | `release instance` | The instance is not moved, or the stage fails |
| The instance's management endpoint | `health`, `pre_release_backup` | As 1.3 |
| Mgmt's email (f-018) | Release notes and notices | Retried; the failure is in `error_log` |

## 5. Security

- Starting, stopping and rolling back a release and making a report token need the Owner and a fresh second factor, and are audited (f-080).
- A report token reaches only the report endpoint of its product; Mgmt keeps only its hash. The endpoint is rate limited (f-009).
- A report can create or update records; it can never start a release.
- Only an image whose signature verifies is started, by its digest.

## 6. Text and languages

Mgmt's screens are in English (`mb-5-mgmt-f-006-a`). Release notes and notices are in English, French, German, Spanish and Italian.

## Links

- **Governs:** [[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md) (server functions and roles).
- **Uses:** [[[default:anvil-docs/server/scheduled-tasks]]](C:/dev/project-library-global/anvil-docs/server/scheduled-tasks.md) (staged rollout steps); [[[default:shared-features/shared-f-006/specification]]](C:/dev/project-library-global/shared-features/shared-f-006/specification.md) (languages); [[[default:shared-features/shared-f-009/specification]]](C:/dev/project-library-global/shared-features/shared-f-009/specification.md) (personal data); [[[default:shared-features/shared-f-018/specification]]](C:/dev/project-library-global/shared-features/shared-f-018/specification.md) (email); [[[default:shared-features/shared-f-012/scope]]](C:/dev/project-library-global/shared-features/shared-f-012/scope.md); [[[default:shared-features/shared-f-008/scope]]](C:/dev/project-library-global/shared-features/shared-f-008/scope.md); [[[default:shared-features/shared-f-011/scope]]](C:/dev/project-library-global/shared-features/shared-f-011/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/scope.md).
- **Built from:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-072/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-072/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-072/mb-5-mgmt-f-072-schema]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-072/mb-5-mgmt-f-072-schema.md).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-072/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-072/tests.md).
- **Topics:** hosting; security.
