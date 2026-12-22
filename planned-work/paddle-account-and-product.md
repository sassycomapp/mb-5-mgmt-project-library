---
title: "paddle-account-and-product"
updated: "2026-12-22"
doc-id: "mb-d0deb1d2"
---
# Paddle account and product

**Paddle:** Paddle applies to `mb-5-mgmt` only. Open Mybizz's Paddle account and complete Paddle's approval; create the subscription product (£119 a month before tax, the annual price at 10 times the monthly price, assisted setup as a one-off price of one month's price), limited to Mybizz's markets ([[[default:shared-features/shared-f-013/specification|Client Billing]]](C:/dev/project-library-global/shared-features/shared-f-013/specification.md)); in Paddle's sandbox, one test checkout with a price override, recorded in Client Billing section 2; set payment recovery to retry for 30 days and then leave the subscription past due; set the default payment link; let a price's quantity run from 1 to 12; subscribe `/_/api/paddle` to the notifications of Client Billing section 1.3; confirm in the sandbox that a price change two hours before renewal keeps the renewal date, and that a one-off transaction pays a charged-back amount; the accountant confirms how Paddle's reverse invoices go on the VAT return.
- **Why it waits:** only Mgmt uses Paddle, and Mgmt is built at stage 6 of the order in `mybizz-suite-design.md` section 3.
- **Released by:** David starts Mgmt's PDLF run (`planned-work/enter-pdlf.md`).
