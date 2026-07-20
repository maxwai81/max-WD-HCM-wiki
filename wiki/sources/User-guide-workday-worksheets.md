---
title: "User Guide: Workday Worksheets"
type: source
updated: 2026-07-18
sources: ["[[raw/User-Guide-Workday-Worksheets.pdf]]"]
tags: [hcm, user-guide, worksheets]
---

## Summary

Workday Worksheets is a browser-based, collaborative spreadsheet component of Workday, accessed via
[[wiki/sources/User-guide-workday-drive|Drive]] (web) or the Drive worklet (mobile, view-only). It supports
most standard Excel/Google Sheets functions plus a large set of Worksheets-unique functions, and its
signature capability is **Live Data**: workbooks that stay in sync with secure, permissioned Workday report
data (advanced/matrix/composite reports only), refreshed manually or on a schedule. The raw source
(368 pages, dated May 28, 2026, explicitly marked as *not* part of the Administrator Guide and "subject to
further change") covers, in order: getting-started concepts (workbook creation, external/cross-workbook
references, conditional formatting, protected ranges/defined names, upload/download, search, visual
cues), calculations (formulas, array formulas, Formula Writer/Explainer GenAI features, calculation modes,
Goal Seek, locale/dates, circular references), collaboration (sharing, versions, comments), live Workday
data (structured references, global prompts, editing/refreshing live data, single/multi-instance values),
workbook templates, data analysis (filters, subtotals/grouping, pivot tables), and a full Worksheets
function reference (categories, formula errors, rounding, measurement units, and an alphabetical A-Z
listing of roughly 400 functions spanning pages 132-368).

This page summarizes claims and structure; it deliberately does not restate the full A-Z function syntax
reference verbatim (see raw source for exact function signatures) but does call out functions with
materially unique or HCM-relevant behavior.

## Claims

### Getting started / workbooks

- A **workbook** is the core spreadsheet container. It can be created blank, uploaded/converted from
  Excel/CSV/HTML, exported statically from a Workday grid ("Export to Worksheets" - static, no
  multi-instance values), inserted as **Live Data** from a Workday report via the Data Wizard, or created
  automatically from a custom composite report's own "Create Workbook" button.
- **External (cross-workbook) references**: a *consumer* workbook can reference cells/ranges in a
  *producer* workbook using `=[WorkdayID]SheetName!A1` syntax; requires Can Edit on the consumer and
  Can View+ on the producer. Limits: max 10,000 consumer workbooks per producer; max 25 producers
  feeding one consumer. Updates require clicking the External References icon (same effect as
  Recalculate All, up to ~2 min lag) or a scheduled live data refresh; deleting a sheet or renaming a
  structured-reference table/column in the producer does **not** auto-propagate to the consumer.
- **Conditional formatting** supports Classic (single color) and Color Scale (gradient) rules with a
  "Stop if true" short-circuit option; data bars/icon sets are not supported (lost on Excel upload).
- **Protected ranges** (owner-only) block edits from all collaborators including editors, but a **live data
  refresh always overwrites protected content anyway** - protection is not a safeguard against refresh.
- **Defined names** (4-255 chars, unique per workbook) support formulas/constants/non-contiguous
  ranges; combined with `ARRAYAREA` they can auto-update with live data. Deleting/renaming breaks
  dependent formulas and any Slides links (Slides ties to an internal ID, not the name).
- **Upload/download**: uploads convert XLS/XLSX/CSV/HTML; pivot tables, charts/images, and VBA
  macros are **not preserved** on upload; unsupported Excel functions get an `_XLFN.` prefix. Downloads
  to XLSX/PDF/CSV/TSV/HTML/WXF never preserve comments, protected ranges, or filters; live data /
  report connections are lost on Excel download (use WXF to preserve live data, admin/Support use only).
- **Workbook limits**: 20 million cells or 512 MB overall (whichever is less); 512 sheets; 16,384 columns;
  1,048,576 rows; ~32,767 chars/cell; static-value report inserts capped at 5 million cells; pivot table
  results capped at 1,000,000 data points; chart data points capped at 100,000; advanced reports time
  out at 30 minutes when run via the Data Wizard or `SELECT`.

### Calculations

- Formulas support scalar, **constrained array** (fixed output range, `Ctrl+Shift+Enter`), and
  **unconstrained array** (dynamically sized output, `Ctrl+Alt+Enter`) submission modes; live data and
  pivot tables are inherently unconstrained arrays.
- **Formula Writer and Explainer** (GenAI features, added ~Sept 2024) generate a formula from a
  natural-language description, or explain an existing formula in plain language; requires
  tenant-level GenAI enablement and Edit access; can't target a Live Data area directly.
