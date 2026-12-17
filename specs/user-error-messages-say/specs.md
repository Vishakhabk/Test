# Feature: As a user, I want error messages that say what happened and what to do next so that I can recover without guessing
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash Intelligence users who hit an error today may be left with a code or a generic phrase and have to guess what went wrong and how to continue. This feature establishes a copy convention for every error message shown on Cash Intelligence screens: each message states what happened, states what the user should do next, is never only a code or a generic phrase such as "Something went wrong", and uses sentence case with only proper nouns and component names capitalised.

Expected outcome: a user who meets an error can recover without guessing, and error copy is consistent with the rest of Cash Intelligence copy (Prism 2.0 naming and casing).

This is one work-item group (user story AF-161) inside the larger Cash Intelligence specification generation effort. The spec governs error message copy only.

## Scope

**In scope**
- The wording and casing of every error message displayed on Cash Intelligence screens (source: AF-161 acceptance criteria 1–4).
- A plain statement of what happened in each message.
- A next step the user can take in each message.
- Sentence case for error message text, with only proper nouns and component names capitalised.

**Out of scope**
- Changes to when errors are raised or to error handling logic (source: AF-161 "Out of scope").
- Changes to API error semantics, HTTP status codes or error codes, except that a code must not be the only content shown to the user.
- Non-error copy (labels, headings, buttons, tooltips) except where they share the Prism casing rule.
- Governance, design-system and other work-item groups generated as their own specs.

## Application Type & Platform Context

- User-selected architecture style: monolith (job setting, configuration only).
- User-selected application types: not provided. The heuristic hint is "unknown" and is not evidence.
- Golden Repo context shows Cash Intelligence delivered as a React web component (micro-frontend) served by the `api` unit, so error messages on screens are rendered in the web UI. The delivery order of other platforms is not stated; see Open Questions.

## Actors and Permissions

| Actor | Relevance |
|---|---|
| Signed-in Cash Intelligence user (Admin, User, Service Provider) | Sees error messages on the screens they can access. |

- The story names "users of Cash Intelligence screens" without distinguishing roles. The convention applies to every role.
- Role-based access rules are unchanged by this feature. Which errors each role can encounter is not stated (see Open Questions).

## Feature Development Intent

This is feature-development work to bring the copy of every error message in Cash Intelligence screens into line with a single convention: explain the problem, give a next step, in sentence case. The outcome delivered is a consistent set of error messages, not a change to error-raising logic.

## UI Design & Interaction Contract

**Message content**
- Each error message contains (a) a plain statement of what happened and (b) a next step the user can take.
- A message must not consist of only a code or a generic phrase such as "Something went wrong".

**Casing and style** (per Prism 2.0 naming and casing, `prism-naming-and-casing.md`)
- Error message text is sentence case: only the first word and proper nouns are capitalised. Product, institution and component names keep their capitals.
- Errors say how to fix it. The Golden Repo example: "Enter a date in DD / MM / YYYY format", not "Invalid date".
- Full-sentence error messages take a terminal period; single-phrase labels, buttons and badges do not.
- Numerals are used for countable quantities (for example "3 accounts").
- Example copy in design or documentation must be fictional and must not include real member names, account numbers or other personally identifiable data.

**Source-supported items only.** Screen-specific message placement, component choice (inline, banner, dialog), icons, colours and accessibility behaviour are not stated in the source (see Open Questions).

## API Contract

Not applicable by source. The story changes message copy, not error handling logic, and states no API operations, inputs, outputs or error schemas. Whether any API response currently supplies message text to the UI is not stated (see Open Questions). No endpoints, schemas or error code values are invented here.

## Business Logic & Rules

- BR-1: Every error message shown on a Cash Intelligence screen states what happened.
- BR-2: Every error message states what the user should do next.
- BR-3: An error message is never only a code or a generic phrase such as "Something went wrong".
- BR-4: Error message text uses sentence case, with only proper nouns and component names capitalised.
- BR-5: The conditions that raise an error and the error handling logic are unchanged (out of scope).

## Data Model & Validation

No new entities or fields are stated by the source. Validation requirements are limited to copy rules BR-1 to BR-4, applied to each error message string. Where, how and in what languages error message text is stored is not stated (see Open Questions).

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | Every error message displayed on a Cash Intelligence screen shall include a plain statement of what happened. | AF-161 AC1 |
| FR-2 | Every error message displayed on a Cash Intelligence screen shall include a next step the user can take. | AF-161 AC2 |
| FR-3 | No error message shall consist only of a code or only of a generic phrase such as "Something went wrong". | AF-161 AC3 |
| FR-4 | Error message text shall use sentence case, with only proper nouns and component names capitalised. | AF-161 AC4; `prism-naming-and-casing.md` |
| FR-5 | Error messages shall follow the same sentence case convention as other Cash Intelligence copy. | AF-161 key functionality |
| FR-6 | Single-phrase helper text, labels and badges shall have no terminal period, while full-sentence error messages shall end with one. | `prism-naming-and-casing.md` |
| FR-7 | Existing conditions that raise errors and existing error handling logic shall remain unchanged. | AF-161 out of scope |

