# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: 10711 / US AF-98: Display-only denomination bars with a device-level caption

## Functional Acceptance Criteria

- [ ] [R1] Clicking a bar in the denomination chart does not navigate, route, or drill down (AF-98 AC1; out of scope: drill-down from denomination chart bars)
- [ ] [R2] Clicking a bar does not change any data displayed on the page: no filter, selection, scope, or table content changes (AF-98 AC2)
- [ ] [R3] At device level, the page displays the caption `Each bar shows denomination breakdown for a device` (AF-98 AC3)
- [ ] [R4] The caption is not rendered at any level other than device level (AF-98 AC4)
- [ ] [R5] Each bar still represents the denomination breakdown of a single device (AF-98 Context & Background)
- [ ] [R6] Primary path (device level: caption shown, bar click inert), alternate path (region and branch levels: no caption, bar click inert), and failure path (no device or empty chart data: no caption error, no navigation) are each verified in code
- [ ] [R7] Open Question: the source does not say whether the denomination chart exists at region and branch levels or only at device level. Do not implement this as an assumption; confirm against the Current Device Inventory page definition before deciding where a chart is rendered

## UI Acceptance Criteria

- [ ] [R8] The caption is displayed on the Current Device Inventory page (`/inventory`) at device level only (AF-98 Key Functionality; `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`)
- [ ] [R9] The caption text matches the source exactly, including case and the absence of a terminal period: `Each bar shows denomination breakdown for a device`
- [ ] [R10] The caption follows sentence case and no-terminal-period rules for single-phrase helper text (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`)
- [ ] [R11] Bars carry no click handler, link, `role="button"`, pointer/hand cursor, or hover affordance implying interactivity
- [ ] [R12] The caption is available to assistive technology (rendered as text, not only as an image or tooltip) and is legible at responsive breakpoints
- [ ] [R13] Existing Prism component and local UI conventions are followed; no new design-system tokens or components are invented
- [ ] [R14] Open Question: the caption's placement relative to the chart, text style, and localization requirements are not stated in the source. Do not implement them as assumptions; follow existing page conventions only where an existing pattern is verified in code

## API and Integration Acceptance Criteria

- [ ] [R15] No new API endpoint, request, or navigation is triggered by a bar click
- [ ] [R16] No existing API contract (`cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`) is changed by this feature; the change is front-end display behavior only unless the code shows otherwise
- [ ] [R17] Any existing click-to-drill-down handler, route, or query-parameter hook on the denomination chart is removed or disabled rather than left dormant
- [ ] [R18] Open Question: the code-repo baseline (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`) lists only `/inventory/summary` as built for the CDI page, and no denomination chart is listed. Do not implement the chart's data source as an assumption; confirm whether the chart and its data are delivered by another work item before wiring this behavior to them

## Business Logic and Data Acceptance Criteria

- [ ] [R19] No business rule, calculation, or state transition is added or altered; the bars remain a read-only presentation of denomination breakdown
- [ ] [R20] Denomination data shown in the chart is unchanged by interaction, so scoped queries remain bounded by the user's branch and device-model scope (fail-closed, `acc.v_user_device_scope`)
- [ ] [R21] Coin dispensers continue to roll into their linked TCR where the chart or page applies that rule (`cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`); this feature does not alter that behavior
- [ ] [R22] Edge cases are covered: device with zero denomination activity, single denomination, device with linked coin dispenser, and a user with no scoped devices (no chart, no caption error)
- [ ] [R23] The device-level determination used to show the caption reuses the page's existing drill-level state (Region → Branch/Site → Device) and does not introduce a duplicate state source

## Non-Functional Acceptance Criteria

- [ ] [R24] No new data is ingested, stored, or logged; no PII or end-customer data is introduced by the caption or chart interaction (`cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`)
- [ ] [R25] Removing click behavior does not weaken scope or role enforcement; Admin and User roles retain page access exactly as before (`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`)
- [ ] [R26] Golden Repo terminology (device, TCR, coin dispenser, denomination, region, branch/site) is used consistently, and no unrelated domain concept is introduced
- [ ] [R27] Unit/component tests cover: caption visible at device level, caption absent at other levels, bar click causes no navigation, and bar click causes no data change
- [ ] [R28] A browser-level check (for example, Playwright using the dev sign-in) verifies the caption text and that clicking a bar leaves the URL and displayed data unchanged
- [ ] [R29] Tests use synthetic data only; no real client names or personal data appear in fixtures (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`)

## Traceability

- [ ] [R30] Every implemented change maps to AF-98 Acceptance Criteria 1 to 4 or to its Key Functionality statements
- [ ] [R31] The Golden Repo files actually used (page-and-widget-catalog, personas-and-roles, prism-naming-and-casing, code-repo-baseline, audit-and-security, harness-intent, req-historic-eod-inventory for denomination and device-level context) are cited in the implementation notes
- [ ] [R32] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R33] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Assumptions

### ASM-1
- [R34] Statement: The "denomination chart" in AF-98 is the per-device denomination bar chart on the Current Device Inventory page (`/inventory`), the only page the story names
- [R35] Source: AF-98 Key Functionality ("Current Device Inventory page"); page-and-widget-catalog.md lists `/inventory` as the Current device inventory route
- [R36] Rationale: The story explicitly names the page; no other page is named for this caption. The Historic EOD Inventory page has a denomination table rather than bars, so it is not treated as in scope
- [R37] Potential impact: If the same bars also appear on the Historic EOD Inventory or the dashboard widget, the caption and click behavior would need to be applied there too
- [R38] Confidence: medium
- [R39] Recommended resolution: Product owner confirms every page and widget that renders denomination bars

### ASM-2
- [R40] Statement: "Device level" means the existing Region → Branch/Site → Device drill level in which a single device is in scope, so the caption keys off that existing state
- [R41] Source: AF-98 AC3 and AC4; page-and-widget-catalog.md ("Region → Branch/Site → Device"); req-historic-eod-inventory.md (drill model, device level does not drill further)
- [R42] Rationale: The story uses "device level" without defining it; the Golden Repo organizes the fleet by this hierarchy, and reusing the existing state avoids a new concept
- [R43] Potential impact: If "device level" means something else (for example a device-type filter), the caption would show in the wrong contexts
- [R44] Confidence: medium
- [R45] Recommended resolution: Confirm the definition of device level for the Current Device Inventory page with the product owner

## Notes

- [R46] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R47] Mark an item complete only after verifying actual implementation code and behavior.