# Feature: As a user, I want a generation flow to run only after its Golden Repo files are verified as selected and vectorised so that generated output is grounded in the intended repository content
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

This feature adds a **readiness gate** in front of every generation flow. Before a flow runs, the system verifies two conditions about the flow's Golden Repo files: (1) Golden Repo files are **selected** for the flow, and (2) the selected files are **vectorised**. The flow starts only when both conditions hold. If either fails, the flow does not start, no generated output is produced, and the user is told which condition was not met (file selection missing, or vectorisation incomplete).

**Problem solved:** Generation flows use Golden Repo files as grounding context. A flow that runs with no selected files, or with selected files that are not yet vectorised, would produce output that is not grounded in the intended repository content.

**Expected outcome:** Every generated output comes from a flow whose Golden Repo grounding context was confirmed as selected and vectorised at run time.

The Golden Repo's own guidance states the same operating rule: "Before generation, verify every selected file is vectorised and not stale" (`cash-intelligence-golden-repo/docs/minimum-brd-context-pack.md`, citing SRC-ASTRA-IMPL-001 §10, §12). Staleness handling is not part of this story's acceptance criteria (see Open Questions).

## Scope

**In scope**
- A readiness check executed before every generation flow run.
- Check 1: Golden Repo files are selected for the flow.
- Check 2: the selected files are vectorised.
- Starting the flow only when both checks pass.
- Blocking the flow when either check fails, with no generated output produced.
- Informing the user which condition failed (selection missing vs. vectorisation incomplete).

