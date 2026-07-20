---
title: "User Guide: Workday Drive"
type: source
updated: 2026-07-18
sources: ["[[raw/User-Guide-Workday-Drive.pdf]]"]
tags: [hcm, user-guide, drive]
---

## Summary

Workday Drive is the shared file/folder storage and sharing layer underlying several other Workday
product surfaces ([[wiki/entities/Workday-Worksheets|Worksheets]], [[wiki/sources/User-guide-workday-slides|Slides]],
[[wiki/sources/User-guide-workday-notification-designer|Notification Designer]], Workday Docs templates,
Discovery Boards). Guide (base version 2024R1) covers folder/file ownership and sharing rules, file/folder
management actions, file-type support, permission matrices for files and folders, and mobile app
differences.

## Claims

- **Folder sharing** grants edit/comment/view access to all files and subfolders within it; sharing requires
  folder ownership or edit access. Folder owners may not own all items inside the folder (raw p.3).
- Access to an individual item **inherited** via folder sharing cannot be individually revoked — the "X"
  removal option isn't available for that item; it can only be removed at the explicit (root) sharing level
  (raw p.3, p.19).
- If an employee's status changes to terminated, items they owned and shared **remain accessible** to
  those they shared with; administrators can transfer ownership to someone else (raw p.3).
- Recommended pattern for mixed permission levels across a folder hierarchy: grant **view** at the higher
  folder level and **edit** on individual files at the lower level — a user with edit access at a higher level can
  otherwise upgrade their own lower-level view permission to edit (raw p.3).
- **Moving items**: users can move only items they own or can edit. Moving an unowned/unshared item to
  one's own Drive home causes loss of access. Moving an item **out of** a shared folder strips any
  folder-level share settings that had applied (raw pp.3-4).
- **Removing (Trash) rules**: only an owner can remove a file/folder; removing strips all share
  permissions; restoring does **not** restore prior share permissions. A workbook created by an
  integrating application (e.g., Payroll, Planning) can only be removed after its entry area is disabled
  ("locked"), and can only be restored by its owner. Drive admins can permanently delete some item types
  via **Drive Permanent File Delete** (raw p.4).
