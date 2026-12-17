# Feature: As a signed-in user, I want my Branches/Sites field to show my access scope as chips so that I know which branches or sites I can see
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Signed-in users have either **enterprise access** or **branch-level access**, and every branch belongs to a region. The **Branches/Sites** field on the Profile page must show that access scope as read-only chips so a user can see which branches or sites their analytics are scoped to.

- Enterprise access: exactly one chip, labelled "All branches / sites", and no individual branch chips.
- Branch-level access: one chip per assigned branch, each displaying the branch's region, and no "All branches / sites" chip.

Expected outcome: a user opens Profile and immediately understands the breadth of their data scope.

## Scope

**In scope**
- Rendering the Branches/Sites field on the Profile page as read-only chips.
- Selecting the chip set from the user's access type (enterprise vs. branch-level).
- Displaying each assigned branch's region on its chip.

**Out of scope**
- Assigning, editing, or revoking a user's branches, regions, or enterprise access (chips are read-only).
- Defining "enterprise access" (see Open Questions; the source states it is not defined, OQ-007).
- Other Profile fields (email, name, avatar initials, phone, role) beyond the Branches/Sites field.
- Applying scope to analytics pages. This feature only displays the user's scope; it does not change how scope is enforced.
- Any other Cash Intelligence work-item groups (widgets, thresholds, archiving, alerts, etc.), which are covered by their own specs.

## Application Type & Platform Context

