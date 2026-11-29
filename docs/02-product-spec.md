# GTSS CRM: Product Spec v1

*November 2026. Builds on [the research brief](research/01-crm-landscape.md).*

## 1. Operating Facts (confirmed by GTSS)

| Fact | Design consequence |
|---|---|
| **All orders drop-ship** from suppliers | GTSS holds no inventory. Every order joins a customer side (PO, invoice) to a supplier side (GTSS PO, pickup). The truck leaves the supplier, not GTSS. |
| **Price = customer-specific product price + freight quoted for that order** | Price books hold product prices only. Freight is quoted per order and per lane and shown as its own line, as invoices already do. |
| **Paint ships free above a quantity threshold** and can also be ordered in smaller amounts | A free-freight rule on paint products: the order is checked against the threshold, and the quote shows "Add N cases for free freight." |
| **Price agreements are on paper** | Phase 1 includes digitizing them: photograph or scan, AI extracts the prices, a person confirms, and they become dated price-book entries. |
| **2–3 users** | Simple roles (Owner, Sales, Order Desk). Shared queues, no territory complexity. Automation does most of the work. |
| **AI agents must write in GTSS's voice** | A voice system (section 5) is a core component. |
| **Season:** distributors place orders Jan–Mar; the field season runs Mar–Jun | This sets the real deadline. Outreach must be live by early January, and the order desk must be solid before the March peak. |

## 2. The Real Deadline

The season gives us a schedule:

| Window | What must be true |
|---|---|
| **Dec 1–7** | Buy 2–3 outreach domains and set up inboxes. **They need about 21 days of warm-up**, so this is the critical path. |
| **December** | Operations core built. Paper price agreements and 2025–2026 invoice history imported. Voice profile built. |
| **Early January** | Distributor outreach live (AI drafts, a person approves). Nurture agent live. |
| **Jan–Feb** | Order desk agents in shadow mode during the order ramp, so they learn on real volume. |
| **March** | Pickup and status notifications go to auto-send before the peak. |
| **Mar–Jun** | Peak. Agents handle order-status traffic. Staff handle exceptions. |
| **Jul–Nov** | Off-season: review the year, reactivate lapsed accounts, release next year's price books, recruit new distributors for next season. |

**If outreach domains aren't warming by mid-December, distributor outreach misses the January buying window.**

## 3. Phase 1: Operations Core

### 3.1 Data Model

**Accounts and contacts**

- `account` (synced to QuickBooks Customer)
  - Fields: segment, parent account (for example Orgill → its stores), owner, terms, status.
  - Segments: distributor, buying network, member store, dealer, institution, end user.
- `location`: ship-to address, receiving hours, dock or liftgate notes, delivery contact.
- `contact`: name, role (buyer, AP, owner), email, phone, and communication preferences.

**Products and suppliers**

- `product` (synced to QuickBooks Item)
  - Fields: unit (bag, case, pallet, ton), pallet quantity, weight, supplier, and a free-freight rule.
- `supplier` (synced to QuickBooks Vendor)
  - Fields: pickup location, lead time, how to book (email or portal), and a booking contact.

**Price books**

- `price_book`: one per account, or a shared tier.
- `price_book_version`: year, effective from and to, status (draft, active, archived), source (paper scan, invoice history, manual), and who approved it.
- `price_entry`: version, product, unit price, minimum quantity, notes (for example "FOB IA").

**Freight**

- `freight_rule`, for example: paint, minimum N cases → free freight.
- `freight_quote`: per order, with origin, destination, pallets or weight, carrier or broker, amount, valid until, and the source of the quote.

**Orders and shipments**

- `order`
  - Fields: account, location, customer PO number, stage.
  - QuickBooks links: `qbo_estimate_id`, `qbo_invoice_id`, `qbo_vendor_po_id`.
- `order_line`: product, quantity, unit price at the time of the order, price source (which price-book version), and an override reason.
- `shipment`: one or more per order.
  - Fields: supplier, carrier, pickup date, pickup confirmation number, BOL, PRO, truck scheduled (yes/no and date), delivered date, POD.
- `stage_event`: a record of every stage change (who, when, note). Records are only added, never edited.

**Activity and documents**

- `activity`: email, call, note or task, linked to an account, contact or order.
- `document`: scanned price sheets, POs, BOLs, PODs, stored with the record they belong to.

### 3.2 Order Pipeline (drop-ship)

