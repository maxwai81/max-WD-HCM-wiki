---
title: "Admin Guide: Human Capital Management"
type: source
updated: 2026-07-18
sources: ["[[raw/Admin-Guide-Human-Capital-Management (1).pdf]]"]
tags: [hcm, admin-guide, core-hcm]
---

## Summary

3,212-page Workday admin guide (dated May 28, 2026), the largest and most central source in this
vault so far. It is the core reference for [[wiki/concepts/Core-HCM|Core HCM]] and adjacent product
surfaces bundled under the HCM subscription. Per the source's own framing, it covers four umbrella
areas — Human Resource Management, Employee Experience, Workforce Management, and Talent
Management — realized as these major chapters (with approximate starting page):

1. Worker Information (p.28) — personal/contact data, IDs, photos, documents, worker tags, former
   workers, skills/experience, talent statements.
2. Country-Specific Information and Reporting (p.145) — localization, China/France/US regulatory
   reporting, establishments.
3. Recruiting (p.176) — requisitions, evergreen requisitions, candidates, career sites, campaigns,
   job postings, agencies, referrals, questionnaires, assessments, interviews, offers, onboarding.
4. Staffing (p.524) — staffing models, job catalog, positions/jobs, hiring restrictions, employment
   agreements, contracts, hire/terminate, contingent workers, Form I-9, Change Job, multiple jobs,
   international assignments, organization assignments, headcount plans, HR Partner Hub.
5. Compensation (p.997) — components, grades/steps, benchmarking, plans (salary/hourly/allowance/
   commission/merit/bonus/stock/calculated), compensation basis, compensation reviews, statements,
   severance.
6. Benefits (p.1258) — coverage/providers/groups, costs and rates, plans (health/insurance/
   retirement/HSA/ESPP), programs, enrollment events, cross-plan dependencies, credits/surcharges,
   open enrollment, passive events, EOI, COBRA, ACA, Medicare, dependents, Wellness.
7. Talent (p.1550) — goals, development items, career interests/hub, talent marketplace, career
   profile, talent reviews, employee reviews, calibration, feedback, check-ins, succession, talent
   pools, workforce metrics.
8. Skills and Skills Cloud (p.1878).
9. Learning (p.1922) — setup, content, security, pricing, enrollments, extended enterprise learning.
10. Workday Scheduling (p.2211) — centralized scheduling, optimization engine, labor demand
    forecasting.
11. Absence (p.2317) — time off, leave of absence, absence occurrences/tables/calculations.
12. Time Tracking (p.2744) — time entry, calculations, attestations, validations, review/approval.
13. Safety Incident Tracking (p.3035).
14. Employee and Manager Self-Service (p.3038).
15. HCM Hubs (p.3041) — HCM Admin Hub, Manager Insights Hub, Personal Information Hub.
16. Worklets and Reports for HCM (p.3096).
17. HCM Innovation Services (p.3102) — Workday Assistant, Workday Everywhere, Workday Help.
18. Glossary (p.3194-3212).

Note: [[wiki/sources/Admin-guide-payroll|Payroll]] is documented in a **separate** admin guide, though
this guide describes HCM-to-Payroll integration points extensively (compensation elements, time
calculation tags, benefit deductions/earnings). Given the source's size, this ingest prioritized broad
coverage of every chapter's core mechanisms and terminology over verbatim transcription of every
step-by-step task; the full table of contents and full glossary were captured in entirety and are the
most reliable index of exact task/report/domain names for follow-up drill-in.

## Claims

### Worker information & personal data

- [[wiki/concepts/Active-consent-preferences]] let a tenant collect explicit consent (GDPR-style) from
  workers for processing categories of personal data, by country and processing purpose; consent
  differs from passive consent (silent/implied); purge of related [[wiki/concepts/Purgeable-Data-Type|Purgeable Data Types (PDTs)]] requires Do-Not-Consent status in **all** countries where a person has consent (p.29-33).
- Workday supports **Personal Information by Country**: a person can have multiple concurrent
  country-specific personal-info records (international transfer, international assignment with
  home+host position, additional jobs in multiple countries, or pre-hire consideration); segmented
  by the `Set Up: Personal Information Country Security Segments` domain (p.33-37).
