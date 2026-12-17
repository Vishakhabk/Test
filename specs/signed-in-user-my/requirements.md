# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a signed-in user, I want my Branches/Sites field to show my access scope as chips so that I know which branches or sites I can see (Feature 10724; US AF-111)

## Functional Acceptance Criteria

- [ ] [R1] The Profile page Branches/Sites field renders the signed-in user's access scope as read-only chips
- [ ] [R2] A user with enterprise access sees exactly one chip labelled `All branches / sites` in the Branches/Sites field
- [ ] [R3] A user with enterprise access sees no individual branch chips
- [ ] [R4] A user with branch-level access sees one chip for each branch assigned to them
- [ ] [R5] Each branch chip displays the region of that branch
- [ ] [R6] A user with branch-level access does not see the `All branches / sites` chip
- [ ] [R7] The chips are read-only: no remove, add, edit, or select interaction is exposed
- [ ] [R8] Failure path: a user with branch-level access and no assigned branches shows no branch chips and does not fall back to the `All branches / sites` chip (fail-closed per P9; the empty-state presentation is an Open Question, see Notes)

## UI Acceptance Criteria

- [ ] [R9] The Branches/Sites field is implemented on the Profile page using the Prism chip pattern and existing local UI conventions (read-only, non-interactive appearance)
- [ ] [R10] The `All branches / sites` label and any other visible text use sentence case, no trailing colon, and no terminal period, per Prism naming and casing guidance
- [ ] [R11] A branch chip presents branch name together with its region; the exact visual format is not specified in the source (see Notes) and must not be assumed
- [ ] [R12] The chip set lays out and wraps correctly for users with many assigned branches, at the responsive breakpoints the application supports
- [ ] [R13] Chips are accessible: the field has a programmatic label, chip text is exposed to assistive technology, and chips are not presented as actionable controls
- [ ] [R14] Any fixtures, screenshots, and test data use invented institution, branch, and region names only (Prism casing guidance: no real member or end-customer data)

## API and Integration Acceptance Criteria

- [ ] [R15] The Profile page obtains the user's enterprise-access indicator and assigned branches (each with its region) from the existing session or profile data path in ci-service; no new data source is introduced
- [ ] [R16] The session or profile response shape used by the Profile page is checked against `cash-intelligence/architecture/ci-service-api.openapi.yaml`; if the required fields (enterprise access, assigned branches with region) are absent from the contract, the gap is recorded as an Open Question and not invented
- [ ] [R17] Existing `/session` and `/session/tenants` contracts remain backward-compatible unless the contract is first changed in the architecture (GOV-CI-004)
- [ ] [R18] Access scope is derived from the server-side scope data keyed on the caller's `user_id` (scope views, e.g. `acc_v_user_location_scope`), not from client-supplied values or database session state
- [ ] [R19] Nothing in the response or UI exposes branches outside the signed-in user's own scope

## Business Logic and Data Acceptance Criteria

- [ ] [R20] Chip content is chosen solely by the user's access type: enterprise access yields the single all-scope chip; branch-level access yields one chip per assigned branch
- [ ] [R21] Each branch's region comes from the branch-to-region relationship in reference data (Region → Branch/Site → Device hierarchy)
- [ ] [R22] Scope resolution is fail-closed: no scope rows means no branch chips are shown (P9)
- [ ] [R23] Where an assigned region grants its branches and sites (DDL deviation D-B2), the expanded branch and site set is reflected consistently with the scope views, and the one-chip-per-assigned-branch behaviour is verified against that expansion (see Notes)
- [ ] [R24] User email, name, phone, and scope data are handled as staff personal data: not written to logs (KBOP user id and correlation id only), per audit-and-security guidance
- [ ] [R25] The branch and region data displayed is read-only and does not trigger any write or audit-log entry
- [ ] [R26] Per-tenant isolation holds: branch and region data is read only from the signed-in user's own tenant database

## Non-Functional Acceptance Criteria

