---
title: "mb-5-mgmt-f-076-scope"
updated: "2026-12-17"
doc-id: "mb-81538e2f"
---
# mb-5-mgmt-f-076 — Scope

The feature's name and number are in [[[default:project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/project-suite-scope/mybizz-feature-register.md).

## Purpose

Mgmt receives every Paddle billing notification, stores it in Mybizz's own R2 bucket, keeps each client's plan and payment state, suspends and then exits a client that does not pay, records every referral and turns confirmed referrals into a discount on the referring client's next annual renewal, and sends each instance its plan summary.

## Depends on

f-013, f-070, f-071