| # | Stage | Required to enter | Source |
|---|---|---|---|
| 1 | Quote sent | Product lines priced from the price book, plus a freight quote | CRM, then pushed to QuickBooks as an Estimate |
| 2 | Customer PO received | Customer PO number, with the PO document attached | Email (AI-extracted) or manual |
| 3 | Invoiced | QuickBooks invoice exists | QuickBooks sync |
| 4 | Supplier PO placed | QuickBooks vendor PO exists, with a matching customer PO number | QuickBooks sync |
| 5 | Pickup requested | Request sent to the supplier or carrier | CRM (an email template, or an agent draft) |
| 6 | Pickup confirmed | Pickup date and confirmation number | Supplier or carrier reply (AI-extracted, then confirmed) |
| 7 | Truck scheduled | Carrier, plus a PRO or BOL if available | Carrier or broker reply |
| 8 | Shipped | Picked-up date | Carrier, supplier, or manual |
| 9 | Delivered | Delivered date, with the POD optional | Carrier tracking, customer, or manual |
| 10 | Paid | Invoice balance is zero | QuickBooks sync |

**Rules:**

- A stage can't be set without its required data.
- Orders that stall raise an alert:
  - Stages 5–7 with no update for 2 business days.
  - Any open invoice past its terms.
- Each update can trigger a customer notification (section 6).

### 3.3 Screens

| Screen | Purpose |
|---|---|
| **Today** | Tasks due, stalled orders, pending agent drafts awaiting approval, warm leads to call |
| **Order board** | Kanban by stage, filters by supplier and customer, one-click "send status update" |
| **Account page** | Timeline of every touch, current price book plus history ("What did we offer them in 2025?"), open orders, receivables, contacts |
| **Price books** | Draft next year's prices, compare with this year, release; view a price trace on any quote line |
| **Price sheet import** | Upload a photo or PDF of a paper agreement, review AI-extracted lines side by side, approve |
| **Quote builder** | Pick account and products, prices fill in automatically, add a freight quote, free-freight hint for paint, push to QuickBooks |
| **Approvals** | Every AI-drafted email in one queue: approve, edit, or reject |

### 3.4 QuickBooks Sync

| System | Owns |
|---|---|
| **QuickBooks** | Customers, items, vendors, estimates, invoices, vendor POs, payments, A/R |
| **CRM** | Prices, stages, freight, shipments, contacts' roles, activities |

Sync runs:
- Nightly, a full sync.
- Every 15 minutes, changed records.
- When the CRM creates an Estimate, it pushes it to QuickBooks with explicit line prices.

The existing custom fields map directly: "P.O. Number" and "Sales Rep" on sales forms, and "Customer PO#" on POs.

**History backfill:** import 2024–2026 invoice lines to:
- seed each customer's price history,
- learn each account's reorder rhythm (which week of the season they usually order).

## 4. Phase 2: Demand Engine

### Prospect sourcing (Lead Ocean)
- Target segments: turf and landscape distributors, hardware co-ops and buying networks, farm and ag co-ops (GROWMARK is a model), paint and coatings distributors, sporting goods and team dealers, and institutions for pull-through.
- Method:
  1. Free counts first.
  2. Budgeted pulls.
  3. Remove duplicates against QuickBooks customers.
  4. Verify every email.

### Outreach
- **Sending:** 2–3 separate domains, each with 2–3 inboxes, run through Instantly or Smartlead. The CRM sends the sequences and receives replies through webhooks.
- **Limits:** 30 emails per inbox per day.
- **Compliance:** US recipients only at launch. CASL and EU rules are built in for later.
- **Sequence:** 4–6 touches over about 3 weeks, timed for preseason stocking:
  - Field-day readiness
  - Free freight on paint
  - Bulk pricing
  - Reliability during peak season

### Reply handling
1. AI sorts every reply: interested, question, not now, referral, wrong person, unsubscribe.
2. Interested or question:
   - The owner is alerted.
   - An AI-drafted reply in GTSS's voice is ready for approval.
   - Goal: a human reply within 1 business hour.
3. Not now: the lead moves to the nurture agent.

### Nurture: "stay in touch until they're ready"

| Lead state | Touch cadence |
|---|---|
| Interested, not ready | Every 3–4 weeks, timed to the season (Dec: preseason planning. Jan: lock in your spring order. Feb: last call before peak) |
| Long-term | Monthly value content: field-care tips, product spotlights, customer stories |
| Signal-triggered | Visits the pricing or catalog page, or replies → the owner gets a task and the nurture pauses |

- Every lead has a "re-check before season" date.
- Opted-in nurture contacts can also sync to Flodesk for the seasonal newsletter.

### Purchased list (~102k athletic directors in Flodesk)
- Keep it out of Flodesk sends and out of cold outreach until its origin and consent basis are confirmed.
- If it's legitimate, the best use is end-user pull-through, not distributor outreach. Re-verify it and send to it at low volume.

