---
title: "Admin Guide: Payroll"
type: source
updated: 2026-07-18
sources: ["[[raw/Admin-Guide-Payroll.pdf]]"]
tags: [hcm, admin-guide, payroll]
---

# Admin Guide: Payroll

Source: `raw/Admin-Guide-Payroll.pdf` — Workday "Payroll Product Summary," dated May 28, 2026, 1930 pages
(explicitly marked as not part of the final Administrator Guide and subject to change). Apache
FOP/DITA-generated PDF; title metadata is "Payroll."

## Scope and structure

The guide is Workday's admin reference for configuring and operating Workday Payroll. It's organized as:

1. **Core/global Payroll topics**, sequenced to match the payroll lifecycle: setup considerations → pay
   groups/run categories/period schedules → earnings, deductions, and calculations → payroll
   input → payroll processing (on-cycle, off-cycle, retro) → accounting/results/reporting → year-end
   tax reporting.
2. **Country-specific sections**, each layered on top of the core framework: **Payroll for the U.S.**,
   **Payroll for Canada**, **Payroll for the UK**, **Payroll for France**, **Payroll for Australia**, **Payroll for
   Ireland**. Topic titles carry ISO country codes (AUS, CAN, FRA, IRL, UK, USA) when country-specific.
3. A closing **Glossary of Terms**.

Supported countries for Workday Payroll: Australia, Canada, France, Ireland, UK, USA. The guide notes
Workday does **not** report tax information directly to government agencies for the U.S. or Canada —
customers remain responsible for verifying their own compliance.

This note was ingested by sampling the document rather than reading all 1930 pages verbatim: the full
table of contents was captured (giving a complete structural map, reflected in the section list below), and
representative sections were read in depth for concrete claims — both the core/global chapters (payroll
setup considerations, pay run categories, pay for non-active/terminated workers, earnings/deductions/
limits, on-cycle payroll processing, retroactive payroll, year-end tax reporting) and, in a follow-up pass,
each of the six country-specific chapters (Payroll for the U.S., Canada, UK, France, Australia, Ireland —
focused on each country's core statutory-reporting mechanism and tax setup: FLSA/withholding orders/
tax setup (USA), tax setup/ROE (Canada), RTI (UK), DSN (France), STP (Australia), tax setup/
MyFutureFund (Ireland)). Extraction used `pypdf` text extraction (see Method note below); each extracted
chunk's in-document page-header line (e.g. `| Payroll for the U.S. | 1023`) was checked against the
expected TOC section before its content was trusted, since a pypdf-renderer bug under concurrent
multi-agent load was observed to silently return wrong-PDF content earlier in this ingest batch.

## Document map (top-level sections, in order)

Payroll Considerations · Set Up Payroll Processing (dashboards, continuous calculation, pay modeling) ·
Pay Run Categories · Period Schedules · Pay Groups · Pay Cycle Event · Payroll History · Earnings,
Deductions, and Other Calculations (incl. Proration, Payroll Calculations, Pay Accumulations and
Balances, Gross-Ups, Voluntary Deductions, Flexible Payment/Deduction Options, Pay On-Demand, Net
Pay Validation and Arrears) · Payroll Accounting Setup · Payroll Commitments (CAN/USA) · Payslips ·
Compliance · Labor Costing · Multiple Jobs · International Assignment Pay · Payroll Input · Payroll
Processing (on-cycle, off-cycle/on-demand, manual, batch, adjustments, Global Payroll Hub) · Pay
Anomalies · Payroll Third-Party Payments · Payroll and Accounting Results (registers, custom reports,
audits, corrections) · Retroactive Payroll · Year-End Tax Reporting (general, USA, CAN) · **Payroll for the
U.S.** (FLSA, flat sum bonuses, third-party sick pay, tip wages, tax setup, worker tax elections, quarterly
tax reporting, company relationships, withholding orders) · **Payroll for Canada** (tax setup, worker tax
elections, withholding orders, Record of Employment, statutory holiday pay, successor employer) ·
**Payroll for the UK** (tax setup, court orders, civil service pensions, P60, gender pay gap, NI adjustments,
terminated-worker processes, RTI, holiday pay, company vehicles, statutory payments, pensions
auto-enrolment) · **Payroll for France** (staffing/HCM mapping, pay advances, loans, termination
allowances, withholding orders, commuting allowances, contributions/tax setup, DSN reporting, statutory
leave/absence) · **Payroll for Australia** (bonuses/commissions, collective agreements, leave pay, Single
Touch Payroll, superannuation, termination pay, tax setup, withholding orders) · **Payroll for Ireland** (tax
setup, MyFutureFund auto-enrolment pensions, gender pay gap, CSO reporting) · Glossary.

