---
title: "Admin Guide: Manage Workday"
type: source
updated: 2026-07-18
sources: ["[[raw/Admin-Guide-Manage-Workday (1).pdf]]"]
tags: [hcm, admin-guide, tenant-administration]
---

## Summary

"Manage Workday" is Workday's broadest admin guide (1490 pages) — the tenant-administration reference that
underlies every other product-specific admin guide in this vault. It covers the mechanics of running a
Workday tenant end to end: tenant setup and localization, navigation/notifications, content and document
tooling (Docs, Drive, Media Cloud), calculated fields and calculations, duplicate management, auditing,
implementation/deployment tooling (Customer Central, Object Transporter), the organization/role/hierarchy
security foundation, and — by far the largest single chapter — the [[wiki/concepts/Business-process-framework|Business Process Framework]]
(step types, delegation, notifications, mass operations, per-business-object guidelines). It closes with
User Experience (My Tasks, Home page, Journeys, Accessibility, Guidance Workspace), Electronic Signatures,
Worktags, and Collaboration (Activity Stream, Engagement Builder, Surveys).

Much of the source is admin-task reference material (field-by-field option tables for `Edit Tenant Setup -
*` tasks, calculated-field function reference, etc.) rather than pure concept explanation. Claims below
compress that reference material into its functional intent and cite page numbers/ranges; they don't
reproduce every checkbox. For exact field names/wording, drill into `raw/Admin-Guide-Manage-Workday
(1).pdf` at the cited page.

### Document structure (from the guide's own table of contents)

1. Tenant Configuration (p.12) — Tenant Setup, Mobile Setup, Workday Adoption and Usage, Form Completion
   Assistant, Notifications and Alerts, Navigation, Globalization, Content Management, Links, Calendars and
   Schedules, Tenant Branding.
2. Custom Objects and Labels (p.485)
3. Calculated Fields (p.508)
4. Calculations (p.570)
5. Duplicate Management Framework (p.621)
6. Auditing (p.697) / User Activity Logging (p.712)
7. IT Administrator Resources (p.714)
8. Implementation Tools (p.752)
9. Organizations (p.848) / Roles (p.916) / Locations (p.936) / Hierarchies (p.948)
10. Business Processes (p.959) — the largest chapter (~300 pages)
11. User Experience (p.1255)
12. Electronic Signatures (p.1397) / Worktags (p.1407) / Collaboration (p.1424)
13. Glossary (p.1471) / Index (p.1490)

## Claims

### Tenant Setup & Edit Tenant Setup tasks (p.12-197)

- A [[wiki/concepts/Tenant-(Workday)|tenant]] is a unique Workday instance with its own logically separated
  database and password-controlled access; each has a unique, immutable (once set), lowercase, ≤32-character
  tenant base name embedded in its URL. "Deployment tenant" and "implementation tenant" are used
  interchangeably. (p.27)
- [[wiki/concepts/ID-Definitions-and-Sequence-Generators]] specify the format Workday uses to generate IDs
  for business objects. Including `[seq]`/`[Seq]`/`[SEQ]` in the format turns an ID definition into a
  sequence generator. Two flavors exist: gap-tolerant (configurable overflow behavior + periodic restart)
  and gapless (no restart/overflow options — used e.g. where auditors require unbroken sequences). Per-company
  overrides are possible via Edit Company ID Definitions; Custom Sequence Generator Locales define
  locale-dependent tokens (day/month names, AM/PM, era, time zone) for the format string. (p.12-26)
- Workday delivers some features initially opt-in (disabled by default) so customers can test before
  automatic rollout, managed via the Maintain Feature Opt-Ins report — differs per Preview vs. Production
  tenant. (p.27)
- `Edit Tenant Setup - *` tasks configure tenant-wide behavior per functional area: Assistant, Business
  Processes, Financials, Global, HCM, Help, Integrations, Notifications, Payroll, Recruiting, Reporting and
  Analytics, Search, Security, Student, System. Individually accessible by full task name, or via the
  Tenant Setup report. (p.27, 36-197)