### Website capture
- Fix the empty sign-up forms.
- Add a "Become a distributor" form and a "Where to buy" form.
- Both feed the CRM.

## 5. The GTSS Voice System

The agents must sound like GTSS. This is built as a system, not a single prompt:

1. **Collect real examples**
   - 50–200 sent emails from the GTSS mailbox: quotes, follow-ups, order updates, friendly check-ins.
   - Past Flodesk campaigns.
   - The owner's own phrasing.
2. **Voice profile.** A short written guide covering:
   - Tone: direct, helpful, knows the field.
   - Typical openers and sign-offs.
   - Words GTSS uses and avoids.
   - How it talks about price and freight.
   - How formal to be with distributors and with schools.
3. **Example library.** 3–5 approved examples for each situation:
   - First outreach
   - Follow-up
   - "Not now" check-in
   - Quote
   - Order update
   - Payment reminder
4. **Scoring.** Every draft is scored against the voice profile before it reaches the approval queue. Low scores are redrafted.
5. **Learning from edits.** When a person edits a draft, the edit is saved. Recurring edits update the voice profile monthly.
6. **Who the email comes from:**

| Email type | Sent as |
|---|---|
| Outreach and sales follow-ups | The named GTSS person, after that person approves the draft. Human-approved, so it is the person's email. |
| Order updates and reminders | "GameTime Order Desk", identified as an automated assistant, with a person available on request. |

## 6. AI Agent Roster (phased)

| Agent | Phase | Job | Launch autonomy |
|---|---|---|---|
| **Price Sheet Reader** | 1 | Turns paper agreements and emailed POs into structured data | Always needs approval |
| **Order Status Notifier** | 1 → 3 | Sends "PO received / pickup confirmed / truck scheduled / shipped" updates at stage changes | Drafts first. Auto-sends from March once approval rates are high. |
| **Follow-up Drafter** | 2 | Drafts replies to warm leads in GTSS's voice | Always needs approval |
| **Nurture Agent** | 2 | Seasonal stay-in-touch messages until a lead is ready | Drafts first. Auto-sends within frequency limits once proven. |
| **Reorder Agent** | 3 | "You usually order in early February. Want to lock in this year's load?" Based on each account's history. | Drafts, then auto-sends within limits |
| **Inbox Triage and Order Desk** | 3 | Answers "where's my order" from the order record | Drafts first. Auto-sends for verified customer contacts. |
| **AR Reminder** | 3 | Polite payment reminders | Auto-sends for routine steps. Hands off to a person at 30+ days. |

**Guardrails (all agents):**

| Guardrail | Detail |
|---|---|
| Facts come only from the database | Prices, dates and confirmation numbers come from records, never from the model's memory |
| Each customer sees only their own data | No agent can read or send another account's information |
| Inbound email is treated as untrusted | Prevents instructions hidden in incoming emails from steering an agent |
| Message limits | No more than 1 proactive message per contact per week |
| Automatic pauses | Outreach stops when an order or payment issue is open |
| Accountability | Full audit log and an off switch for each agent |
| Never automated | Discounts, credits and term changes always go to a person |

## 7. Technical Plan

| Layer | Choice |
|---|---|
| App | Next.js and TypeScript, desktop and tablet friendly |
| Data | Supabase (Postgres with row-level security, auth, file storage, scheduled jobs) |
| Integrations | QuickBooks Online API, Gmail and Calendar API (Google Workspace), Lead Ocean API, Instantly or Smartlead API, Flodesk API, Buffer API (Phase 4) |
| AI | Claude via the API. A smaller model sorts and extracts; a larger model drafts. The agents use CRM tools through a small internal tool layer. |
| Hosting | Vercel or Railway for the app, Supabase for data. About $50–150/month at this scale, plus sending tools of about $100–250/month. |

## 8. Decisions Needed From GTSS

1. **Freight booking.** Who books the truck today: GTSS, the supplier, or the customer? Do you use a broker? Which suppliers send pickup confirmations, and how (email, phone)?
2. **Outreach domains.** Approve buying 2–3 look-alike domains now, for example `gametimesportsystems.co` or `getgametimesports.com`, so warm-up starts in time.
3. **Voice samples.** Which mailbox holds the best examples of GTSS emails, and can the voice builder read its sent mail?
4. **The purchased list.** Where did the ~102k athletic-director list come from, and was opt-in consent collected?
5. **Hosting.** Create a new Supabase project for the CRM (it will appear under your Supabase account).
