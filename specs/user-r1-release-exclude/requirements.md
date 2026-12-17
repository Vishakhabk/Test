# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a user, I want the R1 release to exclude conductor, work configuration and gateway configuration entries so that the release contains only its approved content (Feature 10742, US AF-129)

## Functional Acceptance Criteria

- [ ] [R1] The R1 release content contains no entries under `conductor/`
- [ ] [R2] The R1 release content contains no entries under `config/work/`
- [ ] [R3] The R1 release content contains no entries under `config/gateway/`
- [ ] [R4] A release candidate that contains any entry under `conductor/`, `config/work/` or `config/gateway/` is reported as non-compliant
- [ ] [R5] The non-compliance report identifies each offending entry (not only a pass/fail result)
- [ ] [R6] Entries outside `conductor/`, `config/work/` and `config/gateway/` remain in the R1 release and are not removed or altered by the exclusion
- [ ] [R7] A compliant release candidate (no entries under the three excluded locations) is reported as compliant with no offending entries listed
- [ ] [R8] Primary path (compliant candidate), failure path (one or more offending entries) and boundary path (offending entries mixed with allowed entries) each produce the specified outcome
- [ ] [R9] Matching of excluded locations is limited to the three stated locations; `config/` entries outside `config/work/` and `config/gateway/` are not treated as excluded
- [ ] [R10] Excluded-location matching is done on path-segment boundaries, so a sibling path that only shares a name prefix (for example `conductor-notes/`) is not mistaken for `conductor/`

## UI Acceptance Criteria

- [ ] [R11] No UI screen, state or validation message is required by the source for this story; none is implemented beyond what specs.md explicitly requires
- [ ] [R12] If the non-compliance report is surfaced in an existing UI, offending entries are listed in a readable form and follow existing Prism naming and casing rules (sentence case for labels, messages and headings; no trailing colons on labels; errors say how to fix it) per `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
- [ ] [R13] Where a UI is touched, existing design-system and local UI conventions are followed and no new pages or widgets are introduced for this story

## API and Integration Acceptance Criteria

- [ ] [R14] The release content check is implemented as a verification step that can be run against a release candidate; its invocation point (script, pipeline stage or other) is taken from specs.md and not assumed (see Open Question OQ-1)
- [ ] [R15] No new `ci-service` API endpoint is added for this story unless specs.md requires it; existing endpoints (`/session`, `/session/tenants`, `/inventory/summary`) and the contract in `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` remain backward-compatible
- [ ] [R16] The check integrates with the existing delivery tooling (`dev/ci.sh` and the GitLab pipeline in `.gitlab-ci.yml`) following local project conventions, and does not introduce new tooling, hosts or infrastructure components that the source does not state
- [ ] [R17] The check's result is machine-detectable (for example by exit status) so a non-compliant candidate can block or fail the release step; the exact mechanism is not assumed (see Open Question OQ-1)

## Business Logic and Data Acceptance Criteria

- [ ] [R18] The excluded set is exactly: `conductor/`, `config/work/`, `config/gateway/`
- [ ] [R19] The exclusion applies to the R1 release content only and does not change how entries outside the excluded set are produced or packaged
- [ ] [R20] The check inspects release candidate content and does not modify it; the exclusion does not delete, move or rewrite any entry as a side effect of reporting
- [ ] [R21] Edge cases are covered: an empty excluded folder, a nested entry under an excluded location, a release containing entries in all three excluded locations at once, and a release containing no excluded entries
- [ ] [R22] No persistence of new entities or fields is introduced unless specs.md requires it
- [ ] [R23] Content, design and later-release treatment of `conductor/`, `config/work/` and `config/gateway/` entries are NOT implemented (explicitly out of scope per the story)
- [ ] [R24] Behaviour for a release candidate in an unreadable or unresolvable state is not implemented as an assumption; it is held per Open Question OQ-2

## Non-Functional Acceptance Criteria

- [ ] [R25] Golden Repo constraints that apply are respected: the generated work extends existing code and tooling listed in `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` instead of re-planning Built items, and the monolith architecture style is kept
- [ ] [R26] The check and its output handle no secrets, credentials or personal data; fixtures and test data are synthetic only, per `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md` and `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`
- [ ] [R27] The implementation does not introduce an unrelated domain; Cash Intelligence terminology is used only where this feature touches that domain
- [ ] [R28] The check output is deterministic: the same release candidate always yields the same compliance result and the same list of offending entries
- [ ] [R29] Verification steps (tests run through `dev/ci.sh` where applicable) cover the highest-risk behaviour: detection of an offending entry in each of the three excluded locations, the compliant case, and preservation of non-excluded entries
- [ ] [R30] TDD artifacts are not generated for this feature (excluded by feature constraints); verification is limited to the acceptance checks above

## Traceability

- [ ] [R31] Every implemented change maps back to a US AF-129 acceptance criterion (exclusion of `conductor/`, exclusion of `config/work/`, exclusion of `config/gateway/`, non-compliance reporting with offending entries, preservation of non-excluded entries) or to specs.md Functional Requirements, Acceptance Scenarios or Traceability Matrix entries
- [ ] [R32] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R33] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R34] Source References cite the Golden Repo files actually used (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`, `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`, `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`)

## Open Questions (must not be implemented as assumptions)

- [R35] **OQ-1**: Where and when is the R1 release content check run (which release step or pipeline stage), and does a non-compliant result block the release or only report? The source states only that the candidate is "reported as non-compliant"; no enforcement point or output format is defined. Do not invent one.
- [R36] **OQ-2**: What is the defined behaviour when release content cannot be read or enumerated (for example a missing or corrupt candidate)? The source does not state it.
- [R37] **OQ-3**: What is the physical definition of the "R1 release" and its entries (repository paths, packaged artifact, or manifest), and relative to what root are `conductor/`, `config/work/` and `config/gateway/` resolved? The Golden Repo references selected for this feature do not define them.

## Assumptions

- [R38] (none)

## Notes

- [R39] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R40] Mark an item complete only after verifying actual implementation code and behavior.