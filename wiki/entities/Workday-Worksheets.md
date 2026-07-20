---
title: Workday Worksheets
type: entity
updated: 2026-07-18
sources: [[[wiki/sources/User-guide-workday-worksheets]], [[wiki/sources/Admin-guide-reporting-and-analytics]], [[wiki/sources/User-guide-workday-drive]], [[wiki/sources/User-guide-workday-slides]]]
tags: [hcm, worksheets, reporting]
---

# Workday Worksheets

Spreadsheet product with **live Workday data**: report data stays synced to its source via one-way refresh rather than static snapshots. Workbooks are stored in [[wiki/entities/Workday-Drive|Workday Drive]] and can be linked into [[wiki/entities/Workday-Slides|Slides]] presentations.

## Claims

- Structured references (`Table[Column]`) provide dynamic references into live data areas (see [[wiki/sources/User-guide-workday-worksheets]]).
- Workbook templates let an owner distribute a standardized workbook that regenerates per-recipient with their own security.
- Recommends WD.VLOOKUP/WD.MVLOOKUP-family and GROUPBY/PIVOTBY-family functions over legacy VLOOKUP/HLOOKUP for performance.
- Filters (public/private/shared) are explicitly never a security control.
