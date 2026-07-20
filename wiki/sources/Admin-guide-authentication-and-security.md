---
title: "Admin Guide: Authentication and Security"
type: source
updated: 2026-07-18
sources: ["[[raw/Admin-Guide-Authentication-and-Security (1).pdf]]"]
tags: [hcm, admin-guide, security]
---

## Summary

376-page Workday admin guide (dated May 28, 2026) covering the full authentication and security
surface of a Workday tenant. Structure, per the source table of contents:

- **Authentication** (p.7-101): authentication policies, multifactor authentication (MFA), step up
  authentication, authentication selectors, trusted devices, SAML, OpenID Connect, OAuth 2.0,
  risk-based authentication, worked examples, sign-in monitoring, proxy access to non-production
  tenants, sign-in URL reference, FAQ.
- **Configurable Security** (p.102-215): functional areas/domains/security policies fundamentals,
  the Security Admin Hub, all 12+ [[wiki/concepts/Security-group|security group]] types with setup
  steps and worked examples, security policies and security policy change control, Service Centers,
  Constrained Proxy.
- **Security for Integrations** (p.216-241): the 3-pillar integration security model (access to
  systems/output, access to Workday data, access to external endpoints), X.509 and PGP certificate
  management, supported cryptographic algorithms/ciphers/TLS versions.
- **Accounts** (p.241-272): Workday account lifecycle (passwords, usernames, creation/reset/
  termination automation, locking), external accounts (candidates/students/suppliers), User
  Provisioning Workspace (UPW), Unified Access Management (UAM) for Adaptive Planning.
- **Data Privacy** (p.273-350): data masking, data purging (setup, purge plans, the Purgeable Data
  Types reference catalog, FAQs), data scrambling (Implementation tenants).
- **Data Security** (p.351-357): Workday Key Management Service (KMS) and Bring Your Own Key (BYOK)
  for AWS and GCP.
- **Glossary** (p.358-376): cross-product Workday glossary (not security-specific; ~150-160 terms,
  mostly generic HCM/Financials/Student vocabulary).

This page summarizes claims by subheading. Exact task/domain/report names are transcribed as given
in the source since exact wording matters for configuration work.

## Claims

### Authentication policies

- An [[wiki/concepts/Authentication-policy]] controls how users sign in to a Workday tenant: per
  environment (Production/Sandbox/Sandbox Preview/Implementation/Implementation Preview), it defines
  blocked networks (Network Denylist), an allowlist of authentication rules, and post-auth access
  restrictions. Only one policy can be enabled per environment (p.7-9).
- Each authentication rule targets one or more security groups and contains one or more
  authentication conditions (network match, Device is Managed flag, allowed authentication types,
  optional MFA, optional access restriction). Conditions evaluate in order: `Specific` (IP match) >
  `Any` > `Any except other conditions` (must be last if used) (p.9-11, 18-19).
- Allowed Authentication Types per condition: Any, None, or Specific — Mobile PIN/Biometric, OpenID
  Connect, SAML, SAML:\<IdP name\>, User Name Password, WebAuthn (FIDO2), X509 (recommended for
  integrations/web-service users) (p.9-10).
- `Device is Managed` requires SAML + a Managed Device Attribute configured on the SAML IdP row
  (Edit Tenant Setup - Security), fed by a third-party MDM provider (p.9, 41).
- IP ranges are defined via Maintain IP Ranges as `X.X.X.X`, CIDR, or a dash range; dash-range format
  has known bugs — convert to CIDR if sign-in errors appear (p.11-12).
- Access Restrictions limit post-sign-in functionality by security group and by excluded
  functionality (e.g. Attachment Download (Limited), Export to PDF or Excel (Except Payslips and
  W2s), Inbox Approvals, Payment Elections). Context-sensitive security groups (Aggregation,
  Intersection, Segment-based) used in an access restriction must have their component groups added
  explicitly too (p.12-14).
- Changes require Activate Pending Authentication Policy Changes; Workday blocks activation if the
  pending change would lock out the activating user's own sign-in method or restrict their own
  access (p.15).
- Best practice: prefer the Authentication Allowlist over the Network Denylist; order rules from most
  to least restrictive; always define a Default Rule for All Users; enable MFA wherever possible;
  give administrators stricter authentication than regular workers (p.15-17).
