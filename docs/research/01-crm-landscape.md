# GTSS CRM: Research Brief

*November 2026. This brief is the research input for the GTSS CRM build.*

## Executive Summary

We studied 17 products across three groups:

- **Established platforms:** Salesforce, HubSpot, Dynamics, Zoho, Pipedrive and monday.
- **AI-native and relationship-first CRMs:** Attio, Folk, Twenty, Close, Copper, Affinity, Day.ai, Lightfield, Clay, and Notion or Airtable used as a CRM.
- **Event-industry tools:** Momentus, a2z/Personify, Map Your Show, Cvent, Bizzabo, Swoogo and ShowCycle.

**Three conclusions drive the design:**

1. **Generic CRMs don't fit event sales.** Shows sell booths and sponsorships, which are physical, exclusive and sold again every year, often to multi-company buying groups. ShowCycle exists because Salesforce needs trade-show add-ons to handle this. That gap is our opportunity.
2. **Adoption is decided by how little reps have to type.** Reps spend about 60% of their week on non-selling work (Salesforce State of Sales). Fewer than half of sellers trust their CRM data (Gartner). The winning products capture activity automatically and let the AI *propose* updates for a human to approve.
3. **AI is only useful on clean, structured data.** The backlash against Salesforce Agentforce is a warning. Release summaries, field extraction and drafting first. Allow autonomous actions only with approval, an audit trail and a way to undo them.

**Recommendation:** build a focused, events-native CRM on a custom core, and borrow proven patterns rather than forking a whole platform (see section 6).

---

## 1. Ideas Worth Stealing

| # | Idea | Source | Why it matters to GTSS |
|---|---|---|---|
| 1 | **Unified activity timeline** that rolls up from contact to company to deal | HubSpot | One place to see every touch with an exhibitor across all years |
| 2 | **Labeled many-to-many associations** ("Billing party", "Agency", "Champion") | HubSpot | Shows the agency, exhibitor and stand-builder relationships between companies |
| 3 | **Object + List split**: one company can be in several pipelines, each with its own stage | Attio | One account can be in the Exhibitor 2027, Sponsor 2027 and Webinar pipelines at once |
| 4 | **Mandatory next activity** and flags on stale ("rotting") deals | Pipedrive | No exhibitor goes quiet before rebooking |
| 5 | **Stage gates**: a deal can't move forward until required fields or approvals are in place | Zoho Blueprint | Example: "Contracted" requires a signed contract and deposit date |
| 6 | **Auto-capture of email and calendar**, with AI-suggested field updates the rep accepts in one click | HubSpot, Attio, Day.ai | Removes most of the data-entry burden |
| 7 | **AI proposes, human approves**, with the source cited and one-click rollback | Attio, Day.ai | AI the team can trust |
| 8 | **AI columns**: a field defined by a prompt, filled in bulk across a list | folk, Clay, Attio | Examples: "Exhibitor fit score" or "Last year's booth complaint", filled automatically |
| 9 | **Retroactive fields**: a new field is filled in from past emails and transcripts | Lightfield | Questions can be asked of history captured before the field existed |
| 10 | **Team-wide relationship graph** with alerts when a relationship goes quiet | Affinity | Shows who at GTSS knows the decision-maker and which relationships are fading |
| 11 | **Saved views as work queues** with keyboard auto-advance | Close | Each rep gets a daily call list |
| 12 | **Cmd+K command bar**, spreadsheet and kanban views, configurable record pages | Attio, Twenty | Fast for the people who use it every day |
| 13 | **Bring-your-own-LLM** with AI cost shown per feature | Zoho | No metered credit surprises |
| 14 | **MCP server and open API from day one** | Twenty, Affinity, HubSpot | Claude and other agents can work directly in the CRM |

## 2. Traps to Avoid

