# GameTime Sports Systems CRM: Research Brief

*November 2026. Research input for the build phase.*

**The company.** GameTime Sports Systems (GTSS) is a small wholesaler of athletic-field products: marking powder and paint, infield mix and conditioners, field equipment. It sells in bulk to distributors, dealers and institutions. It runs on Google Workspace, QuickBooks Online Plus, Flodesk (email) and Lead Ocean (B2B data).

## Executive Summary

**The opportunity.** GTSS needs three things that no single product delivers at its size:

1. **A demand engine.** Find, warm up and convert new distributors and bulk buyers, and create end-user pull-through.
2. **An operations core.** Price books per customer and year, and order tracking from PO to truck to paid.
3. **AI agents.** Answer order questions and keep customers reordering with minimal human effort.

Off-the-shelf options are either too heavy (NetSuite costs $50k–100k in year one) or cover one piece only (HubSpot for marketing, SOS Inventory for orders, Freightview for freight).

**Recommendation.** Build a lean, custom CRM on top of QuickBooks. Don't replace QuickBooks.

- **The CRM owns:** prices, order stages, freight, relationships, campaigns and agents.
- **QuickBooks owns:** invoices, payments and A/R.
- **Integrate rather than rebuild:** Lead Ocean (data), a cold-email sending platform, Flodesk (opted-in nurture), Buffer (social) and Gmail.

**Three findings shape the design:**

1. **Price history is GTSS's biggest operational gap.** QuickBooks price levels are turned off. Customer prices live in free-text notes, for example `FMP $3.95/bag fob IA (7/9/22)`. QuickBooks price rules can't be read through the API and can't report which customer got which price. The CRM must hold this history.
2. **QuickBooks has no sales order and no shipment record.** The fields that matter (pickup date, carrier confirmation number, truck scheduled) exist nowhere today. Every order-status question becomes a manual lookup.
3. **Flodesk is the wrong tool for cold outreach.** Of its 108,545 contacts, about 102,000 come from one purchased list. Cold email must run on separate domains with strict send limits, so the main gametime domain, which also carries invoices and order emails, stays healthy.

---

## 1. What We Learned From GTSS's Own Systems

| Source | Finding | Design implication |
|---|---|---|
| QuickBooks | About 200 invoices, 200 estimates and 200 vendor POs a year | Low volume, so every order can be synced and tracked end to end |
| QuickBooks | Order flow: customer Estimate, then Invoice, then a vendor PO to the supplier (U.S. Silica, Dun-Rite and others) | Each order links three documents: customer PO, GTSS invoice and supplier PO |
| QuickBooks | Freight billed as a line item; pallets noted in free text | Freight and shipment need their own structured record |
| QuickBooks | Custom fields already in use: "P.O. Number", "Sales Rep" and "Customer PO#" | Map these directly. The API reaches only the first 3 custom fields. |
| QuickBooks | Price levels off; prices kept in customer notes | Price books live in the CRM and push explicit line prices to QuickBooks |
| QuickBooks | Customer mix: turf and landscape distributors, the Orgill network (stores as sub-customers), paint companies, GROWMARK, schools, municipalities, leagues | Segment model: distributor, buying network and member store, dealer, institution, end user |
| Flodesk | 108.5k active contacts: a purchased athletic-director list (~102k), SFMA show lists (2019–2026), Park & Rec (3,076), Distributors (358), NYSSFA (228) | Flodesk is for opted-in nurture only. Don't send the purchased list from it. |
| Flodesk | One campaign in the last 12 months: 792 recipients, 50% opens, 7.6% clicks | The engaged list is strong and underused. Quick win: a regular seasonal newsletter. |
| Flodesk | 4 new sign-ups in 30 days; website sign-up segments empty | Website lead capture is broken or missing. Fix it early. |
| Lead Ocean | Lifetime plan with large monthly capacity | Data cost isn't the constraint. Sending reputation is. |

## 2. Market Landscape: What to Borrow

### Legacy wholesale and ERP systems (NetSuite, Acumatica, Business Central, Odoo, Zoho, Shopify B2B, Pepperi)