- [ ] [R27] Security and permission: the field is visible to every signed-in role (Admin, User, Service Provider) only for that user's own scope; no cross-user or cross-tenant data is returned
- [ ] [R28] Golden Repo terminology is applied: "enterprise access", "Branches/Sites", Region → Branch/Site → Device, and the `All branches / sites` label
- [ ] [R29] The implementation does not introduce an unrelated domain (no cash-analytics, device, or forecasting behaviour is added by this story)
- [ ] [R30] The Profile page remains read-only overall; this story adds no editing capability for access scope
- [ ] [R31] Unit/component tests cover the highest-risk behaviour: enterprise-access rendering, branch-level rendering with regions, absence of the all-scope chip for branch-level users, and the no-assigned-branches case
- [ ] [R32] An integration or API-level test verifies the data returned for a seeded enterprise-access user and a seeded branch-level user (using the seeded users and mock token issuer in `dev/ci.sh` seed sets), and that scope is derived server-side
- [ ] [R33] A browser-level check (Playwright via the dev sign-in) confirms the chips for both user types on the Profile page
- [ ] [R34] Existing extended items are extended, not rebuilt: the micro-frontend skeleton (`frontend/`), the session and sign-in path (`services/ci-service`), and the scope views (`db/tenant/V1_80__views.sql`) are reused per `code-repo-baseline.md`

## Traceability

- [ ] [R35] Every implemented change maps back to the AF-111 acceptance criteria and the Profile requirement in `personas-and-roles.md` (user attributes: Branches/Sites, either "All branches / sites" for enterprise access or a list of branches each with its region)
- [ ] [R36] Every non-blocking Open Question that was implemented has a recorded decision and one-line rationale in `specs/<slug>/assumptions.md` (no Open Question is silently assumed)
- [ ] [R37] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R38] Source References cited: `automation-cash-intelligence/01-business-product/personas-and-roles.md`, `automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` (OQ-007), `cash-intelligence/architecture/identity-and-access.md`, `cash-intelligence/data/ddl-deviations.md`, `global/03-engineering-architecture/prism-naming-and-casing.md`, `automation-cash-intelligence/05-delivery/code-repo-baseline.md`

## Assumptions

### ASM-1
- [R39] Statement: A branch-level user with zero assigned branches shows an empty Branches/Sites field with no chips and never the `All branches / sites` chip.
- [R40] Source: Fail-closed scoping principle P9 in `cash-intelligence/architecture/architecture-overview.md` (no scope rows means no data) and AF-111 criterion that the all-scope chip is not shown to branch-level users.
- [R41] Rationale: The story does not define the zero-branch case; the stated fail-closed principle and the "no all-scope chip for branch-level users" criterion together imply no chips.
- [R42] Potential impact: A different empty-state treatment (placeholder text, message) would require a small UI change.
- [R43] Confidence: medium
- [R44] Recommended resolution: Product Owner to confirm the empty-state presentation.

### ASM-2
- [R45] Statement: The branch chip displays the branch name together with its region (for example, branch label plus region text), rather than the region alone.
- [R46] Source: AF-111 criterion "Each branch chip displays the region of that branch" and the Chips-per-assigned-branch criterion.
- [R47] Rationale: One chip is shown per branch, so the chip must identify the branch; the region is shown alongside it.
- [R48] Potential impact: The exact visual format (single label, secondary text, or badge) may need rework once design confirms it.
- [R49] Confidence: medium
- [R50] Recommended resolution: Confirm the chip label format with the design owner against Prism chip conventions.

## Notes

- [R51] Never resolve an Open Question silently. In an unattended run, record the chosen assumption and rationale in `specs/<slug>/assumptions.md`; blocking questions must instead hold the feature at needs-clarification.
- [R52] Mark an item complete only after verifying actual implementation code and behavior.
- [R53] **OQ-007 (open)**: "Enterprise access" is not defined in the source (`assumptions-dependencies-open-questions.md`). Do not implement an invented definition. Use the access indicator exposed by the existing session or user-scope data, and hold the story at needs-clarification if that indicator is not present in the API contract or user data.
- [R54] **Open Question (not in Assumptions)**: When an assigned region grants its branches and sites (DDL deviation D-B2), whether the Profile shows one chip per expanded branch, or chips per assigned region, is not stated in AF-111. The story text says "one chip per assigned branch"; do not choose silently. Record the decision in `specs/<slug>/assumptions.md` before implementing, or hold the item.
- [R55] **Open Question (not in Assumptions)**: The route and exact Profile page location are not stated in the source (OQ-004 covers missing routes for some pages). Confirm where the Profile page is mounted before wiring.
- [R56] Partner users (Crossroads partner tenant switching, TM-13) are out of scope for this story; the field reflects the signed-in user's own scope within the resolved tenant.