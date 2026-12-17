# Feature: As a cash operations user, I want to search by name at the current level so that I can quickly find a region, branch or device
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash operations users working on the Current Device Inventory page need to find a specific region, branch or device quickly. The page lists regions, branches or devices depending on the drill level the user is viewing. This feature adds a search box that filters the items shown at the **current level** by name, case-insensitively, and resets automatically when the user drills to a different level.

Expected outcome: a user can type part of a name (for example "north") and immediately see only matching items at the current level, without leaving the page or losing their drill position. Moving to a different level (region → branch → device, or back) clears the search so the new level starts with its full list.

## Scope

**In scope**
- A search box on the Current Device Inventory page (US AF-94).
- Filtering of the items listed at the current drill level (regions, branches or devices) by name, using a "name contains the typed text" match.
- Case-insensitive matching ("north" and "NORTH" return the same items).
- Hiding items whose names do not match.
- Automatically clearing the search box and restoring the full list when the user drills to a different level.

**Out of scope** (not stated in the source; see Open Questions where relevant)
- Searching across levels (for example finding a device from the region level).
- Searching by attributes other than name (device ID, type, model, address, etc.).
- Search on pages other than Current Device Inventory.
- Saved searches, search history or typeahead suggestions.
- Changes to drill-down navigation, the breadcrumb, summary cards or exports.
- TDD test artifacts and delivery timelines (generation constraints).

## Application Type & Platform Context

- Application types, architecture style and delivery order are configuration only. User-selected architecture style: **monolith**.
- User-selected application types and admitted job-settings classification were not provided in SOURCE CONTEXT; the only platform signal is a non-normative heuristic hint ("web"), which is not used here as evidence. Whether the feature is web-only is recorded under Open Questions.
- For existing-code context, the code repository baseline lists the micro-frontend (`frontend/`, React web component served by the api unit) and the `GET /inventory/summary` endpoint as built for the summary cards only; the rest of the Current Device Inventory page is not built (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`). This spec extends that baseline rather than re-planning built items.

## Actors and Permissions

| Actor | Source | Access relevant to this feature |
|---|---|---|
| Cash operations user | US AF-94 | Uses the search box on the Current Device Inventory page |
| Admin | personas-and-roles.md | Can access all analytics pages, including Current Device Inventory |
| User | personas-and-roles.md | Can access all analytics pages; analytics are scoped to assigned branches/sites |
| Service Provider | personas-and-roles.md | Sees only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; other routes redirect, so they do not reach this feature |

Constraints:
- The search operates only on items already visible to the user under their existing scope (branch/site assignment). Search must not reveal items outside the user's scope (see `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` and personas-and-roles.md).
- The mapping of the story actor "cash operations user" to the Admin/User roles is not stated in the source (OQ-012 in personas-and-roles.md); see Open Questions.

## Feature Development Intent

This is feature-development work: build search-by-name filtering into the Current Device Inventory page. Behaviour to be built:
1. Add a search box to the page.
2. Filter the listed items at the current drill level by name as the user types.
3. Ignore letter case when matching.
4. Clear the search box and show all items of the new level when the user drills to a different level.

Delivered outcome: users locate a named region, branch or device quickly, and the search state never carries over between levels.

## UI Design & Interaction Contract

**Screen:** Current Device Inventory page (route `/inventory` per `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`).

**Search box**
- The page shows a search box (US AF-94, AC 1).
- Typing text filters the items at the current level to those whose name contains the text (AC 2).
- Matching is case-insensitive (AC 3).
- Non-matching items are not shown (AC 4).
- Drilling to a different level clears the search box and shows all items of the new level (AC 5).

**Interaction states** (derived directly from the acceptance criteria; any further states are Open Questions)

| State | Behaviour |
|---|---|
| Empty search box | All items at the current level are shown |
| Text entered, matches exist | Only matching items shown |
| Text entered, no matches | No items shown (empty-result presentation not specified; see Open Questions) |
| User drills to another level | Search box cleared; all items of the new level shown |

**Naming and copy conventions** (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`)
- Labels, placeholders, helper text and messages are sentence case; no trailing colons on labels; no terminal period on labels or single-phrase helper text.
- Any user-visible text for this feature (placeholder, empty-result message) follows these rules. The exact wording is not given in the source and is an Open Question.
- Use Prism 2.0 components for the search input (see Applicable Engineering Guidance); the specific component is not stated and is an Open Question.

## API Contract

