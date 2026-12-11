---
id: REQ-CI-ARH
title: Requirements — ATM Cash Replenish History
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §ATM Cash Replenish History"
last_updated: 2026-10-28
review_due: TBC
---

# Requirements — ATM Cash Replenish History

**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *ATM Cash Replenish History*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.

## REQ-CI-ARH-001 — ATM Cash Replenish History - Drill-Down Navigation

**User story:** As a user, I can drill from region to branch to device so that I can scope the analysis.

**Acceptance criteria:**

1. The page includes ATM devices only.
2. The default scope is 'All regions'.
3. Region and branch are selected via breadcrumb dropdown picker menus; a device is selected by clicking a table row.
4. The breadcrumb path displays a count chip at each level.
5. All panels (summary cards, chart, and table) react to the selected scope.

## REQ-CI-ARH-002 — ATM Cash Replenish History - Select Date Range

**User story:** As a user, I can choose a period so that I can analyze the right window.

**Acceptance criteria:**

1. Period presets are available: 30, 60, 90, 120, and 180 days, defaulting to 90 days.
2. Custom Start and End date pickers are available.
3. Selecting custom dates overrides the preset period and adds a 'Custom' option.

## REQ-CI-ARH-003 — ATM Cash Replenish History - Summary Cards

**User story:** As a user, I can see flagged counts and cost so that I can gauge the problem at a glance.

**Acceptance criteria:**

1. The page displays three summary cards, each with a colored left accent bar and a 'Period' label:
   - Flagged ATMs - count of ATMs exceeding the unscheduled order threshold, with a warning icon and a '> N unscheduled orders' caption
   - Total Unscheduled Orders - sum of unscheduled orders, with an 'across X ATMs in [scope]' caption
   - Total Cost of Unscheduled Orders - total unscheduled orders multiplied by the configurable per-order cost, with an 'N orders x $cost' caption
2. All cards respond to the current breadcrumb scope and date window.

## REQ-CI-ARH-004 — ATM Cash Replenish History - Replenishment vs Cash Order Chart

**User story:** As a user, I can compare actual replenishment to planned orders so that I can spot over- or under-supply.

**Acceptance criteria:**

1. The view displays an area chart over the selected date window for the current scope.
2. The chart plots 'Amount Replenished' (actual) against 'Cash Order Amount' (planned, equal to the configured schedule order value).
3. The Y-axis is abbreviated in thousands (k) and tooltip values are currency-formatted.
4. The chart title reflects the current scope.

## REQ-CI-ARH-005 — ATM Cash Replenish History - Flagged ATMs Table

**User story:** As a user, I can see which ATMs are flagged so that I can act.

**Acceptance criteria:**

1. The table lists only flagged ATMs within the current scope (unscheduled orders over the threshold in the selected window).
2. Columns are: ATM, Branch/Site, Region, Scheduled Day (with schedule name), Total Orders, Scheduled, Unscheduled (emphasized), and Status (Flagged chip).
3. When no ATMs are flagged, an empty-state message is shown.

## REQ-CI-ARH-006 — ATM Cash Replenish History - Sort Flagged Table

**User story:** As a user, I can sort the table so that I can prioritize.

**Acceptance criteria:**

1. Sortable columns are: ATM name, Branch, Region, Total Orders, Scheduled, and Unscheduled.
2. The default sort is Unscheduled, descending.
3. Clicking a sortable column toggles ascending/descending order.

## REQ-CI-ARH-007 — ATM Cash Replenish History - Drill from Table Row

**User story:** As a user, I can click a flagged ATM so that I can focus the view on it.

**Acceptance criteria:**

1. Clicking a table row sets the scope to that device (region, branch, and device).
2. The summary cards and chart narrow to that ATM.

## REQ-CI-ARH-008 — ATM Cash Replenish History - Scheduled vs Unscheduled Classification

**User story:** As a system, I classify each order so that off-schedule orders are identified.

**Acceptance criteria:**

1. An order is classified as 'scheduled' if the ATM's schedule is daily, or if the order's day of week matches the schedule's day.
2. Otherwise the order is classified as 'unscheduled'.
3. ATMs with no schedule have all orders counted as unscheduled.
4. An ATM is flagged when its unscheduled order count exceeds the configurable unscheduled order threshold.
