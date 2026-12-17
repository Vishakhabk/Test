# Feature: As a user, I want Open Questions from the Golden Repo or source carried forward unanswered in generated output so that accountable Kinective stakeholders resolve them rather than the generator
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Spec generation for the Cash Intelligence work-item groups must treat every Open Question recorded in the Golden Repo or in the source as an input to be carried forward, not a gap to be filled. This feature (AF-170, Feature 10783) defines the behavior that each generated specification shows, for every Open Question it depends on, that the question is still open, contains no answer, resolution, inference or guessed value, and contains no Assumption content beyond the minimal planning assumptions listed in the open-questions file.

The problem it solves: the Golden Repo Charter requires that "Unknowns remain *Open Question*; they are never silently promoted to requirements" and that conflicting sources, missing approvals or ambiguous requirements are surfaced through the open-questions register before downstream artifacts are treated as controlled baselines. Without a defined carry-forward behavior, a generator could silently resolve an unanswered question and let an invented answer harden into a requirement.

Expected outcome: accountable Kinective stakeholders, not the generator, resolve each Open Question. Generated output remains traceable to the originating question and shows it as open.

## Scope

**In scope**
- Carrying forward, into each generated per-group specification, every Open Question recorded in the Golden Repo or in the source that the spec's content depends on.
- Keeping each carried-forward Open Question marked as open.
- Prohibiting any stated answer, resolution, inferred value or guessed value for an Open Question in generated output.
- Limiting Assumption content in generated output to the minimal planning assumptions listed in the open-questions file.
- Carrying the question forward, rather than filling the gap, wherever information is missing or inconsistent.
- Applying the behavior to every work-item group generated for the 128 selected Cash Intelligence work items (monolith, TDD off).

**Out of scope**
- Resolving Open Questions (remains with the accountable Kinective stakeholder).
- Deciding who the accountable stakeholder is for any specific question (not stated in the source; see Open Questions).
- Any change to the content of the Golden Repo's open-questions register.
- TDD test artifacts and product delivery timelines or sprint calendars (excluded by the generation constraints).

## Application Type & Platform Context

- User-selected architecture style: monolith (job setting, configuration only).
- User-selected application types: not provided in the job settings; no application-type classification is admitted.
- Delivery order: not stated in the job settings.
- Clarification applied: generate one specification per work-item group (user clarification at checkup).

This feature governs generator output behavior and is not tied to a specific page or API of the Cash Intelligence product. No application-type hint is cited as evidence.

## Actors and Permissions

| Actor | Role in this feature | Source support |
|---|---|---|
| User (requester of generation) | Receives generated output that preserves Open Questions as open | User story AF-170 |
| Accountable Kinective stakeholder | Resolves Open Questions outside generation | User story AF-170 ("accountable Kinative stakeholders resolve them rather than the generator") |
| Generator | Carries Open Questions forward; must not answer, infer or resolve them | User story AF-170 |
| Golden Repo Administrator | Owner role of the Golden Repo Charter | `golden-repo-charter.md` (owner_role) |

Permissions, approval authority, and who counts as the accountable stakeholder for a given question are not stated in the source (see Open Questions).

## Feature Development Intent

This is feature-development work on the specification-generation behavior. The behavior to be built or enforced: when the generator composes a spec, it reads the Open Questions recorded in the Golden Repo and source, reproduces each relevant one in the output as open, and refuses to answer it. The delivered outcome is that generated specs never contain a generator-authored answer to a question the Golden Repo or source has left open, preserving the Golden Repo principle that unknowns are never silently promoted to requirements.

The generation constraints state the same principle for this job: "Open Questions from sources are carried forward unanswered, not invented."

## UI Design & Interaction Contract

The source defines no screens, layouts, navigation, copy, or interaction behavior for this feature. The behavior is a property of generated document content.

Generated documents are Markdown specs; the only source-supported presentation requirement is that an Open Question remains visibly marked as open. How "open" is marked (label, section, status text) is not defined in the source (see Open Questions).

