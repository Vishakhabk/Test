# Feature: As a cash operations user, I want Coin Dispensers never listed as separate entries in device inventory so that I only see cash-handling devices as whole units
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash operations users manage cash positions at the level of whole cash-handling units. A Coin Dispenser is physically paired with a Teller Cash Recycler (TCR), so listing it as its own row would split one unit of cash across two entries. This feature guarantees that a Coin Dispenser is never presented as a standalone entry in the Current Device Inventory or in the device inventory. The exclusion applies at every drill level where devices are listed, survives search and filtering, and cannot be turned off by any setting or filter. The expected outcome is that users see only whole cash-handling devices (ATMs and TCRs) in device lists.

This spec covers only the exclusion of standalone Coin Dispenser entries. How a Coin Dispenser's cash is shown against its linked TCR, and the TCR label change, are covered by separate stories.

## Scope

**In scope**
- Excluding Coin Dispenser devices from the list of device entries in the Current Device Inventory.
- Excluding Coin Dispenser devices from the device inventory.
- Applying the exclusion at every drill level where devices are listed.
- Ensuring search and filtering never reintroduce a Coin Dispenser as its own entry.
- Ensuring no user-selectable option (setting, filter, toggle) makes a Coin Dispenser appear as a standalone entry.

**Out of scope**
- How a Coin Dispenser's cash is shown against its linked TCR (separate story).
- The TCR device label change, for example the "(+ coins)" suffix (separate story).
- Exclusion or merging behavior on other pages (Historic EOD Inventory, exports, audit reports, Overstock Analysis). Those pages are governed by their own requirements.
- Product delivery timelines and TDD test artifacts (excluded by generation constraints).

## Application Type & Platform Context

- User-selected architecture style: monolith.
- User-selected application types: not provided in SOURCE CONTEXT. A heuristic hint of "mixed" is present but is non-normative and is not treated as configuration here (see Open Questions).
- The Golden Repo describes Cash Intelligence as a micro-frontend web component served by the api unit of ci-service, with the device inventory exposed through the ci-service API. This is cited as architectural context only.

## Actors and Permissions

| Actor | Relevance to this feature |
|---|---|
| Cash operations user | Primary actor. Views the device inventory and Current Device Inventory and must never see a standalone Coin Dispenser entry. |

Golden Repo role context (`personas-and-roles.md`): Admin and User roles access analytics pages scoped as described there, and Service Provider access is limited to the TCR/TCD pages. The exclusion is stated to apply "in every case", so it is role-independent. Whether the stated actor "cash operations user" maps to one or more of the three defined roles is unresolved in the source (see Open Questions).

## Feature Development Intent

This is feature-development work: build or change device-list behavior so Coin Dispensers are never emitted as standalone entries. The delivered outcome is that every list of devices in the Current Device Inventory and the device inventory excludes Coin Dispensers unconditionally. The exclusion must be enforced by the data/query layer that produces device lists, so that no UI control, search term, filter, or drill level can bypass it.

The Golden Repo code baseline (`code-repo-baseline.md`) indicates that `GET /inventory/summary` (summary cards for the Current Device Inventory) is already built and that the rest of the Current Device Inventory page is not. New work must extend the existing module paths (`services/ci-service/.../inventory/db/`) rather than re-plan built items.

## UI Design & Interaction Contract

Source-supported behavior:
- The Current Device Inventory (route `/inventory` per `page-and-widget-catalog.md`) and the device inventory list only whole cash-handling devices; no row represents a Coin Dispenser.
- The exclusion applies at every drill level where devices are listed. The Golden Repo domain organizes devices as Region → Branch/Site → Device; at each level at which devices are listed, Coin Dispensers are absent.
- Search and filter controls (including any device-type filter) can narrow the list but never add a Coin Dispenser row.
- No control exists that toggles the exclusion off. No setting, filter option, or preference may expose Coin Dispensers as standalone entries.

UI copy and tone: user-facing text, if any is added, follows the Prism casing rule (labels, headings, buttons, messages in sentence case; names in Title Case) per `prism-naming-and-casing.md`. This story introduces no new user-facing strings that are specified by the source.

Not specified by the source: any new screen, empty-state copy, or message about excluded Coin Dispensers (see Open Questions).

## API Contract

