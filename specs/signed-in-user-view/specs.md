# Feature: As a signed-in user, I want to view my Email, Phone, Role and Branches/Sites as read-only details so that I can check my account information without changing it
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

The Cash Intelligence (CI) Profile page is an information page that lets a signed-in user check their own account details. This feature delivers a fully read-only Profile page that displays the user's **Email**, **Phone**, **Role** and **Branches/Sites**. The problem it solves is giving users a single place to verify the account information CI holds about them without exposing any way to change it. The expected outcome is that a signed-in user can view these four values accurately and cannot edit, save or cancel any change from this page.

## Scope

**In scope**
- A Profile page for the signed-in user's own account.
- Read-only display of four fields: Email, Phone, Role, Branches/Sites.
- Absence of any edit, save or cancel control anywhere on the page.
- Prevention of any profile value being changed from this page.

**Out of scope**
- Changing account details (explicitly out of scope in US AF-110).
- The chip presentation of the Branches/Sites field (covered by a separate story).
- Viewing or editing any user other than the signed-in user (not stated in the source; see Open Questions).
- User administration (role, locations, enterprise access, capability), which is an Admin-managed capability elsewhere in CI and is not part of this page.

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types: not provided in the job settings. A heuristic hint suggested "mixed" but this is non-normative and is not treated as configuration. See Open Questions.
- Delivery order: not stated in the source.
- Platform context from the Golden Repo (non-normative): CI is delivered as a Crossroads ABS micro-frontend (`kbop-cash-intelligence` web component) served by the `api` unit of ci-service, on the Prism design system. This is cited only as context for where the page lives; no new platform behavior is introduced by this spec.

## Actors and Permissions

| Actor | Permission for this feature |
|---|---|
| Signed-in user (any CI role: Admin, User, Service Provider) | May view their own Email, Phone, Role and Branches/Sites on the Profile page. May not change any value. |
| Unauthenticated visitor | No access (Profile is for a signed-in user). |

- The source states the Profile is "read-only" and for "the signed-in user's own account" (`personas-and-roles.md`, Profile listed as read-only).
- Whether all three roles (Admin, User, Service Provider) can reach the Profile page, and how it is reached for a Service Provider (whose navigation is restricted to the TCR/TCD pages), is not stated. See Open Questions.

## Feature Development Intent

This is new feature-development work (feature state: New). The behavior to build is a Profile page that renders four account attributes as non-editable values and offers no mutation controls. The outcome to deliver is confidence for a signed-in user that their account information (identity, contact, role and access scope) is visible and cannot be altered from this page.

## UI Design & Interaction Contract

**Page content**
- The Profile page displays four fields with the signed-in user's values: **Email**, **Phone**, **Role**, **Branches/Sites**.
- Each field is presented as a read-only value, not as an input.

**Interaction**
- The page has **no edit, save or cancel controls** anywhere.
- No value on the page can be modified by the user (no editable inputs, no inline edit, no keyboard or pointer path to change a value).

**Field value semantics (from the Golden Repo, non-normative context)**
- A user has: email, name, avatar initials, phone, role, and Branches/Sites, where Branches/Sites is either "All branches / sites" when the user has enterprise access, or a list of branches each with its region (`personas-and-roles.md`). "Enterprise access" is not defined (OQ-007 in that file).
- Chip presentation of Branches/Sites is explicitly owned by a separate story and is not specified here.

**Copy and labels**
- Per the Prism naming and casing guidance, labels and headings are sentence case (for example "Email", "Phone", "Role", "Branches/Sites" as field labels) and have no trailing colons (`prism-naming-and-casing.md`, non-normative UI guidance). Exact page title, field labels and empty-value copy are not defined in the source. See Open Questions.

**States**
- Populated state: all four fields show the user's values.
- Empty or missing value state (for example a user with no Phone, since phone is optional per `audit-and-security.md`): behavior not defined. See Open Questions.
- Loading and error states: not defined in the source. See Open Questions.

**Accessibility**
- No accessibility requirement is stated in the source for this page. See Open Questions.

## API Contract

The Golden Repo names `ci-service-api.openapi.yaml` as the Golden Repo reference for this feature, but the file content was truncated in the provided source context, so no endpoint, method, schema or error for a profile read can be confirmed.

Source-supported facts only:
- ci-service exposes `GET /session` returning the contract's `Session` and `GET /session/tenants` for tenant selection (`code-repo-baseline.md`). Whether the Profile page reads its four fields from `Session` or from a dedicated profile endpoint is **not stated**.
- Sign-in and session start upserts the user (cached from KBOP claims) into `acc.app_user` (email, display name, optional phone), and the session reflects the CI role and access scope (`audit-and-security.md`, `code-repo-baseline.md`).
- Requests are authorized by the caller's identity; page queries join the caller's scope views on `user_id` and fail closed (`architecture-overview.md` principle P9).

