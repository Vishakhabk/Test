# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: 10703 / US AF-90 — Current Device Inventory opens at the regions level with a drill-down caption

## Functional Acceptance Criteria

- [ ] [R1] Opening the Current Device Inventory page (`/inventory`) shows the regions level as the initial drill level
- [ ] [R2] At the regions level the page shows the caption "Use the navigation above to drill down"
- [ ] [R3] At the branch level the page shows the caption "Use the navigation above to drill down"
- [ ] [R4] At the device level the caption is not shown
- [ ] [R5] The caption appears and disappears correctly when the user drills region → branch → device and back up (including jumping directly via the navigation menus)
- [ ] [R6] Re-opening the page from another route (for example from the Dashboard Current device inventory widget) always starts at the regions level, not at a previously visited branch or device level
- [ ] [R7] Drill-down region → branch → device is still reachable through the navigation above the caption; the caption does not replace or alter drill behavior
- [ ] [R8] The device level does not drill down further and shows no caption
- [ ] [R9] A user whose scope includes no regions, branches, or devices opens the page without error (fail-closed scoping, no data shown beyond scope); the empty-scope behavior for the caption is not specified in source — see Open Questions note in Notes

## UI Acceptance Criteria

- [ ] [R10] The caption text matches exactly: `Use the navigation above to drill down` (sentence case, no trailing colon, no terminal period), per Prism naming and casing rules
- [ ] [R11] The caption is positioned as guidance relative to the navigation above it (the drill-down navigation), not below unrelated content; exact placement beyond "navigation above" is not specified in source and follows local page layout conventions
- [ ] [R12] The caption is rendered as ordinary language (sentence case), not as a Title Case name or forced uppercase
- [ ] [R13] The caption is readable by assistive technology and does not rely on color alone; focus order and keyboard navigation of the drill-down controls are unchanged
- [ ] [R14] The regions-level view, caption, and navigation render correctly at responsive breakpoints used elsewhere in the micro-frontend
- [ ] [R15] The implementation uses Prism components and design tokens from the vendored Prism copy; no hard-coded colors, spacing, or typography values introduced for the caption
- [ ] [R16] No other page state (for example Home view) is changed by this feature

## API and Integration Acceptance Criteria

- [ ] [R17] The page's initial data load requests data for the regions level using the existing ci-service read endpoints and contract; no new endpoint is introduced unless required (exact regions-level endpoint and response shape are not stated in the supplied context and must be validated against `ci-service-api.openapi.yaml`)
- [ ] [R18] The caption is derived from the current drill level on the client; it does not depend on an API response field unless the contract already provides one (Validate)
- [ ] [R19] Existing contracts, including `GET /inventory/summary` (summary cards filtered by `locationId` and `deviceType`), remain backward-compatible
- [ ] [R20] All data reads on the page remain scoped to the signed-in user through the existing scope views (`acc_v_user_device_scope`, `acc_v_user_location_scope`, `acc_v_user_rollup_scope`) keyed on `user_id`; no scope rows means no data (fail-closed)
- [ ] [R21] The Service Provider role continues to be redirected away from this page (it may access only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages)

## Business Logic and Data Acceptance Criteria

- [ ] [R22] The default view level for the Current Device Inventory page is regions, consistent with the Historic EOD Inventory drill model (region → branch → device)
- [ ] [R23] Caption visibility is a pure function of the current drill level: visible at regions and branch, hidden at device
- [ ] [R24] Device scope rules for the page are unchanged: ATMs and TCRs shown, coin dispensers rolled into their linked TCR
- [ ] [R25] The existing device-type filter and any period or filter state continue to apply at all drill levels and are not reset incorrectly by the default-to-regions behavior
- [ ] [R26] Current inventory values shown at each level continue to come from `cash.device_inventory_current` and the scoped rollups, with the "as of" label per freshness design; no new data sources are introduced
- [ ] [R27] Error and edge cases are handled: an unknown or invalid drill-level state falls back to the regions level with the caption shown
- [ ] [R28] No new entities, tables, columns, or Flyway changesets are required by this feature; if implementation finds otherwise, stop and raise it as an Open Question rather than adding schema

## Non-Functional Acceptance Criteria

