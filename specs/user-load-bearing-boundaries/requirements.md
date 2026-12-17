# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a user, I want load-bearing boundaries, controls and errors to use strong, interactive or tone borders so that I can always perceive them (Feature 10764; User Story AF-151)

## Functional Acceptance Criteria

- [ ] [R1] The subtle neutral and default neutral border tokens are used only on decorative separators in the Cash Intelligence micro-frontend (`frontend/`)
- [ ] [R2] Every control whose boundary is its only visual cue (inputs, selects, date pickers, period pills, device-type selectors, breadcrumb dropdown pickers, checkboxes, switches) uses the strong neutral, interactive neutral, or a tone border, never the subtle or default neutral token
- [ ] [R3] Every field in an error state shows a tone border, and the error indication does not depend on a subtle or default neutral border
- [ ] [R4] Every container boundary that carries meaning (for example cards, summary cards, dialogs, and tables whose edges delimit content) uses the strong neutral, interactive neutral, or a tone border
- [ ] [R5] Decorative neutral borders are never the only signal of a boundary, control, or error anywhere in the implemented screens
- [ ] [R6] Removing every subtle and default neutral border from a screen (verified per screen: Home view and the pages implemented so far) leaves each control, boundary, and error still identifiable

## UI Acceptance Criteria

- [ ] [R7] All border colours are referenced through Prism border tokens (`border/{family}/{role}[-{state}]`, per `global/03-engineering-architecture/prism-naming-and-casing.md`), with no raw hex or hard-coded colour values
- [ ] [R8] Tone borders for error, warning, and similar states use the Prism tone-family border tokens, not a neutral token
- [ ] [R9] Interactive controls use the interactive neutral border token for their rest state, and the interactive border token states follow existing Prism conventions (hover, focus, disabled)
- [ ] [R10] Prism components (Field, Select, dialogs, table, cards) are used with their built-in border semantics, and local overrides do not downgrade a meaningful border to a subtle or default neutral token
- [ ] [R11] The existing vendored Prism copy and local UI conventions are followed, and no new border tokens are invented; if a required token does not exist in the vendored Prism copy, record it as a gap rather than creating one
- [ ] [R12] Error messages shown with an error-state field follow the casing and error-message rules of `prism-naming-and-casing.md` (sentence case, say how to fix it)
- [ ] [R13] The decorative-versus-meaningful classification of every border on the Home view and any implemented page is recorded (inline code comment, story note, or PR description), so reviewers can check it
- [ ] [R14] Prism is treated as an authoring target: no conformance claim to WCAG or any law or regulation is made in the UI, docs, or release notes for this feature (out of scope per the user story)

## API and Integration Acceptance Criteria

- [ ] [R15] No API contract change is made for this feature; `ci-service` endpoints and the contract at `cash-intelligence/architecture/ci-service-api.openapi.yaml` remain unchanged
- [ ] [R16] No ingestion, connector, or database change is made for this feature
- [ ] [R17] Any server-rendered or exported HTML that carries borders (for example the printable, Kinective-branded audit report of `REQ-CI-HEOD-007`) follows the same border rule where it applies; whether it applies to printed output is an Open Question (see Notes)

## Business Logic and Data Acceptance Criteria

- [ ] [R18] No business rule, threshold, calculation, or state-transition change is introduced; this feature is presentation-only
- [ ] [R19] Error and breach/alert states already defined by the product (for example rule breaches, validation errors, device-down indications) are rendered with tone borders where they appear as bordered elements, without changing the underlying state logic
- [ ] [R20] Role and scope behaviour (Admin, User, Service Provider; fail-closed scope per `automation-cash-intelligence/01-business-product/personas-and-roles.md`) is unchanged by the border changes
- [ ] [R21] No staff or end-customer personal data is added to fixtures, screenshots, or examples used to verify this feature

## Non-Functional Acceptance Criteria

