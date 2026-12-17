# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a cash operations user, I want a breadcrumb picker menu so that I can jump directly to any region or branch (Feature 10705, US AF-92)

## Functional Acceptance Criteria

- [ ] [R1] Clicking the top-level breadcrumb link opens a picker menu listing all regions
- [ ] [R2] Clicking the down-arrow of the top-level breadcrumb opens a picker menu listing all regions
- [ ] [R3] Clicking a selected region's breadcrumb link opens a picker menu listing the branches of that region
- [ ] [R4] Clicking a selected region's breadcrumb down-arrow opens a picker menu listing the branches of that region
- [ ] [R5] Choosing a region in the picker navigates directly to that region (source requires direct navigation; no intermediate step)
- [ ] [R6] Choosing a branch in the picker navigates directly to that branch
- [ ] [R7] The picker works from any current drill level, so a user can jump to any region or branch without stepping through intermediate levels (`req-historic-eod-inventory.md`, drill-down story, criterion 3)
- [ ] [R8] Breadcrumb drill-down by region and branch picker behaves consistently on each page that uses the region → branch breadcrumb (Historic EOD Inventory and TCR Usage Health are stated in source; applicability to other pages is an Open Question, see Notes)
- [ ] [R9] The device level does not drill further and has no picker beyond what the source states (`req-historic-eod-inventory.md`, criterion 5)

## UI Acceptance Criteria

- [ ] [R10] Picker menu opens from both the breadcrumb link and its adjacent down-arrow control
- [ ] [R11] The breadcrumb path continues to display a count chip at each level after picker navigation (`req-historic-eod-inventory.md`)
- [ ] [R12] Picker menu is keyboard-operable (open, move between entries, select, dismiss) and exposes accessible names and roles, consistent with the Prism design system
- [ ] [R13] Picker entries and labels follow Prism casing: sentence case for labels and messages, Title Case only for component or page names (`prism-naming-and-casing.md`)
- [ ] [R14] No picker label, menu entry, or message uses a trailing colon or a terminal period on single-phrase text (`prism-naming-and-casing.md`)
- [ ] [R15] Existing Prism components and tokens are used for the menu, with no custom styling that bypasses semantic tokens (`prism-naming-and-casing.md`)
- [ ] [R16] Picker menu behavior on narrow viewports, long lists, and dismissal (outside click, Escape) is implemented per Prism conventions; exact specifics not stated in source are Validate items
- [ ] [R17] Empty picker state (a region with no branches visible to the user) shows a sentence-case message; exact copy is not source-stated and is Validate

## API and Integration Acceptance Criteria

- [ ] [R18] Picker contents come from the signed-in user's scoped location data (regions and branches the user may see), obtained through the existing `ci-service` api unit and its scope views (`audit-and-security.md`, `code-repo-baseline.md`)
- [ ] [R19] Existing contracts remain backward-compatible unless a spec change is approved; any new endpoint for listing regions or branches is added to `ci-service-api.openapi.yaml` first (exact endpoint, path, and payload are not stated in source and are Validate)
- [ ] [R20] Picker queries join through the user-scoped location view bound to `:user_id` and return no locations when the user has no scope rows (fail-closed, P9 in `architecture-overview.md`)
- [ ] [R21] The api unit does not rely on database session or connection state for scoping
- [ ] [R22] A new page query, if added, is registered so `PageScopeTest` verifies it names a scope view bound to `:user_id` (`code-repo-baseline.md`)

## Business Logic and Data Acceptance Criteria

- [ ] [R23] The location hierarchy used by the picker is Region → Branch/Site → Device, as defined in the domain model and navigation (`product-overview.md`, `page-and-widget-catalog.md`)
- [ ] [R24] A user with Admin or User role sees only regions and branches within their assigned branches/sites; "All branches / sites" users see all (`personas-and-roles.md`)
- [ ] [R25] A user assigned a region sees the region's branches and sites in the picker (DDL deviation D-B2 in `ddl-deviations.md`)
- [ ] [R26] Service Provider users reach the picker only on pages they can access (TCR/TCD Maintenance Status and TCR/TCD Usage and Health) and see only locations containing devices of their serviced models; no serviced models yields an empty picker (fail-closed) (`personas-and-roles.md`)
- [ ] [R27] The picker adds no new persistence and holds no state outside the current navigation scope
- [ ] [R28] Breadcrumb and picker selection preserve other page state defined by each page's own requirements (period, device type filter); which state carries over on jump is not stated in source and is an Open Question, see Notes

## Non-Functional Acceptance Criteria