Contract requirements for this feature (expressed behaviorally, endpoint to be confirmed):
- The data source for the page returns only the signed-in user's own values for Email, Phone, Role and Branches/Sites.
- No write operation (create, update, delete) for these four profile values is exposed to the user through this page.

Anything beyond this (endpoint path, response schema, error codes, caching) is an Open Question.

## Business Logic & Rules

- **BR-1:** The Profile page shows the signed-in user's own values only; it is an information page for the user's own account.
- **BR-2:** Email, Phone, Role and Branches/Sites are read-only on this page; the user cannot change any of them.
- **BR-3:** The page offers no edit, save or cancel affordance and does not permit any profile value to be changed.
- **BR-4 (Golden Repo, access scope):** Branches/Sites shows either "All branches / sites" for a user with enterprise access, or the list of branches the user is assigned (each with its region). Enterprise access is not defined in the source (OQ-007).
- **BR-5 (Golden Repo, roles):** Role is one of the CI roles Admin, User or Service Provider (`personas-and-roles.md`).
- **BR-6 (Golden Repo, data handling):** Staff personal data (email, display name, optional phone) is held in the tenant's own database only and must not appear in application logs, which carry the KBOP user id and correlation id, never email or tokens (`audit-and-security.md`). Legal review of staff-data handling is required before reliance.

## Data Model & Validation

Source-supported entities and fields (from the Golden Repo, non-normative):
- `acc.app_user`: user email, display name, optional phone (a cache of KBOP claims), held per tenant (`audit-and-security.md`).
- CI role and access scope are held in CI's own tables until host claims carry them (`identity-and-access` referenced from the architecture overview, §11).

Field expectations for display:

| Field | Source of value | Notes |
|---|---|---|
| Email | `acc.app_user` email | Used for sign-in lookup, case-insensitive (`personas-and-roles.md`) |
| Phone | `acc.app_user` phone | Optional; may be absent |
| Role | CI role (Admin, User, Service Provider) | Read-only here |
| Branches/Sites | User location scope | "All branches / sites" or list of branches with region |

Validation: because no field is editable, there is no input validation on this page. Display must reflect stored values faithfully. Formatting rules for Phone (for example, national or international format) are not stated. See Open Questions.

## Functional Requirements

- [FR1] **FR-1:** The Profile page shall display the signed-in user's Email.
- [FR2] **FR-2:** The Profile page shall display the signed-in user's Phone.
- [FR3] **FR-3:** The Profile page shall display the signed-in user's Role.
- [FR4] **FR-4:** The Profile page shall display the signed-in user's Branches/Sites.
- [FR5] **FR-5:** The values for Email, Phone, Role and Branches/Sites shall be non-editable by the user.
- [FR6] **FR-6:** The Profile page shall render no edit, save or cancel controls.
- [FR7] **FR-7:** The Profile page shall not permit any profile value to be changed.
- [FR8] **FR-8:** The Profile page shall show only the signed-in user's own account information.

## Non-Functional Requirements

Source-supported only:
- **Security / privacy:** Email and Phone are staff personal data. They must not be written to application logs (logs carry KBOP user id and correlation id only), and must remain within the tenant's own store (`audit-and-security.md`). Legal review is required.
- **Access control:** Data access fails closed when no scope applies; access is scoped by the caller's identity (`architecture-overview.md` P9).

No performance, availability, accessibility or observability targets are stated for this page. NFR targets are noted as absent for the project overall (`draft-status-and-gaps.md`). See Open Questions.

## Applicable Engineering Guidance

Non-normative engineering guidance only; none of the following is a Functional or Non-Functional Requirement of this spec.

- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: Staff personal data (email, display name, optional phone) is held in `acc.app_user` per tenant; logs carry KBOP user id and correlation id, never email or tokens. Legal review required.
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`: Roles (Admin, User, Service Provider) and the user attribute set including Branches/Sites ("All branches / sites" or a branch list with regions).
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: Prism sentence-case rule for labels and headings, no trailing colons on labels.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: Existing `GET /session` and `GET /session/tenants`, the `frontend/` micro-frontend skeleton and Home view; extend rather than re-plan built items.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`: Principles P9 (scope applied by the service, fail-closed) and P10 (minimal staff data).
- `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`: Listed as the Golden Repo reference for this story; content not available to this spec (see Open Questions).

## Acceptance Scenarios

**Scenario 1: Profile displays all four fields (happy path)**
- Given a signed-in user with an Email, Phone, Role and Branches/Sites assigned
- When the user opens the Profile page
- Then the page displays the Email, Phone, Role and Branches/Sites fields with that user's values

**Scenario 2: Values cannot be edited**
- Given a signed-in user viewing the Profile page
- When the user attempts to change the Email, Phone, Role or Branches/Sites value
- Then no edit is possible and the displayed values remain unchanged

**Scenario 3: No edit, save or cancel controls**
- Given a signed-in user viewing the Profile page
- When the page is rendered
- Then no edit, save or cancel control is present anywhere on the page

