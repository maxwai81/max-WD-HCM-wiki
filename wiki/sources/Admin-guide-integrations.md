---
title: "Admin Guide: Integrations"
type: source
updated: 2026-07-18
sources: ["[[raw/Admin-Guide-Integrations (1).pdf]]"]
tags: [hcm, admin-guide, integrations]
---

## Summary

2488-page Workday admin guide (dated May 28, 2026) covering the full integrations surface of a
Workday tenant. Structure, per the source table of contents:

- **Setup Considerations / Launch and Manage Integrations** (p.19-39): integration technology
  decision framework, launching/cancelling/relaunching integrations, integration events, error
  handling, integration schedules vs the Weekly Service Update.
- **Enterprise Interface Builder (EIB)** (p.40-534): inbound/outbound EIB setup, spreadsheet
  templates, transformations, transport protocols, general troubleshooting, and a catalog of ~127
  individual named EIB templates organized by functional module (Absence, Benefits, Cash
  Management, Compensation, Custom Objects, Financial Management, Human Resources,
  Integrations, Learning, Payroll, Performance Management, Recruiting, Resource Management,
  Staffing, Student Finance, Talent, Tenant Data Translation, Time Tracking, Workday Connect).
- **Getting Started with Workday Connectors** (p.535-543): connector catalogs for Benefits,
  Financials, HCM, Student, Third-Party Payroll, and Workday Payroll.
- **Benefits Connectors** (p.544-636): Cloud Connect for Benefits (CCB), Data Initialization Service
  (DIS), Document Transformation Connector, COBRA, ended coverage reporting, Workday Benefits
  Connector V1/V2.
- **Financials Connectors** (p.637-1051): ~25 named connectors (Accounting Journal, EDI Supplier,
  Electronic Invoice, Bank Connectivity, Punchout, SAF-T, Tax ID Validation, etc.).
- **HCM Connectors** (p.1052-1318): Core Connector family, Account Provisioning, ACA, E-Verify,
  Directory Service, Okta, Kenexa, LinkedIn RSC, Salesforce.com, and more.
- **Student Connectors** (p.1319-1408): National Student Clearinghouse, Student Admissions/
  Financial Aid/Financials/Records/Recruiting connectors, The Common Application Inbound.
- **Global Payroll Connect** (p.1409-1852): third-party payroll organization/pay group/earnings
  setup, Data Changes on Demand (DCoD), Global Payroll Hub, Payroll Interfaces (PECI, WECI,
  Payroll Interface Connector, Global Payroll Reconciliation), external payroll documents/results.
- **Workday Payroll Connectors** (p.1853-1953): ADP Check Print, HMRC integrations, Irish/Canadian
  tax filings, Service Canada ROE, U.S. Tax Filing, Worksite Reporting, and more.
- **Integration Business Processes / Integration Services** (p.1954-1999): Integration Process Event
  BP, integration delivery/retrieval setup, integration systems/subscriptions/sequence generators,
  general integration management, Integration APIs (My Reports, Integration Launch, Listener
  Service, Message Queue).
- **Orchestration for Integrations** (p.2000-2001): Orchestrate for Integrations / Orchestration
  Builder, Integration Events vs Integration Process Events.
- **Workday Extend** (p.2002-2043): custom apps, custom tasks, app authentication, custom
  objects, orchestration processes, WCP development tenants.
- **Workday REST API** (p.2044-2362): REST fundamentals (date/time/time zone handling,
  pagination, file attachments, error messages, batch protocol, headers), REST security/OAuth/
  SAML/CORS, Prism Analytics REST APIs, a large REST API Resources reference, and REST API
  Guides by product area.
- **Workday Web Services and Integration IDs** (p.2363-2469): WWS concepts/versioning/best
  practices/headers, Custom Objects in WWS, Integration IDs (External ID, Reference ID, WID),
  SOAP API guidelines/troubleshooting per operation, WWS attributes/filters/patterns.
