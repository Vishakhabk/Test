# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a cash operations user, I want a 'Need loading' section in the Cash order management widget so that I can see which ATMs will run empty before their next scheduled order (Feature 10683, User Story AF-70)

## Functional Acceptance Criteria

- [ ] [R1] The Cash order management widget on the Cash Intelligence Dashboard renders a section titled "Need loading" (AF-70 AC1)
- [ ] [R2] The section lists at most 3 ATMs (AF-70 AC2)
- [ ] [R3] Entries are ordered most urgent first (AF-70 AC2)
- [ ] [R4] Only ATMs projected to run empty before their next scheduled order are listed (AF-70 AC3)
- [ ] [R5] An ATM not projected to run empty before its next scheduled order is not listed (AF-70 AC4)
- [ ] [R6] When more than 3 ATMs qualify, only the 3 most urgent are shown (AF-70 AC6)
- [ ] [R7] Each entry shows the device name, the branch, and the relevant metric for that ATM (AF-70 AC5)
- [ ] [R8] Verified paths: 0 qualifying ATMs, 1–2 qualifying ATMs, exactly 3, and more than 3 (primary, alternate, and boundary paths)
- [ ] [R9] The exact definition of "most urgent" ordering, "relevant metric" and the "next scheduled order" source is NOT implemented as an assumption; see Open Questions OQ-1 to OQ-3 under Notes

## UI Acceptance Criteria

- [ ] [R10] The "Need loading" section is placed inside the existing Cash order management dashboard widget without altering its routing to `/forecasting` (`cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`)
- [ ] [R11] Section heading, labels and messages use sentence case per Prism casing rules (e.g. "Need loading", not "Need Loading") (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`)
- [ ] [R12] No trailing colons on labels and no terminal period on single-phrase labels (Prism casing rules)
- [ ] [R13] Numerals are used for countable values (Prism casing rules)
- [ ] [R14] Prism design-system components and tokens are used; no hard-coded colors or spacing that bypass tokens (`prism-naming-and-casing.md`)
- [ ] [R15] Empty state when no ATM qualifies is implemented using Prism conventions; the wording is NOT assumed (see OQ-4)
- [ ] [R16] Accessibility and responsive behavior follow existing dashboard widget conventions; no new patterns introduced
- [ ] [R17] Any fictional sample data in UI examples, fixtures or stories uses invented institution and device names, never real client or end-customer data (Prism casing rules; P10)

## API and Integration Acceptance Criteria

- [ ] [R18] Data for the section is served by ci-service through its read API, following the existing page-query pattern (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`)
- [ ] [R19] The query joins through the caller's scope view (`acc_v_user_device_scope`, bound to `:user_id`), so users see only ATMs in their assigned branches/sites; no scope rows returns no data (fail-closed, P9)
- [ ] [R20] The endpoint requires the authenticated session (KBOP token validated at session start); unauthenticated requests are refused
- [ ] [R21] The Service Provider role cannot see this widget or section (limited to TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages) (`personas-and-roles.md`)
- [ ] [R22] Any new endpoint is added to `ci-service-api.openapi.yaml` and responses validate against the contract in end-to-end tests
- [ ] [R23] The existing `/session`, `/session/tenants` and `/inventory/summary` contracts remain backward-compatible
- [ ] [R24] The new page query is registered so that `PageScopeTest` (every registered page query names a scope view bound to `:user_id`) passes
- [ ] [R25] The exact endpoint path, response schema, and field names are NOT assumed beyond the contract file; Validate against `ci-service-api.openapi.yaml`

## Business Logic and Data Acceptance Criteria

