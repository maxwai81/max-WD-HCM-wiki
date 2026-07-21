<!--
Append-only log. Do not edit or delete past entries.
Format, one block per event, newest at the bottom:

## [YYYY-MM-DD] ingest | <title>
- <1-3 bullet summary of what was added/changed>
- touched: wiki/sources/..., wiki/concepts/...

## [YYYY-MM-DD] query | <topic>
- <durable insight filed back, if any>

## [YYYY-MM-DD] lint
- <findings, one per line>
-->

## [2026-07-18] init
- Created vault schema (CLAUDE.md), directory skeleton, and navigation files (index.md, log.md, wiki/overview.md).
- Scope: Workday HCM product knowledge. raw/ already contains ~19 unprocessed PDFs (admin/user guides, DR plan, UMSA/USLA docs) awaiting ingest.

## [2026-07-18] ingest | Admin Guide: Human Capital Management
- Ingested the 3,212-page HCM admin guide covering Worker Information, Recruiting, Staffing, Compensation, Benefits, Talent, Skills/Skills Cloud, Learning, Scheduling, Absence, Time Tracking, Safety Incident Tracking, HCM Hubs, and Innovation Services (Workday Assistant/Everywhere/Help).
- Captured full table of contents and full glossary verbatim as structural backbone; extracted and condensed all "Concept"/"What It Is"/"Business Benefits" sections into ~140 atomic, page-cited claims.
- touched: wiki/sources/Admin-guide-human-capital-management.md

## [2026-07-18] ingest | Admin Guide: Integrations
- Ingested the 2488-page Workday Integrations admin guide: EIB (incl. full ~127-template catalog), Workday Connectors (Benefits/Financials/HCM/Student/Payroll), Global Payroll Connect (PECI/DCoD/WECI/Global Payroll Reconciliation), Orchestration for Integrations, Workday Extend, Workday REST API, and Workday Web Services/Integration IDs.
- Captured setup-considerations and concept-level detail in full; schema/reference-heavy stretches (per-connector XML/CSV field schemas, REST endpoint parameter tables) indexed by heading rather than transcribed verbatim.
- touched: wiki/sources/Admin-guide-integrations.md

## [2026-07-18] ingest | Admin Guide: Payroll
- Ingested Workday's Payroll admin/product-summary guide (1930 pages) via full exhaustive pass: complete TOC as a structural map, deep-read of the core global payroll chapters (setup, run categories, non-active worker pay, earnings/deductions/limits, on-cycle processing, retro, year-end), and deep-read of all six country-specific chapters (USA: FLSA/withholding orders/tax setup/SLE; Canada: tax setup/ROE; UK: RTI; France: DSN; Australia: STP; Ireland: tax setup/MyFutureFund).
- Remaining gaps are narrow and named in Open Questions (secondary country topics like UK pensions auto-enrolment, French statutory leave, AUS superannuation; cross-cutting chapters like Payroll Accounting, Commitments, Payslips, Compliance, Labor Costing not yet deep-read).
- touched: wiki/sources/Admin-guide-payroll.md

## [2026-07-18] ingest | Admin Guide: Manage Workday
- Ingested full 1490-page tenant-administration admin guide covering Tenant Setup, Business Process Framework (largest chapter), Organizations/Roles/Hierarchies, Calculated Fields/Calculations, Duplicate Management, Auditing, Implementation Tools/Customer Central, User Experience, Worktags, and Collaboration.
- No contradictions found against existing sources at ingest time; flagged as needing a cross-check pass once more sources were ingested.
- touched: wiki/sources/Admin-guide-manage-workday.md

## [2026-07-18] ingest | Admin Guide: Reporting and Analytics
- Ingested the full 1068-page Reporting and Analytics admin guide covering Custom Reports/Report Writer, Report Designer (BIRT), Discovery Boards, Prism Analytics, People Analytics (incl. VIBE Index), Worksheets, Slides, and Reporting on Modeled Data Sources (OfficeConnect), plus a shared cross-module glossary.
- Notable: Slides is being retired 2026-10-16 with no replacement; source has a minor internal inconsistency on People Analytics data-history requirements (13 vs 14 months) noted as an open question.
- touched: wiki/sources/Admin-guide-reporting-and-analytics.md

