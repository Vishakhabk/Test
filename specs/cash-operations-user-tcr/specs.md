# Feature: As a cash operations user, I want a TCR with a linked Coin Dispenser labelled '(+ coins)' so that I can tell its figures include coin cash
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash operations users reviewing the cash inventory need to know when a TCR's figures include the cash held in a linked Coin Dispenser. Because Coin Dispenser cash is rolled into the linked TCR and the dispenser is not listed as its own entry, a user reading a TCR's figures has no way to tell that coin cash is included.

This feature appends the suffix `(+ coins)` to the device label of every TCR that has a linked Coin Dispenser, wherever that TCR's device label is displayed in the inventory. A TCR without a linked Coin Dispenser keeps its existing label unchanged. The suffix is added to the existing device label and never replaces it.

Expected outcome: a user can distinguish, from the label alone, TCRs whose figures include coin cash from TCRs whose figures do not.

## Scope

**In scope**
- Appending the suffix `(+ coins)` to the device label of every TCR that has a linked Coin Dispenser.
- Leaving the device label of a TCR without a linked Coin Dispenser unchanged.
- Applying the suffix wherever the TCR's device label is displayed in the inventory.

**Out of scope** (per the user story)
- The inventory rollup itself, i.e. the merging of Coin Dispenser cash into the linked TCR.
- The exclusion of standalone Coin Dispenser entries from the inventory.
- How kiosk recyclers are labelled or excluded on pages. This is an open Product decision and is not decided by this story.
- Other pages outside the inventory. Where other pages (for example the Historic EOD Inventory) also require the suffix, that is governed by their own requirements; see Open Questions.

## Application Type & Platform Context

- User-selected architecture style: monolith.
- Application types and delivery order: not stated by user-selected job settings for this feature. A heuristic hint of `api-service` is present in the source context but is non-normative and is not treated as source-backed. The Golden Repo describes an API unit plus a React micro-frontend (`kbop-cash-intelligence`) served by that API unit; whether this feature is delivered in the API response, the frontend, or both is recorded as an Open Question.

## Actors and Permissions

| Actor | Source support | Notes |
|---|---|---|
| Cash operations user | User story AF-106 | Sees the labelled TCR in the inventory |

- The Golden Repo defines three roles (Admin, User, Service Provider) in `personas-and-roles.md`. It states that the user-story actor "cash operations user" is not mapped to those roles (OQ-012 in that file). Role-specific visibility of this label is therefore not specified; see Open Questions.
- The label does not change what any role is permitted to see; no permission change is specified by the source.

## Feature Development Intent

This is feature-development work: new display behaviour must be built so that the label of a TCR with a linked Coin Dispenser carries the suffix `(+ coins)`. The delivered outcome is that every inventory display of such a TCR's device label ends with `(+ coins)`, while TCRs without a linked Coin Dispenser are displayed exactly as before.

The feature relies on the existing linkage between a Coin Dispenser and its TCR (the `ref_device_link` relationship, with one active child per link, per `ddl-deviations.md` D-A10) and on the existing rollup that merges coin cash into the linked TCR (out of scope here).

## UI Design & Interaction Contract

- **Label format.** The displayed device label of a TCR with a linked Coin Dispenser is `<existing device label> (+ coins)`. The suffix is added to the existing label and does not replace it.
- **Label for a TCR without a linked Coin Dispenser.** Displayed exactly as the existing device label, with no suffix.
- **Where the suffix appears.** Wherever the TCR's device label is displayed in the inventory.
- **Casing and punctuation.** The suffix is the literal text `(+ coins)`: lowercase `coins`, a plus sign, and parentheses, preceded by a single space separating it from the existing label. The Golden Repo naming and casing guidance (`prism-naming-and-casing.md`) states that labels and other text people read as ordinary language use sentence case and avoid unnecessary capitalisation. The lowercase `coins` is consistent with that guidance.
- **No new screens, controls, navigation or states** are specified by the source. No new validation messages, empty states or accessibility behaviours are specified beyond the label itself.
- The source does not specify a tooltip or explanatory text for the suffix; none is to be invented (see Open Questions).

## API Contract

The source does not state any endpoint, schema or field for this feature. The Golden Repo's API contract file (`ci-service-api.openapi.yaml`) and the code baseline (`code-repo-baseline.md`) show that the api unit currently exposes `/session`, `/session/tenants` and `/inventory/summary`, and that most other inventory endpoints are not yet built.

Consequently:
- No new endpoint, method, request parameter or response field is specified by this feature.
- Whether the suffix is produced by the API (as part of a device label field) or by the frontend when rendering is **not decided by the source** and is recorded as an Open Question.
- Error, idempotency and permission behaviour for this feature are not separately specified; any API that returns a TCR device label must continue to follow existing contract and scope rules (users see only devices in their scope, fail-closed, per `identity-and-access` rules referenced in `architecture-overview.md` P9).