- Virtual Clean Room (VCR) restrictions force certain Workday implementer accounts to sign in only
  from Workday-assigned IPs. Two delivered security groups — All VCR Restricted Implementers and All
  Non-VCR Restricted Implementers — let admins avoid accidentally locking out implementers; the VCR
  rule should be ordered first with `Any` network allowed. VCR restrictions can be disabled tenant-
  wide only via Workday Support (p.16-17, 90-91, 101-102).
- Certain security groups (All Employees, All Contingent Workers, All Pre-Employees, etc.) are
  evaluated for authentication-policy purposes using the affected user's own time zone, taking effect
  at midnight local time (p.19-20).

### Multifactor authentication (MFA)

- MFA types: Authenticator App (TOTP; Workday doesn't supply the app), Duo (push, voice callback, or
  OTP via Duo Mobile/SMS — cannot be combined with the other MFA types), One Time Passcode – Email,
  One Time Passcode – SMS (delivered via Twilio Messaging; not supported for Twilio delivery in
  ~65 listed countries — email OTP recommended as fallback there) (p.20-31).
- MFA usable only with User Name Password, SAML, and OpenID Connect authentication types; doesn't
  apply to SOAP/REST web service requests (p.16, 24).
- MFA providers must be added under Edit Tenant Setup - Security > Multi-Factor Authentication
  Settings before referencing them on authentication policies (p.22).
- Signons and Attempted Signons report includes MFA columns: Requires MFA, MFA Enrollment,
  Multi-factor (p.23).
- Admins can exempt a user from MFA or reset a user's specific MFA enrollment via Edit Workday
  Account (p.23-25).

### Step up authentication

- [[wiki/concepts/Step-up-authentication]] requires a second, higher-assurance sign-in (a
  "privileged session") before accessing specially restricted tasks/reports/domains/business process
  types/sensitive data groups (e.g. fields containing SSNs). SAML is the *only* supported
  authentication type for step up, and it requires SP-initiated SAML (p.32-35).
- Configuration: enable SAML on Edit Tenant Setup - Security, configure a SAML IdP, enable SAML on an
  authentication rule for the groups that need privileged access, then Create Step Up Authentication
  (exempted security groups, AuthnContextClassRef URI, Default IdP for non-SAML sign-ins), and select
  restricted domains/business process types/sensitive data groups (with Step Up for Modify Only vs.
  Step Up for View and Modify granularity) (p.32-35).
- Certain domains cannot be selected for step up (e.g. Core Navigation, Inbox, Set Up: Tenant Setup -
  Security) (p.32).

### Authentication selectors and trusted devices

- Authentication Selectors present multiple sign-in options on a custom sign-in page (per-selector
  Login/Mobile App/Mobile Browser redirect URLs), configured via Manage Authentication Selectors
  report (p.36).
- [[wiki/concepts/Trusted-devices]] is a tenant-wide (non-group-scoped) feature: Workday emails a user
  when a sign-in occurs from an unrecognized device+browser combination; supports User Name Password,
  SAML, Passwordless sign-in, and OpenID Connect. Trust period is 180 days, resetting on each
  successful sign-in from that device. A locked-out legitimate owner gets 20 sign-in attempts from a
  trusted device to unlock their account (p.37-39).

### SAML

- SAML SSO lets users authenticate once via an Identity Provider (IdP) to access Workday and other
  applications. Supports IdP-initiated (user starts at the IdP) and SP-initiated (user starts at
  Workday, redirected to IdP) flows; Workday supports only **one** active IdP per tenant environment
  for SP-initiated SAML (p.39-44).
- Configuration lives on Edit Tenant Setup - Security: per-IdP fields include Issuer, x509
  Certificate, SP Initiated flag, Service Provider ID, Sign SP-initiated Request, Always Require IdP
  Authentication (ForceAuthn Only / ForceAuthn and RequestedAuthnContext — select the latter for ADFS
  2.0), IdP SSO Service URL, Managed Device Attribute, Used for Environments (p.45-48).
- SAML Single Logout (SLO): Workday-initiated (Workday signs the user out then messages the IdP) and
  IdP-initiated (IdP messages Workday) — each independently configurable, each needing its own
  Logout Request/Response URL and X.509 private key pair (p.49-50).