- [ ] [R22] Border token usage is verified across all interactive states (rest, hover, focus, error, disabled) for each control type used in the implemented screens
- [ ] [R23] A verification step (automated test, lint rule, or documented manual check) confirms that subtle and default neutral border tokens appear only on elements classified as decorative separators
- [ ] [R24] A verification step simulates removal of all subtle and default neutral borders per screen and confirms controls, boundaries, and errors remain identifiable (for example a Playwright check or a documented visual check in `dev/ci.sh e2e`)
- [ ] [R25] Existing frontend unit tests (Vitest) and end-to-end tests (Playwright: dev sign-in and Home) continue to pass (`dev/ci.sh test-frontend`, `dev/ci.sh e2e`)
- [ ] [R26] Verification uses only synthetic data from the harness seed sets and the dev sign-in (`dev/ci.sh ui-open`), with no production, bank, or personal data
- [ ] [R27] Golden Repo constraints are respected: the implementation extends the existing `frontend/` skeleton and Prism copy (`delivery/code-repo-baseline.md`) rather than planning or rebuilding it, and no unrelated domain (for example forecasting, ingestion, or tenancy design) is introduced
- [ ] [R28] Any new temporary measure introduced to apply this change (for example a local Prism token override) is recorded in the code repository's `TEMPORARY-MEASURES.md` with its exit condition

## Traceability

- [ ] [R29] Every implemented change maps back to a specs.md Functional Requirement, Acceptance Scenario, or Traceability Matrix entry for AF-151
- [ ] [R30] Each of the six AF-151 acceptance criteria maps to at least one observable behaviour or verification step above
- [ ] [R31] Every non-blocking Open Question that was implemented has a recorded decision plus a one-line rationale in `specs/<slug>/assumptions.md` (no Open Question is silently assumed)
- [ ] [R32] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R33] Source References cite the Golden Repo files actually used: `global/03-engineering-architecture/prism-naming-and-casing.md`, `automation-cash-intelligence/05-delivery/code-repo-baseline.md`, `automation-cash-intelligence/05-delivery/harness/harness-intent.md`, `automation-cash-intelligence/01-business-product/personas-and-roles.md`, `repo-manifest.yaml`

## Assumptions

### ASM-1
- [R34] Statement: The set of screens in scope is the micro-frontend as currently built (Home view with the current cash summary card and the not-found route) plus any page implemented while this feature is open; the pages not yet built (the other page-and-widget catalog entries) must follow the rule when they are built.
- [R35] Source: `automation-cash-intelligence/05-delivery/code-repo-baseline.md` (frontend state: Home view built, other pages not started); `cash-intelligence/domain/page-and-widget-catalog.md`
- [R36] Rationale: The user story is not tied to one page, and the baseline shows most pages do not yet exist, so the rule is applied to what exists and carried forward as a convention.
- [R37] Potential impact: If the intent is a retrofit of all catalog pages at once, scope and effort are larger and the checklist would need per-page items.
- [R38] Confidence: medium
- [R39] Recommended resolution: Product Owner confirms whether AF-151 applies only to implemented screens or also becomes a standing acceptance condition for every page story.

### ASM-2
- [R40] Statement: Verification may be satisfied by a combination of an automated check and a documented per-screen manual check, because the source defines no specific test mechanism.
- [R41] Source: AF-151 acceptance criteria (last criterion, "Removing every subtle and default neutral border…"); `harness-intent.md` (Playwright lane exists)
- [R42] Rationale: The acceptance criteria are observable but name no tooling; the existing harness offers Vitest and Playwright lanes that can host such a check.
- [R43] Potential impact: A purely manual check may be less repeatable and could regress silently.
- [R44] Confidence: medium
- [R45] Recommended resolution: Tech Lead decides whether to add a Playwright or lint-level guard.

## Notes

- [R46] Open Question (not implemented as an assumption): whether printed or exported output (for example the audit report of `REQ-CI-HEOD-007`) is in scope for the border rule. The user story is silent on exports. Do not apply or exclude it without a Product Owner decision.
- [R47] Open Question (not implemented as an assumption): the exact Prism token names for "subtle neutral", "default neutral", "strong neutral", "interactive neutral", and the tone borders in the vendored Prism copy are not stated in the source context beyond the `border/{family}/{role}` pattern. Confirm the names against the vendored Prism copy before use; do not invent token names.
- [R48] Never resolve an Open Question silently. In an unattended run, record the chosen assumption and rationale in `specs/<slug>/assumptions.md`; blocking questions must instead hold the feature at needs-clarification.
- [R49] Mark an item complete only after verifying actual implementation code and behavior.