- **Ownership transfer** (individual items, via Share dialog's Transfer Ownership option): the item must
  already be shared with the recipient; only individual users (not groups) can own Drive items; for
  transferred folders, only items the transferor owns move — others retain their own items' ownership.
  After transfer: the original owner's permission drops to Can Edit, and the new owner can revoke that.
  For a transferred Worksheets workbook, the prior owner loses ability to edit protected ranges, and any
  live-data-update schedule is canceled (new owner must recreate it) (raw p.4).
- **Administrator-driven ownership transfer** differs: sharing settings/folder hierarchy are preserved, but
  the folder hierarchy *above* the transferred folder is removed (hierarchy *inside* it is unchanged);
  non-owned items in a transferred folder keep their existing owners; the original owner loses **all**
  permission (not downgraded to edit) (raw pp.4-5).
- **Copying files**: default destination is the original file's location unless another is chosen; copying from
  within an integrating product (e.g., Worksheets, Slides) may use a different default destination than
  Drive itself. **Folders cannot be copied** (raw p.5).
- Core creation actions from Drive: **Add New > Upload** (or drag-and-drop; auto-converts XLS/XLSX/
  CSV/HTML to Worksheets workbooks; auto virus-scans uploads except media files), **Add New >
  Workbook**, **Add New > Presentation** (Slides), **Add New > Document Template** (Workday Docs),
  **Add New > Discovery Board**, **Add New > Notification Template** (raw p.5).
- Previewable item types in the web browser: DOC, DOCX, GIF, JPEG, JPG, PDF, PNG (raw pp.5-6).
- **Link sharing**: available for all Drive file types **except discovery boards**; folders cannot be
  link-shared at all. Workday does not send notifications for link-shared or group-shared items (only for
  individually-shared items, via notification + optional email). If an item is shared via multiple mechanisms
  (link + individual + group), the recipient gets the **highest** of the applicable permission levels, and
  changing the link's permission level updates access immediately (raw pp.6-7).
- **Group sharing** is a system setting (per Drive item type) and applies to all Drive item types including
  folders; group membership changes automatically grant/revoke access to items shared with that group
  (raw p.7).
- **Individual sharing**: sets a specific per-user permission level; owner-level **Advanced** options control
  whether editors can re-share and whether commenters/viewers can copy/print/download; media
  (video/packaged content) files have an additional admin-level toggle for this (raw pp.8-9).
- Data visibility caveats when sharing: **Discovery boards** enforce row-level security so shared users
  see only data they're entitled to; **Worksheets workbooks** allow hidden content, but users permitted to
  copy the workbook can unhide content after copying (raw p.9, p.8).
- Item-level actions: Edit (double-click for editor-enabled types; special two-step flow for videos via View
  Media > Edit Media), Move, Copy, Rename (special flow for videos), Replace (preserves sharing/links;
  **not supported** for discovery boards, document templates, media/ZIP/video/audio files, notification
  templates, Slides presentations, or Worksheets workbooks/templates; replacement must match original
  file type; cannot be undone; original replaced file isn't retained) (raw pp.9-10).
- **Navigation pane customization**: users can set a default home view, reorder/hide standard filters, and
  pin up to **10 folders visible** (100 total, including hidden) via the Settings icon (raw p.11).
- **Supported general file types** in Drive: BMP, CSV, DOC, DOCX, DWXF (Workday Docs templates), GIF,
  HTM, HTML, JPEG, JPG, JWF, LPXF (Slides presentations), NDXF (Notification Designer templates), PDF,
  PNG, PPT, PPTX, SVG, TIF, TIFF, TSV, WXF (Worksheets workbooks), XLS, XLSM, XLSX, XLTM, XLTX. This
  list excludes discovery boards (auto-supported) and media files (gated by the Workday Media Cloud
  Terms and Conditions order form) (raw p.12).
- File-type-specific behavior highlights: uploading XLS/XLSX/CSV/HTML auto-creates a companion
  Worksheets workbook (HTML only if it contains tables); Drive has no built-in viewer for XLS/XLSX/XLSM/
  PPT/PPTX/CSV/HTML/BMP/SVG/TIF/TIFF — these must be downloaded to view; password-protected DOC/
  DOCX previews aren't supported, and password-protected Excel files can't be auto-converted to
  workbooks; ZIP uploads are supported only as SCORM/AICC learning packages (used by Workday
  Learning) and only when Workday Media Cloud is enabled (raw pp.12-16).
- **File permission matrix** (raw pp.16-18): Can View/Can Comment permission holders can copy/
  download only if the owner enabled that option when sharing; Can Comment adds workbook comment
  ability; Can Edit adds add-to-folder, share (if owner allowed), edit content, rename, move, replace;
  Owner adds transfer ownership and owner-level sharing/copying settings.
- **Folder permission matrix** (raw pp.18-20): Can Edit is required for most folder-structural actions
  (create subfolder, upload/create files, share folder, unshare contributors, change contributor
  permissions, rename, move); Owner-only actions include transfer ownership (up to 1,000 items across
  folders, admin-only for bulk), advanced/editor sharing setting changes, remove-to-trash, and restore.
  Folder uploads (e.g., via Cyberduck) are **not supported** — only individual files can be uploaded.
- **Mobile app differences**: iOS Drive app natively views PDF, DOC, DOCX, JPEG, JPEG2000, TIFF, PICT,
  GIF, PNG, BMP, ICO, QuickTime, Apple ICNS, video, and packaged content (XLS/XLSX need a third-party
  app); Android natively views PDF, JPG, JPEG, PNG, GIF, TIFF, BMP, and video (DOC/DOCX/XLS/XLSX
  need a third-party app). Conversion to workbook is available from the mobile Actions menu (raw
  pp.20-21).

## Open questions

- The guide doesn't specify the maximum file size for general Drive uploads (only per-product-surface
  limits appear in other guides, e.g., Slides images).
- Not covered: retention policy specifics for Trash (how long items remain before administrator
  permanent deletion becomes necessary/available).