**Out of scope**
- Selecting Golden Repo files, or triggering or performing vectorisation (only verification is specified).
- Content, quality or relevance assessment of the selected files.
- Staleness detection of selected files (mentioned in Golden Repo guidance but not in this story's acceptance criteria; see Open Questions).
- Changes to what a generation flow produces once it is allowed to run.
- TDD test artifacts and delivery timelines (excluded by generation constraints).

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- No user-selected application types or admitted job-settings classification are provided in the source. The platform type (web, mobile, other) and the UI surface through which users start flows are not stated; see Open Questions.
- Golden Repo context: the Cash Intelligence Golden Repo (`cash-intelligence-golden-repo/repo-manifest.yaml`) is the grounding repository, and the Astra SDLC workflow uses explicit Astra file selection for packs such as the Minimum BRD Context Pack (`docs/minimum-brd-context-pack.md`).

## Actors and Permissions

| Actor | Role in this feature |
|---|---|
| User | Starts a generation flow; sees the outcome of the readiness check (flow starts, or a failure message naming the unmet condition). |
| System | Runs the readiness check before every flow run; allows or blocks the flow. |

Permissions to start a generation flow, to select Golden Repo files, or to view failure messages are not stated in the source; see Open Questions. (The Cash Intelligence product roles Admin / User / Service Provider in `personas-and-roles.md` govern the product's analytics pages and are not stated to apply to generation flows; they are not applied here.)

## Feature Development Intent

This is new feature-development work: introduce a pre-run readiness verification so that generation flows are never run ungrounded. The behaviour to build:
1. A readiness check invoked on every generation flow start.
2. Two verifications (selected, vectorised) with distinct failure outcomes.
3. A gate that blocks the flow and suppresses all generated output on failure.
4. User-visible feedback identifying the unmet condition.

Delivered outcome: generated output is always grounded in the intended, selected and vectorised repository content.

## UI Design & Interaction Contract

Source-supported interaction (from the user story's interaction flow):
1. The user starts a generation flow.
2. The system runs the readiness check.
3. If the check passes, the flow runs.
4. If the check fails, the flow does not start and the user sees which condition was not met.

Source-supported message content (wording not specified; content only):
- Selection failure: the user is told that **file selection is missing**.
- Vectorisation failure: the user is told that **vectorisation is incomplete**.

Applicable Golden Repo UI guidance (non-normative; applies only if user-visible text is rendered through Prism, which the source does not confirm; see Open Questions):
- Ordinary-language text such as messages, labels and buttons uses sentence case; no terminal period on single-phrase text; full sentences in descriptions and error messages take one.
- "Errors say how to fix it" (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`).

No screens, layouts, navigation, loading states or accessibility behaviour are specified for this feature; see Open Questions.

## API Contract

The source specifies no endpoints, methods, request/response schemas, error codes, or integration behaviour for the readiness check or for flow start. No API contract is defined here. See Open Questions. (The existing `ci-service` API contract at `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml` is for the Cash Intelligence product pages; the source does not state that it covers generation flows, so it is not applied.)

## Business Logic & Rules

| ID | Rule |
|---|---|
| BR-1 | A readiness check runs before **every** generation flow run. |
| BR-2 | The check confirms that Golden Repo files are **selected** for the flow. |
| BR-3 | The check confirms that the selected files are **vectorised**. |
| BR-4 | The flow starts only when both BR-2 and BR-3 conditions are met. |
| BR-5 | If no Golden Repo files are selected, the flow does not run and the user is told file selection is missing. |
| BR-6 | If selected files are not yet vectorised, the flow does not run and the user is told vectorisation is incomplete. |
| BR-7 | A flow that fails the readiness check produces no generated output. |

Decision outcomes:

| Files selected? | Selected files vectorised? | Result |
|---|---|---|
| Yes | Yes | Flow starts normally |
| No | n/a | Blocked; user told file selection is missing |
| Yes | No (not yet / incomplete) | Blocked; user told vectorisation is incomplete |

Behaviour when selection is missing **and** vectorisation is incomplete (e.g., partially vectorised sets) is not defined beyond the cases above; see Open Questions.

## Data Model & Validation

No entities, fields, or schemas are specified in the source. Conceptually the check consumes two pieces of per-flow state:
- The set of Golden Repo files selected for the flow (empty vs. non-empty).
- The vectorisation status of each selected file.

Validation rules:
- Selected set must be non-empty (BR-5).
- Every selected file must be vectorised (BR-6; "the selected files are vectorised"). Whether "every" file or a threshold is required is implied by the wording but should be confirmed; see Open Questions.

No fields, status values or retention rules are invented here.

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | The system SHALL perform a Golden Repo readiness check before every generation flow run. | AC-1 |
| FR-2 | The readiness check SHALL verify that Golden Repo files are selected for the flow. | AC-1, Key functionality |
| FR-3 | The readiness check SHALL verify that the selected files are vectorised. | AC-1, Key functionality |
| FR-4 | A flow whose Golden Repo files are selected and vectorised SHALL start normally. | AC-2 |
| FR-5 | A flow with no Golden Repo files selected SHALL NOT run. | AC-3 |
| FR-6 | When FR-5 applies, the system SHALL tell the user that file selection is missing. | AC-3 |
| FR-7 | A flow whose selected files are not yet vectorised SHALL NOT run. | AC-4 |
| FR-8 | When FR-7 applies, the system SHALL tell the user that vectorisation is incomplete. | AC-4 |
| FR-9 | A flow that fails the readiness check SHALL NOT produce any generated output. | AC-5 |
| FR-10 | The user-facing failure message SHALL identify which condition was not met (selection vs. vectorisation). | Description: user interaction flow |

## Non-Functional Requirements

No performance, accessibility, reliability, security, compliance, or observability targets are stated in the source for this feature. Targets such as check latency, audit logging of blocked runs, or message accessibility are not defined; see Open Questions.

The Golden Repo charter's principle that unknowns remain Open Questions and are never silently promoted to requirements applies to this spec (`cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`).

## Applicable Engineering Guidance

Non-normative engineering guidance from selected Golden Repo files; none of it is a Functional or Non-Functional Requirement.

- `cash-intelligence-golden-repo/docs/minimum-brd-context-pack.md`: states that before generation, every selected file is verified as vectorised and not stale (SRC-ASTRA-IMPL-001 §10, §12), and that Astra uses explicit file selection for context packs. Informs the intent of this check; the staleness element is not an acceptance criterion of this story.
- `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`: Golden Repo content is retrieval-friendly context; paths stay stable once selected in Astra; unknowns remain Open Questions. Informs how this spec treats gaps.
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: sentence-case and error-message wording conventions, applicable only if the failure messages are rendered in a Prism-based UI.
- `cash-intelligence-golden-repo/repo-manifest.yaml`: identifies the Golden Repo and its context packs (BRD, architecture, test harness, Prism UI); informs which repository content generation flows are grounded in.

## Acceptance Scenarios

**Scenario 1: Files selected and vectorised (happy path)**
- Given a generation flow whose Golden Repo files are selected and all are vectorised
- When the user starts the flow
- Then the readiness check passes
- And the flow starts normally.

**Scenario 2: No files selected**
- Given a generation flow with no Golden Repo files selected
- When the user starts the flow
- Then the readiness check fails
- And the flow does not run
- And the user is told that file selection is missing
- And no generated output is produced.

**Scenario 3: Selected files not yet vectorised**
- Given a generation flow with Golden Repo files selected but not yet vectorised
- When the user starts the flow
- Then the readiness check fails
- And the flow does not run
- And the user is told that vectorisation is incomplete
- And no generated output is produced.

**Scenario 4: Check runs on every run**
- Given a flow that previously passed the readiness check
- When the user starts the flow again (e.g., after the selection changed or new files were added)
- Then the readiness check runs again before the flow runs
- And the outcome reflects the current selection and vectorisation state.

**Scenario 5: Failure message names the unmet condition**
- Given a flow that fails the readiness check
- When the user sees the failure feedback
- Then it identifies which condition was not met (file selection missing, or vectorisation incomplete).

**Scenario 6: No output from a failed check**
- Given any flow that failed the readiness check
- When the user inspects the flow's results
- Then no generated output exists for that run.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| US AF-169 | FR-1: Readiness check before every run | AC-1: System verifies selection and vectorisation before every generation flow run | Scenario 1, 4 |
| US AF-169 | FR-2, FR-3: Verify selected and vectorised | AC-1; Key functionality | Scenario 1, 2, 3 |
| US AF-169 | FR-4: Flow starts when ready | AC-2: Selected and vectorised files start normally | Scenario 1 |
| US AF-169 | FR-5, FR-6: Block and notify on no selection | AC-3: No files selected → no run; user told selection missing | Scenario 2, 5 |
| US AF-169 | FR-7, FR-8: Block and notify on incomplete vectorisation | AC-4: Not vectorised → no run; user told vectorisation incomplete | Scenario 3, 5 |
| US AF-169 | FR-9: No output on failed check | AC-5: No generated output from a failed readiness check | Scenario 2, 3, 6 |
| US AF-169 | FR-10: Message identifies unmet condition | Description: user interaction flow | Scenario 5 |
| Feature 10782 | BR-1..BR-7 business rules | AC-1..AC-5 | Scenario 1-6 |

## Open Questions

1. **Platform/UI surface:** What application type and UI surface starts a generation flow (web, mobile, other), and where are failure messages shown? No user-selected application types were provided.
2. **Permissions:** Who may start a generation flow, and are there role restrictions on seeing the failure messages?
3. **Message wording and presentation:** What is the exact text, placement, and persistence of the two failure messages? Is any remediation guidance included (e.g., how to select files or wait for vectorisation)?
4. **Vectorisation semantics:** Must *all* selected files be vectorised to pass, or is partial vectorisation acceptable? What states count as "not yet vectorised" (in progress, failed, never started)?
5. **Combined failure:** If a flow is blocked for both reasons at once (e.g., some selected files unvectorised), is one message shown, both, or the first-evaluated condition only?
6. **Staleness:** Golden Repo guidance says selected files must be vectorised **and not stale** (`docs/minimum-brd-context-pack.md`). Is staleness part of this readiness check, or out of scope for this story?
7. **API/integration contract:** What interface exposes the readiness check, how is vectorisation status obtained, and what error structure is returned on failure? No endpoints are specified.
8. **Flow types covered:** Does "every generation flow" include all flows (e.g., BRD, specification, backlog) and any scheduled or non-interactive runs? How does the user get feedback for non-interactive runs?
9. **Logging/audit:** Should blocked runs be recorded (who, when, why) for observability or audit?
10. **Non-functional targets:** Any latency, reliability, or accessibility targets for the check and its messages?
11. **Race conditions:** What if vectorisation completes or the selection changes between the check and flow start? Is the check result bound to the run?

## Source References

- Feature ID / Reference: 10782. As a user, I want a generation flow to run only after its Golden Repo files are verified as selected and vectorised so that generated output is grounded in the intended repository content.
- User Story: US AF-169, with its five acceptance criteria and its description (context and background, desired state, key functionality, user interaction flow).
- Generation constraints and user clarifications (monolith, TDD off, one spec per work-item group).
- Golden Repo files used:
  - `cash-intelligence-golden-repo/docs/minimum-brd-context-pack.md`
  - `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`
  - `cash-intelligence-golden-repo/repo-manifest.yaml`
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`