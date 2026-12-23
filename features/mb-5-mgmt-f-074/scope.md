---
title: "mb-5-mgmt-f-074-scope"
updated: "2026-12-23"
doc-id: "mb-ad528296"
---
# mb-5-mgmt-f-074 — Scope

The feature's name and number are in [[[default:docs-platform/project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md).

## Purpose

Mgmt runs Mybizz's application servers: it gives each server its work, places and moves client containers, adds and rebuilds servers, grows the database service and rebuilds it after a loss, sets up the Enterprise server, holds the platform keys and serves the Google and WhatsApp relay.

## Parts

- .1 The provisioning runner
- .2 Servers, places and container moves
- .3 The database service
- .4 Platform keys
- .5 The Google and WhatsApp relay

## Rules

### f-074.1 The provisioning runner

1. A server's runner calls Mgmt over HTTPS; Mgmt never calls a server, and no server opens a port for it. No server holds an Anvil Uplink key.
2. Each server has its own token, of which Mgmt keeps only the hash, and reaches only its own jobs and its own report. A token is replaced every year without the developer, and revoked when its server is removed.
3. The runner carries out only its fixed functions, with checked arguments, and never a free-form command.
4. A secret in a job is encrypted while the job waits and is erased when the job ends. A settings file passes from server to server encrypted to the receiving server's key, which Mgmt cannot read.
5. No container can reach the server's metadata service or the runner's files.

### f-074.2 Servers and places

6. A server holds 12 places: a 1 GiB container takes one and a 2 GiB container two. Every project keeps at least 2 free places; a server is added when 2 or fewer remain.
7. A container above 80% of its memory is raised from 1 GiB to 2 GiB; when its server has no free place, it moves to one that has. A 2 GiB or Enterprise container is not raised: the developer is messaged.
8. Moving a client's container changes neither its database, its domain nor its image, and the old container is removed only once the new one passes its health check.
9. A rebuilt server recreates each client's container from its image and its encrypted settings copy. The backup private key is entered by the Owner for that one rebuild and is never stored.
10. An Enterprise client has its own server and a test copy (f-011), set up and removed by Mgmt at a time agreed with the client.

### f-074.3 The database service

11. The service is raised to its next stage in the Sunday 06:00 UK window as the number of active clients reaches 60 and 130, and is never reduced. The developer is messaged when its storage passes 80%.
12. After the loss of the service, Rebuild restores every client into a new one from the client's latest nightly copy, and reports each client restored or failed.

### f-074.4 Platform keys

13. Each Hetzner, Ubicloud, Paddle and Groq API key and the Polly keys are replaced every year; the developer is told 14 days before it is due.

### f-074.5 The relay

14. The Google callback forwards a code only to the instance whose signed `state` it carries, and keeps no code or token.
15. The WhatsApp relay forwards to each instance only the entries of its own number, only when Meta's signature is right, and keeps no message content. A number connected to one client cannot be connected to another.

### Everywhere

16. Only Mgmt's Owner sees these screens, and every action that changes a server, the database service or a key asks for a fresh second factor. Every action and automatic change is written to the audit record (f-080).

## Limits

- Releases are f-072's; client creation, suspension and exit are f-071's; the server report's intake and its alerts are f-073's; data transfer and the other fair-use limits are f-075's; the plan and its price are f-076's; insurance and staffing reminders at clients 20 and 25 are f-081's.

## Depends on

- f-002 Mgmt's Vault; f-008 restore from backup; f-011 the platform and test copy; f-012 management and instance channels; f-018 email; f-031 calendar connection; f-046 WhatsApp; Mgmt's f-070, f-071, f-072, f-073, f-080.