**Scenario 4: No profile value can be changed**
- Given a signed-in user viewing the Profile page
- When the user interacts with any element on the page
- Then no profile value is changed and no change request is submitted

**Scenario 5: Enterprise-access user (alternate path)**
- Given a signed-in user with enterprise access
- When the user opens the Profile page
- Then Branches/Sites shows the "All branches / sites" value, subject to the definition of enterprise access (see Open Questions)

**Scenario 6: User with an assigned branch list (alternate path)**
- Given a signed-in user assigned to specific branches
- When the user opens the Profile page
- Then Branches/Sites shows the user's assigned branches, each with its region; chip presentation is out of scope for this story

**Scenario 7: User without a phone value (alternate path)**
- Given a signed-in user who has no Phone on record
- When the user opens the Profile page
- Then the Profile page still renders read-only, and the empty-value presentation follows the decision recorded in Open Questions

**Scenario 8: Unauthenticated access (failure path)**
- Given a visitor who is not signed in
- When the visitor requests the Profile page
- Then the Profile data is not shown and the visitor is directed to sign in, per host authentication behavior (exact handling to be confirmed; see Open Questions)

**Scenario 9: Profile data cannot be loaded (failure path)**
- Given a signed-in user
- When the profile data cannot be retrieved
- Then no partial or incorrect values are shown and the page remains read-only; the error presentation is to be defined (see Open Questions)

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| US AF-110 / Feature 10723 | FR-1, FR-2, FR-3, FR-4: display Email, Phone, Role, Branches/Sites | AC1: Profile page displays the Email, Phone, Role and Branches/Sites fields with the user's values | Scenarios 1, 5, 6, 7 |
| US AF-110 / Feature 10723 | FR-5: values non-editable | AC2: Email, Phone, Role and Branches/Sites values cannot be edited by the user | Scenario 2 |
| US AF-110 / Feature 10723 | FR-6: no edit, save or cancel controls | AC3: Profile page shows no edit, save or cancel controls | Scenario 3 |
| US AF-110 / Feature 10723 | FR-7: no profile value can be changed | AC4: Profile page does not allow any profile value to be changed | Scenario 4 |
| US AF-110 / Feature 10723 | FR-8: own account only; failure handling | Context: information page for the signed-in user's own account | Scenarios 8, 9 |

## Open Questions

1. **Application types and delivery order:** No user-selected application types or delivery order were provided. Which application type(s) apply (the "mixed" hint is non-normative)?
2. **API for the profile read:** The content of `ci-service-api.openapi.yaml` was not available. Which endpoint and response schema supply Email, Phone, Role and Branches/Sites (an existing `Session` field set or a dedicated profile endpoint)? What are the error responses?
3. **Route and navigation:** The Profile page has no route stated (`page-and-widget-catalog.md`). What is its route, and how does a user reach it (menu, avatar, other)?
4. **Service Provider access:** Service Providers see only the TCR/TCD pages and any other route redirects to TCR/TCD Maintenance Status. Can a Service Provider reach the Profile page, or is it exempt from that restriction?
5. **Role set:** Are Admin, User and Service Provider all permitted to view Profile?
6. **Enterprise access (OQ-007):** What defines "enterprise access", which drives the "All branches / sites" value?
7. **Role display value:** Is Role shown as the CI role name exactly (Admin, User, Service Provider) or a localized or friendly label?
8. **Empty values:** How is a missing Phone (or any empty field) displayed (blank, dash, "Not provided")?
9. **Phone formatting:** Is there a required display format for Phone?
10. **Branches/Sites when long or region-grouped:** Beyond the separate chip story, what is the interim presentation for the branch list and region?
11. **Copy:** What are the exact page title, field labels and any helper text? (Prism guidance applies: sentence case, no trailing colons.)
12. **Loading and error states:** What does the user see while profile data loads or when it fails?
13. **Unauthenticated or expired session handling:** What is the redirect or message?
14. **Accessibility:** Are there accessibility targets (for example WCAG level, screen reader labeling of read-only fields)?
15. **NFRs:** Are there performance or availability targets for the Profile page?
16. **Other fields:** The user record also has name and avatar initials; are these shown on the Profile page or intentionally excluded?
17. **Legal review:** Staff personal data handling requires Kinective Legal review before reliance (`audit-and-security.md`); is this feature gated on that review?
18. **Profile data origin:** Are Email and Phone sourced from KBOP claims cached at session start, or maintained in CI, and how fresh must displayed values be?

## Source References

- Feature ID / Reference: 10723 (state: New)
- User Story: US AF-110 (state: New), including its four acceptance criteria and its out-of-scope statement
- BRD references: none provided for this feature
- Golden Repo files used:
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` (named as the story's Golden Repo reference; content unavailable, see Open Questions)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/docs/draft-status-and-gaps.md`