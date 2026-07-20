---
title: "User Guide: Workday Discovery Boards"
type: source
updated: 2026-07-18
sources: ["[[raw/User-Guide-Workday-Discovery-Boards (1).pdf]]"]
tags: [hcm, user-guide, discovery-boards, analytics]
---

## Summary

Product summary/administrator guide (dated May 28, 2026; explicitly "not part of the Workday
Administrator Guide and is subject to further change") covering [[wiki/entities/Discovery-Boards]], a
self-service analytical tool for line-of-business users. It documents the end-to-end workflow — creating
a board, selecting/configuring a data source, building visualizations ("vizzes"), preparing a board for
viewers, and sharing insights — plus reference material on reporting limits and supported fields. Part of
the broader Workday Reporting & Analytics surface, related to [[wiki/entities/Prism-Analytics]] data
sources.

## Claims

- Discovery Boards is an analytical tool enabling low-barrier, self-service data analysis in an interactive
  UI; a discovery board is the workspace/canvas for creating and sharing visualizations, typically
  created from Workday Drive (p.4).
- The data analysis workflow has 5 phases (p.4-6): (1) create a discovery board as workspace, (2)
  select/configure a data source for a viz, (3) configure and modify the viz, (4) prepare the viz/board for
  viewers, (5) share insights and the board with others. Discovery Board Administrators have additional
  optional functions: curating data sources, curating field lists, and adding boards as Home page
  worklets (p.6-7).
- Vizzes can use Workday-delivered data sources, Prism data sources (if tenant is Prism-enabled), or
  Extend application data sources (business objects and business processes/event business objects)
  (p.4, p.15).
- Reporting limits (Reference: Reporting Limits, p.7-13) vary by report data source (RDS) type:
  Indexed RDS returns up to 3 million instances; Nonindexed RDS prefiltering up to 3 million;
  nonindexed RDS postfiltering+pregrouping up to 1 million (grouping only); nonindexed RDS
  postfiltering with indexed report fields up to 3 million.
- Prism data sources return up to 512 MB of data; indexed (non-Prism) data sources up to 2 GB. Reports
  using a Prism data source return up to 1 million rows in the background for Advanced, Matrix, Simple,
  and Transposed report types (p.8).
- Prism data source tables with more than 2,000,000,000 rows cannot be used in a discovery board viz
  or as a custom report worklet on a dashboard, but can still be used in a custom report run in browser
  or background (p.8).
- Financial modeled data source limits: journal line data duration up to 3 years rolling (current year
  plus 2 prior); max 15 optional dimensions; max 100,000 values per dimension; up to 1,000,000 cells
  returned per query response (p.8).
- Report processing limits: 30 minutes before displaying an error (20 seconds before Workday allows
  scheduling as background); 6 hours max for background/scheduled reports and web services (p.9).
- Discovery board viz query processing is limited to 45 seconds and 50 MB of returned viz data; errors
  display if either limit is exceeded (p.9).
- Per-viz-type reporting limits (p.9-13) include: Area/Bar/Line/Chart — 100 x-axis values, 250 color
  groupings per x-axis value plus "Other", 40 million cells; Donut Chart — 250 color groupings plus
  "Other"; Heatmap — 100 x-axis values plus 100 y-axis values, both plus "Other"; Pivot Table — 50,000
  data rows, 12,000 row groupings, 250 column attribute groupings, 40 million cells; Scatterplot — 250
  color groupings plus "Other"; Table — 50,000 data rows. Filtering on a field with more than 5,000
  values returns up to 5,000 distinct values in the Filter panel.
- Scheduled report bursting: up to 200 report groups using an Excel template, or 2,500 report groups
  not using an Excel template (e.g., PDF or non-template XLS) (p.10).
- Vizzes (visualizations) are graphical/textual representations of fields from a single data source; each
  discovery board sheet can display up to 10 vizzes, which can be "related" (same data source and
  filter) or "unrelated" (p.18).
- Visualization types (p.18-20): Chart (Matrix-report-compatible; mark types Bar/Point/Line/Area/Auto),
  Donut Chart (Matrix-report-compatible), Pivot Table (Matrix-report-compatible), Table
  (Advanced-report-compatible), Area Chart, Bar Chart, Heatmap, KPI Chart, Line Chart, Scatterplot,
  Waterfall. Only Chart, Donut Chart, Pivot Table, and Table vizzes can be exported to custom reports.
- Fields serve one of two roles: attribute (dimension — qualitative, categorizes/groups data) or
  summarization (measure — numeric aggregation such as SUM, AVG, MEDIAN, PERCENTILE,
  COUNT_DISTINCT) (p.22-23). Supported aggregate functions depend on field type: Numeric/Currency
  support AVG/MAX/MIN/SUM everywhere, plus MEDIAN and PERCENTILE (5/10/25/50/75/90/95/97/98/99)
  on Workday-delivered data sources; Instance/Text support COUNT_DISTINCT.
- Building a viz is conceptually a query against the data source (SELECT attributes/summarizations FROM
  data source WHERE viz filters GROUP BY attributes ORDER BY sort options LIMIT limit options); live
  updates can be disabled via "Automatically Update" for performance on data-heavy boards (p.24).
- Discovery Board Controls let viewers apply lightweight filtering: a control is created via "Create
  Control and Link" from a prompt or filter menu, and controls can be created for any prompt or for
  filters using operators that accept values (not for "is empty"/"is not empty") (p.25-26).
- Sharing a discovery board requires being the owner or having Can Edit permission (if the owner
  allows editors to share); sharing with a security group requires tenant-level Configure Group Sharing
  in Drive, and the board/data sources must be shareable with that group (p.26-27).
- Discovery Board Security is contextual: viewing requires permission on at least one data source used
  in the board; Can Edit shows a placeholder for every viz (data only if permitted) and shows every
  sheet; Can View hides vizzes/sheets the user lacks data source permission for (p.27-28).
- Workday-delivered discovery boards can be copied via the Delivered Discovery Boards report and
  customized; changes Workday makes to the originals do not propagate to copies (p.28).
- Creating a discovery board requires the "Discovery Boards: Create" and "Drive" security domains; new
  boards start with 1 empty visualization (p.29).
- Discovery board administrators can curate: data sources shown in the Data Source panel, and field
  lists (data source fields, Drill By fields, Show Details fields) via the Maintain Field Lists for Reporting
  report (p.33-36). Boards can also be set up as Home page worklets (p.36-37), requiring "Discovery
  Boards: Set Up Discovery Board as a Worklet" domain and People Experience Home page
  customization enabled.
- Supported/unsupported fields (p.37-38): tenant-wide calculated fields using many listed functions
  (Arithmetic Calculation, Lookup Hierarchy, Lookup Date Rollup, etc.) are supported; unsupported are
  fields on the Global business object and field types DateTime, DateTimeZone, Rich Text, and Time.
- Visualizations can be modified extensively: mark size, color grouping/palette, highlighting
  (conditional formatting on Boolean/Date/Number/Text), field display names, sort order, axis display
  names, data labels, reference lines, KPI comparison measures and indicator rules, Waterfall options
  (hide start value/total, limit, display names), and Donut Chart angle options (p.39-51).
- Viz filters apply to a single viz; sheet filters apply to all vizzes on a sheet sharing the same data
  source and filter; up to 4 levels of nested filter groups are supported; lookup date rollup calculated
  fields are not supported in sheet/viz filters (p.52-56).
- Data can be limited to Top N values per drop zone (varies by viz type/zone, e.g., Donut Chart Color
  defaults to 20), with a "Sum Remaining Values" option to roll up the rest into "Other" (not supported
  in Pivot Table) (p.55-56).
- Vizzes can be exported as a custom report (Chart, Donut Chart, Pivot Table, Table only) or downloaded
  as CSV (Pivot Table/Table types) or PNG (all other types) (p.57-58). Custom report sharing defaults to
  "Don't share report definition"; color overrides are not exported for Chart/Donut Chart.

## Open questions

- The document is explicitly marked "not part of the Workday Administrator Guide and is subject to
  further change" — treat viz-type limits and options as directional, not contractually guaranteed.
- Several referenced companion materials ("The Next Level" quick sheets, What's New posts, specific
  authentication policy .dita link on p.58) are not included in this PDF and would need separate
  ingestion to resolve fully.
- Not clear whether reporting limits listed here (e.g., 3 million/1 million instance caps) match or diverge
  from limits documented elsewhere in this vault for standard Workday Report Writer — worth
  cross-checking if/when a general Reporting & Analytics source is ingested.
