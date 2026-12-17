# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a cash operations user, I want child rows deleted in iQ to be removed from CI so that counts and amounts are not over-counted (Feature 10752; User Story AF-139)

## Functional Acceptance Criteria

- [ ] [R1] A child row deleted in iQ, in a new table that CI reads, is no longer counted in CI after the next sync
- [ ] [R2] A deleted child row contributes nothing to the counts or amounts CI shows for its device and business day
- [ ] [R3] Child rows that were not deleted in iQ remain counted in CI with unchanged values
- [ ] [R4] Deletes of child rows are carried from iQ to CI for each new table that CI reads
- [ ] [R5] CI removes or excludes the deleted child row from its figures
- [ ] [R6] Primary path (delete synced, figures corrected), alternate path (no delete, figures unchanged) and failure path (delete not synced, detected by the nightly check) are each covered by tests or verification steps

## UI Acceptance Criteria

- [ ] [R7] Where a page shows counts or amounts for a device and business day, the figures exclude deleted child rows after the next sync
- [ ] [R8] Where a page shows a day marked incomplete, the incomplete state is visible to the user, if the source specifies a UI treatment; the source defines no screen or label for this, so no new screen or wording is invented (see Open Questions)
- [ ] [R9] Any UI text added follows Prism sentence-case conventions for labels, messages and badges, and Title Case for names (`global/03-engineering-architecture/prism-naming-and-casing.md`)
- [ ] [R10] Existing design-system and local UI conventions are followed; no new page is introduced by this feature

## API and Integration Acceptance Criteria

- [ ] [R11] Child-row deletes in each new table that CI reads are consumed from iQ's synced data (the `s4_sync_cfm_*` Mongo copies, or the Kafka `s4-sync-table` stream where the feed tier uses it) per `cash-intelligence/integrations/freshness-options.md`
- [ ] [R12] The implementation does not change source applications (Link/S4, iQ); it works within the constraint that iQ currently drops deletes except for devices and open downtime rows, and handles deletes the source does provide
- [ ] [R13] The nightly source-count and content-digest checks read the source through the same per-feed allowlist as ingestion (`cash-intelligence/architecture/audit-and-security.md`); no new columns or tables outside the allowlist are read
- [ ] [R14] Rows are routed to tenants through `ci_catalog.tenant_key`, and delete handling writes only to the owning tenant's database; rows from an unknown client go to quarantine, never a default database
- [ ] [R15] Existing contracts (the ci-service API contract, ingest interfaces) remain backward-compatible; no endpoint, host, topic or schema is introduced unless stated in the Golden Repo (anything else is marked Validate, see Open Questions)
- [ ] [R16] Replays and re-sent batches remain idempotent, keyed by `(source_instance_id, source_table, source_pk)`

## Business Logic and Data Acceptance Criteria

- [ ] [R17] A delete is applied at the child-row grain and the affected device and business-date facts are recomputed, so counts and amounts reflect the removal (the recompute pattern of `freshness-options.md`: daily facts recomputed for every touched `(device, business_date)`)
- [ ] [R18] Deleted rows are removed or excluded without altering rows that were not deleted
- [ ] [R19] Each nightly reconciliation compares the source count and content digest per client, collection and business day against what CI holds
- [ ] [R20] When the source count or the content digest differs for a client, collection and business day because a delete was not synced, an alarm is raised
- [ ] [R21] When such a difference is found, the affected days are marked incomplete and a backfill is requested
- [ ] [R22] After the backfill completes, the source count and content digest for those days match and the days are no longer marked incomplete
- [ ] [R23] Reconciliation and backfill behavior builds on the designed reconciliation model (`check_kind = 'source'`, `source_object`, backfill requests and runs). The Golden Repo lists these as designed but not yet built (DEC-026, TM-08); implementation extends what is designed and does not re-plan built items (`automation-cash-intelligence/05-delivery/code-repo-baseline.md`, `cash-intelligence/data/ddl-deviations.md`)
- [ ] [R24] Money remains `DECIMAL(19,4)` and counts remain the source of truth, with amounts derived (principle P4); the correction does not introduce imputed values (principle P12, no made-up data)
- [ ] [R25] Out of scope is respected: no change-tracking is added for tables that CI does not read