The Golden Repo cites `ci-service-api.openapi.yaml` as a reference for this feature, but the provided excerpt is truncated and does not include the inventory endpoint schemas. What is established:
- `GET /inventory/summary` exists and returns Current Device Inventory summary data (devices and current cash in the user's scope, filtered by `locationId` and `deviceType`) per `code-repo-baseline.md`.
- Page queries run through scope views bound to the caller's `user_id`, fail closed (`audit-and-security.md`, `PageScopeTest` per `code-repo-baseline.md`).

Contract requirements derived from the story:
- Any API response that returns a list of device entries for the Current Device Inventory or the device inventory must not contain a Coin Dispenser as its own entry.
- The `deviceType` filter must not accept or interpret a value that yields a standalone Coin Dispenser entry; no parameter may disable the exclusion.

Exact endpoint paths, parameters, and response schemas for the device-list endpoints beyond `/inventory/summary` are not in the provided source and are listed under Open Questions. Coin Dispenser data may still be consumed by the system to be shown against a linked TCR under a separate story; this spec does not restrict that.

## Business Logic & Rules

- **BR-1.** A Coin Dispenser is never listed as a separate entry in the Current Device Inventory.
- **BR-2.** A Coin Dispenser is never listed as a separate entry in the device inventory.
- **BR-3.** The exclusion is unconditional: it applies "in every case" with no setting or filter that turns it off.
- **BR-4.** The exclusion applies at every drill level where devices are listed.
- **BR-5.** Searching or filtering the device list cannot bring back a Coin Dispenser as its own entry.
- **BR-6.** Rationale (non-normative context): Coin Dispensers are physically paired with TCRs, and a standalone row would split one unit of cash across two entries. The Golden Repo domain catalog states Coin Dispensers are rolled into the linked TCR on the inventory page (`page-and-widget-catalog.md`); the display mechanics of that roll-up belong to a separate story.

## Data Model & Validation

Source-supported data facts:
- Devices have a device type; the Golden Repo reference data classifies Coin Dispensers as device type `COIN_DISPENSER`, linked to a parent TCR through `ref_device_link` (child device, with an active link) per `ddl-deviations.md` (D-A10) and `extension-points.md`.
- Current device inventory is held in `cash.device_inventory_current(_line)` and rolled up through `cash.v_device_rollup` (`freshness-options.md`, `ddl-deviations.md` D-B21).

Validation requirements from the story:
- Any device list returned for display contains zero rows whose device type is Coin Dispenser.
- The exclusion must hold regardless of the filter values supplied.

No new fields are introduced by this feature. Coin Dispenser records continue to exist in the data model for the TCR roll-up (separate story); only their appearance as standalone list entries is prohibited.

## Functional Requirements

- [FR1] **FR-1.** The Current Device Inventory shall not list any Coin Dispenser as a separate device entry. (AF-104 AC1)
- [FR2] **FR-2.** The device inventory shall not list any Coin Dispenser as a separate device entry. (AF-104 AC2)
- [FR3] **FR-3.** The exclusion shall apply at every drill level at which devices are listed (including region, branch/site, and device levels where a device list is shown). (AF-104 AC3)
- [FR4] **FR-4.** Applying any search term shall not cause a Coin Dispenser to appear as its own entry. (AF-104 AC4)
- [FR5] **FR-5.** Applying any filter, including the device-type filter, shall not cause a Coin Dispenser to appear as its own entry. (AF-104 AC4)
- [FR6] **FR-6.** The system shall provide no user-selectable setting, filter option, toggle, or preference that causes a Coin Dispenser to appear as a standalone entry. (AF-104 AC5)
- [FR7] **FR-7.** The exclusion shall be enforced in the data/query layer that supplies device lists, so it cannot be bypassed by client-side controls. (Derived from AC3–AC5; enforcement location is a Validate item.)
- [FR8] **FR-8.** Excluding Coin Dispensers from device lists shall not alter the visibility of ATMs and TCRs that the user is otherwise permitted to see within their scope.

## Non-Functional Requirements

- **Security / access scoping:** Device lists remain scoped by the caller's branch/site and device-model scope and fail closed; the exclusion is additive and must not widen scope (`audit-and-security.md`, `PageScopeTest` per `code-repo-baseline.md`).
- **Consistency:** The exclusion behaves identically at every drill level and regardless of role.
- **Testability:** The rule must be verifiable with seeded data containing at least one Coin Dispenser linked to a TCR, using the development harness seed sets (`harness-intent.md`).
- **Performance, accessibility, and reliability targets:** not stated in the source for this feature (see Open Questions).

## Applicable Engineering Guidance

Non-normative engineering guidance, listed for implementers; none of it is promoted to a requirement:
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: extend existing built modules (`GET /inventory/summary`, `inventory/db/`) rather than re-planning them; name the existing module or path in stories.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`: use the `dev/ci.sh` harness, seed sets, and synthetic data only for developer verification.
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: sentence case for user-facing labels and messages; Title Case for names.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: fail-closed scoping and no data outside the user's scope.

## Acceptance Scenarios

**Scenario 1: Current Device Inventory excludes Coin Dispensers (happy path)**
- Given a branch with a TCR and its linked Coin Dispenser
- When a cash operations user opens the Current Device Inventory
- Then the device list shows the TCR and does not show the Coin Dispenser as a separate entry

**Scenario 2: Device inventory excludes Coin Dispensers**
- Given a branch with a TCR and its linked Coin Dispenser
- When the user opens the device inventory
- Then no Coin Dispenser appears as its own entry

**Scenario 3: Exclusion holds at every drill level**
- Given the user drills from region to branch/site to device
- When a device list is displayed at any level
- Then no Coin Dispenser appears as a separate entry at any level

**Scenario 4: Search never returns a Coin Dispenser as its own entry**
- Given a Coin Dispenser exists with an identifiable name or identifier
- When the user searches for that name or identifier
- Then the results contain no Coin Dispenser entry (the linked TCR may still match if it otherwise qualifies)

**Scenario 5: Device-type filter cannot reintroduce Coin Dispensers**
- Given the user applies each available device-type filter value
- When the list refreshes
- Then no Coin Dispenser appears as a separate entry under any filter value

**Scenario 6: No option exposes Coin Dispensers**
- Given the user inspects all settings, filters, and toggles on the inventory pages
- When looking for a way to display Coin Dispensers as standalone entries
- Then no such option exists

**Scenario 7: Failure path, direct request cannot bypass the exclusion**
- Given a client calls the device-list API with arbitrary or unexpected filter and device-type parameter values
- When the response is returned
- Then it contains no standalone Coin Dispenser entry, and unsupported parameter values are rejected or ignored without disabling the exclusion

**Scenario 8: Other devices unaffected**
- Given a user's scope includes ATMs and TCRs
- When the exclusion is in effect
- Then all ATMs and TCRs in scope remain listed

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-104 | FR-1, BR-1 | No Coin Dispenser is shown as a separate entry in the Current Device Inventory | Scenario 1 |
| AF-104 | FR-2, BR-2 | No Coin Dispenser is shown as a separate entry in the device inventory | Scenario 2 |
| AF-104 | FR-3, BR-4 | The exclusion applies at every drill level where devices are listed | Scenario 3 |
| AF-104 | FR-4, FR-5, BR-5 | Searching or filtering never brings a Coin Dispenser back as its own entry | Scenarios 4, 5, 7 |
| AF-104 | FR-6, BR-3 | No user-selectable option makes a Coin Dispenser appear as a standalone entry | Scenarios 6, 7 |
| AF-104 | FR-7 | (Derived) Exclusion enforced in the data/query layer | Scenario 7 |
| AF-104 | FR-8 | (Derived) ATMs and TCRs in scope remain listed | Scenario 8 |

## Open Questions

1. **Application types:** User-selected application types are not provided; only a non-normative "mixed" hint exists. Which application types are targeted?
2. **Actor-to-role mapping:** Does "cash operations user" map to Admin, User, or both? Is the exclusion confirmed identical for Service Provider users on the TCR/TCD pages (they are not stated to see the device inventory)?
3. **"Device inventory" vs "Current Device Inventory":** The story names both. Are they two distinct surfaces (for example, the page and a widget or API list), or the same surface? Which routes and components does each correspond to?
4. **Drill levels:** Which exact views list devices (for example `/inventory` at device level, any region or branch tables that embed device lists)? Are there lists of devices outside these two surfaces (for example selectors or dropdowns) that must also exclude Coin Dispensers?
5. **API contract:** The provided `ci-service-api.openapi.yaml` excerpt is truncated. What are the exact device-list endpoints, query parameters (including the `deviceType` enumeration), and response schemas? Does the `deviceType` enumeration include a Coin Dispenser value, and how should a request for it behave (reject, ignore, return empty)?
6. **Enforcement location:** Should the exclusion be applied in the scope or rollup views, the page query, or the service layer? (Validate against `cash.v_device_rollup` and `inventory/db/` implementation.)
7. **Search behavior:** If a user searches for a Coin Dispenser's name or identifier, should the linked TCR be returned, or should the search return no results? No source guidance.
8. **Empty or edge states:** If a location contains only a Coin Dispenser with no linked TCR, is the Coin Dispenser hidden entirely? How are unlinked Coin Dispensers (no active `ref_device_link`) handled?
9. **User messaging:** Should any message or hint tell users that Coin Dispensers are included in a linked TCR's totals? The source places that behavior in a separate story.
10. **Summary counts:** Do device counts on summary cards (`GET /inventory/summary`) also exclude Coin Dispensers? The story addresses list entries only.
11. **Non-functional targets:** No performance, accessibility, or reliability targets are stated for this feature.
12. **Related-story coordination:** Confirm sequencing and ownership boundaries with the separate stories covering the Coin Dispenser's cash against its linked TCR and the TCR label change.

## Source References

- Feature ID 10717 (Feature Reference 10717): "As a cash operations user, I want Coin Dispensers never listed as separate entries in device inventory so that I only see cash-handling devices as whole units"
- User Story AF-104 and its five acceptance criteria
- Golden Repo files used:
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (cited by the story; excerpt truncated)
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (Current device inventory route `/inventory`; Coin Dispensers rolled into linked TCR)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (roles and scoping)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (existing `/inventory/summary` and inventory modules)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md` (developer harness and synthetic seed data)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (fail-closed scoping)
  - `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md` (`ref_device_link`, `cash.v_device_rollup`)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/extension-points.md` (device types and Coin Dispenser handling)
  - `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` (current inventory tables)
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (casing for UI text)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (architecture baseline)