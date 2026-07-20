---
title: "Admin Guide: Reporting and Analytics"
type: source
updated: 2026-07-18
sources: ["[[raw/Admin-Guide-Reporting-and-Analytics (1).pdf]]"]
tags: [hcm, admin-guide, reporting]
---

## Summary

This is Workday's "Reporting and Analytics" book (Product Summary dated May 28, 2026; 1068 pages), covering the full analytics/reporting product surface: Custom Reports and Analytics (Report Writer), Workday Report Designer (BIRT-based business form layouts), Discovery Boards, Prism Analytics, People Analytics, Worksheets, Slides, and Reporting on Modeled Data Sources (OfficeConnect for Financial Management), plus a general Workday glossary. It is written as admin/config documentation (Setup Considerations, Steps, Concepts, Reference tables, Examples) rather than end-user how-to, and is the canonical source for report types, data source mechanics, security domains, performance/limits, Prism data pipelines, and the People Analytics/VIBE Index scoring model.

Scope note: this source is broad and reference-heavy; this page organizes claims by book section and favors durable configuration facts, limits, and mechanics over step-by-step task instructions (raw source has full step lists if needed).

## Claims

### Workday Reporting Concepts (core)
- Custom reports extend beyond Workday-delivered standard reports; report owners can Edit/Delete/Run/Share/Test; ownership is transferable via Transfer Ownership of Custom Reports (existing shares persist through transfer).
- Report types: Advanced, Composite, Matrix, nBox, Search, Simple, Transposed, Trending — each with distinct capabilities and composite-subreport eligibility rules (see [[wiki/concepts/Custom-report-types]]).
- Reporting tools compared: Report Writer (original tool, broadest RDS/field/calc-field/scheduling/RaaS support), OfficeConnect (Excel add-in for Financials/Planning modeled data, no calculated fields, no scheduling/RaaS), Discovery Boards (ad hoc visual analysis, most indexed RDSs + Prism), Worksheets (spreadsheet with live secure data, but security only enforced at refresh time — after that all workbook viewers see the same data regardless of their own access, mitigated via Workbook Templates).
- Distribution method tradeoffs: Worklets (home-page snapshots, risk of Home-page clutter), Discovery Boards (flexible/real-time but not mobile, max ~15 sheets/board recommended), Dashboards (mobile-capable, max 6 tabs × 6 worklets, 30-sec render timeout), Scheduled Reports (static output, loses interactivity, sharing = viewers see data "as yourself" regardless of their own security), Worksheets Templates (Advanced/Matrix/Composite only, respects generating user's security at generation time), Slides (narrative-only, independent of viewer's security — **Workday is retiring Slides on 2026-10-16 with no replacement**).
- Business objects/data sources: a business object has Instances (rows) and Fields (columns); Report Data Sources (RDS) each have one Primary Business Object (PBO); multiple RDSs can share a PBO. Indexed RDSs/fields speed up aggregation, faceted filtering, and large-volume performance but can't support historical effective dates (current-moment only) and refresh on a delay (e.g., weekly nonprod / nightly-or-Monday prod for Trended Workers RDS).
- Key exploration reports: Data Sources report (find a starting RDS), Business Object Details report (map field/RBO/data-source relationships — "To side" = downstream/outbound for building reports, "From side" = upstream/inbound for impact analysis), Report Fields report (field catalog), Report Fields and Values report (live instance data).
- Trended Workers RDS: indexed, up to 72 months of workforce activity/headcount/snapshot data; configured via Maintain Trended Workers task; maintenance tasks include Create/Update/Fix/Purge Worker Trending Data.

### Custom report configuration mechanics
- Filter operators differ by field type (Text/Currency-Numeric/Date/Boolean/Instance-Multi-Instance) — see [[wiki/concepts/Filter-operators]]; subset/superset semantics for instance fields have specific truth-table behavior around blank values.
- Analytic Indicators, Prompt Sets, Global Fields, Logical Sort Order, and ICU-collation-based Report Sorting Behavior are all documented mechanisms with edge cases (e.g., logical sort orders months chronologically not alphabetically; ICU collation treats spaces/special characters with precedence rules that vary by locale).
- Matrix Reports (pivot-table-like), Composite Reports (combine Advanced/Matrix/Trending subreports via control field/data/lookup-data columns and rows, calculation expressions with functions Difference/Divide/Multiply/PercentIncrease/PercentRemaining/Sum/SumRange), Trending Reports (time-period-based), Transposed Reports (rows↔columns, max 100 transposed rows), Search Reports (indexed-only, facet-filterable), and nBox Reports (2D instance-count matrix, indexed-only) each have distinct setup UIs and constraints — see [[wiki/concepts/Matrix-reports]] and [[wiki/concepts/Composite-reports]].
- Dynamic Control Fields for Accounting Worktags let one composite report definition serve multiple worktag-type combinations at runtime (Financials-specific feature living in this reporting book).
- Report performance: indexed data sources/fields, smallest-possible RDS, minimal calculated fields, most-restrictive-filter-first ordering, and avoiding effective-dated queries on indexed RDSs are the primary performance levers (see [[wiki/concepts/Report-performance-logs]]).