- `Edit Tenant Setup - Business Processes` governs, among other things: default ID generator for requests;
  the system user for BP time-delay background processes and for automated BP actions (required for the
  Auto-Manage Business Processes service step to run); rescind/cancel confirmation threshold (default 25
  events, applies only to parent processes that spawn child processes or org-related BPs, not to mass
  cancel/rescind); who users can delegate tasks to (Anyone/Peers/Subordinates/Superiors); and a **subtle
  precedence rule**: the tenant-level "Disable Comments" setting always wins when it disables comments, but
  when comments are enabled at tenant level, the BP-security-level setting can still disable them for a
  specific BP — the same one-directional precedence applies to "Enable Attachments," and audit trails for
  the tenant-level task and the BP security policy don't cross-reference each other's changes (Workday
  recommends reviewing both). (p.36-42)
- `Edit Tenant Setup - Financials` is a ~34-page, Financials/Procurement/Grants-specific settings surface
  (sequence IDs, budget options, worktags, banking, intercompany accounting, tax rules, GenAI for collection
  letters) — confirms this guide spans the full Workday suite, not just HCM, even though most of it (~34 of
  1490 pages) is tangential to this vault's HCM focus. (p.44-77)
- `Edit Tenant Setup - HCM` is the largest single reference section and covers: academic affiliate/student ID
  reuse on hire, job overlap configuration, hiding rehired-former-worker personal data, org-chart
  precomputation, staffing-model-dependent job requisition org defaults, compensation setup segment
  security, time off/absence settings (default max 730 days per request), segmented security for time entry
  codes, and Learning content-completion settings. (p.82-114)
- `Edit Tenant Setup - Global` sets locale/name/address defaults: preferred currency rate type, default
  country, phone-number display format (E164/International/National/Workday Traditional), default locale +
  display language with an inheritance chain (business-site location → user's own Change Preferences choice
  → tenant default), and the tenant's default and business-process-date-calculation time zones. (p.181-190)
- Mobile Authentication offers two independently configurable factors — Mobile PIN and Biometric — set up
  via `Edit Tenant Setup - Security`; users still need primary auth (username/password or SSO) before first
  PIN setup or after a PIN lockout. Workday does **not** support passwordless/WebAuthn sign-in as a primary
  auth type on its mobile apps. (p.212)

### Mobile Setup, Adoption, Form Completion Assistant (p.198-238)

- Workday mobile apps (iOS 18+, Android 13+) mirror the same security model and feature configuration as
  desktop; a few features need mobile-specific setup. (p.198-221)
- The **Adoption Planning Hub** centralizes discovery/tracking of new-feature adoption (AI feature
  recommendations, retiring-feature tracking, roadmap/backlog visualization); the **Adoption Recommendations**
  report currently covers Accounts Payable, Core Payroll, Expenses, Time Tracking, and Workday Assistant.
  (p.221-233)
- **Form Completion Assistant** ("Intelligent Prompt Recommendations") uses AI to recommend prompt values
  from historical data; needs ~2 weeks to train on tenant history and is optimized for Universal Main
  Subscription Agreement (UMSA) subscribers. (p.234-238)

### Notifications and Alerts (p.239-301)

- Delivery channels: Email (Daily/Immediately), Mobile Push (immediate only), Slack (only the Approvals
  notification type on the Job Requisition BP, for Workday Everywhere), SMS (immediate only), Teams. (p.244)
- Workday's outbound SMTP runs on Amazon SES; `myworkday.com` uses SPF hard-fail while `otp.workday.com` uses
  SPF soft-fail; a permanent-bounce suppression list auto-adds/auto-removes addresses based on whether a
  failure was temporary or permanent. (p.252-255)
- **Email Ingestion** parses inbound emails into Workday actions (e.g., emailed invoice → supplier invoice
  request) via a Workday-provided (recommended) or customer-provided receiving domain. (p.268-271)
- **Notification Designer** builds notification-template layout/content (data rows, dynamic content) from
  Drive; each template-language instance is capped at 200KB of text (images excluded from that cap). (p.276-279)
- **Workday Messaging** (SMS) requires, for U.S. numbers, running Configure One-Way Messaging, which routes
  through Workday's messaging subprocessor and then The Campaign Registry (TCR) for A2P 10DLC registration
  (Customer Profile, Brand, Campaign) — a process that happens outside Workday itself. (p.293)
- **Message Builder** is a per-application-adopted templating tool (not universally available) offering rich
  text, personalization via report fields, and (where enabled) AI-generated content/translations. (p.297)

### Navigation, Globalization (p.302-373)

