---
title: Prism dataset (base / derived)
type: concept
updated: 2026-07-18
sources: [[[wiki/sources/User-guide-workday-prism-analytics]]]
tags: [hcm, prism, analytics]
---

# Prism dataset

A schema-on-read object in [[wiki/entities/Prism-analytics|Prism Analytics]]. A **base dataset** controls its own source data directly; a **derived dataset** blends/transforms one or more [[wiki/concepts/Prism-table|tables]] or datasets through pipeline stages (Join, Union, Filter, Group By, etc.) in the Dataset Workspace editor.

## Claims

- Derived datasets are Prism's mechanism for combining multiple external and Workday data sources into one analyzable object (see [[wiki/sources/User-guide-workday-prism-analytics]]).
- [[wiki/concepts/Analytic-dimensions|Analytic dimensions]] convert dataset text fields into instance fields for grouping/filtering in reports.
