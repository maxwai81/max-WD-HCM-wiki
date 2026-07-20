---
title: Prism Analytics
type: entity
updated: 2026-07-18
sources: [[[wiki/sources/User-guide-workday-prism-analytics]], [[wiki/sources/Admin-guide-reporting-and-analytics]]]
tags: [hcm, prism, analytics, reporting]
---

# Prism Analytics

Workday's data-blending platform: it lets admins define **external, non-Workday data sources** (Redshift, S3, Azure Synapse/Blob, BigQuery, GCS, Salesforce, SFTP, Snowflake) as [[wiki/concepts/Prism-table|Prism tables]] or [[wiki/concepts/Prism-dataset|datasets]], then blend that data with native Workday data for combined analytics and reporting. This external-blending purpose is Prism's core distinction from ordinary custom reporting.

## Claims

- External connections are configured under "Managing Connections," which is purely about defining non-Workday data sources for ingestion via scheduled data change tasks (see [[wiki/sources/User-guide-workday-prism-analytics]]).
- Workday ships its own delivered analytic data sources (e.g. Peakon Employee Voice) built the same way — external data extracted, blended via Prism, loaded on a schedule.
- Prism data can be published as a securable [[wiki/entities/Prism-analytics|Prism data source]] and consumed downstream by [[wiki/entities/Discovery-boards|Discovery Boards]] and standard Workday reports.
- Has its own expression language (Prism Expression Language) with a regex reference (capturing groups, `REGEX()`/`REGEX_REPLACE()`, backreferences).

## Open questions

- Full page-by-page transcription of the ~278-page Prism guide wasn't done; the digest covers every section but not verbatim.
