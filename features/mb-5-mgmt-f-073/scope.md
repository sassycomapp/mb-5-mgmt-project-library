---
title: "mb-5-mgmt-f-073-scope"
updated: "2026-12-17"
doc-id: "mb-d20583ee"
---
# mb-5-mgmt-f-073 — Scope

The feature's name and number are in [[[default:project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/project-suite-scope/mybizz-feature-register.md).

## Purpose

Mgmt receives every instance's heartbeat and events, runs the scheduled checks of every client instance (heartbeat age, nightly copy, restore drill, domain and certificate, the client's Cloudflare storage), warns of a client that may leave, and publishes a status endpoint that UptimeRobot checks every 5 minutes.

## Depends on

f-008, f-009, f-012, f-070, f-080