## Non-Functional Acceptance Criteria

- [ ] [R26] Delete handling, recompute and reconciliation are tenant-isolated: one database per tenant, `tenant_id` leading the keys, and no cross-tenant reads or writes
- [ ] [R27] The append-only audit guarantee is unaffected; any new audit rows go through the existing audit path (`audit.audit_log` with hash chain) and no application account gains DROP or TRUNCATE
- [ ] [R28] Application logs for delete handling carry correlation ids and no end-customer or staff personal data (`audit-and-security.md`)
- [ ] [R29] The alarm for an undetected delete is observable by operators through CI's existing alerting and observability path; the source specifies no new channel or recipient (see Open Questions)
- [ ] [R30] Reconciliation and backfill do not block ingestion of other feeds or tenants and respect the existing job lease and epoch-fence model (`deployment-and-scaling`, §14.2)
- [ ] [R31] Golden Repo terminology (client, collection, business day, device, child row, backfill) and the freshness tiers (A daily, B micro-batch, C push) are applied; the behavior works on the same schema across all three tiers
- [ ] [R32] The implementation does not introduce an unrelated domain or unneeded tables
- [ ] [R33] Tests or verification steps cover the highest-risk behavior: delete synced and figures corrected, non-deleted rows unchanged, missed delete detected by count mismatch, missed delete detected by digest mismatch with matching counts, backfill clearing the incomplete flag, and idempotent replay. These run on the developer harness (`dev/ci.sh`, seed sets, the iQ simulator) with synthetic data only

## Traceability

- [ ] [R34] Every implemented change maps back to a user-story acceptance criterion of AF-139 or to the Golden Repo sources cited in Source References
- [ ] [R35] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in `specs/<slug>/assumptions.md` (no Open Question is silently assumed)
- [ ] [R36] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R37] Source References are cited for: `cash-intelligence/integrations/freshness-options.md`, `cash-intelligence/architecture/audit-and-security.md`, `cash-intelligence/data/ddl-deviations.md`, `automation-cash-intelligence/05-delivery/code-repo-baseline.md`, `automation-cash-intelligence/05-delivery/harness/harness-intent.md`, `global/03-engineering-architecture/prism-naming-and-casing.md`

## Open Questions (do not implement as assumptions)

- [ ] [R38] **Which new tables?** The source says "any new table that CI reads" but names none. Which child tables and parent-child relationships are in scope must not be assumed; confirm the list before implementing per-table delete handling
- [ ] [R39] **Delete transport and iQ change.** `freshness-options.md` states iQ drops deletes except for devices and open downtime rows and that keeping deletes on more tables is "asked of iQ" (they may be visible on Kafka, unverified). Whether iQ will persist these deletes, and through what mechanism (tombstone, soft-delete flag, Kafka message), is unresolved and must not be assumed
- [ ] [R40] **Removal semantics.** The source says CI "removes or excludes" the deleted child row. Hard delete versus soft-exclude, and whether history tables retain the deleted row, is not decided
- [ ] [R41] **Digest definition.** The content digest's algorithm, grain (per client, collection, business day) and which columns it covers are not specified in the source; the Golden Repo lists source-count and content-digest checks as designed but not built
- [ ] [R42] **Alarm destination.** The alarm's channel, recipients, severity and whether it creates a breach are not specified
- [ ] [R43] **Incomplete-day treatment.** How days marked incomplete are surfaced on pages (label, exclusion from totals, "as of" note) is not specified
- [ ] [R44] **Backfill mechanics.** Who or what executes the requested backfill, its window, retry and failure behavior are not specified beyond the designed backfill requests and runs
- [ ] [R45] **Delete-handling latency** per freshness tier is not specified; the PRD has no freshness target (§16 Q5)

## Assumptions

- [R46] (none)

## Notes

- [R47] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in `specs/<slug>/assumptions.md`; blocking questions must instead hold the feature at needs-clarification.
- [R48] Mark an item complete only after verifying actual implementation code and behavior.
- [R49] The Golden Repo records the staging version guard, reconciliation checks and backfill as designed but not yet built (DEC-026); extend the code repository's built items and name the temporary measures (`TM-nn`) a story removes.