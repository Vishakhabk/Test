# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a cash operations user, I want the emergency indicator on an order detected on first sight so that emergency orders are not lost when requests are purged daily (Feature 10732, User Story AF-119)

## Functional Acceptance Criteria

- [ ] [R1] The `IsEmergency` indicator is evaluated on an order the first time the order is seen (first ingestion), not on later runs
- [ ] [R2] An order whose `IsEmergency` indicator is set on first sight is recorded as an emergency order
- [ ] [R3] An order without the `IsEmergency` indicator on first sight is not recorded as an emergency order
- [ ] [R4] The recorded emergency status remains available for the order after its originating request is purged
- [ ] [R5] An order whose request is purged before a later run still carries the emergency status detected on first sight
- [ ] [R6] Primary path (indicator set on first sight), alternate path (indicator absent on first sight), and the purge-before-later-run path are each observable in application behavior
- [ ] [R7] The emergency status recorded on first sight is not overwritten or cleared by a later run that no longer finds the purged request or its indicator
- [ ] [R8] Re-reading or replaying the same order is idempotent and does not create duplicate emergency records (consistent with source-keyed idempotent ingestion, P6 in `cash-intelligence/architecture/architecture-overview.md`)
- [ ] [R9] Changing how orders are archived into history tables is not implemented here (out of scope; covered by the daily archiving story)

## UI Acceptance Criteria

- [ ] [R10] No new screen, widget, or interaction is implemented for this story; the source defines no UI behavior for the emergency indicator
- [ ] [R11] Where the recorded emergency status is surfaced on any existing page, display text uses sentence case and Golden Repo/Prism conventions (`global/03-engineering-architecture/prism-naming-and-casing.md`)
- [ ] [R12] Any UI surfacing of emergency status is blocked pending OQ-1 (it must not be implemented as an assumption)

## API and Integration Acceptance Criteria

- [ ] [R13] The `IsEmergency` indicator is read from the order source at first ingestion, using only columns allowed by the feed's field allowlist (`cash-intelligence/architecture/audit-and-security.md`)
- [ ] [R14] The Cash Optimizer order path follows the existing connector/ingestion pattern: windowed read, staging, then recompute (`cash-intelligence/integrations/freshness-options.md`; `automation-cash-intelligence/05-delivery/code-repo-baseline.md`)
- [ ] [R15] Order tables with a usable `UpdatedOn` watermark are handled per the freshness design; other tables are re-read over the sliding window and diffed against staging
- [ ] [R16] Existing API contracts (`cash-intelligence/architecture/ci-service-api.openapi.yaml`) remain backward-compatible; any new endpoint or field for emergency status is blocked pending OQ-2
- [ ] [R17] Extends the existing ingestion code (`services/ci-ingest/`, `connectors/co-connector/`) rather than re-planning Built items, per the code repository baseline

## Business Logic and Data Acceptance Criteria

- [ ] [R18] Emergency status is persisted as a field of CI's own stored order record at first sight, independent of the transient request/staging row that is purged daily
- [ ] [R19] The persisted emergency status carries a value-origin per the "every value has a registered origin" principle (P12) and is registered in the lineage register (`cash-intelligence/data/lineage-register.md`)
- [ ] [R20] Persistence follows tenant-database conventions: `tenant_id` on the row, source-keyed natural key, versioned/history behavior per MySQL implementation patterns (§15)
- [ ] [R21] The first-sight determination is made once per order; later runs do not re-derive or flip the recorded status
- [ ] [R22] Any schema change is delivered as a Flyway changeset in `db/tenant/` with grants updated to match `tests/db/expected_grants.txt`, and is recorded in the DDL deviations register if it departs from the design (`cash-intelligence/data/ddl-deviations.md`)
- [ ] [R23] Edge cases are covered: order seen for the first time after its request was already partly purged; the same order appearing in two consecutive runs; an order never seen before its request is purged (see OQ-3)
- [ ] [R24] The exact order entity, table and column that hold the emergency status are not invented; they follow the architecture or are resolved via OQ-1

## Non-Functional Acceptance Criteria

- [ ] [R25] No end-customer personal data, free text, or non-allowlisted columns are ingested while reading the indicator (`audit-and-security.md`, P10)
- [ ] [R26] Ingestion remains tenant-isolated (one database per tenant); rows route only to the owning tenant's database
- [ ] [R27] Reconciliation controls still cover the order feed after the change: no silent loss of emergency status between source and CI (decision G, reconciliation in §5.3)
- [ ] [R28] Any admin-facing change that affects the audit trail writes its audit row in the same transaction (`audit.audit_log` rules)
- [ ] [R29] Golden Repo terminology is applied where this feature touches that domain (order, emergency, request, purge, first sight) per `01-business-product/glossary.md` and `01-business-product/business-rules.md`
- [ ] [R30] The implementation does not introduce an unrelated domain (no new forecasting, alerting, or archiving behavior)
- [ ] [R31] Tests cover the highest-risk behavior: first-sight detection, survival after purge, no false positives, and replay idempotency (service/integration tests using seeded data via `dev/ci.sh`; the harness is the developer verification path per DEC-031)
- [ ] [R32] Seed/fixture data used for tests is synthetic only, with no real client or personal data

## Traceability

- [ ] [R33] Every implemented change maps back to AF-119 acceptance criteria and to the cited Golden Repo references
- [ ] [R34] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R35] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

**Open Questions (must not be implemented as assumptions)**

- [R36] **OQ-1 (BLOCKING)**: Which stored order entity, table and column hold the recorded emergency status, and which source system and table supplies `IsEmergency` (Cash Optimizer order tables vs another feed)? The source states no table/column names; the Golden Repo shows no registered origin for an emergency indicator.
- [R37] **OQ-2**: Is the emergency status exposed through any existing or new API field or page (e.g. cash order management)? The story defines no consumer of the recorded status.
- [R38] **OQ-3**: How is the emergency status handled for an order whose request is purged before CI ever sees it (a source-side gap that first-sight detection cannot cover)? No source behavior is defined.
- [R39] **OQ-4**: Should emergency status ever be cleared or corrected if a later run shows a different indicator value, or is it strictly write-once?

## Assumptions

- [R40] (none)

## Notes

- [R41] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R42] Mark an item complete only after verifying actual implementation code and behavior.
- [R43] Source References: `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`, `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`, `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`, `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`, `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`, `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`.