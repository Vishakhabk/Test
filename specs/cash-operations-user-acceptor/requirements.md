# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a cash operations user, I want an 'Acceptor emptying' section in the Cash order management widget so that I can see which ATMs are about to reach bill acceptor capacity (Feature 10684, User Story AF-71)

## Functional Acceptance Criteria

- [ ] [R1] The Cash order management widget renders an "Acceptor emptying" section (US AF-71)
- [ ] [R2] The section lists at most 3 ATMs projected to reach bill acceptor capacity
- [ ] [R3] Listed ATMs are ordered most urgent first
- [ ] [R4] When more than 3 ATMs qualify, only the 3 most urgent are shown
- [ ] [R5] Each entry shows the device name, the branch, and the days until full
- [ ] [R6] An ATM whose bill acceptor is already full shows "Full now" instead of days until full
- [ ] [R7] An ATM that is not yet full never shows "Full now"
- [ ] [R8] Primary path (1–3 qualifying ATMs), alternate path (more than 3 qualifying ATMs), and the already-full path are each covered by observable behavior
- [ ] [R9] Failure and empty paths (no qualifying ATMs, projection unavailable for a device) are handled per Open Questions below and not by assumption
- [ ] [R10] The section is limited to ATM devices, and the ordering and "days until full" definition follow the Open Questions below, not an implementer's guess

## UI Acceptance Criteria

- [ ] [R11] The "Acceptor emptying" section appears inside the Cash order management widget, which maps to the `/forecasting` page per the page and widget catalog (cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md)
- [ ] [R12] Each list entry presents device name, branch, and days-until-full (or "Full now") in a consistent, scannable layout
- [ ] [R13] User-visible text uses sentence case per Prism naming and casing (e.g. "Acceptor emptying", "Full now") and numerals for counts (cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md)
- [ ] [R14] No trailing colons or terminal periods are used on labels or single-phrase text, per Prism casing rules
- [ ] [R15] The section uses Prism components and design-system conventions already used by the widget; no custom visual conventions are introduced
- [ ] [R16] Accessibility and responsive behavior follow existing widget patterns (no source-stated requirement beyond Prism conventions; see Open Questions for empty/loading states)
- [ ] [R17] The "Full now" state is distinguishable from a numeric days value without relying on color alone (verify against local Prism accessibility conventions)

## API and Integration Acceptance Criteria

- [ ] [R18] Data for the section is served by ci-service's api unit through a scoped query consistent with the documented contract in cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml; the exact endpoint and response shape are Validate and must be taken from that contract or added to it first, not invented
- [ ] [R19] Existing contracts (`/session`, `/session/tenants`, `/inventory/summary`) remain backward-compatible
- [ ] [R20] The page query reads through the user's scope view bound to `:user_id` (e.g. `acc_v_user_device_scope`) so results respect the caller's branch/site scope and fail closed with no scope rows (cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md P9; `PageScopeTest` must continue to pass)
- [ ] [R21] Tenant isolation holds: the query runs only against the caller's tenant database and never returns another tenant's devices
- [ ] [R22] Any new endpoint requires the same token validation and tenant resolution as existing endpoints (code-repo-baseline.md)
- [ ] [R23] The days-until-full figure is read from the projection data produced by the jobs unit (see Business Logic below); no ad-hoc recomputation in the request path unless the architecture states it

## Business Logic and Data Acceptance Criteria

- [ ] [R24] "Days until full" is sourced from the device projection ("days until empty and full") maintained by the jobs unit (code-repo-baseline.md, jobs unit; cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md, `cash.device_projection`)
- [ ] [R25] The bill acceptor capacity basis follows the stored acceptor capacity source (`acceptor_capacity_source`, including `cm_threshold_proxy` per D-A9 in cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md); no capacity value is invented where the source is absent
- [ ] [R26] Where a device has no acceptor capacity or projection, the value is treated as not available (NULL plus quality flag per P12) and the device is excluded rather than ranked as zero (architecture-overview.md P12)
- [ ] [R27] Ordering "most urgent first" is derived from the projection value as defined in Open Questions (OQ-1); ties are resolved deterministically only once OQ-1 is answered
- [ ] [R28] The top-3 limit is applied after scoping and ordering, so a user only ever sees ATMs inside their branch/site scope
- [ ] [R29] Coin dispensers are excluded; the section lists ATMs (feature text) and device-scope behavior for TCRs follows Open Questions (OQ-2)
- [ ] [R30] "Full now" is displayed only when the device's bill acceptor is recorded as full per the source-defined condition (OQ-3); it is never inferred from a low days value
- [ ] [R31] Data shown reflects the latest feed run, with ATM data as of the last approved EOD per the freshness design (freshness-options.md: ATM current = last approved EOD; CO has no intraday data)
- [ ] [R32] No end-customer PII or disallowed source columns are introduced (cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md)

