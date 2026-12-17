# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a signed-in user, I want to view my Email, Phone, Role and Branches/Sites as read-only details so that I can check my account information without changing it (Feature 10723; User Story AF-110)

## Functional Acceptance Criteria

- [ ] [R1] The Profile page displays the signed-in user's Email, Phone, Role and Branches/Sites fields populated with that user's own values (AF-110 AC1)
- [ ] [R2] The Profile page shows only the signed-in user's own account information, never another user's (AF-110 description: "information page for the signed-in user's own account")
- [ ] [R3] Email, Phone, Role and Branches/Sites values cannot be edited by the user from the Profile page (AF-110 AC2)
- [ ] [R4] The Profile page renders no edit, save or cancel controls anywhere on the page (AF-110 AC3)
- [ ] [R5] The Profile page provides no mechanism to change any profile value (AF-110 AC4)
- [ ] [R6] Role is displayed as one of the CI roles Admin, User or Service Provider, as stated in `personas-and-roles.md`
- [ ] [R7] Branches/Sites shows "All branches / sites" when the user has enterprise access, otherwise the user's assigned branches/sites, per the user attributes in `personas-and-roles.md`
- [ ] [R8] Path covered: signed-in user with all four values populated
- [ ] [R9] Alternate path covered: user with enterprise access (all branches/sites)
- [ ] [R10] Failure path: unsigned or invalid-session access to the Profile page is rejected, using the existing sign-in and token checks (§11 steps 1-5)
- [ ] [R11] Empty Phone: Phone is optional in `acc.app_user` (`audit-and-security.md`), so the page must render a missing Phone without error; the exact empty-value presentation is not specified (Open Question; do not implement as an assumption, see Assumptions)

## UI Acceptance Criteria

- [ ] [R12] Email, Phone, Role and Branches/Sites are rendered as read-only display values, not input, select or textarea controls
- [ ] [R13] The page contains no edit, save, cancel or equivalent change-triggering controls in any state
- [ ] [R14] The chip presentation of Branches/Sites is NOT implemented in this feature (out of scope, covered by a separate story); Branches/Sites is displayed as read-only values only
- [ ] [R15] Field labels and any page text follow sentence case per `prism-naming-and-casing.md` (labels such as "Email", "Phone", "Role", "Branches/Sites" are ordinary language, no Title Case, no trailing colons, no terminal period on labels)
- [ ] [R16] The Profile page is built on the Prism design system conventions already used in `frontend/` (vendored Prism copy, DEC-023) and the existing local UI patterns
- [ ] [R17] Layout is responsive and accessible (readable label/value pairing, keyboard-reachable content); specific breakpoints and accessibility targets are not stated in the source and must not be invented (see Open Questions below)
- [ ] [R18] The Profile route and navigation placement are not stated in the source (OQ-004 pattern: "No route stated for Profile"); they must not be implemented as assumptions beyond what is recorded in `assumptions.md` (see Assumptions)

## API and Integration Acceptance Criteria

- [ ] [R19] The signed-in user's Email, Phone, Role and Branches/Sites are obtained from the existing session/user data sources in ci-service (`GET /session`, `acc.app_user`, role and location scope), reusing existing modules (`services/ci-service/.../Main.kt`, `Session.kt`, `access/SessionStart.kt`) rather than re-planning them (`code-repo-baseline.md`)
- [ ] [R20] Any new or extended endpoint conforms to the existing `ci-service-api.openapi.yaml` contract conventions and remains backward-compatible with `Session`, `/session` and `/session/tenants`
- [ ] [R21] The data returned is scoped to the caller's own `user_id`; no endpoint accepts an arbitrary user id to read another user's profile (P9, fail-closed scope)
- [ ] [R22] Every query that reads user-scoped data names an existing scope view bound to `:user_id`, so `PageScopeTest` continues to pass
- [ ] [R23] No profile-write endpoint (PUT/PATCH/POST/DELETE for profile fields) is exposed for the signed-in user's Email, Phone, Role or Branches/Sites in this feature
- [ ] [R24] Whether the Profile page uses `GET /session` as is or a dedicated profile endpoint is not stated; the exact endpoint, path and response schema must be validated against `ci-service-api.openapi.yaml` and not invented (Validate)

## Business Logic and Data Acceptance Criteria