The Prism naming and casing guideline (`prism-naming-and-casing.md`) governs UI copy in the product itself, not generated Markdown specs, and applies to this feature only if a screen is later defined; none is.

## API Contract

No API operation, input, output, error, permission, idempotency, or integration behavior is defined in the source for this feature. No endpoint, job, queue, or schema is specified; none is invented here.

## Business Logic & Rules

| ID | Rule | Source |
|---|---|---|
| BR-1 | An Open Question marks information that is missing or inconsistent; an accountable Kinective stakeholder must resolve it. | User story AF-170 (Context & Background) |
| BR-2 | Every Open Question recorded in the Golden Repo or source that a generated output depends on appears in that output, still marked open. | AC 1 |
| BR-3 | Generation does not resolve, infer, answer, or guess a value for an Open Question. | AC 2; Key Functionality |
| BR-4 | Generated output contains no Assumption content except the minimal planning assumptions listed in the open-questions file. | AC 3; Key Functionality |
| BR-5 | Where information is missing or inconsistent, the output carries the question forward instead of filling the gap. | AC 4 |
| BR-6 | Unknowns are never silently promoted to requirements. | `golden-repo-charter.md` principle 2 |
| BR-7 | Conflicting sources, missing approvals or ambiguous requirements are surfaced through the open-questions register and decision log before downstream artifacts are treated as controlled baselines. | `golden-repo-charter.md` |
| BR-8 | Golden Repo content is authoritative where it overlaps selected work items; Open Questions remain open even where the Golden Repo content is otherwise applied. | Generation constraints (assumption), `golden-repo-charter.md` |
| BR-9 | Open Questions inside approved-design architecture files stay open until answered; a spec that needs something different is a change to the architecture first, not a spec-level resolution. | `architecture-overview.md` header banner; `audit-and-security.md` header banner |

## Data Model & Validation

