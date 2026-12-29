---
title: "mb-5-mgmt-f-072-scope"
updated: "2026-12-28"
doc-id: "mb-3ebeee58"
type: feature
tags: ["hosting", "security"]
aliases: ["mb-3ebeee58"]
---
# mb-5-mgmt-f-072 — Scope

The feature's name and number are in [[[default:docs-platform/project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md).

## Purpose

Mgmt's Release action moves every client instance of one product to a new release image, in stages and with automatic rollback, tells the clients what changed, and counts down the days on each serious finding of an image scan.

## Parts

- .1 The release record and its checks
- .2 The staged release
- .3 Rollback and catching up
- .4 Image findings

## Rules

### f-072.1 The release record and its checks

1. The image build workflow of each product reports every built image, and every weekly scan, to Mgmt with that product's own report token.
2. A release starts only for a reported image with release notes in the five languages, no high or critical finding whose fix is more than 14 days old, no end-of-life software, and the developer's confirmation that the whole test suite passed on it.
3. Only the Mgmt Owner starts or rolls back a release, with a fresh second factor. A product has one release under way at a time.

### f-072.2 The staged release

4. The release goes first to the product's test client instance and each Enterprise test copy. It goes to clients only after the developer confirms the smoke test passed: 10% of clients, then all the others.
5. No client instance is moved without a fresh copy of its data in its bucket (f-008).
6. A stage passes when every instance moved in it runs the new image by its digest, has sent a heartbeat within 30 minutes and shows no rise in errors.
7. A failed stage moves every instance of the release back to its previous image, stops the release and messages the developer.
8. When every stage has passed, the release is the product's current release, and every Owner is emailed the release notes.

### f-072.3 Rollback and catching up

9. The developer can roll a completed release back to the release before it.
10. A rolled-back image is never released again; a fix is a new release.
11. Once a product has a completed release, a running instance that is not on the current release, and not in a release under way, is moved to it within a day.
12. No release, rollback or catch-up moves the instance of a client that is exiting.

### f-072.4 Image findings

13. A high or critical finding (vendor-rated high or critical, CVSS 7 or above, or unrated) is due 14 days after the vendor's fix. The developer is messaged 7 and 10 days after the fix, and every day once it is overdue.

### The first release and the test client instance (f-072.1, f-072.2)

14. Until a product has a completed release, its current release is the image reported last, whatever its version number, leaving out a rolled-back one. Only `test` clients can be created from it (f-070).
15. A stage in which the product has no client instance to move passes at once. The test stage is never empty: without a test client instance no release starts.
16. The test client instance of a product is always a client of kind `test` of that product, so an untested image never reaches a paying client or Mybizz's own instance.

## Limits

- Mgmt does not build, sign, scan or store images: the workflow in `{slug}-deploy` does, and the provisioning runner verifies the signature of every image it starts.
- Heartbeats and the status endpoint are f-073's; servers and Enterprise test copies are f-074's.
- Release notes go by email; in-app notices are f-077's.

## Depends on

- f-008 the copy before a release; f-011 the platform; f-012 the management channel; Mgmt's f-070, f-071, f-073, f-074, f-080.

## Links

- **Uses:** [[[default:shared-features/shared-f-008/scope]]](C:/dev/project-library-global/shared-features/shared-f-008/scope.md) (copy before a release); [[[default:shared-features/shared-f-011/scope]]](C:/dev/project-library-global/shared-features/shared-f-011/scope.md) (the platform); [[[default:shared-features/shared-f-012/scope]]](C:/dev/project-library-global/shared-features/shared-f-012/scope.md) (management channel); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-070/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-070/scope.md) (client registry); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/scope.md) (client resources); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-073/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-073/scope.md) (monitoring); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-074/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-074/scope.md) (server runner); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-080/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-080/scope.md) (audit record); [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-077/scope]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-077/scope.md).
- **Tested by:** [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-072/tests]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-072/tests.md) (acceptance tests).
- **Topics:** hosting; security.