- [ ] [R25] Email, Phone, Role and Branches/Sites are read from the CI-held user record (`acc.app_user`, role mapping and location access), which caches KBOP claims (`audit-and-security.md`)
- [ ] [R26] Role shown reflects the CI role mapped for the user (`acc_role_mapping`); Branches/Sites shown reflects the user's enterprise access or assigned branches/sites (region assignment grants its branches and sites, D-B2)
- [ ] [R27] Display is read-only: no code path in the Profile feature writes to `acc.app_user`, role, capability or location-access tables
- [ ] [R28] No audit-write or admin-write use case (`access/UserAdmin`) is wired to the Profile page
- [ ] [R29] Staff personal data (email, phone) is only returned to the owning user in this view and is not written to application logs (logs carry KBOP user id and correlation id only, never email, `audit-and-security.md`)
- [ ] [R30] The definition of "enterprise access" is not stated (OQ-007); the display of "All branches / sites" must follow the existing stored value and must not be implemented from an assumed definition

## Non-Functional Acceptance Criteria

- [ ] [R31] Security: the Profile view requires a valid KBOP token and resolved tenant, using existing session start checks; no scope rows or invalid token yields no data (fail-closed, P9)
- [ ] [R32] Tenant isolation: a token for tenant 1 cannot read profile data of tenant 2 (tenancy rules, decision H)
- [ ] [R33] Privacy: Email, Phone and other staff data appear only to the owning signed-in user, never in logs, exports or AI prompts (P10, `audit-and-security.md` staff data table)
- [ ] [R34] Golden Repo terminology (Branches/Sites, Region, CI roles Admin/User/Service Provider, tenant) is used consistently and no unrelated domain is introduced
- [ ] [R35] Verification: unit test confirms no edit/save/cancel controls render; unit/integration test confirms only the caller's own profile values are returned; API contract test confirms the response matches `ci-service-api.openapi.yaml`; e2e (Playwright/Cucumber) confirms a signed-in seeded user (via `dev/ci.sh ui-open`) sees the four read-only values
- [ ] [R36] Verification uses the existing harness (`dev/ci.sh`, seed sets, mock token issuer, dev sign-in) and synthetic data only; no real user data in fixtures

## Traceability

- [ ] [R37] Every implemented change maps back to AF-110 acceptance criteria or its Description (read-only display of Email, Phone, Role and Branches/Sites; no edit controls)
- [ ] [R38] Source References used and cited: `ci-service-api.openapi.yaml` (named Golden Repo for this story), `personas-and-roles.md`, `audit-and-security.md`, `prism-naming-and-casing.md`, `code-repo-baseline.md`, `page-and-widget-catalog.md`
- [ ] [R39] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R40] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R41] Open Question OQ-004 (Profile has no route stated) is referenced and not silently resolved
- [ ] [R42] Open Question OQ-007 ("enterprise access" undefined) is referenced and not silently resolved

## Assumptions

### ASM-1
- [R43] Statement: A missing (empty) Phone is displayed as an empty or placeholder read-only value without error.
- [R44] Source: `audit-and-security.md` (Phone is optional in `acc.app_user`); AF-110 does not specify empty-state presentation.
- [R45] Rationale: The page must not fail when optional data is absent, but the exact placeholder is a product decision.
- [R46] Potential impact: Inconsistent empty-value presentation versus product intent.
- [R47] Confidence: medium
- [R48] Recommended resolution: Product Owner to confirm the empty-value presentation for Phone (and any other optional field).

### ASM-2
- [R49] Statement: The Profile page reuses the data already available from the signed-in session (`GET /session` and the existing user record) rather than adding a new data source.
- [R50] Source: `code-repo-baseline.md` (sign-in and session built; `Session` contract); AF-110 does not name an endpoint.
- [R51] Rationale: Extending existing built modules is required by the baseline guidance, and avoids inventing new endpoints.
- [R52] Potential impact: If the `Session` response lacks Phone or Branches/Sites, a contract extension would be needed.
- [R53] Confidence: low
- [R54] Recommended resolution: Validate against `ci-service-api.openapi.yaml`; extend the contract only if a field is missing.

### ASM-3
- [R55] Statement: The Profile page needs a route and navigation entry available to all three roles (Admin, User, Service Provider).
- [R56] Source: AF-110 says "signed-in user"; `page-and-widget-catalog.md` lists Profile with no route; `personas-and-roles.md` restricts Service Provider to two pages and redirects other routes.
- [R57] Rationale: A signed-in user of any role is said to need their profile, but the Service Provider route restriction conflicts with this and the route is unstated (OQ-004).
- [R58] Potential impact: A Service Provider could be wrongly redirected away from Profile, or the route could clash with existing routing.
- [R59] Confidence: low
- [R60] Recommended resolution: Product Owner to confirm the Profile route and whether Service Providers may access it.