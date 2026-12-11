---
id: REQ-CI-CDI
title: Requirements — Current Device Inventory
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Current Device Inventory"
last_updated: 2026-10-28
review_due: TBC
---

# Requirements — Current Device Inventory

**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *Current Device Inventory*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.

## REQ-CI-CDI-001 — Current Device Inventory - View Summary Cards

**User story:** As a user, I can see fleet summary stats so that I understand overall inventory at a glance.

**Acceptance criteria:**

1. The page displays two summary cards:
   - Total devices - count of all devices
   - Total cash in fleet - sum of cash across all devices, formatted as USD with no decimals

## REQ-CI-CDI-002 — Current Device Inventory - Drill-Down Navigation

**User story:** As a user, I can drill from region to branch to device so that I can explore inventory at any level.

**Acceptance criteria:**

1. The default view level is regions.
2. Drill-down is performed using the breadcrumb navigation: clicking a breadcrumb link or its down-arrow opens a picker menu.
3. At the regions level, a region picker menu lists all regions; selecting one drills into its branches.
4. At the branches level, a branch picker menu lists the selected region's branches; selecting one drills into its devices.
5. The user can jump directly to any region or branch via these menus.
6. A breadcrumb path ('All regions > Region > Branch') allows navigating back up to any level, and each level displays a count chip.
7. The device level does not drill down further.

## REQ-CI-CDI-003 — Current Device Inventory - Denomination Breakdown Chart

**User story:** As a user, I can see inventory broken down by denomination so that I understand cash composition.

**Acceptance criteria:**

1. The view displays a stacked bar chart where each segment represents a denomination in dollar value.
2. Supported denominations are notes ($100, $50, $20, $10, $5, $1) and coins ($0.25, $0.10, $0.05, $0.01).
3. The Y-axis is abbreviated in thousands (k).
4. The legend shows only denominations present in the current data.
5. Bars are display-only; drill-down is performed via the breadcrumb navigation, not by clicking bars.
6. The chart caption reads 'Use the navigation above to drill down' at region/branch levels and 'Each bar shows denomination breakdown for a device' at device level.

## REQ-CI-CDI-004 — Current Device Inventory - Denomination Tooltip

**User story:** As a user, I can hover over a bar so that I can see per-denomination values and the total.

**Acceptance criteria:**

1. Hovering a bar displays a tooltip listing each denomination's dollar value, color-matched to the chart.
2. The tooltip displays a summed Total for that bar.

## REQ-CI-CDI-005 — Current Device Inventory - Filter by Device Type

**User story:** As a user, I can filter by device type so that I can focus on ATMs or TCRs.

**Acceptance criteria:**

1. A Device Type pill selector offers: Both (default), ATMs Only, TCRs Only.
2. The filter applies at all drill levels.
3. Coin Dispensers are always excluded as standalone entries.

## REQ-CI-CDI-006 — Current Device Inventory - Search

**User story:** As a user, I can search by name so that I can quickly find a region, branch, or device.

**Acceptance criteria:**

1. A search box filters the current level's items by name, case-insensitive.
2. The search input clears automatically when drilling to a different level.

## REQ-CI-CDI-007 — Current Device Inventory - TCR Coin Dispenser Aggregation

**User story:** As a user, I can see a TCR's linked coin inventory included so that totals are complete.

**Acceptance criteria:**

1. Coin Dispensers are not shown as separate entries.
2. A Coin Dispenser's inventory is rolled into its linked TCR.
3. TCR device labels are suffixed with '(+ coins)'.
