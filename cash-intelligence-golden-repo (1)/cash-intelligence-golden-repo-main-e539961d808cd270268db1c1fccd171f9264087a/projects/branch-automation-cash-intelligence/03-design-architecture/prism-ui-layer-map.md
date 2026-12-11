---
id: ARC-KIN-CI-004
title: Prism UI-Layer Map — Cash Intelligence Screens
artifact_type: navigation-spec
status: draft
content_state: proposed
owner_role: Lead Product Owner (TBC)
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Dashboard"
  - "SRC-CONF-CIR-001 §Roles & Access Control"
  - "SRC-PRISM-UI-001 ai-resources/design.md §Components"
  - "SRC-CLAUDE-PRISM-001 §Templates"
related_requirements:
  - REQ-CI-DASH-001
  - REQ-CI-DASH-002
  - REQ-CI-ROLE-001
  - REQ-CI-ROLE-003
last_updated: 2026-11-19
review_due: TBC
---


# Prism UI-Layer Map — Cash Intelligence Screens

**Proposed, draft.** Each Cash Intelligence screen mapped to a Prism page template and its principal components,
so that every screen spec starts from the same answer. The screens, routes and common page patterns are the
source's (`navigation-and-routes.md`, `ARC-KIN-CI-001`); the mapping to Prism is this repository's proposal and
needs the Lead Product Owner's and the product design owner's confirmation. Template names come from
`prism-availability.md`; component status from `prism-design-rules.md §Components`. Nothing here adds a
requirement.

## Shell, every signed-in screen

Sidebar with the two navigation groups the source states, "My institution" and "Admin" (`REQ-CI-ROLE-001/002`),
and Topbar with breadcrumb, search and account. Both are shipped **legacy** components. The Service Provider
restriction (`REQ-CI-ROLE-003`) is applied in the navigation data, not in Prism. Theme is set with `data-theme`
on `<html>` from the account menu.

## Screens

| Screen (source name) | Route (`REQ-CI-DASH-002`) | Page template | Principal Prism components | Status of what it needs | Open question |
|---|---|---|---|---|---|
| Dashboard | not stated (OQ-004) | Dashboard | Page heading, Card (stat), Card with chart, responsive widget grid (`REQ-CI-DASH-001`) | Card, Page heading legacy; chart library and theme open (OQ-018) | OQ-017 |
| Current device inventory | `/inventory` | Catalog | Breadcrumb, Segment Group (device type pill), Select and Date picker (period), Data table, Pagination, Empty state | Data table legacy; Table bar not published | OQ-016, OQ-017, OQ-019 |
| Historical EOD inventory | `/historical` | Operations console | Breadcrumb, Segment Group, Date picker, Card (stat), chart, Data table, Pagination | as above | OQ-017, OQ-018 |
| ATM cash replenish history | `/replenish-history` | Operations console | Breadcrumb, Select (period), Date input (start, end), Card (stat) with Badge, chart, Data table with Badge status cells, Pagination | Badge on contract; rest legacy; chart library and theme open | OQ-017, OQ-018 |
| Cash order management | `/forecasting` | Catalog with Object detail | Data table, Toolbar on selection, Drawer or Object detail, Dialog (approve, cancel), Steps if ordering is a sequence | Dialog update in !33 (not in 3.0.0); Drawer legacy; Object detail is a reference-build template | OQ-017, OQ-019 |
| Overstock analysis | `/overstock` | Operations console | Breadcrumb, Segment Group, Card (stat), chart, Data table with Progress ring cells | legacy; chart library and theme open | OQ-017, OQ-018 |
| Branch cash positioning | not stated (OQ-004) | Operations console | Card (stat), chart, Data table | legacy | OQ-017 |
| TCR device health (page title TCR/TCD Maintenance Status, OQ-003) | `/health` | Activity log | Date picker range, Segment Group status filters, Data table of events | legacy | OQ-017 |
| Device usage (ATM usage, OQ-003) | `/usage` | Operations console | Breadcrumb, Select, Card (stat), chart, Data table | legacy; chart library and theme open | OQ-017, OQ-018 |
| TCR usage health | not stated (OQ-004) | Operations console | Filters, Card (stat), chart, Data table with Badge status | legacy | OQ-017 |
| Settings | not stated (OQ-004) | Settings | Fieldset, Field, Number input (thresholds), Switch, Checkbox Group, action bar | Sticky action bar not published; use Button row | OQ-017, OQ-019 |
| Profile | not stated (OQ-004) | Settings | Fieldset, Field, Input, Button | legacy | OQ-017 |
| Sign in | not stated | Login (signed-out) | Login, Multi-factor challenge, Password reset | reference-build only, not published | OQ-019 |

## Common page patterns, mapped

| Pattern stated in the source (`navigation-and-routes.md`) | Prism answer |
|---|---|
| Breadcrumb drill-down Region, Branch, Device with picker menus and count chips | Breadcrumb and Crumb; Menu from a Crumb for the picker; Badge for the count chip |
| Period presets with custom start and end date pickers | Select for the preset; Date input or Date picker for the custom range |
| Device Type pill: Both, ATMs Only, TCRs Only | Segment Group |
| Responsive widget grid, 1 column xs, 2 md, 3 lg | Layout glue bound to `space/*` tokens; no Prism grid component exists |
| Y-axis abbreviated in thousands, tooltips currency-formatted | Format for the labels; the chart library and theme are open (OQ-018) |
| Tables sortable; pagination 10/25/50/100; empty-state message when nothing is flagged | Data table (sortable header cells), Pagination, Empty state |
| Status vocabulary (flagged, scheduled, unscheduled, healthy, degraded) | Badge with tone; the label carries the meaning, never colour alone |

## Worked example: ATM cash replenish history

Written against `../02-requirements/req-atm-cash-replenish-history.md` using `shared/templates/spec-ui-layer-template.md`.

**Page template:** Operations console — a filtered report with a stat row and a titled chart over a flagged list.

| Region | Prism component(s) | Status | Variant or props | Data shown |
|---|---|---|---|---|
| Shell | Sidebar, Topbar | legacy | sidebar groups My institution, Admin | navigation, search, account |
| Heading | Page heading with Breadcrumb | legacy | breadcrumb Region, Branch, Device; no primary action on this view | title, scope, threshold text |
| Filters | Select (period preset), Date input (start), Date input (end) | legacy | custom range only when the preset is Custom | period, range |
| Stat row | Card (stat layout) x3; Badge (warning) on the flagged count | Card legacy, Badge contract | | flagged ATMs, unscheduled orders, cost |
| Chart | Card (header layout) wrapping the chart | Card legacy; chart library and theme OQ-018 | series `chart/1` replenished, `chart/2` cash order; legend below | amount vs order by date |
| Flagged list | Data table, Pagination, Empty state | legacy | status cell as Badge (danger); sortable on Unscheduled | flagged ATMs |

States: Skeleton for the stat cards, chart area and five rows on first load; content stays with a Spinner on a
filter change; Empty state "No ATMs flagged in this window" with no action; Alert (danger) above the stat row on
a load failure, stating what happened and what to do next. Modes: all eight; on Mobile the filters stack and the
chart and table scroll in their own regions. Primary action: none on this view; row actions through an Icon
Button opening a Menu. Gaps: chart library and theme (OQ-018); any AI summary the design adds (OQ-020).

## Maintenance

Change a row only with the owners' confirmation, recording the decision in the decision log. When a Prism
component moves from legacy to the Figma contract, or a reference-build component publishes, update the
status column and the related open question.