- **Glossary** (p.2470-2488): cross-product Workday glossary (not integrations-specific).

Given the extreme length and highly repetitive/reference-heavy nature of large stretches of this
source (per-EIB spreadsheet guidance, per-connector XML/CSV schemas, per-REST-endpoint field
tables), this ingest captured full prose detail for the setup-considerations and concept-level
sections plus a representative deep sample of each major integration family, and — for the
remaining schema/reference-heavy stretches — a comprehensive index of every "Concept:",
"Reference:", "Setup Considerations:", and "FAQ:" heading so the raw source can be located quickly
for exact field-level detail (see scratch notes for the full 437-entry heading index).

## Claims

### Integration technology decision framework

- Workday integrations exchange data between Workday and external endpoints for bulk import/
  export, ad hoc or scheduled; typical use cases are account provisioning, payroll/tax/benefits
  processing, and bulk import tasks.
- Workday offers 7 integration technology categories, from simplest to most flexible: Inbound
  [[wiki/concepts/Enterprise-Interface-Builder|EIB]] (one-time bulk loads), Outbound EIB, Template-
  Based Integrations (vendor-specific, e.g. Salesforce.com), Template-Based Connectors
  (Workday-defined XML for a data type, e.g. Worker/Organization), Orchestrate for Integrations
  (web-based low-code, via Orchestration Builder on the Workday Developer Site), Workday Studio
  (Eclipse-based IDE, template-based model, accesses any Workday Web Service operation), Workday
  Web Services (WWS) API (SOAP, thousands of operations), and Workday REST API (smaller
  transaction set, non-Workday tooling).
- EIBs are limited to exactly 1 data source each; template-based integrations are locked to a single
  named vendor; Studio/Orchestrate integrations live outside the Workday tenant and need
  dedicated developer training; custom reports can only be linked directly to an integration system
  in Workday Studio (not via the Configure Integration Reports related action elsewhere).
- Non-EIB integrations require an associated Integration System User (ISU) account, which scopes
  Get/Put access to only the domains the integration needs.
- Workday provides one Business Process (Integration Process Event) and one BP step type
  (Integration) for non-EIB integrations: inbound BPs run Initiate → Retrieve file → Fire (load data);
  outbound BPs run Initiate → Approval → Fire (extract data) → Send file. The Integration BP step
  lets any business process that supports it launch an integration (e.g. Complete Form I-9 → E-Verify).

### Launching, managing, and troubleshooting integrations

- Integrations can run immediately, once, or on a recurring schedule via Launch / Schedule
  Integration; when multiple integrations share a run time, priority follows the Edit Tenant Setup -
  Integrations configuration; Workday recommends non-top-of-hour start times to avoid bottlenecks.
- Only specific integration types support in-progress cancellation (Core Connector: Global Worker/
  Worker, DIS-based integrations, inbound EIBs except the Data Load step, Kenexa Foundation Data,
  outbound EIBs, WPN-ACH IAT, Consolidated Business Forms Printing, DocuSign, EIB Generate
  Spreadsheet, Workday E-Signature).
- Relaunch and Redeliver Document actions reuse prior launch parameters/transport settings; both
  are blocked once an event is more than 30 days old, or if the integration system was deleted or
  now has critical errors.
- Mass Actions on Integration Events supports bulk relaunch/redeliver/abort; a Force Failure button
  can mark a long-running (≥2 hours) integration as failed without stopping its runtime jobs.
- Integration message severities are INFO, WARNING, ERROR, CRITICAL, mapping to event statuses
  Completed / Completed with warnings / Completed with errors / Failed; an event can generate up
  to 500 error messages before processing stops, and up to 500 warnings before a final warning is
  issued. Field truncation is reported as a warning, not an error.
- Inbound integrations process a whole batch, skipping only the erroring transaction; outbound
  integrations transmit no data at all if any error occurs, but still fully process the file to produce an
  error report.