- [[wiki/concepts/Custom-label|Custom labels]] (Maintain Custom Labels task) can rename terms like
  "Gender" or "Country" tenant-wide (fields, help text, prompts, tasks, validations, report
  names/fields) but cannot override certain government-mandated labels (e.g. CMS VDSA "Beneficiary
  Sex Code", UK "Gender Pay Gap"/RTI FPS "Current Gender", or country ISO code/region/subregion)
  (p.40, 51).
- Worker photo guidance: max 10MB, ~200x200px square images recommended, transparent PNG preferred,
  no CMYK, JPG/PNG/GIF supported; secured via `Self-Service: Personal Photo` / `Person Data: Personal
  Photo` domains plus the Photo Change business process (p.104-106).
- [[wiki/concepts/Worker-tags|Worker tags]] let admins tag up to 500 workers at once into candidate/
  succession/talent pools via the profile Tag icon, a Worker-object report, or a saved Find Workers
  search (p.114).
- The **Employee Timeline** report gives a side-by-side annual comparison of a worker's job,
  compensation, performance, and skills data (p.114-115).
- **Previous System History** can be entered manually or loaded via EIB using the `Put Previous
  System Job History` / `Put Previous System Compensation History` web service operations; Workday
  auto-generates a unique reference ID per historical event (p.115).
- **Rehire Former Workers**: former workers (terminated pre-Workday-implementation, loaded into
  storage) are rehired via `Contract Contingent Worker` or `Hire Employee`, which creates a pre-hire
  record and populates `Original Hire Date` from the former record (p.118).
- [[wiki/concepts/Skills-vs-competencies|Skills vs Competencies]] is a recurring distinction across
  this guide: skills are specific, user-driven, learned abilities (e.g. "Python", "Cloud Security")
  best organized under [[wiki/concepts/Skills-Cloud|Skills Cloud]]; competencies are org-defined
  proficiencies ("how well" a role is performed, e.g. "Leadership") requiring administrative
  maintenance of a competency catalog with proficiency rating scales. Competency precedence when a
  worker has multiple sources of the same competency: Position > Job Profile > Management Level >
  Job Family (p.123-136, 1884-1888).
- **Talent Statements** are short profile blurbs (self- or written-by-others) with configurable
  types (e.g. Personal (Self), Career Coaching (Others)); require segmented security by statement
  type in addition to domain security (p.142-144).

### Country-specific information & regulatory reporting

- **China**: the Hukou (household registration document) determines local/urban-rural classification
  and can affect payroll tax rate, leave, and benefit eligibility; only tracked for Chinese citizens
  located in China (not Hong Kong/Macau, which use ID cards instead) (p.153-154).
- **US regulatory reporting**: Workday delivers Veteran Hire Benchmark (8% OFCCP target, copyable to
  change %) and Disability Placement Benchmark (7%) reports; VETS-4212 and VETS-4212 Monthly
  Headcount reports (exclude contingent workers); 4 IPEDS reports for US higher-ed diversity; 4
  Affirmative Action Analysis reports (Hires/Promotions/Terminations/Transfers by Race and Gender)
  (p.162-165).
- **Visual Survey for EEO Reporting** records race/ethnicity via visual assessment when an employee
  doesn't self-identify, secured separately (`Person Data: Ethnicity Visual Survey` domain) from
  self-identified values, and feeds EEO-1/-3/-4/-5 report families (p.165, "Concept: Visual Survey for EEO Reporting").

### Recruiting

- A **parallel stage** is a recruiting stage a candidate can occupy simultaneously with a primary
  stage (e.g. Interview + Background Check); only one Offer/Employment Agreement stage can be active
  at a time; parallel stages support auto-routing for declines but not advances (p.210).
- **Evergreen Requisitions** stay continuously open for high-turnover/high-volume/hard-to-fill roles
  and can support multiple job profiles; a **Candidate Eligibility Snapshot** captures which
  candidates were eligible for consideration at the moment of a hiring decision (p.236-246).
- **Confidential Job Requisitions**: secured via the `Confidential Job Requisitions` domain; don't
  display on standard Find Jobs reports; distributed to candidates via the Create Job Application
  task, a secret unauthenticated URL, or confidential-enabled agencies; cannot be created by copying
  an existing requisition or using an existing/new position (p.234).
- **Resume Parsing** auto-populates job application fields from an attached resume, except hidden
  fields, Languages, and Skills; can be disabled for external candidates via job application
  templates without disabling it for recruiters.
- **Duplicate Candidate Merging**: manual merges via the Find Duplicates for Candidate report follow
  a detailed source/target eligibility matrix (Prospect, Candidate w/ or w/o Home Account, Pre-Hire,
  Former/Active Worker, Terminated/Active Contingent); cannot merge into a worker with an in-progress
  event, or if either candidate's job application event is already complete. **Automatic Candidate
  Merging** (opt-in on Edit Tenant Setup - Recruiting) auto-merges when First+Last Name match exactly
  plus one of Phone/Email/LinkedIn/X/Facebook/Google+ URL also matches (p.305-317).
- **Candidate Skills Match** is a machine-learning similarity score (Strong/Good/Fair/Low/Pending/
  Unable to Score) comparing [[wiki/concepts/Skills-Cloud|Skills Cloud]] skills on the job application
  and resume to required/relevant skills on the job requisition; recalculated hourly in the
  background, or immediately on resume upload / application edit / move / reactivation; does not
  weigh skill recency or duration of use (p.287-291).
- **Certificate of Eligibles** (aka eligibility list) is used by government hiring processes; it's
  tied to the job requisition (not the candidate), expires or must be returned before a new one is
  created, and candidates moved to a different requisition drop off the original certificate (p.294).
- **Confirmed Opt-In (COI)** governs recruiting-marketing email consent for Invite to Apply, Job
  Alerts, Prospect Introduce Yourself, and context-free Send Message; up to 20 recent queued messages
  resend automatically once a recipient opts in (p.324-330ish, "Concept: Confirmed Opt-In for Email Communications").
- **Recruiting Event Management** registration-confirmation messages are exempt from COI and always
  sent regardless of recipient opt-in status.
- **Purging Recruiting Data**: `Purge Privacy Data` (bulk, by custom-report-defined population) vs.
  `Purge Single Entity Data` (per-record, e.g. one candidate or job application); irreversible; test
  in Sandbox first (a recurring theme throughout this guide for any purge/data-deletion feature).
- External career sites support **Quick Apply** (auto-populates from resume/CV/prior applications),
  automated virus scanning of uploads (not guaranteed to catch everything), per-site custom
  **branding**, and **Social Sign In** via Google/Apple (the background `Register SSO Client` job can
  take up to 24 hours to activate after enabling a provider; incompatible with Embed Mode) (p.373).
- **Automatically Unpost Jobs**: a Job Application business-process step, gated by an "Event is valid
  for auto unposting?" condition rule, that removes all job postings once zero open positions remain
  on the requisition; rescinding the Job Application process reposts the jobs (p.427).
- **Google Jobs** compliance structures job-posting data (Date Posted, Employment Type, Hiring
  Organization, Identifier, Job Description, Job Location, Job Title) for Google for Jobs search
  indexing (p.428-429).
- **Constrained Prospect Security by Country** restricts recruiter visibility of prospects/candidates
  by country/region for multi-country organizations; only 1 default region allowed; changes take
  1-2 hours to propagate.
- The **Recruiter Hub** consolidates a recruiter's requisitions/candidates/tasks/reports into
  configurable cards (e.g. Inbox Items by stage); lives in the Global Navigation Sidebar and doesn't
  persist across the rest of Workday.
- **Onboarding Plans** structure the pre-hire-to-worker journey around 4 pillars — connections,
  compliance, clarification, culture — split into **Preboarding** (Offer-to-Day-1, external via
  Candidate Home login or internal via Workday login) and **Onboarding** (post-Day-1, in-tenant); key
  building blocks are the Onboarding Plan, the Onboarding Planner (admin config workspace), Onboarding
  Stages (time-relative content windows), and Onboarding Plan Assignments (individual task lists,
  which can include Day 1 Cards, Videos, Announcements, and Highlights) (p.506-524).

### Staffing

- Workday supports exactly 2 [[wiki/concepts/Staffing-model|staffing models]]: **Position
  Management** (max control — requires an approved open position before hire/promote/transfer/
  demote; each position has its own hiring restrictions) and **Job Management** (min control — one
  set of hiring restrictions applies to *all* jobs in a supervisory organization; unlimited openings,
  no per-job position needed) (p.596-598, glossary).
- [[wiki/concepts/Hiring-restrictions|Hiring restrictions]] limit staffing by job family/profile,
  location, worker type (employee/contingent), and time type (full/part-time); enforced at the
  **point of hire**, not at requisition creation; can be bypassed via the "Allow Override of
  Restrictions on Staffing Events" checkbox (p.598-608).
- **Working Time** fields (Location/Scheduled/Default Weekly Hours, FTE %, Paid FTE %, Working FTE %,
  Work Shift) are populated by configurable working-time rules or fall back to location defaults;
  Paid FTE / Working FTE are opt-in via Maintain Localization Settings (p.563-567).
- The **Job Architecture Hub** gives centralized job-architecture management with ML-driven insights
  and skills-based supply/demand analytics (p.569-579).
- **Job Overlap** (position management only) lets a "principal worker" and an "overlap worker" occupy
  the same position simultaneously (e.g. to train a replacement or backfill during leave); only 2
  workers max, 1 overlap at a time; overlap workers share *all* security/manager roles with the
  principal during the overlap; org assignments are **not** auto-synced between the overlapped and
  overlapping position (p.924-929).
- [[wiki/concepts/Out-of-order-correction|Out of order correction]] lets an admin correct a
  completed staffing event without rescinding later events, as long as the correction doesn't change
  the worker's position and the new effective date stays between the adjacent events; **out of order
  insertion** similarly inserts a new event without rescinding later ones, for a defined list of
  business processes (Assign Matrix Organization, Assign Pay Group, Change Job, Change Organization
  Assignments for Worker, Change Work Space, Edit Position, Edit Position Restrictions, Employee
  Contract, Freeze Position, Remove from Matrix Organization, Request Compensation Change, Service
  Dates Change, Title Change, Update Academic Appointment) (p.962-964).
- **Organization Assignment Worktags**: a worker's organization assignments auto-populate as worktags
  on expense reports, financial transactions, one-time payments, payroll costing/input, spend
  authorization, and time entry; invalid combinations can block transaction save; the Organization
  Assignment Exception Audit report surfaces these (p.941-944).
- **Changing Business Titles**: business title auto-derives from job title (or Job Profile Name if no
  Job Title Default); 4 change methods exist (admin task, web service/EIB, correction of a staffing
  event, or self-service Change My Business Title); can be changed out of order without rescinding
  later events (p.945).
- The **HR Partner Hub** surfaces upcoming/in-progress/past workforce-movement events (Change Job,
  Move Workers, Joining, Leaving) with 3-month-forward metrics, and links to 4 dashboards (Headcount
  Movement, Distribution Trends and Analysis, Performance and Potential, Structure Dynamics); its
  filter resets every session (p.976-978).
- Only 1 configured [[wiki/concepts/Staffing-model]] set of **hiring restrictions** exists per job
  management organization; the `Edit Tenant Setup - HCM` task's "Defaulting Behavior for Position
  Management Job Requisitions" setting chooses between "Default from Position Restriction" and
  "Default from Most Recent Filled Position" for job-profile defaulting on new requisitions.
- **Employment Agreements**, **Collective Agreements/Unions**, **Employee Contracts** (fixed-term or
  open-ended, with Employee Contract Reviews and configurable renewal/duration rules), **Probation
  Periods** (with auto-calculated rules and reviews), and **Notice Periods** are all first-class,
  country-configurable staffing constructs that populate onto worker profiles and gate Hire/Change
  Job/Termination flows (p.644-700).
- **Form I-9** (US-specific) is one of the guide's deepest procedural sections: covers electronic
  Form I-9 workflow (Section 1 employee self-attestation with up to 5 preparers/translators, Section
  2 employer document review, optional E-Verify integration with photo-matching and case-status
  sync), Section 3 (legal name updates, rehires within a 3-year Form-I-9-Rehire condition-rule
  window, reverification of expiring documents), a revision-year compatibility matrix (2009 through
  2023 forms plus "Record of External Form I-9"), Form I-9 for Remote Hire (external authorized
  representative completes Section 2), and USCIS-retention-aware purging (p.773-804).
- **Change Job** exists in a legacy and an "enhanced" (new) experience, described almost identically
  in this guide: **Move Manager's Team** (moving a manager can cascade-move their reporting teams,
  all-or-nothing, spawning one Assign Superior subprocess per team); **Position Swaps** (move 2+
  workers into each other's positions in one transaction); **Promoting Workers to Managers** (a
  Create Subordinate step auto-creates a new supervisory org + assigns the Manager role; rescinding
  Change Job does *not* rescind the Create Subordinate/Assign Roles/Hiring Restrictions subprocesses);
  **Employee Contracts in Change Job Events** (2 consecutive Maintain Employee Contract steps can end
  an old contract and start a new one in a single event) (p.806-892).
