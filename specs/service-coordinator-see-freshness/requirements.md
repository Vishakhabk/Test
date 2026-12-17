# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a service coordinator, I want to see a freshness number for each TCR so that I can judge how current the TCR data is (Feature 10735; US AF-122)

## Functional Acceptance Criteria

- [ ] [R1] Each TCR view displays a freshness number for the TCR data it presents (AF-122 AC1)
- [ ] [R2] The freshness number is calculated and shown only from the signed-in user's own institution's data (AF-122 AC2)
- [ ] [R3] The freshness number is derived from the `as_of` (source event time) carried by current-state rows, consistent with the Golden Repo freshness design (`cash-intelligence/integrations/freshness-options.md`)
- [ ] [R4] The freshness number is shown only on TCR views; ATM views are not given a TCR freshness number by this feature (the story is scoped to TCRs)
- [ ] [R5] A TCR whose `as_of` is unavailable shows an explicit no-data state rather than an imputed or zero freshness (`lineage`/P12: not-available values are NULL with a reason, never imputed)
- [ ] [R6] The number is visible to service coordinators within their existing role and branch/site/model scope, with no new scope rules introduced (`personas-and-roles.md`, `identity-and-access.md`)
- [ ] [R7] The exact freshness unit, format and calculation basis are NOT implemented until Open Question OQ-1 below is resolved (not implemented as an assumption)

## UI Acceptance Criteria

- [ ] [R8] The freshness number is rendered on each TCR view in a place consistent with the existing TCR page layout (`page-and-widget-catalog.md`: Current device inventory, TCR device health, TCR usage health)
- [ ] [R9] Where the design frame binds a Prism token to the freshness number or its text, the screen uses that exact token (AF-122 AC5)
- [ ] [R10] Where the design frame shows a literal colour or raw number instead of a token binding, the difference is reported as a divergence and is not copied into the screen (AF-122 AC6)
- [ ] [R11] For each reported divergence, the semantic token is chosen by its role (`bg|fg|border/{family}/{role}[-{state}]`), never by matching the literal value shown in the frame (AF-122 AC7; `prism-naming-and-casing.md`)
- [ ] [R12] Bindings are read from the frame and never guessed when the freshness number is styled (AF-122 AC8)
- [ ] [R13] The freshness label and any helper text follow sentence case, no trailing colon, no terminal period on a single-phrase label, and numerals for countable values (`prism-naming-and-casing.md`)
- [ ] [R14] No `brand` token name is used; the primary role is `primary` (`prism-naming-and-casing.md`)
- [ ] [R15] The design frame for the freshness number is located and its bindings recorded before styling begins (see OQ-2); styling is not implemented from guesswork
- [ ] [R16] Accessibility and responsive behaviour follow existing Prism and local UI conventions; no additional requirement is invented beyond them

## API and Integration Acceptance Criteria

- [ ] [R17] The freshness number is obtained through the existing scoped ci-service read path, inside the tenant's own database, and is subject to the same scope views (`acc_v_user_device_scope`) as other TCR page queries (`identity-and-access.md`; `code-repo-baseline.md`: `PageScopeTest`)
- [ ] [R18] Any new or changed page query for freshness names a scope view bound to `:user_id`, so the existing `PageScopeTest` still passes
- [ ] [R19] Any API addition or change is expressed against `ci-service-api.openapi.yaml`, is backward-compatible, and is validated against the contract; endpoint paths and response fields are NOT invented here (see OQ-3)
- [ ] [R20] TCR data keeps flowing from iQ only (no direct Link read); the freshness value reflects the feed tier's actual latency (A daily, B micro-batch, C push) without changing the schema (`freshness-options.md`)
- [ ] [R21] Existing contracts remain backward-compatible; existing Built endpoints (`/session`, `/session/tenants`, `/inventory/summary`) are extended, not re-planned (`code-repo-baseline.md`)

## Business Logic and Data Acceptance Criteria

