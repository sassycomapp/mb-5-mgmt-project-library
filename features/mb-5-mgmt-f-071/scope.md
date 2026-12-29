---
title: "mb-5-mgmt-f-071-scope"
updated: "2026-12-28"
doc-id: "mb-53b2136e"
type: feature
tags: ["hosting", "access and roles"]
aliases: ["mb-53b2136e"]
---
# mb-5-mgmt-f-071 — Scope

The feature's name and number are in [[[default:docs-platform/project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md).

## Purpose

Mgmt sets up each new client's instance and services, suspends and unsuspends an instance, removes it when the client leaves with its data in its own storage, keeps each client's platform credentials, and answers the requests an instance sends to Mgmt about its domain.

## Parts

- .1 New client
- .2 Suspension
- .3 Exit and withdrawal
- .4 Platform credentials and instance requests

## Rules

### f-071.1 New client

1. New client starts by itself once the registry record exists (f-070), and runs its steps in order. Each step can be repeated safely. A step that fails three times stops the run and messages the developer, who retries it from the failed step.
2. Every client gets its own database, container, keys, tokens, storage bucket and email tenant; nothing is shared with or copied from another client.
3. The Owner account is created only after the instance answers its health check and, for a client with a domain, the domain can send email. The client is `active` only when every step has passed.
4. An activation that cannot be completed is withdrawn by the Mgmt Owner while the client is still `provisioning`: everything created for the client is removed, with no export. Mgmt withdraws by itself a client whose subscription ends before its Owner account exists.

### f-071.2 Suspension

5. The reasons for a suspension rank `exit`, `abuse`, `fair_use`, `payment`. A lower reason never replaces a higher one, and lifting one reason never lifts another.
6. The Mgmt Owner suspends a client for abuse with a fresh second factor and a written reason: the public website, customer portal and email to customers stop at once, and the client is told why. An instance that does not answer has its container stopped.
7. A payment suspension is lifted by a payment, a fair-use suspension by f-075, an abuse suspension only by the Mgmt Owner.

### f-071.3 Exit and withdrawal

8. A client's exit starts when its Paddle subscription ends: at the end of the paid period after a cancellation, or on day 37 of non-payment (f-013).
9. The exit first closes the instance, then writes the export to the client's bucket (f-008) and checks that every file of it is there.
10. Nothing is removed until the export has passed its check and either an Owner has confirmed it or 14 days have passed (decision 39). The Owners are reminded before the 14 days end.
11. Removal takes away the container, database, DNS records Mgmt wrote, email tenant and keys, received email, bucket token, Mybizz's membership of the client's Cloudflare account (rule 17) and the client's entry in Mgmt's Vault. Only the records f-070 keeps, and the job that removed the client, remain. The bucket and everything in it stay the client's.

### f-071.4 Platform credentials and instance requests

12. Mgmt replaces each client's platform credentials once a year; the instance's `encryption_key` and container keys are never replaced. When one is exposed, the Mgmt Owner has that client's replaced at once, with a fresh second factor.
13. An instance request is answered only for the calling instance, known by the hash of its event push token; an instance that has exited is refused.
14. At an instance's request Mgmt writes the email records of the client's chosen mode in the client's DNS, and never replaces a DMARC record the domain already has. For Mybizz-FDA it writes nothing in the client's DNS: it returns the records for the Owner to add.

### Test clients and shared domains (f-071.1, f-071.3)

15. Only Mgmt creates, moves, rolls back or removes a client instance, a `test` or `own` client (f-070) included. A `test` or `own` client goes through every step of New client.
16. The Cloudflare zone of an address is the zone with the longest name that is the address itself or its ending after a full stop, looked for only in the client's own Cloudflare account. When none matches, Mgmt writes no record and stops that step.
17. `test` and `own` clients may share one Cloudflare account and one domain, each under its own name in that domain, with its own bucket, token and records. Removing one leaves every record of the others, and Mybizz leaves the account only with the last client that uses it.
18. The Mgmt Owner removes a `test` or `own` client with a fresh second factor. Its exit runs as every exit, its export checked, but with no notice and no 14 days: the Mgmt Owner's request is the confirmation of rule 10. A paying client is never removed this way, nor the test client instance named for a product's releases (f-072).

## Limits

- Releases are f-072's; servers, resizing, the Enterprise dedicated server and server rebuilds are f-074's; fair-use measuring is f-075's; Paddle is f-076's.
- Mybizz never deletes anything in the client's bucket at exit.

## Depends on

- f-001 the Owner account; f-002 the Vault and platform credentials; f-003 registration and wizard steps; f-004 settings; f-008 the bucket and exit export; f-011 the platform; f-012 management and instance channels; f-013 billing and suspension; f-018 email; f-046 and f-047 channel disconnects; Mgmt's f-070, f-072, f-074, f-076, f-080.

## Links

- **Uses:** [[[default:shared-features/shared-f-001/scope]]](C:/dev/project-library-global/shared-features/shared-f-001/scope.md) (the Owner account); [[[default:shared-features/shared-f-002/scope]]](C:/dev/project-library-global/shared-features/shared-f-002/scope.md) (Vault and platform credentials); [[[default:shared-features/shared-f-003/scope]]](C:/dev/project-library-global/shared-features/shared-f-003/scope.md) (registration and wizard steps); [[[default:shared-features/shared-f-004/scope]]](C:/dev/project-library-global/shared-features/shared-f-004/scope.md) (settings); [[[default:shared-features/shared-f-008/scope]]](C:/dev/project-library-global/shared-features/shared-f-008/scope.md) (bucket and exit export); [[[default:shared-features/shared-f-011/scope]]](C:/dev/project-library-global/shared-features/shared-f-011/scope.md) (the platform); [[[default:shared-features/shared-f-012/scope]]](C:/dev/project-library-global/shared-features/shared-f-012/scope.md) (management and instance channels); [[[default:shared-features/shared-f-013/scope]]](C:/dev/project-library-global/shared-features/shared-f-013/scope.md) (billing and suspension); [[[default:shared-features/shared-f-018/scope]]](C:/dev/project-library-global/shared-features/shared-f-018/scope.md) (email); [[[default:shared-features/shared-f-046/scope]]](C:/dev/project-library-global/shared-features/shared-f-046/scope.md) (WhatsApp disconnect); [[[default:shared-features/shared-f-047/scope]]](C:/dev/project-library-global/shared-features/shared-f-047/scope.md) (SMS disconnect); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md) (client registry); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-072/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-072/scope.md) (releases); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/scope.md) (servers); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-076/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-076/scope.md) (billing state); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/scope.md) (audit and messages); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-075/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-075/scope.md).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/tests.md) (acceptance tests).
- **Topics:** hosting; access and roles.