### Reporting Limits (Reference: Reporting Limits — appears twice verbatim in the source, once under Custom Reports and once under Discovery Boards)
- Data source instance caps: Indexed RDS pre/post-filter = 3M; Nonindexed RDS prefilter = 3M; postfilter+pregrouping = 1M; postfilter w/ indexed fields = 3M.
- Prism data source: up to 1M rows (background Advanced/Matrix/Simple/Transposed reports), 512MB max; non-Prism indexed data source max 2GB; Prism table >2 billion rows can't be used in a Discovery Board viz or dashboard worklet.
- Processing time: 30 min for interactive reports (error after; can background after 20 sec); 6 hr for background/scheduled/web-service reports.
- Discovery Board viz: 45-sec query timeout, 50MB max returned data; per-viz-type row/column/cell caps (e.g., Pivot Table 50,000 rows/12,000 row groupings/40M cells).
- Scheduled report groups: burst up to 200 (w/ Excel template) or 2,500 (without) reports; row-count-based auto format fallback (>1M rows forces CSV, up to 15GB).
- Report Designer browser display: 1M cells (multi-instance columns, composite/matrix/trending), 50,000 top-level rows.
- Excel export (2007+): 16,384 columns, 1,048,576 rows.
- Mobile: no composite report/custom dashboard creation, no dual-axis/combination charts, no conditional formatting on composite reports, several report types unsupported (calendars, multi-tab XpressO).