## Non-Functional Requirements

- Consistency: error copy follows the same conventions as the rest of Cash Intelligence copy (Prism 2.0 casing guidance).
- Data privacy: error message text, examples and test fixtures must not contain end-customer personal data (Golden Repo principle P10, `audit-and-security.md`). Application logs carry the KBOP user id and correlation id, never email or tokens; error copy should not expose tokens or personal data either.
- Performance, accessibility, localisation and observability targets for error messages are not stated in the source (see Open Questions).

## Applicable Engineering Guidance

Non-normative engineering guidance, listed for context only; not requirements.

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: Prism 2.0 casing rules (sentence case for ordinary language, errors say how to fix it, terminal period rules, numerals, fictional example data).
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: no end-customer PII; logs carry user id and correlation id only.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: shows the micro-frontend (`frontend/`) and the typed `Refusal` in shared code, which are existing code to extend rather than plan again. Which of these produce user-visible error text is not stated.

## Acceptance Scenarios

**AS-1: Error states what happened and the next step (happy path)**
- Given a user is on any Cash Intelligence screen
- When an error message is displayed
- Then the message includes a plain statement of what happened
- And the message includes a next step the user can take

**AS-2: No code-only or generic message (failure path)**
- Given an error occurs on a Cash Intelligence screen
- When the error message is displayed
- Then the message is not only an error code
- And the message is not only a generic phrase such as "Something went wrong"

**AS-3: Sentence case**
- Given an error message is displayed
- When its text is inspected
- Then only the first word, proper nouns and component names are capitalised
- And the message is not in Title Case or all upper case

**AS-4: Consistency with other copy**
- Given an error message and other screen copy, such as a form label or button
- When both are inspected
- Then both follow the same sentence case convention

**AS-5: Unchanged error behaviour**
- Given a condition that previously raised an error
- When the same condition occurs after this change
- Then the error is raised under the same conditions as before
- And only the message copy differs

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-161 | FR-1: states what happened | AC1 | AS-1 |
| AF-161 | FR-2: states the next step | AC2 | AS-1 |
| AF-161 | FR-3: not only a code or generic phrase | AC3 | AS-2 |
| AF-161 | FR-4: sentence case | AC4 | AS-3 |
| AF-161 | FR-5: same convention as other copy | Key functionality | AS-4 |
| `prism-naming-and-casing.md` | FR-6: terminal period rule | Golden Repo rule | AS-3 (review against copy rules) |
| AF-161 | FR-7: error logic unchanged | Out of scope | AS-5 |
| Feature 10774 | Overall feature outcome | AC1–AC4 | AS-1 to AS-5 |

## Open Questions

1. **Inventory of errors:** Which screens and which specific error conditions exist today? The story says "every error message in Cash Intelligence screens" but provides no list. Current screens built: Home and the Current Device Inventory summary cards only; other pages are not started.
2. **Source of message text:** Is message text authored in the frontend, supplied by `ci-service` responses (for example refusals), or both? The API contract file was truncated in the source, so no error schema is cited.
3. **Error code visibility:** May a code still be shown alongside the explanation (for support purposes), or must codes be hidden?
4. **Presentation:** Which UI patterns (inline field error, banner, dialog, toast) apply, and what accessibility behaviour (focus, announcement) is expected?
5. **Wording ownership:** Who approves the final wording of each message, and is there a content style review?
6. **Localisation:** Are languages other than English required? Casing rules are stated for English only.
7. **Roles:** Do Service Provider, User and Admin see the same messages for the same condition?
8. **Next steps that depend on environment:** When the next step is "contact support" or "try again later", what support channel or retry guidance is acceptable, since none is stated in the source?
9. **Platform:** Are application types other than the web UI (for example mobile) in scope for this convention?
10. **Verification method:** How will "every" error message be verified (manual audit, automated copy lint, test coverage)? None is stated.

## Source References

- Feature 10774: "As a user, I want error messages that say what happened and what to do next so that I can recover without guessing" (state: New; architecture style: monolith).
- User story AF-161 and its acceptance criteria 1–4.
- User clarification from checkup: generate one spec per work-item group.
- Golden Repo files used:
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (casing rules; errors say how to fix it)
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (no end-customer PII; logging constraints)
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (existing frontend and shared code context)
- BRD references: none provided.