## Claims

### Payroll considerations and tenant setup

- Workday Payroll covers: gathering payroll inputs, integrating third-party providers, calculating gross
  pay/taxes/deductions, pre/post audits, generating accounting entries, paying employees, payslips
  (online/mobile), and reporting.
- Core configuration building blocks: [[wiki/concepts/Pay-group]] (worker grouping for a run), period
  schedule (payment frequency — multiple pay groups can share one if frequency matches),
  [[wiki/concepts/Run-category]] (what to pay for each worker/payment type), and pay run group
  (aggregates multiple pay groups + run categories for processing/reporting).
- Off-cycle payment types: on-demand (adjust/replace standard pay), manual (record a payment made
  outside Workday), reversal (negative version of a completed, unreconciled payment). Payroll for
  France and Ireland do **not** support reversals; Payroll for France does not support manual payments.
- International assignment pay (US/Canada host): a worker can be paid either their entire pay or only
  selected expenses (e.g., housing allowance) in the host country, with base pay continuing via
  third-party payroll in the home country.
- Regulatory reporting mapped by country: USA — quarterly/year-end tax; Canada — year-end tax +
  Record of Employment (ROE); UK — Real Time Information (RTI) + P60; France — Déclaration
  Sociale Nominative (DSN); Australia — Single Touch Payroll (STP).
- FLSA (USA) overtime support covers 7-day (standard), 14-day (healthcare), and 7–28-day (public
  safety) work periods; supports FLSA periods crossing pay periods and look-back processing of
  FLSA-eligible bonuses.
- Net pay validation: a static minimum net pay amount (default 0) is defined per run category; arrears
  tracking/priorities/recoup rules apply when pay is insufficient to cover deductions and the minimum.
- Tenant-wide control is centralized in three tasks: **Edit Tenant Setup - Payroll** (country enablement,
  year-end doc config, costing, payroll result profile, national IDs on withholding elections, continuous
  payroll calculation, accounting, commitments, payslip config, retroactive processing, W-2/W-2C
  alignment), **Edit Tenant Setup - Global** (ESS payment elections per country), **Edit Tenant Setup -
  HCM** (multiple jobs).
- Security model uses constrained (pay-group-scoped), user-based (cross-org, e.g. calculation/
  settlement admins without employee-level visibility), and segment-based (area/institution or
  country-option scoped) security groups; view domains via the Domain Security Policies for Functional
  Area report. Functional areas: Core Payroll (common features) plus AUS/CAN/FRA/IRL/UK Payroll
  (country-specific domains).
- Recommendation: use eligibility criteria to minimize what's processed per run, minimize pay
  component count, and use the **Tenant Analyzer** report to check config against Workday
  recommendations.

### Pay run categories

- A [[wiki/concepts/Run-category]] defines who has a pay result, which pay components resolve, and
  when — for on-cycle, on-demand replacement, on-demand additional, and manual runs. Exactly one
  regular run category is required per pay group; additional nonregular run categories (e.g., bonus) are
  optional. At least one run category must exist to process payroll at all.
- UK and Ireland payroll recommend/require a **single run category approach** — using multiple can
  produce incorrect PAYE/NI or tax results because those calculations rely on balance totals from
  completed pay results.
- Run category settings are not effective-dated: retro recalculation always uses the *current*
  configuration, including pay components added/removed since the original calculation.