- [ ] [R22] Freshness is computed from existing current-state data (`cash.device_inventory_current*`, `health.device_status_current` and their `as_of` / `source_version` columns), with no new source columns added
- [ ] [R23] Each TCR's freshness is computed from that TCR's own `as_of`; the TCR freshness is not borrowed from another institution or tenant
- [ ] [R24] No other institution's data, including aggregate benchmarks that are not anonymized by design and approved by Legal, is held, cached or displayed for the freshness number in any store, prompt or view (AF-122 AC3; `extension-points.md`: cross-client comparison requires Legal review first)
- [ ] [R25] The freshness number does not store or display personal data of financial-institution end customers or members, such as names, account numbers or SSNs (AF-122 AC4; P10)
- [ ] [R26] No staff personal data is added to the freshness value or its logs; logs carry only the KBOP user id and correlation id (`audit-and-security.md`)
- [ ] [R27] Freshness is derived at request time or refreshed on each feed run; any materialised value is refreshed on any input change (P11)
- [ ] [R28] Edge cases are handled: TCR with no inventory yet, TCR whose feed stopped, and TCR with a future-dated or clock-skewed `as_of` (behaviour for skew is OQ-4; do not invent it)
- [ ] [R29] A linked coin dispenser's data is not given its own freshness number; it is rolled into its linked TCR as elsewhere in the product (`page-and-widget-catalog.md`)

## Non-Functional Acceptance Criteria

- [ ] [R30] Tenant isolation holds: the freshness number is read only from the signed-in user's tenant database and never crosses tenants (decision H; P5; AF-122 AC2)
- [ ] [R31] Access is fail-closed: a user with no scope rows sees no TCRs and therefore no freshness numbers (P9)
- [ ] [R32] Any change notification that refreshes the freshness number carries no data and filters by the caller's scope (`freshness-options.md`: change notifications are access control)
- [ ] [R33] Application logs and any AI prompt contain no other institution's data and no end-customer personal data for the freshness feature (AF-122 AC3, AC4; `audit-and-security.md`)
- [ ] [R34] Golden Repo terminology is used: TCR, TCD/coin dispenser, tenant, `as_of`, scope; no unrelated domain is introduced
- [ ] [R35] The implementation extends the existing Built modules (ci-service api, frontend) and does not re-plan Built items (`code-repo-baseline.md`)
- [ ] [R36] Verification is run through the existing harness (`dev/ci.sh test-unit`, `test-quick`, `test-db`, `test-frontend`, `app`, `e2e`) against synthetic seeded data only; no production or bank data is used (`harness-intent.md`)
- [ ] [R37] Highest-risk behaviours have tests: cross-tenant leakage (token for tenant 1 cannot read tenant 2), scope fail-closed, no-data state, and no PII in output
- [ ] [R38] Token binding is verified by a frontend test or review confirming the semantic token (not a literal) is applied to the freshness number and its text

## Traceability

- [ ] [R39] Every implemented change maps back to US AF-122 acceptance criteria or to a cited Golden Repo reference (`freshness-options.md`, `identity-and-access.md`, `prism-naming-and-casing.md`, `code-repo-baseline.md`)
- [ ] [R40] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R41] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R42] Open Questions carried forward unanswered, and not implemented as assumptions:
  - **OQ-1 (blocking for the number itself)**: What is the freshness number's definition: unit (minutes, hours, days, or a unitless score), basis (age of `as_of`, feed run time, or another measure) and display format? The source states only that a number is shown and gives no calculation or threshold. Do not invent a formula.
  - **OQ-2 (blocking for styling)**: Which design frame and which Prism token bindings apply to the freshness number and its text? The frame is not provided in SOURCE CONTEXT. Read bindings from the frame; do not guess.
  - **OQ-3**: Is the freshness number delivered through an existing endpoint or a new one, and what is its response shape? `ci-service-api.openapi.yaml` was truncated in the provided context and no endpoint for it is stated.
  - **OQ-4**: How should a TCR with a stale, missing or future-dated `as_of` be presented? No threshold or state is defined (compare the freshness tier open question, §16 Q5, which notes the PRD gives no freshness target).
  - **OQ-5**: Which TCR views are in scope (the catalog lists Current device inventory, TCR device health and TCR usage health)? The story says "each TCR view" without enumerating them.

## Assumptions

- [R43] (none)

## Notes

- [R44] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R45] Mark an item complete only after verifying actual implementation code and behavior.
- [R46] OQ-1 and OQ-2 block the number's calculation and its styling respectively; the feature must be held at needs-clarification for those parts rather than completed on guesswork.
- [R47] The Golden Repo governance and design-system generation constraints in SOURCE CONTEXT were used only to shape scope; they are not copied into any checklist item.