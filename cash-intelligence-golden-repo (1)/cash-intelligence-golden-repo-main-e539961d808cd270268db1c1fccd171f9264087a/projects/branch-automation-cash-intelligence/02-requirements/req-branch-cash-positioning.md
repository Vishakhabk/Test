---
id: REQ-CI-BCP
title: Requirements — Branch Cash Positioning
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Branch Cash Positioning"
last_updated: 2026-10-28
review_due: TBC
---

# Requirements — Branch Cash Positioning

**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *Branch Cash Positioning*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.

## REQ-CI-BCP-001 — Branch Cash Positioning - Drill-Down & Interval

**User story:** As a user, I can scope by region and branch and choose an interval so that I can focus the analysis.

**Acceptance criteria:**

1. The default view lists branches; a region picker filters to a region, and clicking a branch row drills into that branch.
2. An Interval control offers presets 30, 60, 90, 120, and 180 days, defaulting to 90 days.
3. Custom Start and End date pickers override the preset and add a 'Custom' option.
4. All panels respect the selected scope and interval.

## REQ-CI-BCP-002 — Branch Cash Positioning - Summary Metrics

**User story:** As a user, I can see positioning summary metrics so that I can gauge the scale of the issue.

**Acceptance criteria:**

1. A 'Flagged branches' card shows the count of flagged branches, captioned with the flagging rule (variance threshold, overstocked TCR, branch not overstocked overall).
2. An 'Overstocked TCRs' card shows the total overstocked TCRs within flagged branches.
3. A 'Low-share devices at risk' card shows the number of low-share devices projected to run empty within a week.

## REQ-CI-BCP-003 — Branch Cash Positioning - Flagged Branches Table

**User story:** As a user, I can review flagged branches so that I can act on uneven cash distribution.

**Acceptance criteria:**

1. The table lists only flagged branches.
2. Columns are: Branch, Region, Cash share discrepancy (shown with a percentage and bar), and Flags.
3. Flags are shown as chips: 'Uneven distribution', 'N overstocked TCR(s)', and 'N running empty'.
4. Columns Branch, Region, Cash share discrepancy, and Flags are sortable, defaulting to discrepancy descending.
5. Clicking a row drills into the branch; an empty-state message is shown when no branches are flagged.

## REQ-CI-BCP-004 — Branch Cash Positioning - Branch Flagging Logic

**User story:** As a system, I flag branches with uneven cash distribution so that users can rebalance.

**Acceptance criteria:**

1. Cash share spread is computed across a branch's devices that are NOT on a scheduled order, using average inventory over the interval.
2. A branch is flagged only when the spread is at or above the configurable branch cash variance threshold AND the branch has at least one overstocked TCR AND the branch as a whole is not overstocked.
3. Overstock flagging mirrors the Overstock Analysis rule (acceptable discrepancy subtracted before comparison).
4. Devices on a scheduled order are excluded from the variance calculation.

## REQ-CI-BCP-005 — Branch Cash Positioning - Per-Device Cash Positioning

**User story:** As a user, I can drill into a branch so that I can see per-device cash positioning.

**Acceptance criteria:**

1. The drill-down table shows, per device: Device, Type, Average inventory, Avg share of branch cash (with a bar), and Average overstocked by.
2. Low-share devices (below the branch average share) are highlighted.
3. Average inventory and share are averaged over the selected interval.

## REQ-CI-BCP-006 — Branch Cash Positioning - Cash Rebalancing Recommendation

**User story:** As a user, I can see recommended cash moves so that each device can run the target number of days.

**Acceptance criteria:**

1. Each device's target equals its average daily usage multiplied by the configurable rebalance target days (with a minimum working balance floor).
2. Surplus devices fund deficit devices first; any remaining deficit is drawn from the branch vault down to its minimum; transfers are rounded to the nearest $100.
3. A 'Current vault total' input lets the user provide the branch vault balance; available cash respects the branch vault minimum.
4. Recommended moves are listed as Move from, Move to, and Amount.
5. A chip indicates vault cash drawn, and a shortfall chip indicates when an external cash order is needed to reach the target.
6. When no moves are needed, a message states every device already holds enough cash for the target days.
