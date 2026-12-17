# Feature: As a user, I want display-only denomination bars with a device-level caption so that I understand what each bar represents without unexpected navigation
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

This feature makes the denomination chart on the **Current Device Inventory** page display-only and adds an explanatory caption at device level. Today a user may expect that selecting a bar in the denomination chart drills down or changes the page; this feature removes that expectation. Each bar represents the denomination breakdown for a single device, is purely informational, and does not respond to clicks. At device level the page shows the caption "Each bar shows denomination breakdown for a device"; the caption is not shown at any other level.

Expected outcome: users understand what each bar represents and are never navigated away, or have the displayed data altered, by clicking a bar.

## Scope

**In scope**
- Denomination chart bars on the Current Device Inventory page: click is a no-op (no navigation, no drill-down, no data change).
- A static caption, "Each bar shows denomination breakdown for a device", shown at device level only.

**Out of scope**
- Drill-down from the denomination chart bars (explicitly out of scope in the user story).
- Any change to how denomination data is calculated, sourced, or ingested.
- Other pages' charts and the rest of the Current Device Inventory page behavior.
- Design of the Current Device Inventory page beyond the bar interaction and caption.

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types / admitted job-settings classification: not provided in the source context. A heuristic hint suggests a web page, but this is non-normative and not source-backed (see Open Questions).
- Golden Repo describes a React 19 web component (`kbop-cash-intelligence`) served by the api unit, built on Prism; this is cited as repository baseline context for where the UI lives, not as a new requirement (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`).

## Actors and Permissions

- **User (signed-in user)**: views the Current Device Inventory page and its denomination chart. Per the Golden Repo, Admin and User roles can access all analytics pages; analytics for the User role are scoped to assigned branches/sites (`personas-and-roles.md`).
- Service Provider role: the Golden Repo restricts this role to the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages, so it does not reach the Current Device Inventory page (`personas-and-roles.md`).
- No new permissions are introduced by this feature. Whether the caption or bar behavior differs by role is not stated; assume it does not (see Open Questions).

## Feature Development Intent

This is feature-development work on an existing page. The behavior to build or change: (1) ensure denomination chart bars are inert to click interaction, and (2) render a device-level-only explanatory caption. The delivered outcome is a clearer, predictable chart that cannot cause unexpected navigation or data change.

## UI Design & Interaction Contract

**Denomination chart bars**
- Each bar represents the denomination breakdown for a single device.
- Clicking a bar produces no navigation or drill-down.
- Clicking a bar does not change the data displayed on the page (no filter, selection, or re-query effect).

**Caption**
- Text (exact): `Each bar shows denomination breakdown for a device`.
- Displayed on the Current Device Inventory page at device level only.
- Not displayed at any other level (for example, the region or branch levels of the Region → Branch/Site → Device hierarchy described in `domain` documents).

**Copy and casing**
- The caption is ordinary language and follows Prism sentence-case guidance: capitalize the first word only, with no terminal period on a single-phrase label (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`). The specified caption text conforms.

**Accessibility, tooltips, hover and focus affordances, caption placement and styling**: not specified in the source (see Open Questions).

## API Contract

No new API operations are required or specified by the source. The existing summary and inventory data endpoints are unchanged; the Golden Repo's built `GET /inventory/summary` covers summary cards only (`code-repo-baseline.md`). Any denomination-data endpoint behavior is not defined here (see Open Questions).

## Business Logic & Rules

- The denomination chart is informational only; bars have no behavior bound to user clicks.
- Caption visibility is a function of the current drill level: visible if and only if the level is device.
- Drill levels on inventory-style pages: the default is region, with drill via breadcrumb pickers, and the device level does not drill down further (Golden Repo analog in `req-historic-eod-inventory.md`; this applies by analogy and the Current Device Inventory drill behavior is to be confirmed, see Open Questions).

## Data Model & Validation

- No new entities or fields.
- The chart consumes existing denomination breakdown data per device.
- Validation: no user input is introduced; no new validation rules apply.

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | Clicking a bar in the denomination chart on the Current Device Inventory page MUST NOT navigate or drill down. |
| FR-2 | Clicking a bar MUST NOT change the data displayed on the page. |
| FR-3 | At device level, the page MUST display the caption "Each bar shows denomination breakdown for a device". |
| FR-4 | The caption MUST NOT be displayed at any level other than device level. |
| FR-5 | Each bar MUST represent the denomination breakdown of a single device. |

## Non-Functional Requirements

- **Accessibility**: not stated in the source; see Open Questions.
- **Content standards**: UI copy follows Prism sentence-case conventions (`prism-naming-and-casing.md`).
- **Security/privacy**: no new data is introduced; the Golden Repo prohibits end-customer PII in ingested data and fixtures (`audit-and-security.md`). Not otherwise affected.
- Performance, reliability, and observability targets: none stated for this feature.

