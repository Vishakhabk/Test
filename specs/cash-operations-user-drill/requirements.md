# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a cash operations user, I want to drill down from region to branch to device and back up through the breadcrumb so that I can move between levels of the inventory (Feature 10704; User Story AF-91)

## Functional Acceptance Criteria

- [ ] [R1] Selecting a region drills down to the branches of that region (AF-91 AC1)
- [ ] [R2] Selecting a branch drills down to the devices of that branch (AF-91 AC2)
- [ ] [R3] Selecting a level in the breadcrumb path `All regions > Region > Branch` navigates back to that level (AF-91 AC3)
- [ ] [R4] At the device level no further drill-down is offered, and selecting a device does not change the level (AF-91 AC4)
- [ ] [R5] The hierarchy is exactly Region → Branch → Device; no drill-down exists below the device level (out of scope per AF-91)
- [ ] [R6] Primary path (region → branch → device), return path (device → branch → region via breadcrumb), and the no-op path (selecting a device) each have observable behavior in the application
- [ ] [R7] The default view level is regions (REQ-CI-HEOD drill-down criterion 1)
- [ ] [R8] Drill-down is verified against the page(s) in this feature's scope: per `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`, hierarchy is Region → Branch/Site → Device. Which pages must carry this drill-down is an Open Question (see Traceability and Notes); do not assume pages beyond those the source names.

## UI Acceptance Criteria

