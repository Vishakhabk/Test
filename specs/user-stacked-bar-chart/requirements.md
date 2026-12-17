# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: 10709 (user story AF-96): Stacked bar chart of notes and coins by dollar denomination on the Current Device Inventory page

## Functional Acceptance Criteria

- [ ] [R1] The Current Device Inventory page (`/inventory`) displays a stacked bar chart of denominations.
- [ ] [R2] Each segment within a bar represents exactly one denomination and is sized by its dollar value.
- [ ] [R3] Note denominations $100, $50, $20, $10, $5 and $1 are supported as segments.
- [ ] [R4] Coin denominations $0.25, $0.10, $0.05 and $0.01 are supported as segments.
- [ ] [R5] Notes and coins appear as separate segments within the same stacked bar, not as separate bars or charts.
- [ ] [R6] What each "bar" represents (device, branch, region, or other grouping) is not implemented as an assumption; it is held per the Open Question under Notes.
- [ ] [R7] Coin dispenser denominations are shown in the bar of the linked TCR, not as a separate bar, per the source-stated device scope for this page (ATMs and TCRs; Coin Dispensers rolled into linked TCR).
- [ ] [R8] A denomination with no cash contributes no segment, and the chart does not fail when a bar holds only notes or only coins.
- [ ] [R9] Empty (no devices or no inventory in scope), loading and error states of the chart are defined by an Open Question and must not be implemented as an assumption.

## UI Acceptance Criteria

- [ ] [R10] The chart is placed on the Current Device Inventory page and does not alter the existing summary cards (devices and current cash).
- [ ] [R11] Axis formatting, legend behaviour, caption and tooltip are NOT implemented in this feature (out of scope; covered by separate stories).
- [ ] [R12] Any visible text added by this feature (headings, labels, messages) uses sentence case; component and style names follow Prism Title Case naming (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`).
- [ ] [R13] Denomination labels use the dollar formats stated in the source ($100 … $1, $0.25, $0.10, $0.05, $0.01), with no trailing colons or terminal periods on labels.
- [ ] [R14] The chart is built with the Prism React components and chart colour tokens already used by the frontend skeleton, with no new design system introduced.
- [ ] [R15] Accessibility and responsive behaviour expectations are not stated in the source; they are covered by the Open Question under Notes and not implemented as assumptions.

## API and Integration Acceptance Criteria

- [ ] [R16] Chart data is supplied by an api-unit endpoint of `ci-service` that follows the contract in `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`; the exact path, parameters and response shape are marked Validate against that contract and are not invented.
- [ ] [R17] The endpoint extends the existing `GET /inventory/summary` module (`services/ci-service/.../Main.kt`, `inventory/db/`) rather than re-planning the inventory slice, per the code repository baseline.
- [ ] [R18] Denomination data is read from `cash.device_inventory_current(_line)` (current inventory by denomination) and the coin roll-up `cash.v_device_rollup`; the exact read model is confirmed against `cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md` before use.
- [ ] [R19] Every page query joins the caller's scope view (`acc_v_user_device_scope`, bound to `:user_id`) and returns no data when the user has no scope rows (fail-closed).
- [ ] [R20] The frontend calls the endpoint with the token it is given and shows only data belonging to the signed-in user's tenant.
- [ ] [R21] Existing contracts (`/session`, `/session/tenants`, `/inventory/summary`) remain backward-compatible.
- [ ] [R22] Any response added for the chart validates against the API contract, per the Cucumber end-to-end convention in `services/ci-service/src/test/resources/features/inventory`.

## Business Logic and Data Acceptance Criteria

- [ ] [R23] Segment size equals the denomination's dollar value (denomination face value × count), not the item count.
- [ ] [R24] Money values use exact decimal arithmetic (`DECIMAL(19,4)` semantics); amounts are derived from counts per principle P4 (counts are truth, amounts are derived).
- [ ] [R25] ATM current inventory reflects the last approved EOD (`basis = 'last_eod'`), and the page shows data "as of" its source time (principle: current rows carry `as_of`).
- [ ] [R26] The treatment of values with no source is NULL plus a quality flag, excluded rather than ranked as zero (principle P12); the chart does not display imputed values.
- [ ] [R27] Coin dispenser inventory is merged into the linked TCR's bar using the active child link (`ref_device_link`, D-A10) and the roll-up views (D-B21), without double counting.
- [ ] [R28] Device scope, branch/site scope and Service Provider model scope are applied by the scope views; the chart introduces no separate scoping logic.
- [ ] [R29] The change-notification path (server-sent events after a feed run) refreshes the chart by re-reading through the scoped query, without carrying data in the notification, only if the page already subscribes (otherwise Open Question).

## Non-Functional Acceptance Criteria

- [ ] [R30] Tenant isolation holds: data from one tenant never appears in another tenant's chart (one database per tenant; `tenant_id` leads every key).
- [ ] [R31] No end-customer personal data, card data or source free text is read or displayed (principle P10; `audit-and-security.md` never-ingested list).
- [ ] [R32] The chart query is registered with the page-scope unit test (`PageScopeTest`) so that it is verified to name a scope view bound to `:user_id`.
- [ ] [R33] Performance, freshness target and accessibility targets are not stated in the source and are not invented (see Open Question under Notes).
- [ ] [R34] Domain terminology is consistent with the Golden Repo (Current Device Inventory, TCR, Coin Dispenser, EOD, denomination), and no unrelated domain concepts are introduced.
- [ ] [R35] Tests cover the highest-risk behavior: all ten denominations rendered as segments, notes/coins separation, coin dispenser merge, scope filtering, fail-closed access, and cross-tenant isolation (unit, integration against seeded database, Cucumber API feature, Playwright browser check).

## Traceability

- [ ] [R36] Every implemented change maps back to the acceptance criteria of user story AF-96 and to `REQ-CI-CDI-*` entries in the Current Device Inventory requirements (see `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/`).
- [ ] [R37] The implementation extends the Built/Partial items in `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` and names the existing modules it touches.
- [ ] [R38] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed).
- [ ] [R39] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed).

## Assumptions

- [R40] (none)

## Notes

- [R41] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R42] Mark an item complete only after verifying actual implementation code and behavior.
- [R43] Open Questions to carry forward unanswered (sources do not state these; do not implement as assumptions):
  - What does each bar represent (device, branch, region, device type, total) and what is the drill behavior, if any?
  - What are the loading, empty and error states of the chart?
  - What accessibility, responsive and chart-library conventions apply (not stated in the story or Golden Repo)?
  - What is the freshness/refresh expectation for the chart (the PRD has no freshness target; see `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`, Q5)?
- [R44] Out of scope per the story: axis formatting, legend behaviour, caption and tooltip.
- [R45] Source References: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`, `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`, `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`, `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`, `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`, `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`.