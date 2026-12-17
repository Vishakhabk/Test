# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: Error messages that say what happened and what to do next (Feature 10774; User Story AF-161)

## Functional Acceptance Criteria

- [ ] [R1] Every error message shown on a Cash Intelligence screen states what happened, in plain language (AF-161 AC1)
- [ ] [R2] Every error message states what the user should do next (AF-161 AC2)
- [ ] [R3] No error message consists of only a code or a generic phrase such as "Something went wrong" (AF-161 AC3)
- [ ] [R4] Error message text uses sentence case, with only proper nouns and component names capitalised (AF-161 AC4)
- [ ] [R5] Every error surface in the Cash Intelligence pages and views that exist in the codebase is inventoried, and each one is brought into line with the four criteria above
- [ ] [R6] Error messages the frontend builds from `ci-service` refusals (for example `last_admin`, `scan_pending`) show the "what happened" and "what to do next" text, not the raw machine code (specific codes are Validate against `ci-service-api.openapi.yaml`)
- [ ] [R7] Out of scope is respected: no change to when errors are raised or to error-handling logic (the feature description's out-of-scope statement)

## UI Acceptance Criteria

- [ ] [R8] Error copy is written in sentence case with no trailing colons and no title-casing of ordinary words, e.g. "Enter a date in DD / MM / YYYY format" (`global/03-engineering-architecture/prism-naming-and-casing.md`)
- [ ] [R9] Error messages that are full sentences end with a period; single-phrase labels do not (prism-naming-and-casing.md)
- [ ] [R10] Proper nouns and product or institution names keep their capitals inside otherwise sentence-case copy (prism-naming-and-casing.md)
- [ ] [R11] Error text follows the same sentence-case convention as other copy on the screen (feature KEY FUNCTIONALITY bullet 3)
- [ ] [R12] Error messages use the existing Prism component conventions already used by the frontend, with no new custom error component introduced (Validate against `frontend/` conventions)
- [ ] [R13] Error copy uses numerals for countable quantities, e.g. "3 accounts" (prism-naming-and-casing.md)
- [ ] [R14] Error copy contains no real member names, account numbers, or end-customer personal data; any example text uses fictional names only (prism-naming-and-casing.md; `cash-intelligence/architecture/audit-and-security.md`, P10)
- [ ] [R15] Accessibility and responsive behaviour for error messages: Open Question OQ-1 (below); do not implement as an assumption

## API and Integration Acceptance Criteria

- [ ] [R16] Where `ci-service` returns an error response that the UI displays, the displayed text is derived from the response so that it states what happened and the next step (exact response fields and error catalogue are Validate against `cash-intelligence/architecture/ci-service-api.openapi.yaml`; see OQ-2)
- [ ] [R17] Authentication and session-start failures (invalid token, wrong institution, no tenant selected) shown to the user state what happened and the next step, without exposing token contents or internal details (`audit-and-security.md`: logs never carry tokens)
- [ ] [R18] Existing API contracts and error codes remain backward-compatible; message copy changes do not alter status codes, error codes or response shapes (feature out-of-scope statement)
- [ ] [R19] Data-feed failure messages shown on pages (for example a stale "as of" or missing-data state) follow the same two-part pattern where the UI surfaces them (Validate: `integrations/freshness-options.md` defines the "as of" label but no error copy; see OQ-3)

## Business Logic and Data Acceptance Criteria

- [ ] [R20] Error handling logic, error-raising conditions and refusal rules are unchanged; only the user-facing message text and its presentation are changed (feature out-of-scope statement)
- [ ] [R21] Error text is not persisted to the database, and no new tables or fields are added for it
- [ ] [R22] Audit and security-event records are not altered by this change; the user-facing text is separate from audit detail (`audit-and-security.md`)
- [ ] [R23] Source-supported validation messages (for example the date-format example in prism-naming-and-casing.md) are implemented as written; any validation message without a source-backed definition is listed in OQ-2 and not invented

## Non-Functional Acceptance Criteria

- [ ] [R24] Error messages do not leak personal data, tokens or credentials; staff data stays out of user-visible error text and logs (`audit-and-security.md`: logs carry the KBOP user id and correlation id only, never email or tokens)
- [ ] [R25] Error text for the Service Provider and User roles does not reveal data outside the caller's scope, so a message must not confirm the existence of a device or branch the user cannot see (`cash-intelligence/architecture/identity-and-access.md`, P9; Validate wording with the owner)
- [ ] [R26] Golden Repo terminology is used in error copy where it applies: device, TCR, ATM, branch, site, region, "as of" (`page-and-widget-catalog.md`; `personas-and-roles.md`)
- [ ] [R27] The implementation does not introduce an unrelated domain, new feature, new page, or new dependency
- [ ] [R28] Copy conventions are covered by automated checks where practical: a frontend test over the inventoried error strings asserting sentence case, a non-generic message and a next-step phrase (Validate the test approach against the existing Vitest setup, `dev/ci.sh test-frontend`)
- [ ] [R29] Existing tests still pass after the copy changes: `dev/ci.sh test-unit`, `test-frontend` and the Cucumber API features, with any assertions on old message text updated to the new text (`code-repo-baseline.md`)

## Traceability

- [ ] [R30] Every changed error message maps to AF-161 and to one or more of its four acceptance criteria
- [ ] [R31] The UI copy rules applied map to `global/03-engineering-architecture/prism-naming-and-casing.md`
- [ ] [R32] The change extends the existing frontend, `ci-service` and the harness, and does not recreate Built items, as `automation-cash-intelligence/05-delivery/code-repo-baseline.md` directs
- [ ] [R33] Every non-blocking Open Question that was implemented has a recorded decision plus a one-line rationale in `specs/<slug>/assumptions.md` (no Open Question is silently assumed)
- [ ] [R34] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Open Questions (must not be implemented as assumptions)

- [R35] **OQ-1**: The source gives no accessibility or responsive-behaviour requirement specific to error messages (for example live-region announcement, placement, or focus handling). Do not implement as an assumption; record any decision in `specs/<slug>/assumptions.md`.
- [R36] **OQ-2**: The source does not define the exact wording of any individual error message, nor a catalogue of error surfaces. The final message text per surface needs a product decision, and the response fields the UI reads from `ci-service` are Validate against `ci-service-api.openapi.yaml`.
- [R37] **OQ-3**: The source does not say whether "error messages" includes data-freshness and empty-data states shown on pages, or only errors raised by user actions and requests.

## Assumptions

- [R38] (none)

## Notes

- [R39] Never resolve an Open Question silently. In an unattended run, record the chosen assumption plus rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R40] Mark an item complete only after verifying actual implementation code and behavior.
- [R41] Source references used: `global/03-engineering-architecture/prism-naming-and-casing.md`, `cash-intelligence/architecture/audit-and-security.md`, `cash-intelligence/architecture/ci-service-api.openapi.yaml`, `cash-intelligence/integrations/freshness-options.md`, `cash-intelligence/domain/page-and-widget-catalog.md`, `automation-cash-intelligence/01-business-product/personas-and-roles.md`, `automation-cash-intelligence/05-delivery/code-repo-baseline.md`.