- [ ] [R9] The breadcrumb path renders as `All regions > Region > Branch`, reflecting the current drill level, and each rendered level is selectable to navigate back to it
- [ ] [R10] Where the breadcrumb is shown at region/branch levels, the REQ-CI-HEOD pattern applies if this feature covers the Historic EOD Inventory page: breadcrumb dropdown picker menus for region and branch allow jumping directly to any region or branch, and the path shows a count chip at each level (REQ-CI-HEOD drill criteria 2–4). Confirm applicability to this feature's pages; unresolved scope is an Open Question
- [ ] [R11] The device level shows devices without any drill affordance (no link/chevron/click action that implies deeper navigation)
- [ ] [R12] Coin dispensers are not shown as separate device entries where the page rules say they are merged into the linked TCR (TCR labels suffixed `(+ coins)`), as on Historic EOD Inventory (REQ-CI-HEOD)
- [ ] [R13] UI copy follows Prism casing rules: labels, headings, and messages in sentence case; component/page names in Title Case (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`)
- [ ] [R14] Numerals are used for counts in count chips; no trailing colons or terminal periods on labels/chips
- [ ] [R15] Existing Prism design-system components and local UI conventions are used (frontend skeleton on Prism React per `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`)
- [ ] [R16] Accessibility: breadcrumb levels and drill targets are keyboard-operable and expose accessible names. This is general accessibility practice because the source gives no accessibility criteria for this story. Recorded under Assumptions as ASM-1

## API and Integration Acceptance Criteria

- [ ] [R17] Drill-down data (regions, branches of a region, devices of a branch) is served only through scoped queries that join the caller's `user_id` to the scope views (`acc_v_user_location_scope`, `acc_v_user_device_scope`, `acc_v_user_rollup_scope`); no unscoped query path exists (identity-and-access §11; `PageScopeTest` convention in `code-repo-baseline.md`)
- [ ] [R18] Any new or extended endpoint is added to the ci-service API contract (`cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`) and each response conforms to it. The exact endpoint paths and parameters are not stated in the source, so they are marked Validate and must not be invented
- [ ] [R19] Existing endpoints (`/session`, `/session/tenants`, `/inventory/summary`) remain backward-compatible; filters such as `locationId` and `deviceType` on `/inventory/summary` keep their behavior
- [ ] [R20] Device-type filtering, where the host page offers it, applies at all drill levels (REQ-CI-HEOD device-type criterion 2), if this feature's pages include such a filter
- [ ] [R21] Service Provider role handling follows source: Service Providers see only devices whose model is in their serviced models, with no serviced models meaning no devices (fail-closed), per `personas-and-roles.md`

## Business Logic and Data Acceptance Criteria

- [ ] [R22] Region → Branch → Device relationships come from the reference location/device data (`ref_location`, `ref_device`); the branch list for a region and the device list for a branch reflect those relationships
- [ ] [R23] A user sees only regions, branches, and devices within their assigned scope; an assigned region grants its branches and sites (DDL deviation D-B2 in `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`)
- [ ] [R24] Fail-closed: a user with no scope rows sees no regions, branches, or devices (principle P9)
- [ ] [R25] Tenant isolation holds at every drill level: one tenant's regions/branches/devices never appear for another tenant (decision H, principle P5)
- [ ] [R26] Empty levels (a region with no branches in scope, a branch with no devices in scope) render a defined empty state without error. Wording is not given in the source (see ASM-2)
- [ ] [R27] Selecting a device at the device level leaves the current level, breadcrumb, and data unchanged (AF-91 AC4)

## Non-Functional Acceptance Criteria

- [ ] [R28] Security: every drill-down read is authorized by the session's role and scope; no cross-tenant or out-of-scope leakage (identity-and-access §11; `audit-and-security.md` §13)
- [ ] [R29] Logs carry the KBOP user id and correlation id only, never email or tokens (audit-and-security §13)
- [ ] [R30] Golden Repo terminology is used consistently: Region, Branch/Site, Device, TCR, Coin Dispenser, breadcrumb (`glossary.md`, `page-and-widget-catalog.md`)
- [ ] [R31] The implementation introduces no unrelated domain concepts, and no drill-down beyond the device level
- [ ] [R32] Verification covers the highest-risk behavior: scope enforcement per drill level, breadcrumb back-navigation to each level, and the no-op device selection. Use the existing harness lanes: unit (`PageScopeTest`-style scope check), integration with seeded roles, Cucumber API features checked against the API contract, and Playwright browser tests (`dev/ci.sh` lanes; roles seed set)
- [ ] [R33] Tests use synthetic harness data only (harness-intent); no production or bank data

## Traceability

- [ ] [R34] Every implemented change maps back to AF-91 acceptance criteria 1–4 or to a cited Golden Repo requirement (REQ-CI-HEOD drill-down criteria, REQ-CI-TUH breadcrumb criterion, personas-and-roles scope rules)
- [ ] [R35] Every non-blocking Open Question that was implemented has a recorded decision plus a one-line rationale in `specs/<slug>/assumptions.md` (no Open Question is silently assumed)
- [ ] [R36] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R37] Open Question OQ-1 (not resolvable from source; do not implement as an assumption): which pages must carry the region → branch → device drill-down and breadcrumb? The AF-91 text names no page. Golden Repo shows breadcrumb drill-down on Historic EOD Inventory (REQ-CI-HEOD) and region → branch breadcrumb on TCR Usage Health (REQ-CI-TUH), and the hierarchy appears on other pages. Treat as blocking for the affected pages until the Product Owner confirms
- [ ] [R38] Open Question OQ-2 (do not implement as an assumption): does the device level show a device list/table, and what columns does it show for this story? AF-91 states only that no further drill-down occurs. Page-specific tables are defined in other requirements (e.g., REQ-CI-HEOD denomination table at device level) and are not in scope for this story unless confirmed
- [ ] [R39] Open Question OQ-3 (do not implement as an assumption): the exact API endpoints and response shapes for region, branch, and device lists. The source gives none; consult the OpenAPI contract and raise a gap if absent

## Assumptions

### ASM-1
- [R40] Statement: Breadcrumb levels and drill targets must be keyboard-operable with accessible names.
- [R41] Source: Inferred; the AF-91 acceptance criteria and Golden Repo requirements for this story state no accessibility criteria.
- [R42] Rationale: Navigation controls in a financial-institution web product are expected to meet baseline accessibility, and the Prism design system is the stated UI baseline.
- [R43] Potential impact: Low; adds keyboard and ARIA verification work to the UI checklist.
- [R44] Confidence: medium
- [R45] Recommended resolution: The Product Owner confirms the accessibility standard (for example WCAG level) for CI pages.

### ASM-2
- [R46] Statement: A region with no in-scope branches, or a branch with no in-scope devices, renders a non-error empty state.
- [R47] Source: Inferred from the fail-closed scoping rule (P9) and the empty-state patterns used elsewhere in REQ-CI-TUH and REQ-CI-HEOD; AF-91 does not state empty-level behavior.
- [R48] Rationale: Fail-closed scope can legitimately yield empty levels; an error or blank screen would misrepresent that.
- [R49] Potential impact: Low to medium; empty-state wording and design are undecided.
- [R50] Confidence: medium
- [R51] Recommended resolution: Product and UX confirm empty-state copy per level.

## Notes

- [R52] Never resolve an Open Question silently. In an unattended run, record the chosen assumption plus rationale in `specs/<slug>/assumptions.md`; blocking questions must instead hold the feature at needs-clarification.
- [R53] Mark an item complete only after verifying actual implementation code and behavior.
- [R54] Out of scope: drill-down below the device level; TDD artifacts; delivery timelines.
- [R55] Source References used: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md`, `.../req-tcr-usage-health.md`, `.../01-business-product/personas-and-roles.md`, `.../05-delivery/code-repo-baseline.md`, `.../05-delivery/harness/harness-intent.md`, `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`, `.../data/ddl-deviations.md`, `.../architecture/audit-and-security.md`, `.../architecture/architecture-overview.md`, `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`.