## Business Logic & Rules

1. **BR-1 (suffix condition).** A TCR whose device is linked to a Coin Dispenser is labelled with the suffix `(+ coins)`.
2. **BR-2 (no suffix otherwise).** A TCR with no linked Coin Dispenser has no `(+ coins)` suffix.
3. **BR-3 (append, not replace).** The suffix is appended to the existing device label; the existing label text is preserved unchanged.
4. **BR-4 (coverage).** The suffix is applied wherever the TCR's device label is displayed in the inventory.
5. **BR-5 (link determination).** Whether a TCR "has a linked Coin Dispenser" is determined from the existing device link relationship (a Coin Dispenser is a child device linked to a TCR). The rule that a Coin Dispenser's cash is rolled into its linked TCR is established elsewhere (`REQ-CI-HEOD`, `page-and-widget-catalog.md`, `ddl-deviations.md` D-B21) and is not changed by this feature.
6. **BR-6 (kiosk recyclers).** How kiosk recyclers are labelled or excluded is an open Product decision; this feature makes no rule for them.

Link-effectiveness semantics (for example, which link is considered active when links change over time) are not specified for labelling by this story; see Open Questions.

## Data Model & Validation

- No new entities or fields are specified by the source.
- The feature reads existing data: the device, its device type (TCR, Coin Dispenser), its existing device label, and the Coin Dispenser-to-TCR link.
- Validation expectations:
  - The suffix string is exactly `(+ coins)`.
  - A device label never carries the suffix more than once.
  - The suffix is never added to a device that is not a TCR, nor to a TCR without a linked Coin Dispenser.
- Persistence of the suffix (for example, storing it in the device label versus computing it for display) is not specified; see Open Questions.

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | The device label of a TCR that has a linked Coin Dispenser shall end with the suffix `(+ coins)`. |
| FR-2 | The device label of a TCR that has no linked Coin Dispenser shall not carry the `(+ coins)` suffix. |
| FR-3 | The suffix shall be added to the existing device label and shall not replace any part of it. |
| FR-4 | The suffix shall appear wherever the TCR's device label is displayed in the inventory. |
| FR-5 | The suffix shall be applied at most once to any displayed device label. |
| FR-6 | Standalone Coin Dispenser entries and the inventory rollup behaviour are not altered by this feature. |

## Non-Functional Requirements

- **Consistency.** The suffix text and format are identical in every place the label is shown within the inventory (FR-4).
- **Tenant and scope rules.** Device visibility remains subject to the existing scope and access rules (fail-closed branch and device-model scoping, per `architecture-overview.md` P9). This feature must not widen what a user can see.
- **Naming and casing.** Label text follows the sentence-case guidance in `prism-naming-and-casing.md`. The literal suffix `(+ coins)` is specified by the source.
- **Data handling.** No staff or end-customer personal data is introduced by this feature; device labels are device metadata (consistent with `audit-and-security.md`, which governs personal data handling).
- No performance, reliability, or accessibility targets for this feature are stated in the source; none are invented. See Open Questions regarding accessible naming of the suffix.

## Applicable Engineering Guidance

The following Golden Repo guidance applies to this feature. It is non-normative engineering guidance and does not create requirements.

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — non-normative: labels and other ordinary-language text use sentence case; only names (components, pages, defined terms) are Title Case. Relevant to the casing of the suffix text.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` — non-normative: documents the design principles for scoped, fail-closed access (P9), and the device rollup in which Coin Dispensers are rolled into the linked TCR.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` — non-normative: states what is already built (the api unit exposes `/inventory/summary`; the remaining inventory page and endpoints are not yet built), so work extends existing code rather than re-planning it.

## Acceptance Scenarios

**Scenario 1 — TCR with a linked Coin Dispenser is suffixed (happy path)**
- Given a TCR with the device label "TCR-0042" that has a linked Coin Dispenser
- When the TCR's device label is displayed in the inventory
- Then the label is displayed as "TCR-0042 (+ coins)"

**Scenario 2 — TCR without a linked Coin Dispenser is unchanged**
- Given a TCR with the device label "TCR-0107" that has no linked Coin Dispenser
- When the TCR's device label is displayed in the inventory
- Then the label is displayed as "TCR-0107" with no `(+ coins)` suffix

**Scenario 3 — Suffix is appended, not substituted**
- Given a TCR with a linked Coin Dispenser and the existing device label "Main Branch Lobby TCR"
- When its device label is displayed
- Then the displayed label begins with "Main Branch Lobby TCR" and ends with "(+ coins)"

**Scenario 4 — Suffix appears everywhere the label is shown in the inventory**
- Given a TCR with a linked Coin Dispenser
- When the TCR's device label is displayed in any part of the inventory
- Then the label displayed in every such place ends with "(+ coins)"

