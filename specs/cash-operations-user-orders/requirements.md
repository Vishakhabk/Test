# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a cash operations user, I want orders archived into history tables every day so that order history stays available after daily purges (Feature 10731, User Story AF-118)

**Source References**:
- [R1] cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md
- [R2] cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md
- [R3] cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md
- [R4] cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md
- [R5] cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md
- [R6] cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md

## Functional Acceptance Criteria

- [ ] [R7] The system archives orders into history tables once every day (scheduled job in the `jobs` unit or the maintenance unit; the exact unit and schedule are not stated in the source, see Open Question OQ-1)
- [ ] [R8] Orders purged from the live order requests remain queryable in the history tables after the daily purge
- [ ] [R9] Archiving is idempotent: re-running a day's archive does not duplicate or corrupt history rows
- [ ] [R10] For each source table or collection, a source-checked row count is recorded for every row inside the run's window that is in staging after the run, whether the run wrote it or found it unchanged
- [ ] [R11] For CO feeds, the source-checked count equals the connector's run-complete count for that table
- [ ] [R12] When a source-checked count or content digest differs from the source, an alarm is raised, the affected days are marked incomplete, and a backfill is requested
- [ ] [R13] Primary path (successful archive), alternate path (re-run or late-arriving rows), and failure path (count/digest mismatch) are each covered

## UI Acceptance Criteria

- [ ] [R14] No new screen is required by the source for this story; confirm no UI work is implemented beyond what the Acceptance Criteria require
- [ ] [R15] If any message or label is surfaced to users (for example an incomplete-day indicator), it follows Prism sentence-case rules (prism-naming-and-casing.md) and is not implemented until the source defines it (see Open Question OQ-4)

## API and Integration Acceptance Criteria

- [ ] [R16] No new API endpoint is introduced; none is stated in the source
- [ ] [R17] Source-count checks use the connector's run-complete count for CO feeds; for iQ, the nightly sweep compares counts and content digests per client, collection and business day, and the weekly sweep compares retained digests over iQ's full history
- [ ] [R18] Existing contracts (`/session`, `/session/tenants`, `/inventory/summary`) remain backward-compatible
- [ ] [R19] The extension builds on existing staging/reconciliation and job code per code-repo-baseline.md, extending the "Partial" items rather than replanning "Built" items
- [ ] [R20] The check kind `source` / `source_object` reconciliation and backfill requests/runs (designed, not yet built per ddl-deviations.md) are implemented only to the extent this story requires

## Business Logic and Data Acceptance Criteria

- [ ] [R21] History tables for orders exist in the tenant database with `tenant_id` leading the primary key and money as `DECIMAL(19,4)` where applicable
- [ ] [R22] History tables for orders are partitioned fact/history tables eligible for maintenance-account partition management (see Open Question OQ-2 on partitioning)
- [ ] [R23] Audit log is append-only: the application account holds INSERT only, and any attempted UPDATE or DELETE on an audit row is rejected by triggers
- [ ] [R24] Each audit row stores a SHA-256 hash of the previous hash followed by the row's canonical form (canonical form as defined in audit-and-security.md: field order, length-prefixed UTF-8, `~` for NULL, UTC millisecond timestamp)
- [ ] [R25] A tenant's first audit row uses 32 zero bytes as `prev_hash`, or the archived head hash after re-onboarding
- [ ] [R26] Audit rows written by the maintenance account (offboarding and re-onboarding genesis rows) are stored as `system` rows stamped and hashed by the triggers
- [ ] [R27] The maintenance job anchors each tenant's chain head (last audit id and hash) in the tenant's locked archive every day
- [ ] [R28] Retention never drops audit log partitions
- [ ] [R29] Late, re-sent and mutated rows correct the affected day in place rather than creating duplicates

## Non-Functional Acceptance Criteria

- [ ] [R30] No application, ETL or job account holds DROP or TRUNCATE privileges on any table, so TRUNCATE cannot bypass the audit triggers
- [ ] [R31] Partition creation and dropping for month partitions runs only under the separate maintenance account, which is not used by the API or by feeds
- [ ] [R32] The maintenance account holds ALTER, CREATE, INSERT and DROP only on the partitioned fact and history tables, and has no such privileges on `audit.audit_log` or `audit.chain_head`
- [ ] [R33] Grants match `tests/db/expected_grants.txt` and `V1_85__grants.sql` is updated consistently
- [ ] [R34] Tenant isolation holds: archive rows are written only to the owning tenant's database
- [ ] [R35] No end-customer personal data is archived; source free text and non-allowlisted fields are never read
- [ ] [R36] Observability: alarms for count/digest mismatches are raised and log lines carry the correlation id, never email or tokens
- [ ] [R37] Tests cover the highest-risk behavior: privilege checks (no DROP/TRUNCATE), audit append-only rejection, hash-chain verification, chain-head anchoring, source-count reconciliation mismatch, and purge-then-query of history. These are developer-run on the harness (`dev/ci.sh test-db`, `test-quick`) using synthetic data only
- [ ] [R38] Golden Repo terminology (tenant, device, business date, staging, reconciliation) is used where this feature touches those concepts, and no unrelated domain is introduced

## Traceability

- [ ] [R39] Every implemented change maps back to AF-118 Acceptance Criteria and the cited Golden Repo sections (audit-and-security.md, §5 ingestion/reconciliation as summarized in architecture-overview.md and freshness-options.md, ddl-deviations.md)
- [ ] [R40] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R41] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Open Questions (must not be implemented as assumptions)

- [R42] OQ-1: The source does not name the table(s) holding "order requests" or the history tables, the daily schedule time, or which unit (jobs vs maintenance) runs the archive. Do not invent table names or schedule; resolve before implementing the archive job.
- [R43] OQ-2: Whether the order history tables are partitioned by month (and thus managed under the maintenance account) is not stated; the privilege criteria assume only "partitioned fact and history tables".
- [R44] OQ-3: The mechanism and cadence for the weekly iQ digest sweep, backfill request/run structures, and the alarm channel are designed but not yet built (TEMPORARY-MEASURES / ddl-deviations.md); their exact shape must come from the architecture owner.
- [R45] OQ-4: How "incomplete days" are surfaced to users (if at all) is not defined in the source.

## Assumptions

- [R46] (none)

## Notes

- [R47] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R48] Mark an item complete only after verifying actual implementation code and behavior.
- [R49] This feature is the "archiving" work-item group of a monolith with TDD artifacts excluded; do not generate TDD test artifacts, delivery timelines, or sprint calendars.