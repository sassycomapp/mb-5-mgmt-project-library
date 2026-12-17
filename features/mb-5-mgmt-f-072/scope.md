---
title: "mb-5-mgmt-f-072-scope"
updated: "2026-12-17"
doc-id: "mb-3ebeee58"
---
# mb-5-mgmt-f-072 — Scope

The feature's name and number are in [[[default:project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/project-suite-scope/mybizz-feature-register.md).

## Purpose

Mgmt's Release action moves every client instance of one product to a new release image, in stages: the test client instance, 10% of clients, then all clients, with a health check and automatic rollback at each stage, and only for an image whose signature verifies. Mgmt counts down the days on each high or critical finding of an image scan.

## Depends on

f-011, f-012, f-073