- Integration events have statuses: Aborted, Completed, Completed with errors, Completed with
  warnings, Failed, Not Run due to Exceptions on Future Process, Processing.
- Tenants enter "service update mode" 30 minutes before the Weekly Service Update; integrations
  still running when the update begins are generally restarted afterward (with named exceptions:
  ADP PayForce, Daily Digest, DocuSign, EBICS Configuration and Transmission, ESignature, Google
  Spreadsheet Export, Professional Profile Resume Parsing, WPN-AMEX Remittance variants). New
  inbound API calls during the maintenance window fail with HTTP 500/503; Workday recommends
  caching and exponential backoff retry.

### Enterprise Interface Builder (EIB)

- [[wiki/concepts/Enterprise-Interface-Builder|EIB]] is a framework for simple inbound/outbound
  integrations; components are Get Data, Transform, and Deliver. Inbound EIBs upload via
  attachment, REST-based URL, or FTP/SFTP/FTPS file transfer; outbound EIBs export in CSV,
  GData, JSON, RSS, text, or Workday XML and deliver via AS2, Email, SFTP/FTP/FTPS, or HTTPS.
- EIB spreadsheets are generated from a "template model" tied to a Workday Web Service operation
  or Custom Object definition; template models can be customized (hidden areas, overridden
  columns, custom labels) and can be regenerated with live data (max 50,000 rows, filtered by
  Reference ID or Condition Rule, ordered by WID) to reverse-engineer correct formatting.
- Business-process-driving EIBs use a Processing Instruction per subprocess: Manual (partial data
  OK), Automatic (bypasses approvals/reviews/to-dos/notifications but requires all Required fields),
  or Run Now/Run Now with Automatic Processing (completes the BP before the EIB load finishes —
  used to chain EIBs/Studio integrations).
- `{empty}` in a spreadsheet cell deletes a Boolean/Date/Lookup/Number/Text field value; dates
  must be YYYY-MM-DD; Reference ID columns are text-formatted to preserve trailing zeros
  (prepend an apostrophe to stop XML spreadsheets rounding numeric-looking text).
- Multi-instance custom objects use an Action column (Create/Update/Delete) with Custom Object
  v2 web services, or Reference-ID-based updates with 4 named v1 web services (Edit Job
  Requisition Additional Data, Edit Position Restrictions Additional Data, Edit Worker Additional
  Data, Put Job Application Additional Data).
- The catalog of ~127 named inbound EIB templates (Add Dependent, Change Job, Hire Employee,
  Request Leave of Absence, Terminate Employee, Put Time Clock Events, etc. — full list in scratch
  notes) follows a consistent documentation pattern: Background, Equivalent Workday Task, Web
  Service Version/Security guidance, field-by-field Input File Guidelines, Common Issues and Errors,
  Business Processes used, and Recovery-from-a-Bad-Load guidance (Mass Cancel/Mass Rescind
  Business Processes for in-progress/completed BPs, or reversing values / delete-by-Batch-ID for
  non-BP web services that support no rescind).
- Outbound EIBs using custom XSLT transformations can use up to 10x the memory of the source
  data; Workday recommends transforming no more than 100 MB, and flags anything over 400 MB as
  high risk of malfunction (mitigations: filter the data source, use Studio splitter/aggregator
  components, test the XSLT for infinite loops).

### Workday Connectors catalog

- [[wiki/concepts/Workday-connectors|Workday Connectors]] are prebuilt, Workday-hosted/
  maintained integration templates for HCM, Payroll, Payroll Interface, Financial Management, and
  Student; "end-to-end Connectors" target a specific named third-party app/service with no
  additional coding, while "Connectors" import/export data in a Workday-defined file format and
  require mapping/configuration. All Connectors require some tenant-specific configuration and
  testing; Workday-attached audit reports/extracts are for human troubleshooting only and must
  never be used as integration logic inputs.
