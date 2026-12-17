# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: 10701 — Total devices summary card on the Current Device Inventory page (US AF-88)

## Functional Acceptance Criteria

- [ ] [R1] The Current Device Inventory page shows a summary card labelled for total devices (US AF-88 AC1)
- [ ] [R2] The card shows the count of all devices in the fleet (US AF-88 AC2)
- [ ] [R3] The card is visible when the page opens at the regions level, the default drill level (US AF-88 AC3; `REQ-CI-CDI`, `req-historic-eod-inventory.md` default drill pattern)
- [ ] [R4] The count is computed from devices within the signed-in user's scope; a user with no scope rows sees no devices (fail-closed) (`audit-and-security.md`, `personas-and-roles.md`, `identity-and-access` §11 as cited in the architecture overview)
- [ ] [R5] Coin dispensers are not counted as separate devices; each is rolled into its linked TCR (`page-and-widget-catalog.md` device scope for Current device inventory)
- [ ] [R6] The count honours the existing `locationId` and `deviceType` filters of `GET /inventory/summary` (`code-repo-baseline.md`, `REQ-CI-CDI-001`, `REQ-CI-CDI-005`)
- [ ] [R7] Primary path (devices in scope), empty path (no devices in scope shows a zero count), and failure path (summary request fails) each have defined observable behaviour, with failure handling following existing page conventions

## UI Acceptance Criteria

- [ ] [R8] The card is added to the existing Current Device Inventory summary cards area, alongside the current cash card, not as a new page or route (`code-repo-baseline.md`; `/inventory` per `page-and-widget-catalog.md`)
- [ ] [R9] The card label is sentence case (for example "Total devices"), with no trailing colon or terminal period (`prism-naming-and-casing.md`)
- [ ] [R10] The count is shown as a numeral (`prism-naming-and-casing.md`)
- [ ] [R11] The card uses Prism components and design tokens already vendored in `frontend/`; no ad hoc styling or new `brand` token usage (`prism-naming-and-casing.md`, `code-repo-baseline.md`)
- [ ] [R12] Loading and error states of the card follow existing summary card behaviour on the page
- [ ] [R13] Accessibility and responsive behaviour match the existing summary cards; the specific accessibility and responsive requirements for this card are not stated in the source (see Open Questions)

## API and Integration Acceptance Criteria

- [ ] [R14] The device count is served by the existing `GET /inventory/summary` endpoint, which already returns devices and current cash in the user's scope (`code-repo-baseline.md`); any change to its response is additive only
- [ ] [R15] The response shape stays consistent with `ci-service-api.openapi.yaml`; the contract is updated first if a new field is needed, and the acceptance response is checked against it (`code-repo-baseline.md` contract tests)
- [ ] [R16] Existing consumers of `/inventory/summary` (current cash card) remain unaffected (backward compatible)
- [ ] [R17] The frontend calls the endpoint with the token it is given and does not compute the count client-side from other data
- [ ] [R18] No new source-system or CO/iQ integration is introduced; the count reads CI's own database (`architecture-overview.md` decision A)

## Business Logic and Data Acceptance Criteria

- [ ] [R19] "Device" counting follows the fleet definition: ATMs and TCRs, with Coin Dispensers rolled into the linked TCR (`page-and-widget-catalog.md`, `req-historic-eod-inventory.md` coin merge rule)
- [ ] [R20] The count is read through the scope views (`acc_v_user_device_scope` and related views) bound to the caller's `user_id`, never through unscoped tables (`PageScopeTest` convention, `code-repo-baseline.md`; principle P9)
- [ ] [R21] Service Provider users see only devices whose model they service, and the card appears for them only if the Current Device Inventory page is accessible to them; page access is not stated in the source (`personas-and-roles.md`; see Open Questions)
- [ ] [R22] The count excludes devices not in the tenant of the caller; tenant isolation is preserved (one database per tenant, decision H)
- [ ] [R23] No money-valued or imputed data is introduced; the count is an integer derived from existing device records (principle P12)
- [ ] [R24] Edge cases covered: zero devices, devices disabled or removed from the fleet (inclusion rule not stated; see Open Questions), and a filter that matches no devices

## Non-Functional Acceptance Criteria

- [ ] [R25] Access control is enforced server-side; the card never shows counts outside the caller's branch and device-model scope (`audit-and-security.md`, `identity-and-access` §11 per `architecture-overview.md`)
- [ ] [R26] No staff or end-customer personal data is added to the response, logs, or the card (principle P10; logs carry user id and correlation id only)
- [ ] [R27] The query for the count performs acceptably against the `large` seed set, consistent with existing page timing tests (`code-repo-baseline.md`; no numeric performance target is stated in the source, see Open Questions)
- [ ] [R28] The count reflects current inventory data as updated by feed runs, labelled and refreshed the same way as the other Current Inventory values (`freshness-options.md`)
- [ ] [R29] Golden Repo terminology is used: "device", "region", "branch/site", "TCR", "Coin Dispenser", "Current Device Inventory" (`glossary.md`, `page-and-widget-catalog.md`)
- [ ] [R30] The implementation does not introduce an unrelated domain (no forecasting, health, or order-management logic is added)
- [ ] [R31] Tests cover the highest-risk behaviour: unit test of the count query scope (`PageScopeTest`-style), integration test on seeded tenants including cross-tenant isolation, an API acceptance (Cucumber `inventory` feature) check against the contract, a Vitest component test for the card, and an end-to-end check that the card is visible at the regions level (`code-repo-baseline.md` test lanes)

## Traceability

- [ ] [R32] Every implemented change maps back to a US AF-88 acceptance criterion, a source-backed Golden Repo reference (`code-repo-baseline.md`, `page-and-widget-catalog.md`, `req-historic-eod-inventory.md`), or an entry in Assumptions
- [ ] [R33] Every non-blocking Open Question that was implemented has a recorded decision plus a one-line rationale in `specs/<slug>/assumptions.md` (no Open Question is silently assumed)
- [ ] [R34] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R35] Source references used are cited in the spec: `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`, `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`, `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`, `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`, `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`

## Open Questions (must not be implemented as assumptions)

- [R36] OQ-A: Exact card label wording. The story says "labelled for total devices" without the literal text. Do not hard-code beyond the sentence-case convention without product confirmation.
- [R37] OQ-B: Whether a linked Coin Dispenser or a disabled, offline or decommissioned device counts toward the total. The source states only that coin dispensers roll into the linked TCR on this page; any other exclusion is unconfirmed.
- [R38] OQ-C: Whether the card count changes as the user drills to branch or device level or applies the filters. The story only requires visibility at the regions level; the card's behaviour at deeper levels is not stated.
- [R39] OQ-D: Whether Service Provider users can see the Current Device Inventory page and this card. Their role is stated to see only the TCR/TCD pages (`personas-and-roles.md`).
- [R40] OQ-E: Accessibility, responsive and performance targets for the card are not stated in the source, and no NFR targets exist in the Golden Repo (`draft-status-and-gaps.md`).

## Assumptions

- [R41] (none)

## Notes

- [R42] Never resolve an Open Question silently. In an unattended run, record the chosen assumption and rationale in `specs/<slug>/assumptions.md`; blocking questions must instead hold the feature at needs-clarification.
- [R43] Mark an item complete only after verifying actual implementation code and behavior.
- [R44] Extend the existing `GET /inventory/summary` endpoint and Home/inventory summary cards rather than creating new modules; the baseline lists the summary cards as Built and the rest of the Current Device Inventory page as not built.