---
title: Org Studio and Mass Actions
type: concept
updated: 2026-07-20
sources: [[[raw/Admin-Guide-Manage-Workday (1).pdf]]]
tags: [hcm, organizations, tenant-administration, reorganization]
---

# Org Studio and Mass Actions

Workday's visual, drag-and-drop tool for planning and implementing [[wiki/concepts/Organizations-Workday|reorganizations]]
and bulk worker moves, without leaving Workday. (p.900-906)

## Claims

- Org Studio provides a **drag-and-drop interface** for collaboratively visualizing, planning, and
  approving reorganizations using current organization charts and live data. Use cases: create/copy/test
  multiple reorg design alternatives; create, move, edit, or inactivate supervisory organizations; add and
  move workers. (p.900)
- Workflow: design in **Org Studio** → stakeholders approve → Workday transfers the model/data to
  **Worksheets** for refinement/correction → implement as a **Mass Action** (bulk business-process
  execution). Mass Actions can also process other BP events in bulk via Worksheets, independent of Org
  Studio. (p.900-902)
- Requires setting up Org Studio, Drive, and Worksheets. Security is split between **Maintain: Org
  Designs** (admin — view/edit all designs regardless of ownership, all staffing transactions within a
  design) and **Participate: Org Designs** (interact with own/shared designs; subdomains like *Org
  Designs: Terminate* scope which transactions a participant can run). Assigning both to one user is
  generally redundant. (p.905)
- The **Maintain Org Studio Configurations** task controls Org Studio functions such as **Assign Roles**
  (default vs. customized role-assignment options when assigning roles from a worker's profile inside a
  design). (p.906)
- Recommended amount per design: **1,000-2,000 transactions** (closer to 1,000 for best performance);
  split larger reorgs across multiple designs if needed. Start as low in the hierarchy as possible for
  small reorgs — the higher up you start, the greater the blast radius.
- To avoid approval-routing noise and My Tasks pile-up during a mass reorg, Workday recommends
  rule-based BP definitions keyed on the **Mass Action Type** report field for: Assign Superior, Change
  Organization Assignments for Worker, Change Job, Close Position, Create Position, End Contingent Worker
  Contract, Move Workers (Supervisory), and Termination. (p.902)
- The Mass Action Event BP doesn't support Approval steps; its Complete Mass Action step doesn't support
  constrained security groups (use unconstrained or the initiator security group). Mass action worksheets
  can be shared with constrained security groups, but view/edit access still depends on position + domain
  security. (p.906)
- The **Org Studio worklet** gives easy access to create/edit/view Org Studio designs after setup.
  (p.906)

## Open questions

- Exact step-by-step task sequence inside an Org Studio design session (beyond setup/security) wasn't
  captured in this pass — only setup considerations and configuration options.
