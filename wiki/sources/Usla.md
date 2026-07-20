---
title: "Universal Service Level Availability and Support Policy"
type: source
updated: 2026-07-18
sources: ["[[raw/usla.pdf]]"]
tags: [hcm, legal, sla]
---

## Summary

**This is a legal/contractual policy document — Workday's "Universal Service Level Availability and
Support Policy" (the SLA), last updated June 4, 2026 (© 2026 Workday, Inc.)**. It is the document
referenced by the "SLA" defined term in the [[wiki/sources/Umsa-us-can-v262]] (UMSA), and sets out
Workday's Production Service Level Availability commitments (uptime %, scheduled maintenance
windows, service response times, Recovery Time/Point Objectives) and its Production Support Policy
(severity levels, response commitments). It complements the operational detail in
[[wiki/sources/Workday-disaster-recovery-plan]].

## Claims

- Service Availability commitment: 99.9% monthly uptime for all Workday Service product lines except
  HiredScore, which commits to 99.5% (Section A.1, p.1).
- Monthly Service Availability is calculated as (Total − Unplanned Outage − Scheduled Maintenance) /
  (Total − Scheduled Maintenance) × 100%, which must be ≥ the Monthly Uptime Percentage (Section
  A.2, p.1). "Total" is total minutes in the month, except for HiredScore, which is measured only during
  HiredScore Hours (6am-8pm Mon-Fri CT, excluding holidays).
- "Unplanned Outage" = minutes the Service is unavailable outside the Scheduled Maintenance window;
  if actual maintenance exceeds its allotted window, the excess counts as Unplanned Outage (but
  finishing early does not offset outage time) (Section A.2, p.1).
- Scheduled Maintenance will not exceed, for all product lines: 3 hours weekly (4 hours for Paradox),
  plus 4 hours monthly, plus 4 hours quarterly; Workday may change the maintenance window with 30
  days' advance notice provided the window isn't extended (Section A.3, p.1).
- Service Response Commitment: for all product lines except listed exceptions, a minimum of 50% of
  online transactions complete in ≤1 second and at least 90% in ≤2.5 seconds. Not applicable to
  Contract Intelligence, Contract Lifecycle Management, HiredScore, Paradox, or Planning (Section A.4,
  p.2). Measurement excludes background jobs, Workday Web Services, Innovation Services, AI/
  Enhanced Features, Early Access features, and analytics requests.
- Production Disaster Recovery commitments (Section A.5, p.2) — Workday maintains its DR Plan (see
  [[wiki/sources/Workday-disaster-recovery-plan]]) and tests it every six months:
  - All Workday Service product lines (except listed): RTO 12 hours, RPO 1 hour.
  - Contract Intelligence and Contract Lifecycle Management: RTO 24 hours, RPO 6 hours.
  - HiredScore: RTO 12 hours, RPO Not Applicable.
  - Paradox: RTO 24 hours, RPO 24 hours.
- Production Support Policy (Section B): Workday works toward resolution based on severity/business
  impact but does not commit to specific resolution timeframes; only generally-available Production
  functionality is supported; cases are submitted by trained Customer Named Support Contacts via
  Community (p.2-3).
- Severity Levels and Actions (Section B.2, p.3):
  - Severity 1 (Service unavailable / prevents vital business processes, no workaround — e.g., payroll
    processing, tax payments, financials close, candidate applications, financial aid/admissions/
    registration): Customer must remain accessible; Workday escalates if unresolved within 1 hour and
    treats it with higher priority than ongoing work.
  - Severity 2 (prevents completion of a critical process with significant impact, no workaround):
    same customer action; Workday escalates at Customer's request if unresolved within 6 hours.
  - Severity 3 (prevents an important process, suboptimal workaround exists): Workday queues a fix,
    suggests workaround, provides status updates.
  - Severity 4 (delays a non-critical process, workaround exists): same as Severity 3.
  - Severity 5 (non-system issues/general requests, e.g., Named Support Contact changes): Workday
    responds and provides updates.
- Standard Support Response Commitment (time to first response/escalation from case logging)
  (Section B.3, p.3): Severity 1 = 1 hour, 7 days/week (Paradox: Mon-Fri); Severity 2 = 6 hours,
  Mon-Fri; Severity 3 and 4 = 24 hours, Mon-Fri; Severity 5 = 48 hours, Mon-Fri.
- SLA Scope exclusions (Section C, p.4): Workday is not responsible for issues from (1) Customer's acts/
  omissions including inconsistent use of the Service, (2) unforeseeable events outside Workday's
  reasonable control, (3) Customer's or third-party software/hardware/services, and (4) applications
  built under the Workday Developer Program.
- This document uses defined terms ("Customer," capitalized terms) that default to the meaning in the
  primary subscription agreement (the [[wiki/sources/Umsa-us-can-v262]]) unless redefined here.

## Open questions

- **This is a legal/contractual SLA document, not general technical documentation — legal or contracts
  review is advisable before using specific numeric commitments (uptime %, RTO/RPO, response times)
  for customer-facing commitments or dispute resolution.** The remedies for missed commitments
  (Service Credits) are defined in the UMSA (Clause 10.13) rather than in this document itself — see
  [[wiki/sources/Umsa-us-can-v262]].
- The RTO/RPO table here (12h/1h general) should be cross-checked against
  [[wiki/sources/Workday-disaster-recovery-plan]], which describes DR mechanics but doesn't restate
  these specific numeric objectives — no contradiction found, but the two documents were clearly meant
  to be read together.
- Unclear how "Planning" (excluded from Service Response Commitment) relates to Workday Adaptive
  Planning referenced in the DR Plan as having its own separate DR plan — may be the same product
  line or a related-but-distinct one; worth clarifying if a source on Adaptive Planning is ingested later.
- Document is dated "Last Updated June 4, 2026" — later than the DR Plan's April 2025/Feb 2026 approval
  dates, so this SLA is the more current of the two on shared topics (e.g., DR testing cadence, which
  both describe consistently as twice yearly / every six months).
