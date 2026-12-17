# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: 10728 — As a cash operations user, I want ATMs projected to be empty before their next scheduled order to be flagged automatically so that I can act before they run out of cash (US AF-115)

## Functional Acceptance Criteria

- [ ] [R1] The system compares each ATM's projected empty date with its next scheduled order date
- [ ] [R2] An ATM whose projected empty date falls before its next scheduled order date is flagged
- [ ] [R3] An ATM whose projected empty date falls on or after its next scheduled order date is not flagged
- [ ] [R4] Flagging applies without any ATM Cash Level Status configuration being set by an admin
- [ ] [R5] The flag recomputes for the touched ATMs when its inputs change (projection refresh or scheduled order change), consistent with the rule that derived/materialized values are refreshed on any input change
- [ ] [R6] Only ATM devices are evaluated for this flag; the story is silent on TCRs and Coin Dispensers, so any wider device scope is not implemented (see Open Question OQ-1)

## UI Acceptance Criteria

- [ ] [R7] Settings contains no threshold control for ATM Cash Level Status
- [ ] [R8] Flagged ATMs are visibly distinguished wherever ATM cash status is shown on pages in this feature's scope (see Open Question OQ-2 for placement)
- [ ] [R9] Labels, badges and messages added for the flag use sentence case, with no trailing colons and no terminal period on single-phrase labels (Prism naming and casing)
- [ ] [R10] Flag display follows existing design-system (Prism) and local UI conventions
- [ ] [R11] Flag display is accessible and responsive consistent with existing pages (flag state not conveyed by color alone)

## API and Integration Acceptance Criteria

- [ ] [R12] The flag is exposed only through existing ci-service API patterns, and exact endpoints, fields and schemas not stated in the sources are marked Validate or left as Open Questions
- [ ] [R13] Any new or changed API response remains backward-compatible with `ci-service-api.openapi.yaml` unless the spec explicitly requires a breaking change
- [ ] [R14] The flag is calculated from the stored projection (`cash.device_projection`) and the ATM's scheduled order data; it is not computed from source systems at request time
- [ ] [R15] ATM data is consumed as loaded by the Cash Optimizer connector path (CO forecasts and orders); no change is made to source applications
- [ ] [R16] Page queries applying the flag remain scoped through the caller's `user_id` scope views, with no scope rows meaning no data (fail-closed)

## Business Logic and Data Acceptance Criteria

- [ ] [R17] The projected empty date comes from the existing forecast and projection data (days until empty); no value is imputed when a source value is unavailable
- [ ] [R18] When an ATM has no projected empty date or no next scheduled order date, behavior follows Open Question OQ-3 and is not implemented as an assumption
- [ ] [R19] The comparison is strictly "projected empty date before next scheduled order date"; the same-day boundary is not flagged
- [ ] [R20] Business dates used in the comparison follow the source-specific business-date rule assigned at ingestion (no re-derivation across sources)
- [ ] [R21] Any persisted flag state is tenant-scoped (database per tenant, `tenant_id` on rows) and versioned or refreshed per the projection refresh pattern
- [ ] [R22] Configuration is not added: no setting, rule parameter or threshold is created for ATM Cash Level Status flagging (admin-configurable thresholds are out of scope)
- [ ] [R23] Error handling and edge cases (missing projection, missing order schedule, stale feed) are covered per the resolved Open Questions

## Non-Functional Acceptance Criteria

- [ ] [R24] Access control: users see flags only for ATMs within their branch/site scope; Service Provider visibility follows Open Question OQ-4 and is not assumed
- [ ] [R25] Flag computation stays within the projection refresh pattern and does not degrade existing page query performance
- [ ] [R26] Freshness of the flag follows the feed tier's latency and the "as of" convention; no new freshness target is invented (see Open Question OQ-5)
- [ ] [R27] Golden Repo terminology (ATM, projected empty date, scheduled order, Cash Level Status) and the business rules in `business-rules.md` and `default-threshold-settings.md` are applied exactly where this feature touches them
- [ ] [R28] The implementation does not introduce an unrelated domain (no TCR, Coin Dispenser or Overstock behavior is changed)
- [ ] [R29] No end-customer PII or staff personal data is ingested, stored or logged for this feature
- [ ] [R30] Unit and integration tests, using the harness seed sets and the controlled clock, cover the highest-risk behavior: before, equal, after boundary; no configuration present; scope filtering
- [ ] [R31] Tests verify Settings exposes no ATM Cash Level Status control

## Traceability

- [ ] [R32] Every implemented change maps back to US AF-115 acceptance criteria and to cited Golden Repo requirements (for example `REQ-CI-AUSE`, `REQ-CI-COM` and the business rules in `business-rules.md`)
- [ ] [R33] Every non-blocking Open Question that was implemented has a recorded decision plus a one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R34] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R35] Source References include only the Golden Repo files actually used (for example `business-rules.md`, `default-threshold-settings.md`, `req-atm-usage.md`, `req-atm-cash-replenish-history.md`, `page-and-widget-catalog.md`, `freshness-options.md`, `prism-naming-and-casing.md`, `identity-and-access.md`)

## Open Questions (must not be implemented as assumptions)

- [R36] **OQ-1** (non-blocking): Does the flag apply to ATMs only, or also to TCRs? The story says ATMs; any wider scope is undecided.
- [R37] **OQ-2** (non-blocking): On which page(s) and widgets is the flag shown (Dashboard, Cash Order Management, Current Device Inventory, ATM Usage)? The story states behavior, not placement.
- [R38] **OQ-3** (blocking for edge handling): How is an ATM treated when it has no projected empty date or no next scheduled order date (not flagged, flagged, or shown as unknown)?
- [R39] **OQ-4** (non-blocking): Is the flag visible to Service Provider users, who are limited to TCR/TCD pages?
- [R40] **OQ-5** (non-blocking): What is the freshness expectation for the flag (the PRD has no target; ATM current data is the last approved EOD)?
- [R41] **OQ-6** (non-blocking): How is the flag related to the existing default threshold settings and Dashboard widget logic, and does it replace or coexist with them?

## Assumptions

- [R42] (none)

## Notes

- [R43] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R44] Mark an item complete only after verifying actual implementation code and behavior.