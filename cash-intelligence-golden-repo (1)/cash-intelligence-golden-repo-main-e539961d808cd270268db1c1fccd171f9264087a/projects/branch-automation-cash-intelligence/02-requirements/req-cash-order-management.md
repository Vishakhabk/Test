---
id: REQ-CI-COM
title: Requirements — Cash Order Management
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Cash Order Management"
last_updated: 2026-10-28
review_due: TBC
---

# Requirements — Cash Order Management

**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *Cash Order Management*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.

## REQ-CI-COM-001 — Cash Order Management - Summary Cards

**User story:** As a user, I can see at-risk counts so that I can gauge urgency.

**Acceptance criteria:**

1. The page displays three summary cards:
   - Devices at risk - count of unique flagged devices, out of the total ATM/TCR device count
   - Critical (<= 3 days) - count of devices projected empty within 3 days, captioned 'Need immediate attention'
   - Bill acceptors filling soon - count of ATMs projected to fill within the configurable days-until-full threshold

## REQ-CI-COM-002 — Cash Order Management - Drill-Down & Search

**User story:** As a user, I can scope by region and branch and search so that I can focus.

**Acceptance criteria:**

1. The default scope is 'All regions'.
2. Region and branch are selected via breadcrumb dropdown picker menus, each showing a count chip.
3. A search box filters by device, branch, or region name.
4. All panels react to the selected scope and search.

## REQ-CI-COM-003 — Cash Order Management - ATM Cash Level Status

**User story:** As a user, I can see ATMs projected empty before their next scheduled order so that I can prevent outages.

**Acceptance criteria:**

1. A sortable, paginated table lists ATMs projected to run empty before their next scheduled order.
2. Columns are: ATM, Branch/Site, Current Inventory, Days Until Empty, and Next Scheduled Order (with schedule name).
3. Days Until Empty is color-coded: error at 3 or fewer days, warning at 7 or fewer, otherwise info; 0 days shows 'Empty now'.
4. Pagination options are 10, 25, 50, and 100 rows.
5. When none are projected empty, an empty-state message is shown.

## REQ-CI-COM-004 — Cash Order Management - Branch Cash Level Status

**User story:** As a user, I can see unscheduled TCRs and ATMs projected empty within N days so that I can order for them.

**Acceptance criteria:**

1. A table lists TCRs and ATMs not tied to a cash order schedule projected to run empty within the configurable days-until-empty threshold.
2. Columns are: Device, Device Type, Branch, Current Inventory, and Days Until Empty.
3. Days Until Empty is color-coded: error at 3 or fewer days, warning at 7 or fewer, otherwise info.
4. A 'New Order Recommendation' action is available.
5. When none qualify, an empty-state message is shown.

## REQ-CI-COM-005 — Cash Order Management - ATM Bill Acceptor Status

**User story:** As a user, I can see ATMs filling up so that I can schedule emptying.

**Acceptance criteria:**

1. A table lists ATMs projected to reach bill acceptor capacity within the configurable days-until-full threshold.
2. Columns are: ATM, Region, Branch/Site, Current inventory (notes), and Days until full.
3. Days until full is color-coded: error at 3 or fewer days, warning at 7 or fewer, otherwise info.
4. When none exceed the threshold, an empty-state message is shown.

## REQ-CI-COM-006 — Cash Order Management - Generate Order Recommendation

**User story:** As a user, I can request an order recommendation for branches so that I can order the right amount.

**Acceptance criteria:**

1. A dialog allows selecting one or more branches/sites via multi-select (only branches with forecasts).
2. For each selected branch, the user can enter the current vault total (seeded default $50,000), with the branch's vault minimum displayed.
3. The user selects a future start and end date; the dialog defaults the range to tomorrow through 14 days out and shows the period length.
4. The recommended order per device equals predicted usage over the period minus current inventory.
5. Available vault funds (vault total minus minimum) are deducted from the branch order total and device orders are scaled down proportionally.
6. Generation is disabled unless at least one branch is selected and the period is at least one day.

## REQ-CI-COM-007 — Cash Order Management - Order Recommendation Results

**User story:** As a user, I can review the recommendation so that I can act on it.

**Acceptance criteria:**

1. A results dialog shows the covered period and, when applicable, a per-branch vault-deduction summary.
2. Per device it shows: Current Inventory, Predicted Usage, Gross Need, Order (After Vault), Distribution %, and $100/$20/$10 bill breakdown.
3. A device fully covered by vault shows 'Covered by vault' instead of an order amount.
4. A totals row summarizes gross need, order total, distribution, and denomination counts when more than one device is shown.

## REQ-CI-COM-008 — Cash Order Management - Export Order Estimate

**User story:** As a user, I can export the recommendation so that I can share it.

**Acceptance criteria:**

1. An 'Export CSV' action downloads a file named 'Meridian Bank Cash Order {date}.csv' and is disabled when there are no results.
2. The file includes metadata (scope and period).
3. Per-device rows include Device, Branch, Current Inventory, Predicted Usage, Recommended Order, and $100/$50/$20/$10/$5/$1 bill counts.
4. A TOTAL row is included.