- A [[wiki/concepts/Hub-(Workday)|hub]] is a centralized, topic/job-function workspace (e.g. Manager Insights
  Hub, Benefits and Pay Hub, Recruiting Hub) combining a navigation menu, links, and landing pages;
  **Extend Cards in Hubs** let Workday Extend (App Builder) apps surface content/actions directly inside
  delivered hubs. (p.320-321)
- Session Timeout is hard-locked to 15 minutes for PCI accounts (non-configurable); configurable for
  non-PCI accounts via Maintain Password Rules (tenant default), Edit Workday Account (per user), or
  EIB/web service (bulk). Sessions don't resume on timeout except partial data entry for Performance
  Reviews and Expense Reports. (p.322)
- Workday supports all IANA time zones; local time zones are configurable per tenant/location/user via
  Configure Preferred Time Zones (defaults to Pacific Standard Time if unset). Three localization layers
  exist: locales (date/time/number formatting), languages (UI text), and localized fields (country-specific
  data tracked per business-site location, not per locale — e.g. local termination reasons). (p.348-354)
- Translation is per-object: a base language is the tenant default (Workday-delivered objects) or the
  creator's preferred display language (user-created objects like job requisitions); the guide maps ~15
  object types (custom reports, documents, esignature instructions, guided tours, questionnaires, surveys,
  text blocks, sign-in page, etc.) to their specific "Translate X" task/report. (p.366-372)

### Content Management (p.373-459)

- **Workday Docs** ("Docs for Business Processes") is a Drive-managed, alternative-to-BIRT document-template
  tool: no auto-translation across language instances (manual copy+replace per language), no Simplified
  Chinese or right-to-left support, default 10-year (3650-day) non-editable retention period, 30MB body
  content size limit. (p.386-392)
- **Docs for Layouts** is the equivalent visual PDF-layout editor for standard/custom advanced reports
  (alternative to Report Designer/BIRT); report-data XML ≤30MB, static images ≤1MB, dynamic images ≤10MB.
  (p.397-407)
- [[wiki/concepts/Drive-(Workday)|Drive]]: folder sharing propagates access that can't be individually
  revoked once inherited; auto-virus-scans uploads (except integration-added files and media); 30MB max
  upload; Proxy in Drive works only in non-production and blocks delegation/constrained-proxy and
  Slides/media proxying. (p.420-429)
- **Workday Media Cloud** is an optional video/packaged-content service; recommends .mp4, 16:9, 4:2:0 color,
  progressive scan; 20GB video size limit (4GB for SCORM/AICC); requires signing Media Cloud Terms and
  Conditions plus the Manage: Media domain. (p.448-453)

### Custom Objects, Calculated Fields, Calculations (p.485-621)

