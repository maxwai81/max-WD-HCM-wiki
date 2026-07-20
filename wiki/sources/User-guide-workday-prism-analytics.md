---
title: "User Guide: Workday Prism Analytics"
type: source
updated: 2026-07-18
sources: ["[[raw/User-Guide-Workday-Prism-Analytics (1).pdf]]"]
tags: [hcm, user-guide, prism, analytics]
---

## Summary

**Correction (2026-07-18):** an earlier pass on this source wrongly concluded that pages 21-298 of
this 298-page PDF were an unrelated "Custom Reports and Analytics" guide, and ingested only pages
1-20. A careful re-extraction (via `pypdf`, cross-checked against the document's own running
footers, which read `| <Section Name> | <page>` on every page) shows that conclusion was **wrong**:
pages 21-298 are genuine Prism Analytics content, and they match the table of contents (pages 2-7)
almost exactly, section for section:

| TOC section | Actual pages | Footer heading seen |
|---|---|---|
| Table and Dataset Concepts | 21-40 | "Table and Dataset Concepts" |
| Creating Tables and Datasets | 41-67 | "Creating Tables and Datasets" |
| Editing Tables | 68-72 | "Editing Tables" |
| Editing Datasets | 73-100 | "Editing Datasets" |
| Changing Data in Tables | 101-115 | "Changing Data in Tables" |
| Managing Connections | 116-128 | "Managing Connections" |
| Securing Data in Tables and Datasets | 129-155 | "Securing Data in Tables and Datasets" |
| Preparing Data for Analysis | 156-166 | "Preparing Data for Analysis" |
| Deleting Prism Analytics Data | 167-171 | "Deleting Prism Analytics Data" |
| Managing Analytic Dimensions | 172-183, 188-199 | "Managing Analytic Dimensions" |
| Managing Analytic Data Sources | 184-187 | "Managing Analytic Data Sources" |
| Reference: Prism Expression Language (incl. regex reference) | 200-298 | "Reference: Prism Expression Language" |

None of this content is "Custom Reports and Analytics" material, and the phrase "Custom Reports and
Analytics" / "Workday Reporting Concepts" does not appear anywhere in the extracted text of pages
21-298. The prior finding (near-zero "Prism" mentions past page 20) was also directly contradicted:
"Prism" appears on well over 150 of pages 21-298, clustered exactly where you'd expect (e.g. 27
occurrences on p.130, 35 on p.131 — both in the Securing Data section discussing Prism-specific
roles). The most likely explanation is the renderer/extraction issue flagged in this batch's other
ingests: a prior pass non-deterministically pulled wrong-file or garbled content for this PDF under
concurrent load, and the agent didn't cross-check against the document's own footers before
concluding the content was foreign.

**Net effect on the user's specific question** ("Prism defines external sources as its datasets and
blends them with Workday data — that's not the same as Custom Reports and Analytics"): confirmed.
Pages 116-128 ("Managing Connections") are exactly the external-data-blending content the user
expected — Prism connections to Amazon Redshift, Amazon S3, Azure Synapse, Azure Blob, BigQuery,
Google Cloud Storage, Salesforce, SFTP, and Snowflake, all created specifically to feed **data change
tasks** that load non-Workday data into Prism tables for blending with Workday data. The surface-level
reporting terminology the prior pass flagged (report types, RaaS-adjacent language, etc.) does appear,
but it shows up *inside* the Prism workflow itself — e.g. which Workday custom report types and
calculated fields a **Prism data source** supports, not a separate general-reporting guide. See
`## Claims` below, organized by section.

