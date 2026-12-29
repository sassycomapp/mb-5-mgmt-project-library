---
title: "ai-gateway-accounts"
updated: "2026-12-22"
doc-id: "mb-15661b59"
type: record
aliases: ["mb-15661b59"]
---
# Groq and Amazon Polly accounts for the gateway

**Settings:** on Mybizz's Groq account: a paid plan, Zero Data Retention on (Console → Settings → Data Controls), and a monthly spend limit of the US dollar equivalent of £1,700 with alerts at 50%, 75% and 90% (Settings → Billing → Limits). In Mybizz's AWS organisation: the AI services opt-out policy for all services, and an IAM user with only `polly:SynthesizeSpeech`. The Groq key and the Polly keys go into Mgmt's Vault ([[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-079/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-079/specification.md)).
- **Why it waits:** the gateway is built with Mgmt at stage 6 of the order in `mybizz-suite-design.md` section 3.
- **Released by:** David starts Mgmt's PDLF run (`planned-work/enter-pdlf.md`); every setting is in place before the first client.
