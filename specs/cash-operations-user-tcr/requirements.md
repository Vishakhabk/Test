# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a cash operations user, I want a TCR with a linked Coin Dispenser labelled '(+ coins)' so that I can tell its figures include coin cash (US AF-106, Feature 10719)

## Functional Acceptance Criteria

- [ ] [R1] The device label of every TCR that has a linked Coin Dispenser ends with the suffix `(+ coins)`
- [ ] [R2] The device label of a TCR without a linked Coin Dispenser has no `(+ coins)` suffix and is unchanged
- [ ] [R3] The suffix is appended to the existing device label and does not replace it
- [ ] [R4] The suffix appears wherever the TCR's device label is displayed in the inventory
- [ ] [R5] "Linked Coin Dispenser" is determined from the device link data model (`ref_device_link`, one active child per link), not inferred from device name or type string matching
- [ ] [R6] A TCR whose link to a Coin Dispenser ends (link no longer active) loses the suffix, and a TCR that gains a link gains the suffix
- [ ] [R7] Standalone Coin Dispenser entries are not introduced or changed by this story (rollup and exclusion of standalone Coin Dispensers are out of scope)

## UI Acceptance Criteria

- [ ] [R8] The suffix text is exactly `(+ coins)` (lowercase "coins", parentheses, plus sign, single space before the opening parenthesis), consistent with the sentence-case/ordinary-language rule in `prism-naming-and-casing.md`
- [ ] [R9] The suffix is rendered on the Current Device Inventory view for TCR rows that have a linked Coin Dispenser
- [ ] [R10] Every other inventory display of a TCR device label that this story's source supports shows the same suffix rule (Current Inventory; Historic EOD chart, denomination table, CSV export and audit report per `REQ-CI-HEOD` coin-merge criterion) without per-view divergence
- [ ] [R11] The label is not truncated in a way that hides the suffix in existing inventory layouts
- [ ] [R12] Existing Prism design-system components and local UI conventions are used; no new bespoke label component is introduced
- [ ] [R13] The suffix is available to assistive technology as part of the device label text, not only as a visual decoration
- [ ] [R14] No end-customer personal data is added to labels, fixtures, or screenshots (P10)

## API and Integration Acceptance Criteria

- [ ] [R15] The labelling is produced at one defined point (data/read layer or presentation layer) so all consuming views share one implementation, avoiding per-page re-derivation
- [ ] [R16] Any change to the inventory read model respects the existing `ci-service-api.openapi.yaml` contract; existing response fields remain backward-compatible, and a new field (if any) is additive
- [ ] [R17] The existing endpoint `GET /inventory/summary` and any other consumer of the device label are checked for regression; if the label is returned by an API, the response shape change (new field vs. modified label string) is confirmed against the contract before implementation (Validate — see Open Question below)
- [ ] [R18] Page queries remain bound to the user's scope views (`acc_v_user_device_scope` / `acc_v_user_location_scope`, joined on `user_id`); labelling does not bypass or widen branch/device-model scope (fail-closed)
- [ ] [R19] No change is made to source-system feeds, connectors, or ingestion to implement this story

## Business Logic and Data Acceptance Criteria

- [ ] [R20] The rule "TCR with a linked Coin Dispenser → label ends with `(+ coins)`" is implemented as a single deterministic rule applied to device type = TCR only
- [ ] [R21] Coin Dispenser cash remains rolled into the linked TCR's figures through the existing rollup (`cash.v_device_rollup` / `cash_*` views); this story does not alter rollup arithmetic
- [ ] [R22] The stored device label/name is not mutated in `ref_device`; the suffix is a derived display value, so it cannot be double-applied or persisted into exports as part of the base name
- [ ] [R23] The suffix is applied exactly once (idempotent) even when a label passes through multiple layers or exports
- [ ] [R24] Devices not of type TCR (ATMs, kiosk recyclers, standalone Coin Dispensers) never receive the suffix from this rule
- [ ] [R25] Handling of kiosk recyclers (how they are labelled or excluded on pages) is NOT decided by this story and is referenced as an Open Question; it must not be implemented as an assumption
- [ ] [R26] Edge cases covered: TCR with no link, TCR with a closed/expired link, TCR with a link whose child is not a Coin Dispenser, label already ending in `(+ coins)`

## Non-Functional Acceptance Criteria

