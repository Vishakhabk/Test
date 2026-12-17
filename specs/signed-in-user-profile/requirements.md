# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a signed-in user, I want the Profile page to find my account by my email address so that I see my own details regardless of email capitalisation (Feature 10721; User Story AF-108)

## Functional Acceptance Criteria

- [ ] [R1] The Profile page identifies the signed-in user from the email address of the signed-in session and displays the details of the user whose stored email equals that address
- [ ] [R2] The lookup is case-insensitive: a stored email and a signed-in email that differ only in letter case (for example `User@Bank.com` and `user@bank.com`) resolve to the same user
- [ ] [R3] When no user matches the signed-in email address, the Profile page displays the empty state with the exact text `No profile information available`
- [ ] [R4] While the empty state is shown, the Profile page does not display the avatar, name, role chip or any detail field
- [ ] [R5] Primary path (exact-case match), alternate path (case-differing match) and failure path (no match) each have observable behaviour in the running application
- [ ] [R6] The Profile page remains read-only; no profile editing is introduced (editing is out of scope)

## UI Acceptance Criteria

- [ ] [R7] The matched-user view shows the user's avatar initials, name, role and detail fields as described in the Golden Repo personas file (email, phone, role, Branches/Sites), without adding fields the source does not name
- [ ] [R8] The empty state replaces all profile content (avatar, name, role chip, detail fields) rather than rendering alongside it
- [ ] [R9] The empty-state text is sentence case with no terminal period, per `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
- [ ] [R10] The empty-state text matches the acceptance criterion exactly, with no capitalisation or wording variation
- [ ] [R11] The page uses the Prism design system and existing local UI conventions (micro-frontend on the vendored Prism copy), with no custom components that duplicate Prism ones
- [ ] [R12] Accessibility and responsive behaviour follow existing Prism and local page conventions; the empty-state message is exposed to assistive technology

## API and Integration Acceptance Criteria

- [ ] [R13] The signed-in email address used for the lookup comes from the validated session or token claims, not from client-supplied input such as a query string or request body
- [ ] [R14] The user lookup runs against the stored user email in the tenant's own database (`acc.app_user`) and is scoped to the caller's tenant; a match in another tenant is never returned
- [ ] [R15] The lookup does not introduce a new endpoint, host or schema unless one is confirmed against `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`; the existing `/session` behaviour is not broken
- [ ] [R16] No match returns the page's empty state, not an error response that exposes internals
- [ ] [R17] Existing API contracts remain backward-compatible; no breaking change is made
- [ ] [R18] The Open Question on how the Profile page obtains its data is not implemented as an assumption (see Open Questions in Notes)

## Business Logic and Data Acceptance Criteria

- [ ] [R19] Email comparison is case-insensitive between the signed-in email and the stored email, as stated in `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` ("email, used for sign-in lookup, case-insensitive")
- [ ] [R20] Comparison considers letter case only; no other normalisation (trimming, plus-addressing, domain rewriting) is applied beyond what the source states
- [ ] [R21] When more than one stored user matches the signed-in email, behaviour follows a recorded decision (see Open Questions in Notes); no arbitrary row is silently chosen
- [ ] [R22] Persistence is unchanged: no new entities or fields are added, and no stored emails are rewritten or lowercased as part of this feature
- [ ] [R23] The lookup uses indexed access consistent with the existing physical design, so case-insensitive matching does not force a full table scan (verify against the collation and index on the stored email column)

## Non-Functional Acceptance Criteria

- [ ] [R24] Staff personal data (email, name, phone) is not written to logs; logs carry the KBOP user id and correlation id only, per `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
- [ ] [R25] Scope is fail-closed: a user with no matching record sees no profile data
- [ ] [R26] The Profile page exposes only the signed-in user's own details and never another user's, including when emails differ only by case
- [ ] [R27] Golden Repo terminology (Admin, User, Service Provider; Branches/Sites; enterprise access) is used where the Profile page touches it, and the implementation introduces no unrelated domain concepts
- [ ] [R28] Verification covers the highest-risk behaviour: case-insensitive match, no-match empty state, absence of profile content in the empty state, and tenant isolation of the lookup

## Traceability

- [ ] [R29] Every implemented change maps back to an AF-108 acceptance criterion or the feature description
- [ ] [R30] Each of the four acceptance criteria has at least one verification (automated test or documented manual check) that traces to it
- [ ] [R31] Every non-blocking Open Question that was implemented has a recorded decision plus a one-line rationale in `specs/<slug>/assumptions.md` (no Open Question is silently assumed)
- [ ] [R32] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Assumptions

### ASM-1
- [R33] Statement: Case-insensitive matching considers letter case only, with no trimming or other normalisation of the email address.
- [R34] Source: AF-108 acceptance criteria; `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- [R35] Rationale: The source says the lookup ignores letter case and names no other normalisation.
- [R36] Potential impact: Addresses with stray whitespace or alias forms would not match and would show the empty state.
- [R37] Confidence: medium
- [R38] Recommended resolution: Confirm with the product owner whether any further normalisation is wanted.

### ASM-2
- [R39] Statement: The matched-user view shows the fields the Golden Repo lists for a user (avatar initials, name, role, email, phone, Branches/Sites) and no additional fields.
- [R40] Source: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- [R41] Rationale: The story names avatar, name, role chip and detail fields without enumerating them, so the persona definition is the closest source.
- [R42] Potential impact: A field may be missing from or extra on the page relative to the intended design.
- [R43] Confidence: medium
- [R44] Recommended resolution: Confirm the field list against the Profile page design or prototype.

## Notes

- [R45] Never resolve an Open Question silently. In an unattended run, record the chosen assumption plus rationale in `specs/<slug>/assumptions.md`; blocking questions must instead hold the feature at needs-clarification.
- [R46] Mark an item complete only after verifying actual implementation code and behaviour.
- [R47] Open Questions (referenced, not assumed, not listed under Assumptions):
  - Duplicate stored emails: the source does not state what the page shows when more than one user matches the signed-in email. This must not be implemented as an assumption; record a decision first.
  - Data source for the Profile page: the source does not state which endpoint or query supplies Profile data, and the contract in `ci-service-api.openapi.yaml` was truncated in the provided context. Exact endpoints and schemas must be marked Validate or resolved before implementation.
  - Definition of "enterprise access" (OQ-007 in the Golden Repo) affects the "All branches / sites" display and is unresolved; do not infer it.
- [R48] Sources used: `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`, `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`, `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`, `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`.