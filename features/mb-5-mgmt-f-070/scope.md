---
title: "mb-5-mgmt-f-070-scope"
updated: "2026-12-17"
doc-id: "mb-1f182489"
---
# mb-5-mgmt-f-070 — Scope

The feature's name and number are in [[[default:project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/project-suite-scope/mybizz-feature-register.md).

## Purpose

Mgmt keeps one registry record for every client of every product: its client reference number, product, instance address, management token, subscription state, plan, referrer, sizes and latest heartbeat. Mgmt keeps the client details the Owner may change, the records Mybizz must retain for legal and financial reasons, and an append-only amendment log of every change. Mgmt copies its own records daily to Mybizz's own R2 bucket.

## Depends on

f-003, f-012, f-013
