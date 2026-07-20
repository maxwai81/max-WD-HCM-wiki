---
title: Discovery Boards
type: entity
updated: 2026-07-18
sources: [[[wiki/sources/User-guide-workday-discovery-boards]], [[wiki/sources/Admin-guide-reporting-and-analytics]]]
tags: [hcm, reporting, analytics, discovery-boards]
---

# Discovery Boards

Self-service analytical visualization tool living in [[wiki/entities/Workday-Drive|Workday Drive]]. Consumes standard reports and [[wiki/entities/Prism-analytics|Prism]] data sources to build vizzes (chart, donut, pivot table, heatmap, KPI, scatterplot, waterfall, etc.) arranged on boards with viewer-facing filter controls.

## Claims

- Explicitly marked in its own guide as "not part of the Workday Administrator Guide and subject to further change" (see [[wiki/sources/User-guide-workday-discovery-boards]]).
- Reporting limits (instance/cell/row caps) are governed by the underlying report's RDS type, same framework used elsewhere in reporting.

## Open questions

- Admin curation and security-domain specifics for Discovery Boards weren't deep-read in full.
