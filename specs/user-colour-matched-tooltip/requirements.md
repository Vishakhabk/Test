# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: 10712 (US AF-99) — Colour-matched tooltip with total on hover over a denomination bar

## Functional Acceptance Criteria

- [ ] [R1] Hovering the pointer over a denomination bar displays a tooltip listing each denomination's dollar value for that bar
- [ ] [R2] Each denomination entry in the tooltip uses the same colour as its corresponding chart segment
- [ ] [R3] The tooltip includes a Total equal to the sum of the denomination dollar values listed for that bar
- [ ] [R4] Moving the pointer off the bar closes the tooltip
- [ ] [R5] Only the denominations present in the hovered bar are listed, and each entry's dollar value equals the value rendered by its chart segment
- [ ] [R6] The Total is calculated from the same data as the listed entries, so the two cannot disagree
- [ ] [R7] Denomination dollar values and Total reflect counts × face value, with money handled as exact decimals (no floating-point rounding errors) per Golden Repo principle P4
- [ ] [R8] Alternate path: a bar with a single denomination shows one entry and a Total equal to that entry
- [ ] [R9] Failure path: a bar with no denomination data does not display an empty or malformed tooltip. The exact behaviour is an Open Question (see Traceability) and must not be implemented as an assumption

## UI Acceptance Criteria

- [ ] [R10] The tooltip is implemented on the denomination bar chart(s) of the pages that render them, limited to charts that actually render denomination bars. Which page(s) the story applies to is an Open Question and must not be implemented as an assumption (see Traceability)
- [ ] [R11] Tooltip dollar values are currency-formatted, consistent with the existing chart tooltips (Golden Repo `req-historic-eod-inventory.md`, REQ-CI-HEOD: "tooltip values are currency-formatted")
- [ ] [R12] The tooltip's colour swatches reuse the chart's existing denomination colour mapping (single source of truth), not a duplicated colour table
- [ ] [R13] Tooltip labels follow Prism casing rules: ordinary-language labels are sentence case (Golden Repo `prism-naming-and-casing.md`); "Total" is rendered as a label per the acceptance criteria
- [ ] [R14] Denomination ordering in the tooltip follows the existing denomination ordering used elsewhere in the chart and tables ($100 → $0.01 in the Golden Repo exports and tables)
- [ ] [R15] The tooltip is implemented with existing Prism components and local UI conventions (vendored Prism copy, per `code-repo-baseline.md`), not a bespoke library
- [ ] [R16] The tooltip does not clip or overflow the viewport near chart edges
- [ ] [R17] Accessibility and responsive behaviour: tooltip content is not conveyed by colour alone (each entry has a text label), and keyboard-focus or touch behaviour is Open Question OQ-A11Y (below) and must not be implemented as an assumption
- [ ] [R18] No end-customer personal data or real institution names appear in tooltip content, fixtures or screenshots (fictional data only)

## API and Integration Acceptance Criteria

- [ ] [R19] The tooltip uses data already returned to the chart; no new `ci-service` endpoint is added unless the existing response lacks per-denomination values for the bar. Any new or changed endpoint must be added to `ci-service-api.openapi.yaml` first (architecture is changed before the spec, per GOV-CI-004)
- [ ] [R20] If denomination values must be fetched, queries go through the scope views bound to the caller's `user_id` (`acc.v_user_device_scope`, `acc_v_user_rollup_scope`) so scope is fail-closed and no out-of-scope data reaches the tooltip
- [ ] [R21] Existing API and chart data contracts remain backward-compatible
- [ ] [R22] No new external integration, ingestion or database table is introduced by this feature

## Business Logic and Data Acceptance Criteria

- [ ] [R23] Denomination dollar values are derived as count × face value per Golden Repo P4 (counts are truth, amounts derived), using the denomination catalogue rather than hard-coded face values
- [ ] [R24] Coin dispensers are not shown as separate entries; where the hovered bar represents a TCR with a linked coin dispenser, coin denominations are merged into the TCR's bar and tooltip, consistent with the Golden Repo rule (`REQ-CI-HEOD` coin merging; `page-and-widget-catalog.md`). Applicability depends on which charts are in scope (Open Question)
- [ ] [R25] The Total in the tooltip matches the bar's total as shown elsewhere on the same view (chart, table or export) for the same scope and period
- [ ] [R26] Denominations with no activity or zero value follow the existing chart convention; whether zero-value denominations are listed or omitted is an Open Question and must not be implemented as an assumption
- [ ] [R27] Values with no source (NULL with a quality flag) are excluded or marked per Golden Repo P12, never shown as zero

## Non-Functional Acceptance Criteria

- [ ] [R28] Tooltip render on hover is responsive and does not trigger an additional blocking server round-trip per hover where data is already loaded. No numeric performance target exists in the source (Open Question: NFR targets)
- [ ] [R29] Security and scope: the tooltip exposes no data beyond the user's branch/site and device-model scope (fail-closed, Golden Repo §11 / P9)
- [ ] [R30] Golden Repo terminology is used: "denomination", "End of day total", "TCR", "Coin Dispenser", "Region → Branch/Site → Device"
- [ ] [R31] The implementation does not introduce an unrelated domain or new page
- [ ] [R32] The implementation extends existing built modules (`frontend/` Prism skeleton, `services/ci-service` api unit) rather than re-planning them, per `code-repo-baseline.md`
- [ ] [R33] Unit tests cover tooltip content assembly (entries, colour mapping, Total equals sum, single-denomination bar, empty bar), and a frontend test verifies open on hover and close on pointer-off
- [ ] [R34] Tests use synthetic seeded data from the harness (`dev/ci.sh`, seed sets); no production or bank data

## Traceability

- [ ] [R35] Every implemented change maps back to US AF-99 acceptance criteria (tooltip entries, colour match, Total, close on pointer-off) and to the cited Golden Repo references
- [ ] [R36] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R37] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R38] Open Questions carried forward unanswered (do not implement as assumptions):
  - OQ-A: Which page(s)/chart(s) render the "denomination bar" this tooltip applies to? The story names no page; the Golden Repo describes line charts for Historic EOD and denomination tables, not a stacked denomination bar chart. Likely BLOCKING for scope of implementation
  - OQ-B: Behaviour for a bar with no denomination data or all-zero denominations (empty tooltip, no tooltip, or "No data")
  - OQ-C: Whether zero-value denominations are listed in the tooltip
  - OQ-D: Keyboard-focus and touch-device behaviour for the tooltip (source specifies hover only)
  - OQ-E: Whether the tooltip must also show the bar's category label (e.g. device, date or branch) as a heading; the criteria specify only entries and Total
  - OQ-A11Y: Accessibility and responsive expectations (no source-stated target)

## Assumptions

- [R39] (none)

## Notes

- [R40] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R41] Mark an item complete only after verifying actual implementation code and behavior.
- [R42] Source References used: `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md`, `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`, `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`, `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`, `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (P4, P9, P12), `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md`.