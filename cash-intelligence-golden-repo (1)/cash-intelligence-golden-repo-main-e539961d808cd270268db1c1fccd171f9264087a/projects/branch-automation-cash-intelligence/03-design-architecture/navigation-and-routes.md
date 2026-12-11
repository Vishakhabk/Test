---
id: ARC-KIN-CI-001
title: Navigation and Routes
artifact_type: navigation-spec
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Dashboard"
  - "SRC-CONF-CIR-001 §Roles & Access Control"
last_updated: 2026-10-28
review_due: TBC
---


# Navigation and Routes

**Source-backed.** Only what the source states.

## Navigation groups
- "My institution" navigation — contains the analytics pages (`REQ-CI-ROLE-001/002`).
- "Admin" section — contains Settings; Admin only (`REQ-CI-ROLE-001/002`).
- For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`).

## Routes stated (`REQ-CI-DASH-002`)

| Widget | Route |
|---|---|
| Current device inventory | `/inventory` |
| Historical EOD inventory | `/historical` |
| ATM cash replenish history | `/replenish-history` |
| Cash order management | `/forecasting` |
| Overstock analysis | `/overstock` |
| TCR device health | `/health` |
| Device usage | `/usage` |

Routes for Branch Cash Positioning, TCR Usage Health, Settings, Profile and the Dashboard itself are not stated (OQ-004).

## Common page patterns stated across sections
- Breadcrumb drill-down Region → Branch → Device with picker menus and count chips; device level does not drill further.
- Period presets with Custom start/end date pickers (presets vary by page; see per-area requirement files).
- Device Type pill: Both (default), ATMs Only, TCRs Only (Current Device Inventory, Historic EOD Inventory, Overstock Analysis).
- Responsive widget grid: 1 column xs, 2 md, 3 lg (`REQ-CI-DASH-001`).
- Y-axis abbreviated in thousands (k); tooltips currency-formatted.
- Tables: sortable; pagination 10/25/50/100; empty-state message when nothing is flagged.