1. **Draft-then-release price worksheets (Acumatica).** Prepare all 2027 pricing as a draft, review it, then release it with one effective date. Never edit live prices.
2. **Date-effective prices with no overlap.** One active price per customer and item on any given date. Every price ever offered is kept.
3. **Layered price resolution with an "explain this price" trace (NetSuite).** The order is: customer contract, then customer tier, then base list, then quantity break. Show the rep which layer won.
4. **Freeze the price on every quote and order line.** That gives a permanent record of what was offered to whom, and when.
5. **Company → Location (Shopify B2B).** Each ship-to has its own terms, dock notes and receiving hours. This fits Orgill stores and multi-site distributors.
6. **Tiers plus small override lists, not one price book per customer** (Salesforce's own warning).
7. **Reorder-cadence prediction (Proton.ai).** Learn each customer's buying rhythm from invoice history and flag accounts that are overdue.
8. **Dealer portal (Pepperi, Now Commerce).** Self-serve reorders at contracted prices, plus order status and documents.

### Modern CRMs (HubSpot, Salesforce, Pipedrive, Attio, Close, Affinity, Day.ai, Lightfield)

1. **One timeline per account.** Every email, call, quote, order and shipment in one stream (HubSpot).
2. **Every deal needs a next step.** Stalled deals get flagged (Pipedrive).
3. **Stage gates.** "Pickup confirmed" can't be set without a carrier and confirmation number (Zoho Blueprint).
4. **Auto-capture from Gmail and Calendar.** AI suggests field updates and a person approves them (HubSpot, Attio, Day.ai).
5. **Saved views as work queues**, for example "Today's call list" (Close).
6. **AI proposes, a person approves.** The audit trail and undo are built in (Attio, Day.ai).
7. **An open API and an MCP server**, so Claude can work directly in the CRM (HubSpot, Affinity, Twenty).

### Traps to avoid

- **Treating QuickBooks as the price source of truth.** QuickBooks price rules can't be read or written through the API.
- **Tracking an order's stage as a single field with no history.** Every stage change should be a logged event.
- **Assuming one shipment per order.** Split shipments and partial loads happen.
- **Building ERP features GTSS doesn't need:** manufacturing planning, warehouse management, a general ledger.
- **Two-way sync without clear field ownership.**
- **Silent automation failures.** Every run needs a log and an alert.
- **Selling AI as autonomy before the data is clean** (the Salesforce Agentforce backlash).

## 3. Module Design

### A. Operations core (build first)

**Accounts and contacts**
- Segments: distributor, buying network and member store, dealer, institution, end user.
- Parent and child accounts (Orgill to its stores).
- Locations, rep owner, terms. Synced from QuickBooks customers.

**Price books**
- Base list, customer tiers, and contract lists per customer.
- Annual versions with effective dates.
- Draft, review, release workflow, plus the price trace.
- One-click "What did we offer X in 2025?"

**Orders**
- One record ties together the customer PO, the QuickBooks estimate and invoice, and the supplier PO.
- Stages, each one logged:

| # | Stage | What has to be true |
|---|---|---|
| 1 | Quote sent | Estimate sent to the customer |
| 2 | Customer PO received | PO number recorded |
| 3 | Invoiced in QuickBooks | Invoice created |
| 4 | Supplier PO placed | QuickBooks PO sent to the supplier |
| 5 | Pickup requested | Pickup asked for |
| 6 | Pickup confirmed | Pickup date and confirmation number recorded |
| 7 | Truck scheduled | Carrier, PRO and BOL recorded |
| 8 | Shipped | Load picked up |
| 9 | Delivered | POD recorded |
| 10 | Paid | Payment status pulled from QuickBooks |

**Shipments**
- Carrier, mode (LTL, truckload, customer pickup), pallets, freight quote vs. actual.
- Pickup window, confirmation number, BOL, PRO and tracking link.
- Several shipments per order.

**Activity timeline**
- Gmail and Calendar auto-logging, notes and tasks.

### B. Demand engine

**Lead Ocean sourcing**
- Run a free count first, then pull within budget.
- Remove duplicates and verify emails.
- Record where each contact came from and when.

**Consent and suppression ledger**
- Each contact's jurisdiction and the lawful basis for contacting them.
- A global do-not-contact list synced to every sending tool.

**Cold outreach**
- Through Instantly or Smartlead's API, on separate sending domains.
- The CRM orchestrates the sequences, and sending replies flow back in.

**AI reply triage**
- Each reply is sorted: interested, question, not now (snoozed), referral, unsubscribe.
- Low-confidence replies go to a person.

**Lead scoring and handoff**
- Score on fit plus real engagement: replies, verified clicks, pricing and catalog page visits. Opens are ignored.
- A warm lead gets an owner, a task and an alert, with a 1-business-hour target for positive replies.

**Nurture**
- Engaged and opted-in contacts move to Flodesk for seasonal content: preseason ordering windows, field-care tips, new products.

**Key-account (ABM) workspace for the top 25–50 distributors**
- Who's on the buying committee.
- Engagement across the whole account.
- Which dealers sit downstream of each distributor.

**Social program**
- An AI content calendar built around sports seasons, with approval before posting.
- Publishing through Buffer's API.
- Ambassador and UGC tracking, and UTM links on everything.

**Pull-through tracking**
- "Where to buy" and dealer-locator searches.
- Regions where there's demand but no dealer become distributor-recruiting targets.

### C. AI agent layer

| Agent | Job | Autonomy at launch | Key guardrails |
|---|---|---|---|
| Inbox Triage | Classify inbound email, identify customer, route | Full (internal only) | Unknown senders go to a person |
| Order Desk | "Where's my order", pickup date, confirmation numbers, invoice copies | Drafts for approval, then auto-send | Verified sender only; sees only that customer's data; numbers come from the database |
| Pickup Notifier | Proactive "pickup confirmed / truck scheduled / shipped" updates | Auto-send after a trial period | Template-based; one message per event |
| Quote Assistant | Specs and that customer's price-book lookups; drafts quotes | Specs auto; quotes need approval | Prices only from the price book; discount requests escalate |
| PO Intake | Read emailed POs and create a draft estimate or invoice | Approval required | Flags unknown items, price mismatches, ship-to changes |
| Reorder Agent | Nudges accounts due or overdue on their buying cycle | Drafts, then auto within limits | Frequency cap; paused if an issue or dispute is open |
| AR Reminder | Friendly payment reminders with a payment link | Auto for routine steps | Stops when paid; goes to a person at 30+ days |

**Non-negotiables for the agents:**

| Rule | How |
|---|---|
| Facts come from the database, never the model | Numbers and dates are filled into templates. A validator blocks any figure not returned by a tool. |
| Each customer sees only their own data | Enforced in the database (row-level security) |
| Inbound email is untrusted | Agents can only reply on the verified thread and can only create drafts |
| Customers always know it's an AI | It identifies itself and offers a person on request |
| No autonomous commitments | Price exceptions, credits, returns and payment-term changes always go to a person |
| Everything is auditable | Full audit log, with a kill switch per agent |

**Rollout:**

| Phase | What happens | Moves on when |
|---|---|---|
| 1 | Shadow: AI drafts, staff approve | A message type reaches about 95% approved-without-edit over 100+ samples |
| 2 | Auto-send for that message type | Results stay in line under ongoing spot-checks |
| 3 | Proactive outreach | Within caps |

**Cost.** Vendor equivalents (HubSpot, Intercom, Zendesk) charge $0.50–$2 per resolved conversation. A self-built Claude agent costs cents per conversation, and GTSS keeps the data and the logic.

## 4. Demand Generation: Rules and Benchmarks

### Deliverability rules (required by Google, Yahoo and Microsoft)

- **Authentication:** SPF, DKIM and DMARC on every sending domain.
- **Unsubscribe:** one-click unsubscribe in every message.
- **Spam rate:** below 0.3% (target below 0.1%).
- **Sending domains:** cold email goes from look-alike domains, never the main domain.
- **Mailboxes:** 2–3 inboxes per domain, 30–50 sends per inbox per day.
- **Warm-up:** at least 21 days before full volume.
- **Bounces:** auto-pause any inbox above 2%.

### Compliance

| Region | Rule |
|---|---|
| United States (CAN-SPAM) | Physical address, honest subject lines, opt-out honored within 10 business days. Fines up to $53,088 per email. |
| Canada (CASL) | Consent evidence required. A purchased list doesn't qualify. Canadian contacts are blocked by default. |
| EU and UK | Germany blocked by default; elsewhere, a documented legitimate interest. |
| Consumers | End users are marketed to only on an opt-in basis, never with cold email. |

### Channel conflict

Institution and end-user leads go to the local dealer when one exists. This protects distributor relationships.

### Benchmarks (2025–2026, directional)

| Metric | Benchmark |
|---|---|
| Cold email replies | About 3.4% average, top quartile 5.5%+. Plan for 1–3%, with about a third of replies positive. |
| Lead to sales-qualified | About 13% median |
| B2B cost per lead | About $42 via email, about $200 average B2B |
| Sizing example for GTSS | 3 inboxes × 30 a day ≈ 2,000 sends a month ≈ 30 warm leads a month, about $5–15 each, on $150–400 a month in tools |

## 5. Recommended Stack

| Layer | Choice | Why |
|---|---|---|
| App | Next.js and React (TypeScript) | Fast to build; works on desktop and tablet |
| Database, auth, files | Supabase (Postgres, row-level security) | Strong per-customer data isolation for the agents |
| Accounting | QuickBooks Online (keep it) | It stays the system of record for invoices, A/R and payments |
| Email and calendar | Google Workspace (Gmail and Calendar APIs) | Auto-logging; agent replies send from the order desk mailbox |
| B2B data | Lead Ocean | Already licensed (lifetime) |
| Cold sending | Instantly or Smartlead (via API) | Warm-up, inbox rotation, reply webhooks. Don't build this. |
| Nurture and newsletters | Flodesk (opted-in only) | Already in place, and the engaged list performs well |
| Social | Buffer API | Free public API with MCP support |
| AI | Claude (small model for triage, larger for drafting) | Agents call CRM tools through an MCP server |

**Build vs. buy:**

- **HubSpot:** gets marketing, but none of the price books, freight or order stages.
- **NetSuite:** gets everything, at 10–20x the cost and complexity.
- **Twenty (open source):** has a good UI, but its AGPL license and fixed object model work against a wholesale design.

A lean custom core on Supabase, synced with QuickBooks, fits best.

## 6. Proposed Phasing

| Phase | Scope | Outcome |
|---|---|---|
| **1. Operations core** | QuickBooks sync, accounts and segments, price books (import the 2025–2026 prices from notes and invoices), order and shipment tracking board | One place to see every price offered and every order's stage |
| **2. Demand engine** | Lead Ocean import, consent ledger, sending-domain setup, sequences, reply triage, scoring and handoff, Flodesk nurture sync, website capture fix | Steady flow of warm distributor and dealer leads |
| **3. AI agents (shadow, then live)** | Inbox triage, Order Desk, Pickup Notifier, then Reorder, AR and PO Intake | Order questions answered without staff time; reorders prompted automatically |
| **4. Growth** | Key-account workspace, social calendar via Buffer, pull-through tracking, dealer portal | Scaled demand and self-serve reordering |

## 7. Open Questions for GTSS

1. **Team:** How many people will use it, and what roles (owner, sales, order desk, bookkeeper)?
2. **Fulfilment:** Is fulfilment always drop-ship from suppliers, or is some stock held? Who books freight today, and with which carriers or brokers?
3. **Pricing:** Are prices set per customer per year, per product line, or per freight zone (FOB point)? Are there volume or truckload breaks?
4. **Data sources:** Where do current price agreements live besides QuickBooks notes (spreadsheets, emails)?
5. **Purchased list:** What is the "DataSeek_AD_List", and what consent basis came with it?
6. **Demand-gen targets:** Which distributor categories and regions? Any to avoid because of channel conflict?
7. **Agent mailbox:** Which inbox should the agents work from (for example orders@)?
8. **First milestone:** Is there a target date, for example ahead of the spring field-prep ordering season?

---

### Key Sources

**Market research**
- Acumatica effective-dated pricing: https://help.myob.com.au/advanced/Docs/Published/UserGuide/Prices_Reviewing_Sales_Prices_Effective_Period.html
- NetSuite pricing precedence: https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_N2182485.html
- QuickBooks custom fields API limits: https://developer.intuit.com/app/developer/qbo/docs/workflows/create-custom-fields
- Shopify B2B catalogs: https://help.shopify.com/en/manual/b2b/catalogs
- Proton.ai reorder models: https://www.proton.ai/blog/distribution-reorder-models-increase-revenue
- MDM/NAW distributor AI survey 2026: https://www.descartes.com/sites/default/files/media/documents/2026-05/MDM-NAW-Research-Paper-In-Pursuit-of-Value-Where-400-Distributors-are-Investing-in-AI-Today-April-2026.pdf
- HubSpot Customer Agent pricing: https://www.hubspot.com/company-news/hubspots-customer-agent-and-prospecting-agent-now-you-pay-when-the-task-is-complete
- Gartner on agentic AI cancellations: https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027
- Air Canada chatbot liability: https://www.americanbar.org/groups/business_law/resources/business-law-today/2024-february/bc-tribunal-confirms-companies-remain-liable-information-provided-ai-chatbot/

**Email rules and benchmarks**
- Google sender requirements: https://support.google.com/mail/answer/81126
- Microsoft bulk sender rules: https://support.microsoft.com/en-us/outlook/fix-ndr-error-550-5-7-515-in-outlook-com
- CAN-SPAM: https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business
- CASL: https://crtc.gc.ca/eng/com500/guide.htm
- Cold email benchmarks 2026: https://instantly.ai/cold-email-benchmark-report-2026
- Buffer API: https://buffer.com/resources/buffer-api-is-here/

*Vendor figures are mostly vendor-reported and directional.*
