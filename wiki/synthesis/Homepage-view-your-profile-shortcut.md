---
title: Homepage "View Your Profile" shortcut
type: synthesis
updated: 2026-07-20
sources:
  - "[[wiki/sources/Admin-guide-manage-workday]]"
  - "[[raw/Admin-Guide-Manage-Workday (1).pdf]]"
tags: [hcm, people-experience, home-page, worker-profile]
---

# Homepage "View Your Profile" shortcut

**Verdict:** Yes — Workday supports a direct path to the worker's own profile from Home, including a
delivered **View Your Profile** card. Customers who "can't find a solution" are often looking past
delivered People Experience cards, unpublished cards, or missing security — not a missing product
capability.

## Delivered Home solution

People Experience Home includes a **Recommended For You** section that Workday auto-populates with
two cards, one of which is **View Your Profile** (see [[wiki/sources/Admin-guide-manage-workday]],
Reference: Home Page Sections / Reference: HCM Cards).

| Aspect | Detail |
|---|---|
| Card | View Your Profile |
| Purpose | Workers view/manage information on their own profile |
| Home section | Recommended For You |
| Linked task | View Worker Profile |
| Security domains | Current Staffing Information; Worker Data: Public Worker Reports |
| Display | Always (unless unpublished / custom schedule) |
| Admin edits | Title, subtitle, custom schedule |

Admin path: enable People Experience → Home Cards Workspace (System Admin Hub) → ensure the card is
**added and published**. Unpublishing removes the section's auto cards.

## Other built-in access paths (not Home-body shortcuts)

- **Profile photo menu → View Profile** — always-available header control that "Displays your profile"
  (Reference: Core Navigation).
- **Quick Actions** (Home top strip) — admin-configured list of up to 10 tasks/reports/external links
  (`Configure Quick Actions` / View Quick Actions in System Admin Hub). Useful for high-visibility
  one-click actions; delivered seed list emphasizes time/pay/feedback/org chart, not View Profile —
  admins can still add eligible tasks where appropriate.
- **Shortcuts / Saved / Favorites** — user- or admin-managed shortcuts (Quick Access / global nav
  Saved section), gated by `Disable My Shortcuts In Quick Access` on Edit Tenant Setup - System and
  by Configure My Shortcuts by Admin exclusions.

## Why investigations often fail

- People Experience / Home Cards not enabled, or View Your Profile unpublished.
- Worker lacks View Worker Profile / Current Staffing Information / Public Worker Reports access → card
  hidden (cards only show when the user has domain + linked-task security).
- Looking for a free-form "button anywhere on Home" — section placement on Home is **not** freely
  rearrangeable (FAQ: Workday Home); only some sections (e.g. Work Tools order) are configurable.
- Global Navigation Sidebar opt-in removes Your Top Apps from Home — changes where shortcuts live,
  not whether profile access exists.

## Claims

- Workday delivers a **View Your Profile** Home card in Recommended For You that links to View Worker
  Profile and displays Always by default (`raw/Admin-Guide-Manage-Workday (1).pdf`, Reference: HCM
  Cards / Reference: Home Page Sections).
- Clicking the profile photo exposes **View Profile** as a core navigation option
  (`raw/Admin-Guide-Manage-Workday (1).pdf`, Reference: Core Navigation).
- Home cards require both card-domain security and access to the linked task/report; otherwise they do
  not display (`raw/Admin-Guide-Manage-Workday (1).pdf`, Concept: Home Page Cards).

## Open questions

- Whether **View Worker Profile** (or an equivalent) can be added as a Quick Action item in every
  tenant/release — the delivered Quick Actions seed list does not name it; confirm in-tenant on
  Configure Quick Actions.
- Exact UX for "View Your Profile" when Global Navigation Sidebar is enabled vs. classic Home layout
  (sources describe section behavior but not a side-by-side screenshot of this card).
