---
title: Overview
type: synthesis
updated: 2026-07-20
sources: []
tags: [hcm, overview]
---

# Overview

This vault covers Workday HCM product knowledge: admin/user guide content across [[wiki/entities/Core-HCM|Core HCM]] and adjacent Workday product surfaces. All 19 raw sources originally dropped into `raw/` have been ingested — see [[index]] for the full catalog.

## Scope covered

- **Core HCM**: Worker Info, Recruiting, Staffing, Compensation, Benefits, Talent, [[wiki/entities/Skills-Cloud|Skills Cloud]], Learning, Scheduling, Absence, Time Tracking, Safety Incident Tracking, Hubs, Innovation Services.
- **Payroll**: pay groups/run categories, earnings/deductions/limits, on-cycle/retro/year-end processing, and all six country-specific chapters (US, Canada, UK, France, Australia, Ireland).
- **Tenant administration**: [[wiki/concepts/Business-Process-Framework|Business Process Framework]], [[wiki/concepts/Organizations-Workday|Organizations]]/[[wiki/concepts/Roles-Workday|Roles]], [[wiki/concepts/Calculated-Fields|Calculated Fields]], [[wiki/entities/Object-Transporter|Object Transporter]], [[wiki/entities/Customer-Central|Customer Central]].
- **Integrations**: [[wiki/entities/Enterprise-Interface-Builder|EIB]], [[wiki/entities/Workday-Connectors|Connectors]], [[wiki/concepts/Global-Payroll-Connect|Global Payroll Connect]], [[wiki/entities/Workday-Studio|Workday Studio]], REST/SOAP APIs, Orchestration, Extend.
- **Reporting & Analytics**: Custom Reports, [[wiki/entities/Discovery-Boards|Discovery Boards]], [[wiki/entities/Prism-analytics|Prism Analytics]], People Analytics, [[wiki/entities/Workday-Worksheets|Worksheets]], [[wiki/entities/Workday-Slides|Slides]], OfficeConnect.
- **Security**: [[wiki/concepts/Authentication-Policy|authentication policies]], [[wiki/concepts/Multifactor-Authentication|MFA]], SAML/OIDC/OAuth, [[wiki/concepts/Security-Group|security groups]], [[wiki/concepts/Workday-Key-Management-Service|KMS]], data privacy.
- **AI**: [[wiki/concepts/Agent-System-of-Record|Agent System of Record]], Agent Gateway, Sana, Workday-built agents, AI Data Contributions.
- **Legal/operational**: [[wiki/entities/Universal-Main-Subscription-Agreement|UMSA]], [[wiki/entities/Universal-Service-Level-Availability-Policy|USLA]], Disaster Recovery Plan.

Not scoped to a specific customer tenant unless a raw source says otherwise.

## Full-text index

`raw/fulltext/` holds a plain-text extraction (`pdftotext -layout`) of every PDF in `raw/`, one `.txt`
per source, regenerated 2026-07-20. This isn't a raw source itself (no citations point to it) — it's a
derived search aid so a query can `grep -ril "<term>" raw/fulltext/*.txt` across all sources in one shot
instead of guessing page ranges per PDF. When drilling into `raw/` for verbatim wording per the Query
workflow, search here first, then open the matching PDF at the reported page for citation. Re-run the
extraction if a new raw source is added or an existing one is replaced.

## Known gaps / open items

- **Payroll**: a handful of narrow cross-cutting sections (Payslips, Labor Costing, Compliance dashboards, Third-Party Payments, Accounting Results, Multiple Jobs, Pay Anomalies) were not deep-read — flagged in that page's Open Questions.
- **Reporting and Analytics**: a minor internal source inconsistency on People Analytics data-history requirements (13 vs. 14 months) is unresolved.
- Several ingested admin guides are product-level "summary" guides rather than full field-by-field references (Payroll, Reporting and Analytics, HCM) — deep configuration-table detail was indexed by heading rather than transcribed verbatim in the densest reference sections (e.g. Integrations' per-connector schemas, Workday Studio's step-by-step reference, Worksheets' ~400-function catalog).

## Open questions

- None outstanding on vault scope — confirmed as Workday HCM product knowledge.
