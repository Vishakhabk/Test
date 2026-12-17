# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a user, I want a thousands-abbreviated Y-axis and a legend showing only the denominations in the data so that I can read the denomination chart quickly (Feature 10710; User Story AF-97)

## Functional Acceptance Criteria

- [ ] [R1] The Y-axis of the denomination chart on the Current Device Inventory page displays values abbreviated in thousands (k)
- [ ] [R2] The legend lists a denomination only when that denomination is present in the current data shown by the chart
- [ ] [R3] A denomination absent from the current data does not appear in the legend
- [ ] [R4] When the chart data changes, the legend is recomputed and reflects the denominations present in the new data (no stale entries remain; newly present denominations appear)
- [ ] [R5] Behavior is verified for the primary path (mixed denominations present), the alternate path (a single denomination present), and the edge path (no denominations present; the legend renders no entries without error)
- [ ] [R6] The denomination chart continues to render for the same scope and filters as before (location and device type filters per REQ-CI-CDI-001 and REQ-CI-CDI-005 as built); only Y-axis formatting and legend membership change

## UI Acceptance Criteria

- [ ] [R7] The Y-axis tick labels use compact thousands notation ("k") as stated in the story; the exact formatting of values below 1,000 and of non-integer thousands is not defined by the source (see Open Questions) and must not be implemented as an assumption
- [ ] [R8] Legend entries use the denomination labels already used on the Current Device Inventory page and the Golden Repo ($100 through $0.01 naming); no new denomination labels are introduced
- [ ] [R9] The legend is rendered from the denominations present in the current data rather than from a fixed list of all denominations
- [ ] [R10] Any new or changed UI text follows Prism naming and casing: sentence case for labels and messages, Title Case only for names, no trailing colons on labels, numerals for countable values (`global/03-engineering-architecture/prism-naming-and-casing.md`)
- [ ] [R11] Existing Prism design-system components and local chart conventions in `frontend/` are reused; no ad hoc styling is introduced
- [ ] [R12] Accessibility and responsive expectations: no source-stated requirement exists beyond existing page behavior; the chart and legend must not regress existing keyboard, contrast, or responsive behavior of the page (verification only, no new behavior implied)

## API and Integration Acceptance Criteria

- [ ] [R13] The denomination chart data is read through the existing scoped inventory read path of the api unit (page queries bound to the caller's `user_id` via the scope views, e.g. `acc_v_user_device_scope`); no scope bypass is introduced
- [ ] [R14] No existing API contract is broken; any change to `ci-service-api.openapi.yaml` is backward-compatible. Whether a new or extended endpoint is needed for per-denomination chart data is not stated in the source: mark Validate against the current contract (only `/session`, `/session/tenants` and `/inventory/summary` are built per `code-repo-baseline.md`) and do not invent endpoints, schemas, or tables
- [ ] [R15] If denomination data is derived client-side from an existing response, no new network calls or contract fields are added without being recorded as a Validate item
- [ ] [R16] Per-denomination data source follows the approved data model (`cash.device_inventory_current_line` in the architecture); table or column names not stated in the Golden Repo are not invented

## Business Logic and Data Acceptance Criteria

- [ ] [R17] "Present in the current data" is evaluated against the data set currently displayed by the chart, after scope, location, and device type filters are applied
- [ ] [R18] The exact meaning of "present" (count greater than zero vs. any returned row, and handling of zero-count denominations) is not defined by the source: treat as an Open Question and do not implement as an assumption
- [ ] [R19] Denomination set and ordering follow the Golden Repo reference denominations ($100 through $0.01 as used in `req-historic-eod-inventory.md`); no denominations are invented
- [ ] [R20] Coin dispenser handling follows the Current Device Inventory rule (coin dispensers rolled into the linked TCR per `page-and-widget-catalog.md`); the legend reflects denominations after that roll-up
- [ ] [R21] Amounts remain derived from counts and money remains exact (`DECIMAL(19,4)`, principle P4 in `architecture-overview.md`); abbreviation to "k" is display formatting only and does not alter stored or computed values
- [ ] [R22] Empty-data and error states from the existing page are preserved

## Non-Functional Acceptance Criteria

- [ ] [R23] Security and permissions: chart data respects the user's branch and site scope and fail-closed behavior (principle P9; no scope rows means no data); Service Provider and other role access rules are unchanged
- [ ] [R24] Golden Repo terminology (denomination, Current Device Inventory, TCR, coin dispenser) and the Prism naming and casing rules are applied where this feature touches them
- [ ] [R25] The implementation does not introduce an unrelated domain, new data ingestion, new tables, or new configuration settings
- [ ] [R26] No end-customer or personal data is introduced into chart data, fixtures, or logs; fixtures use synthetic data only (`harness-intent.md`)
- [ ] [R27] Tests or verification cover the highest-risk behavior: Y-axis "k" formatting, legend containing only present denominations, legend update on data change, and the empty-data case. Use the existing harness lanes (Vitest for the frontend, Playwright for the browser flow, seeded data via `dev/ci.sh`) per `code-repo-baseline.md`, noting that the harness is for developer verification and QA verifies the deployed product separately (DEC-031)
- [ ] [R28] Performance: no regression in Current Device Inventory page load or chart render; no source-stated performance target exists (not invented)

## Traceability

- [ ] [R29] Every implemented change maps back to the User Story AF-97 acceptance criteria (thousands-abbreviated Y-axis; legend shows only present denominations; absent denominations excluded; legend reflects changed data)
- [ ] [R30] Every implemented change maps to the Golden Repo reference `req-historic-eod-inventory.md` (Y-axis abbreviated in thousands, "k", acceptance criterion 3 of the EOD trend chart) where terminology and behavior overlap; note that this reference describes the Historic EOD Inventory multi-line chart and applies here only for the thousands abbreviation convention, not for chart behavior
- [ ] [R31] Source References are cited for Golden Repo files actually used: `cash-intelligence/domain/page-and-widget-catalog.md`, `cash-intelligence/architecture/architecture-overview.md`, `automation-cash-intelligence/05-delivery/code-repo-baseline.md`, `global/03-engineering-architecture/prism-naming-and-casing.md`, `automation-cash-intelligence/05-delivery/harness/harness-intent.md`, `automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md`
- [ ] [R32] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R33] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Open Questions (source gaps; do not implement as assumptions)

- [R34] Exact number formatting for the "k" abbreviation (values under 1,000, non-integer thousands such as 1.5k, rounding, currency symbol on axis ticks) is not stated in the source.
- [R35] Definition of "present in the current data" for the legend (non-zero count only vs. any row) is not stated in the source.
- [R36] Whether the chart's data comes from an existing endpoint response or requires a new or extended endpoint is not stated; only `/inventory/summary` exists in the built api unit.
- [R37] Whether the denomination chart is a bar, stacked, or other chart type, and which series the legend keys on, is not stated in the source for the Current Device Inventory page.

## Assumptions

- [R38] (none)

## Notes

- [R39] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R40] Mark an item complete only after verifying actual implementation code and behavior.