- Worker statuses used to scope a run category: Active, Ended Additional Job (multi-job only), On
  Leave (requires "Payroll Effect" enabled on the leave type), Terminated (AUS/CAN/FRA/USA).
  Selection criteria combine with AND within a row and OR across rows.
- Workday auto-processes, regardless of run category configuration: one-time/bonus payments from
  Workday Compensation, one-time payroll input, and employer/employee statutory taxes (for
  CAN/IRL/UK/US non-active workers and on-demand additional payments). Ireland additionally
  requires explicit configuration to calculate statutory MyFutureFund deductions.
- Each pay calculation run processes exactly one run category at a time, so workers get a separate
  payroll result, check/deposit, and payslip per run category they're included in — Workday recommends
  minimizing the number of run categories a worker is in.
- Security: **Set Up: Payroll - Pay Group Specific** domain (Core Payroll functional area) controls run
  category setup; deletion is blocked if the run category is assigned to a pay group or referenced in pay
  component eligibility.

### Pay for non-active (terminated) workers

- Workday can process benefits, bonuses, taxes, severance, retirement contributions, salary
  continuance, and time-off payouts for terminated workers.
- CAN/FRA/USA can set pay-through dates after the pay-period end date; AUS/UK instead process a
  termination subperiod via on-demand/on-cycle/off-cycle payment.
- Country-specific artifacts: AUS — Single Touch Payroll (STP) report to the ATO includes cessation
  type/date (death is **not** a supported AUS termination reason, nor are death-beneficiary payments/
  reporting); UK — P45s generated after payroll completes; Canada — Record of Employment (ROE)
  data populated for terminated workers with ≥1 pay period of insurable earnings; France — termination
  allowances computed by worker status/contract type eligibility, with DSN termination reporting by
  reason and severance-indemnity calculations available.
- Midperiod termination creates a subperiod ending on the termination date; bonus/one-time
  Compensation payments dated after the termination date aren't processed automatically in that
  subperiod.

### Earnings, deductions, and limits

- Earnings and deductions ("pay components") support eligibility by run category, pay group, and
  worker (Workday-delivered or custom calculations, AND within a row / OR across rows).
- Position-based vs. worker-based pay components can't be converted after creation — a new pay
  component with a position worktag must be created instead (relevant to Multiple Jobs, CAN/UK/USA).
- Proration methods: days worked, calendar days, annual days, or none; a tenant-wide toggle enables
  proration for leave/return mid-period.
- [[wiki/concepts/Payroll-limits]] apply against a "balance period" (e.g., year-to-date); Workday delivers
  legislative limits in tax tables for CAN/UK/USA (e.g., 401(k) USA, RRSP CAN). Inactive pay
  components and manual payments don't count toward limits; position-based limits apply per position;
  worker-level overrides apply against *all* limits configured on a pay component. Known
  Workday-delivered gaps: no CAN noncash-gift annual limits, no USA IRS transit limits, no USA HSA
  family→single midyear proration (use limit overrides), and Canada M&A doesn't carry forward
  regulatory limit balances (manual entry required).
- Create Earnings task: Name (payslip display), Code (≤20 chars, used by integrations), Default Payslip
  Name (France: identical bracketed text across multiple pay components creates an aggregated payslip
  line), Country (blank = usable in any country, uses the pay group's currency — FLSA-specific earnings
  must stay USA-only).

### On-cycle payroll processing

- Processing modes: manual, scheduled, or continuous (background). **Smart Calculation** recalculates
  only workers with a pay-impacting event since the last run (it does *not* detect configuration-wide
  changes like an earning definition or state tax-rate update — those require a full calculation).
  **Continuous payroll calculation** processes as pay-impacting events occur and can be paused for
  period-end audits.
- Operational guardrails: never run concurrent processing tasks for the same pay group; never abort a
  running task (let it finish, then use Run Pay Cancel or Cancel Pay Complete); complete all
  on-demand/replacement payments and resolve Error/On-Hold statuses before opening a new period.
- Recommended smart-calculation cadence: full calculation at period start and again at period end
  (before Pay Complete), nightly scheduled smart calculation, and waiting for integrations to finish
  before running smart calculation.