- User-selected architecture style: **monolith**. No application types or delivery order were provided in job settings.
- A heuristic hint suggests a web UI (the Profile page); this is non-normative and is not treated as a requirement. Whether other platforms (e.g., mobile) are in scope is raised as an Open Question.
- Golden Repo context (non-normative for this section): the Cash Intelligence frontend is a React web component (`kbop-cash-intelligence`) served by the api unit, built on Prism (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`). Users are signed in via KBOP-issued tokens and a server-side session (§11, same file). The code baseline notes a Home view exists; no Profile page is built yet.

## Actors and Permissions

| Actor | Access | Relevance to this feature |
|---|---|---|
| Signed-in user (Admin, User, or Service Provider role) | Can view their own Profile | Sees their own Branches/Sites chips |
| User with enterprise access | Branches/Sites field is "All branches / sites" | Sees one "All branches / sites" chip |
| User with branch-level access | Branches/Sites field is a list of branches, each with its region | Sees one chip per assigned branch |

Source (`personas-and-roles.md`): a user has email, name, avatar initials, phone, role, and Branches/Sites, either "All branches / sites" for enterprise access or a list of branches each with its region. Admin is not restricted by branch/site; User is scoped to assigned branches/sites. Service Provider scope is by serviced device models, not by branches (see Open Questions on how the chip applies to this role).

Permissions: the field is read-only for every role. A user can view only their own scope on Profile. Whether a user may view another user's Profile is not stated (see Open Questions).

## Feature Development Intent

This is new feature work (state: New). It builds the Branches/Sites field of the Profile page so that it reflects the user's access scope as read-only chips. It communicates scope transparently. The delivered outcome is a chip display that follows the five acceptance criteria exactly and is driven by the user's session/scope data (no hard-coded values).

This feature is one of the per-group specs in a monolith generation; it extends the existing sign-in/session foundation and does not replace it.

## UI Design & Interaction Contract

**Location:** Branches/Sites field on the Profile page. The Profile page is read-only (`page-and-widget-catalog.md`). No route is stated for Profile (see Open Questions).

**Field content by access type**

| User access | Chips displayed |
|---|---|
| Enterprise access | Exactly one chip labelled `All branches / sites`; no individual branch chips |
| Branch-level access | One chip per assigned branch; each chip shows the branch's region; no `All branches / sites` chip |

**Interaction**
- Chips are read-only: not selectable, removable, or editable, and they have no add/remove control.
- No navigation or filtering behaviour is defined for chips.

**Copy and casing (Prism naming guidance)**
- The chip label `All branches / sites` is sentence case, with the exact text given by the source.
- Per `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: labels use sentence case, no trailing colon on form labels, no terminal period on labels or chips, and numerals for countable items. Fictional data only in design and examples.

**States**
- Not defined by the source: the empty state (a branch-level user with zero assigned branches), the loading state, the error state, and the layout for many chips (wrapping, truncation, overflow). These are raised under Open Questions rather than invented.

**Accessibility**
- No accessibility requirements are stated by the source for this field (see Open Questions).

## API Contract

No API operation for this feature is defined in the source context. Golden Repo context notes that the api unit already exposes `GET /session` and `GET /session/tenants`, and that session start upserts the user and resolves scope (§11, `code-repo-baseline.md`). The existing `Session` contract (`cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`) is truncated in the provided context, so whether it carries enterprise-access and branch/region scope data is **unverified**.

- Required data to display (must be available to the UI from some source, to be validated): the user's access type (enterprise vs. branch-level) and, for branch-level users, each assigned branch with its region.
- Endpoint, method, schema, errors, and idempotency: **Not specified. Validate against the API contract; see Open Questions.**
- Data must be user-scoped to the caller; the display must not expose another user's scope.

## Business Logic & Rules

1. **BR-1:** A user has either enterprise access or branch-level access.
2. **BR-2:** If the user has enterprise access, the field renders exactly one chip, `All branches / sites`, and zero individual branch chips.
3. **BR-3:** If the user has branch-level access, the field renders one chip per assigned branch and does not render `All branches / sites`.
4. **BR-4:** Each branch chip displays that branch's region.
5. **BR-5:** Branches belong to regions (domain relationship per source).
6. **BR-6:** Chips are read-only.
7. **Fail-closed principle (Golden Repo, P9, `architecture-overview.md`):** scope is applied fail-closed. A user with no scope rows has no data access. How the Branches/Sites field displays that case is undefined (see Open Questions).
8. **Region grants branches:** Golden Repo notes an assigned region grants its branches and sites (D-B2, `ddl-deviations.md`). How the chip display treats a region-level assignment is a product decision not given by the source (see Open Questions).

## Data Model & Validation

Data elements used (from source; no new fields invented):
- User access type: enterprise access vs. branch-level access.
- For branch-level users: the list of assigned branches, where each branch has a **name/identifier** and a **region**.

Golden Repo context (non-normative, to be validated): scope is held in the tenant database (`acc_*` tables with scope views `acc_v_user_location_scope` and `acc_v_user_device_scope`) and is applied on `user_id` (`code-repo-baseline.md`, `ddl-deviations.md`). The exact source for chip data is not specified by the source context.

Validation:
- Enterprise users must never produce branch chips.
- Branch-level users must never produce the `All branches / sites` chip.
- Every branch chip must include a region value. Behaviour when a branch has no region is undefined (see Open Questions).
- Staff data handling (Golden Repo, `audit-and-security.md`): CI holds staff personal data in the tenant's own database only; application logs carry the KBOP user id and correlation id, never email or tokens. Legal review of staff-data handling is required before reliance. This display must not log or expose email or tokens.

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | The Profile page shall present a Branches/Sites field that shows the signed-in user's access scope as chips. |
| FR-2 | For a user with enterprise access, the field shall show exactly one chip labelled `All branches / sites`. |
| FR-3 | For a user with enterprise access, the field shall show no individual branch chips. |
| FR-4 | For a user with branch-level access, the field shall show one chip for each branch assigned to the user. |
| FR-5 | Each branch chip shall display the region of that branch. |
| FR-6 | For a user with branch-level access, the field shall not show the `All branches / sites` chip. |
| FR-7 | All chips in the field shall be read-only. |
| FR-8 | The chips shown shall be those of the signed-in user and no other. |

## Non-Functional Requirements

Source-supported only. The source states no feature-specific performance, availability, or accessibility targets (see Open Questions). Applicable cross-cutting constraints from the Golden Repo:

- **Security / privacy:** display only the caller's own scope; do not log or expose email or tokens; staff data stays in the tenant's own store (`audit-and-security.md`). Fail-closed scoping applies (P9).
- **Tenant isolation:** chip data must come from the signed-in user's own tenant only (decision H, `architecture-overview.md`).
- **UI conventions:** follow Prism naming and sentence-case guidance for the chip label and any related copy (`prism-naming-and-casing.md`).

## Applicable Engineering Guidance

Non-normative; this guidance informs implementation and is not a requirement of this spec.

- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: extend the existing Built modules (session start at `services/ci-service/.../access/SessionStart.kt`, `GET /session`, and the micro-frontend in `frontend/`); do not plan them again. A story touching a listed item should name the existing module or path.
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: Prism casing and labelling conventions.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: staff-data and logging constraints.
- `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`: D-B1 (scope views lead with `tenant_id`) and D-B2 (an assigned region grants its branches and sites) as context for scope data.

## Acceptance Scenarios

**Scenario 1: Enterprise access shows a single chip**
- Given a signed-in user with enterprise access
- When the user opens the Profile page
- Then the Branches/Sites field shows exactly one chip labelled `All branches / sites`

**Scenario 2: Enterprise access shows no branch chips**
- Given a signed-in user with enterprise access
- When the user opens the Profile page
- Then the Branches/Sites field shows no individual branch chips

**Scenario 3: Branch-level access shows one chip per assigned branch**
- Given a signed-in user with branch-level access assigned to branches B1, B2 and B3
- When the user opens the Profile page
- Then the Branches/Sites field shows exactly three chips, one for each of B1, B2 and B3

**Scenario 4: Branch chips display the region**
- Given a signed-in user with branch-level access, where branch B1 belongs to region R1
- When the user opens the Profile page
- Then the chip for B1 displays region R1

**Scenario 5: Branch-level access never shows the enterprise chip**
- Given a signed-in user with branch-level access
- When the user opens the Profile page
- Then the Branches/Sites field does not show the `All branches / sites` chip

**Scenario 6: Chips are read-only (alternate path)**
- Given any signed-in user viewing the Branches/Sites field
- When the user attempts to remove, edit, or add a chip
- Then no such interaction is available and the chips are unchanged

**Scenario 7: Own scope only (failure/negative path)**
- Given two signed-in users with different scopes
- When each opens their own Profile page
- Then each sees only their own scope and never the other's

**Scenario 8: Unsupported edge cases are not asserted**
- The behaviours for a branch-level user with zero assigned branches, a branch without a region, and a very large number of chips are not specified by the source and are tracked under Open Questions rather than asserted here.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| US AF-111 | FR-1, FR-2 | AC-1: field shows exactly one chip `All branches / sites` for enterprise access | Scenario 1 |
| US AF-111 | FR-3 | AC-2: no individual branch chips for enterprise access | Scenario 2 |
| US AF-111 | FR-4 | AC-3: one chip per assigned branch for branch-level access | Scenario 3 |
| US AF-111 | FR-5 | AC-4: each branch chip displays the branch's region | Scenario 4 |
| US AF-111 | FR-6 | AC-5: no `All branches / sites` chip for branch-level access | Scenario 5 |
| US AF-111 (Key Functionality) | FR-7 | Chips are read-only | Scenario 6 |
| US AF-111; `audit-and-security.md`, `architecture-overview.md` (P9) | FR-8 | Display of caller's own scope only | Scenario 7 |
| Feature 10724 | FR-1 to FR-8 | All of the above | Scenarios 1 to 8 |

## Open Questions

1. **Definition of enterprise access (OQ-007):** the source states it is not defined. How is it determined (a flag, a role, or "all branches assigned")? Is it distinct from the Admin role?
2. **Data source and contract:** which endpoint or session field supplies the access type and the branch/region list? Does the existing `Session` response already include it? (The OpenAPI file was truncated in the provided context.)
3. **Profile route and page:** no route is stated for Profile. What is its path and navigation entry, and is it built as part of this feature or elsewhere?
4. **Empty state:** how should the field display for a branch-level user with zero assigned branches (placeholder text, empty field, or other)?
5. **Missing region:** how should a chip render if a branch has no region?
6. **Region-level assignments:** where a user is assigned a whole region (which grants its branches and sites, D-B2), should the chips list each branch or the region?
7. **Service Provider role:** these users are scoped by serviced device models rather than branches. What should their Branches/Sites field show?
8. **Chip content and format:** is the chip text the branch name alone, with the region as a secondary label or suffix? What is the exact format and ordering (alphabetical, by region)?
9. **Large chip counts:** wrapping, truncation, and overflow behaviour (e.g., "+N more") for users with many branches.
10. **Loading and error states:** behaviour while scope data loads or if it fails to load.
11. **Accessibility:** required semantics (e.g., list roles), keyboard and screen-reader behaviour, and contrast for chips.
12. **Platform scope:** is the Profile page web-only, or are other delivery platforms in scope?
13. **Viewing others' profiles:** may an Admin view another user's Branches/Sites chips, or is the field strictly own-profile?
14. **Terminology:** "branches / sites" appears with a slash and a mixed label; confirm the chip label's exact punctuation and whether it is localised.
15. **Staff-data compliance:** the Golden Repo flags staff personal data handling for Legal review. Is any additional review needed for displaying scope data on Profile?

## Source References

**Feature and story**
- Feature ID 10724: "As a signed-in user, I want my Branches/Sites field to show my access scope as chips so that I know which branches or sites I can see"
- User Story AF-111 (state: New), including its five acceptance criteria and the Key Functionality bullets (single chip for enterprise access; one chip per branch with region for branch-level access; chips read-only)
- Generation constraints and the user clarification ("Generate everything, one spec per work-item group") applied as scope shaping only

**Golden Repo files used**
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (user attributes; enterprise access vs. branches/regions; OQ-007; role scoping)
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (Profile is read-only; no route stated)
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (sentence case and labelling conventions)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (P9 fail-closed scope; P10 staff data; decision H tenant isolation)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (staff personal data, logging constraints, Legal review)
- `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md` (D-B1 scope views; D-B2 region grants branches and sites)
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (existing session, `GET /session`, scope views, frontend skeleton to extend)
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (referenced; provided content truncated, so unverified)
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md` (developer harness scope and constraints, referenced as context only)

**Reviewed but not applicable**
- Export, freshness, thresholds, historic EOD inventory, TCR usage health, forecasting, and extension-point references were reviewed and do not apply to this feature.