- Workday can also act as a SAML **IdP** for signing users into external systems via SAML SSO Links
  (Assertion Consumer Service URL, Name Identifier incl. "Workday Identifier," dynamic attributes,
  external field mappings tied to a business object) (p.50-53).
- Required elements Workday needs in an inbound SAML response: Issuer (in both Response and
  Assertion), Signature (of the *entire* message, not just the Assertion), Destination, Subject/
  NameID matching the Workday account, Conditions/Audience set to `http://www.workday.com` (Prod),
  `.../sandbox` (Sandbox), or `.../implementation` (Impl) (p.54-58).
- Workday does not support SAML encryption of name IDs, attributes, or assertions — only signing.
  Incoming SAML messages to Workday *must* be signed; outgoing (SP-initiated) signing is optional
  (p.42, 54).
- Troubleshooting: Signons and Attempted Signons report's Authentication Failure Message field maps
  to specific fixes (Audience mismatch, NotBefore/NotOnOrAfter skew, Issuer mismatch, cert
  expired/invalid, signature unverifiable, Subject missing, account locked/disabled, tenant not SAML
  enabled, etc.) (p.61-67). An admin bypass URL exists (`.../login.htmld?redirect=n`) for when SAML
  misconfiguration would otherwise lock everyone out — keep private (p.60).

### OpenID Connect (OIDC) and OAuth 2.0