No entities, fields, or retention rules are defined in the source for this feature. Open Questions are referenced in the Golden Repo by identifier (for example OQ-001, OQ-003, OQ-004, OQ-007, OQ-012 in the requirements register notes, and Q-numbers such as Q3, Q21, Q34, Q35, Q46, Q49, Q57–Q62 in the architecture's open-questions file). The structure and fields of the open-questions file are not provided in this source context; no schema is invented here.

Validation expectations are limited to the acceptance criteria: presence of each dependent Open Question, absence of an answer, and absence of non-listed Assumption content.

## Functional Requirements

| ID | Requirement | Maps to |
|---|---|---|
| FR-1 | Each generated spec shall include every Open Question, recorded in the Golden Repo or source, on which any statement in that spec depends. | AC 1; BR-2 |
| FR-2 | Each carried-forward Open Question shall remain marked as open in the generated output. | AC 1; BR-2 |
| FR-3 | The generated output shall not state an answer, resolution, or guessed value for any Open Question. | AC 2; BR-3 |
| FR-4 | The generator shall not infer an Open Question's answer from other content in the Golden Repo or source. | Key Functionality; BR-3 |
| FR-5 | The generated output shall contain no Assumption content other than the minimal planning assumptions listed in the open-questions file. | AC 3; BR-4 |
| FR-6 | Where required information is missing or inconsistent, the generator shall carry the question forward as an Open Question and shall not fill the gap. | AC 4; BR-5 |
| FR-7 | Where a Golden Repo rule applies but the feature source lacks a product decision, the gap shall be recorded under Open Questions. | Golden Repo grounding rules; BR-5 |
| FR-8 | Each Open Question carried forward shall remain traceable to the Golden Repo or source location in which it is recorded. | Charter principle 1; Traceability Matrix |
| FR-9 | The behavior in FR-1 to FR-8 shall apply to every work-item group spec generated for the 128 selected work items. | Generation constraints; user clarification |

## Non-Functional Requirements

- **Traceability:** every carried-forward Open Question is traceable to a registered source (Charter principle 1: customer- and product-specific facts must trace to a registered source in the project's `source-index.md`).
- **Consistency:** the same Open Question is carried forward identically wherever it appears in generated output; no spec resolves a question another spec leaves open (derived from BR-3 and BR-5; see Open Questions for cross-spec consistency mechanism).
- **Compliance sensitivity:** Open Questions in files flagged for Legal review (`audit-and-security.md`, `architecture-overview.md`) must not be answered by generation; the Legal review gate is not bypassed by a generated answer.

No performance, availability, or accessibility targets are stated in the source for this feature; none are invented.

## Applicable Engineering Guidance

Non-normative engineering guidance, not Functional or Non-Functional Requirements:

- `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`: unknowns remain Open Questions and are never silently promoted to requirements; content is `draft` until an accountable owner approves it.
- `cash-intelligence-golden-repo/docs/draft-status-and-gaps.md`: states which areas are empty because the source has nothing for them; indicates that resolution of open questions is a next input expected from owners.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`: open questions (§16) stay open until answered; the open-questions file location is `products/cash-intelligence/architecture/open-questions.md`.

## Acceptance Scenarios

**Scenario 1: Open Question carried forward (happy path)**
- Given the Golden Repo records an Open Question that a work-item group's content depends on
- When the specification for that group is generated
- Then the spec lists that Open Question
- And the Open Question is marked as open.

**Scenario 2: No answer is stated**
- Given a spec depends on an Open Question
- When the spec is generated
- Then no sentence in the spec states an answer, resolution, or guessed value for that question
- And no requirement is written that presupposes a particular answer.

**Scenario 3: Assumptions limited**
- Given the open-questions file lists minimal planning assumptions
- When a spec is generated
- Then any Assumption content in the spec is among those listed planning assumptions
- And no other Assumption content appears.

**Scenario 4: Missing information (alternate path)**
- Given required information is missing from the Golden Repo and the source
- When the spec is generated
- Then the gap is recorded as an Open Question
- And the spec does not invent a value to fill it.

**Scenario 5: Inconsistent information (alternate path)**
- Given two sources state inconsistent information about the same item
- When the spec is generated
- Then the inconsistency is carried forward as an Open Question
- And the spec does not choose one source's value as the resolution.

**Scenario 6: Golden Repo rule applies, product decision missing (alternate path)**
- Given a Golden Repo rule applies to the feature but the feature source gives no product decision
- When the spec is generated
- Then the gap appears under Open Questions
- And no behavior is invented.

**Scenario 7: Attempted resolution is rejected (failure path)**
- Given a generated spec contains an answer or guessed value for an Open Question recorded in the Golden Repo
- When the spec is checked against AC 2
- Then the spec fails the check
- And the answer is removed so the question is shown open.

**Scenario 8: Omitted dependent Open Question is detected (failure path)**
- Given a spec depends on an Open Question recorded in the Golden Repo
- When the generated spec omits that question
- Then the spec fails the check against AC 1
- And the question is restored as open.

**Scenario 9: Unlisted assumption is detected (failure path)**
- Given a generated spec contains Assumption content not listed in the open-questions file
- When the spec is checked against AC 3
- Then the spec fails the check
- And the unlisted assumption is removed or converted to an Open Question.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-170 | FR-1, FR-2: carry dependent Open Questions forward, still open | AC 1: each Open Question recorded in the Golden Repo or source appears in the dependent generated output, still marked open | Scenarios 1, 8 |
| AF-170 | FR-3, FR-4: no answer, resolution, inference or guess | AC 2: generated output does not state an answer, resolution or guessed value | Scenarios 2, 7 |
| AF-170 | FR-5: Assumption content limited | AC 3: no Assumption content except minimal planning assumptions in the open-questions file | Scenarios 3, 9 |
| AF-170 | FR-6, FR-7: missing or inconsistent information carried forward | AC 4: output carries the question forward instead of filling the gap | Scenarios 4, 5, 6 |
| AF-170 | FR-8: traceability to origin | Charter principle 1 (traceability to registered source) | Scenarios 1, 7, 8 |
| AF-170 | FR-9: applies to every work-item group spec | Generation constraints; user clarification "one spec per work-item group" | Scenarios 1 to 9, applied per group |
| Golden Repo | BR-6, BR-7: unknowns not promoted; conflicts surfaced | `golden-repo-charter.md` principles | Scenarios 4, 5 |

## Open Questions

1. **Marking convention:** What visible marker or label indicates an Open Question is "still open" in generated output (status text, section placement, tag)? The source requires "still marked as open" but defines no format.
2. **Open-questions file contents:** The user story refers to "the minimal planning assumptions listed in the open-questions file", but those assumptions are not included in this source context. Which assumptions are listed, and may this spec rely on any of them?
3. **Source location of the register:** The source context shows the open-questions file path only indirectly (`products/cash-intelligence/architecture/open-questions.md`) and references an `assumptions-dependencies-open-questions.md` file for requirements (OQ-nnn). Is there a single authoritative register, or two (architecture Q-series and requirements OQ-series)?
4. **Accountable stakeholder:** Who is the accountable Kinective stakeholder for each Open Question (individual, role, or team), and how is the question routed to them? Owners are marked TBC in Golden Repo files.
5. **Dependency determination:** How is it decided that a generated spec "depends on" an Open Question (explicit reference, topical overlap, same work-item group)? The source defines no dependency rule.
6. **Cross-spec consistency:** When one Open Question affects several work-item group specs, must it appear in all of them, and how is identical wording ensured?
7. **Inconsistency detection:** Is detecting inconsistent source information in scope for generation, or only carrying forward inconsistencies already recorded as Open Questions?
8. **Conflict with approved architecture:** Where a work-item description conflicts with approved-design architecture content (for example, a story needing different behavior), is this carried forward as an Open Question, or handled through the architecture change process (GOV-CI-004)? The architecture banner implies a change to the architecture first; the generation-time handling is not stated.
9. **Verification mechanism:** How are AC 1 to AC 4 verified for generated output (manual review, automated check, sign-off by whom)? No validation owner or mechanism is stated.
10. **Resolved questions:** If an Open Question has since been answered in the Golden Repo or a decision log (DEC-nnn), should generation reflect the answer or still carry it forward? The source states only that recorded Open Questions remain open; resolution status handling is undefined.
11. **Legal-review-gated files:** Files flagged "Legal review required" contain compliance-related Open Questions. Does carrying them forward in generated specs require any additional handling or notice?

## Source References

- Feature ID / Reference: 10783: "As a user, I want Open Questions from the Golden Repo or source carried forward unanswered in generated output so that accountable Kinective stakeholders resolve them rather than the generator"
- User story: US AF-170 (state New), including its four acceptance criteria, Context & Background, Desired State, Key Functionality, and Out of Scope.
- Feature description: Internal generation constraints (one spec per work-item group; monolith; TDD off; Open Questions carried forward unanswered, not invented) and user clarification ("Generate everything, one spec per work-item group").
- Golden Repo files used:
  - `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`
  - `cash-intelligence-golden-repo/docs/draft-status-and-gaps.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` (OQ-nnn reference convention)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` (OQ-nnn reference convention)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` (OQ-nnn reference convention)
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (OQ-nnn reference convention)
  - `cash-intelligence-golden-repo/docs/minimum-brd-context-pack.md` (assumptions-dependencies-open-questions file reference)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md` (owners and unstated items marked TBC)
- Golden Repo files provided but not applicable to this feature's behavior (not used): `prism-naming-and-casing.md`, `freshness-options.md`, `export-and-report-specifications.md`, `extension-points.md`, `product-overview.md`, `code-repo-baseline.md`, `ddl-deviations.md`, `repo-manifest.yaml`, `harness-intent.md`, `ci-service-api.openapi.yaml`.