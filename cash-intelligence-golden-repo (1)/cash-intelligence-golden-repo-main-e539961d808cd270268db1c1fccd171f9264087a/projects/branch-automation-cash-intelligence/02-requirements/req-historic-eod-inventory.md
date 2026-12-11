---
id: REQ-CI-HEOD
title: Requirements — Historic EOD Inventory
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Historic EOD Inventory"
last_updated: 2026-10-28
review_due: TBC
---

# Requirements — Historic EOD Inventory

**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *Historic EOD Inventory*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.

## REQ-CI-HEOD-001 — Historic EOD Inventory - View EOD Trend Chart

**User story:** As a user, I can view aggregate end-of-day balances over time so that I can see trends.

**Acceptance criteria:**

1. The view displays a multi-line chart of EOD totals over the selected date range.
2. One line is shown per region, branch, or device depending on the current drill level.
3. The Y-axis is abbreviated in thousands (k) and tooltip values are currency-formatted.
4. The chart is hidden when the selected range is a single day.

## REQ-CI-HEOD-002 — Historic EOD Inventory - Drill-Down Navigation

**User story:** As a user, I can drill from region to branch to device so that I can analyze at any level.

**Acceptance criteria:**

1. The default view level is regions.
2. Drill-down is performed via breadcrumb dropdown picker menus for region and branch.
3. The user can jump directly to any region or branch via these menus.
4. The breadcrumb path displays a count chip at each level.
5. The device level does not drill down further.

## REQ-CI-HEOD-003 — Historic EOD Inventory - Select Date Range

**User story:** As a user, I can choose a time period so that I can focus my analysis.

**Acceptance criteria:**

1. Preset periods are available: 7, 14, 30, 60, and 90 days, defaulting to 30 days.
2. Custom Start and End date pickers are available.
3. Selecting custom dates overrides the preset period and adds a 'Custom' option to the period selector.

## REQ-CI-HEOD-004 — Historic EOD Inventory - Filter by Device Type

**User story:** As a user, I can filter by device type so that I can focus on ATMs or TCRs.

**Acceptance criteria:**

1. A Device Type selector offers: Both (default), ATMs Only, TCRs Only.
2. The filter applies at all drill levels.

## REQ-CI-HEOD-005 — Historic EOD Inventory - Denomination Breakdown Table

**User story:** As a user, I can see per-device EOD denomination detail so that I can inspect composition.

**Acceptance criteria:**

1. The denomination breakdown table is shown only at the device level.
2. The table is collapsible.
3. Columns are: Date, Device, EOD Total, and each denomination ($100 through $0.01).
4. The table is paginated with options of 10, 25, 50, and 100 rows per page, defaulting to 25.

## REQ-CI-HEOD-006 — Historic EOD Inventory - Export to CSV

**User story:** As a user, I can export EOD data to CSV so that I can analyze it externally.

**Acceptance criteria:**

1. An 'Export to CSV' action downloads a file named 'Meridian Bank End of Day Totals Report.csv'.
2. Columns are: Date, Region, Branch, Device, Type, End of day total, and each denomination ($100 through $0.01).
3. Coin dispensers are merged into their linked TCR and not exported as separate rows.
4. The export covers the selected date range.

## REQ-CI-HEOD-007 — Historic EOD Inventory - Download Audit Report

**User story:** As a user, I can download a branded audit report so that I can share a print-ready EOD summary.

**Acceptance criteria:**

1. A 'Download audit report' action opens a printable, Kinective-branded report titled '{Client} End of Day Totals Report'.
2. The report has a repeating branded header and footer on each printed page.
3. Columns are: Date, Region, Branch/Site, Device, Type, and End of day total (no denomination columns).
4. The report displays the period, generated timestamp, record count, and a note that coin dispensers are included in linked TCR totals.
5. Coin dispensers are merged into their linked TCR and not shown as separate rows.

## REQ-CI-HEOD-008 — Historic EOD Inventory - TCR Coin Dispenser Merging

**User story:** As a user, I can see a TCR's coin inventory merged in so that EOD totals are complete.

**Acceptance criteria:**

1. Coin dispensers are not shown as separate entries.
2. A coin dispenser's EOD total and denominations are merged into its linked TCR.
3. TCR device labels are suffixed with '(+ coins)'.
4. This merging applies to the chart, denomination table, CSV export, and audit report.
