---
title: "User Guide: Workday Notification Designer"
type: source
updated: 2026-07-18
sources: ["[[raw/User-Guide-Workday-Notification-Designer (1).pdf]]"]
tags: [hcm, user-guide, notifications]
---

## Summary

Notification Designer is a visual tool for creating and managing notification templates (layout, design,
content) used as alternatives to plain email templates when sending task-specific and custom
business-process notifications. Templates are created from [[wiki/entities/Workday-Drive|Drive]], support
prebuilt or custom layouts, dynamic data rows, multi-language layouts, sharing/collaboration, and
category-based enablement across many Workday product lines. Guide dated May 28, 2026.

## Claims

- Notification Designer templates are created from Drive and can include prebuilt or custom layouts,
  text, images, buttons, dynamic data rows, and other content; templates can be shared, collaboratively
  edited, published, and scoped to notification categories (raw p.3).
- A notification template can include only **1 data row at a time**, and the data row type determines
  which notification types can use the template (e.g., a template with an Invite to Apply data row can
  only be used for Invite to Apply notifications) (raw pp.3-4).
- Templates can be downloaded as **.ndxf** files (owner or Can Edit permission required) and re-uploaded
  to a different tenant (after enabling NDXF as a supported file type via **Edit Tenant Setup - System**),
  or migrated between tenants via **Object Transporter (OX)** (raw p.4).
- Multi-language support: a base language is created first; additional language layouts can be added and
  either auto-translated via generative AI (if enabled) or manually translated by copying the base layout's
  content. New layouts inherit the base layout's content at time of creation; new containers/data rows
  must be added to the base layout to propagate to all languages. Publishing publishes all language
  layouts; missing-language recipients receive the base-language version (raw p.4-5).
- Creation/activation workflow: from Drive select **Add New > Notification Template**, choose a layout,
  insert content, optionally add language layouts, click **Publish**, then **Set Category** (or use **Maintain
  Notification Templates**) to enable notification categories. A template can be enabled for multiple
  categories; a category can support multiple templates (raw pp.4-5).
- Prerequisite security: access to the **Drive** and **Notification Designer** domains (System functional
  area) (raw p.4).
- Notification categories span many Workday product lines/products, including: Talent Management
  (Candidate Engagement — Consent Collection, Active Candidates, Job Alerts Internal/External),
  Cloud Connect for Learning, Learning, HCM (Core HCM — Ad Hoc Worker Communications, Custom
  Business Process Notifications; Benefits; Onboarding), Financial Management (Collection Letter),
  and Student (Academic Advising, Admissions, Financial Aid, Recruiting, Student Financials/Records,
  etc.) (raw pp.5-6).
- Template management actions (require Drive domain access): Create (**Add New > Notification
  Template**), Copy (**Make a Copy**, creates a new unpublished template), Share (link sharing, specific
  users/groups, permission levels; group sharing requires additional Drive config), Remove (moves to
  Trash — can't permanently delete; published version keeps working elsewhere until replaced), Restore
  from Trash (creator only) (raw pp.6-7).
- Editing actions (require Notification Designer domain access): select layout, edit font/colors via
  Settings panel, create/move/delete content containers, add header/footer (footer text is actually
  configured via **Edit Tenant Setup - Notifications > Email Compliance**, not directly in the template),
  add image (.jpeg/.jpg/.png, 1 MB limit), add text, add button, add 1 data row, add 1 set of social media
  icons, add divider (raw pp.7-9).
- **Size limit**: each language instance of a notification template is limited to 200KB; images inside the
  template do not count toward this limit (raw p.7).
- Message body content (for Recruiting tasks' Message Template, or custom business-process
  notifications' Message Body) can't be added directly in the template — Workday populates a **Message
  Body Placeholder** container with it at send time (raw p.8).
- Permission model: **Can View** (view, copy if allowed, view share list), **Can Edit** (adds share-if-allowed,
  edit content), **Owner** (adds rename, remove/restore from Trash) (raw pp.9-10).
- Removing a template to Trash blocks further edit/category-enable/ad-hoc-selection actions, but
  previously configured usages (e.g., Job Alerts, custom BP notifications) keep using the last published
  version until replaced (raw p.7).

## Open questions

- The guide doesn't specify a maximum number of language layouts or templates per tenant.
- Not covered: how notification templates interact with delivered/system notifications outside the listed
  product lines.