- Benefits Connectors Catalog covers Medical/Dental/Vision, Life & Disability, FSA, COBRA
  Administration, Retirement Savings, plus a generic Benefits Connector for unsupported vendors.
- Financials Connectors Catalog includes (named): Accounting Journal, Ad Hoc Bank Transaction,
  AMEX Remittance, Bank Fee Statement, Bank Statement Load, Currency Exchange Rate, Customer
  Credit Card Payments, Customer Payment Lockbox, DAS2, EDI Supplier, Electronic Payments,
  Electronic Invoice, Expense Credit Card Transactions, FEC, Financial Management Connector for
  Salesforce, GoBD, Inventory Label Data, Payment Acknowledgment, SAF-T, Supplier Punchout, Tax
  ID Integration, Third-Party Payments Integration, Travel Booking Inbound Connector.
- HCM Connectors Catalog includes (named): Account Provisioning Integration (SCIM format) vs.
  Account Provisioning Connector (Workday XML), ACA Connectors, AngelPoints, Assign
  Organizations Inbound Connector, the [[wiki/concepts/Core-Connector|Core Connector]] family
  (Background Check Order, Competency Model, Job Postings, Job Profile and Job Family, Job
  Requisitions, Location, Organization, Positions, Worker, Worker for LMS Outbound), Directory
  Service (LDAP/Active Directory), E-Verify, Inline Assessment, Kenexa Connector, Kronos Workforce
  Timekeeper Outbound, Medicare Integrations, Okta Integration, Organization Inbound Connector,
  Salesforce.com Chatter/Worker Sync, Skillsoft Integration, SSN Verification Service, Talent Profile
  Inbound Connector, Unistaff Connectors.
- Student Connectors Catalog includes National Student Clearinghouse, Student Admissions (a
  separate template per test: ACT, AP, GMAT, GRE, PERT, SAT, TOEFL), Student Financial Aid,
  Student Financials, Student Outbound, Student Records, Student Recruiting, Student Transaction
  Log Outbound, and The Common Application Inbound.
- Third-Party Payroll and Workday Payroll Connectors Catalogs include Payroll Effective Change
  Interface, Worker Effective Change Interface, Payroll Interface, External Payroll Results
  Inbound/Documents, and, for Workday Payroll: ADP Check Print, Ceridian Check Print Service,
  Check Printing Connector, Electronic Income Withholding Order, HMRC (Incoming Notifications,
  RTI, RTI EPS), Payment Connector, Payroll Journal Outbound Connector, Service Canada ROE, Tax
  Filing (Canada/USA), Time Off Inbound and Payroll Input Connectors, UK Civil Service Pension
  Files, Worker Time Block Inbound Connector, Worksite Reporting.

### Cloud Connect for Benefits (CCB)

- [[wiki/concepts/Cloud-Connect-for-Benefits|Cloud Connect for Benefits]] is a collection of prebuilt
  benefit-provider integrations (Medical/Dental/Vision, Life & Disability, FSA/HSA, COBRA,
  Retirement Savings inbound/outbound, Medical Underwriting/EOI inbound, plus misc. plans);
  supports ANSI X12N 834 (v5010), LIMRA LDEx, and proprietary formats. Requires a CCB SKU
  subscription. Actual (not estimated) contribution amounts are only available when payroll runs on
  Workday Payroll; third-party payroll customers get estimated amounts from benefit plan setup.
- Each CCB integration is configured via Attributes (data common to everyone on the file), Maps
  (Workday-value → vendor-code translation; many-to-one allowed, not one-to-many), and Overrides
  (calculated/report field values, via [[wiki/concepts/Data-Initialization-Service|Data Initialization
  Service (DIS)]], for provider-specific structures like class/division).
- CCB inbound integrations are of 2 types: Retirement Savings (loan changes create new payroll
  input records; deferral changes create retirement-savings benefit-change events) and Evidence of
  Insurability (EOI) Underwriting Decisions (Approved/Denied only; unsupported statuses require
  manual processing).