1. **Tier cliffs and paywalled basics.** HubSpot's jump from Starter to Pro is about 13x per seat, and custom objects are Enterprise-only. Internal users who hit permission or seat walls stop entering data.
2. **Configuration sprawl.** Salesforce and Dynamics run several overlapping automation engines. We will have one admin surface and one automation engine.
3. **Silent automation failures** (monday). Every automation run needs a visible log and a failure alert.
4. **AI sold as autonomy on dirty data** (Agentforce). Data quality and audit come first; agents come later.
5. **Schema-less looseness** (monday boards) or **schema-poor simplicity** (Pipedrive has no custom objects). We need typed objects and real relationships from the start.
6. **Desktop-only.** A CRM that can't work on a tablet on the show floor misses rebooking, which is the most valuable moment of the year.

## 3. What Is Different About Event and Exhibition Sales

- **The annual cycle:**
  1. Priority points close-out
  2. Space draw or booth selection
  3. Contract and deposit
  4. Balance due
  5. Exhibitor manual and service orders
  6. The show itself, with onsite rebooking
  7. Post-show ROI report
  8. Renewal
- **Inventory is physical and exclusive.** A booth has a number, a size, a type (corner or island) and a price per m² or ft². Sponsorship packages have slot limits and category exclusivity. Nothing can be sold twice.
- **Accounts span many events and many years.** The history that matters is points, spend, booth locations and payment behavior.
- **Several companies can be on one deal.** The contracting party (often an agency), the paying party, the exhibiting brand, the stand builder and any co-exhibitors can all be different companies.
- **Money is complex:** deposits, installment plans, cancellation penalties, multiple currencies and VAT for EU fairs.
- **Proof of ROI drives renewal.** Sponsors who can't prove ROI don't renew (Bizzabo). Lead and badge-scan data has to feed a report for each exhibitor.
- **Onsite rebooking is the moment that matters most.** Map Your Show reports that pausing sales until after the show lowers rebooking rates.

Today this work lives in spreadsheets ("12 Excel tabs, 9 inbox versions, 47 rows of TBD"), with data split across several platforms.

## 4. Proposed Module Map

### Tier 1: Core (MVP)
- **Accounts, contacts and labeled relationships.** Company hierarchy and roles (exhibitor, agency, billing, stand builder), with duplicate detection that is aware of those roles.
- **Event model.** Brand, then event, then edition (for example "Show X 2027"). Every deal belongs to one edition, and "Rebook from last year" is one click.
- **Pipelines and deals.** Kanban view, stage gates, a mandatory next activity and a weighted forecast.
- **Activity timeline and auto-capture.** Gmail and Microsoft 365 email and calendar sync, notes and tasks.
- **Views and search.** Table, kanban, saved views, Cmd+K, import and export.
- **Permissions and audit.** Roles, field history and a full audit log.

### Tier 2: Events Engine
- **Floor-plan inventory.** Booth status (available, held, contracted, paid), hold expiry and protection against double-selling. Syncs with ExpoFP, Map Your Show or Swoogo.
- **Sponsorship catalog.** Tiers, slot limits, exclusivity and tracking of deliverables.
- **Contracts and payments.** Templates and e-signature, deposit and installment schedules, sync with QuickBooks, and payment status shown on the deal.
- **Rebooking workflow.** Onsite tablet mode, rate lock, a renewal-due list, and rebooking rate compared with last year.
- **Edition dashboard.** Sold vs target in m² or ft² and in currency, pacing against prior years, broken down by rep and hall.

### Tier 3: Intelligence
- **AI assistant.** Record and meeting summaries, email drafting, and suggested field updates the rep approves.
- **AI columns and retroactive fields.**
- **Natural-language reporting.** For example: "Which 2026 exhibitors haven't rebooked?"
- **Relationship graph.** Warm-intro paths and alerts when relationships go quiet.
- **Attendee-to-prospect pipeline.** Score Swoogo registrants and badge scans as future exhibitors or sponsors.
- **Exhibitor ROI report.** Supports the renewal conversation.
- **Priority points engine.** Configurable rules for earning, forfeiting and overriding points, which set the space-selection order.
- **MCP server.** Lets Claude and other agents read and act in the CRM, with approval.

## 5. Adoption Principles (Design Rules)