- [ ] [R29] Security: picker data respects user scope on every request; a user cannot obtain region or branch names outside their scope by calling the endpoint directly
- [ ] [R30] Tenant isolation: picker queries run only against the signed-in tenant's database (decision H, `architecture-overview.md`)
- [ ] [R31] Logs carry the KBOP user id and correlation id only, never email or tokens (`audit-and-security.md`)
- [ ] [R32] Golden Repo terminology is used: region, branch/site, device, breadcrumb, count chip, Prism design-system names and casing
- [ ] [R33] The implementation does not introduce an unrelated domain, new data entities, or source-system reads
- [ ] [R34] No end-customer personal data is displayed or stored by the picker (P10)
- [ ] [R35] Performance target for picker open time is not stated in source; do not invent one (Open Question, see Notes)
- [ ] [R36] Tests or verification steps cover: top-level picker (link and arrow), region picker (link and arrow), region selection, branch selection, scope restriction for each role, fail-closed with no scope, and keyboard operation

## Traceability

- [ ] [R37] Every implemented change maps back to the five acceptance criteria of US AF-92 or to `req-historic-eod-inventory.md` (drill-down story) and `req-tcr-usage-health.md` (scope and breadcrumb story)
- [ ] [R38] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R39] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Assumptions

### ASM-1
- [R40] Statement: The picker is a reusable breadcrumb capability applied to each page that already has a region → branch breadcrumb, not only the two pages whose source text names it.
- [R41] Source: US AF-92 description ("Breadcrumb links and their down-arrows give a shortcut across the hierarchy"); `req-historic-eod-inventory.md` and `req-tcr-usage-health.md` name breadcrumb drilling on those pages only.
- [R42] Rationale: The story is page-agnostic, and a shared component avoids per-page duplication.
- [R43] Potential impact: If other pages (for example Overstock Analysis or Cash Order Management) have no region/branch breadcrumb, nothing is added there; if the product wants the picker on fewer pages, scope narrows.
- [R44] Confidence: medium
- [R45] Recommended resolution: Product Owner confirms the list of pages that carry the breadcrumb picker.

### ASM-2
- [R46] Statement: Picker entries are ordered alphabetically by region or branch name.
- [R47] Source: Not stated in source; inferred for predictable scanning.
- [R48] Rationale: A deterministic order is needed for testable behavior; no ordering rule exists in the sources.
- [R49] Potential impact: A different intended order (for example by device count or custom region order) would change list order only.
- [R50] Confidence: low
- [R51] Recommended resolution: Product Owner or design confirms the ordering rule.

### ASM-3
- [R52] Statement: Selecting an entry navigates within the current page, keeping the current page's other filters (period, device type) as they are.
- [R53] Source: Inferred from the drill-down behavior in `req-historic-eod-inventory.md` (filters apply at all drill levels).
- [R54] Rationale: Existing drill-down keeps the filters; the picker is a shortcut for the same navigation.
- [R55] Potential impact: If a jump should reset filters, users would see different data after navigating.
- [R56] Confidence: medium
- [R57] Recommended resolution: Product Owner confirms filter carry-over on jump.

## Notes

- [R58] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R59] Mark an item complete only after verifying actual implementation code and behavior.
- [R60] Open Questions (not resolved by source; do not implement as assumptions beyond those recorded above):
  - Which pages carry the breadcrumb picker, beyond Historic EOD Inventory and TCR Usage Health (see ASM-1). Non-blocking if ASM-1 is recorded.
  - Exact API operation, route, and payload for listing regions and branches are not stated in the Golden Repo; mark Validate and add to `ci-service-api.openapi.yaml` before implementing. Blocking for the API item until resolved by the architecture owner.
  - Picker performance target, long-list behavior (scrolling, search), and empty-state copy are not stated in source. Non-blocking; record decisions in `assumptions.md` if implemented.
  - Whether the picker offers a search or filter within large region or branch lists is not stated; do not add it without a decision.
- [R61] Golden Repo files applied: `automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md`, `automation-cash-intelligence/02-requirements/req-tcr-usage-health.md`, `automation-cash-intelligence/01-business-product/personas-and-roles.md`, `cash-intelligence/domain/page-and-widget-catalog.md`, `cash-intelligence/architecture/audit-and-security.md`, `cash-intelligence/architecture/architecture-overview.md`, `cash-intelligence/data/ddl-deviations.md`, `automation-cash-intelligence/05-delivery/code-repo-baseline.md`, `global/03-engineering-architecture/prism-naming-and-casing.md`.