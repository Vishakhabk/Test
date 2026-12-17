# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a user, I want a generation flow to run only after its Golden Repo files are verified as selected and vectorised so that generated output is grounded in the intended repository content (Feature 10782, US AF-169)

## Functional Acceptance Criteria

- [ ] [R1] A readiness check runs before every generation flow run and is invoked on every start path of the flow (no flow run bypasses it)
- [ ] [R2] The readiness check verifies that Golden Repo files are selected for the flow
- [ ] [R3] The readiness check verifies that the selected Golden Repo files are vectorised
- [ ] [R4] A flow with selected and vectorised Golden Repo files starts normally, with no change to the existing flow behaviour
- [ ] [R5] A flow with no Golden Repo files selected does not run, and the user is told that file selection is missing
- [ ] [R6] A flow whose selected files are not yet vectorised does not run, and the user is told that vectorisation is incomplete
- [ ] [R7] A flow that fails the readiness check produces no generated output (no partial or empty artifacts are persisted or returned)
- [ ] [R8] When the check fails, the user can tell which condition was not met (selection missing vs vectorisation incomplete)
- [ ] [R9] Primary path (both conditions met), and both failure paths (no selection, not vectorised) are each exercised end to end
- [ ] [R10] The case where both conditions fail at once reports a defined result consistent with the source rule; the exact messaging is tracked in Open Questions, not decided here

## UI Acceptance Criteria

- [ ] [R11] The failure state is shown to the user at the point they start the flow, naming the unmet condition ("file selection is missing" or "vectorisation is incomplete")
- [ ] [R12] Failure messages state what is wrong and how to resolve it (select files; wait for or complete vectorisation), as in Prism sentence-case messaging
- [ ] [R13] Message copy follows Prism casing rules: sentence case, no terminal period on single-phrase text, full sentences in descriptions and errors take a period (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`)
- [ ] [R14] The start control behaves consistently when the check fails (flow does not start; no progress or success indicators are displayed)
- [ ] [R15] Existing design-system (Prism) components and local UI conventions are used for the failure presentation; no bespoke styling is introduced
- [ ] [R16] Any new user-facing text is accessible (readable by assistive technology, not conveyed by colour alone) where this is source-supported by the Prism guidance; otherwise tracked as an Open Question

## API and Integration Acceptance Criteria

- [ ] [R17] The readiness check reads Golden Repo file selection state for the flow from the existing selection mechanism, not from new ad hoc storage
- [ ] [R18] The readiness check reads vectorisation state of each selected file from the existing vectorisation mechanism
- [ ] [R19] A failed readiness check is surfaced to the caller as a distinguishable result (selection missing vs vectorisation incomplete); the exact response shape, status codes and endpoints are Validate items and must not be invented
- [ ] [R20] Existing flow-start contracts remain backward-compatible for the passing path unless a breaking change is explicitly required elsewhere
- [ ] [R21] How "vectorised" is determined for a file (e.g. status, stale/partial vectorisation) is not implemented as an assumption; see Open Questions (OQ-1, OQ-2)

## Business Logic and Data Acceptance Criteria

- [ ] [R22] Both conditions (selected AND vectorised) must be true for the flow to start; either condition false blocks the run
- [ ] [R23] The check is evaluated against the Golden Repo files selected for that specific flow, not the whole repository
- [ ] [R24] "Selected" means at least one Golden Repo file is selected for the flow (zero files selected fails the check)
- [ ] [R25] "Vectorised" is evaluated for the selected files; behaviour when only some selected files are vectorised is not implemented as an assumption (OQ-1)
- [ ] [R26] The check is re-evaluated on every run so that state changes (selection edited, vectorisation completed) are reflected at the next start
- [ ] [R27] A failed check leaves no generated output and no side effects that would be mistaken for a completed run
- [ ] [R28] Errors raised while performing the check itself (e.g. state cannot be read) do not allow the flow to run; handling and messaging is an Open Question (OQ-3)

## Non-Functional Acceptance Criteria

- [ ] [R29] The readiness check does not weaken access control: it only reveals selection/vectorisation state the user is already allowed to see
- [ ] [R30] Failure messages and logs contain no secrets, credentials or personal data (per Golden Repo charter and `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`)
- [ ] [R31] The failure outcome is observable (logged or recorded in line with existing flow logging conventions) so that blocked runs can be diagnosed; any new logging format is a Validate item
- [ ] [R32] The readiness check does not introduce noticeable delay to starting a ready flow (no source-stated performance target exists; target tracked as OQ-4)
- [ ] [R33] Golden Repo terminology is used as written (Golden Repo, selected, vectorised) in user-facing text and code identifiers where this feature touches that domain
- [ ] [R34] The implementation applies the Golden Repo guidance that selected files must be verified vectorised and not stale before generation (`cash-intelligence-golden-repo/docs/minimum-brd-context-pack.md`), without inventing a staleness mechanism (OQ-2)
- [ ] [R35] The implementation does not introduce an unrelated domain (no Cash Intelligence product features such as widgets, thresholds or devices are built as part of this feature)
- [ ] [R36] Automated or documented verification covers: ready flow starts; no selection blocks and reports it; unvectorised selection blocks and reports it; no output on any failed check

## Traceability

- [ ] [R37] Every implemented change maps back to the US AF-169 acceptance criteria or the feature description's Key Functionality and User Interaction Flow
- [ ] [R38] Each of the five acceptance criteria of US AF-169 has at least one verifying test or recorded verification step
- [ ] [R39] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R40] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R41] Golden Repo references actually applied are cited in Source References: `cash-intelligence-golden-repo/docs/minimum-brd-context-pack.md`, `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`, `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`

## Open Questions (must not be implemented as assumptions)

- [ ] [R42] OQ-1 (blocking): When only some selected files are vectorised, does the flow run or not? The acceptance criteria state only "not yet vectorised"; partial vectorisation behaviour is unspecified
- [ ] [R43] OQ-2 (non-blocking): Does "vectorised" also require the files not to be stale? The Golden Repo pack guidance says verify "vectorised and not stale", while the user story states only selected and vectorised
- [ ] [R44] OQ-3 (non-blocking): What happens if the readiness check itself cannot be performed (state unavailable or error)? The source does not define this
- [ ] [R45] OQ-4 (non-blocking): Is there a latency or timeout target for the readiness check? None is stated in the source
- [ ] [R46] OQ-5 (non-blocking): When both conditions fail simultaneously, are both reported or only the first? The source says the user "sees which condition was not met" without covering the combined case
- [ ] [R47] OQ-6 (non-blocking): Does the check apply to every flow type or only a subset, and does it apply to system-triggered as well as user-started runs? The source says "every generation flow run" for the user story only

## Assumptions

- [R48] (none)

## Notes

- [R49] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R50] Mark an item complete only after verifying actual implementation code and behavior.