- Launch-parameter pattern: Effective Date/Last Update drive the current-state file; From Effective
  Date/From Last Update define a change/ended-coverage window; dedicated integration services
  exist for "Full File - Include Ended Coverage Once" and "Launch Change File - Event Based." COBRA
  integrations always include future-dated coverage endings regardless of Effective Date.
- Sandbox-only attribute values use the Restricted To Environment field; Enable Test Mode caps an
  integration event at 500 records for faster iteration and must be false before production use.
- Enhanced (more actionable) error messages are available for ANSI 834-format integrations plus
  ~20 named proprietary-format vendor integrations (ADP, Ceridian, CIGNA, Conexis, Fidelity,
  Hartford, ING, Lincoln Financial, MetLife, SunLife, UNUM, WageWorks, and others).

### Global Payroll Connect and Payroll Interfaces

- [[wiki/concepts/Global-Payroll-Connect|Global Payroll Connect]] is the umbrella capability for
  managing worldwide payroll processing, configuring earnings/deductions, integrating with
  third-party payroll vendors (outbound worker events; inbound results/payslips/tax documents),
  reconciling Workday vs. vendor data, and maintaining payroll processing checklists. It includes all
  Cloud Connect for Third-Party Payroll capabilities.
- Third-party payroll setup sequence: create an External Payroll Organization Type (custom org
  type with Allows Hierarchy) → assign payroll roles (Payroll Partner, Payroll Interface Partner) →
  create a Reorganization → create an External Payroll Company (its Reference ID must match the
  external system's company code, e.g. for ADP PayForce) → optionally roll multiple pay companies
  into a Superior Payroll Organization. Pay groups are created and assigned a run category/period
  schedule, then assigned to a payroll company and to employees.
- External payroll earnings have an "Allowed Payroll Input Type" of Adjustment (one-time payment;
  the only type accepted for earnings mapped to compensation/time off/benefit plans), Goal Amount,
  Input (recurring, non-benefit), or Ongoing (always reported in the Payroll Input Earnings and
  Deductions data section). Benefit Tags (Fair Market Value, Flex Credits, Taxable Benefit, Taxable
  Benefit - Imputed Income for GTL) link earnings to benefit-plan-derived amounts.
- [[wiki/concepts/Payroll-Effective-Change-Interface|Payroll Effective Change Interface (PECI)]] is a
  Workday-scheduled, file-based (XML) push integration; [[wiki/concepts/Data-Changes-on-Demand|
  Data Changes on Demand (DCoD)]] is a vendor-initiated REST pull integration (vendor requests →
  notification → retrieves JSON via the My Reports API / GET blobitory endpoint). PECI requires
  CCTPP (Cloud Connect for Third-Party Payroll) certification; DCoD does not. PECI supports
  Integration Maps and Audit HTML files and is capped at a 13-month incremental effective range;
  DCoD supports per-request Flexible Field Attributes and has no such range limit (though a single
  REST parameter caps at 93 days). PECI doesn't support multiple PECI integrations on one BP;
  DCoD supports multiple DCoD integration systems per tenant.
- [[wiki/concepts/Worker-Effective-Change-Interface|Worker Effective Change Interface (WECI)]] is
  file-based like PECI but doesn't require CCTPP certification, supports a larger population (500k vs.
  PECI's 250k) and Contingent Workers (PECI doesn't), but lacks PECI's per-Worker LSRD and Event
  Driven Integration/Outbound Notifications support.
- PECI change detection has 2 modes — "include all changes effective in the pay period" (first run
  of a period) vs. "include only changes entered since the last successful run" (incremental runs) —
  and a "Primary Run" launch parameter automatically manages pay-period status (Not Yet
  Started → In Progress) and the Last Successful Run Date; "Ad Hoc" runs are for corrections and
  don't update period/pay-group status, and disregard Event Driven Integration worker events (risking
  re-sending, e.g., an already-sent Hire event).

