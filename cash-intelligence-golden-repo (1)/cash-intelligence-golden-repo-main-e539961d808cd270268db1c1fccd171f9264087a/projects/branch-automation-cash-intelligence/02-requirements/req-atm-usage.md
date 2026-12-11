---
id: REQ-CI-AUSE
title: Requirements — ATM Usage
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §ATM Usage"
last_updated: 2026-10-28
review_due: TBC
---

# Requirements — ATM Usage

**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *ATM Usage*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.

## REQ-CI-AUSE-001 — ATM Usage - Drill-Down Navigation

**User story:** As a user, I can drill from region to branch to device so that I can scope usage analysis.

**Acceptance criteria:**

1. The page includes ATM devices only.
2. The default view level is regions.
3. Region and branch are selected via breadcrumb dropdown picker menus, each showing a count chip.
4. The device level does not drill down further.
5. All panels react to the selected scope.

## REQ-CI-AUSE-002 — ATM Usage - Date Range

**User story:** As a user, I can choose a period so that I can focus my analysis.

**Acceptance criteria:**

1. Period presets are available: 30, 60, 90, 120, and 180 days, defaulting to 90 days.
2. Custom Start and End date pickers override the preset and add a 'Custom' option.

## REQ-CI-AUSE-003 — ATM Usage - Geographic Heat Map

**User story:** As a user, I can see transaction volume by location so that I can spot hotspots.

**Acceptance criteria:**

1. A geographic map displays a circle marker per branch, scoped to the current selection.
2. Marker size and color scale with transaction volume, categorized as Low (navy), Medium (teal), and High (purple), with a legend.
3. The map auto-fits its bounds to the visible markers.
4. A marker popup shows branch name, region, transaction count, and device count.

## REQ-CI-AUSE-004 — ATM Usage - Line Chart

**User story:** As a user, I can see transaction trends over time so that I can see patterns.

**Acceptance criteria:**

1. The user can toggle between Heat map and Line chart views.
2. The line chart plots daily transaction counts per region, branch, or device according to the current drill level, over the selected date range.

## REQ-CI-AUSE-005 — ATM Usage - Transaction Breakdown Drill-Down

**User story:** As a user, I can click a chart point so that I can see that day's breakdown.

**Acceptance criteria:**

1. Clicking a point on the line chart opens a dialog for that date.
2. The dialog shows Deposits, Dispenses, and Total per item (region, branch, or device according to the current level).
3. The dialog includes a summed Total row when more than one item is shown.

## REQ-CI-AUSE-006 — ATM Usage - Low & High Usage Devices

**User story:** As a user, I can see outlier devices so that I can act on utilization.

**Acceptance criteria:**

1. Two tables are displayed: Bottom 5% (low usage) and Top 5% (high usage) by total transactions within the current scope and window.
2. Low usage totals are shown in an error color; high usage totals in a success color.
3. Columns are: Device, Type, Branch/Site, and Total Txns.

## REQ-CI-AUSE-007 — ATM Usage - Export Transactions CSV

**User story:** As a user, I can download transaction data so that I can analyze it externally.

**Acceptance criteria:**

1. A 'Download transactions CSV' action exports per day, device, and denomination Deposited, Dispensed, and Net values.
2. A per-device daily total row is included; denominations with no activity are skipped.
3. Scope and period metadata are included.
4. The filename follows the pattern 'Meridian Bank ATM Deposit-Dispense {date}.csv'.