- OIDC: Workday currently supports only **Google** as an OIDC provider. Configured via Edit Tenant
  Setup - Security > OpenID Connect Setup (Provider Name, Client ID, Client Secret, optional Max
  OpenID Connect Session Age — Google doesn't honor this). Workday maps OIDC accounts to Workday
  accounts by email, recorded in the OpenID Identifier field on Edit Workday Account (p.67-70).
- OAuth 2.0 is enabled via Edit Tenant Setup - Security > OAuth 2.0 Clients Enabled, then Register API
  Client. Client Grant Types: Authorization Code Grant (persistent clients), Implicit Grant
  (deprecated — do not use), JWT Bearer Grant (restrict to specific Integration System Users), SAML
  Bearer Grant (issuer = configured IdP or a specified X.509 cert). PKCE support recommended for
  Authorization Code Grant, especially CORS clients (p.70-73).
- Access Token Type: Bearer (recommended) vs. MAC (deprecated — do not use). Client Secret is shown
  only once at creation; regenerate via Generate New API Client Secret if lost (breaks existing use)
  (p.72-73).
- Security Administrators manage/revoke any client's access via Maintain API Client Access; end users
  self-manage via Manage My API Client Applications (p.75).
- invalid_grant troubleshooting note: authorization codes expire after 10 minutes (p.77-78).

### Risk-based authentication (RBA)

- [[wiki/concepts/Risk-based-authentication]] scores sign-in attempts for bot/malicious-traffic
  likelihood: Not Computed=0, Likely Human=1-70, Likely Automated=71-98, Automated Traffic (Bots)=99.
  Configurable thresholds trigger Prevent Session or Notification Email actions (Edit Tenant Setup -
  Security) (p.78-80).
- RBA does **not** support proxy login, WebAuthn, or OIDC authentication, and is unavailable for
  candidates; it **does** support SAML login. Individual users can be exempted via Edit Workday
  Account > Exempt RBA (p.78-79).

### Monitoring sign-ins and proxy access

- The Signons and Attempted Signons report (Workday Account Monitoring domain) caps out at 50,000
  rows per query (oldest-first) — narrow the date window if truncated (p.92).
- Manage Proxy Access lets a Security Administrator define a non-Production-only Proxy Access Policy:
  Groups That Can Proxy (must be unconstrained), On Behalf Of target groups, optional exclusions.
  Rule order matters — most restrictive first, first-match wins (p.95-98).
- Proxy sessions exclude significant functionality (My Reports downloads, integrations, Mass Actions,
  Org Studio, scheduled reports, Workday Assistant, etc.), though printing/integrations still run
  using the *proxied* account's own permissions (p.96-97).
- Workday sign-in URL format: `https://<workdayhost>/<tenantname>/<path>`; host encodes the data
  center (e.g. `www.identity.workday.com` for WD1 Production, `impl-identity.workday.com` for WD2
  non-Production); path varies by auth type (`login.htmld`, `login-saml.htmld`,
  `login-oidc-auth.htmld`) (p.98-100).

### Configurable security fundamentals

- [[wiki/concepts/Configurable-security]] is Workday's model of who-can-do-what: Functional Areas
  group Domains (reports/tasks/data sources/etc.) and Business Process Types; Security Groups
  (the "who") are attached to Security Policies (the "what") — you cannot change what's *inside* a
  domain or business process, only which groups can access it (p.102-110).
- Domain security policies support parent-child inheritance (a child domain inherits from its
  parent unless overridden); Inherent Permissions grant certain groups permanent access to specific
  domains regardless of policy edits (e.g. Implementers on User-Based Security Group Administration)
  (p.108-109).
- Security Policy Change Control timestamps every security change. Activating pending changes creates
  a new timestamp; reverting to a previous timestamp is possible but **discards** the current
  configuration — Workday does not retain branching/alternate valid configurations (p.109, 202-204).
- The Security Admin Hub (Security Admin Hub domain) centralizes account/authentication/configurable-
  security tasks and reports, with an Overview showing a rolling 7-day sign-in-activity graph
  (p.110, 118-120).

### Security groups

- [[wiki/concepts/Security-group]] types documented in full, each with setup steps, limitations, and
  worked examples: Aggregation (OR-combine groups), Conditional Role-Based (role-based group applied
  only if a location condition matches), Integration System (1+ ISUs), Intersection (AND-combine
  groups, optional exclusion), Job-Based, Level-Based, Location Membership, Organization Membership,
  Prism Access, Role-Based (constrained/unconstrained), Rule-Based (baseline group + a Security
  Rule), Segment-Based (component-level access within an item), Service Center (third-party access),
  User-Based (direct assignment) (p.120-193).
- Constrained vs. unconstrained context: constrained groups scope access to a matching context (org,
  job, role, service center, integration); unconstrained groups get unrestricted access — recommended
  for Set Up domains and centralized admin teams (p.123, 128-129).
- Workday blocks admins from self-approving/self-initiating certain transactions (e.g. own absence
  request, own compensation change) even if they belong to an otherwise-eligible security group — a
  built-in separation-of-duties guardrail (p.121).
- Notable limitations: Aggregation/Intersection groups can't include other Aggregation/Intersection/
  Rule-Based/Integration-System groups as inclusion criteria; only unconstrained groups can be
  excluded; All Users and Manager's Manager can't be used inside Intersection groups; Rule-Based
  groups allow only 1 membership security rule each (p.130-131).
- Workday-Delivered Security Groups (auto-populated, membership not directly editable) include All
  Employees, All Contingent Workers, All Pre-Employees, Employee as Self, Initiator (auto-includes any
  group with an initiating BP action — Workday recommends **against** adding it to a domain policy or
  using it for notification routing), Implementers (auto-deactivated after 180 days' inactivity,
  can't opt out), Matrix Manager (Supervisory Hierarchy Access) (Workday recommends against using it
  in BP action steps for performance), and dozens of Drive/Prism/self-service variants (p.134-144).
- Security groups are copyable (Copy Security Group Permissions) and mass-editable (Maintain Security
  Group Permissions); groups already activated on a policy cannot be deleted; deletion is irreversible
  (p.125-128).
- User-Based Security Group membership changes can be routed through workflow-enabled business
  processes (User-Based Security Group Event for User / for Group) with approval/review steps
  (p.189-191).

### Security policies and change control

- Domain security policies separate Get/Put (integrations) from View/Modify (reports/tasks); Business
  Process security policies grant distinct actions (View All, Rescind, Deny, Approve, etc.) per BP
  action step (p.193-201).
- BP Security and Event Targets: access to a business process event requires permission to **both**
  the BP and the specific event-target instance; losing access to the target loses access to the
  event unless the group has broader event-level access (p.201).
- Hide Comments from Person / Hide Details from Person on a BP security policy hide info from the
  subject of the event; Hide Details **overrides** Hide Comments (p.201).
- Activate Pending Security Policy Changes and Activate Previous Security Timestamp are the two
  change-control tasks; only group-to-policy assignment changes, BP delegation toggles, and domain/
  functional-area enable/disable require activation — security group *definitions* and user
  assignments take effect immediately (p.202-204, 214).

### Service Centers and Constrained Proxy

- [[wiki/concepts/Service-center]] grants third-party (non-worker) representatives scoped Workday
  access without normal staffing onboarding, via Create Service Center + Create Service Center
  Representative tasks, Workday account creation/password management, and inactivation (which
  cascades to remove roles, group memberships, and delegation) (p.204-209).
- Constrained Proxy lets a worker delegate specific tasks/reports (not whole business processes) to
  another user for a bounded duration via a request/approve workflow (My Proxy Dashboard worklet,
  Constrained User Proxy business process, Proxy Access Restriction Sets). Distinct from ordinary
  Delegation (which shares initiating tasks + My Tasks items tied to specific BPs) (p.209-216).
- A Revoke Constrained Proxy Policies service step can be added to the Termination BP definition to
  auto-revoke a terminated worker's constrained proxy grants (p.213-216).

### Security for integrations

- [[wiki/concepts/Integration-security]] rests on three pillars: (1) access to systems/output — domain
  security separate from run/view permission on integration templates/systems, segmentable; (2)
  access to Workday data — via web service operations, Reports-as-a-Service, or Data Initialization
  Service, secured by Get/Put on domains with web service ops and View on domains with report data
  sources/fields; (3) access to external endpoints — X.509/PGP-based encryption, signing, and
  authentication (p.216-217).
- Integration System User (ISU) accounts are the preferred authentication mechanism for integrations
  — each ISU is restricted to a single integration system. EIBs have **no independent security**;
  they inherit the launching/scheduling worker's own permissions (so scheduled EIBs keep running even
  if the scheduler is offline) (p.218-220).