- **Pay Group Lock for Auditing**: a tenant-wide "Lock Pay Groups to Block All Pay Calculations" setting
  (Edit Tenant Setup - Payroll) supports restrictive/PEO-style workflows — a locked pay group blocks
  on-cycle/off-cycle/retro calculation and accounting, and only whole-pay-group Pay Complete is allowed.
- Standard processing sequence: verify input data → (UK) Process HMRC Notifications / (IRL) Process
  Payroll Notifications → process retro payroll (recommended before *every* on-cycle run, including the
  first) → start on-cycle calculation → (optional) lock pay group → run payroll audits → review/correct
  results and accounting → (IRL) validate via Run IRL Payroll Submission before Revenue submission →
  complete retro results → (FRA) generate/verify DSNs → Complete Payroll → (IRL) Process Payroll
  Submissions → reconcile via the Payroll Reconciliation (Results/Payments) report → settlement and
  check/advice printing.
- Ireland: no payment reversals. France: no manual payments, no reversals.

### Retroactive payroll

- [[wiki/concepts/Retroactive-payroll]] recalculates pay results for impacted, completed prior periods,
  reports the difference between original and recalculated results, and pays the difference in the current
  period (as regular pay or an on-demand payment).
- The **No Retro Processing Prior To (NRPPT)** date bounds how far back retro can process for a
  worker — tenant-level "Maximum Months Allowed for Retro Processing" (default 24, max 72, ≤24
  recommended for performance) takes precedence over a worker-level NRPPT date; the date can move
  forward or back but never before an unsupported retro event.
- Retro results can be suspended (excluded from processing, reviewable later) and later canceled/rerun.
- Country-specific retro tax recalculation scope: **UK** — retro hire recalculates NI only; retro termination
  recalculates NI, tax, student/postgraduate loan, and apprenticeship levy components; other UK taxes
  are *not* recalculated for completed periods. **Ireland** — retro termination recalculates tax, PRSI, and
  USC, but not PRSI insurable weeks. **CAN/FRA/IRL/UK(applicable)/USA** — differences are forwarded
  to the current period and taxed at the *current* period's regular-run-category rates.
- Retro does **not**: push deductions into arrears or recoup arrears from completed periods (though it
  does account for an existing arrears balance when computing the difference); process differences for
  workers on international assignments (currency/tax conversion limitations); or recalculate gross-ups.