### Orchestration for Integrations and Workday Extend

- [[wiki/concepts/Orchestrate-for-Integrations|Orchestrate for Integrations]] requires opting in to
  Workday's Innovation Service Agreement and creating a company on the Workday Developer Site
  (automatic for UMSA customers; requires an Innovation Services opt-in step for MSA customers).
  Its central tool, Orchestration Builder, is a no-code, browser-based, drag-and-drop environment for
  building "orchestrations" (integration apps) that automate BPs, transform data, and drive real-time
  event-driven third-party API interactions.
- An Integration Event is the top-level wrapper for one integration run (job reference, status,
  messages, Output Files, launch parameters, timestamps) and may comprise a Main Orchestration
  Event plus child Integration Events; every Integration Event has exactly one Integration Process
  Event, which is the actual Business-Process-side execution of the integration's configured steps.
- [[wiki/concepts/Workday-Extend|Workday Extend]] lets developers build custom apps (running
  inside Workday via custom tasks, or as external apps via OAuth-secured API clients) that use
  unique business objects, specialized BPs/security domains, and can invoke orchestrations. Only
  users with Workday accounts can use Extend apps (external Career Site/Student Site/Supplier Site
  accounts are unsupported). Apps promote sequentially through Development → Implementation →
  Sandbox → Production tenants; the primary dev tool is the Workday Extend Plugin for IntelliJ IDEA.

### Workday REST API

- [[wiki/concepts/Workday-REST-API|Workday REST APIs]] are for small, frequent, user-initiated
  self-service transactions from web/mobile apps; SOAP Workday Web Services remain preferred for
  large batch transfers. Base path: `https://{tenantHostname}/api/{serviceName}/{version}/
  {tenant}`.
- Three date/time field kinds: `date` (yyyy-mm-dd, no time/offset), `dateTime` (ISO 8601; request
  can specify any UTC offset, response always UTC with a `Z` suffix; `24:00` is invalid for midnight —
  use `23:59`), and `dateTimeZone` (object with required `timeZone` Standard Time Zone Name +
  `dateTime`; a mismatched embedded offset throws an exception). Daylight Saving Time's
  repeated-hour ambiguity defaults to the earlier (larger negative) UTC offset when the request omits
  one.
- Pagination uses `limit` (default 20, max 100, some APIs raise the max to 1000) and `offset`
  (default 0) query parameters on GET collection endpoints; results default-sort by ascending
  instance ID.
- File-attachment POST endpoints come in two shapes: attach-to-existing-object (`.../{ID}/
  attachments` subresource, `multipart/form-data` with an `attachmentContent` key) and
  create-with-attachment (multipart body with one or more `file1`/`file2`... keys plus a `jsonData`
  key, where the JSON references files via `"file": "cid:file1"`).
- REST API security is OAuth + the Workday configurable security model, and — critically — REST
  calls act on behalf of the calling user's own security profile (not a generic service identity); each
  endpoint is secured to a domain or BP security policy requiring View (GET) or Modify (POST/PUT/
  PATCH/DELETE) Report/Task permission — REST APIs use Report/Task Permissions, never
  Integration Permissions (those apply only to SOAP WWS), for both ISUs and individual users.
- CORS is supported only for the OAuth Authorization Code + PKCE flow, configured via the Allowed
  Origins table on Register API Client, and only for REST (not SOAP or RaaS). SAML-based OAuth
  token retrieval uses a `urn:ietf:params:oauth:grant-type:saml2-bearer` grant.
- Prism Analytics REST APIs: v2 uses Datasets/wBuckets resources under `/ccx/api/prismAnalytics/
  {version}/{tenant}`; v3 uses Tables/Buckets/fileContainers under `/api/prismAnalytics/v3/
  {tenant}`. Pattern: create a table → create a bucket/file container describing a schema that's the
  same as or a subset of the table schema → upload gzip-compressed files (max 10 concurrent, retry
  on HTTP 429) → complete the bucket to trigger the load. Integration System Users cannot create
  Prism tables.