- **Automatic vs. manual recalculation**: volatile functions (`NOW`, `TODAY`, `RAND`, `INDIRECT`,
  `OFFSET`, etc.) recalc on any cell change in Automatic mode; `ONCE()` freezes a formula so it never
  auto-recalculates. Manual mode never auto-recalculates, even volatile functions, until `Data >
  Recalculate` / `Recalculate All` is run explicitly.
- **Circular references** are strongly discouraged (especially with live data) and require explicitly
  enabling Iterative Calculation (max 100 iterations, default max-change 0.001) to resolve intentionally.
- Performance levers (see FAQ: Workbook Performance): prefer unconstrained array formulas over
  repeated per-cell formulas; use the indexed **WD.* lookup functions** (`WD.VLOOKUP`, `WD.MVLOOKUP`,
  `WD.SUMIF(S)`, `WD.COUNTIF(S)`, `WD.AVERAGEIF(S)`, `WD.MAXIF(S)`, `WD.MINIF(S)`), which cache a
  b-tree index for repeated lookups on the same range; wrap volatile functions in `ONCE()`; use absolute
  references to minimize redundant index rebuilding.

### Collaboration and security

- Sharing is **workbook-level only** (not per-sheet/range); permission levels are Can View, Can
  Comment, Can Edit, Owner, with several actions (share, copy, download/print) gated by owner-selected
  sub-options ("Commenters and viewers can copy...", "Editors can share").
- **Hiding content is never a security mechanism** - Can View users can reveal hidden data via external
  references or by copying/downloading if that's enabled. This point recurs across multiple sections of
  the source (a strong, repeated claim).
- Live-data sharing security: shared users initially see the sharer's own data view; the **first user to
  refresh live data narrows what everyone sees to that refresher's own security scope**, until the owner
  runs Refresh All Live Data (or a schedule fires), which restores the owner's view for everyone.
- To guarantee each recipient only ever sees their own permitted data, distribute a **Workbook
  Template** instead of sharing a live workbook directly - each recipient who runs the template gets a
  freshly generated workbook scoped to their own report/data access.
- **Comments**: workbook-level or cell-specific; for custom composite report live data, comments stay
  anchored to the *value* (not a fixed cell) across refreshes; supports a Markdown subset and
  `@mention` notifications.

### Live Workday data

- Only **advanced, matrix, or composite** reports can be inserted (not Simple/Standard/Xpresso); the
  report must be enabled for Worksheets (and, for advanced reports, also enabled as a web service).
- **Structured references** (`TableName[Column Name]`) act like Excel Table references against a live
  data area, auto-resizing on refresh; they differ from Defined Names in that they only work on
  advanced-report live data and aren't usable in Slides presentations.
- **Global prompts**: one live data area can be designated the "source report," and its prompt values
  propagate to all other live data areas in the workbook on refresh, avoiding per-area prompt
  management.
- **Refreshing** live data resets manual formatting (bold, colors) but preserves the Data Wizard's Order
  By sort; it recalculates volatile/dependent formulas and, notably, **overwrites protected ranges** too.
- **Single- vs. multi-instance field values**: multi-instance support requires re-running the Data Wizard
  with "Enable Multi-Instance Values" into a *new* area - older live data (pre-Dec-2019-equivalent
  behavior) only shows the first value. Equality/sort/filter/pivot/chart semantics for instance values
  have several specific, sometimes counterintuitive rules (see raw source p81-83 for the full comparison
  table).
- **`WD.NOTES`** (added March 2026) recovers Note-column rows that became "orphaned" when a
  report's output changed (refresh failure, prompt change, or data change hid previously-noted rows) -
  a direct mitigation for the data-loss risk called out under Editing Live Data Columns.

### Workbook templates

