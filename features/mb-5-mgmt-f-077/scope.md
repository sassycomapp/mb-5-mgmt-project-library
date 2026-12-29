---
title: "mb-5-mgmt-f-077-scope"
updated: "2026-12-28"
doc-id: "mb-3e44666a"
type: feature
tags: ["messages"]
aliases: ["mb-3e44666a"]
---
# mb-5-mgmt-f-077 — Scope

The feature's name and number are in [[[default:docs-platform/project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md).

## Purpose

Mgmt sends platform notifications to one client, a chosen group or every active client, at once or at a set time, with a delivery record per client, and sets the settings that Mybizz sets for every instance at once (for example `whatsapp_available`, f-046).

## Parts

| Part | Does | Rules |
|---|---|---|
| f-077.1 | Platform notifications | 1 to 8 |
| f-077.2 | Platform settings | 9 to 11 |

## Rules

### f-077.1 Platform notifications

1. A platform notification is a service notice about the client's service; it never carries marketing.
2. The Mgmt Owner sends it to one client, a chosen group or every client, at once or at a set time; active and suspended clients receive it, leaving and former clients none. A scheduled notification can be cancelled until it is sent.
3. It exists in the five languages. The Mgmt Owner writes it in English, Mgmt drafts the other four, and the Mgmt Owner checks them before sending.
4. In the instance it appears in the application's notification feed of every Owner, in each Owner's language; notification preferences do not hide it.
5. A feature may send one to a single user, such as a reply to that user's help message (f-078).
6. The Mgmt Owner may also have Mgmt email it to the clients' Owners, in the client's language.
7. An instance that does not answer is tried again every 15 minutes for 7 days; then the delivery has failed, and the developer's daily summary says so.
8. A notification delivered twice appears once.

### f-077.2 Platform settings

9. A platform setting has one value for every instance, set by the Mgmt Owner; no client can change it.
10. A change reaches every instance; a new instance receives the current values when it is created.
11. Every value is sent again once a day, so a restored instance holds it.

## Limits

- The notification engine in the instance is [[[default:specifications-global/spec-mastertemplate-notification-system]]](C:/dev/project-library-global/specifications-global/spec-mastertemplate-notification-system.md).
- Release notes are f-072's; emails about billing, suspension and limits are sent by their own features.

## Depends on

f-004, f-012, f-070, f-071, f-079, f-080

## Links

- **Uses:** [[[default:shared-features/shared-f-004/scope]]](C:/dev/project-library-global/shared-features/shared-f-004/scope.md) (settings); [[[default:shared-features/shared-f-012/scope]]](C:/dev/project-library-global/shared-features/shared-f-012/scope.md) (management actions); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md) (client registry); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md) (client state); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-079/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-079/scope.md) (translation drafts); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/scope.md) (audit record); [[[default:shared-features/shared-f-046/scope]]](C:/dev/project-library-global/shared-features/shared-f-046/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-078/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-078/scope.md); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-072/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-072/scope.md).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-077/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-077/tests.md) (acceptance tests).
- **Topics:** messages.
