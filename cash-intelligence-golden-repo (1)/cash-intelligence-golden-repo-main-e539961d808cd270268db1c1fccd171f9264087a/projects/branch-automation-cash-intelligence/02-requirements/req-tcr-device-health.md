---
id: REQ-CI-TDH
title: Requirements — TCR Device Health
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §TCR Device Health"
last_updated: 2026-10-28
review_due: TBC
---

# Requirements — TCR Device Health

**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *TCR Device Health*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.

> Note: the source uses both *TCR Device Health* / *TCR Usage Health* (section headings) and *TCR/TCD Maintenance Status* / *TCR/TCD Usage and Health* (page titles and role-access wording) for the same pages. Both forms are retained as written. See `assumptions-dependencies-open-questions.md` OQ-003.

## REQ-CI-TDH-001 — TCR Device Health - Summary Cards & Tabs

**User story:** As a service coordinator, I can see health category counts so that I can focus on the right issue.

**Acceptance criteria:**

1. The page is titled 'TCR/TCD Maintenance Status' and includes TCR devices only.
2. Three clickable cards act as tabs, each showing a count:
   - Needs attention now - devices down longer than the configurable downtime threshold
   - Needs preventative maintenance - devices over the configurable notes-moved threshold
   - Proactive service - devices with errors at or above the configurable error frequency threshold in the last 7 days
3. Selecting a card highlights it and drives the table contents.
4. Service Providers see only the device models they service; all other roles see every device.

## REQ-CI-TDH-002 — TCR Device Health - Drill-Down & Search

**User story:** As a user, I can scope by region and branch and search so that I can focus.

**Acceptance criteria:**

1. The default view level is regions.
2. Region and branch are selected via breadcrumb dropdown picker menus, each showing a count chip.
3. A search box filters by device, branch, or region name.
4. The table reacts to the selected scope and search.

## REQ-CI-TDH-003 — TCR Device Health - Flagged Devices Table

**User story:** As a user, I can see flagged TCRs so that I can act.

**Acceptance criteria:**

1. A sortable, paginated table shows the flagged devices for the active tab.
2. Base columns are: Device, Region, Branch/Site, and a value column that changes per tab (Downtime, Notes Moved, or Errors (7d)).
3. The Maintenance tab adds a 'Last Service' column; the Proactive tab adds an 'Errors (30d)' column.
4. Pagination options are 10, 25, 50, and 100 rows.
5. When no devices are flagged, an empty-state message is shown.

## REQ-CI-TDH-004 — TCR Device Health - Sort Table

**User story:** As a user, I can sort the table so that I can prioritize.

**Acceptance criteria:**

1. Sortable columns are: Device, Region, Branch, and the active tab's value column.
2. The default sort is the value column, descending.
3. Clicking a sortable column toggles ascending/descending order.

## REQ-CI-TDH-005 — TCR Device Health - Log Service Record

**User story:** As a user, I can log a service record so that I can track maintenance and clear a flag.

**Acceptance criteria:**

1. Clicking a table row opens a service record dialog for that device.
2. The dialog includes a read-only Maintenance Type auto-set from the active tab (Device down / Preventative / Proactive service), plus Service Date (defaulting to today), Technician Name, Service Notes, and an Upload Service Record file field (pdf, doc, docx, jpg, png).
3. Submitting requires a service date.
4. After submission, the device is removed from the flagged lists.

## REQ-CI-TDH-006 — TCR Device Health - Maintenance Alerting

**User story:** As a service coordinator, I can receive maintenance alerts by email so that I act before a device fails.

**Acceptance criteria:**

1. When an assigned device first breaks a preventative maintenance rule, an initial alert email is sent immediately to the rule's recipients.
2. Recurring reminder alerts are then sent on the rule's configured cadence (daily, weekly, biweekly, or monthly) at the configured time of day (client local time).
3. The alert checker runs on page load and every 4 hours.
4. Rules with no recipient emails are skipped.
5. Alert emails are Kinective-branded and include the device, branch, and rule description; recurring alerts are marked as reminders.
6. When a device's breach is resolved, its alert tracking is cleared so a future breach re-alerts.
