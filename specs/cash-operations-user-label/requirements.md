# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a cash operations user, I want an 'as of' label with the EOD time on ATM pages so that I know which end-of-day position the ATM data reflects (Feature 10736; Story AF-123)

## Functional Acceptance Criteria

- [ ] [R1] Every ATM page renders an "as of" label whose text is "as of" followed by the EOD time of the data displayed on that page (AF-123 AC1)
- [ ] [R2] The EOD time in the label equals the last approved EOD for the ATM data shown on that page (AF-123 AC2; ATM current = last approved EOD, `basis = 'last_eod'`, per `cash-intelligence/integrations/freshness-options.md`)
- [ ] [R3] The label's EOD time is read from the stored `as_of` value carried on current rows (`cash.device_inventory_current(_line)`), not computed from the client clock or the time of page load (freshness-options.md: "Every current row carries `as_of`")
- [ ] [R4] The label is not presented as intraday or real-time data; the ATM position it qualifies is the last approved EOD because Cash Optimizer provides no intraday data
- [ ] [R5] When ATM data on a page is replaced by a feed run, the label updates to the new EOD time on the next page read, and no other change-notification payload carries data (freshness-options.md "Change notifications")
- [ ] [R6] Primary path (ATM data present with an approved EOD) shows the label; alternate paths (page scoped by region, branch, or device type filter) still show the label for the data in scope
- [ ] [R7] Failure path: when an ATM page has no approved EOD to show, the behavior is not invented; see OQ-1 below and do not implement it as an assumption

## UI Acceptance Criteria

- [ ] [R8] The label appears on every ATM page; which pages count as "ATM pages" follows OQ-2 and must not be assumed
- [ ] [R9] Label copy follows Prism casing: ordinary language is sentence case, no trailing colon, no terminal period, so the text reads "as of {EOD time}" (`global/03-engineering-architecture/prism-naming-and-casing.md`)
- [ ] [R10] The label uses the existing Prism design-system components and local frontend conventions in `frontend/` and does not introduce custom styling outside them
- [ ] [R11] The label is exposed to assistive technology as readable text associated with the data it qualifies
- [ ] [R12] The label remains visible and legible at the responsive breakpoints the host pages support
- [ ] [R13] The label does not displace or break existing page content, filters, or tables on ATM pages
- [ ] [R14] The exact EOD time display format (date plus time, time zone) follows OQ-3 and must not be assumed

## API and Integration Acceptance Criteria

- [ ] [R15] The EOD time reaches the page through `ci-service` page queries that already return the `as_of` value for current ATM data, extending the existing module rather than creating a parallel path (`automation-cash-intelligence/05-delivery/code-repo-baseline.md`)
- [ ] [R16] Any new or changed response field is added to the `ci-service` API contract (`cash-intelligence/architecture/ci-service-api.openapi.yaml`) and each response validates against it; the exact field name and endpoint are Validate until confirmed against the contract
- [ ] [R17] Existing API contracts remain backward-compatible; the label's data is additive
- [ ] [R18] The query that supplies the label reads only through the caller's scope view bound to `:user_id` (`acc.v_user_device_scope` or equivalent); an unscoped read is rejected by `PageScopeTest`
- [ ] [R19] No source system (iQ, Cash Optimizer, KBOP) is called at request time to obtain the label; the value comes from CI's own tenant database

## Business Logic and Data Acceptance Criteria

- [ ] [R20] "EOD time" is the time of the last approved end-of-day position for the displayed ATM data, as ingested from Cash Optimizer; where the source value or its derivation (business date vs timestamp) is not stated, see OQ-3
- [ ] [R21] The label's EOD time is consistent with the data it labels: it is never newer or older than the position displayed on the same page
- [ ] [R22] When different rows on one page carry different EOD times, the label behavior follows OQ-4 and must not be assumed
- [ ] [R23] Data comes from the tenant's own database only; the label does not require, store, or derive any cross-institution value
- [ ] [R24] No new table or column is added unless `as_of` cannot already supply the value; any schema change goes to the DDL changesets in `db/tenant/` and is recorded in `cash-intelligence/data/ddl-deviations.md` if it departs from the design
- [ ] [R25] Error handling: a missing or null `as_of` does not render a misleading time (see OQ-1)

## Non-Functional Acceptance Criteria

- [ ] [R26] The label is shown only with data from the signed-in user's own institution, enforced by the tenant resolved from the KBOP token and the per-tenant database (AF-123 AC3; decision H, P5, P9 in `cash-intelligence/architecture/architecture-overview.md`)
- [ ] [R27] No other institution's data is held, cached, or displayed in connection with the label in any store, prompt, or view, including aggregate benchmarks, unless anonymized by design and approved by Legal (AF-123 AC4; `extension-points.md`: cross-client peer comparison is not in this database and needs Legal review first)
- [ ] [R28] No cache, client-side store, log line, or AI prompt that contains the label's value is keyed or populated across tenants
- [ ] [R29] Logs carry the KBOP user id and correlation id only, never email or tokens (`cash-intelligence/architecture/audit-and-security.md`)
- [ ] [R30] A user with no scope rows sees no ATM data and therefore no label (fail-closed, P9)
- [ ] [R31] Golden Repo terminology is used: "ATM", "EOD", "as of", "last approved EOD", "tenant"; no unrelated domain concepts are introduced
- [ ] [R32] Tests or verification steps cover the highest-risk behavior: (a) label EOD time equals the last approved EOD for the data shown; (b) a signed-in user of tenant A never sees tenant B's EOD time or data; (c) `PageScopeTest` still passes for any changed page query; (d) the response matches the API contract

## Traceability

- [ ] [R33] Every implemented change maps back to AF-123 acceptance criteria 1-4 or to the "as of" label requirement in `integrations/freshness-options.md` (R1 proposal, Q5)
- [ ] [R34] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R35] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Open Questions

- [R36] **OQ-1 (blocking)**: What does an ATM page show in the label's place when no approved EOD exists yet, or the EOD is stale or missing for a device? The source gives no rule. Do not implement as an assumption.
- [R37] **OQ-2 (blocking)**: Which pages count as "ATM pages"? The page catalog lists Current Device Inventory, Historic EOD Inventory, ATM Cash Replenish History, Cash Order Management, Overstock Analysis, ATM Usage, and the Dashboard widgets; the story says "ATM pages" without a list. Do not implement as an assumption.
- [R38] **OQ-3 (non-blocking)**: What is the exact display format of the EOD time (date plus time, time zone basis, relation to the 09:00 local EOD cutoff)? The source states "EOD time" without a format.
- [R39] **OQ-4 (non-blocking)**: When one page mixes ATMs with different last approved EODs (or mixes ATMs and TCRs, whose "current" is not EOD-based), is there one label, one per device, or the oldest value? The source does not say.

## Assumptions

- [R40] (none)

## Notes

- [R41] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R42] Mark an item complete only after verifying actual implementation code and behavior.
- [R43] Source References: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` (primary); `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md` (tenant isolation, P5, P9, decision H); `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (logging, tenant data boundaries); `cash-intelligence-golden-repo/cash-intelligence/architecture/extension-points.md` (cross-client comparison requires Legal review); `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` (pages); `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` (label casing); `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (extend existing modules).