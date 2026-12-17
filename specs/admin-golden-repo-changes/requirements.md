# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As an admin, I want Golden Repo changes controlled through provider-side permissions, branch protection, required pull requests and CODEOWNERS so that only reviewed changes reach the files that generation flows rely on (Feature 10781; User Story AF-168)

## Functional Acceptance Criteria

- [ ] [R1] Repository permissions on the provider restrict write access to the Golden Repo to named, authorised users or groups, and the named list is recorded as provider configuration, not as Astra configuration
- [ ] [R2] The protected branch (the branch Astra selects Golden Repo files from) rejects direct pushes, verified by an attempted direct push being refused on the provider
- [ ] [R3] Changes reach the protected branch only through a pull request, verified by merging a change through a pull request and confirming no other path exists
- [ ] [R4] A pull request that touches a path with a CODEOWNERS entry requires review by the listed code owner before it can be merged, verified by attempting a merge without that review
- [ ] [R5] The CODEOWNERS definition covers the Golden Repo paths that generation flows select from, including those named in `cash-intelligence-golden-repo/astra.yaml` and the pack paths in `cash-intelligence-golden-repo/docs/minimum-brd-context-pack.md`
- [ ] [R6] Astra contains no function that creates, changes or bypasses these provider-side controls, verified by reviewing the Astra codebase and its integration with the repository provider for any such operation
- [ ] [R7] The controls are verified on the provider (provider settings or provider API read-back), not inferred from Astra behaviour
- [ ] [R8] Primary path (reviewed change merged via pull request), alternate path (code owner requests changes, then approves), and failure paths (direct push refused, merge without code-owner review refused, write attempt by an unauthorised user refused) are each exercised and observed

## UI Acceptance Criteria

- [ ] [R9] No Astra screen, control, page or setting is added that creates, edits, disables or bypasses provider-side permissions, branch protection, pull request requirements or CODEOWNERS (the source places enforcement UI out of scope)
- [ ] [R10] Any existing Astra Golden Repo file-selection UI continues to read from the protected branch and is not given a write or override path to the repository
- [ ] [R11] The provider-side configuration is visible and reviewable in the repository provider's own settings by an authorised admin
- [ ] [R12] Not applicable to this feature: Prism UI components, naming/casing conventions (`global/03-engineering-architecture/prism-naming-and-casing.md`) and Cash Intelligence widget or page behaviour. Do not introduce them

## API and Integration Acceptance Criteria

- [ ] [R13] Astra's repository-provider integration only reads Golden Repo content from the protected branch for file selection and vectorisation, and exposes no operation that writes to the repository or alters its protection settings
- [ ] [R14] The provider credential used by Astra for the Golden Repo has the minimum access it needs and cannot push to the protected branch or change branch protection, permissions or CODEOWNERS
- [ ] [R15] The repository provider's own enforcement is the sole mechanism for permissions, branch protection, required pull requests and CODEOWNERS review; Astra neither enforces nor replaces it
- [ ] [R16] Existing Golden Repo path references selected in Astra remain stable (`cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`: "Paths stay stable once selected in Astra"), and no change to the CODEOWNERS or branch rules renames or moves them
- [ ] [R17] The Cash Intelligence code repository named in `cash-intelligence-golden-repo/repo-manifest.yaml` is a separate system and is not required to carry these controls by this feature unless a source states it. See Open Question OQ-1 in Notes
- [ ] [R18] No existing Astra API, contract or generation flow is altered in a backward-incompatible way

## Business Logic and Data Acceptance Criteria

- [ ] [R19] Every change to the Golden Repo is governed by provider-enforced controls, so that only reviewed changes reach the files generation flows rely on
- [ ] [R20] Golden Repo charter principles are upheld by the controlled change path: content is `draft` until an accountable owner approves it, unknowns remain Open Questions, and secrets, credentials and personal data are prohibited (`cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`)
- [ ] [R21] CODEOWNERS entries assign accountable reviewers by owner role or named group, consistent with `owner_role` values in Golden Repo artifact metadata (for example Golden Repo Administrator, Cash Intelligence architecture owner)
- [ ] [R22] Reviewer-required paths include approved-design material, whose change process is itself a reviewed change (an approved-design spec that needs something different is a change to the architecture files first, per the architecture banner and GOV-CI-004)
- [ ] [R23] Legal-review-flagged files (audit, security, staff personal data, retention, tenant isolation) have their review ownership decision recorded rather than assumed. See Open Question OQ-2 in Notes
- [ ] [R24] No data entities, fields, database tables or Astra-side persistence are introduced for storing or mirroring these controls
- [ ] [R25] Failure and edge cases are covered: pull request touching several owned paths needs every owner's review, a path with no CODEOWNERS entry, an emergency change, and a CODEOWNERS file that is itself modified. See Open Questions OQ-3 and OQ-4 in Notes