## Applicable Engineering Guidance

Non-normative engineering guidance; not promoted to requirements:
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: sentence case for ordinary-language UI text; no terminal period on single-phrase labels.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: extend existing built modules (micro-frontend, `HomeView`, api unit) rather than re-planning them; name the existing module or path touched by a story.
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`: Current Device Inventory route `/inventory`, covering ATMs and TCRs with Coin Dispensers rolled into the linked TCR.

## Acceptance Scenarios

**Scenario 1: Bar click does not navigate**
- Given a signed-in user is viewing the denomination chart on the Current Device Inventory page
- When the user clicks a denomination bar
- Then the page does not navigate or drill down

**Scenario 2: Bar click does not change data**
- Given a signed-in user is viewing the Current Device Inventory page with a given set of data displayed
- When the user clicks a denomination bar
- Then the data displayed on the page is unchanged

**Scenario 3: Caption shown at device level**
- Given a user is viewing the Current Device Inventory page at device level
- When the page renders
- Then the caption "Each bar shows denomination breakdown for a device" is displayed

**Scenario 4: Caption hidden at non-device levels**
- Given a user is viewing the Current Device Inventory page at any level other than device level
- When the page renders
- Then the caption is not displayed

**Scenario 5: Caption follows level changes**
- Given a user changes the view from a non-device level to device level
- When the device-level view renders
- Then the caption appears, and it disappears again when the user returns to a non-device level

**Scenario 6 (alternate path): Repeated or keyboard activation**
- Given the denomination chart is displayed
- When a user activates a bar repeatedly or by keyboard (if bars are focusable)
- Then no navigation, drill-down, or data change occurs (keyboard behavior to be confirmed; see Open Questions)

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-98 / Feature 10711 | FR-1 No navigation or drill-down on bar click | "Clicking a bar in the denomination chart does not navigate or drill down." | Scenarios 1, 6 |
| AF-98 / Feature 10711 | FR-2 No data change on bar click | "Clicking a bar does not change the data displayed on the page." | Scenarios 2, 6 |
| AF-98 / Feature 10711 | FR-3 Caption at device level | "At device level the page displays the caption 'Each bar shows denomination breakdown for a device'." | Scenarios 3, 5 |
| AF-98 / Feature 10711 | FR-4 Caption not shown elsewhere | "The caption is not displayed at any level other than device level." | Scenarios 4, 5 |
| AF-98 / Feature 10711 | FR-5 One bar per device breakdown | Description: "Each bar represents the denomination breakdown for a single device." | Scenarios 3, 4 (visual verification) |

## Open Questions

1. **Application type and platform**: no user-selected application types or admitted job-settings classification were provided. Confirm that the target is the web micro-frontend only.
2. **Drill levels on Current Device Inventory**: which levels exist on this page, and how does the user move between them? The Region → Branch/Site → Device hierarchy and breadcrumb drill are documented for Historic EOD Inventory (`req-historic-eod-inventory.md`); confirm the same applies here and what "device level" means on `/inventory`.
3. **Chart composition at non-device levels**: what does the denomination chart show at region or branch level (for example, aggregates), and is it also display-only there? The story fixes only device-level caption behavior and "bar click" behavior.
4. **Hover/tooltip behavior**: are tooltips, hover highlighting, or pointer-cursor affordances permitted on bars, given that bars must signal they are not clickable?
5. **Keyboard and assistive technology**: should bars be focusable or announced, and should the caption be associated with the chart (for example as a chart description) for screen readers?
6. **Caption placement and styling**: position relative to the chart, visual style, and Prism component or text style to use are not specified.
7. **Role differences**: confirm the caption and bar behavior are identical for Admin and User roles.
8. **Related Golden Repo requirement file for Current Device Inventory**: the selected references do not include a `req-current-device-inventory.md`; confirm whether existing requirement IDs (for example `REQ-CI-CDI-*`) contain relevant chart rules that should be reconciled with this story.
9. **Dashboard widget interaction**: the Golden Repo's dashboard widgets link to detail pages. Confirm the denomination chart on the Current Device Inventory page is distinct from any dashboard widget with navigation behavior, so this story's "no navigation" rule does not conflict with widget links.

## Source References

- Feature ID: 10711, Feature Reference: 10711
- User story: US AF-98, "As a user, I want display-only denomination bars with a device-level caption so that I understand what each bar represents without unexpected navigation" (acceptance criteria as listed above)
- BRD references: none provided
- Golden Repo files used:
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (analogous drill-level behavior only)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (no end-customer PII constraint; no new data introduced)