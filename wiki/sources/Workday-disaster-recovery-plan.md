---
title: "Workday Disaster Recovery Plan"
type: source
updated: 2026-07-18
sources: ["[[raw/Workday Disaster Recovery Plan.pdf.coredownload.pdf.pdf]]"]
tags: [hcm, disaster-recovery, security]
---

## Summary

Workday's internal/customer-facing Disaster Recovery Plan (version 1.0, April 2025, with edits approved
Feb 12, 2026), marked "Workday Confidential." It covers the recovery steps taken when an unplanned
event makes Production Workday Services unavailable, including declaration process, customer
communications, data center strategy for both private (co-location) and public cloud (multi-AZ) hosting,
and DR testing cadence. Complements the [[wiki/sources/Usla]] (SLA), which defines the formal
Recovery Time/Point Objectives.

## Claims

- Scope: covers unplanned events affecting tenants in the Production environment for Workday
  Enterprise Products only; excludes Non-Production environments (Sandbox, Sandbox Preview,
  Implementation) and other products (Workday Adaptive Planning, Workday Strategic Sourcing,
  Workday VNDLY), which have their own DR plans (p.3).
- Disaster Recovery Declaration: the incident management team identifies incidents via monitoring or
  customer escalation and initiates Workday's Major Incident Management process; Product &
  Technology (P&T) and Customer Support evaluate incident scope, customer-facing impact,
  troubleshooting status, and time-to-recover at primary site/AZ vs. secondary site/alternate AZ (p.3-4).
  Hourly evaluations continue during an incident to decide whether to trigger DR.
- Customer Communications during DR: Community Alerts every 30 minutes to 1 hour, Proactive
  Notifications, and Customer Case Updates (p.4). Post-incident, a root cause analysis (RCA) is shared
  via the community alert within 10 business days, approved by the P&T Co-President & Chief Customer
  Officer before publication.
- Workday hosts tenants in either "private cloud" (co-location data center facilities) or "public cloud"
  (hyperscalers — AWS or GCP) (p.4). Workday is actively migrating tenants from private cloud to public
  cloud for improved performance/resiliency.
- Private Cloud DR strategy: Workday maintains secondary data centers (DR sites) with remote replica
  databases and a full copy of production software/config, capacity-matched to production. Failover
  involves shutting down services, promoting the secondary database to primary, modifying network
  infrastructure, and bringing up services/tenants at the secondary site; failover time varies by data
  center (p.5).
- Public Cloud (Multi AZ) DR strategy: each public cloud region has a minimum of 3 isolated, physically
  separate availability zones (AZs) within ~100 km (60 miles) of each other. Tenants/services are
  distributed across 3 AZs; on AZ failure, surviving AZs continue serving traffic. For extended regional
  failure, data is replicated to a secondary geographically separate region (where available from the
  hyperscaler), and Workday may rebuild the customer environment there (p.5).
- Disaster Recovery Testing: conducted twice a year for all private and public cloud data centers, shortly
  after each Workday release; results published to the community community no later than June (after
  R1) and January (after R2). Prior test results available on request via a Workday Support case (p.5-6).
- This DR Plan document is separate from, but cross-referenced with, the "Workday Service Level
  Availability (SLA) Policy" (see [[wiki/sources/Usla]]), which defines the formal RTO/RPO commitments
  Workday publishes.
- Document approvers included SVP IPE, VP Customer Support, VP IPE SRE, IPE Architect, and Sr.
  Director Cybersecurity Risk & Compliance, plus Chief Trust Office - North America; a February 2026
  edit removed a single/cross-region section and customer webinar reference and refined declaration
  language (p.7).

## Open questions

- This is Workday-internal/confidential process documentation, not a customer contract, but it
  references and is closely tied to contractual SLA commitments (RTO/RPO) — cross-reference against
  [[wiki/sources/Usla]] for the binding numeric commitments (12-hour RTO / 1-hour RPO generally, with
  product-specific exceptions).
- The approval table in the raw PDF was explicitly marked "This table will be removed before
  publishing" — the version reviewed here still contains internal approval names/dates that may not be
  intended for the public-facing version of this document.
- Some references (Disaster Recovery FAQ, Public Cloud Migration Strategy, Private vs. Public Cloud
  Architecture, Service Availability Reports) are linked but not included in this PDF; would need
  separate ingestion for full detail.
- Given the confidential/internal marking and links to legal SLA terms, flag for legal/compliance review
  if this document is to be shared externally or relied upon for contractual commitments.