## Non-Functional Acceptance Criteria

- [ ] [R26] Security: the provider-side controls cannot be bypassed by Astra, by Astra's service credentials or by any Astra-initiated write; this is verified on the provider
- [ ] [R27] Security: no secrets, tokens or credentials are committed to the Golden Repo as part of setting up or documenting these controls (charter principle 4)
- [ ] [R28] Reliability: when the provider is unavailable or a control cannot be verified, Astra generation flows are not changed to skip or weaken review; they keep reading the last protected-branch content
- [ ] [R29] Observability: the provider's own audit trail (pull request history, review approvals, protected-branch rejections) is the record of who changed what and who approved it; Astra does not add a parallel change-control audit
- [ ] [R30] Golden Repo terminology, entities, workflows, business rules and constraints are applied only where this feature touches that domain; the feature is about repository governance, so Cash Intelligence thresholds, widgets, device rules and architecture sections are not pulled into the implementation
- [ ] [R31] The implementation does not introduce an unrelated domain (for example Cash Intelligence dashboard behaviour, ingestion, tenancy or audit-log schema)
- [ ] [R32] Verification steps cover the highest-risk behaviour: direct push to the protected branch is refused, merge without required code-owner review is refused, unauthorised write is refused, and Astra has no code path that changes these controls
- [ ] [R33] The architecture style is respected as a monolith: no new service, queue or component is added for this feature

## Traceability

- [ ] [R34] Every implemented change maps back to AF-168 acceptance criteria and to the Key Functionality items (provider-side permissions, branch protection, required pull requests, CODEOWNERS)
- [ ] [R35] Each acceptance criterion of AF-168 has at least one recorded verification (provider screenshot or API read-back, or a refused-action log) tied to its criterion
- [ ] [R36] Source references used are cited: `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`, `cash-intelligence-golden-repo/repo-manifest.yaml`, `cash-intelligence-golden-repo/astra.yaml`, `cash-intelligence-golden-repo/docs/minimum-brd-context-pack.md`
- [ ] [R37] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R38] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Assumptions

### ASM-1
- [R39] Statement: Verification of the provider-side controls is performed by reading the provider's settings or API and by attempting the refused actions (direct push, unreviewed merge, unauthorised write), because the story requires the controls to be "verified on the provider" without stating a method.
- [R40] Source: AF-168 acceptance criterion 5 ("the controls are verified on the provider")
- [R41] Rationale: The story requires verification on the provider but does not name the mechanism; observable refusals plus settings read-back are the least inventive way to satisfy it.
- [R42] Potential impact: A different required verification method (for example a scheduled automated compliance check) would add work not covered here.
- [R43] Confidence: medium
- [R44] Recommended resolution: Confirm the expected verification method and frequency with the admin owner.

### ASM-2
- [R45] Statement: The "protected branch" is the single branch from which Astra selects Golden Repo files, as described in the Key Functionality ("the branch that Astra selects files from").
- [R46] Source: AF-168 Key Functionality, bullet 2
- [R47] Rationale: The story states branch protection applies to the branch Astra selects from but does not name it; treating it as one branch is the narrowest reading.
- [R48] Potential impact: If Astra can select from several branches, each would need the same protection.
- [R49] Confidence: medium
- [R50] Recommended resolution: Confirm the branch name(s) Astra reads and apply protection to each.

## Notes

- [R51] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R52] Mark an item complete only after verifying actual implementation code and behavior.
- [R53] This feature is provider-side configuration plus verification. The only Astra-side obligation is that Astra contains no function that creates, changes or bypasses these controls; do not build change-control enforcement inside Astra (out of scope per the story).
- [R54] **OQ-1 (non-blocking)**: Does the same control set also apply to the separate Cash Intelligence code repository, or only to the Golden Repo? The story names only the Golden Repo. Not implemented for the code repository.
- [R55] **OQ-2 (non-blocking)**: Who are the named code owners per Golden Repo path (including the Legal-review-flagged files)? The Golden Repo records `owner_role` values and "TBC" for several owners, so no named individuals or groups are stated. CODEOWNERS entries must not be populated with invented owners.
- [R56] **OQ-3 (non-blocking)**: Is an emergency or break-glass change path permitted on the Golden Repo, and if so who may use it? The story states no exception; none is to be implemented in Astra.
- [R57] **OQ-4 (non-blocking)**: Does the CODEOWNERS file itself require code-owner review, and which paths are left without an owner? Not stated in the story.
- [R58] **OQ-5 (non-blocking)**: Which repository provider hosts the Golden Repo and what are its exact feature names and limits for these controls? The source says "the repository provider" without naming it; provider-specific settings must be marked Validate and not assumed.