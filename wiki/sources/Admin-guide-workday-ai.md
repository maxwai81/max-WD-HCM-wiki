---
title: "Admin Guide: Workday AI"
type: source
updated: 2026-07-18
sources: ["[[raw/Admin-Guide-Workday-AI.pdf]]"]
tags: [hcm, admin-guide, ai]
---

## Summary

"Workday AI Product Summary" (June 1, 2026; 96 pages) is Workday's admin-facing guide to the AI/agentic
product surface: how AI agents are defined, registered, secured, and governed; the Workday-built agents
shipped as of this release; Sana (Workday's AI workspace); the Platform Consumption Console (Flex Credit
usage/billing); and the AI Data Contributions framework that governs what tenant data feeds Workday's ML
models. The document is organized into four major parts, mirrored below:

1. **Agents** — [[wiki/concepts/Agent-System-of-Record]] (ASOR), agent security/compliance, the
   [[wiki/concepts/Agent-Gateway]], the Agent Marketplace, and the Workday-built agents (BP Optimize,
   Payroll, Self-Service, Planning, Deployment).
2. **Sana for Workday** — the [[wiki/concepts/Sana-Workspace]] (Core vs. Enterprise tiers).
3. **Platform Consumption Console** — Flex Credit usage dashboard.
4. **AI Data Contributions** — governance of tenant data used to train/improve AI features, plus the
   MSA→UMSA transition FAQ.

Style note: much of the source is step-by-step admin task instructions (security domains, tasks, reports)
rather than pure concepts — claims below compress those into their functional intent and cite the relevant
page range rather than transcribing every click-path.

## Claims

### Agent System of Record (ASOR) — pages 3-21

- ASOR is the centralized platform/hub for registering, configuring, monitoring, and managing an
  organization's "agentic workforce" — Workday-built (1P), partner-built, and self-built (3P) agents — via
  the **Agent Management Hub**. (p.3)
- Every agent has an **agent definition**: name, description, **skills** (tasks/activities), **execution modes**,
  **tools** (Workday APIs the agent may call), and **resources** (API type: REST, SOAP, Graph, WQL). (p.3-4)
