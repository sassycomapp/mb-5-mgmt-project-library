---
title: "mb-5-mgmt-f-078-scope"
updated: "2026-12-28"
doc-id: "mb-86bb21c2"
type: feature
tags: ["messages"]
aliases: ["mb-86bb21c2"]
---
# mb-5-mgmt-f-078 — Scope

The feature's name and number are in [[[default:docs-platform/project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md).

## Purpose

Mgmt receives every support ticket and piece of feedback sent from the Help button of any client instance or demo app, with the client, the page and the user's role; Mybizz answers it in Mgmt, and the answer reaches the user by email and, in a client instance, as a notification.

## Parts

f-078 has no parts.

## Rules

1. The Help form and view, and what a message carries, are [[[default:shared-features/shared-f-007/scope]]](C:/dev/project-library-global/shared-features/shared-f-007/scope.md)'s. Mgmt holds every ticket, its messages and its status.
2. Mgmt knows the calling instance by its own token and returns only that instance's tickets; within the instance, a user sees their own and the Owner every one. In a demo app a prospect sees only their own.
3. Each ticket has a reference, `T-` and six digits, unique across all clients.
4. A ticket is open while it waits for Mybizz, answered once Mybizz has replied, and closed. A user's reply reopens an answered or closed ticket. An answered ticket with no reply for 14 days closes. A closed ticket waits for no answer and raises no alert.
5. Business hours are 09:00 to 17:00 UK time, every day, weekends and holidays included (decision 43).
6. A ticket is answered within 24 hours. A problem the sender marks as stopping the business is also acknowledged within 4 business hours.
7. The Mgmt Owner is told when a business-stopping alert opens for a client, again when one of its problems is unacknowledged after 4 business hours, and when a ticket has waited 3 days for an answer; further problems of the same client join the open alert. A ticket waiting more than 24 hours is listed in the daily summary.
8. The Mgmt Owner and the support person read, reply to, acknowledge, close, reopen and tag tickets.
9. Feedback is a ticket of type `feedback`, tagged by Mybizz and listed by tag.
10. A closed ticket is deleted 24 months after it closed, and every ticket of a client is deleted when the client has exited. A demo ticket is deleted 30 days after its last message.

## Limits

- The alerts are f-073's; the messages to the Mgmt Owner are f-080's; the notification in the instance is f-077's.
- Help is not a helpdesk product: there is no ticket by telephone, chat or incoming email.

## Depends on

f-007, f-012, f-070, f-071, f-073, f-077

## Links

- **Uses:** [[[default:shared-features/shared-f-007/scope]]](C:/dev/project-library-global/shared-features/shared-f-007/scope.md) (help and support); [[[default:shared-features/shared-f-012/scope]]](C:/dev/project-library-global/shared-features/shared-f-012/scope.md) (instance requests); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md) (client registry); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md) (client state); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/scope.md) (alerts); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-077/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-077/scope.md) (user notification); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/scope.md).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-078/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-078/tests.md) (acceptance tests).
- **Topics:** messages.