### Workday Web Services (WWS) and Integration IDs

- [[wiki/concepts/Workday-Web-Services|Workday Web Services]] (WWS) is the SOAP-based public
  API, versioned per release; unversioned requests default to v15 until it reaches End-of-Life (then
  the earliest still-available version); End-of-Life notice is given at least 18 months in advance.
  Multiple services can share one WSDL/XSD via `+` in the endpoint URL. Version can be set at the
  endpoint (`.../{service}/{version}`) or in the SOAP message (`wd:version` attribute); message
  version wins if both are present.
- WWS best practices: always specify a version; use `As_Of_Entry_DateTime` in `Response_Filter`
  when paging to keep the result set stable; never point an integration at a standard report — copy it
  to a custom report and enable Web Service Enable; treat the `Descriptor` attribute as
  human-readable only, never as an identifier; choose Put (small/individual), Import (large individual),
  or Bulk Import (large async batch) web services by volume.
- Workday SOAP APIs support 3 specialized HTTP headers: external integration headers
  (`wd-external-request-id`, `wd-external-application-id`, `wd-external-originator-id` — logged,
  truncated at 50 chars, must exclude sensitive data; Workday may reject partner calls lacking
  `wd-external-application-id`), the validate-only mode header (`X-Validate-Only: 1`, available on
  Import web services since v27.0, checks documented validations only — supported by EIB/Studio,
  not iLoad), and the request timeout header (`wd-request-timeout`, in milliseconds).
- Custom Objects exposed via WWS use tenant-specific WSDLs; operations supporting them have
  "Additional Data" in their names; effective-dated custom objects must be referenced by Reference
  ID (not WID, since WID changes on every edit) and multi-instance effective-dated updates must
  include the complete instance set (omitted instances are removed).
- [[wiki/concepts/Integration-IDs|Integration IDs]] come in 3 types: **External ID** (System ID +
  Value, e.g. `SFDC-W-001`; "Reserved System IDs" like `WD-WID`/`WD-EMPLID` provide backward
  compatibility for legacy v1/v2 API operations; the old `WD-I` internal-instance-ID scheme is
  deprecated), **Reference ID** (Type + Value, integration/data-load-settable, constant across all
  environments; some are scoped by a parent Reference ID), and **Workday ID (WID)** (32-character
  auto-generated string, unique per tenant/environment — useful to prevent cross-environment
  integration mistakes, but complicates testing/migration).
- Best practice: avoid hard-coding Reference IDs/WIDs in connectors/Studio integrations — use
  integration system attributes, maps, and launch parameters instead, with environment restriction
  for per-environment values; avoid embedding sensitive data in Reference ID values (they're visible
  in the Integration IDs report and appended to RaaS URLs).

## Open questions

- The exact field-by-field XML/CSV schemas for each of the ~40+ Financials/HCM/Student/Payroll
  connectors (e.g. full Accounting Journal Connector CSV column list, EDI 810/850/855/856 element
  codes, Payroll Interface data sections) were not transcribed verbatim into this page — only a
  structural sample (Accounting Journal Connector) was captured in depth. For exact field names/
  types, consult the raw PDF directly using the section-heading index preserved in the ingest scratch
  notes.
- Similarly, the ~127-entry EIB template catalog (p.91-534) and the REST API Resources/Guides
  reference (p.2123-2362) were indexed by name/topic but not captured at full procedural or
  parameter-table depth.
- Not verified against other vault sources: whether "Workday Extend" and "Orchestrate for
  Integrations" setup content here is fully consistent with any dedicated Studio or Extend admin
  guide that may be ingested separately — flag as a potential [[wiki/synthesis|synthesis]] target once
  other product-surface sources exist.