**Scenario 5 — Suffix is not duplicated**
- Given a TCR with a linked Coin Dispenser whose label is rendered in more than one nested component or view
- When the label is displayed
- Then the suffix `(+ coins)` appears exactly once at the end of the label

**Scenario 6 — Link removed (alternate path)**
- Given a TCR whose linked Coin Dispenser link is no longer active
- When the TCR's device label is displayed after the link has ended
- Then the label is displayed without the `(+ coins)` suffix (subject to the link-effectiveness question under Open Questions)

**Scenario 7 — Standalone Coin Dispenser not affected (failure/negative path)**
- Given a Coin Dispenser device
- When the inventory is displayed
- Then no `(+ coins)` label is shown for a Coin Dispenser, and no standalone Coin Dispenser entry is introduced by this feature

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-106 | FR-1: TCR with linked Coin Dispenser ends with `(+ coins)` | "The device label of a TCR with a linked Coin Dispenser ends with '(+ coins)'." | Scenarios 1, 3, 4 |
| AF-106 | FR-2: TCR without linked Coin Dispenser has no suffix | "The device label of a TCR without a linked Coin Dispenser has no '(+ coins)' suffix." | Scenarios 2, 6 |
| AF-106 | FR-3: Suffix appended, not replacing | "The suffix is added to the existing device label and does not replace it." | Scenarios 1, 3 |
| AF-106 | FR-4: Suffix wherever the label appears in inventory | "The suffix appears wherever the TCR's device label is displayed in the inventory." | Scenarios 4, 5 |
| AF-106 | FR-5: Suffix applied at most once | Derived from the suffix and display criteria above (no duplication) | Scenario 5 |
| AF-106 | FR-6: Rollup and standalone-entry exclusion unchanged (out of scope) | User story "OUT OF SCOPE: the inventory rollup itself and the exclusion of standalone Coin Dispenser entries" | Scenario 7 |
| REQ-CI-HEOD (related) | Historic EOD Inventory requires TCR labels suffixed with `(+ coins)` | "TCR device labels are suffixed with '(+ coins)'." | Consistency reference only; see Open Questions |

## Open Questions

1. **Surfaces covered by "the inventory".** The story says the suffix appears wherever the TCR's device label is displayed in the inventory. Does "the inventory" mean only the Current Device Inventory page (`/inventory`), or also the Historic EOD Inventory (`REQ-CI-HEOD`, which already requires "(+ coins)" on TCR labels in the chart, denomination table, CSV export and audit report) and other pages that show device labels (for example Cash Order Management, Overstock Analysis, widgets)? Exports and the printable audit report are not addressed by this story.
2. **Delivery layer.** Is the suffix produced by the API (as part of a device label field in an inventory response) or by the frontend when rendering? No endpoint or field is specified, and most inventory endpoints are not yet built (`code-repo-baseline.md`).
3. **Stored versus computed.** Is the suffix computed at display time from the Coin Dispenser link, or persisted in a stored label? The source does not say; the existing label must remain unchanged either way.
4. **Link effectiveness over time.** Which Coin Dispenser link determines the suffix when links change over time (current open link versus the link effective on a historical business date)? Relevant where historical inventory views show TCR labels.
5. **Kiosk recyclers.** How kiosk recyclers are labelled or excluded is an open Product decision explicitly not decided by this story.
6. **Role-specific behaviour.** Does the suffix appear identically for all roles (Admin, User, Service Provider), including pages that Service Providers can access? The mapping of "cash operations user" to roles is itself undefined (OQ-012 in `personas-and-roles.md`).
7. **Explanatory affordance.** Is a tooltip or legend explaining "(+ coins)" required for users unfamiliar with the suffix? The source requires only the suffix.
8. **Accessibility.** Should assistive technology read the suffix as "plus coins" or announce additional context? No accessibility expectation is stated.
9. **Localisation.** Is `(+ coins)` a fixed literal in all locales, or subject to translation? Not stated.
10. **Test data.** Which seeded TCR devices with and without linked Coin Dispensers should be used as the verification fixtures (see seed sets under `dev/seed/sets.json` in the code repository)? The source does not name them.

## Source References

- Feature 10719: "As a cash operations user, I want a TCR with a linked Coin Dispenser labelled '(+ coins)' so that I can tell its figures include coin cash".
- User story AF-106 (description, key functionality, technical considerations, out of scope, and the four acceptance criteria).
- Golden Repo files used:
  - `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (related requirement that TCR device labels carry the `(+ coins)` suffix for Historic EOD Inventory)
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (Coin Dispensers rolled into the linked TCR on the inventory pages)
  - `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md` (device link keying and the coin roll-up views, D-A10 and D-B21)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (scoped fail-closed access, device fleet and rollup context)
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (sentence-case guidance for ordinary-language labels)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (what is already built for inventory)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (roles and the undefined mapping of "cash operations user")
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (personal-data handling; no personal data introduced by this feature)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (API contract reviewed; no endpoint or field is specified by this feature)