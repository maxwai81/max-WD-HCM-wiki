---
title: Prism table
type: concept
updated: 2026-07-18
sources: [[[wiki/sources/User-guide-workday-prism-analytics]]]
tags: [hcm, prism, analytics]
---

# Prism table

A schema-on-write object in [[wiki/entities/Prism-analytics|Prism Analytics]] that materializes external or Workday-derived data. Workday recommends tables over the schema-on-read alternative, [[wiki/concepts/Prism-dataset|base datasets]], for most use cases. Loaded/refreshed via data change tasks; failed rows land in a table error file.

## Claims

- Tables vs. base datasets is Prism's core ingestion-model choice (see [[wiki/sources/User-guide-workday-prism-analytics]]).
- A data change task is the mechanism used to load or change table data, including from external connectors (Redshift, S3, Snowflake, etc.).
