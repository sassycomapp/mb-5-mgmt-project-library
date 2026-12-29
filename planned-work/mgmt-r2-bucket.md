---
title: "mgmt-r2-bucket"
updated: "2026-12-24"
doc-id: "mb-380752c6"
type: record
aliases: ["mb-380752c6"]
---
# Mybizz's own R2 bucket for Mgmt

**Mybizz's own R2 bucket for Mgmt**, in Mybizz's Cloudflare account, which holds Paddle's billing notifications (`paddle/`) and the daily copy of Mgmt's records (`records/`).
- **Why it waits:** only Mgmt uses the bucket, and Mgmt is built at stage 6 of the order in `mybizz-suite-design.md` section 3.
- **Released by:** David starts Mgmt's PDLF run (`planned-work/enter-pdlf.md`).