1. **Reps shouldn't have to type what the system can capture.** Every required field has to justify itself.
2. **Reps get value first.** The daily call list, renewal alerts and the live floor map make the CRM the fastest way to get work done.
3. **It has to work on the show floor.** Tablet-first and offline-tolerant, so a rep can rebook a booth in under 30 seconds.
4. **One source of truth people trust.** Duplicate detection by default, finance sync, and reports that match the invoices. Retire the shadow spreadsheets on purpose.
5. **Open and agent-ready.** API, webhooks and MCP. Integrate with Swoogo, QuickBooks and the event platforms rather than rebuilding them.

## 6. Build vs. Fork

| Option | Verdict |
|---|---|
| **Fork Twenty** (TypeScript, React, NestJS, Postgres; AGPLv3, with some code under an Enterprise license) | Best modern open-source base, but AGPL obligations apply, upstream moves quickly, and its fixed object model fights the events-specific design. Its MIT-licensed UI kit and its patterns are worth reusing. |
| **EspoCRM or SuiteCRM** (PHP, AGPL) | Dated stack and UX. Not a fit. |
| **Odoo CRM** (Python, LGPL, with Enterprise-only features) | Only worth it if GTSS also wants a full ERP. |
| **Configure HubSpot or Salesforce** | Fastest start, but GTSS keeps paying per seat for a platform that still needs add-ons for events. |
| **Custom core** (recommended) | Full control of the events data model, capture-first storage and the AI layer. No seat licenses. |

**Recommended stack (to confirm in the build phase):**

| Layer | Choice |
|---|---|
| Frontend | Next.js and React (TypeScript) |
| Database and services | Postgres via Supabase (auth, row-level security, storage, realtime) |
| AI | Claude, behind a bring-your-own-model layer |
| Queues | Background jobs for sync and enrichment |
| Agent access | MCP server |
| Integrations | Swoogo, QuickBooks, Gmail and Microsoft 365, through connectors you already have |

## 7. Open Questions for GTSS

1. **Users and scale.** How many users? Which roles: sales, account management, operations, finance, leadership?
2. **Portfolio.** Which events, how many editions a year, and is there a floor-plan tool today (ExpoFP, Map Your Show, other)?
3. **What it replaces.** Spreadsheets, HubSpot, Salesforce, or something else? Is there data to migrate?
4. **Email and calendar.** Google Workspace or Microsoft 365?
5. **Exhibitor access.** Internal tool only, or will exhibitors and sponsors log in (a portal)?
6. **Money.** Currencies, VAT, and whether QuickBooks is the system of record for invoices.
7. **MVP deadline.** Is there a show date to work back from, for example onsite rebooking at the next event?

---

### Key Sources
- Salesforce 2026 editions: https://www.salesforce.com/news/stories/salesforce-simplifies-editions-2026/
- Salesforce State of Sales: https://www.salesforce.com/blog/15-sales-statistics/
- Gartner, seller data confidence: https://www.gartner.com/en/newsroom/press-releases/2020-02-12-gartner-says-less-than-50--of-sales-leaders-and-selle
- HubSpot pricing and limits: https://www.hubspot.com/pricing/sales , https://knowledge.hubspot.com/data-management/track-crm-data-limits
- Zoho Zia Agents: https://www.zoho.com/crm/lp/ziaagentsincrm.html
- Attio data model: https://attio.com/help/reference/attio-101/attios-data-model/understanding-attio-data-model
- Twenty (GitHub, license): https://github.com/twentyhq/twenty
- Lightfield: https://a16z.com/announcement/investing-in-lightfield/
- Affinity MCP: https://www.affinity.co/blog/ai-workflows-with-affinity-mcp
- a2z priority points: https://a2zevents.zendesk.com/hc/en-us/articles/14736238002189-Priority-Points-Process-Overview
- Map Your Show onsite rebooking: https://www.mapyourshow.com/onsite-rebooking
- Momentus exhibitions: https://gomomentus.com/exhibition-management-software
- Open-source CRM benchmark 2026: https://marmelab.com/blog/2026/01/09/open-source-crm-benchmark-2026

*Note: vendor pricing comes from 2026 public sources that often disagree. Check it before any cost comparison.*