- [ ] [R29] Opening the page at the regions level uses the existing scoped, request-time queries; no additional per-request load or new materialization is introduced
- [ ] [R30] Security and permissions follow Roles and Access Control: Admin and User access the page; Service Provider does not; access is scoped to assigned branches and sites
- [ ] [R31] Application logs carry only the user id and correlation id, with no email or tokens
- [ ] [R32] Golden Repo terminology is used: Region → Branch/Site → Device, Current Device Inventory, TCR, coin dispenser, as written in `req-historic-eod-inventory.md`, `page-and-widget-catalog.md`, and `personas-and-roles.md`
- [ ] [R33] The implementation does not introduce an unrelated domain or unrelated Golden Repo concepts (exports, thresholds, alerts, etc.)
- [ ] [R34] Unit tests (Vitest) cover caption visibility for each drill level (regions, branch, device) and default-to-regions on page open
- [ ] [R35] An end-to-end check (Playwright and/or Cucumber API feature `inventory`) verifies the page opens at regions and the caption text is shown at regions and branch and absent at device, using seeded synthetic data from the dev harness
- [ ] [R36] Tests use synthetic data only and run through `dev/ci.sh` lanes (`test-frontend`, `e2e`)

## Traceability

- [ ] [R37] Every implemented change maps to US AF-90 acceptance criteria (regions-level open; caption at regions and branch; no caption at device) and to the Golden Repo drill-down model in `req-historic-eod-inventory.md` (default view level is regions; drill via navigation above)
- [ ] [R38] The Source References used are cited: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md`, `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`, `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- [ ] [R39] Every non-blocking Open Question that was implemented has a recorded decision plus a one-line rationale in `specs/<slug>/assumptions.md` (no Open Question is silently assumed)
- [ ] [R40] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Assumptions

### ASM-1
- [R41] Statement: The caption is rendered as static client-side text keyed off the current drill level rather than supplied by the API.
- [R42] Source: AF-90 acceptance criteria state caption text and visibility per level but name no API field; code-repo-baseline.md lists only `GET /inventory/summary` for this page.
- [R43] Rationale: Avoids inventing an endpoint or response field not present in the supplied contract context.
- [R44] Potential impact: If the API contract later supplies caption or level metadata, the client logic would need to be aligned.
- [R45] Confidence: medium
- [R46] Recommended resolution: Confirm against `ci-service-api.openapi.yaml` and with the Product Owner before merge.

### ASM-2
- [R47] Statement: The Current Device Inventory page is a new frontend page in the existing micro-frontend, since only the Home view and summary-card endpoint are built.
- [R48] Source: code-repo-baseline.md ("No other page is built"; `GET /inventory/summary` is "summary cards only; the rest of the CDI page is not").
- [R49] Rationale: The drill-down navigation and regions-level listing this story depends on are not shown as built, so this checklist assumes this feature builds or extends them minimally.
- [R50] Potential impact: If sibling stories (breadcrumb navigation, regions/branch/device tables) own the navigation and tables, this story's scope reduces to default level plus caption.
- [R51] Confidence: low
- [R52] Recommended resolution: Confirm sequencing and ownership with sibling Current Device Inventory stories in the same Golden Repo group.

### ASM-3
- [R53] Statement: The drill-level navigation referred to by "navigation above" follows the breadcrumb dropdown pattern used on Historic EOD Inventory.
- [R54] Source: `req-historic-eod-inventory.md` (drill via breadcrumb dropdown picker menus for region and branch).
- [R55] Rationale: The Current Device Inventory requirements file was not supplied; the story's description says the page "supports drill-down from region to branch to device" and cites the Historic EOD file as its Golden Repo reference.
- [R56] Potential impact: If Current Device Inventory uses a different navigation control, caption placement wording may change.
- [R57] Confidence: medium
- [R58] Recommended resolution: Validate against the Current Device Inventory requirement register (`REQ-CI-CDI-*`).

## Notes

- [R59] Never resolve an Open Question silently. In an unattended run, record the chosen assumption and rationale in `specs/<slug>/assumptions.md`; blocking questions must instead hold the feature at needs-clarification.
- [R60] Open Question to carry forward unanswered: the caption behavior for a user with an empty scope (no regions) is not stated in source and must not be implemented as an assumption.
- [R61] Mark an item complete only after verifying actual implementation code and behavior.