# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a signed-in user, I want to see an initials avatar, my name and a role chip so that I can quickly recognise my identity and role (Feature 10722; User Story AF-109)

## Functional Acceptance Criteria

- [ ] [R1] The Profile page displays an avatar containing the initials of the signed-in user's name (AF-109 AC1)
- [ ] [R2] The Profile page displays the signed-in user's full name next to the avatar (AF-109 AC2)
- [ ] [R3] The Profile page displays a chip showing the signed-in user's role (AF-109 AC3)
- [ ] [R4] The role chip for a user with the Admin role is visually emphasised compared with the role chip of a non-Admin user (AF-109 AC4)
- [ ] [R5] The role chip for a user without the Admin role (User, Service Provider) is displayed without the Admin emphasis (AF-109 AC5)
- [ ] [R6] Avatar initials, name and role are derived from the signed-in user's own record, not from any other user's data
- [ ] [R7] Out-of-scope behavior is not implemented: no avatar upload or change control exists on the page (AF-109 Out of Scope)
- [ ] [R8] Behavior is verified for each role named in `personas-and-roles.md` (Admin, User, Service Provider): the chip shows the matching role and only Admin is emphasised
- [ ] [R9] Behavior for names that yield no obvious initials (single-word name, empty or missing name) is NOT implemented as an assumption; see Open Questions note under Notes

## UI Acceptance Criteria

- [ ] [R10] The identity block (avatar, name, role chip) is placed at the top of the Profile page so the user is identified at a glance (AF-109 Context & Background)
- [ ] [R11] The avatar, name and role chip are built from the existing Prism 2.0 components and tokens used by the application; no ad-hoc replacement components are introduced
- [ ] [R12] Admin emphasis on the role chip uses a Prism semantic variant or color role (`bg/*`, `fg/*`, `border/*` token naming per `prism-naming-and-casing.md`), not hard-coded colors
- [ ] [R13] Role emphasis is distinguishable by more than color alone, or the color pairing meets accessibility contrast; the Admin vs non-Admin difference is perceivable by assistive technology users (for example, role text is present in the accessible name)
- [ ] [R14] The avatar is exposed accessibly (decorative or labelled so that screen readers do not announce the initials redundantly alongside the full name)
- [ ] [R15] Visible text follows sentence case per `prism-naming-and-casing.md`; role names appear as stored/defined (Admin, User, Service Provider) with no forced uppercase styling
- [ ] [R16] The layout is responsive: avatar, name and chip remain legible and correctly aligned at narrow and wide viewports, and long names wrap or truncate without breaking the layout
- [ ] [R17] Only synthetic or fictional names appear in fixtures, screenshots and seeded data (per `prism-naming-and-casing.md`)

## API and Integration Acceptance Criteria

- [ ] [R18] The Profile page reads the signed-in user's name and role from the existing session contract (`GET /session` in `services/ci-service`, per `ci-service-api.openapi.yaml` and `code-repo-baseline.md`); no new endpoint is added unless the existing contract demonstrably lacks the fields (then it is a contract change first, per GOV-CI-004)
- [ ] [R19] The role shown is the CI role (Admin / User / Service Provider) resolved by the service, not a raw KBOP claim string
- [ ] [R20] Display name used for the avatar and name text is the value cached in `acc.app_user` from KBOP claims (`audit-and-security.md` staff-data table)
- [ ] [R21] No email, token, or phone is added to logs or to the rendered identity block as a result of this feature (`audit-and-security.md`: logs carry KBOP user id and correlation id only)
- [ ] [R22] The tenant-scoped, signed-in user's data is read only through the authenticated session; access without a valid session is refused per the existing sign-in and session behavior
- [ ] [R23] Existing API contracts remain backward-compatible

## Business Logic and Data Acceptance Criteria

- [ ] [R24] Initials are derived deterministically from the user's name by a single, shared utility (no duplicated derivation logic across views)
- [ ] [R25] Role-to-emphasis logic is a single rule: emphasised if and only if the user's CI role is Admin (per `personas-and-roles.md`)
- [ ] [R26] No new persisted fields are introduced; avatar initials are computed, not stored (the data dictionary lists "avatar initials" as a user attribute, which is satisfied by derivation; storage is NOT assumed)
- [ ] [R27] The identity display is read-only; no write path to name, role, or avatar is added (AF-109 Out of Scope; `personas-and-roles.md` Profile is read-only)
- [ ] [R28] Error handling covers a session or profile fetch failure on this page (the page shows a safe failure state rather than a broken or partially rendered identity block)
- [ ] [R29] Edge cases for name formats are limited to behavior that is source-backed; unresolved cases are listed under Notes and not implemented by assumption

## Non-Functional Acceptance Criteria

- [ ] [R30] Security: the identity block shows only the signed-in user's own data; a user cannot cause another user's name, initials or role to render
- [ ] [R31] Privacy: only staff data already permitted in `acc.app_user` (display name) is rendered; no end-customer PII appears in fixtures, tests or screenshots (P10 in `architecture-overview.md`)
- [ ] [R32] Golden Repo terminology is applied: roles are named Admin, User and Service Provider exactly as in `personas-and-roles.md`; "Profile" is used as the page name
- [ ] [R33] The implementation extends the existing micro-frontend (`frontend/`, Prism React, existing routes and `HomeView`/session handling) rather than introducing a parallel UI stack, and does not introduce an unrelated domain
- [ ] [R34] Prism naming and casing conventions from `prism-naming-and-casing.md` are followed for any new component, variant property or token usage
- [ ] [R35] Tests cover the highest-risk behavior: Admin emphasis present only for Admin; non-Admin chip lacks emphasis; initials derived from the name; name and role rendered; no avatar-change control; behavior verified per seeded role (`roles` seed set and `dev/ci.sh` dev sign-in)
- [ ] [R36] Unit tests (Vitest) cover the initials utility and role-emphasis rule; an end-to-end check (Playwright with dev sign-in as seeded users) covers Admin and non-Admin rendering, using the existing harness (`dev/ci.sh test-frontend`, `e2e`)

## Traceability

- [ ] [R37] Every implemented change maps back to AF-109 acceptance criteria or to the Golden Repo references cited below
- [ ] [R38] Source References are recorded: `automation-cash-intelligence/01-business-product/personas-and-roles.md`, `cash-intelligence/architecture/audit-and-security.md`, `global/03-engineering-architecture/prism-naming-and-casing.md`, `cash-intelligence/domain/page-and-widget-catalog.md` (Profile: read-only, no route stated), `automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- [ ] [R39] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R40] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Assumptions

- [R41] (none)

## Notes

- [R42] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R43] Mark an item complete only after verifying actual implementation code and behavior.
- [R44] **Unresolved source details (do not implement as assumptions; raise as Open Questions):**
  - The initials rule is not defined (number of letters, handling of single-word, hyphenated or multi-part names, and empty or missing names).
  - The exact "visual emphasis" treatment for the Admin chip is not specified beyond "visually emphasised"; the specific Prism variant or color role must come from the design owner.
  - The Profile page route and navigation entry are not stated in the source (`page-and-widget-catalog.md`: "no route stated"); do not invent a path beyond what the existing routes define.
  - Whether `GET /session` already returns display name and CI role in the shape the Profile needs must be confirmed against `ci-service-api.openapi.yaml`; if not, a contract change is required first (GOV-CI-004), not an in-feature invention.
  - Whether the "Service Provider" role is intended to reach the Profile page is not stated in the source (`personas-and-roles.md` restricts Service Providers to two pages).