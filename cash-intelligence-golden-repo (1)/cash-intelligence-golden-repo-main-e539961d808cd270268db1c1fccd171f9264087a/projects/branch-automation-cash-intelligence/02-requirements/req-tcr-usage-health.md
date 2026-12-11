---
id: REQ-CI-TUH
title: Requirements — TCR Usage Health
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §TCR Usage Health"
last_updated: 2026-10-28
review_due: TBC
---

# Requirements — TCR Usage Health

**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *TCR Usage Health*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.

> Note: the source uses both *TCR Device Health* / *TCR Usage Health* (section headings) and *TCR/TCD Maintenance Status* / *TCR/TCD Usage and Health* (page titles and role-access wording) for the same pages. Both forms are retained as written. See `assumptions-dependencies-open-questions.md` OQ-003.

## REQ-CI-TUH-001 — TCR Usage Health - Drill-Down & Date Range

**User story:** As an analyst, I can scope by region and branch and choose a period so that I can focus the usage analysis.

**Acceptance criteria:**

1. The page includes TCR devices only.
2. Breadcrumb navigation drills region to branch.
3. A Period pill offers 7/30/60/90/180 days plus Custom, with Start and End date pickers.
4. The gauge, table, and exports respect the current scope and period.
5. Service Providers see only the device models they service; all other roles see every device.

## REQ-CI-TUH-002 — TCR Usage Health - Uptime vs Utilization Gauge

**User story:** As an analyst, I can see the distribution of TCRs across health and utilization quadrants so that I can identify problem groups.

**Acceptance criteria:**

1. A four-quadrant chart categorizes TCRs by health (uptime at or above 97%) and utilization (transactions at or above the median vs below).
2. Each quadrant spans a fixed 90 degrees; its size scales with device count.
3. Slices and legend chips are clickable and show counts.
4. Selecting a quadrant reveals the detail table for that group.

## REQ-CI-TUH-003 — TCR Usage Health - Quadrant Detail Table

**User story:** As an analyst, I can list the TCRs in a selected quadrant so that I can inspect per-device metrics.

**Acceptance criteria:**

1. The table is shown after selecting a quadrant slice or legend chip.
2. Columns are: Device (with an 'Imbalanced' warning chip when left/right usage differ by more than 30), Branch, Transactions, Errors (clickable when greater than 0), Uptime %, Downtime (Min), Left Side Usage, Right Side Usage, and Access Usage.
3. All columns are sortable, defaulting to Transactions descending; imbalanced rows are highlighted.
4. An empty-state message is shown when no TCRs are in the group for the current scope and period.

## REQ-CI-TUH-004 — TCR Usage Health - Error Details Dialog

**User story:** As an analyst, I can open a device's errors grouped by message so that I can investigate recurring faults.

**Acceptance criteria:**

1. Clicking an error badge opens a dialog grouping errors by message with Occurrences, Total Downtime (Min), and Error Descriptions.
2. A 'View Details' control expands to individual occurrences with an index, formatted date & time, and per-occurrence downtime.
3. An empty-state message is shown when no errors are recorded for the device.

## REQ-CI-TUH-005 — TCR Usage Health - Export Transactions CSV

**User story:** As an analyst, I can download deposit and dispense data by denomination so that I can reconcile offline.

**Acceptance criteria:**

1. A CSV export includes Date, Device, Branch, Denomination, Deposited, Dispensed, and Net for the scoped TCRs and window.
2. Denominations $100 through $0.01 are included, skipping denominations with no activity.
3. A per-device daily 'Total (all denominations)' row is included, along with scope/period metadata.
4. The filename follows the pattern 'Meridian Bank TCR Deposit-Dispense {date}.csv'.

## REQ-CI-TUH-006 — TCR Usage Health - Export Usage Report

**User story:** As an analyst, I can download a per-device usage report so that I can review utilization and errors.

**Acceptance criteria:**

1. A CSV export includes Device, Type, Model, Connected to Hub, Communication Mode, Branch, Chart Group (quadrant), Transactions, Notes Moved, Downtime %, Left/Right/Access Usage %, L/R Imbalanced, Severity 3 and Severity 2 error counts, and the most common Severity 3 and Severity 2 error.
2. Scope and period metadata are included.
3. The filename follows the pattern 'Meridian Bank TCR-TCD Usage Report {date}.csv'.