- [ ] [R26] Eligibility is computed only for ATM devices; TCRs and coin dispensers are not listed (the source story and AF-70 refer to ATMs)
- [ ] [R27] Projection of "runs empty" reuses the existing device projection (`cash.device_projection`, days until empty) refreshed by the jobs unit, rather than introducing a second projection algorithm (`freshness-options.md`; `code-repo-baseline.md`)
- [ ] [R28] ATM current inventory is the last approved EOD (`basis = 'last_eod'`), and the section shows an "as of" label carrying the EOD time per the freshness rules (`freshness-options.md`)
- [ ] [R29] Threshold values (if any) are read from configuration and not hard-coded; defaults are taken from `default-threshold-settings.md` and `business-rules.md`
- [ ] [R30] Devices with missing source data (NULL plus quality flag) are excluded, not ranked as zero (P12)
- [ ] [R31] Ties in urgency produce a deterministic, stable order (tie-break rule NOT assumed; see OQ-1)
- [ ] [R32] The section recomputes when its inputs change, including configuration changes (P11)
- [ ] [R33] No end-customer personal data, card data or free-text source fields are read or displayed (P10; `audit-and-security.md`)

## Non-Functional Acceptance Criteria

- [ ] [R34] Tenant isolation holds: the query runs only against the tenant's own database via the per-unit login; a token for tenant 1 never returns tenant 2 data (P5; Decision H)
- [ ] [R35] No cash or breach data is published onto Crossroads topics or Orkes (Decision A)
- [ ] [R36] Application logs carry the KBOP user id and correlation id, never email or tokens (`audit-and-security.md`)
- [ ] [R37] The query is index-supported and meets page-query timing expectations on the `large` seed set; no numeric target is assumed (NFR targets are not stated in the sources)
- [ ] [R38] Money and counts use exact types (`DECIMAL(19,4)` for money) per P4
- [ ] [R39] Monolith architecture respected: the change is built in the existing ci-service/frontend, with no new service introduced
- [ ] [R40] Golden Repo terminology (device, branch/site, region, EOD, TCR, ATM) is used consistently and no unrelated domain is introduced
- [ ] [R41] Tests cover the highest-risk behavior: 3-item cap, ordering, exclusion of non-qualifying ATMs, scope fail-closed, and tenant isolation. TDD artifacts are excluded per generation constraints, so these are verification tests only
- [ ] [R42] Verification uses `dev/ci.sh` seed sets and the Cucumber end-to-end lane (`inventory`-style feature) and the Playwright browser lane, with synthetic data only (`harness-intent.md`)

## Traceability

- [ ] [R43] Every implemented change maps back to AF-70 Acceptance Criteria 1–6 or to a cited Golden Repo rule
- [ ] [R44] Each acceptance criterion has at least one automated or documented verification step
- [ ] [R45] Every non-blocking Open Question that was implemented has a recorded decision and one-line rationale in `specs/<slug>/assumptions.md` (no Open Question is silently assumed)
- [ ] [R46] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R47] Source references used: `page-and-widget-catalog.md`, `personas-and-roles.md`, `freshness-options.md`, `code-repo-baseline.md`, `audit-and-security.md`, `prism-naming-and-casing.md`, `harness-intent.md`, `architecture-overview.md`

## Assumptions

- [R48] (none)

## Notes

- [R49] Never resolve an Open Question silently. In an unattended run, record the chosen assumption and rationale in `specs/<slug>/assumptions.md`; blocking questions must instead hold the feature at needs-clarification.
- [R50] Mark an item complete only after verifying actual implementation code and behavior.
- [R51] **Open Questions (carried forward unanswered; do not implement as assumptions):**
  - **OQ-1**: The source does not define "most urgent" (e.g. fewest days until empty, earliest projected empty time) or the tie-break rule.
  - **OQ-2**: The source does not define "the relevant metric" shown per entry (e.g. days until empty, projected empty time, current inventory).
  - **OQ-3**: The source of "next scheduled order" (CO scheduled-order data vs the replenish schedule in `cfg_`/`ops_`) and how an ATM with no scheduled order is treated are not stated; see also `assumptions-dependencies-open-questions.md`.
  - **OQ-4**: The empty-state wording and behavior when no ATM qualifies are not specified.
  - **OQ-5**: Whether the section respects the widget's existing region/branch scope filters or only the user's assigned scope is not stated.