- Two [[wiki/concepts/Agent-Execution-Mode|execution modes]]:
  - **Ambient Mode** — agent acts as itself; security evaluated against its own permissions; no user
    interaction; typically scheduled/triggered background work.
  - **Delegate Mode** — agent acts on behalf of a human; security evaluated against the invoking user's
    permissions (intersected with the agent's allowed skills). (p.4, 19-24)
- Agent lifecycle has 5 phases: Define → Register → Configure → Activate → Deactivate. (p.4)
- To register/use agents **in production**, the org must opt in to the **Universal Main Service Agreement
  (UMSA)** and the **Workday Flex Credits and Platform Entitlement Policy**; UMSA is required for
  non-production and production tenants for Workday-built agents, but not required for non-production
  tenants for self-built agents. (p.4-5, and repeated as a standard prerequisite block throughout the doc)
- Each agent gets an **Agent System User (ASU)** — analogous to an Integration System User (ISU) — that
  Workday auto-generates on agent configuration/activation. An agent can have **up to 2 ASUs** (one for
  delegate mode, one for ambient mode), each with its own OAuth 2.0 client and key pair. (p.6, 19-23)
- Security evaluation at runtime is **two-layered**: (1) does the user belong to a security group in the
  agent's **Agent Interaction Policy** (the "Available To" list for a skill)? (2) does the user/agent have the
  underlying domain/business-process security policy permissions for the tools the skill calls? Both checks
  must pass. (p.5-6, 24)
- The **Agent Interaction Policy** only applies to delegate-mode skills (opt-in list of security groups allowed
  to invoke a skill). Ambient-mode skills don't have one — they're secured solely via a per-agent
  auto-generated **Ambient Agent Security Group (ASG)** that must be explicitly granted to the relevant
  domain/BP security policies. (p.24-25)
- Key reports: **View Security for Agent Skill** (shows domain/BP policies behind a skill's tools), **View AI
  Agent User Audit Trail** (distinguishes "By User" vs "On Behalf Of User"), **All AI Agent Accounts** (all ASU
  accounts, secured to the Workday Accounts domain). (p.6-7, 21)
- Limitations: agent interactions can't be proxied/delegated; ASUs don't support proxy accounts; each
  tenant must set up ASOR separately (no cross-tenant config migration). (p.5, 20-21)
- Setup requires enabling the ASOR functional area and configuring domain security policies for: Agent
  Compliance, Agent Management Hub, Manage: Agents, Reports: Agent Reporting, Setup: Agents, and
  (System functional area) Reports: AI Agent Security. Currently only **unconstrained** security groups can
  be configured on ASOR security policies. (p.7-8)

### External agents & Agent Gateway — pages 13-29

- External (3P) agents are registered **only via the ASOR REST API** (`POST
  https://us.agent.workday.com/asor/v1/agentDefinition`), not through the UI — registration and definition
  happen simultaneously. Regional endpoints exist for EU, UK, CAN, AU, SIN, IND, JPN in addition to US.
  (p.13-14, 28-29)
- Authenticating an external agent to call the ASOR API uses OAuth 2.0 Authorization Code Grant (via
  **Register API Client**) or, for Extend/Orchestrate developers, a token obtained through
  developer.workday.com. (p.14)
- Delegate-mode external agents use OAuth 2.0 On-Behalf-Of token exchange; access tokens expire in
  3600s (60 min), refresh tokens in 24h. Ambient-mode external agents use JWT assertion signed with an
  x509 key pair registered during configuration. (p.18-19)
- **[[wiki/concepts/Agent-Gateway]]** is a secure reverse proxy providing one unified regional endpoint for
  all third-party/external agent traffic into Workday (REST, SOAP, Graph API, WQL, RaaS), including the
  Agent Definition Registry API. All API calls must include a `wd-agent-tenant-alias` HTTP header to route
  to the correct data center. Benefits cited: observability, rate limiting/performance guardrails, security
  enforcement, usage tracking for billing. (p.25-28)
- Changing an agent's region resets its Agent Management Hub analytics data — Workday recommends
  avoiding region changes. (p.28)

### Agent Marketplace — pages 29-30

- The **Agent Marketplace** is a section of the Workday Marketplace where customers discover AI agents
  from Workday and partners (Built on Workday / Connect/Platinum partner programs can list certified
  agents). Serves customers (discovery), partners (visibility/lead-gen), implementers (selection), and
  developers (upload). Agents that complete the **Responsible AI attestation** process get a badge. (p.29-30)

### Workday-built agents — pages 30-71

- **BP Optimize Agent** — analyzes business process execution data to surface bottlenecks, anomalies,
  and benchmark comparisons (peer cohort by industry/region/company size), and generates optimization
  recommendations via its **Process Improvement** skill. Eligibility: tenant in US/EU/limited UK,
  <2M transactions/month. English only. Excludes EIBs, web services, integration loads, and
  zero-duration transactions from analysis; excludes steps configured after the Completion step. Uses a
  **Flex Credit Estimator** (Estimated Initial / Subsequent Monthly / Monthly Difference credits) during
  setup/reconfiguration; lookback period is fixed once submitted. Data ingestion after activation takes up
  to 48 hours; ongoing monthly ingestion runs automatically on the 1st of each month and consumes Flex
  Credits. (p.30-38)
- **Payroll Agent** — conversational assistant for payroll practitioners with 4 skills: Core Payroll Data
  Retrieval (prerequisite for the others), Payroll Data Insights (natural-language Q&A over payroll data),
  Identify Missing Data and Configuration (finds/notifies workers missing payment elections; updates
  expiring FLSA calendars — U.S. only for FLSA), and Minimum Wage Analysis (impact of new U.S./Canada
  minimum-wage rates, requires enabling the **Minimum Wage Background Scheduler**). Supports all
  Workday Payroll countries (Australia, Canada, France, Ireland, UK, U.S.) but only U.S. English language;
  remembers only 20 interactions in a sequence; excluded from proxy sessions. (p.38-47)
- **Self-Service (Sana) Agent** — conversational agent retrieving/summarizing broad self-service data and
  acting on common employee/manager tasks. Skills are named by audience/complexity prefix: **ESS**
  (employee self-service) vs **MSS** (manager self-service), and **Base** (simple) vs **Advanced** (complex
  actions). The **Guide** skill must always stay active — it's the core skill the agent runs on. Skills are
  built from **tools**, an abstraction/facade layer over Workday APIs (e.g., `view_personal_info`,
  `request_time_off`, `request_payroll_input`). Activating the Self-Service Agent shows the Workday Chat
  bubble and hides the Workday Assistant bubble. Optimized/validated languages: English, French,
  French-Canadian, German, Japanese (though the underlying LLM can respond in 30+ languages with
  lower verified accuracy). Policy Intelligence skill currently supports only English and French-Canadian.
  Doesn't support file uploads, contingent workers, multi-position workers, delegated actions (delegate
  actions may appear to succeed in chat but don't create real system events), or proxy/implementer
  accounts. (p.47-62)
- **Planning Agent** — conversational AI integrated into Adaptive Planning via **Ask Workday for Adaptive
  Planning**, for FP&A/CFO/manager natural-language queries over planning models (Data Exploration
  skill, Analyst role). Requires SSO/user-sync between Workday and Adaptive Planning unless the Adaptive
  Planning instance isn't Workday-enabled. Sandbox usage doesn't consume Flex Credits. (p.62-63)
- **Deployment Agent (Implementation Environments)** — an AI assistant (built on Google Gemini LLMs +
  RAG) available in Implementation, Preview, and Sandbox tenants (not Production) that answers
  configuration/how-to questions and helps troubleshoot SOAP/web-service errors by drawing on Admin/
  User Guides, Community articles, implementer-only docs, and WSDLs. Must be configured separately
  per tenant; recommended to configure in Production anyway so config (not chat history) survives Sandbox
  refreshes — a Sandbox refresh **permanently deletes** Deployment Agent chat history. Limited to the most
  recent 60 Q&A pairs per conversation. Can't access tenant-specific data/security config. The **CRAFT**
  prompting method (Context, Role, Action, Format, Tone) is the recommended prompt structure. (p.63-71)

### Sana for Workday — pages 72-78

- **[[wiki/concepts/Sana-Workspace]]** provides conversational, agentic AI across HCM and Financials, in
  two tiers:
  - **Sana Core** — chat + file upload in the Sana Workspace, read/write actions in Workday via the
    Self-Service Agent (WSAA), SSO, role/permission mirroring. Requires Core HCM or Core Financials SKU
    plus signing the UMSA (complimentary Flex Credits provided at signing).
  - **Sana Enterprise** — adds third-party connectors/orchestrations, human-in-the-loop approval prompts
    for cross-system actions, and full audit logging of cross-system actions. Requires the Sana Enterprise
    SKU plus the Workday Flex Credits and Platform Entitlement Policy.
- Setup flow: **Set Up AI Administrator Security Permissions** (one-time, bundles ASOR + Sana + Platform
  Consumption Console + user-provisioning security config in one task — cannot be edited once submitted,
  only updated via standard security tasks afterward) → provision users to Sana Workspace → enable the
  Sana card on the Home page. (p.73-78)

### Platform Consumption Console — pages 79-82

- **[[wiki/concepts/Platform-Consumption-Console]]** (PCC) is a dashboard for UMSA subscribers to
  monitor **Flex Credit** usage/balance against the Workday Flex Credits Rate Card, and for both MSA and
  UMSA subscribers to monitor document storage. PCC usage data itself is "usage data," not customer
  content. (p.79-81)
- Flex Credits are fungible across all Rate Card offers. Credit Entitlement statuses: Active, Expired,
  Inactive (future-dated). Usage components tracked: Agents (skill/activity usage), API Requests, Document
  Storage (GB — doesn't consume Flex Credits but is subject to service limits). Notifications fire at 80%,
  90%, 100% of credit entitlement consumed; Workday does **not** auto-deactivate offers when the
  entitlement is exceeded — deactivation of an agent is a manual step. (p.80-81)
- Non-Production tenant usage is tracked but (for most offers) doesn't count against the Production Flex
  Credit balance; PCC in any non-Production tenant shows combined activity across all non-Production
  tenants. (p.82)

### AI Data Contributions — pages 82-96

- **AI Data Contributions** governs what tenant data Workday extracts to train/improve AI features.
  UMSA customers get data contributions **enabled by default** per purchased SKU/feature; contributions
  are managed per **product line** or per **AI feature** via the **Data Contribution for Workday AI** report
  (secured to Manage: Data for ML Features / View: Data for ML Features domains in the Innovation
  Services functional area). (p.84-86)
- Rollout sequencing for a new UMSA AI feature: feature ships in a service update → data populates in the
  Data Contributions task within 24 hours → a 14-day window opens before data extraction begins → AI
  recommendations appear within 14 days total. (p.82-86)
- Disabling a data contribution stops new collection and **deletes past contributions within 30 days**;
  impact ranges from degraded experience to a feature not functioning at all (feature-specific — check the
  feature's Workday AI Fact Sheet). (p.85-86)
- MSA (non-UMSA) customers instead access AI-adjacent functionality only through **Innovation Services**,
  requiring the **Innovation Services Addendum (ISA)**; enabling an ML-backed Innovation Services feature
  requires enabling both the feature itself and its data-selection opt-in. AI features requiring data
  contributions won't function accurately in Sandbox — use the Implementation tenant to test (allow up to 2
  weeks for recommendations to appear; refresh Sandbox Preview/Implementation first). (p.82-84)
- Reference: Workday AI Data Contributions (p.87-94) lists per-product-line ML features and their required
  data categories, with notable minimums/thresholds:
  - Expense Protect requires ≥10,000 expense report lines.
  - Journal Insights requires ≥12 months of historical journal line data.
  - Accounts Receivable ML recommendations require ≥3,000 historical customer overpayments (for
    overpayment reason/worktag) or ≥3,000 customer invoices with revenue category/sales item fields.
  - Payroll's **Pay Anomalies** feature requires opting into 6 specific data categories together (Anomalous
    Payroll Results, Payroll Data, Payroll Data (Historical), Pay Anomalies Validations, Previous States of
    Payroll Results (Historical), Worker Data) — the ML model fails to build/deploy without all 6, and Workday
    recommends never opting out once predictions have started, since that causes data-sync issues.
  - Workday Time Anomaly (Workforce Management ML) requires 4 data categories: Time Configuration
    Data, Worker Data, Historical Schedule Block Data, Worker Time and Absence Data.
- The FAQ (p.94-96) documents the **ISA → UMSA transition**: Innovation Services reports/domains
  (Manage: Innovation Services) are replaced by the UMSA AI data-contribution domains (Manage/View:
  Data for ML Features); most AI and third-party integration features become automatically available under
  UMSA; Intelligent Application feature data contribution is enabled by default; some SKUs (e.g., Peakon,
  HiredScore) may not expose a data-contribution opt-out at all.

## Open questions

- "Workday Chat" vs "Workday Assistant" bubble: the doc doesn't fully reconcile how many chat entry
  points can coexist when multiple agents (Self-Service, Payroll, BP Optimize) are all activated — implied
  that Self-Service Agent activation always hides Workday Assistant, but interaction with Payroll/BP Optimize
  bubbles isn't fully spelled out.
- Not clear from this source alone whether Agent Gateway and ASOR are billed/metered identically, or
  whether Agent Gateway usage is a subset of the "Agents" component tracked in Platform Consumption
  Console.
- The document is a snapshot dated June 1, 2026; given the fast pace of Workday AI feature releases, several
  specifics (SKU names, Flex Credit rate card values, regional endpoint list) should be treated as
  time-sensitive and re-verified against Workday Community before relying on them for a live tenant.
- Relationship between the **Deployment Agent** (Implementation environments) and the **Self-Service
  Agent** / Sana Workspace is not fully explained — they appear to be separate agents with separate chat
  surfaces, but the doc doesn't clarify overlap or hand-off.

## Contradictions

None identified within this source. (No prior wiki content on Workday AI existed before this ingest, so no
cross-source contradictions to flag yet.)