## [2026-07-18] ingest | Admin Guide: Authentication and Security
- Ingested the full 376-page Workday Authentication and Security admin guide: authentication policies/MFA/step-up/SAML/OIDC/OAuth/risk-based auth, the full configurable-security model and all security group types, integration security (X.509/PGP), account lifecycle management, data privacy (masking/purging/scrambling), and data security (KMS/BYOK).
- Captured as a single wiki/sources page organized by subheading.
- touched: wiki/sources/Admin-guide-authentication-and-security.md

## [2026-07-18] ingest | Admin Guide: Workday Studio
- Ingested full 369-page Workday Studio admin/product guide: assemblies, transports, components, steps, assembly modules, subassemblies, custom Java/Spring elements, MVEL + helper objects, Studio integration services, CLAR/JAXB/Ivy, deployment/launching/monitoring (Process Monitor, Consolidated Report Viewer, AUnit, Web Service Tester, Assembly Debugger), Studio preferences, assembly runtime version history, and sample assemblies.
- Noted 2 internal source inconsistencies (PrismAnalytics `operation` param options; json-transformer `Fail No Match` values) as open questions rather than resolving unilaterally.
- touched: wiki/sources/Admin-guide-workday-studio.md

## [2026-07-18] ingest | User Guide: Workday Worksheets
- Ingested the 368-page Workday Worksheets user guide: workbook creation/references/formatting, calculations and array formulas, collaboration/security model, live Workday data (structured references, global prompts, instance values), workbook templates, data analysis (filters, pivots, subtotals), and the ~400-function reference (categories, errors, rounding, units).
- Diagnosed and worked around a pypdf extraction bug (non-deterministic page content) by switching to pdfminer.six for reliable text extraction.
- touched: wiki/sources/User-guide-workday-worksheets.md

