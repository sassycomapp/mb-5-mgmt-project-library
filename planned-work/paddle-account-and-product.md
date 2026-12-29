---
title: "paddle-account-and-product"
updated: "2026-12-24"
doc-id: "mb-d0deb1d2"
type: record
aliases: ["mb-d0deb1d2"]
---
# Paddle account and product

**Paddle:** Paddle applies to `mb-5-mgmt` only. Open Mybizz's Paddle account and complete Paddle's approval; create one Paddle product for each Mybizz product, with one price for each plan it sells, each before tax, in pounds with the other market currencies as price overrides (Client Billing section 1.1), the amounts in US dollars, Canadian dollars and euros agreed with David before the prices are created: Mybizz-CS, Mybizz-Subs and Mybizz-Ecom £119 a month or £1,190 a year, and Enterprise £299 a month or £2,990 a year; Mybizz-FDA £45 a month, with no annual price; for each product except Mybizz-FDA, assisted setup as a one-off price of one month's price, limited to Mybizz's markets ([[[default:shared-features/shared-f-013/specification|Client Billing]]](C:/dev/project-library-global/shared-features/shared-f-013/specification.md)); in Paddle's sandbox, one test checkout with a price override, recorded in Client Billing section 1.1; set payment recovery to retry for 30 days and then leave the subscription past due; set the default payment link; let a price's quantity run from 1 to 12; subscribe `/_/api/paddle` to the notifications of Client Billing section 1.3; confirm in the sandbox that a price change two hours before renewal keeps the renewal date, and that a one-off transaction pays a charged-back amount; the accountant confirms how Paddle's reverse invoices go on the VAT return.
- **Why it waits:** only Mgmt uses Paddle, and Mgmt is built at stage 6 of the order in `mybizz-suite-design.md` section 3.
- **Released by:** David starts Mgmt's PDLF run (`planned-work/enter-pdlf.md`).
