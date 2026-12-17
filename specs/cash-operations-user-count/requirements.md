# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a cash operations user, I want a count chip at each level of the breadcrumb so that I can see how many items sit at each level (AF-93, Feature 10706)

## Functional Acceptance Criteria

- [ ] [R1] A count chip is displayed at every level shown in the Current Device Inventory breadcrumb path (Region, Branch, Device), per AF-93 acceptance criterion 1
- [ ] [R2] Count chips stay visible while the user drills down through the breadcrumb (AF-93 criterion 2)
- [ ] [R3] Count chips stay visible when the user navigates back up the breadcrumb (AF-93 criterion 2)
- [ ] [R4] The breadcrumb's existing drill-down and jump-to-level behavior (region, then branch, then device; device level does not drill further) is not changed by adding the chips (REQ-CI-HEOD drill-down criteria 2, 3, 5)
- [ ] [R5] The count chip behavior is delivered for the Current Device Inventory page; whether other pages' breadcrumbs also get chips is not assumed (see Notes)

## UI Acceptance Criteria

- [ ] [R6] Each chip renders inside the breadcrumb at its level without breaking breadcrumb layout, including on narrow or responsive widths
- [ ] [R7] Chip labels and any accompanying text use sentence case and numerals for counts, per Prism naming and casing rules (`prism-naming-and-casing.md`)
- [ ] [R8] The chip is built from existing Prism design-system components and tokens; no new component or token is invented
- [ ] [R9] Chips are exposed to assistive technology (chip count is announced together with its breadcrumb level) and are keyboard reachable where the breadcrumb is

## API and Integration Acceptance Criteria

- [ ] [R10] The data feeding each chip is read through ci-service endpoints, not directly from source systems
- [ ] [R11] Any new or extended endpoint conforms to `ci-service-api.openapi.yaml` and keeps existing contracts backward-compatible; endpoint shape is marked Validate where the contract does not state it
- [ ] [R12] Each chip count is computed only over data inside the signed-in user's scope, using the existing scope views (`acc_v_user_device_scope`, `acc_v_user_location_scope`); a user with no scope rows sees no counts (fail-closed)

## Business Logic and Data Acceptance Criteria

- [ ] [R13] Count basis is recorded and consistent with the page: counts reflect the devices/locations that the page itself lists at that level, with Coin Dispensers rolled into their linked TCR (not double-counted) per page-and-widget-catalog.md
- [ ] [R14] Chip counts respect the page's active filters (Device Type and location filters from REQ-CI-CDI-001/005) so a chip never disagrees with the visible list at its level
- [ ] [R15] Chip counts update when the user changes level or filter, and are consistent with the summary cards on the same page
- [ ] [R16] Empty levels (zero items) display a count of 0 rather than hiding the chip or showing an error
- [ ] [R17] No new tables or persisted aggregates are introduced; counts are derived at request time (P11)

## Non-Functional Acceptance Criteria

- [ ] [R18] Role scoping holds: Admin and User see counts limited to their branches/sites; Service Provider sees counts only for serviced device models (personas-and-roles.md)
- [ ] [R19] Chip count queries run through the same scope-joined page-query pattern, so `PageScopeTest` (every registered page query names a scope view bound to `:user_id`) continues to pass
- [ ] [R20] Chip data loads within the page's existing responsiveness expectations; no extra per-chip round trips that degrade breadcrumb navigation
- [ ] [R21] Only synthetic data is used in fixtures, seeds and screenshots; no end-customer PII is introduced (P10)
- [ ] [R22] Verification is delivered with the story: unit tests for count derivation, integration tests against seeded data for scope behavior, and an end-to-end check that chips persist across drill-down and back-navigation, all runnable via `dev/ci.sh`

## Traceability

- [ ] [R23] Every implemented change maps to AF-93 acceptance criteria or REQ-CI-HEOD (breadcrumb count chip criterion) in the Golden Repo
- [ ] [R24] Every non-blocking Open Question that was implemented has a recorded decision plus one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R25] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Assumptions

### ASM-1
- [R26] Statement: The count chip at each level shows the number of items contained at that level for the current scope and filters (for example, branches under a region, devices under a branch).
- [R27] Source: AF-93 story text ("how many items sit at each level"); the exact count definition is not stated.
- [R28] Rationale: The story names the purpose but not the counting rule; counting contained items under active filters matches the stated purpose.
- [R29] Potential impact: If Product intends a different count (for example, flagged or alert items), the chip data query and values change.
- [R30] Confidence: medium
- [R31] Recommended resolution: Product Owner confirms the count definition before implementation.

### ASM-2
- [R32] Statement: The feature is delivered on the Current Device Inventory breadcrumb as the primary surface.
- [R33] Source: AF-93 description ("Current Device Inventory breadcrumb path") and the CDI requirement.
- [R34] Rationale: The story names this breadcrumb explicitly; the same pattern also appears in Historic EOD Inventory (REQ-CI-HEOD) but is not required here.
- [R35] Potential impact: Historic EOD Inventory and other breadcrumbs would need separate delivery or a shared component later.
- [R36] Confidence: medium
- [R37] Recommended resolution: Confirm whether the shared breadcrumb component should serve other pages in the same story.

## Notes

- [R38] Never resolve an Open Question silently. In an unattended run, record the chosen assumption and rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R39] Mark an item complete only after verifying actual implementation code and behavior.
- [R40] Source References: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md`, `.../cash-intelligence/domain/page-and-widget-catalog.md`, `.../01-business-product/personas-and-roles.md`, `.../global/03-engineering-architecture/prism-naming-and-casing.md`, `.../05-delivery/code-repo-baseline.md`, `.../architecture/architecture-overview.md`.