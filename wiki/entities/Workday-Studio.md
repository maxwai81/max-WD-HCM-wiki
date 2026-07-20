---
title: Workday Studio
type: entity
updated: 2026-07-18
sources: [[[wiki/sources/Admin-guide-workday-studio]], [[wiki/sources/Admin-guide-integrations]]]
tags: [hcm, integrations, studio]
---

# Workday Studio

Eclipse-based IDE for building custom integrations as **assemblies** (transports + components + steps), the third integration path alongside [[wiki/entities/Enterprise-Interface-Builder|EIB]] and [[wiki/entities/Workday-Connectors|Workday Connectors]].

## Claims

- Assemblies are deployed as CLAR files to a Cloud Repository, grouped into Collections (see [[wiki/sources/Admin-guide-workday-studio]]).
- Uses MVEL as its expression language; runtime versioning follows a `year.week` scheme governing backward compatibility.
- Ships [[wiki/entities/Report-Designer-BIRT|Report Designer (BIRT)]] and testing/debug tools (AUnit, Assembly Debugger, Web Service Tester, Consolidated Report Viewer).