- [ ] [R27] Security and permission behavior is unchanged: labels are returned only for devices within the caller's scope; Service Provider model-scoping (fail-closed) still applies
- [ ] [R28] No new audit, logging, or PII exposure is introduced; logs carry only KBOP user id and correlation id
- [ ] [R29] Labelling adds no unacceptable cost to inventory page queries (no per-row N+1 lookups for link state; link data is joined or batched)
- [ ] [R30] Golden Repo terminology is applied: "TCR", "Coin Dispenser", "device label", "linked", with Coin Dispensers rolled into the linked TCR (`page-and-widget-catalog.md`, `req-historic-eod-inventory.md`, `architecture-overview.md`)
- [ ] [R31] The implementation does not introduce an unrelated domain, new entity, or new configuration setting
- [ ] [R32] Code extends existing modules per `code-repo-baseline.md` (e.g., the existing `inventory/db/` path behind `GET /inventory/summary`) rather than re-planning Built items
- [ ] [R33] Tests or verification steps cover the highest-risk behavior: (a) TCR with linked Coin Dispenser shows suffix, (b) TCR without link shows no suffix, (c) suffix appended not replacing, (d) link ended removes suffix, (e) suffix present in every supported display surface; tests use synthetic seeded data via the harness (`dev/ci.sh`, seed sets) per `harness-intent.md`

## Traceability

- [ ] [R34] Every implemented change maps back to US AF-106 acceptance criteria, `REQ-CI-HEOD` (coin-merge criterion: "TCR device labels are suffixed with '(+ coins)'"), or the Page and Widget Catalog device-scope statements
- [ ] [R35] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R36] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R37] Source References cited for this feature: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md`, `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`, `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md` (D-A10, D-B21), `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`

## Assumptions

### ASM-1
- [R38] Statement: The suffix is a derived display value computed from the device link data and is not persisted into the stored device name/label.
- [R39] Source: User story AF-106 ("The suffix is added to the existing device label and does not replace it"); `architecture-overview.md` principle P11 (derived values computed at request time).
- [R40] Rationale: Keeps the base label authoritative, makes link changes take effect immediately, and prevents duplicate suffixes in exports.
- [R41] Potential impact: If Product intends a persisted label, the data model and export behavior differ.
- [R42] Confidence: medium
- [R43] Recommended resolution: Confirm with the architecture owner that labelling is derived at read time.

### ASM-2
- [R44] Statement: "Wherever the TCR's device label is displayed in the inventory" is implemented for Current Device Inventory plus the Historic EOD Inventory surfaces already specified to merge coins (chart, denomination table, CSV export, audit report).
- [R45] Source: AF-106 Acceptance Criteria; `REQ-CI-HEOD` coin-merge criterion; `page-and-widget-catalog.md` (coin rollup scope per page).
- [R46] Rationale: These are the source-stated places where Coin Dispensers are merged into the linked TCR; other pages (e.g., Overstock) exclude Coin Dispensers and are not listed in the story.
- [R47] Potential impact: Pages not covered here may later need the same suffix.
- [R48] Confidence: medium
- [R49] Recommended resolution: Product Owner confirms the exact list of inventory surfaces.

### ASM-3
- [R50] Statement: A "linked Coin Dispenser" means an active `ref_device_link` row (open link, no `effective_to`) whose child is a Coin Dispenser device type.
- [R51] Source: `ddl-deviations.md` D-A10 and D-B21 (one active child per link; current inventory takes each coin device's open link).
- [R52] Rationale: The design states current inventory uses the open link; the story does not define "linked" more precisely.
- [R53] Potential impact: Historic views may need the link effective on the historical business date rather than the current link.
- [R54] Confidence: low
- [R55] Recommended resolution: Architecture owner confirms whether Historic EOD uses current or date-effective link state for the suffix.

## Notes

- [R56] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R57] Mark an item complete only after verifying actual implementation code and behavior.
- [R58] **Open Question (non-blocking, do not implement as assumption):** How kiosk recyclers (family `tcr`, `is_kiosk`, per `extension-points.md`) are labelled or excluded on pages is an open Product decision per the story's Technical Considerations. This story must not decide it.
- [R59] **Open Question (Validate):** Whether the suffix is returned by `ci-service` as part of the label string or as a separate field is not stated in the supplied `ci-service-api.openapi.yaml` excerpt (truncated). Confirm against the full contract before choosing; do not invent endpoints or fields.
- [R60] Scope exclusion: inventory rollup itself and exclusion of standalone Coin Dispenser entries are out of scope for this story.