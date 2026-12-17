# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a user, I want customer- and product-specific facts to trace to a source registered in the project source index so that generated content can be verified (Feature 10758, US AF-145)
**Architecture**: Monolith (user-selected). TDD artifacts are excluded.
**Golden Repo anchor**: `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`, principle 1 ("Customer- and product-specific facts must trace to a registered source in the project's `source-index.md`") and principle 2 ("Unknowns remain *Open Question*; they are never silently promoted to requirements").

## Functional Acceptance Criteria

- [ ] [R1] Each customer-specific fact in project content references a source that is registered in the project's `source-index.md` (AF-145 AC1)
- [ ] [R2] Each product-specific fact in project content references a source that is registered in the project's `source-index.md` (AF-145 AC2)
- [ ] [R3] A customer- or product-specific fact whose source is not registered in the source index is flagged as untraceable (AF-145 AC3)
- [ ] [R4] A flagged untraceable fact is not accepted as established and is not presented as verified content
- [ ] [R5] A fact whose source is registered in the source index is accepted as traceable and is not flagged
- [ ] [R6] Customer-specific facts and product-specific facts are both covered by the traceability check, with no fact category skipped
- [ ] [R7] The check resolves a fact's source by its registered identifier or path in `source-index.md`, as the Golden Repo charter describes, so generated content can be verified
- [ ] [R8] Archiving deprecated documents and labelling document bodies by status are NOT implemented under this feature (explicitly out of scope; covered by separate items)
- [ ] [R9] Primary path (all facts registered), alternate path (some facts unregistered), and failure path (source index missing or unreadable) are each covered

## UI Acceptance Criteria

- [ ] [R10] Any surface that shows a flagged untraceable fact visibly distinguishes it from an established fact, and the distinction is not conveyed by colour alone
- [ ] [R11] The untraceable indicator is exposed to assistive technology through a text equivalent or accessible name
- [ ] [R12] If any UI is added, labels, buttons, messages and headings use sentence case and numerals for counts, per `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
- [ ] [R13] Any untraceable-fact message says how to fix it (for example, register the source in the project's source index) rather than only stating "Invalid"
- [ ] [R14] Any fixture or sample fact shown in the UI or in documentation is fictional and contains no end-customer personal data
- [ ] [R15] Existing Prism design-system and local UI conventions are followed for any new component; no new screen is created unless a source requires it. The source does not specify a screen (see Open Questions)

## API and Integration Acceptance Criteria

- [ ] [R16] The traceability check reads the project's `source-index.md` as the registry of valid sources, and no second registry is introduced
- [ ] [R17] Source-index parsing handles a missing, empty or malformed `source-index.md` with a defined, non-silent outcome (see Open Questions for the outcome)
- [ ] [R18] No new HTTP endpoint, request or response schema, or external integration is implemented unless the source defines it; any such detail not stated in the source is marked Validate or left as an Open Question
- [ ] [R19] The existing `ci-service` API contract (`cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`) remains backward-compatible
- [ ] [R20] The check runs inside the monolith without introducing a separate service or deployment unit

## Business Logic and Data Acceptance Criteria

- [ ] [R21] A fact is classified as traceable only if its cited source is registered in `source-index.md`; otherwise it is classified as untraceable
- [ ] [R22] The traceable-or-untraceable outcome is deterministic: the same content and the same source index always give the same result
- [ ] [R23] An untraceable fact is never promoted to an established requirement, consistent with Golden Repo charter principle 2
- [ ] [R24] A fact with no cited source at all is treated as untraceable
- [ ] [R25] A fact citing a source that is not in the index (for example, a typo in the identifier) is treated as untraceable
- [ ] [R26] The check output identifies each untraceable fact and the content location it came from, so it can be corrected
- [ ] [R27] Persistence of check results, if any, is implemented only where the source requires it; otherwise the check is computed on demand (see Open Questions)
- [ ] [R28] Error handling covers an unreadable source index, duplicate source identifiers, and content with zero facts

## Non-Functional Acceptance Criteria

- [ ] [R29] Verification does not read, log or store secrets, credentials, uncontrolled production data or personal data, per Golden Repo charter principle 4
- [ ] [R30] Logs for this check carry no end-customer personal data and no email addresses or tokens, consistent with `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
- [ ] [R31] If an untraceable-fact determination is written to the audit log, it uses the existing append-only audit mechanism and does not bypass its triggers or hash chain
- [ ] [R32] Golden Repo terminology (source index, registered source, Open Question) is used consistently; no unrelated Cash Intelligence domain concepts (devices, thresholds, EOD, rules) are pulled into this feature
- [ ] [R33] The implementation does not introduce an unrelated domain
- [ ] [R34] Source-index lookup performance stays acceptable for the project's source index size; no performance target is stated in the source (see Open Questions)
- [ ] [R35] Verification steps cover the highest-risk behaviour: (a) registered fact accepted, (b) unregistered customer fact flagged, (c) unregistered product fact flagged, (d) flagged fact not accepted as established, (e) missing or unreadable index handled
- [ ] [R36] No TDD test artifacts are generated, per the feature constraints; verification is by the checks above

## Traceability

- [ ] [R37] Every implemented change maps back to the AF-145 acceptance criteria or to Golden Repo charter principles 1 and 2
- [ ] [R38] Source References cite `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md` as the grounding source for this feature
- [ ] [R39] `prism-naming-and-casing.md` and `audit-and-security.md` are cited only where the corresponding UI or logging behaviour is implemented
- [ ] [R40] Every non-blocking Open Question that was implemented has a recorded decision and one-line rationale in `specs/<slug>/assumptions.md` (no Open Question is silently assumed)
- [ ] [R41] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Open Questions (carried forward unanswered; do not implement as assumptions)

- [ ] [R42] OQ-1: Where the fact-to-source check runs and what triggers it (generation time, review time, or on demand) is not stated in the source; do not invent a trigger
- [ ] [R43] OQ-2: How a fact references its source (inline citation format, field, or identifier scheme) is not stated; the Golden Repo mentions `source_refs` and `SRC-*` identifiers in artifact metadata, but the source does not confirm that this is the mechanism for this feature
- [ ] [R44] OQ-3: What "flagged" means concretely (marker text, report entry, blocking behaviour) is not stated; do not invent a format
- [ ] [R45] OQ-4: The required behaviour when `source-index.md` is missing, empty or unreadable is not stated; do not implement a fail-open or fail-closed rule without a decision
- [ ] [R46] OQ-5: Whether a user interface for viewing flagged facts is required is not stated in the user story
- [ ] [R47] OQ-6: Whether check results must be persisted or audited, and for how long, is not stated
- [ ] [R48] OQ-7: How facts are identified within free-form content (detection rules for what counts as a "customer-specific" or "product-specific" fact) is not stated; do not invent a classifier
- [ ] [R49] OQ-8: Whether a registered source must also be approved or current (not just present in the index) is not stated; AF-145 requires only registration

## Assumptions

- [R50] (none)

## Notes

- [R51] Never resolve an Open Question silently. In an unattended run, record the chosen assumption and rationale in `specs/<slug>/assumptions.md`; blocking questions must instead hold the feature at needs-clarification.
- [R52] Mark an item complete only after verifying actual implementation code and behaviour.
- [R53] Out of scope for this feature: archiving deprecated documents and labelling document bodies by status (separate items), product delivery timelines, and TDD test artifacts.