- X.509 certificates (public key, private key pair, or third-party-issued pair) are used for AS2
  transport, SFTP/SAML authentication, Google Cloud Storage auth, and the AIR (IRS) connector. PGP
  keys encrypt/decrypt/sign Cloud Connect, Studio, and EIB integration files. Both cert types expire
  and must be self-managed/regenerated by the customer; Workday emails expiration warnings at 30/15/
  7/<7 days if Enable Security Emails is set (p.221-233).
- Workday does **not** support AS2 decryption of inbound files, nor PGP signature verification on
  inbound files per the FAQ's key-type mapping table (p.235-236).
- Reference tables document supported X.509 signature/digest/canonicalization algorithms, SFTP
  ciphers/MAC/KEX/server-host-key algorithms, and TLS 1.2+ cipher suites (with SHA-1 cipher suites
  decommissioned) (p.233-241).

### Workday accounts

- Password rules are split into two sets: Maintain Password Rules (general) and Maintain Payment Card
  Industry Password Rules (PCI, stricter — e.g. Minimum Password Length ≥7, Maximum Password Age
  ≤90 days) (p.241, 249-251).
- Usernames are generated per Maintain User Name Rules (ordered rule groups referencing worker
  attributes); duplicates get a numeric suffix (2-1000) or, failing that, a random 10-character
  username (p.242-244).
- Edit Workday Account exposes per-account controls: Generate Random Password, Account Disabled
  (terminates all sessions immediately), Account Expiration Date, Session Timeout Minutes, Account
  Enabled for Data Masking, Reset Credentials (WebAuthn/FIDO2), MFA Exempt/Grace Period/Reset, OpenID
  Connect identifiers (p.244-246).
- Account lifecycle automation: Create Workday Account, Reset Workday Account (used for rehires and
  to let terminated workers retrieve tax documents), and Terminate User Account are all configurable
  BP service steps; ordering matters when multiple such steps coexist on one BP (p.246-256).
- Manage Workday Accounts locks/unlocks accounts in bulk; Manage Workday Maintenance Window can
  restrict/end all active sessions tenant-wide (excluding specified system accounts) for maintenance
  windows (p.255-257).
- External Accounts (candidates, students, suppliers) have separate lock/reset/password-rule
  workflows via Manage External Accounts, with their own Signons and Attempted Signons report
  variants per population (p.257-259).
- User Provisioning Workspace (UPW) centralizes authentication/sync for Workday-suite products
  (Evisort, Adaptive Planning, Strategic Sourcing) via provisioning groups tied to security groups,
  with a Preview Report flagging New/Not in Provisioning Group/Invalid sync statuses before Enable
  Sync (p.259-267).