- Custom fields can be used in reports as columns (extended business objects only), prompts, filters,
  sort/group — but are **not indexed**, so Workday explicitly warns against using them as a dimension or
  filter on high-volume objects (example given: 50,000+ workers filtered/grouped on a custom field "could
  run for several minutes"). (p.498)
- [[wiki/concepts/Calculated-fields-(Workday)|Calculated fields]] are business-object-scoped, configurable
  field definitions resolved at run time (not stored), following standard PEMDAS math order; used in BP
  condition rules/metrics, integrations, reporting, and scheduling. They come in two scopes — **report-specific**
  (single report; unavailable on simple reports) and **tenant-wide** (usable anywhere: BPs, condition rules,
  custom reports, integrations, gated by the Custom Field Management domain). Using a calculated field
  requires view access to ALL of its underlying fields — lacking access silently returns zero
  (numeric/currency) or blank (other types) rather than erroring. (p.509-517)
- **Calculations** are a *distinct, non-interchangeable* framework from calculated fields, producing
  date/numeric/boolean results that power Absence accruals, Compensation plans, Student
  awards/costs/financial-aid, and Payroll accumulations/earnings/deductions. Step-Based Calculation returns
  a single numeric value via a sequence of ordered operations (Add/Divide/Exit/Max/Min/etc.), supporting
  nested calculation flows. (p.585-593)

### Duplicate Management Framework (p.621-697)

- The [[wiki/concepts/Duplicate-Management-Framework]] finds/merges duplicate person records (pre-hire,
  candidate, contingent worker, student) across HCM, Recruiting, and Student. A merge collapses a "source"
  record into a "target" record; the source becomes inert except for "unmerge." Automatic Candidate Merging
  (a separate, older Recruiting-tenant-setup mechanism) must be turned **off** to use this framework for
  candidates instead — the two mechanisms are mutually exclusive. (p.630, cf. p.150)

### Auditing, User Activity Logging, IT Administrator Resources (p.697-752)

- **Audit Trails** and **User Activity Logging** are explicitly distinct concepts in this guide: audit trails
  track configuration/data changes (what/who/when, nondestructive, visible only to the Auditor security
  group, supports Sarbanes-Oxley Section 404 compliance); user activity logging tracks user
  actions/sign-ins and is explicitly called out as "not a tenant auditing function," with a note to check
  internal GDPR/privacy procedures before enabling it. (p.697-714)
- Workday's virus scanning covers candidate/external-site uploads and specific transactional-document
  upload tasks, but explicitly does **not** scan some media files, uploads over 30MB, or files brought in via
  web services/integrations. (p.715)
- A schedule for a recurring background process auto-expires and can't be configured to run more than 5
  times after the end of the next calendar year. (p.744)
- The System Health Dashboard's System Monitor tab shows active users, running/queued/**degraded** tasks
  (degraded = throttled by Workday to protect tenant performance) and supports drill-down (CPU time can
  exceed wall-clock duration on multi-threaded tasks) and Kill Task. (p.750-752)

### Implementation Tools / Customer Central (p.752-848)

- Best practice for cross-tenant migration: assign globally-unique Reference IDs to objects **before** their
  first migration, since Object Transporter treats two instances with the same Reference ID + Reference ID
  Type as identical across tenants. (p.752)
- **Customer Central** is a separate, free, auto-provisioned-since-2018 Workday tenant for deployment
  tooling; data stored there isn't considered Customer Data and Customer Central "isn't part of the
  Service." It has exactly 4 fixed, single-role-per-account security roles: Tenant Owner
  (`wd-tenantowner`, Workday-preconfigured) → creates first Security Administrator + Central Administrator
  → those create backups + Central User accounts. (p.769-778)
- **Object Transporter** automates cross-tenant configuration migration (single instances, configuration
  packages, security configuration packages, Configuration Catalog content, translated values, X.509 key
  pairs), running an error-check → prerequisites-check → target-impact-preview workflow before migrating.
  **Configuration Change Tracker** and **Tenant Compare** support pre-migration change auditing and
  cross-tenant diffing (via Reference IDs). (p.784-841)
- The **Workday Deployment Agent** is an AI conversational assistant inside Customer Central built on Google
  Gemini LLMs with a RAG framework over Admin/User Guides, Community articles, implementer-only docs, and
  WSDLs — positioned to help with configuration questions and SOAP/integration error troubleshooting. (p.843)

### Organizations, Roles, Locations, Hierarchies (p.848-959)

- [[wiki/concepts/Organizations-(Workday)|Organizations]], [[wiki/concepts/Roles-(Workday)|Roles]], and
  [[wiki/concepts/Hierarchies-(Workday)|Hierarchies]] are explicitly named as the three-part foundation of
  Workday's contextual security model. Common organization types: Company, Cost Center, Custom
  Organization, Location Hierarchy, Matrix, Pay Group, Region, Supervisory (≈ department). (p.848)
- A supervisory organization has **exactly one** superior, may have many subordinates, and exists in a
  single hierarchy only; a manager can't be a member of the organization they manage. **Manager Integrated
  Organizations (MIO)** create a direct reporting link between a manager's position and the org they manage
  without disrupting existing BP routing/security, but support only direct (not inherited) manager roles
  and one MIO relationship per position. (p.889-890)
- Custom organizations can double as financial worktags (up to 10 custom org types markable "Use as
  Financial Worktag"), auto-defaulting onto a member's transactions and usable for BP routing/reporting
  dimensions; **Membership Rules** auto-assign workers to custom orgs via intersection logic across
  Location + Organization + Position attributes, and Workday warns that broad organization-attribute
  criteria (especially with "Include Subordinate Organizations") can hurt performance more than
  position-attribute criteria. (p.895-897)
- Reorganizations require a dated "reorganization event" for most structural changes and must be applied in
  strict effective-date order; standalone worker moves (no reorg event) are possible for
  Company/Cost-Center/Region/Supervisory orgs via Move Workers (By Organization)/(Supervisory), restricted to
  matching staffing models on supervisory-org moves. (p.882-885)
- A [[wiki/concepts/Role-(Workday)|role]] is only assignable once ≥1 security group is set in
  "Assigned/Reviewed by Security Groups" on Maintain Assignable Roles — otherwise Workday marks it inactive.
  Role assignments are captured as dated snapshots; backdated/out-of-order entries require either manual
  propagation to later snapshots or checking "Update Later-Dated Assignments" (needs the Roles: Manage
  domain). (p.929-933)
- Locations must be set up; location hierarchies are optional. Hierarchies generally are **not** assigned
  directly to workers — they're inherited via the worker's organization. Optional **Hierarchy Structures**
  enforce level-ordering (using organization subtypes as level identifiers) prospectively from an effective
  date, ignoring past invalid data. (p.937-957)

### Business Processes (p.959-1255) — the guide's largest chapter

- The [[wiki/concepts/Business-process-framework|Business Process Framework]] selects a BP definition based
  on an event's **initiation date**, not its effective date; a BP defined on a parent organization is
  inherited by subordinates unless a subordinate defines its own version (which then fully supersedes the
  parent's for that subordinate and its children — you can't have two active versions of the same BP in one
  org; use conditions or a separate org instead). (p.963)
- Step due dates are always computed off Pacific Time end-of-day (23:59:59 UTC-8) and then displayed
  converted to the user's local time zone **only** for users in UTC-1 or later — users in UTC-2-or-earlier
  zones (e.g., Canada, New York) don't get the converted display, an easy-to-miss inconsistency. (p.974)
- Step/rule/checklist ordering uses alphanumeric strings sorted as **text, not numbers** ("10" sorts before
  "2"), which is why Workday recommends letters; the Initiation step is always lower-case `a`; same-order
  strings execute in parallel and Workday completes all parallel steps before advancing. (p.975)
- [[wiki/concepts/Approval-chain-routing|Approval Chain routing]] defaults to position-based (management
  hierarchy) routing; "Enhanced Position-Based Approval Chain Routing" (tenant-wide opt-in) is needed to
  consistently evaluate all approvers at a level when a person has multiple managers on their position —
  Workday recommends pairing this with a constrained role-based security group. (p.979-991)
- Full step-type catalog includes: Action, Add Documents (Employment Agreement/Offer BPs only, must precede
  a Review Documents step, no eSignature support), Approval Chain, Approval (needs the "All" checkbox or the
  My Tasks notification disappears once one approver acts), Batch/Job (sync by default, can run async),
  Checklist, Complete Questionnaire (skipped under Autocomplete), Consolidated Approval Chain, Edit
  Additional Data (updates effective-dated custom objects, creates "Custom Object Effective-Dated Change"
  event lites), Initiation (Submit/Cancel/Save for Later), Integration (failure terminates the whole BP
  unless "redirect" is configured), Report, Report Group, Review Documents (supports eSignature; Relaunch
  Review Documents task recovers stuck/failed integrations), Service (Auto-Manage BPs, Create Workday
  Account, Create Case, Document Delivery, Step Configuration Placeholder), Shared Participation (only the
  "controller" role can advance the step; participants act without advancing it), Tasks, and To Do.
  (p.987-1009)
- A BP launching more than 25 subprocesses of itself runs them in batches of 25, and the confirmation page's
  "Next Step" may not display until all batches finish — a documented gotcha seen with Move Workers.
  (p.987)
- "Hide Business Process History Details from Person" hides BP history specifically from the **subject** of
  the BP (e.g. the employee) while managers/others still see it, across My Tasks, embedded document
  history, the Process tab, and View Remaining Process. (p.1010)
- [[wiki/concepts/Business-process-delegation|Delegation]] is explicitly distinct from Reassignment:
  delegation never removes ownership from the original assignee (the delegate acts "on behalf of"), while
  reassignment permanently transfers ownership. A delegate who initiates a BP on someone's behalf can't
  cancel that BP themselves, even with otherwise-sufficient Initiator Cancel permission. Delegation Routing
  Restrictions prevent a delegate-approver from being treated as a fresh (non-prior) approver further down
  the same approval chain. (p.1090-1107)
- **Mass Operation Management (MOM)** runs bulk Advance/Cancel/Escalate/Reassign/Rescind/Cancel-To-Do
  operations off a custom-report input, gated by segment-based security, run-now or scheduled; Workday
  recommends filtering the input report by BP name + Transaction Status + date range for performance.
  (p.1049-1060)
- **Requests** is a generic, configurable BP framework (the Request business process) for change/self-service
  requests not otherwise modeled (security/role requests, spend-limit increases, on-behalf-of HR requests);
  a request "doesn't change anything on its own" — it's tracked administratively until resolved. (p.1141-1149)
- Per-business-object **Business Processes Guidelines** deep-dive Expense Report Event, Hire, Integration,
  Offer, and Onboarding BPs. Notable Hire-BP limitation: event-driven integrations triggered from Hire only
  re-fire on corrections to the **top-level** Hire event, not on corrections made only within a subprocess
  (e.g. Propose Compensation Hire); Autocomplete doesn't support send-backs. (p.1158-1224)

### User Experience, Electronic Signatures, Worktags, Collaboration (p.1255-1471)

- My Tasks caps the "All Items" view at 20,000 tasks and retains resolved items in the Archive for 90 days;
  up to 100 saved search queries are supported. (p.1255)
- **Journeys** distribute personalized guided-experience pages (links/tasks/docs/Learning/reports/videos) to
  Contingent Workers, Employees, or Students via ad-hoc distribution, Mass Operation Management, business
  processes, or REST APIs. (p.1312-1333)
- Workday Accessibility conforms to WCAG 2.2, Section 508, and ETSI EN 301 549 by default with **zero**
  Edit Tenant Setup configuration required. (p.1351)
- **AI QuickTips** (part of Guidance Workspace) require the customer to have signed the Universal Main
  Services Agreement (UMSA) before the feature becomes available at all; once available, an admin can
  disable it, but the underlying ML "Suggested for you" suggestions can't be disabled at a per-QuickTip
  level. (p.1355-1357)
- eSignature integrations have hard compatibility limits: Adobe Sign can't be used with filenames containing
  "&" or documents with prefill tags requiring sender input; DocuSign requires Data Population Scope =
  Envelope plus 2-Step Verification/SSO configured in the DocuSign account before Workday authentication.
  (p.1401)
- [[wiki/concepts/Worktags]] are keyword/dimension tags for transaction classification, hierarchy
  navigation, validation logic, condition rules, approval routing, and multidimensional ledger reporting;
  custom organizations can double as worktags (cross-referenced from the Organizations chapter). (p.1420)
- **Campaigns** are being retired in favor of **Engagement Builder**, which Workday recommends explicitly
  throughout this chapter for "greater efficiency and visibility." Engagement Builder supports running under
  an Integration System User (ISU) account, using Custom Reports as an audience source (in addition to
  native Audience Builder), and up to 6 due-date-relative reminders per engagement item (sent ~8AM
  recipient-local time, with up to ~45 minutes of drift possible for 30/45-minute-offset time zones since
  the underlying job runs hourly). (p.1426-1460)

## Open questions

- The Financials/Procurement/Grants-specific portions of `Edit Tenant Setup - Financials` (p.44-77) were
  sampled at a conceptual level but not exhaustively enumerated field-by-field — if a specific Financials
  tenant-setup option is needed, drill into the raw PDF at that page range.
  The Calculated Field Functions reference (p.519-560, ~40 individual functions) was likewise catalogued by
  name rather than fully transcribed per-function.
- The **Worktags** chapter (p.1407-1424) is comparatively short in this guide relative to how central
  worktags are to Workday Financial Management; there may be a dedicated Financials admin guide (not yet
  ingested into this vault) with materially more worktag depth.
- "Convert Basic Worktags to Full Definitions" is referenced in the TOC (p.1419) implying a basic-vs-full
  worktag maturity model, but the mechanics of that distinction weren't captured in depth here.
- The Glossary (p.1471-1490) wasn't individually transcribed; it's the authoritative source for
  Workday-official term definitions if a specific term's precise wording is needed later.
- Not yet cross-checked against other ingested sources in this vault (e.g. [[wiki/sources/Admin-guide-workday-ai]],
  [[wiki/sources/User-guide-workday-drive]]) for overlapping claims about Drive, Notification Designer, or
  AI features — this guide's treatment of those topics is tenant-administration-flavored and may be less
  detailed than a topic-dedicated guide.

## Contradictions

- None identified yet against other ingested sources. This is the first pass at this large source; revisit
  once other sources (e.g. a Financials-specific or Security-specific admin guide) are ingested, since the
  worktags, notifications, and Docs/Drive content here overlaps with topics likely covered elsewhere in more
  depth.
