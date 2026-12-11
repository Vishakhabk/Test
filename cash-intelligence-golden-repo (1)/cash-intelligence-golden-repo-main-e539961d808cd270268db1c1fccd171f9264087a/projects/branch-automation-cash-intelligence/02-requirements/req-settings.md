---
id: REQ-CI-SET
title: Requirements — Settings
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Settings"
last_updated: 2026-10-28
review_due: TBC
---

# Requirements — Settings

**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *Settings*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.

## REQ-CI-SET-001 — Settings - TCR Maintenance Downtime Threshold

**User story:** As an admin, I can set the downtime threshold so that TCR downtime flagging matches our policy.

**Acceptance criteria:**

1. A slider sets the downtime threshold in minutes, ranging 30 to 4320, in steps of 30.
2. Marks are shown at 30m, 4h, 12h, 24h, 48h, and 72h; the label formats to hours/minutes.
3. The value drives TCR Device Health downtime flagging.

## REQ-CI-SET-002 — Settings - Preventative Maintenance Threshold Rules

**User story:** As an admin, I can manage preventative maintenance rules and their alerts so that devices are flagged and the right people are notified.

**Acceptance criteria:**

1. The user can add, edit, and delete rules.
2. Each rule has a name, a 'notes moved' number, and assigned devices.
3. Each rule includes alert configuration:
   - Recipient emails (entered as chips, validated and de-duplicated; recipients need not be existing users)
   - Alert frequency (Every day, Once a week, Every 2 weeks, Once a month)
   - Alert time (HH:mm, client local time)
4. Rules drive Device Health preventative maintenance flagging and the maintenance alert emails.

## REQ-CI-SET-003 — Settings - Proactive Service Threshold Rules

**User story:** As an admin, I can manage proactive service rules so that devices with frequent errors are flagged.

**Acceptance criteria:**

1. The user can add, edit, and delete rules.
2. Each rule has a name, a rule type (Severity or Error Code), a severity (Low/Medium/High), a frequency over 7 days (minimum 1), and assigned devices.
3. When the rule type is Error Code, one or more trigger error codes can be selected, grouped by the assigned devices' models.
4. Rules drive Device Health proactive service flagging.

## REQ-CI-SET-004 — Settings - Overstock Thresholds

**User story:** As an admin, I can configure overstock thresholds so that overstock flagging matches our policy.

**Acceptance criteria:**

1. A slider sets the dispense-exceeds count, ranging 1 to 30.
2. A currency input sets the average discrepancy threshold.
3. A slider sets the overstock lookback days, ranging 14 to 180.

## REQ-CI-SET-005 — Settings - Acceptable Discrepancy Rules

**User story:** As an admin, I can manage acceptable discrepancy rules so that expected discrepancies are excluded from overstock flagging.

**Acceptance criteria:**

1. The user can add, edit, and delete rules.
2. Each rule has a name, an acceptable dollar amount, and assigned devices.
3. The acceptable amount is subtracted from a device's average discrepancy before overstock flagging.

## REQ-CI-SET-006 — Settings - Cash Order Thresholds

**User story:** As an admin, I can configure cash order thresholds so that forecasting flags devices appropriately.

**Acceptance criteria:**

1. A slider sets the days-until-empty threshold, ranging 1 to 10 (Branch Cash Level Status).
2. A slider sets the bill acceptor days-until-full threshold, ranging 1 to 10.
3. ATM Cash Level Status requires no configuration; ATMs are flagged when projected empty before their next scheduled order.

## REQ-CI-SET-007 — Settings - Vault Minimum Rules

**User story:** As an admin, I can manage vault minimum rules so that available vault cash is deducted from order recommendations.

**Acceptance criteria:**

1. The user can add, edit, and delete rules.
2. Each rule has a name, a minimum dollar amount, and assigned branches.
3. Vault cash above the minimum is deducted from order recommendations for those branches.

## REQ-CI-SET-008 — Settings - ATM Replenish Order Schedules

**User story:** As an admin, I can manage ATM replenish schedules so that forecasting knows next-order dates and can flag off-schedule orders.

**Acceptance criteria:**

1. The user can add, edit, and delete schedules.
2. Each schedule has a name, a frequency (Daily/Weekly/Every 2 weeks/Monthly), a scheduled day of week (disabled when Daily), per-denomination note counts with computed values and totals, and assigned ATMs.
3. Schedules drive next-order dates and ATM flagging in Cash Order Management.

## REQ-CI-SET-009 — Settings - ATM Replenish History Thresholds

**User story:** As an admin, I can configure replenish history thresholds so that off-schedule ordering is flagged and costed.

**Acceptance criteria:**

1. A slider sets the unscheduled order threshold, ranging 0 to 15 (flag ATMs with more than N unscheduled orders).
2. A slider sets the unscheduled order cost, ranging $0 to $1000 in steps of $25.