- Templates preserve the Workday security model at distribution scale: converting a workbook to a
  template clears its live-data schedule (templates can't have their own schedule), and each recipient's
  generated workbook reflects **their own** report/data permissions, not the template author's.
- Note-column data and scheduled refreshes are **not** carried into the converted template; protected
  range ownership transfers to each recipient.

### Data analysis

- **Filters**: Public (same view for everyone), Private (personal, always re-filters the full dataset even
  under an existing public filter), and Shared (collaborative, editable by others) - filters are explicitly
  **never a security mechanism**. `SUBTOTAL`/`AGGREGATE` formulas ignore active filters and compute
  over the full underlying range regardless of what's currently hidden by a filter.
- **Pivot tables**: capped at 1,000,000 data points; fail to calculate across mixed-currency ranges
  (only `COUNTA` remains valid); depend on the *original* report column names for live-data-sourced
  pivots.
- Core **data-shaping unique functions**: `SELECT` (SQL-like, up to 5M rows, 30-min timeout, dates as
  serial numbers not auto-parsed strings), `GROUPBY`/`WD.GROUPBY`/`MS.GROUPBY` (pivot-like
  aggregation as a formula), `PIVOTBY`/`WD.PIVOTBY`, `MVLOOKUP`/`MHLOOKUP`/`WD.MVLOOKUP`/
  `WD.VLOOKUP` (multi-match, b-tree-indexed lookup family recommended over VLOOKUP/HLOOKUP),
  `DISTINCTROWS`/`DISTINCTROWS2`, `MATCHCOMPOSITE`, `MATCHEXACT`, `CAPPEDVALUES` (401(k)/ESPP/
  tax-cap payroll modeling), `FORECAST.WD.SEASONAL`, and the Excel-compatibility additions from
  October 2025 (`LAMBDA`, `MAP`, `REDUCE`, `SCAN`, `BYCOL`, `BYROW`, `MAKEARRAY`, `LET`,
  `TRIMRANGE`, `PERCENTOF`, `VALUETOTEXT`, `ARRAYTOTEXT`, `ISOMITTED`, `REGEXTEST`,
  `MS.REGEXEXTRACT`/`REPLACE`/`TEST`).

### Function reference structure

- The function library is organized into Array, Date, Engineering, Financial, Information, List, Logical,
  Lookup, Math, Matrix, Miscellaneous, Operator, Statistical, Table, and Text categories (~400 functions
  total), plus a dedicated ~90-function "Worksheets-Unique Functions" cross-reference.
- Formula errors follow largely Excel-familiar codes (`#DIV/0!`, `#N/A!`, `#NAME!`, `#VALUE!`, etc.), plus
  Worksheets-specific ones: `#GETTING_DATA!` (transient, not a real error), `#SPILL!` (often caused by a
  stray leftover space character in a "cleared" cell), and a currency-mixing flavor of `#NUM!` in pivot
  tables.
- Rounding functions (`EVEN`/`ODD`/`INT`, `ROUND`/`ROUNDUP`/`ROUNDDOWN`/`TRUNC`,
  `CEILING`/`CEILING.MATH`/`CEILING.PRECISE`, `FLOOR`/`FLOOR.MATH`/`FLOOR.PRECISE`, `MROUND`)
  have documented but non-obvious sign-dependent behavior for negative numbers and negative
  Multiples of Significance.
- Measurement-unit abbreviations (weight, distance, time, energy, temperature, volume, area,
  information, speed) and a "Persons" unit category (`person`, `emp`, `hc`, `head` - headcount, an
  HCM-specific unit) plus ~180 currency codes are documented for use with `CONVERT`, `SETUNITS`,
  `UNITS`, and unit-aware `SUM`/`AVERAGE`/`MIN`/`MAX`.

## Open questions

- The raw source's cover page states it is "not part of the Workday Administrator Guide and is subject
  to further change" - unclear how much of this content (especially newer GenAI/Formula Writer and
  the Oct-2025/Mar-2026 function additions) is stable vs. preview/in-flux at the snapshot date.
  [[wiki/sources/Admin-guide-workday-ai|Admin Guide: Workday AI]] may have complementary
  governance detail on the "Enable Worksheets GenAI Features" tenant setting that this user guide only
  mentions in passing.
- Exact behavior of `WD.LIVEDATA`'s metadata option codes (0-4, 10-29, 100-104) is only partially
  captured in scratch notes; consult the raw PDF (p347-351) directly if a specific option code's meaning
  is needed.
- The full A-Z function syntax reference (pages 132-368) was scanned via targeted extraction of
  functions with unique/notable behavior rather than read exhaustively line-by-line; routine
  Excel-compatible functions (e.g. most Math/Statistical/Text/Financial functions) are not individually
  verified against this wiki page and should be looked up directly in the raw PDF when exact argument
  order/behavior matters.
- Relationship to [[wiki/sources/User-guide-workday-prism-analytics|Prism Analytics]] and Report
  Writer/OfficeConnect (per the Reporting-tools comparison table referenced in this source, p17-21 of
  the Reporting and Analytics book) is noted but not deeply cross-referenced here - a synthesis page
  comparing Workday's four reporting/analysis surfaces (Report Writer, OfficeConnect, Discovery
  Boards, Worksheets) could be valuable future work.

## Related concepts and entities

This source introduces or heavily uses the following recurring terms, which do not yet have dedicated
concept/entity pages in this vault (candidates for future stubs):
[[wiki/entities/Workday-Worksheets]], [[wiki/concepts/Live-data-in-worksheets]],
[[wiki/concepts/Structured-references]], [[wiki/concepts/External-references-worksheets]],
[[wiki/concepts/Workbook-templates]], [[wiki/concepts/Data-wizard]],
[[wiki/concepts/SELECT-function-worksheets]]. Related existing source pages:
[[wiki/sources/User-guide-workday-drive]] (sharing/permission model that Worksheets inherits),
[[wiki/sources/User-guide-workday-slides]] (linked-data consumer of Worksheets defined
names/pivot tables), [[wiki/sources/User-guide-workday-prism-analytics]] (adjacent analytics surface).