- **Multiple Jobs / Multiposition workers**: each additional position can carry distinct
  compensation, absence plans, time calculations, and time entry codes/validations; switching a
  worker's **primary job** has its own worker/job/business-process/payroll condition checklist (e.g.
  incompatible pay groups block the switch) (p.892-911).
- **International and Domestic Assignments** place a worker into a different job/position (home vs
  host) with flexible management of the assignment period, and can be started directly from an
  internal candidate's job application (p.911-923).
- **Absence and Time Tracking Impacts of Out-of-Order Insertions**: Workday does *not* automatically
  reprocess absence/time tracking calculations after an out-of-order job-change insertion — manual
  review of impacted worker history is recommended (p.964).

### Compensation

- **Compensation eligibility rules** are dynamic employee lists built from attributes (location,
  management level, position, job profile) plus condition rules, avoiding static-list maintenance for
  Offer/Hire/review population targeting (p.1000-1004).
- **Compensation Survey Management and Benchmark** matches internal job profiles to external survey
  vendor market data to support budgeting and identifying below-market pay (p.1025-1046).
- **Minimum Wage in Compensation**: the "Enforce Minimum Wage" checkbox triggers a hard error if an
  assignment amount is below the hourly plan's configured minimum; minimum-wage types include No,
  Custom, Payroll Authority, and Calculated, each with distinct currency-conversion and update-task
  implications; Workday recommends scheduling daily mass minimum-wage-audit operations (p.1095-1103).
