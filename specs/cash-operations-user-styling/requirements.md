# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a cash operations user, I want styling outside Prism reported as a defect so that deviations from the design system are corrected (Feature 10777 / US AF-164)

## Functional Acceptance Criteria

- [ ] [R1] When a Cash Intelligence screen contains styling that is not from Prism components or `--prism-*` tokens, a defect is raised for that screen
- [ ] [R2] Each raised defect identifies the screen and the specific element carrying the non-Prism styling
- [ ] [R3] A screen that uses only Prism components and `--prism-*` tokens produces no styling defect
- [ ] [R4] Non-Prism styling found during specification review or build review is raised as a defect (both detection points are covered)
- [ ] [R5] Each defect is recorded and tracked to resolution (a raised defect remains open until the non-Prism styling is corrected)
- [ ] [R6] The check is applied to every Cash Intelligence screen in the page and widget catalog (Dashboard, Current Inventory, Historic EOD Inventory, ATM Cash Replenish History, Cash Order Management, Overstock Analysis, TCR Device Health, ATM Usage, TCR Usage Health, Branch Cash Positioning, Settings, Profile) where the screen has been built
- [ ] [R7] Primary path (non-Prism styling found, defect raised), alternate path (Prism-only screen, no defect) and a multi-element path (several non-Prism elements on one screen) behave as stated in the Acceptance Criteria
- [ ] [R8] Mechanism for detection and defect raising (automated lint or scan, manual review checklist, or both) is not implemented as an assumption; see Open Question below

## UI Acceptance Criteria

- [ ] [R9] All Cash Intelligence screens use Prism components and `--prism-*` tokens for colour, spacing, typography and other visual styling
- [ ] [R10] The frontend uses the vendored Prism copy in `frontend/` (React 19 web component `kbop-cash-intelligence`) rather than introducing a parallel style system
- [ ] [R11] No hard-coded colour, spacing, radius, font or shadow values replace a `--prism-*` token on any screen element
- [ ] [R12] Prism naming and casing conventions are followed: component names in Title Case; labels, headings, buttons, messages and tooltips in sentence case; no trailing colons on form labels
- [ ] [R13] Defect text that names the screen and element uses the screen names and routes from the page and widget catalog (for example "TCR/TCD Maintenance Status" at `/health`)
- [ ] [R14] Existing Prism design-system and local UI conventions are followed in any UI built for defect reporting; any such UI itself uses only Prism components and tokens

## API and Integration Acceptance Criteria

- [ ] [R15] The source specifies no API, endpoint, or integration for styling defects; none is implemented beyond what the chosen defect-tracking mechanism requires (Validate)
- [ ] [R16] Where is the defect raised (the project's work-item tracker, the code repository's pipeline, or a CI-product feature) is not implemented as an assumption; see Open Question below
- [ ] [R17] No change is made to the `ci-service` API contract (`ci-service-api.openapi.yaml`) unless an Open Question is resolved to require it, and then only backward-compatibly
- [ ] [R18] If any check runs in the pipeline, it runs through `dev/ci.sh` and the GitLab pipeline lanes already defined for the code repository, and fails or reports in line with the pipeline's existing conventions

## Business Logic and Data Acceptance Criteria

- [ ] [R19] Rule is implemented as stated: styling is conformant only if it comes from Prism components or `--prism-*` tokens; anything else is non-conformant
- [ ] [R20] The determination of conformance is evaluated per screen and per element, so a defect always carries both identifiers
- [ ] [R21] A screen with zero non-conformant elements yields zero defects (no spurious or placeholder defect)
- [ ] [R22] The same non-Prism element on the same screen does not generate duplicate open defects across repeated reviews or runs (behaviour for repeat detection is not specified in the source; see Open Question below)
- [ ] [R23] The defect record carries no personal or end-customer data; synthetic or invented names only in any examples, fixtures or test data
- [ ] [R24] Defect state and resolution tracking follow the work-item tracker's existing lifecycle; no new lifecycle states are invented

## Non-Functional Acceptance Criteria

- [ ] [R25] Golden Repo terminology is used: "Prism", "`--prism-*` tokens", "Cash Intelligence", screen names per the page and widget catalog, and the "cash operations user" actor wording from the user story
- [ ] [R26] The implementation does not introduce an unrelated domain (no business-feature, ingestion, or data-platform behaviour is added by this feature)
- [ ] [R27] Any check or report added is scoped to the Cash Intelligence frontend and its specification/build review points; it does not alter Crossroads or Prism repositories
- [ ] [R28] No secrets, credentials or production data appear in any fixture, report or defect text
- [ ] [R29] Verification covers the highest-risk behaviour: (1) a screen with injected non-Prism styling raises a defect identifying screen and element, (2) a Prism-only screen raises none, (3) raised defects persist until resolved
- [ ] [R30] Tests or verification steps use the harness-defined lanes where automated (unit via `dev/ci.sh test-unit` / `test-frontend`, browser via `dev/ci.sh e2e`) and synthetic data only

## Traceability

- [ ] [R31] Every implemented change maps back to specs.md Functional Requirements, Acceptance Scenarios, or Traceability Matrix entries for US AF-164
- [ ] [R32] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R33] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R34] Source References are cited for the Golden Repo files actually used: `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`, `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`, `cash-intelligence-golden-repo/repo-manifest.yaml`

## Open Questions (must not be implemented as assumptions)

- [ ] [R35] **OQ-A (blocking for the detection mechanism)**: How is non-Prism styling detected: automated static check, visual/manual review, or both? The source says only that it is "found during specification review or build review". Do not choose a mechanism without an answer.
- [ ] [R36] **OQ-B (blocking for the defect location)**: Where are defects raised and tracked (which tracker, project, work-item type)? The source does not name it. Do not hard-code a tracker or create a tracker integration without an answer.
- [ ] [R37] **OQ-C (non-blocking)**: What severity, priority or ownership does a styling defect carry, and who is accountable for resolution? Not stated in the source.
- [ ] [R38] **OQ-D (non-blocking)**: How are repeat detections of the same non-Prism element de-duplicated against an already open defect? Not stated in the source.
- [ ] [R39] **OQ-E (non-blocking)**: Does the Prism UI context pack (`astra.yaml` `prism_ui_context_pack`, "no selection page yet" per the repo manifest) define an authoritative list of permitted components and tokens for the check? Until it does, the permitted set is the Prism 2.0 repository as vendored in `frontend/`.

## Assumptions

- [R40] (none)

## Notes

- [R41] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R42] Mark an item complete only after verifying actual implementation code and behavior.
- [R43] The frontend currently holds only a skeleton (Home view and routes); screens not yet built cannot be checked until they exist, so the check applies to each screen as it is built (see `code-repo-baseline.md`).