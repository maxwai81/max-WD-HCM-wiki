---
title: "User Guide: Workday Slides"
type: source
updated: 2026-07-18
sources: ["[[raw/User-Guide-Workday-Slides.pdf]]"]
tags: [hcm, user-guide, slides]
---

## Summary

Workday Slides lets users build presentations that combine narrative/context with live transactional data
linked from [[wiki/entities/Workday-Worksheets|Worksheets]] workbooks or exported data from People
Analytics. Guide dated May 28, 2026, and prominently notes **Slides will be retired on October 16, 2026
with no replacement**; existing presentations should be preserved via PDF/PPT download before then.

## Claims

- **Retirement notice** (repeated on nearly every page of the guide): Workday will retire Slides on October
  16, 2026 and will not provide a replacement product. Users should use **File > Download** to save
  presentations as static PDFs or PPTs to preserve them (raw pp.3-12).
- Core capabilities: add text/tables/charts/images with formatting/branding; insert linked data from
  Worksheets via defined names or pivot table references; export data from People Analytics; refresh
  linked data; share/collaborate; present or download (raw p.4).
- **Linked data indicators**: blue background = text contains a linked data item; orange background
  (text/tile/slide) = contains the data item currently selected in the Linked Data panel; orange
  double-arrow icon = item was updated by the last refresh. Indicators are hidden in Present mode
  (raw p.4).
- **Collaboration**: simultaneous editors are shown as distinct colored avatars above the presentation,
  with colored dots (thumbnail panel) and colored squares (on-slide tiles) indicating who is where
  (raw p.4).
- Presentation management: Create (**Add New > Presentation**, uses tenant branding color by
  default, overridable via **File > Color Settings**), Copy (keeps links to original workbooks) vs. **Copy
  with Workbook(s)** (copies presentation + linked workbooks together into a Drive folder, requires view/
  edit access to all linked workbooks), Share (link sharing, specific users/groups, permission levels),
  Download (PowerPoint export rasterizes each slide as an image), Remove to Trash (persists forever
  unless a Drive admin permanently deletes), Restore (creator only) (raw pp.4-5).
- **Session timeout**: a Slides session times out after **15 minutes of inactivity** (raw p.6).
- Slide editing: add slide (same or different layout), branding/chart colors via **File > Color Settings**
  (falls back to Workday blue if no tenant branding color is set), slide background color/image, duplicate/
  delete slide (raw p.6).
- Tile editing: each slide holds up to **50 tiles**; content types are text, tables, charts, images, video
  (from Drive media), hyperlinks. Add linked data via **Insert > Linked Value** (text), **Insert > Table**
  (Linked or Editable table), or **Insert > Linked Chart** (raw pp.6-7).
- Linking constraint: Slides can use only **explicitly specified defined names** from Worksheets (e.g.,
  `=Sheet1!$A$1:$A$13`); it cannot use "dynamic" defined names (e.g., `=ARRAYAREA('Sheet1'!A1)`)
  (raw p.6).
- **Linked data refresh**: **File > Refresh Linked Data** updates all linked items; per-item refresh available
  via the Linked Data panel; **Revert Last Refresh** undoes the preceding refresh. Refreshing requires
  view/edit access to the source workbook. Table formatting copied from Worksheets is not re-synced
  on refresh unless the table's size changed. **People Analytics-exported data cannot be refreshed** —
  users must re-export (raw pp.8, 10-11).
- **Concept: Exporting Data from People Analytics** — exporting a KPI creates 2 slides (KPI card +
  trend chart, titled with the KPI name); exporting a focus insight creates 2 slides (insight + trend chart +
  top drivers, titled with the business question); exporting a visualization creates 1 slide (titled with the
  chart title). New slides are appended to the end of the presentation (raw p.11).
- Terminology note: as of the September 2023 changelog entry, "stories" in People Analytics were
  renamed to "**focus insights**" throughout the guide (raw p.3).
- Access model for linked Worksheets data in Slides: **Can View** permission allows viewing linked data
  and copying a presentation with linked workbooks; **Can Edit** additionally allows inserting and
  refreshing linked data (raw p.11).
- **Presentation limits** (raw p.12):

  | Limit | Maximum |
  |---|---|
  | Slides per presentation | 100 |
  | Tiles per slide | 50 |
  | Text size per tile | 1 MB (1,048,576 characters, excluding linked values) |
  | Image size | 5 MB |
  | Unique images | 200 |
  | Unique linked data items | 500 |
  | Unique linked Worksheets workbooks | 20 |
  | Cells in a linked table | 1,000 |
  | Cells in a linked chart | 5,000 |

- Permission matrix for presentations mirrors the Notification Designer pattern: **Can View** (view, copy
  if allowed, download if allowed), **Can Edit** (adds share-if-allowed, edit content), **Owner** (adds rename,
  remove/restore) (raw pp.12-13).

## Open questions

- Given the October 16, 2026 retirement date (roughly 3 months from this ingest date of 2026-07-18),
  the vault should flag Slides as a sunsetting product surface in any synthesis/overview updates — no
  successor product is named in this source.
- Page 12 shows "200" unique images in the limits table, but page 7 states images "up to 100 unique
  images" — see Contradictions.

## Contradictions

- Raw p.7 ("Add an image" row) states presentations "can include up to 100 unique images," while the
  **Reference: Slides Presentation Limits** table on raw p.12 lists the maximum as **200** unique images.
  Both figures come from the same source document; not reconciled here per the ingest workflow — flagged
  for user resolution.