This page now supersedes the prior "pages 1-20 only" scoping. The frontmatter `sources` still points to
the single raw PDF; no raw file was modified (per the vault's hard rule against editing `raw/`).

## Claims

### Scope / language support (p.8)
- Prism Analytics UI (including admin and data management pages) supports these display languages:
  Chinese (Simplified/Traditional), Dutch, French (Canada/France), German, Italian, Japanese, Korean,
  Portuguese (Brazil), Spanish. Set via User Profile > My Account > Change Preferences > Preferred
  Display Language. Tenanted field names, tenanted data, and date formatting stay in the user's chosen
  language.

### Data Management Workflow (p.8-11)
Prism Analytics lets an org analyze Workday and non-Workday data together without exporting to a
separate data warehouse/BI tool. The guide frames this as a 5-phase workflow, mapped to a classic
ETL model:
1. **Create Tables and Data Change Tasks to bring in data** (= "extract"). A [[wiki/concepts/Prism-table|table]]
   is a Prism object that materializes data in tabular form with a user-defined schema, landing in the
   Data Catalog. A data change task loads/changes table data from external servers/warehouses or from
   Workday custom reports. Done by Data Administrators or Data Analysts.
2. **Create Derived Datasets to transform data** (= "transform"). Derived datasets blend, enrich, and join
   data via Prism calculated fields and stages (aggregate, join, filter, etc.). Done by Data Administrators
   or Data Analysts.
3. **Apply security to the data.** Workday applies **no security by default** inside the Data Catalog:
   external data has none, and when Workday data enters the Data Catalog its existing field-level
   security is stripped. Anyone with access to a table/dataset can see all of its data until security is
   configured. This must happen before data is made available for analysis. Done by Security
   Administrators or Data Administrators.
4. **Make the data available for analysis** (= "load"). Creating a [[wiki/concepts/Prism-data-source|Prism data source]]
   from a table (Enable for Analysis in the schema) or a dataset (Publish via Quick Actions) applies the
   security configured in phase 3 — or, if none was configured, the default **"Prism: Default to Dataset
   Access"** security domain, which grants contextual access based on the user's access to the
   underlying table/dataset.
5. **Analyze and visualize.** Report Writers use the resulting Prism data source in discovery boards and
   reports like any Workday-delivered data source.

### Creating reports to feed tables/datasets (p.11-12)
- A Workday custom report can only be used as a source for a table/dataset or a data change task if it is:
  configured as an Advanced report, enabled as a web service, and has "Enable for Prism" checked
  (Advanced tab of the custom report).
- Limitations: no fields from a related business object with a many-to-1 relationship to the primary
  business object; Currency fields must have "Show Currency Column" checked; Multi-instance fields
  from a Custom Object are unsupported and populate as NULL; a data change task fails if the source
  report returns more than 30,000,000 rows; reports built on business view data sources (formerly
  "combined data sources," e.g. Learning Assignments by Learning Organization) are unsupported;
  instance fields in custom reports are never effective-dated (always current as-of).
- Performance guidance: prefer indexed data sources and the smallest data set that meets the need
  (e.g., use employee compensation events rather than all business process transactions for
  compensation reporting).
- Users new to a Workday tenant do not have access to create or edit base datasets (repeated as a
  standing note throughout the guide, including at p.172).

### Prism data sources (p.12-13)
- A Prism data source gets its data from a Prism table or dataset, typically blending Workday and
  non-Workday data. Unlike Workday-delivered data sources, a Prism data source: is created locally by a
  colleague; has its own primary business object unlinked to any other Workday business object; can go
  inactive (empty, unqueryable) or be deleted (only if unused by any report/viz); and only supports a
  subset of report types, field types, and calculated fields. It has its own security (security group
  access).
- Supported custom report types on a Prism data source: Advanced (no Subfilters, and Workday hides
  unsupported features), Composite (needs at least one Instance field), Matrix (no Lookup Prior Value),
  Simple, Transposed (both fully supported).
- Supported calculated fields: Arithmetic Calculation, Build Date, Concatenate Text, Convert Text To
  Number, Date Constant, Date Difference, Evaluate Expression, Format Date, Format Number, Format
  Text, Increment or Decrement Date, Lookup Date Rollup, Numeric Constant, Substring Text, Text
  Constant, Text Length, True/False Condition. Instance/Multi-Instance fields on a Prism data source only
  carry the WID (not the display name), so they can't be used in fields like Format Text or Substring Text.

### External data limits (p.14)
Enforced whenever creating/editing a table or base dataset via UI or REST API (file upload, SFTP,
bucket/file-container creation, or dataset publish):
- Max single file size: 256 MB compressed.
- Max buckets created/edited per rolling 24h: 24,000.
- Max data change activities + bucket completions per rolling 24h: 24,000.
- Max concurrent uploads (any method): 10.
- Max files across all containers/buckets per rolling 24h: 50,000.
- Max total size of all files per rolling 24h: 125 GB compressed.
- Max fields per table: 1,000.
- Max fields per dataset (including Prism calculated fields), at publish time: 1,000.

### Tables vs. base datasets (p.15-18)
A [[wiki/concepts/Prism-table|table]] materializes data in tabular form against a user-defined schema, backed by a
distributed columnar store; it's the mechanism for centralizing external and Workday data in the Data
Catalog (comparable to a data warehouse). A dataset describes processing logic over underlying data,
and comes in two flavors:
- **Base dataset**: brings data into the Data Catalog and controls the underlying data itself (Workday
  data via a custom report's output, or external files). Created via Data Catalog > Create > from File / from
  SFTP / from Custom Report.
- **Derived dataset**: imports from one or more existing tables/datasets to blend, transform, and enrich
  (Join and Union stages are derived-dataset-only). Created via Create > Derived Dataset.

Key differences between tables and base datasets:
| Aspect | Table | Base dataset |
|---|---|---|
| Schema | Schema-on-write; can add/remove fields anytime, but changing a field's type requires an empty table; removing a field destroys its data | Schema-on-read; schema must match underlying files or Prism nulls mismatched values |
| Source type | Accepts any source type (file upload, dataset, REST API) via data change tasks, and can mix source types across tasks on the same target table | Locked to the original source type used at creation (e.g., an SFTP-created dataset only ever accepts SFTP data) |
| Validation on load | Row-level: a schema mismatch rejects the *entire row* to an error file | Field-level: a schema mismatch nulls that *field* but keeps the row in the published Prism data source |
| NULL vs. empty string | Distinguished in delimited Text fields (`,,` = NULL; `,"",` = empty string) | Not distinguished |
| Naming | Name (display, changeable) + API Name (immutable after creation); fields also have display + API name (API name immutable after first save) | Name (display, changeable — renaming a published dataset does not break existing reports/discovery boards that reference the old name) + API Name (immutable); fields have one name only, changeable anytime (must manually fix downstream references) |
| Deletion | Truncate (all rows) or delete (selective rows via a key field) | Truncate only — no selective row delete |
| Enable for analysis | "Enable for Analysis" option on the table schema | Publish the dataset |
| Row count | Always known and shown (Data Catalog, View Table Details) | Not tracked by Workday |

### Table error file (p.17)
When a table load fails schema validation, Workday rejects the offending row(s) to a downloadable CSV
error file containing all schema fields plus Error Code and Error Message columns. Max 10,000 error
rows per load — beyond that, the entire load is marked Failed. Downloadable from the Activities tab on
the View Table Details report or the Prism Management Console report.

### Dataset workspace (Edit Dataset Transformations task) (p.18-20)
A single-page-app-style editor for building a dataset's pipeline, reached via right-click > Edit
Transformations on the Data Catalog, via Quick Actions, via the Edit Dataset task, or automatically the
first time a dataset is created. Notable components: a transformation canvas showing pipeline stages
(base datasets start with an Import or Parse stage depending on source; derived datasets always start
with Import); a pipeline selector for switching between the primary pipeline and disconnected pipelines
feeding a join/union; a stage configuration panel; an example data table showing the live output of the
selected stage; an inspector panel with a Field Info tab (stats scoped only to the currently-loaded
example rows — increase example row count for more precise stats) and a searchable Functions Library
tab for Prism calculated field expressions; a calculated-field expression bar with a multiline expression
builder; per-stage statistics (total fields, calculated fields, calculated-field errors) and a stage ID assigned
in creation order; table/list toggle for the example data (list view surfaces distinct/null/median/top
values per field); and an edit-dataset-details popup for display name, tags, description, and the
(immutable) API name.

### Table and Dataset Concepts, continued (p.21-40)
- **Data Catalog** (p.21) is the starting point: bring in/store data via tables, create derived datasets to
  transform, create data change tasks to change table data, filter/customize the view, and see
  dependencies/lineage/Prism-usage details per object.
- **Prism calculated fields** (p.35) derive values (age from birthday), cleanse data (substitute values), or
  compute new values from multiple inputs (profit margin from revenue/cost). One calculated field's
  result can feed another, chaining processing steps. Deleting a report or a report calculated field that a
  Prism pipeline references breaks that pipeline; use "View Calculated Field Usage in Prism" first to find
  and remove references.
- **Hiding dataset fields** (p.35): a Data Administrator can hide fields so they're invisible further down the
  pipeline and absent from the published Prism data source / any dataset that imports this one. Used to
  protect sensitive detail data while still allowing summary-level analysis, to suppress sparse/unpopulated
  fields, or to hide raw fields once a calculated field replaces them.
- Dataset Stages, Dataset Pipelines, and Prism Expression Language are called out here as related
  concepts with their own dedicated sections/reference later in the guide (see below) — confirming the
  TOC's promised topics genuinely exist, just deeper in the document than the earlier ingest pass checked.

### Creating Tables and Datasets (p.41-67)
- **Create a Table by File Upload** (p.41-42): upload up to 100 RFC 4180-compliant delimited files (same
  schema across all files); Workday infers field types from the first file and lets you retype fields (e.g.
  Numeric → Text) and add fields; optionally check "Enable for Analysis" to auto-create a Prism data
  source once security is applied.
- **Create Table from a Workday Report** (p.43): select an existing Workday custom report as the schema
  source; Workday keeps only report fields with types tables currently support; you can add more fields
  and then create a matching data change task to load data from the same report.
- Parsing options (row/field delimiters, escaping, header row handling), field attributes (Default Value,
  Use as External ID as a primary-key-like constraint), and supported file/date formats are documented in
  linked Reference topics (Reference: Supported File Formats, Reference: Table Field Attributes,
  Reference: External Data Limits) rather than restated per creation method.

### Editing Tables / Editing Datasets (p.68-100)
- **Field attributes** (p.73): Default Value only fills in when a source file's schema omits the field
  entirely (not when a value is NULL); Use as External ID marks one field as a key for update/delete-by-key
  data change operations (similar to a relational primary key; Workday does not enforce uniqueness).
- **Parsing external data in a dataset** (p.74): base datasets built on external data must be plain text,
  one record per line, consistent field order, with a single-character delimiter (comma/tab typical);
  escaping via backslash or double-quote enclosure is supported.
- **TO_DATE / calculated field workflow** (p.83): example converts a Text field to Date via
  `TO_DATE([start_date], "dd-MMM-yyyy")`; results are named in the inspector panel and saved via Enter
  or by clicking away.
- **Dataset example rows** (p.83) and **Pipeline Snapshot Comparison** (p.85): you can swap which
  sample rows populate the live preview, and compare two publish snapshots of a dataset's pipeline
  side-by-side, with changes highlighted, to debug publish issues — "pipeline" is defined as the full
  upstream lineage of datasets/tables feeding a given dataset back to its base datasets/tables.
- Multi-step **calculated-field chains** are common in practice — e.g. p.101 chains four Prism calculated
  fields (`REGEX_REPLACE`, `SUBSTRING`, `CASE WHEN`, `CAST`) to clean a malformed numeric-as-text
  amount field (strip thousands separators, normalize a trailing minus sign, cast to
  `Decimal(20,4)`) before hiding all the intermediate helper fields via a Manage Fields stage.

### Changing Data in Tables (p.101-115)
- **Create a Data Change Task** (p.101-102): requires distinct security depending on action — file-upload
  tasks need "Prism: Manage File Containers"; connection-based tasks need "Prism: Manage Connection";
  and the target-table operation (insert/update/delete/upsert) needs matching table-level permissions
  (Can Insert/Update/Delete/Truncate Table Data, or Table Owner/Editor).
- Source options for a data change task include File Upload (delimited files) or any configured
  **connection** (Amazon Redshift shown as an example: pick a Redshift table via a picker, which
  Workday turns into a backtick-quoted SQL `SELECT`, or hand-write/edit the SQL `Query Expression`
  directly).
- Operations: insert-only, update-by-key, delete-by-key, or upsert (insert+update in one activity, requires
  both insert and update permission on the target table).

### Managing Connections — external-source blending (p.116-128)
This is the section that most directly substantiates the user's framing: Prism connections exist purely to
let a **data change task** pull non-Workday data into a Prism table for blending with Workday data.
- **Concept: Data Change Task Connections** (p.116): a connection defines *how* to reach an external
  server (credentials/auth), not *what* data to retrieve — the data change task itself defines that (an
  object, table, or SQL `SELECT`). SFTP is the one exception: the connection also specifies which files to
  retrieve.
- Supported external connection types and their auth methods:
  - **Amazon Redshift** (p.116, detailed steps p.118-119): BasicAuth or IAM Credentials (access key/secret,
    region, optional Role ARN to assume, optional database groups).
  - **Amazon S3** (p.116-117, p.120): bucket + region + AWS access key/secret; requires tagging the IAM
    user with `workday-type=integration` (case-sensitive, no whitespace).
  - **Azure Synapse** (p.117, p.120-121): Basic Auth, OAuth 2.0 with client credentials, or OAuth 2.0 with
    JWT (client ID/secret/tenant from Azure AD B2C, or a public-private key pair).
  - **Azure Blob** (p.117-118, p.121-122): OAuth 2.0 with client credentials or OAuth 2.0 with JWT only (no
    Basic Auth) — explicitly framed as making it "easier to import CSV files from external sources."
  - **BigQuery** (p.118, p.122-123): Google Service Account Key (JSON) auth, with a billing project ID and
    optional service-account impersonation email; the service account key JSON is **not migrated** between
    tenants for security and must be manually re-pasted in the target tenant.
  - **Google Cloud Storage** (p.118, p.123-124): same Google Service Account Key auth pattern as BigQuery,
    plus a bucket name; same non-migration caveat on the key.
  - **Salesforce** (p.118, p.124-125): BasicAuth or OAuth 2.0 with JWT via a Salesforce Connected App/
    External Client App; only 1 connection per Salesforce app across all tenants (because the auth
    certificate is downloaded to that app); recommended OAuth scope is Full Access, or at minimum
    `api`, `refresh_token`, `id`, `web`.
  - **SFTP** (p.118, p.125-127): username/password or SSH key auth; defines server address, directory,
    filename/pattern (wildcards `*`/`?`), optional temp-file writing, optional delete-after-retrieval,
    optional PGP decryption, and an environment restriction (`Restricted To`) to stop test connections
    from accidentally firing in Production after a migration. Hard limits: fewer than 5,000 files per run,
    transfer must finish within 5 hours, each file ≤15 GB (compressed or not).
  - **Snowflake** (p.119, p.128-129): Basic Auth or Key Pair auth (Workday generates/stores a 2048-bit RSA
    key pair and gives you the public key to register on the Snowflake user); only 1 connection per
    Snowflake user across all tenants when using Key Pair auth.
- All connection creation happens via Data Catalog > Create > Connection, and all require the **Prism:
  Manage Connection** security domain.

### Securing Data in Tables and Datasets (p.129-155)
- **Set Up Table Sharing** (p.129-131): sharing is enabled by creating tenant-specific assignable roles
  mapped to Workday-provided Prism roles (Table Owner, Table Editor, Table Schema Editor, Table
  Viewer, Table Schema Viewer, Can Truncate/Delete/Update/Insert/Select Table Data — all suffixed
  "- Prism"), each restricted to specific security-group assignees and reviewers.
- **Relax Sharing Rules / Prevent Relax Sharing on Derived Datasets** (p.156): a downstream derived
  dataset can override ("cancel out") relaxed sharing inherited from an upstream table/dataset — worked
  example shows a user who could edit/view via inherited relaxed sharing losing access once "Prevent
  Relax Sharing on Derived Datasets" is enabled on a dataset further downstream in the pipeline.

### Preparing Data for Analysis (p.156-166)
- **Enable Contextual Publishing for Datasets** (p.156-157): lets dataset users publish (to test their work)
  based on their own Dataset Owner/Editor permission on that specific dataset, rather than granting
  blanket "Prism Datasets: Publish" access tenant-wide. Set up via a role-based constrained security
  group (Assignable Role = Dataset Owner or Dataset Editor) added to the Prism Datasets: Publish domain
  security policy.
- **Publish a Dataset as a Prism Data Source Manually** (p.157): Quick Actions > Publish reads the
  dataset's source data, applies its transformation pipeline, creates/refreshes the Prism data source
  (same display name as the dataset), and applies configured security. Publish status/history (including
  last successful publish date, used to gauge data freshness) is visible on the Activities tab of View
  Dataset Details.
- **Dataset Publish Schedules** (p.167): schedules can be transferred between owners via View Schedule
  > Schedule Future Process > Transfer Ownership.

### Deleting Prism Analytics Data (p.167-171)
- **Truncate a Table** (p.167): removes all rows, keeps the schema; if the table is "Enable for Analysis," its
  Prism data source also empties (stays active). If a derived dataset was published from that table, its
  Prism data source only empties once the dataset is republished.
- **Delete a Dataset**: only allowed if not currently published and not imported into any other derived
  dataset.
- **Delete/Truncate a Table**: deleting removes the table definition and all data; only allowed when no
  report/viz uses its Prism data source and no data change task targets it.
- Deleting a report or a report calculated field that a Prism pipeline references breaks that pipeline
  (same warning repeated from p.35).

### Managing Analytic Dimensions (p.172-183, 188-199)
- **Concept: Analytic Dimensions** / **Convert an External Dimension Text Field to an Instance Field**
  (p.172, 184): lets you take externally-sourced dimension data (loaded as plain Text) and turn it into a
  proper Workday Instance field so it behaves like native reference data — build a hierarchy on an
  analytic dimension business object (e.g. T-Shirt Sizes: Small/Medium/Large under a "Children"
  hierarchy), then in the derived dataset's pipeline add an **Instance Mapping stage** that maps the raw
  text values to that business object, and republish. This is a concrete worked example of exactly the
  "external data becomes a first-class blended dimension" pattern the user described.

### Managing Analytic Data Sources (p.184-187)
- **Concept: Workday-Delivered Analytic Data Sources** (p.187): an analytic data source is a **Workday-
  blended and delivered** data source, refreshed on a schedule (not real-time), that "can contain Workday
  data or external data." Refresh runs a background job that extracts from Workday or external sources,
  blends/transforms via Prism Analytics, and loads the result — i.e. Workday's own delivered analytic
  content is itself built on the Prism blending pipeline, not a separate mechanism.
- **Install and Schedule an Analytic Data Source** (p.186): pick the data source, set a run frequency
  (daily/weekly/monthly recommended off-peak for very large Workday business-object volumes),
  configure the schedule; can be uninstalled/reinstalled to clear a critical error state (breaks all
  dependent reports until reinstalled).
- **Peakon Employee Voice Analytic Data Source** (p.187 ff.): a concrete example of a Workday-delivered
  analytic data source — extracts non-aggregated Peakon survey answers (Engagement, Diversity and
  Inclusion, Health and Wellbeing, COVID-19, etc.) for custom employee-engagement reporting.

### Reference: Prism Expression Language, including regex (p.200-298)
- **Concept: Prism Expression Language** (p.200-201): Prism's own function/operator language, used to
  build calculated-field expressions and Filter-stage expressions. Expressions combine fields, constants,
  operators, and functions; functions are typed (e.g. `CONCAT()` takes Text, returns Text; `TO_DATE()`
  takes Text, returns Date) and can nest (e.g.
  `TO_DATE(CONCAT([month],"/",[day],"/",[year]),"MM/dd/yyyy")`). Field names are conventionally
  wrapped in square brackets, e.g. `TO_INT([Sale Amount])`.
- The bulk of pages 202-289 is a per-function reference (conversion, date, instance, logical, math, text,
  URL, and window/aggregate functions), matching the TOC's promise of "~60 named functions across
  categories." Example covered in detail: **window functions** (p.290-291) — `SUM(...) OVER(PARTITION
  BY ... ORDER BY ... ROWS/RANGE ...)` for running totals, rolling sums, and year-to-date calculations,
  with hard limits (window row count ≤1000 when using RANGE at publish time; ≤100 rows when
  specifying an explicit ROWS count).
- **Regex reference** (p.292-298) is embedded as the tail of the Expression Language reference rather
  than a standalone TOC section, exactly matching the TOC's promised "regex reference" content: pattern
  syntax, **capturing groups** (numbered by order of opening parenthesis), the `REGEX()` function
  (returns only the first capturing group — e.g. extracting the domain portion of an email with
  `REGEX([email],"^[a-zA-Z0-9._%+-]+@([a-zA-Z0-9._-]+)\.[a-zA-Z]{2,4}$")`), the `REGEX_REPLACE()`
  function (input string, matching regex, replacement regex — full match is always returned, but you can
  reference capturing groups), **backreferences** (`\1`, `\2`, ... within a regex; `$1`, `$2`, ... in a
  `REGEX_REPLACE` replacement string), and **non-capturing groups** (`(?: ... )`, e.g. `h(?:a|i|o)t`
  matches "hat"/"hit"/"hot" without capturing the vowel).

## Open questions

- Whether "Reference: WPA_ Fields" (referenced in Related Information links, e.g. p.42) is a further
  reference appendix not sampled in this pass — worth a follow-up read if granular field-type semantics
  are needed.
- The doc header says "This content is not part of the Workday Administrator Guide and is subject to
  further change" — unclear how current/stable this content is relative to other Prism-related vault
  content (none yet exists to cross-check against).
- This page's Claims sections are a representative digest of pages 21-298 (organized by the document's
  own section headings, citing specific pages within each), not a page-by-page transcription of all ~278
  pages. If a future query needs verbatim wording from a specific untouched page in one of these
  sections (e.g. the full function-by-function Expression Language appendix, p.202-289), drill into
  `raw/User-Guide-Workday-Prism-Analytics (1).pdf` directly at that page.