- **Company Performance Options** let bonus funding be tied to a compensation scorecard at 3 possible
  points: the initial funding pool, a mid-review recalculation, or post-approval funding (via the
  Manage Bonus Process Funding business-process step) — or used purely for tracking, or skipped
  (p.1127).
- **Future Payment Plans and True Ups**: a Future Payment Plan (Compensation Administrator, spans
  multiple bonus/one-time payment plans, true-up at period end) differs from a Bonus Plan with
  Tranches (Manager, fixed-frequency installments, no true-up); Single Plan True Up reconciles one
  plan's tranche percentages, Multiple Plan True Up reconciles a guaranteed minimum against several
  bonus/one-time payments (p.1128-1131).
- **Calculated Plans for Compensation** are built from Create Arithmetic/Conditional Calculation
  tasks (Compensation category only) and come in Dynamic vs Event-Driven variants crossed with
  Managed-by-Basis-Total (MBT) vs non-MBT — each combination has different recalculation timing;
  zero-value calculated plans are **not** auto-removed, unlike other compensation plans (p.1139-1144).
- A **Compensation Basis** is a named grouping of compensation components (e.g. "On Target Earnings
  US" = salary + commission + bonus; "Cost to Company" = salary + allowance + bonus) used as the
  basis value for percentage-based allowance/bonus/period-salary/stock plans (p.1154-1161).
- **Compensation Reviews** support "Approval Limited To: Entire Hierarchy," letting senior planners
  "Complete on Behalf of" or "Send Back" to subordinate planners; pool contributions are stored per
  employee, pools calculated once at process initiation, remainders stored at the organization level;
  **Coordination of Events During Compensation Reviews** uses Participation Rule Sets to reconcile
  parallel staffing/compensation events that occur while a review is in progress (p.1199-1240).
- **Zero Increase Fields** (Merit/Bonus/Stock Zero Increase, default No) let a planner explicitly
  record a documented $0 award instead of Workday auto-cancelling the event (p.1202).
- **Out of Order Compensation Changes** is an opt-in tenant configuration (relevant to US federal OPM
  Simultaneous Pay Actions rule / PAR certification) that allows a Request Compensation Change event
  to run concurrently with an in-progress Change Job or another Request Compensation Change event for
  the same worker; risk: when the same plan is changed twice, the **last-completed** event's values
  win (p.1070-1073).
- **Severance Plans**, **Compensation Statements** (including the **Total Rewards Statement**), and
  **Locality Pay Areas** (grouping locations like SF+LA into "California" with a base-pay uplift
  percentage) round out the compensation toolkit (p.1144-1257).

### Benefits

- **Benefits for Mergers and Acquisitions**: add benefit groups/providers/plans/events to an existing
  tenant configuration and import new workers while preserving existing data, rather than building a
  fresh tenant (p.1260-1264).
- **Checking Benefit Group Eligibility** can use a daily-persisted (cached) eligibility check (`Use
  Persisted Benefit Groups` on Edit Tenant Setup - HCM) to improve task/report/integration
  performance, reconciled via the `View Workers with Different Eligible and Persisted Benefit Groups`
  report (p.1283).
- Workday has **no dedicated plan type for Critical Illness** coverage — admins choose Insurance,
  Additional Benefits, or Health Care plan type depending on plan design, rate structure, and provider
  integration needs (p.1322-1326).
- **Employee Stock Purchase Plans (ESPP)** are configured using either the Retirement Savings Plan or
  Additional Benefits Plan type, with optional payroll-matching contributions (p.1343).
- **Enrollment Period for Benefit Events**: `Days to Enroll` + event/report date = `Submit Elections
  By`; an optional hard cutoff (`Employee Cannot Report After Days to Enroll`) blocks late reporting
  (p.1391).
- **Coordination of Benefits Enrollment Events** processes potentially-conflicting benefit events in
  event-date order and preserves elections where possible; same-day events (excluding open
  enrollment) auto-consolidate into a single **hybrid benefit event** that takes the most-generous
  option across all constituent events, per detailed priority tables covering coverage begin/end
  dates, waiting periods, grace periods, and default coverage (p.1391-1403).
- **Plan Changes and Waiting Periods**: when a mid-waiting-period plan change occurs, the new plan's
  waiting period applies but the employee is credited for time already served, carrying forward the
  original start date (p.1395).
- **Cross Plan Dependencies** enforce enrollment prerequisites (e.g. electing a High Deductible
  Health Plan as a prerequisite for a Health Savings Account) and mutually-exclusive elections (e.g.
  Spending Account **or** HSA, not both) via configurable Primary/Secondary Benefit Plan rules
  (p.1411-1420).
- **Benefit Credits and Surcharges** are cumulative (`Total cost of benefits + surcharges - total
  credits = employee cost`); excess credits become taxable income; credits map to Payroll as
  Earnings, costs/surcharges map as Deductions (p.1420-1431).
- **Benefits Enrollment Events on Mobile** (Benefits & Pay Hub) sync between mobile/desktop sessions
  but do **not** support HSA excess credits (paid as cash instead), multi-provider retirement
  allocation, or covered-dependent National ID updates (p.1458-1461).
- **Correct Benefits** related action doesn't automatically notify benefit providers/payroll vendors
  of downstream changes made after data was already sent — manual reporting is required, and some
  providers can't process a correction without an explicit end date (p.1460-1468).
- **Irrevocable Beneficiaries for Quebec**: naming a spouse as primary beneficiary auto-designates
  them as irrevocable; only 1 irrevocable beneficiary allowed per worker; they cannot also be a
  contingent beneficiary (p.1460).
- **Passive Events** (benefit eligibility changes triggered by time passage, e.g. a dependent aging
  out at 26 or an employee turning 65) typically use rules that **invert** the plan's eligibility rule
  to identify who loses/gains eligibility; on first-ever run, generate events only (not preview
  alerts) to avoid mass false notifications (p.1471-1481).
- **Evidence of Insurability (EOI)** review auto-triggers when elected coverage exceeds the Guaranteed
  Issue Amount/Multiplier; Benefits Administrators can finalize open enrollment while EOI is pending,
  since Workday tracks EOI status independently of the enrollment process (p.1482-1486).
- **ACA eligibility** for benefits uses passive events plus the ACA Measurement Period Eligibility
  Rule (Average Month/Week hours vs a configured standard) to populate a "Qualified As Full-time
  Based On ACA Measurement Period" field driving benefit-event creation (p.1491-1527).
- **Workday Wellness** connects the tenant to external wellness partners via an access-code approval
  flow; the **Wellness Insights Hub** aggregates medical/dental/vision enrollment plus Peakon Health
  and Wellbeing metrics (requires a Peakon Employee Voice subscription) (p.1536-1549).

### Talent

- **Development Items** capture personal ambitions outside formal goals; **AI-Generated Development
  Items** draft a standardized "Additional Details" (objective + related skills + steps + suggested
  result) from 1-3 selected Skills to Develop plus the worker's business title/skills, available in
  the Career Hub and Manager Insights Hub, with Make More Challenging / Make Easier / Generate
  Another / Revert to Original options (p.1573-1581).
- The **Opportunity Graph** family (self-view, "for Others," and "What's My Next Move," capped at 12
  transitions per job profile) shows historical internal job transitions to support career planning;
  not available to contingent workers (p.1586-1589).
- The **Career Hub** combines Opportunity Marketplace + Flex Teams + Skills + Learning into one
  platform (15 supported languages) with Suggestions For You / Plan / Explore pages; its **Career
  Path Builder** suggests up to 15 career moves per step from 3 sources (Paths Taken by Others in My
  Role, Skill Interests, Skills), and an employee can share only 1 career path with their manager at
  a time (p.1589-1616).
- **Talent Marketplace** = Opportunity Marketplace + [[wiki/concepts/Flex-Teams|Flex Teams]]; Flex
  Teams are Simple (one requirement set) or Advanced (up to 10 distinct roles); ML skills-matching
  uses Skills Cloud, while availability/location act only as filters, not match-scoring factors
  (p.1616-1650).
- **Talent Reviews** are a 2-part process: employees describe education/interests/job history/
  languages/mobility; managers assess Achievable Level, Loss Impact, Potential, and Retention Risk;
  output is a printable 1-page **Talent Card** (personal/job data, skills/experience, talent summary,
  competencies/interests), with competency scores normalized to a 5-point scale (p.1655-1672).
- **Employee Reviews** span 4 categories (Individual Development Plan, Performance Review, Performance
  Improvement Plan, Disciplinary Action) built from up to 14 configurable sections; reviews are only
  ever generated for a worker's **primary** job. The **Guided Experience** editor autosaves every 30
  seconds. **Additional Manager Evaluations** let up to 3 managers (primary + 2 additional,
  potentially including contingent workers, matrix-org managers, or Flex Team hosts) comment
  concurrently (p.1672-1811).
- **Goal Net Attainment Calculation** offers 3 methods — Target Only (Actual/Target), Single Slope
  (Min/Max/Actual), Dual Slope (Min/Target/Max/Actual) — each a distinct piecewise attainment-%
  formula (p.2798-2999, "Concept: Goal Net Attainment Calculation").
- **Calibration** uses an [[wiki/concepts/nBox-report|nBox report]] (2D grid, e.g. Potential x
  Performance) to adjust worker placements org-wide; the `Manage Calibration` report reconciles
  organization/worker/role changes on a schedule (3x/week, Mon/Wed/Fri, PST); only Performance
  Reviews (not other review categories) integrate with Calibration, pausing the review at a To Do
  step until the calibration event completes (p.1753-1830).
- **Feedback**: Anytime Feedback (unsolicited) vs Requested Feedback, which splits into Role-Requested
  (can be confidential, not private) and Self-Requested (can be private, not confidential). Confidential
  feedback is visible to holders of the `Worker Data: Confidential Feedback` domain (never the
  subject); Private feedback is visible to the recipient, provider, and `Worker Data: Private
  Feedback` domain holders (not necessarily the manager). Anonymous feedback replaces the giver's name
  with "Anonymous" in reports and can combine with either confidential or private. **Give Feedback to
  Multiple Recipients** spins up a separate event per recipient and cannot be confidential, private,
  or anonymous (p.1779-1835).
- **Succession**: Skills Match Analysis divides worker-profile skill count by position-required skill
  count into Fair/Good/Strong Match labels, surfaced in the Compare Candidates report (p.1830-1832).
- **Talent Highlights** are AI-generated Strengths/Opportunities (up to 5 items each) drafted from a
  worker's feedback and review-comment history; eligibility requires >=150 combined words of valid
  source data, employee (not contingent-worker) status, and a non-excluded location; regeneration is
  blocked above ~100,000 words of source data; entry point is the Manager Insights Hub, with a
  recommended 90-day refresh cadence (p.1835-1844).
- **Talent Matrix Reports**: 5 delivered nBox reports (Performance by Initiative Importance/
  Potential/Retention, Performance Over Time by Competency/Potential), 2x2 up to 5x5 grids, drillable
  to tag talent-pool membership (p.1844-1853).
- **Talent Pools** are static (manually curated) or dynamic (saved-search-based) groupings that cut
  across organizational boundaries; related actions on a pool run in parallel per member (except
  non-monetary awards, which run as one combined process); Restricted/Private Talent Pool domains plus
  intersection security groups control visibility, including hiding compensation from non-managing
  viewers (p.1853-1862).
- The **Retention Risk Insight Application** uses ML to flag flight-risk workers based on attributes
  of past leavers, via a Retention Analysis dashboard (Terminations by Tenure Category, Top
  Termination Reasons, Trending Terminations by Location/Organization) (p.1871-1874).

### Skills and Skills Cloud

- **Skills Cloud**, once enabled, **cannot be disabled**; it is a machine-learning-maintained,
  continuously-updated skills taxonomy that increases the number of skills a user can add, returns
  related skills on search, and prepares the tenant for further ML solutions (p.1884-1920).
- **Automated Skill Management** runs 3 always-on background jobs once Skills Cloud is enabled
  (cannot opt out): Duplicate Skill Management (merges exact-match tenanted skills into the canonical
  Skills Cloud skill, preserving highest skill level and comments), Synonym Skill Management, and
  Deprecated Skill Management; processes ~1,000 skills/hour; recommend waiting 1 week after enabling
  before reviewing remaining tenanted skills (p.1918-1920).
- **Skills Verification**: an hourly background job suggests Skills Cloud skills from a worker's
  completed learning, projects, job history, and public feedback (up to 10 suggestions shown);
  verification "sources" include certifications, flex teams, learning, projects, job/position
  history, feedback, endorsements, and ratings — but skills are **not** auto-suggested from
  Certifications (must be self-selected) (p.1915-1917).
- **Crowdsourced Skills and Experience Management**: when candidates/workers can't find a skill in
  the admin-maintained library, they can create a crowdsourced version, at the cost of potential
  redundant variants (p.1887, 1740).

### Learning

- The **Learning Admin Hub** (UI Platform) replaces legacy learning dashboards with 5 functional
  areas: Overview, Content Management, Learner Management, Reporting and Insight, and Set Up and
  Access, each gated by distinct security domains (p.1938-1939).
- **Security in Learning** layers 3 mechanisms: an IP-based Access Learning Media authentication
  condition rule, Security Category segments (per program/course), and Topic segments (per learning
  topic); the `Learning Access` domain gates all self-service learning tasks (p.1960-2002).
- **Expiry Periods for Learning Content** support Date, Duration, or Recurrence Frequency expiry
  types; a daily background job recalculates expiration dates; the **Retrain Window** opens at the
  earliest of a configured retrain-window-start, reminder date, or expiry date; **Advanced Learning
  Expiration Rules** let different learner groups have different retraining cadences for the same
  content (e.g. office staff every 2 years vs engineers annually) (p.2065-2083).
- **Completion Status** logic differs materially by content type: digital courses complete once all
  mandatory lessons finish; blended courses depend on whether Track Attendance/Track Grades are set on
  the course offering; stand-alone/external lessons have no "Not Started" state; programs roll up
  based on Recognize Course Expiration Dates / Recognize Previous Completions / Requires Successful
  Completion checkboxes (p.2363-2470).
- **Cloud Connect for Learning (CCL)** is the strategic integration platform for third-party content
  providers (single `Configure Cloud Connect for Learning` task, provider-independent updates),
  superseding the legacy 4-task integration method (Configure External Content / External Content
  Provider / External Content Tracking Credentials / Create Client Credential Mapping) (p.2610-2662).
- **Re-Enrollment for CCL Content** varies by provider: Edflex, Harvard ManageMentor, LinkedIn
  Learning, Pluralsight, Udacity, and Udemy do **not** support repeat tracking, so learners only get
  a "View Content Again" option rather than a true re-enrollment (p.2677-2694).
- **Packaged Content** (SCORM/AICC-compliant, or vendor-licensed like Skillsoft) has a 4GB file-size
  cap, is best packaged as HTML5 (Flash unsupported on iOS/Android), and tracks Not Started/In
  Progress/Completed plus pass/fail scores (p.2734-2782).
- **Extended Enterprise Learning** provisions learning accounts for people outside the company
  (vendors, contractors, partners) without altering internal security, organized into **Extended
  Enterprise Affiliations** (supervisory-org-like groupings with hierarchies and inheritable
  locations, managed by constrained Affiliation Managers) and supporting **Managed Self-Registration**
  via affiliation-specific URLs (p.2174-2211).
- **Learning Assignment** statuses are Open, Completed, Automatically Waived (campaign audience no
  longer matches, or admin removed the content), and Manually Waived (via the Waive Learning
  Assignment task) (p.2138-2160).

### Workday Scheduling

- 3 organization types structure scheduling: **High-Level Scheduling Organization (HLSO)** — defines
  cascading settings (start day, location/timezone, validations, schedule tags, labor demand period);
  **Scheduling Organization (SO)** — the actual worker grouping; **Subgroup Organization** — a smaller
  subset for granular actions/reporting, which can be a financial worktag (p.2224).
- The **Scheduling Optimization Engine** uses AI to balance fixed **hard constraints** (Availability,
  Max/Min Shift Length, Min Rest Periods, Meal Rules, 1-shift-per-day, No overlapping shifts, Schedule
  tag qualification) against weighted **soft constraints/objectives** (Consistency, Demand Coverage,
  Labor Cost, Max/Min Weekly Hours, Max Working Days, Preferred Days/Times/Schedule Tags/Weekly
  Hours); Workday's intrinsic soft-constraint priority order is Consistency > Max Weekly Hours > Min
  Weekly Hours > Max Working Days > Demand Coverage > Labor Cost > Preferred Weekly Hours > Preferred
  Schedule Tags > Preferred Days/Times (p.2238-2252).
- Mass Generate/Publish/Clear Schedules run as background jobs (up to 12 hours runtime, up to 8 weeks
  at a time) across an HLSO and its subordinates (p.2211-2217).
- **Open Shift Board** (post a shift for any qualified worker to claim, with optional approval) is
  distinct from **Swap Shifts** (a direct 1:1 swap initiated between two specific coworkers, entering
  a "Swap Pending" status) (p.2276-2280).
- **Labor Demand Forecasting** uses a machine-learning pipeline (Data Intake & Analysis ->
  Preprocessing & Cleaning -> Model Training [Trend-based or Gradient-Boosted Tree] -> Prediction
  Generation -> Prediction Distribution -> Output & Application) over historical business-driver data
  (sales, foot traffic, transaction volume); customer data never leaves the Workday environment.
  **Scheduling Events** / **Scheduling Event Calendars** / **Reoccurring Event Tags** let admins flag
  atypical dates (holidays, promotions) so the ML model isolates their influence from the normal
  trend (p.2280-2313).

### Absence

- **Termination Adjustments** auto-zero a worker's remaining time off plan balance at termination
  (configured per time off plan + Termination business-process step); Workday won't process balance
  adjustments greater than 1000 units; the adjustment is hidden from the employee until the day after
  termination; a rescinded termination restores the balance (p.2549-2564).
- **Forfeiture Adjustments** pay out unused, expiring accruals via a scheduled process (runs on the
  last day of the time off period, covering the current + prior 3 periods by default) plus a
  15-minute background recalculation job for retroactive changes up to 12 months back (p.2559-2564).
- **Absence Tables and Absence Tiers** group related time off plans so a single time-off request
  auto-draws from the correct underlying plan/tier (e.g. different pay rates, or "exhaust one plan
  before another"); **Conditional Cascading** allocates a Quantity per Occurrence per tier (e.g. to
  implement sick-pay waiting periods), overriding the plan's usual balance/limit checks (p.2564-2596).
- **Guidelines for Storing Time Off Balances**: calculating a balance from full history is slow;
  Workday recommends scheduling balance storage at least 91 days back and no more often than the time
  off plan's period-schedule frequency; if no balance has been stored within a trailing 13 months,
  Workday auto-stores one; recommended load order for conversions/M&A is Load time off -> Store
  balances -> Terminate worker (p.2596-2646).
- **Leave of Absence**: **Cascading Leave** chains leave types (e.g. paid -> unpaid maternity) via a
  Next Leave Type setting and an Automated Leave Processing service step, auto-generating a
  return-from-leave request plus the next leave request; **Coordinated Leaves and Time Off** let
  multiple leave types/time offs share one entitlement balance, provided they use the same unit of
  time; **Calculating Leave Taken** offers 5 "Days to Include" configurations (All Days, Weekdays,
  Workdays Non-Holiday, Workdays Work-Hours-Exceed-Holiday-Hours, Configure Days to Include), each
  with a distinct hours-counted formula (p.2652-2725).
- **Absence Occurrences** group absences that span nonworking days into 1 consecutive occurrence
  (Standard = single absence type, Custom = multiple types); used to enforce mandatory block-leave
  requirements such as Switzerland's legally-required 10 consecutive vacation days per year
  (p.2725-2740).

### Time Tracking

- The **Enter Time** business process is just 3 steps (enter -> submit -> approve) with no native
  cancel/rescind/correct — edits require re-submission until the period locks; approval routing can
  target a worker's manager, timekeeper, project manager, cost-center manager, or location manager
  depending on worktags (p.2744-2762, "Concept: Time Tracking Flow", "Concept: Enter Time Business Process").
- Only **calculated** time blocks (not reported time blocks) flow into Payroll; **Time Calculation
  Tags** applied during time calculations convert reported time into calculated time, mapping to
  payroll earnings and feeding time-off/accrual calculations (glossary; p.2846-2923).
- **Time Shifts** group consecutive time blocks; a Workday-defined shift continues across a meal/break
  under 24 hours, or an "out" of exactly 0 duration, and ends otherwise; **Position-Based Shifts**
  create a separate shift per position and should not be mixed with worker-based time calculations
  (p.2880-2891, "Concept: Time Shifts", "Concept: Position-Based Shifts").
- **Geofences for Mobile Time Entry** restrict check-in/out to a circular lat/long/radius area, but
  apply only to the Standard Mobile Check-In method; location data is compared on-device and
  immediately discarded, never transmitted to or stored on Workday servers (p.2977-2980, "Concept: Geofences for Mobile Time Entry").
- **Project Time Entry**: once a time block's associated billable transaction reaches Billed or
  Billing in Progress status, the time block can no longer be edited (must delete and re-add,
  creating a reversing transaction); **Normalized Project Labor Costing** computes a Normalization
  Factor (scheduled hours / total reported hours including time off) to fully burden project labor
  costs (p.2846-2880ish, "Concept: Project Time Entry").
- **Time Requests** let workers get pre-approval for future time (e.g. overtime for a seminar); they
  match to time blocks via **time calculation tags** (not worktags); in/out requests can't overlap
  each other, hours-only requests can't overlap each other, but the two types may overlap one another;
  a tie goes to the earliest-submitted request (p.2828-2839, "Concept: Time Requests").
- **Time Kiosk** is a shared tablet check-in/out app that works offline up to 30 days (locally
  encrypted data), supports 12 languages, numeric/alphanumeric employee IDs only (no biometrics or
  RFID) (p.2839-2846, "Concept: Time Kiosk").
- **Time Anomalies** (ML-driven) flag check-ins/check-outs outside a worker's usual pattern, unusual
  days worked, and worker/location/job-profile groups with frequent anomalies, surfaced via the
  Review Time / Edit and Approve Time reports (p.3023-3034).
- The **Time Tracking Hub** is a separate, lighter-weight SKU/functional area for customers using a
  third-party time-collection system who only need to import time blocks and report on them — no
  native time entry or calculations (p.2759).

### Safety Incident Tracking

- A safety incident report has two independently-secured contexts: the incident itself (secured by
  business site location) and each involved party (secured by supervisory organization); an incident
  with **no** involved party is visible only via location-hierarchy roles, since there's no
  supervisory-organization context to secure it by (p.3035-3037).

### HCM Hubs & Innovation Services

- The **Manager Insights Hub** surfaces ML-driven "Suggested Opportunities" for direct reports;
  supports 34+ languages; requires a Core HCM subscription, with Talent Optimization and Peakon
  Employee Voice unlocking further functionality (p.3059-3094).
- **Workday Assistant** is a conversational, search-integrated tool (9 languages) that can handle Time
  Off requests/balances/corrections/holiday-schedule lookups and quick navigation to Time Tracking
  entry, but explicitly does **not** support: business-process comments, consecutive-day time-off
  requests spanning multiple time-off types, Start/End-Time-configured time offs, mobile time entry,
  past/future-dated time entry, high-volume time entry, or time approval (p.3102-3122).
- **Workday Everywhere** brings self-service into Slack/Microsoft Teams via two delivery modes: the
  native "Workday Assistant" experience (6 languages) and the newer **Sana Self-Service Agent (SSA)**
  experience, which additionally reaches Microsoft 365 Copilot (5 languages); the default display
  language is set by the collaboration tool's own locale, not the worker's Workday-profile language
  preference (p.3122-3150).
- **Workday Help** bundles **Case Management** (HR ticketing via a Help Case Workspace, with routing
  rules by case category and eligibility rules by worker type) and **Knowledge Management** (custom
  internal articles, surfaced through Workday Search/Assistant, with AI-assisted summarization into
  Overview/Key-Takeaways/Call-to-Action format, AI translation into 26 languages, article-level
  30-day usage metrics, and configurable expiration/auto-archive) (p.3150-3194).

## Open questions

- This ingest covered the full table of contents and glossary in entirety, but the bulk of the
  document's procedural "Steps:" task-instruction content (as opposed to "Concept:"/"Setup
  Considerations:"/"What It Is" narrative content) was not read verbatim given the source's size
  (3,212 pages). Exact click-paths for specific setup tasks should be verified against the raw PDF
  before use in a live implementation.
- The relationship between this guide's Compensation/Benefits chapters and the actual
  [[wiki/sources/Admin-guide-payroll|Payroll]] admin guide's earnings/deductions configuration is
  described only from the HCM side here (e.g. Compensation Elements "link Compensation to Payroll");
  cross-check against the Payroll guide once ingested for the other half of that integration.
  Similarly, cross-check [[wiki/sources/Admin-guide-authentication-and-security]] for the full
  security-group/domain framework only summarized here in HCM-specific terms.
  - As of this ingest, the Payroll and Authentication and Security admin guides are already present
    in `wiki/sources/`, so this cross-check can happen in a consolidation pass.
- Several "legacy vs new/enhanced" feature pairs (e.g. Change Job legacy vs enhanced experience,
  Legacy Cloud Connect for Learning vs the CCL platform) are described almost identically in the
  source with only forward-looking deprecation notes ("we plan to retire this topic"); it's unclear
  from this guide alone which is actually the tenant default as of the 2026 release referenced
  (dated May 28, 2026) — worth confirming against release notes.
- The guide references numerous Innovation-Services/MSA-vs-UMSA-gated features (e.g. Find Jobs
  Semantic Search, Candidate Conversational Messaging for SMS) whose availability depends on the
  customer's subscription service agreement type; this distinction (MSA vs UMSA) recurs constantly
  but is not itself fully explained in the chapters sampled — a dedicated concept page would help.
- Talent Highlights, AI-Generated Development Items, and Article Summarization/Translation all rely
  on Workday's underlying generative-AI/Vertex-AI infrastructure; the guide asserts customer data
  isn't used for model training but doesn't fully cross-reference the dedicated
  [[wiki/sources/Admin-guide-workday-ai|Workday AI]] admin guide's governance model — worth
  reconciling in a synthesis pass.