### Reports as a Service (RaaS) and WQL
- Advanced/Search reports can be enabled as web services with output formats CSV/GData/JSON/RSS/Simple XML/Workday XML; RaaS namespace format `urn:com.workday.report/Report_Name` persists across rename/ownership changes.
- Workday Query Language (WQL): SQL-like syntax over data sources/fields (not reports); supports GROUP BY and pagination (10,000-row page cache, `limit`/`offset` params) that RaaS does not; RaaS supports percentile aggregation, Global business object fields, and persisted/auditable report definitions that WQL does not. Max 1,000,000 rows per WQL query; 30-min timeout (tenanted host) / 5-min (WCP Gateway) vs RaaS's 6-hr (tenanted) / 5-min (WCP).
- WQL clauses: PARAMETERS, SELECT (no `SELECT *`), FROM (supports `effectiveAsOfDate`/`entryMoment` for standard sources only), WHERE, WHERE ON (must precede WHERE; filters related-business-object fields referenced via `{}` in SELECT), ORDER BY (alphabetical only, not logical), GROUP BY (can't group by aggregated/currency/multi-instance fields), HAVING, LIMIT.

### Workday Report Designer / Business Form Layouts
- Report Designer is a separate Eclipse/BIRT-based tool bundled with Workday Studio ([[wiki/entities/BIRT]], [[wiki/entities/Workday-studio]]); designs against a single Advanced report enabled as a web service; produces "business form layouts" (.rptdesign) attachable to custom reports for PDF output with custom formatting, translation (.properties resource files), charts (PNG/JPG/BMP only — SVG doesn't render server-side), and barcodes.
- Recommended pattern: do all data logic in the Custom Report Writer; use Report Designer only for layout, to keep the two in sync.

### Discovery Boards
- Self-service visual analysis tool; a "viz" analyzes one data source via drop-zone-based field placement (Attribute/Dimension fields vs Summarization/Measure fields — see [[wiki/concepts/Viz-fields]]); viz types include Chart, Donut Chart, Pivot Table, Table (all exportable to custom reports as Matrix/Advanced reports) and Area/Bar/Heatmap/KPI/Line/Scatterplot/Waterfall (not exportable).
- Security is contextual per-viz/per-data-source; Edit mode shows placeholders for inaccessible vizzes, View mode hides them entirely.
- 5-phase workflow: Create board → Select/configure viz data source → Configure/modify viz → Prepare for viewers (Controls, up to 10 vizzes/sheet) → Share insights (see [[wiki/concepts/Discovery-board-workflow]]).

### Prism Analytics
- Data management workflow: Create Tables/Data Change Tasks (bring in data) → Create Derived Datasets (transform via stages: Explode, Filter, Group By, Join, Manage Fields, Union, Unpivot, Validation) → Apply Security (Data Catalog objects have NO security by default, even for Workday-sourced data — a key gotcha) → Make Available for Analysis (Enable for Analysis on a table / Publish a dataset creates a "Prism data source") → Analyze/Visualize.
- Tables (schema-on-write, exact row counts known, recommended over) vs Base Datasets (schema-on-read, row count unknown, single source type) — Workday explicitly recommends Tables for new ingestion. See [[wiki/concepts/Prism-table]] and [[wiki/concepts/Prism-dataset]].
- NULL handling: Prism data sources/reports/discovery boards have no NULL concept — Workday substitutes type-specific defaults (0, False, blank) at publish/enable time; NULL propagates through arithmetic/comparisons per SQL semantics within the pipeline itself.
- Security model: Data Catalog editing is largely unconstrained (any viewer/editor sees all fields/example data); the Prism data source itself is separately secured via Edit Prism Data Source Security using security domains + "securing entities" (role-enabled Instance/Multi-Instance fields like Cost Center or Supervisory Organization) for row/field-value-level access. Falls back to "Prism: Default to Dataset Access" domain (contextual access mirroring underlying table/dataset access) if unconfigured.
- Sharing uses table-/dataset-specific Workday roles (Owner/Editor/Viewer/Schema Editor, etc.) plus "Relax Sharing Rules" (lets downstream sharing bypass the full upstream permission chain) and "Prevent Relax Sharing on Derived Datasets" (blocks that downstream, overriding it).
- Prism Expression Language: full function catalog (Conversion, Date, Informational, Instance, Logical, Math, Text, URL, Window functions) plus arithmetic/comparison/logical operators and Java-based regular expressions — see [[wiki/concepts/Prism-expression-language]].
- Analytic Dimensions convert externally-sourced Text-field dimension data into Instance fields (via an Analytic Dimension Business Object + Instance Mapping stage) so it can be grouped/filtered/prompted like native Workday data — max 10,000 dimension values, 6 hierarchy levels per business object.
- Data Change Tasks (DCTs) support many external connectors (Amazon Redshift/S3, Azure Synapse/Blob, BigQuery, Google Cloud Storage, Salesforce, SFTP, Snowflake, Workday Report) with Insert/Truncate and Insert/Delete/Update/Upsert operations.
- Peakon Employee Voice is an installable "analytic data source" providing sensitive engagement/D&I survey data; Workday recommends restricting initial access to highly privileged users.

### People Analytics
- AI-driven "augmented analytics" surfacing KPIs and Focus Insights via the "Storyteller" engine, across topics: VIBE Index (+ Employee Sentiment), Diversity and Inclusion, Organization Composition, Retention and Attrition, Hiring (Recruiting customers only), Talent and Performance, Skills (HCM SKU only, Skills Cloud-powered).
- Requires ≥4 months of transactional worker data (up to 36 loadable); Storyteller compares current performance to historical snapshots or to a "closest" comparison group in the org hierarchy; automatically filters out insights for populations ≤5 people.
- Data Quality module runs automatically on install/reinstall (Cardinality, Cross Pipeline, Duplicates, Illogical/Invalid/Missing Values, Multiple Hierarchies, Population, Skill Category checks) with Critical/Major/Moderate severities.
- Security: Row Level (constrained by a hierarchy) + Field Level (Standard = hide entirely, or Threshold = show aggregated data above a minimum population) — see [[wiki/concepts/People-analytics-data-quality]].
- VIBE Index (Value, Inclusion, Belonging, Equity): scores organizations 0-5 across a 3-stage Maturity Model (Commit/Drive/Thrive) using Outcome Scores (Attrition, Belonging, Hires, Leadership, Promotions) and Group Scores per "intersection" (a 1-2 field combination like Gender×Ethnicity, minimum 10 workers per value); Attrition is scored inversely (high attrition = below parity, unlike the other 4 metrics). See [[wiki/concepts/Vibe-index]].
- Extensive metric catalog (~60 named metrics like Attrition Rate variants, Compa-Ratio, Span of Control, Time to Fill/Hire) each with a defined Metric Type (Average/Ratio/Events Over Time/Rate/Count), formula, and comparison points — see [[wiki/concepts/People-analytics-metrics]].

### Worksheets
- Live Data (1-way sync from a Workday report, non-editable in the workbook) vs Static Values (one-time snapshot, editable, 5M-cell cap). Live data areas behave like Excel Tables with "structured references" (table+column-name syntax, auto-updating on refresh — Advanced reports only).
- External (cross-workbook) references: Producer/Consumer model, up to 10,000 consumers per producer and 25 producers per consumer; sync via a manual icon click (= Recalculate All), auto-on-open, or chained scheduled refreshes.
- Source reports for live data must be Advanced/Matrix/Composite, "Enable for Worksheets" (+ Web Service for Advanced), with restricted field-type support (no Currency/DateTimeZone/Time).
- Extensive Worksheets-unique function library layered on standard spreadsheet functions (GROUPBY, MVLOOKUP/MHLOOKUP, indexed WD.* lookup/aggregate functions, SELECT [SQL-like], instance-handling functions) — see [[wiki/concepts/Worksheets-limits]].
- Workbook limits: 20M cells/512MB overall; 5M cells for static-value inserts; 512 sheets; 16,384 columns; 1,048,576 rows.
- Security nuance: sharing a workbook shows all viewers the same data until someone refreshes live data, after which everyone sees data scoped to the refreshing user's security — a notable "blast radius" behavior. Hiding content is not a security boundary.

### Slides
- **Workday will retire Slides on 2026-10-16 with no replacement** — users should download existing presentations as PDF/PPT before then.
- Links to Worksheets defined names (not dynamic references) or exports from People Analytics; up to 100 slides/presentation, 50 tiles/slide, 500 linked data items across 20 workbooks.

### Reporting on Modeled Data Sources (OfficeConnect)
- A "modeled data source" is a curated, tenant-specific reporting data source distinct from standard RDSs, built via a "reporting data model" (up to 3 per tenant). The Financial Reporting Data Model is Workday's delivered example, powering OfficeConnect — a Windows-only Excel add-in for near-real-time Workday Financials reporting.
- OfficeConnect vs Report Writer differences: OfficeConnect retains full numeric precision internally (rounds only at display, vs Report Writer rounding per journal line), uses precedence-based filtering (cell overrides row) rather than additive filtering, supports intercompany/NCI elimination (not interworktag), and doesn't auto-calculate current-year retained earnings.
- Prism data sources (e.g., Accounting Center Journals) can be mapped into the reporting model via Required/Optional/Custom field mappings, then attached to a Version, Dimensions, and Show Details config — see [[wiki/concepts/Modeled-data-source]] and [[wiki/entities/OfficeConnect]].

### Glossary
- The book ends with a general, cross-module Workday glossary (largely shared across Workday admin guides, not Reporting-specific) — reporting-relevant entries include Business Object, Data Source, Domain, Domain Security Policy, Functional Area, Custom Report, Contextual Custom Report, and Dashboard (landing pages).

## Open questions

- The document shows two apparently conflicting figures for People Analytics "Year-over-year analysis" data-history requirements: "≥14 months" (Requirements and Considerations section) vs "≥13 months" (Setup Considerations section elsewhere in the same book) — likely a documentation inconsistency rather than a real product distinction; worth confirming against current Workday Community docs if precision matters.
- The Reporting Limits reference table appears verbatim in two places (once under Custom Reports/Report Performance, once under Discovery Boards) — treated as one canonical set of limits here, but if Discovery-Board-specific limits diverge from general reporting limits in a future doc revision, this page would need a `## Contradictions` note.
- Many procedural "Steps:" task walkthroughs (e.g., detailed Data Wizard clicks, Prism connection creation forms) were intentionally summarized at the conceptual/constraint level rather than reproduced blow-by-blow; consult the raw PDF directly for exact UI navigation if a specific task needs to be performed.
- The Worksheets and Prism Expression Language function catalogs are large (hundreds of functions) and were captured at the category/purpose level rather than per-function syntax; the raw PDF (or in-product Functions Library) is authoritative for exact function signatures.
- Given the 2026-10-16 Slides retirement note in the source, any existing wiki content referencing Slides as an ongoing product surface should eventually be flagged as deprecated once that date passes.
