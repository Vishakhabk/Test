# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: Overstock analysis widget shows total cash overage in USD across flagged devices (Feature 10687, US AF-74)

## Functional Acceptance Criteria

- [ ] [R1] The Overstock analysis widget displays a single total cash overage value (US AF-74 acceptance criteria)
- [ ] [R2] The total equals the sum of the cash overage of all flagged devices
- [ ] [R3] Each device's own acceptable-discrepancy rule is applied when that device's overage is calculated, before it is added to the total
- [ ] [R4] Devices that are not flagged contribute nothing to the total
- [ ] [R5] The widget covers ATMs and TCRs only; Coin Dispensers are excluded, per the widget catalog's device scope for Overstock analysis (`cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`)
- [ ] [R6] Alternate path: when no devices are flagged, the widget renders a defined state (no flagged devices); the exact zero or empty presentation is NOT implemented as an assumption (see Open Questions)
- [ ] [R7] Failure path: when the total cannot be calculated, the widget shows an error state and does not display a partial or stale total as if it were correct (error-state wording is an Open Question)

## UI Acceptance Criteria

- [ ] [R8] The total is formatted as USD currency, matching the currency formatting convention of existing widgets and pages
- [ ] [R9] The widget remains part of the Dashboard and keeps its existing link to the Overstock Analysis page (`/overstock`) per the page and widget catalog
- [ ] [R10] UI text follows Prism casing: labels and headings in sentence case (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`)
- [ ] [R11] Accessibility and responsive behavior follow existing dashboard widget conventions; no source-specific criteria are stated for this widget
- [ ] [R12] Existing Prism design-system components and local UI conventions are reused; no new visual pattern is introduced

## API and Integration Acceptance Criteria

- [ ] [R13] The total is computed from scoped data only: only devices in the signed-in user's scope contribute (fail-closed scope per `cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md`, referenced via the architecture overview; P9)
- [ ] [R14] The query for the total joins the user-scope view on the caller's `user_id` (page-scope rule in `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`)
- [ ] [R15] The widget reads current inventory and rule/flag state already maintained by the platform and does not call source systems directly (`cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`)
- [ ] [R16] Existing API contracts (`ci-service-api.openapi.yaml`) remain backward-compatible; any new endpoint or response field is added to the contract first
- [ ] [R17] The exact endpoint, response shape, and table or view supplying flagged devices and per-device overage are NOT defined in the source; mark as Validate and do not invent (see Open Questions)

## Business Logic and Data Acceptance Criteria

- [ ] [R18] Total cash overage = Σ over flagged devices of (that device's overage after applying its acceptable-discrepancy rule)
- [ ] [R19] Money is handled as exact decimal values (`DECIMAL(19,4)` per principle P4), with no floating-point arithmetic
- [ ] [R20] Flagging is determined by the existing Overstock flagging logic; this feature does not redefine flag criteria
- [ ] [R21] Per-device acceptable-discrepancy rules are resolved through the existing rule and threshold configuration (`cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md`) and are not hard-coded
- [ ] [R22] The total reflects configuration changes (threshold or rule changes) without a code change (P11: derived values are refreshed on any input change, including configuration)
- [ ] [R23] A device with missing or unavailable source data (NULL with a quality flag) is excluded rather than counted as zero, per the lineage rule P12; how such devices are surfaced is an Open Question

## Non-Functional Acceptance Criteria

- [ ] [R24] Tenant isolation holds: the total is computed from the tenant's own database only; `tenant_id` constrains every read
- [ ] [R25] Access scoping is fail-closed: a user with no scope rows sees a total of nothing, not a fleet-wide total
- [ ] [R26] No end-customer personal data is read or displayed (P10)
- [ ] [R27] The widget's displayed value shows or is consistent with the "as of" time of the underlying current inventory (freshness tiers, `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`)
- [ ] [R28] Golden Repo terminology is used consistently: Overstock analysis, flagged devices, cash overage, acceptable discrepancy
- [ ] [R29] The implementation introduces no unrelated domain and no concepts outside Cash Intelligence
- [ ] [R30] Verification covers the highest-risk behavior: correct sum across multiple flagged devices, per-device discrepancy rule applied, exclusion of unflagged devices, Coin Dispenser exclusion, scope-limited totals, and USD formatting
- [ ] [R31] Tests follow the harness lanes where applicable (unit, integration against seeded data, end-to-end), using `dev/ci.sh` and the seed sets (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`)

## Traceability

- [ ] [R32] Every implemented change maps back to US AF-74 acceptance criteria, the Overstock analysis entry in the page and widget catalog, or a cited Golden Repo reference
- [ ] [R33] Every non-blocking Open Question that was implemented has a recorded decision plus a one-line rationale in `specs/<slug>/assumptions.md` (no Open Question is silently assumed)
- [ ] [R34] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Open Questions (do not implement as assumptions)

- [R35] **OQ-A (Validate)**: The source does not define how the acceptable-discrepancy rule is expressed (absolute amount, percentage, or per-device setting) or where it is configured. Implementation of the per-device rule must follow the existing threshold and rule configuration, or this question must be resolved first.
- [R36] **OQ-B (Validate)**: Which existing flagging logic and data supplies "flagged devices" and "cash overage" per device is not stated in the provided source context (the Overstock requirements file was not included). Do not invent tables, views, or endpoints.
- [R37] **OQ-C**: Presentation when no devices are flagged (zero total versus an empty state) is not specified.
- [R38] **OQ-D**: Whether the widget total must reconcile exactly with the total shown on the Overstock Analysis page is not stated.
- [R39] **OQ-E**: Treatment of flagged devices lacking current inventory data (for example, an ATM before its first approved EOD) is not specified.

## Assumptions

- [R40] (none)

## Notes

- [R41] Never resolve an Open Question silently. In an unattended run, record the chosen assumption plus rationale in `specs/<slug>/assumptions.md`; blocking questions must instead hold the feature at needs-clarification.
- [R42] Mark an item complete only after verifying actual implementation code and behavior.
- [R43] Source References: US AF-74 (Feature 10687); `cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md`; `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`; `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`; `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`; `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`; `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`.