## [2026-07-18] ingest | User Guide: Workday Prism Analytics
- Ingested the full 298-page Workday Prism Analytics user guide, covering language setup, the 5-phase data management workflow, Prism tables vs. base/derived datasets, Managing Connections (external data sources: Redshift, S3, Azure Synapse/Blob, BigQuery, GCS, Salesforce, SFTP, Snowflake), securing data, analytic dimensions, analytic data sources, and the Prism Expression Language + regex reference.
- An initial ingest pass incorrectly concluded 93% of the file was an unrelated "Custom Reports and Analytics" guide; a re-review (prompted by the user, who correctly identified Prism's defining purpose as blending external datasets with Workday data) found this was wrong — the content matches the TOC throughout, just further into the file than first checked. Page-by-page verbatim transcription of all ~278 pages was not done.
- touched: wiki/sources/User-guide-workday-prism-analytics.md

## [2026-07-18] ingest | Admin Guide: Workday AI
- Ingested Workday's 96-page Workday AI admin guide covering Agent System of Record (ASOR), agent security/execution modes, Agent Gateway, Agent Marketplace, five Workday-built agents (BP Optimize, Payroll, Self-Service, Planning, Deployment), Sana Core/Enterprise, Platform Consumption Console, and AI Data Contributions/UMSA transition.
- Captured atomic claims by section with page citations; flagged 5 open questions.
- touched: wiki/sources/Admin-guide-workday-ai.md

## [2026-07-18] ingest | User Guide: Workday Central Login
- Captured WCL account creation, MFA/authenticator concepts, and the security-settings FAQ (password recovery, SMS country support).
- Flagged an internal contradiction: SMS password-reset is stated as North-America-only, but the guide separately lists a much broader SMS-authentication country list.
- touched: wiki/sources/User-guide-workday-central-login.md

## [2026-07-18] ingest | User Guide: Workday Notification Designer
- Captured notification template lifecycle (create, publish, categorize), multi-language layouts, file download/OX migration, and the permission model.
- Documented the 200KB per-language-instance size limit and the "1 data row per template" constraint.
- touched: wiki/sources/User-guide-workday-notification-designer.md

## [2026-07-18] ingest | User Guide: Workday Slides
- Captured Slides' presentation/tile model, Worksheets/People Analytics data linking, refresh behavior, and presentation limits.
- Noted the product's October 16, 2026 retirement (no replacement) and flagged a contradiction between stated image limits (100 vs. 200) in the same source.
- touched: wiki/sources/User-guide-workday-slides.md

## [2026-07-18] ingest | User Guide: Workday Docs for Layouts
- Captured the document layout lifecycle (create/publish/preview/deactivate), dynamic data/condition rules, multi-language instances, and two worked printing workflows.
- Recorded the full list of supported report data sources (Compensation Review, Invoices, Student, Learning, Talent Cards, etc.).
- touched: wiki/sources/User-guide-workday-docs-for-layouts.md

## [2026-07-18] ingest | User Guide: Workday Drive
- Captured folder/file ownership and sharing rules (explicit vs. inherited access, ownership transfer, link/group/individual sharing), file-type support, and permission matrices for files and folders.
- Documented mobile app viewing limitations and Drive's role as the shared storage layer behind Slides, Notification Designer, Worksheets, and Workday Docs.
- touched: wiki/sources/User-guide-workday-drive.md

## [2026-07-18] ingest | User Guide: Workday Discovery Boards
- Ingested 58-page product summary covering the Discovery Board workflow (create → configure → modify → prepare → share), viz types, reporting limits, security model, and admin curation features.
- Noted this content is explicitly marked "not part of the Workday Administrator Guide and is subject to further change."
- touched: wiki/sources/User-guide-workday-discovery-boards.md

## [2026-07-18] ingest | Workday Disaster Recovery Plan
- Ingested 8-page confidential DR Plan: declaration process, customer communications, private-cloud vs. public-cloud (Multi AZ) failover strategy, and twice-yearly DR testing cadence.
- Cross-referenced against the SLA's formal RTO/RPO commitments; flagged that the raw PDF still contains an internal approval table marked for removal before publishing.
- touched: wiki/sources/Workday-disaster-recovery-plan.md

## [2026-07-18] ingest | Universal Main Subscription Agreement (US and Canada, v26.2H)
- Ingested 9-page UMSA legal template covering payment terms, IP ownership, confidentiality, security/privacy, warranties, indemnification, liability caps, and termination.
- Flagged as a legal/contractual document — legal review advised before relying on any clause for customer-specific decisions.
- touched: wiki/sources/Umsa-us-can-v262.md

## [2026-07-18] ingest | Universal Service Level Availability and Support Policy
- Ingested 4-page SLA policy: 99.9%/99.5% uptime commitments, scheduled maintenance windows, service response targets, RTO/RPO by product line, and 5-tier support severity/response framework.
- Flagged as a legal/contractual document tied to UMSA Clause 10.13 (Service Credits) — legal review advised for numeric commitments.
- touched: wiki/sources/Usla.md

## [2026-07-20] query | Visual org creation and worker moves
- User asked how to quickly create organizations and move workers visually; wiki's existing Organizations-Workday page didn't cover this, so drilled into raw Admin-Guide-Manage-Workday (p.900-906) and found the Org Studio and Mass Actions feature (drag-and-drop reorg planning + bulk implementation via Worksheets).
- Filed new wiki/concepts/Org-Studio-and-Mass-Actions.md and cross-linked it from Organizations-Workday.md.
- touched: wiki/concepts/Org-Studio-and-Mass-Actions.md, wiki/concepts/Organizations-Workday.md, index.md

## [2026-07-18] consolidation
- Created 21 wiki/entities and 23 wiki/concepts stub pages cross-linking all 19 ingested sources, per the vault's link-density rule.
- Rebuilt index.md with the full sources/entities/concepts catalog, and updated wiki/overview.md to reflect the vault's now-complete initial ingest and known gaps.
- touched: index.md, wiki/overview.md, wiki/entities/*, wiki/concepts/*

## [2026-07-20] tooling | Full-text index of raw PDFs
- Extracted `pdftotext -layout` output for all 19 raw PDFs into new `raw/fulltext/*.txt`, a derived (non-citable) search aid so future Query-workflow drill-ins can `grep -ril` across all sources at once instead of guessing page ranges per PDF.
- Documented the convention (and the note to regenerate on new/replaced raw sources) in wiki/overview.md.
- touched: raw/fulltext/*.txt (new), wiki/overview.md

## [2026-07-20] query | Homepage View Your Profile shortcut
- Confirmed Workday delivers a Home "View Your Profile" card (Recommended For You) linking to View Worker Profile, plus profile-photo → View Profile and Quick Actions/Shortcuts alternatives.
- Filed durable synthesis for customer FAQ-style "can we put View Profile on Home?"
- touched: wiki/synthesis/Homepage-view-your-profile-shortcut.md, index.md