- Unified Access Management (UAM) syncs Workday Action Groups/User Groups/Authorization Policies with
  Adaptive Planning permission sets — **once enabled, UAM cannot be disabled**, and non-Production
  testing must use an Impl tenant (Sandbox's weekly refresh wipes UAM policy changes) (p.267-273).

### Data privacy

- [[wiki/concepts/Data-masking]] masks sensitive field groups (Bank Account Number, Person Birth
  Place, Person Date of Birth, Person Global Identifier, Tax ID, Healthcare Information) tenant-wide
  by account, security group, or upload-date cutoff, via Manage Data Sensitivity + Enable/Disable
  Account Data Masking. Masking blocks the masked user from *updating* their own masked data too
  (p.273-275).
- [[wiki/concepts/Data-purging]] permanently and irreversibly deletes PII, organized into Purgeable
  Data Types (PDTs), optionally grouped into reusable Purge Plans, executed via Purge Privacy Data
  (ad hoc, ≤25,000 instances) or Mass Operation Management (scheduled, ≤50,000 instances). Workday
  only purges workers who are terminated (no active position/pending termination) with no outstanding
  payroll/compensation/benefits events; Retirees, Academic Affiliates, Students, open/frozen-job
  Candidates, and future hires are never purged by this mechanism (p.275-342).
- Country-specific absence-data purge waiting periods (from termination date): UK 6 years, France 5
  years, USA 3 years, Canada 7 years (p.340-341).
- Form I-9 purge rules are legally constrained: 2013+-revision I-9 data is optional to purge but only
  after the USCIS retention window (3 years after first day of employment or 1 year after
  termination, whichever is later); 2009-revision I-9 employee/document data purging is **not**
  optional and requires a Workday Support case before purging person data if you don't want to purge
  it (p.325-326).
- [[wiki/concepts/Data-scrambling]] irreversibly replaces sensitive data with fabricated values in
  **Implementation tenants only** (for training/testing), via Create Data Scramble Plan → Generate
  Data Scramble Values → Start Data Scramble. It is explicitly **not** anonymization and does not
  exempt the tenant from privacy-law obligations. Scramble plans should be created in Production so
  they survive tenant refreshes (p.344-351).

### Data security

- [[wiki/concepts/Workday-key-management-service]] (WD KMS) manages a per-customer key hierarchy —
  CKEK (root) → CWK → TKEK (per tenant) → TSEK (encrypts actual tenant data), plus CSEK for
  cross-tenant shared data — generated/stored via FIPS 140-2 Level 3 Hardware Security Modules (HSMs)
  per NIST 800-57 (p.351-353).
- [[wiki/concepts/Bring-your-own-key]] (BYOK) replaces the Workday-hosted CKEK with a customer-hosted
  BCKEK (+ DRBCKEK disaster-recovery backup) in the customer's own AWS KMS or GCP KMS, requiring two
  keys in two different cloud regions per Workday tenant pod. **BYOK applies to all WD-KMS-enabled
  tenants for a customer once deployed, with no revert path to Workday-issued keys**, and BCKEK/
  DRBCKEK keys must never be deleted (only disabled) or all tenant data/backups become permanently
  unrecoverable (p.354-357).

## Open questions

- The source's Troubleshooting: SAML topic lists several distinct scenarios that render identically
  as "Troubleshooting: SAML" in extracted text (a rendering/bullet artifact); the underlying PDF
  likely has distinct scenario titles not captured by text extraction. Same artifact appears for
  Troubleshooting: OAuth 2.0 Authorization/Token Endpoint Errors bullet lists.
- The exact ad hoc purge concurrency cap (25,000 instances, per Setup Considerations: Data Purging)
  vs. the Mass Operation Management cap (50,000 instances) aren't reconciled in the source — unclear
  if these are two different limits for two different execution paths or if one supersedes the other.
- It's unclear whether "Workday recommends against using the Initiator security group for
  notification routing" and similar soft recommendations are enforced anywhere in the product, or
  purely advisory.
- The Glossary (p.358-376) is confirmed to be a generic cross-product glossary with no
  authentication-specific terms (no SSO/MFA/IdP/SAML/X.509/PGP/ISU entries) — those terms are defined
  inline in the body chapters instead. Not treated as a gap, just a structural note for anyone
  expecting a security-specific glossary at the end.
- Whether Duo multifactor authentication's incompatibility with other MFA types (Authenticator App/
  Email OTP/SMS OTP) is a hard product limitation or configuration-time restriction isn't fully
  explained beyond "can't enable in combination."
