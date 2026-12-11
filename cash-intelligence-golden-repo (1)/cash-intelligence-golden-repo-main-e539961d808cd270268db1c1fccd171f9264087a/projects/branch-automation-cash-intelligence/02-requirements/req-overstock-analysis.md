---
id: REQ-CI-OSA
title: Requirements — Overstock Analysis
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Overstock Analysis"
last_updated: 2026-10-28
review_due: TBC
---

# Requirements — Overstock Analysis

**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *Overstock Analysis*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.

## REQ-CI-OSA-001 — Overstock Analysis - Drill-Down & Filters

**User story:** As an analyst, I can scope by region, branch, and device, and filter by type and date range so that I can target the analysis.

**Acceptance criteria:**

1. Breadcrumb navigation drills region to branch to device; clicking a table row drills to that device.
2. A Device Type pill offers Both, ATMs Only, TCRs Only.
3. A Period pill offers 30/60/90/120/180 days plus Custom, with Start and End date pickers.
4. The chart and table respect the current scope, device type, and date range.
5. Coin Dispensers are excluded from the analysis.

## REQ-CI-OSA-002 — Overstock Analysis - Summary Metrics

**User story:** As an analyst, I can see overstock summary metrics so that I can gauge the scale of excess cash.

**Acceptance criteria:**

1. A 'Flagged Devices' card shows the count of flagged devices over the configurable overstock lookback period.
2. A 'Total Avg Discrepancy (Flagged)' card shows the summed average discrepancy (USD).
3. An 'Annual Cost of Excess Cash' card estimates cost as total avg discrepancy x (cost of funds % + insurance %) / 100.

## REQ-CI-OSA-003 — Overstock Analysis - Cost of Excess Cash Rate Inputs

**User story:** As an analyst, I can enter cost-of-funds and insurance rates so that I can estimate annual carrying cost.

**Acceptance criteria:**

1. Two percentage inputs (cost of funds and insurance) are provided, each defaulting to 5%.
2. Inputs accept a minimum of 0 and step of 0.25 with a '%' adornment.
3. Changing the rates updates the Annual Cost of Excess Cash card live.

## REQ-CI-OSA-004 — Overstock Analysis - SOD vs Dispensed Chart

**User story:** As an analyst, I can see start-of-day versus dispensed over time so that I can visually spot overstocking.

**Acceptance criteria:**

1. An area chart plots Start of Day and Dispensed series aggregated per date across the current scope.
2. The Y-axis is abbreviated in thousands (k) and tooltip values are currency-formatted.
3. The chart title reflects the current scope.

## REQ-CI-OSA-005 — Overstock Analysis - Flagged Devices Table

**User story:** As an analyst, I can review flagged devices and their discrepancy statistics so that I can act on overstock.

**Acceptance criteria:**

1. A device is flagged when it exceeded SOD fewer than the configurable dispense-exceeds count AND its effective average discrepancy exceeds the configurable average discrepancy threshold over the lookback period.
2. Effective discrepancy subtracts a per-device acceptable discrepancy amount before comparison.
3. Columns are: Device, Type, Region, Branch/Site, # Dispensed > SOD (with days analyzed), Avg Discrepancy, Lowest Discrepancy, and Highest Discrepancy.
4. All columns are sortable, defaulting to Avg Discrepancy descending; pagination options are 10, 25, 50, 100.
5. Clicking a row drills to that device; an empty-state message is shown when none are flagged.
