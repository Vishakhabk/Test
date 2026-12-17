# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a cash operations user, I want to search by name at the current level so that I can quickly find a region, branch or device (Feature 10707, User Story AF-94)

## Functional Acceptance Criteria

- [ ] [R1] The Current Device Inventory page shows a search box (AF-94 AC 1)
- [ ] [R2] Typing text filters the items at the current level (regions, branches or devices) to those whose name contains the typed text
- [ ] [R3] Matching ignores letter case, so `north` and `NORTH` return the same items
- [ ] [R4] Items whose names do not match the typed text are not shown
- [ ] [R5] Drilling to a different level clears the search box and shows all items of the new level
- [ ] [R6] Clearing the typed text restores the full list of items at the current level
- [ ] [R7] The filter applies only to items at the current level and is re-evaluated against the new level's items after a drill
- [ ] [R8] Search matching is verified for the primary path (match), alternate path (case-different match, partial name match) and failure path (no item matches)

## UI Acceptance Criteria

- [ ] [R9] The search box is placed on the Current Device Inventory page and is visible at every drill level (region, branch, device) (REQ-CI-CDI scope in `page-and-widget-catalog.md`)
- [ ] [R10] The search box label, placeholder and any empty-result message use sentence case, with no trailing colon and no terminal period on single-phrase labels (`prism-naming-and-casing.md`)
- [ ] [R11] The search box is built from the existing Prism design-system components and tokens; no new component or token is introduced (`prism-naming-and-casing.md`)
- [ ] [R12] The search box is keyboard accessible and has an accessible name (accessibility expectation; detail not stated in source, see Open Questions)
- [ ] [R13] The empty-result state shown when no item matches is implemented, with exact wording and presentation not invented (see Open Questions OQ-AF94-2)

## API and Integration Acceptance Criteria

- [ ] [R14] The search is applied over the items already available to the page for the current level; no new endpoint is introduced unless the existing `GET /inventory/summary` or its successor contract requires it (endpoint shape not stated for search; see Open Questions OQ-AF94-1)
- [ ] [R15] Any data the search reads remains limited to the signed-in user's scope, using the scope views bound to the caller's `user_id` and failing closed (`identity-and-access.md` P9; `audit-and-security.md`)
- [ ] [R16] The search does not widen visibility: items outside the user's assigned branches/sites, or devices outside a Service Provider's serviced models, never appear as search results (`personas-and-roles.md`)
- [ ] [R17] Existing API contracts and response shapes remain backward-compatible
- [ ] [R18] If filtering is implemented server-side, the search text is passed as a bound parameter and no query is built by string concatenation (SQL injection guard; implementation location not stated in source, see Open Questions OQ-AF94-1)

## Business Logic and Data Acceptance Criteria

- [ ] [R19] The search matches on the item's name only (region name, branch/site name, or device name as displayed at the current level)
- [ ] [R20] Matching is a contains match, not a prefix or exact match
- [ ] [R21] Case-insensitive matching is applied consistently regardless of locale-specific input
- [ ] [R22] Search state is held per page view and is reset on level change; it is not persisted across sessions or stored server-side
- [ ] [R23] The search does not change aggregate summary figures (device count and current cash totals) unless the source states otherwise; see Open Questions OQ-AF94-3
- [ ] [R24] Coin Dispensers remain rolled into their linked TCR when listing devices; a coin dispenser is not surfaced as a separate searchable item (`page-and-widget-catalog.md`, REQ-CI-HEOD coin-dispenser merge pattern)
- [ ] [R25] Handling of leading/trailing whitespace and empty search text is defined without inventing behavior; where the source is silent it is recorded in Assumptions

## Non-Functional Acceptance Criteria

- [ ] [R26] Search input handling is safe: no secrets, no end-customer personal data and no staff personal data are logged or sent anywhere as a result of searching (`audit-and-security.md`, P10)
- [ ] [R27] Application logs record no search text containing personal data; logs carry only the KBOP user id and correlation id (`audit-and-security.md`)
- [ ] [R28] The search responds quickly enough for interactive use over the largest expected level listing; no numeric performance target is stated in the source (see Open Questions OQ-AF94-4)
- [ ] [R29] Golden Repo terminology is used consistently: Region → Branch/Site → Device, "Current Device Inventory" (`page-and-widget-catalog.md`, `glossary.md`)
- [ ] [R30] The implementation extends the existing frontend skeleton and the Current Device Inventory inventory-summary work and does not re-plan items marked Built in `code-repo-baseline.md`
- [ ] [R31] The implementation does not introduce an unrelated domain or unrelated page behavior
- [ ] [R32] Verification covers the highest-risk behavior: case-insensitive matching, non-matching items hidden, search cleared on level change, and scope not widened by search
- [ ] [R33] The developer harness (`dev/ci.sh`, seed sets, mock issuer, dev sign-in) is used for developer verification; no production, bank or personal data appears in fixtures (`harness-intent.md`)

## Traceability

- [ ] [R34] Every implemented change maps back to AF-94 acceptance criteria or the CDI requirements in the Golden Repo (`page-and-widget-catalog.md`: Current device inventory, route `/inventory`)
- [ ] [R35] Each AF-94 acceptance criterion has at least one verifying test or recorded verification step
- [ ] [R36] Every non-blocking Open Question that was implemented has a recorded decision plus a one-line rationale in `specs/<slug>/assumptions.md` (no Open Question is silently assumed)
- [ ] [R37] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R38] Source References cite the Golden Repo files actually used: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`, `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`, `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`

## Open Questions (not to be implemented as assumptions)

- [R39] OQ-AF94-1: Whether filtering is performed client-side over the loaded level listing or server-side through an API parameter is not stated in AF-94 or the Golden Repo. The mechanism must not be assumed; see Assumptions if a non-blocking choice is recorded.
- [R40] OQ-AF94-2: Exact empty-result wording and presentation when no item matches is not stated.
- [R41] OQ-AF94-3: Whether summary cards (devices, current cash) reflect the filtered set or the full level is not stated; they must not be changed to follow the filter unless confirmed.
- [R42] OQ-AF94-4: No performance or maximum item-count target is stated for search responsiveness.
- [R43] OQ-AF94-5: Whether the same search applies to other pages listing regions, branches or devices (for example Historic EOD Inventory) is not stated; AF-94 scopes it to the Current Device Inventory page only.

## Assumptions

- [R44] (none)

## Notes

- [R45] Never resolve an Open Question silently. In an unattended run, record the chosen assumption plus rationale in `specs/<slug>/assumptions.md`; blocking questions must instead hold the feature at needs-clarification.
- [R46] Mark an item complete only after verifying actual implementation code and behavior.
- [R47] The Golden Repo's `code-repo-baseline.md` records only the inventory summary cards (`GET /inventory/summary`) as built for this page; the level listing and any drill behavior are outside what that baseline lists as built, so confirm the current state of the codebase before extending it.