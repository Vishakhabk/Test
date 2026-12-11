---
id: REQ-CI-DASH
title: Requirements — Dashboard
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Dashboard"
last_updated: 2026-10-28
review_due: TBC
---

# Requirements — Dashboard

**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *Dashboard*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.

## REQ-CI-DASH-001 — Dashboard - View Summary Layout

**User story:** As a cash operations user, I can view an at-a-glance dashboard so that I can assess fleet cash status across all views at once.

**Acceptance criteria:**

1. The page displays a 'Dashboard' heading with descriptive subtext.
2. Widgets are arranged in a responsive grid:
   - 1 column on mobile (xs)
   - 2 columns on medium screens (md)
   - 3 columns on large screens (lg)
3. The page renders seven summary widgets: Current device inventory, Historical EOD inventory, ATM cash replenish history, Cash order management, Overstock analysis, TCR device health, and Device usage.
4. Each widget displays an icon, a title, and a divider above its content.

## REQ-CI-DASH-002 — Dashboard - Navigate to Detail Pages

**User story:** As a user, I can click any widget so that I can open its corresponding full detail page.

**Acceptance criteria:**

1. Each widget is a single clickable action area.
2. Widget navigation routes are:
   - Current device inventory to /inventory
   - Historical EOD inventory to /historical
   - ATM cash replenish history to /replenish-history
   - Cash order management to /forecasting
   - Overstock analysis to /overstock
   - TCR device health to /health
   - Device usage to /usage

## REQ-CI-DASH-003 — Dashboard - Current Inventory Widget

**User story:** As a user, I can see total cash on hand so that I know the fleet-wide cash position.

**Acceptance criteria:**

1. The widget displays total cash across all devices, formatted as USD with no decimal places.
2. The widget lists the top 3 devices by cash on hand.
3. Each listed device shows device name, branch name, and cash amount.

## REQ-CI-DASH-004 — Dashboard - Historical EOD Widget

**User story:** As a user, I can view end-of-day cash trends by region so that I can spot patterns over time.

**Acceptance criteria:**

1. The widget displays a line chart of end-of-day cash totals per region over the last 10 days.
2. One line is shown per region.
3. Tooltip values are currency-formatted; the Y-axis is abbreviated in thousands (k).

## REQ-CI-DASH-005 — Dashboard - ATM Cash Replenish History Widget

**User story:** As a user, I can see ATM over-ordering and its cost so that I can spot inefficiency.

**Acceptance criteria:**

1. The widget displays two metrics for the last 90 days:
   - Flagged ATMs - count of ATMs exceeding the unscheduled order threshold
   - Cost of unscheduled orders - total unscheduled orders multiplied by the configurable per-order cost
2. The widget lists the top 3 flagged ATMs by unscheduled order count, showing device name, branch, and count, in an alert (error) color.
3. When no ATMs are flagged, the widget displays 'None flagged'.

## REQ-CI-DASH-006 — Dashboard - Cash Order Management Widget

**User story:** As a user, I can see ATMs needing loading or acceptor emptying so that I can prioritize.

**Acceptance criteria:**

1. The 'Need loading' section lists the top 3 ATMs projected to run empty before their next scheduled order.
2. The 'Acceptor emptying' section lists the top 3 ATMs projected to reach bill acceptor capacity, showing days until full (or 'Full now').
3. Each listed device shows device name, branch, and the relevant metric.
4. When a section has no urgent devices, it displays 'None urgent'.

## REQ-CI-DASH-007 — Dashboard - Overstock Analysis Widget

**User story:** As a user, I can see total cash overage so that I can identify overstocked devices.

**Acceptance criteria:**

1. The widget displays total cash overage (USD) across flagged devices, accounting for per-device acceptable-discrepancy rules.
2. The widget shows the flagged device count and the top 3 worst average discrepancies.
3. Each listed device shows device name, branch, and average discrepancy in a warning color.
4. When no devices are flagged, the widget displays 'None flagged'.

## REQ-CI-DASH-008 — Dashboard - TCR Device Health Widget

**User story:** As a user, I can see TCR device health status so that I can act on issues.

**Acceptance criteria:**

1. The widget displays summary chips for Downtime, Maintenance, and Proactive counts, calculated for TCR devices only using their configurable thresholds.
2. The widget lists the top 3 TCR devices with the longest current downtime, formatted in hours and minutes.
3. When no devices are in extended downtime, the widget displays 'No devices in extended downtime'.

## REQ-CI-DASH-009 — Dashboard - Device Usage Widget

**User story:** As a user, I can see the least-used devices so that I can evaluate utilization.

**Acceptance criteria:**

1. The widget lists the 5 least-used non-coin-dispenser devices over the last 90 days by transaction count.
2. Each listed device shows device name, branch, and transaction count.