## Non-Functional Acceptance Criteria

- [ ] [R33] Access is limited to authenticated users; the section respects Admin and User role scoping (personas-and-roles.md); Service Provider visibility of this widget section follows Open Questions (OQ-5) rather than assumption
- [ ] [R34] Reads performed by the new query use only the ci_api unit's existing grants; no new database privileges are introduced without updating `V1_85__grants.sql` and `tests/db/expected_grants.txt`
- [ ] [R35] No staff or device data is written to logs beyond KBOP user id and correlation id (audit-and-security.md)
- [ ] [R36] Golden Repo terminology (device, branch/site, current inventory, bill acceptor) and business rules are used consistently; the implementation does not introduce an unrelated domain
- [ ] [R37] Tests cover the highest-risk behavior: top-3 cap, ordering, "Full now" vs numeric days, scope filtering, tenant isolation, and the empty state, using the harness (`dev/ci.sh test-unit`, `test-quick`/`test-service`, and the seeded sets in `dev/seed/sets.json`) with synthetic data only
- [ ] [R38] If an API endpoint is added, the response is checked against the API contract copy in `tests/contracts/` and a Cucumber feature covers the path (code-repo-baseline.md test lanes)
- [ ] [R39] `PageScopeTest` (every registered page query names a scope view bound to `:user_id`) passes with the new query

## Traceability

- [ ] [R40] Every implemented change maps back to a source-supported statement in US AF-71's description or acceptance criteria, or to a cited Golden Repo reference
- [ ] [R41] The Cash order management widget's route and detail page are consistent with page-and-widget-catalog.md (`/forecasting`, Cash Order Management)
- [ ] [R42] Source References actually used are cited in the implementing change: cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md, cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md, cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md, cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md, cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md, cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md, cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md, cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md
- [ ] [R43] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R44] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Open Questions (do not implement as assumptions)

- [ ] [R45] **OQ-1 (blocking)** Ordering and definition of "days until full": which projection value (and which rounding or truncation, e.g. fractional vs whole days) defines "days until full" and "most urgent"? The user story does not define it and the Golden Repo files provided state projections exist (`cash.device_projection`) without defining the acceptor-full calculation. Not to be implemented as an assumption.
- [ ] [R46] **OQ-2** Device scope: the story says ATMs; the widget catalog lists Cash order management as covering ATMs and TCRs. Confirm whether TCR bill acceptors are in or out of this section.
- [ ] [R47] **OQ-3** Definition of "already full" (source field or threshold that triggers "Full now", e.g. whether it is the acceptor-full status, a projection of 0 days, or a capacity threshold). Not to be inferred.
- [ ] [R48] **OQ-4** Qualification rule: what makes an ATM "projected to reach capacity" (a horizon or threshold in days, or any ATM with a projection), and whether a Settings-configurable default exists (none appears in the provided threshold references).
- [ ] [R49] **OQ-5** Behavior for Service Provider role, which per personas-and-roles.md sees only TCR/TCD pages, regarding this widget.
- [ ] [R50] **OQ-6** Empty, loading, and error states of the section (no qualifying ATMs, projection unavailable), which are not specified in the story.
- [ ] [R51] **OQ-7** Whether the section is placed in the Dashboard widget, the `/forecasting` detail page, or both, and whether entries link anywhere (the story specifies display only).
- [ ] [R52] **OQ-8** Exact API surface (new endpoint vs extension of an existing one) and its response shape, to be fixed in the API contract before implementation.

## Assumptions

- [R53] (none)

## Notes

- [R54] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R55] Mark an item complete only after verifying actual implementation code and behavior.