The source states no API behaviour for search. The Golden Repo records only that `GET /inventory/summary` exists for the Current Device Inventory summary cards (devices and current cash in the user's scope, filtered by `locationId` and `deviceType`), and that the remainder of the page is not built (`code-repo-baseline.md`).

- No endpoint, parameter, response schema or error contract for name search is specified. Whether filtering is performed client-side on the already-loaded level list or server-side through a new or extended endpoint is **not decided** (see Open Questions).
- If server-side filtering is chosen, scope enforcement must continue to apply: every page query joins the caller's `user_id` to the scope views, and no scope rows means no data (fail-closed) (`audit-and-security.md`, and the scope-view rule referenced in `code-repo-baseline.md`).
- No idempotency, permission or error behaviour beyond existing session and scope rules is specified.

## Business Logic & Rules

1. **Match rule:** an item matches when its name contains the typed text (substring match) (AC 2).
2. **Case rule:** comparison ignores letter case (AC 3).
3. **Visibility rule:** items whose names do not match are not shown (AC 4).
4. **Level-scoped rule:** filtering applies only to items at the current level (regions, branches or devices, depending on level) (story Context & Background; Key Functionality).
5. **Reset rule:** a change of drill level clears the search text and shows all items of the new level (AC 5).
6. **Scope rule:** search results are a subset of what the user's existing branch/site scope already permits; search never widens access (personas-and-roles.md; `audit-and-security.md`).
7. **Coin dispensers:** the Golden Repo states that coin dispensers roll into their linked TCR on the Current Device Inventory page (`page-and-widget-catalog.md`). How device names, including the "(+ coins)" label convention used elsewhere (`req-historic-eod-inventory.md`), participate in search is not stated; see Open Questions.

## Data Model & Validation

- **Searched field:** the display name of the item at the current level (region name, branch name or device name). The source defines no further fields.
- **Input validation:** the source specifies none (maximum length, trimming, special characters, minimum characters before filtering). These are Open Questions; no values are invented here.
- **No new persisted data** is specified: no stored searches, history or preferences.
- No new tables or columns are specified; if server-side search is chosen, any data-model change is a change to the approved architecture first (`code-repo-baseline.md` and the architecture overview governance rule).

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | The Current Device Inventory page shall display a search box. | US AF-94 AC 1 |
| FR-2 | When the user types text, the page shall show only the items at the current level whose name contains the text. | AC 2 |
| FR-3 | Name matching shall be case-insensitive, so "north" and "NORTH" return the same items. | AC 3 |
| FR-4 | Items whose names do not match the typed text shall not be shown. | AC 4 |
| FR-5 | When the user drills to a different level, the search box shall be cleared and all items of the new level shall be shown. | AC 5 |
| FR-6 | Search shall apply only to the items at the level currently displayed (region, branch or device). | Story description |
| FR-7 | Search results shall never include items outside the user's existing scope. | personas-and-roles.md; audit-and-security.md |
| FR-8 | Any user-visible text added for this feature shall follow Prism sentence-case conventions. | prism-naming-and-casing.md |

## Non-Functional Requirements

The source states no performance, accessibility, reliability or observability targets for this feature. Only the following Golden Repo constraints apply:

- **Security / tenancy:** scope enforcement is fail-closed and applied by the service on the caller's `user_id`; nothing depends on client-side hiding alone (`audit-and-security.md`).
- **Privacy:** no end-customer personal data is involved or stored by this feature; search input must not be written to logs with identifiers other than the KBOP user ID and correlation ID (application logs "carry the KBOP user id and correlation id, never email or tokens", `audit-and-security.md`).
- **Naming/copy:** Prism sentence-case conventions (see UI section).

Response-time targets, debounce behaviour, accessibility criteria and keyboard behaviour are not given; see Open Questions. The Golden Repo notes that NFR targets are still absent for the product (`docs/draft-status-and-gaps.md`).

## Applicable Engineering Guidance

Non-normative engineering guidance only; none of this is promoted to a requirement.

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (non-normative): Prism 2.0 naming and sentence-case rules for labels, placeholders, empty states and messages; numerals for countable items.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (non-normative): scope and fail-closed access behaviour; log content restrictions.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (non-normative): the micro-frontend skeleton and `GET /inventory/summary` are built; the rest of the Current Device Inventory page is not; extend existing modules rather than planning them again.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md` (non-normative): developer harness (`dev/ci.sh`, seed sets, dev sign-in) is available for developer verification; QA verification happens on the deployed product, not on the harness.
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (non-normative): Current Device Inventory route `/inventory` and device-scope notes (coin dispensers rolled into linked TCR).

## Acceptance Scenarios

**Scenario 1: Search box is present**
- Given a signed-in user with access to analytics pages
- When the user opens the Current Device Inventory page
- Then a search box is displayed.

**Scenario 2: Filter by name substring**
- Given the page is showing a level containing items named "North Region", "South Region" and "Northgate Branch"-style names
- When the user types "north"
- Then only items at the current level whose name contains "north" are shown.

**Scenario 3: Case-insensitive match**
- Given the page is showing a level that contains an item named "North Region"
- When the user types "north" and then replaces it with "NORTH"
- Then both entries return the same set of items.

**Scenario 4: Non-matching items hidden**
- Given a level contains items A (matching) and B (not matching)
- When the user types text that matches only A
- Then A is shown and B is not shown.

**Scenario 5: Drill clears the search**
- Given the user has typed "north" at the region level and items are filtered
- When the user drills into a region to the branch level
- Then the search box is cleared and all branches of the new level are shown.

**Scenario 6: Drill back clears the search**
- Given the user has typed text at the branch level
- When the user navigates back to the region level
- Then the search box is cleared and all regions are shown.

**Scenario 7: No matches (failure/alternate path)**
- Given a level is displayed
- When the user types text that matches no item name at that level
- Then no items are shown. (The empty-result message wording is an Open Question.)

**Scenario 8: Scope is respected**
- Given a user whose scope contains only some branches
- When the user searches for a name belonging to a branch outside their scope
- Then that branch is not shown.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| US AF-94 | FR-1 Search box displayed | AC 1: page shows a search box | Scenario 1 |
| US AF-94 | FR-2 Filter by name contains | AC 2: typing filters items at the current level to names containing the text | Scenarios 2, 4 |
| US AF-94 | FR-3 Case-insensitive | AC 3: "north" and "NORTH" return the same items | Scenario 3 |
| US AF-94 | FR-4 Hide non-matching | AC 4: non-matching items not shown | Scenarios 4, 7 |
| US AF-94 | FR-5 Reset on level change | AC 5: drilling clears search and shows all items of new level | Scenarios 5, 6 |
| US AF-94 | FR-6 Level-scoped | Story description (current level only) | Scenarios 2, 5 |
| personas-and-roles.md; audit-and-security.md | FR-7 Scope respected | Fail-closed scoping | Scenario 8 |
| prism-naming-and-casing.md | FR-8 Sentence-case copy | Prism casing rules | Review of user-visible text |

## Open Questions

1. **Platform:** which application types apply (web only, or also mobile)? Only a non-normative heuristic hint ("web") exists in SOURCE CONTEXT.
2. **Filtering location:** is filtering done client-side on the already-loaded level list, or server-side via a new or extended endpoint? No endpoint, parameter or schema for name search is stated.
3. **Input rules:** minimum characters before filtering, debounce or submit behaviour, maximum length, trimming of leading/trailing whitespace, and handling of special characters or wildcard characters are not specified.
4. **Empty-result presentation:** the wording and layout of the "no matches" state are not specified.
5. **Search box copy:** the placeholder text, label and any clear ("x") control are not specified.
6. **Coin dispensers:** because coin dispensers are rolled into their linked TCR on this page, does searching by a TCR name include its linked coin dispenser, and do labels such as "(+ coins)" take part in the match?
7. **Persistence within a level:** should the search text persist when the user changes other controls on the page (for example device type filter) at the same level? The source only states reset on level change.
8. **Interaction with other filters:** how does name search combine with the existing `locationId` and `deviceType` filtering and the summary cards? Do the summary cards change when the list is filtered?
9. **Accessibility and keyboard behaviour:** requirements for labelling, focus handling and screen-reader announcement of result counts are not given.
10. **Performance expectations:** no latency or maximum list size is stated; none have been assumed.
11. **Role mapping:** the story actor "cash operations user" is not mapped to Admin/User roles in the source (OQ-012).
12. **Device name definition:** which attribute constitutes a device's "name" (display label, device ID, or both) is not stated.

## Source References

- Feature ID 10707 — "As a cash operations user, I want to search by name at the current level so that I can quickly find a region, branch or device"
- User story US AF-94 (acceptance criteria 1–5, context and key functionality as given)
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (coin dispenser labelling convention, referenced for an Open Question only)
- `cash-intelligence-golden-repo/docs/draft-status-and-gaps.md` (absence of NFR targets)