- USA-specific tenant settings ("Enable Retro Processing from Different Tax Authorities to On-Cycle
  Payroll," "Enable Taxes on Retro Amounts from Prior Tax Authorities") allow retro pay to be taxed using
  the tax authority in effect *during the retro period* rather than the current one.
- Recommendation: run retro at least once before every on-cycle run (including the initial run); don't
  recalculate retirement-savings percentage deductions in retro (avoids double-counting/limit issues);
  resolve negative retro differences (via the Retro Calculation Processing Report) before they cause
  payroll errors.

### Year-end tax reporting

- Workers and admins can view/print year-end forms and corrections via self-service; admins can force
  print for terminated workers even if the worker elected electronic-only delivery.
- Company Payroll Printing Options task governs USA (W-2/W-2PR/W-2GU/W-2VI opt-out, forced print
  for terminated/leave workers, SSN truncation) and Canada (T4/T4A/RL-1 opt-in vs. T4A-RCA/RL-2/NR4
  opt-out) printing elections.
- Year-end business processes (W-2 Year End Process (USA); RL-1 / T4 Year End Process (CAN,
  default definitions)) can only be launched from the **Payroll Year End dashboard**; certain standalone
  tasks (e.g., Create W-2/T4/RL-1 Forms/Data, Publish Year End Tax Documents) cannot run
  concurrently with the business process, while preview/view tasks can (some with a warning). The
  dashboard doesn't support companies in a company relationship.

### Payroll for the U.S. — FLSA, tax setup, withholding orders, Single Legal Entity

- **FLSA wages**: overtime compliance for nonexempt workers (1.5x regular rate over 40hrs/wk).
  Supported work-period types: 7-Day (standard), 14-Day (healthcare, FLSA 8/80 rule), 7-to-28-Day
  (public safety — statutory thresholds vary by workweek length, e.g., 21-day workweek: 159hr
  threshold for firefighters, 128hr for police; requires Workday Time Tracking or a third-party system
  with period-based overtime calculation). Bonuses entered as payroll input with coverage dates
  automatically adjust the FLSA "regular rate" retroactively on each impacted work period, recalculate
  the overtime premium, and pay the difference — without needing retro processing in many cases.
- FLSA limitations: coverage dates only calculate back to when FLSA adjustments were enabled;
  ongoing gross-ups spanning multiple FLSA periods pay the full grossed-up amount in the first period
  only; FLSA bonus earnings must be amount-based (referencing the payroll input/one-time-payment
  amount directly) — no related calculation or PCRC; not supported for workers with a U.S.
  international assignment position; not applicable to Buy Time Off.
- Setup flow: FLSA Work Period Calendar Rules (condition-based worker assignment) → FLSA Work
  Period Calendars (Work Period Type drives periods/year: 7-day=53, 14-day=27, public-agency
  periods rounded up, e.g. 25-day≈14.6→15) → Schedule FLSA Work Period Calendar Update
  (auto-flags calendars expiring within 90 days) → FLSA earnings (separate earning per calculation
  type: regular rate, premium rate, straight-time-of-OT+premium, bonus-allocation-across-coverage) →
  payroll input with coverage dates for FLSA bonuses. Workers can only belong to one FLSA calendar
  at a time; moving workers between calendars is discouraged (breaks prior-period adjustments).
- **Tax Setup (USA)**: multi-jurisdiction taxation mechanisms — payroll input + worktags (infrequent),
  Tax Location Mapping/TLM (one-off, incl. via Workday Time Tracking work-location entry), and
  Ongoing Multiple Work Jurisdictions/OMWJ (recurring fixed-percentage splits across jurisdictions per
  pay period). Nonresident aliens (NRAs) taxed with reference to configured tax treaties, feeding 1042-S
  reporting. Coverage includes all states plus Guam, Puerto Rico, and the U.S. Virgin Islands.
  State-to-state reciprocity agreements are applied automatically for workers who live in one state and
  work in another.
- Limitation: Workday **never** applies percentage tax allocation splits to SUI taxable/subject wages —
  SUI and SUI-based taxes always apply to the worker's primary work state regardless of allocation
  configuration. Customers must maintain their own tax-authority exceptions on pay component groups
  (e.g., excluding Pennsylvania from a "State Withholding Taxable Reduction" PCG that otherwise
  reduces state taxable income for 401(k) contributions in all other states).
- Bonus/supplemental federal taxation: combined with regular pay → flat rate or standard withholding;
  paid on a separate check → flat rate or aggregate-standard (aggregates supplemental with the last
  completed regular period's wages, then subtracts the regular tax already withheld).
- **Withholding orders (IWOs)**: supported types are Bankruptcy, Creditor Garnishment, Federal
  Administrative Wage Garnishment, Federal Student Loan, Federal Tax Levy, State Tax Levy, Support
  Order (incl. Lump Sum), and Wage Assignment. Workday calculates withholding from disposable
  earnings (incl. arrears and agency/employer fees), enforces limits and priority, aggregates multiple
  IWOs to avoid exceeding per-type limits, and integrates with the OCSE's system-to-system eIWO
  program. Workers **cannot** view their own IWOs in Workday; an IWO being calculated in an
  in-progress payroll cannot be deleted (only inactivated); IWOs aren't supported for workers with a
  U.S. international assignment position.
- **Single Legal Entity (SLE)**: tracks transactions per related company, enables consolidated and
  individual reporting and transactions between nonlegal entities, and — notably — Workday enforces
  tax and withholding-order **limits across all companies** in the same SLE relationship, not per company.

### Payroll for Canada — tax setup, Record of Employment (ROE)

- **Tax setup (CAN)** sequence: Company Tax ID (Business Number, Non-Resident Tax Account) →
  Company Federal Taxes → Company Province/Territory Taxes → Province Payroll Tax for
  Northwest Territories/Nunavut (+ worker exemptions) → optional Nonresident Tax Treaty
  Withholding → PCG tax-authority exceptions → Workers Compensation → RPP/DPSP Registration
  Number configuration → worker tax elections.
- Federal tax config: payroll-account "reference numbers" (last 4 digits) drive each worker's
  Employment Insurance (EI) rate — separate reference numbers required for reduced-EI-rate workers,
  with a default reference number for standard-rate workers; the reduced EI rate applies nationally,
  including Quebec. Bonus taxation uses a **Regular** method (annualize current periodic wages ×
  pay periods/year) or **YTD** method (periodic wages × remaining periods + YTD taxable income),
  defaulting to Regular. Optional CPP Coverage (CPT124) enables CPP deduction/remittance for
  employers who filed form CPT-124 with the CRA.
- Provincial/territory taxes vary by province: BC, Manitoba, Newfoundland & Labrador, and Ontario
  each have a Payroll Tax / Health Tax toggle with annual exemption + rate (or Exempt) starting the
  first day of a calendar year (Ontario Health Tax additionally needs an employer health-tax number);
  Québec requires the Québec Enterprise Number (REQ), a Revenu Québec Identification Number,
  and a CRA-aligned Reference Number, plus its own Regular/YTD bonus tax method.
- **Record of Employment (ROE)**: generated for interruption-of-earnings events — termination, leave
  of absence, organization-assignment change, pay-frequency/schedule change — or on-demand when
  Service Canada requests one outside a triggering event. Delivered creation criteria include leave/
  termination event types, company transfer, "Last Day For Which Paid Prior to First Day of Leave," and
  more; earnings/deductions carry an ROE reporting type controlling pay-period allocation of insurable
  earnings/hours and separation-payment reporting.
- Strong recommendation: use Workday as the ROE system of record for **all** corrections and
  amendments — changing/correcting/amending ROE data directly in Service Canada's ROE Web
  desynchronizes Workday from Service Canada with **no way to resync**.
- Limitations: Workday does not auto-update an ROE's status to "Issued" when Service Canada
  accepts it in ROE Web — the Service Canada import file must be manually downloaded and the
  "Canada ROE Inbound" integration run to sync status; 13-pay-periods-per-year frequencies aren't
  supported (manual ROE creation/issuance required); ROE isn't supported for workers on international
  assignment in Canada.
- Integrations: "Canada ROE Outbound" only includes Approved-status ROEs (manual upload to
  Service Canada; on rejection, un-approve → correct in Workday → recreate/reapprove → resend,
  never edit directly in Service Canada); "Canada ROE Inbound" imports only Issued-status ROEs;
  "Import_ROE_Prior_Period_History_Results" web service loads historical insurable hours/earnings
  pre-implementation (recommended ≥1 year, one line per period per worker).

### Payroll for the UK — Real Time Information (RTI) reporting

- Workday UK Payroll submits/retrieves data directly via HMRC's RTI online service: Earlier Year
  Update (EYU, supported only for the 2018-19 and 2019-20 tax years), RTI Full Payment Submission
  (FPS, sent every time workers are paid), RTI Employer Payment Summary (EPS), and HMRC
  Notifications (tax code updates).
- **Payroll ID** uniquely identifies a worker's employment for RTI purposes and must stay stable across
  job changes/transfers within the same UK employer reference. When migrating from a legacy payroll
  system, the legacy payroll ID **must be loaded before Workday generates the new one** — it cannot
  be added retroactively, and its absence can prevent HMRC from matching the worker's history.
- Year-end sequencing to avoid data conflicts: correct RTI FPS exceptions → send FPS → send EPS →
  (for prior-year corrections) run an EYU (2018-19/2019-20 only) or submit corrections via EPS+FPS
  (2020-21 onward).
- Limitations: legacy reports (View UK RTI EPS/FPS Data, View UK RTI FPS Exceptions) cap at 1,000
  rows, paginated by ascending Payroll ID — Workday recommends the newer "View Advanced UK RTI
  FPS Data"/"Exceptions" reports instead; RTI isn't supported for international assignments or
  pensioners payroll.
- Operational detail: a single pay period can require **multiple FPS submissions** when subsets of
  workers have different numbers of subperiods (e.g., most workers on the full period, a handful with 2
  subperiods, one worker with 3 — each distinct scope is a separate FPS). "Enable Smart RTI" avoids
  duplicating unchanged results on FPS reruns. BACS hashcode errors (missing bank details) should be
  excluded from the on-cycle FPS submission and resolved separately (HMRC stopped requiring BACS
  hashcode notification from the 2024/2025 tax year onward). RTI figures must use a decimal **point**,
  not a comma — HMRC rejects other separators.
- Recommendation: don't add approval steps to the RTI FPS Submission Event business process.

### Payroll for France — Déclaration Sociale Nominative (DSN) reporting

- DSN covers monthly payroll results (incl. on-demand additional payments), absences, workers
  returning from absence, and terminations; Workday can auto-deposit submissions to
  net-entreprises.fr or generate a `.txt` file for manual upload. Supports nil declarations (no employees
  to report), overriding the DSN technical spec version, manual data overrides, and replace/cancel of an
  existing DSN.
- Config levers include: which establishments report in each DSN; URSSAF contribution routing
  (single location for all establishments, or per-establishment deduction recipients); IJSS subrogation
  reporting rules (configurable by absence type/worker detail); health/disability coverage (mutuelle et
  prévoyance) — Workday DSN **only** supports health care, contingency, and supplemental
  retirement benefit plans; workplace risk-hazard exposure (via a "Memo - Prevention Account
  Exposure Factors [FRA]" deduction or value-comparison calculations tied to FRA Prevention Account
  pay component groups).
- Absence reporting: mapped to DSN rubrics S21.G00.60.001 / S21.G00.65.001; consecutive time-offs
  mapped to the same rubric report as **one** absence in the DSN, but absences separated by
  nonworked days are **not** treated as consecutive (recommendation: include nonworked days within
  the time-off span for accurate reporting).
- Workers with prior DSNs from another payroll system: Workday only includes events/changes
  occurring **after** the worker's first Workday payroll result — earlier history requires a manual
  absence DSN, an FCTU, or a manual entry; a minimum order number and the worker's prior temporary
  technical number (NTT) must be set manually for continuity.
- Limitations: monthly DSN includes on-demand additional/replacement payments targeting the current
  period or a not-yet-reported prior period; DSN submissions are capped at fewer than 20,000 workers.
  Recommendation: verify DSN data before completing payroll — changes aren't possible afterward.
- The **contract number** is DSN's unique tracking identifier from hire to termination and must remain
  stable across internal transfers/contract conversions.

### Payroll for Australia — Single Touch Payroll (STP)

- STP reports tax and superannuation obligations to the ATO; Workday supports **STP Phase 2**.
  Reduces/removes the need for separate reporting to other agencies (e.g., Services Australia).
- Migration considerations: starting Workday at the beginning of a tax year needs no YTD transfer for
  STP; starting mid-year should consider transferring YTD amounts, since omitting them produces
  incorrect Superannuation MSCB Cap calculations and PAYG Withholding on lump sums/bonuses/
  backpay; transferring YTD data requires the prior system to support a zero-dollar YTD "zero out"
  update event and affects BMS ID configuration.
- Limitations: no support for updating tax years that weren't originally submitted via Workday; only
  salary/wages and working-holiday-maker income types are supported.
- Setup sequence: generate/record a Business Management Software (BMS) ID → configure company
  STP details (Payer Branch Code for PAYG withholding, postcode, country, ATO contact, Working
  Holiday Maker Employer Registration, optional STP Final Event Indicator override for terminated
  workers) → map earnings/deductions to STP Reporting Categories → ATO STP integration.
- STP Reporting Categories: a pay component can map to only **one** category; rows already used on a
  submitted STP report can't be removed (would corrupt historical reporting); category mappings are
  scoped to non-overlapping Effective Tax Year ranges.
- Two STP report types: **Submit Pay Event** — created every time a worker is paid (regular, on-demand,
  zero-tax, zero-net); missing one for an off-cycle payment causes company totals (though not the
  payee's YTD) to misreport. **Update Pay Event** — used only when *not* paying workers: BMS/Worker
  ID migration updates, amendments to finalized years, end-of-financial-year finalization, misclassification
  corrections with no additional payment; prior-year update events require that STP was already
  submitted for that company via Workday in that year.
- Like UK Payroll ID, the AUS payroll ID must be preloaded from the legacy system before Workday
  generates its own (no retroactive backfill), and must remain stable within an Australian employer
  reference across job changes.

### Payroll for Ireland — tax setup and MyFutureFund auto-enrolment pensions

- **Tax setup (IRL)**: Employer Registration Number (ERN) setup records a 7-digit+letter(s) Revenue ID,
  a P12 digital certificate (enables ROS submission), and an Agent TAIN for third-party filers; multiple
  companies can share one ERN so worker YTD totals carry over between them. Worker taxes
  (LPT/PAYE/USC) auto-populate from each Revenue Payroll Notification (RPN); PRSI, director details,
  and PAYE exclusion orders must be entered manually. Tax elections are never deleted, only
  superseded by newer ones. No RPN on file → taxed on an emergency basis.
- **Employment identifier**: normally auto-generated on hire/rehire/cross-ERN or international transfer;
  editable only before payroll results are calculated for the worker, and never deletable (only
  correctable/rescindable) afterward. A new identifier should never be assigned when one already
  exists for the same employment, since Revenue may record it as a separate employment.
- **MyFutureFund** (national auto-enrolment pension scheme): Workday calculates employee/employer
  contributions as part of payroll and automates AEPN (Automatic Enrolment Payroll Notification)
  submission to NAERSA. MyFutureFund employee contributions are deducted **before** Local
  Property Tax (LPT) when both apply. Arrears handling: insufficient net pay caps the contribution at
  available net pay, reports the shortfall to NAERSA (code INPA), and auto-recoups it in a later period
  via the "IRL PEN AE Pay Adjustment" deduction (partially, if net pay remains insufficient).
- Retro: a retro hire brings retro pay into the current on-cycle pay and calculates MyFutureFund
  contributions on that period's gross; a retro termination does **not** recalculate MyFutureFund
  contributions but does forward/report any differences to NAERSA.
- Recommendation: run Revenue and NAERSA payroll submissions **separately** (don't select "Submit
  to Revenue" and "Submit to NAERSA" simultaneously in the same run).

## Open questions

- The document is explicitly labeled "not part of the Workday Administrator Guide and subject to further
  change" (dated May 28, 2026) — treat any specific UI field name or step sequence as provisional until
  cross-checked against the published Administrator Guide.
- Within the six country chapters, this pass focused on each country's primary statutory-reporting/tax
  mechanism (FLSA/withholding orders/tax setup for the U.S.; tax setup/ROE for Canada; RTI for the
  UK; DSN for France; STP for Australia; tax setup/MyFutureFund for Ireland). Country-specific topics
  outside that focus — e.g., USA flat sum bonuses and company relationships (Common Pay
  Agent/Paymaster, M&A), Canadian statutory holiday pay and successor employer, UK court orders/
  civil service pensions/pensions auto-enrolment/holiday pay, French loans/termination allowances/
  statutory leave, Australian superannuation/termination pay/collective agreements, and Irish gender
  pay gap/CSO reporting — are still only mapped at table-of-contents granularity and would benefit from
  a further targeted read if those topics become load-bearing for a query.
- Sections on Payroll Accounting Setup, Payroll Commitments, Payslips, Compliance, Labor Costing,
  Multiple Jobs, Payroll Input, Pay Anomalies, Payroll Third-Party Payments, and Payroll and Accounting
  Results were mapped structurally (table of contents) but not sampled in depth in this pass.

## Contradictions

None identified against existing wiki content (this is the vault's first Payroll source ingest).
