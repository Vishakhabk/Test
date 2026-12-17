# Feature: As a cash operations user, I want child rows deleted in iQ to be removed from CI so that counts and amounts are not over-counted
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash Intelligence (CI) reads tables that iQ holds. Today, when a child row is deleted in iQ and CI is not told, CI keeps counting that row, so the counts and amounts it shows for a device and business day are overstated. S4 sends a delete for every change-tracked table, but iQ drops these deletes except for devices (`sync_deleted`) and open downtime rows, so a deleted child row can remain in CI indefinitely.

This feature makes CI honour deletes of child rows in each **new** table that CI reads from iQ. A child row deleted in iQ is no longer counted in CI after the next sync. Rows not deleted keep their values. The nightly source-count and content-digest reconciliation against iQ detects any delete that was not synced, raises an alarm, marks the affected days incomplete and requests a backfill; after the backfill, the days match and are no longer marked incomplete.

The expected outcome for a cash operations user is that device and business-day counts and amounts in CI match what is held in iQ, with no over-counting from deleted rows.

## Scope

**In scope**
- Carrying deletes of child rows from iQ to CI for each new table that CI reads.
- Removing or excluding a deleted child row from the counts and amounts CI shows for its device and business day.
- Leaving non-deleted child rows counted with unchanged values.
- Nightly source-count and content-digest checks against iQ, per client, collection and business day, that confirm deleted rows are no longer counted.
- On a difference: raising an alarm, marking the affected days incomplete and requesting a backfill; clearing the incomplete mark after a matching backfill.

**Out of scope**
- Change-tracking of tables that CI does not read.
- Changes to the existing handling of deletes for devices and open downtime rows (already retained by iQ), except where a new table needs the same behaviour.
- New pages or UI surfaces (none are stated by the source).
- Delivery timelines or sprint calendars.

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types / admitted job-settings classification: not stated in the source (Open Question OQ-1).
- Platform context from the Golden Repo (cited as configuration/context, not as derived source evidence): CI is an ABS built on the Crossroads Foundation platform; `ci-service` runs as one image with `api` and `jobs` deployment units, and `ci-ingest` handles feed ingestion; the data store is one MySQL 8 database per tenant (`cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`; `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`).
- TDD artifacts are excluded for this generation.

## Actors and Permissions

| Actor | Role in this feature |
|---|---|
| Cash operations user | Beneficiary: sees counts and amounts that no longer include rows deleted in iQ. Read-only with respect to this feature. |
| System (ingestion and reconciliation) | Carries deletes from iQ, recomputes affected device-days, runs the nightly checks, raises the alarm, marks days incomplete, requests and completes the backfill. |

Permissions: the source states no new user-facing permission. Existing CI scoping applies to what a user sees: branch/site scope and fail-closed access per the Golden Repo (`cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`). Who receives the alarm is not stated (OQ-4).

## Feature Development Intent

This is feature-development work on the existing iQ feed path. The behaviour to build or change:
1. For every **new** table CI reads from iQ, deletes of its child rows must reach CI (iQ currently drops them except for devices and open downtime rows).
2. CI must remove or exclude the deleted child row so that it contributes nothing to the counts or amounts for its device and business day.
3. The nightly source-count and content-digest reconciliation must detect any delete that was not synced and drive alarm, incomplete marking and backfill.

The delivered outcome is that CI figures for a device and business day are not over-counted because of deletes made in iQ.

## UI Design & Interaction Contract

No new screens, layouts or interaction behaviour are stated in the source. The visible effect is limited to existing CI figures (counts and amounts per device and business day) no longer including deleted child rows. Existing pages show an "as of" time and the device-day completeness state; how a day marked incomplete is surfaced to the user is not stated (OQ-5).

Where any new text is added, Prism copy conventions apply: sentence case for labels, messages and descriptions, no terminal period on single-phrase labels, and error messages that say how to fix the problem (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`). No new copy is required by the source.

## API Contract

The source states no new user-facing API operation. No endpoint, method or schema is introduced by this feature. The feed contracts it touches are internal and are described by the Golden Repo:
- iQ feed: iQ's Mongo copies (`s4_sync_cfm_*`) and, for the push tier, iQ's Kafka stream (`s4-sync-table`, topic, key and retention to be confirmed) (`.../integrations/freshness-options.md`).
- Copies are keyed by `(client, id)`, and routing to a tenant is on the client name (`.../integrations/freshness-options.md`).

How iQ exposes a delete to CI for a new table (a marker on the Mongo copy, a Kafka tombstone, or another mechanism) is not stated (OQ-2). Any new or changed internal interface must be validated with the iQ team (`.../architecture/open-questions.md` §16 Q3).

## Business Logic & Rules

- **BR-1.** A child row deleted in iQ in a new table that CI reads must not be counted in CI after the next sync.
- **BR-2.** A deleted child row contributes nothing to the counts or amounts CI shows for its device and business day.
- **BR-3.** A child row not deleted in iQ remains counted with unchanged values.
- **BR-4.** A delete changes a touched `(device, business_date)`; per the Golden Repo, daily facts are recomputed for every touched device and business date, so late, re-sent and mutated rows correct the day in place (`.../integrations/freshness-options.md`). The deleted row's device and business day must therefore be recomputed.
- **BR-5.** Nightly, for each client, collection and business day, CI compares the source count and the source content digest against iQ. If either differs because a delete was not synced:
  - an alarm is raised;
  - the affected days are marked incomplete;
  - a backfill is requested.
- **BR-6.** After the backfill completes, the source count and content digest for those days match, and the days are no longer marked incomplete.
- **BR-7.** The reconciliation check kind `source` with `source_object`, and backfill requests/runs, are designed but not yet built (`cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`); building them is a dependency of BR-5 and BR-6.
- **BR-8.** Counts are truth and amounts are derived (principle P4), and every source-fed column has a registered origin (principle P12). Removal of a deleted row must keep derived amounts consistent with the remaining counts (`.../architecture/architecture-overview.md`).
- **BR-9.** Existing delete handling for devices (`sync_deleted`) and open downtime rows (saved as closed at iQ's processing time, flagged approximate) is unchanged (`.../integrations/freshness-options.md`).

## Data Model & Validation

Source-supported data concepts only:
- **Child row** in a new iQ table that CI reads, identified by its source key `(source_instance_id, source_table, source_pk)`, with replays upserting (principle P6) (`.../architecture/architecture-overview.md`).
- **Device-day facts** at grain device × business date (× denomination) (principle P1).
- **Source count and content digest** per client, collection and business day, compared nightly (`check_kind = 'source'`, `source_object`).
- **Incomplete day mark**: the existing device-day completeness indicator (`is_complete`) is the natural vehicle; the source states only "marked incomplete".
- **Backfill request and run**: designed, not yet built.

Validation rules:
- A deleted child row's removal must not alter any non-deleted row.
- Business-date assignment follows the existing per-source rule and is not re-derived (principle P3).
- Digest and count comparison is per client, collection and business day, so both counts and content (including changed values) are covered.

The exact delete representation (hard delete, tombstone, soft-delete flag) and the digest algorithm and fields are not stated (OQ-2, OQ-3). No new fields are invented here.

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | For each new table CI reads from iQ, the system shall carry deletes of its child rows from iQ to CI. |
| FR-2 | After the next sync, a child row deleted in iQ shall not be counted in CI. |
| FR-3 | A deleted child row shall not contribute to the counts or amounts shown for its device and business day. |
| FR-4 | Child rows not deleted in iQ shall remain counted in CI with unchanged values. |
| FR-5 | The system shall recompute the device-day facts for each device and business day touched by a delete. |
| FR-6 | Nightly, the system shall compare the source count and the content digest per client, collection and business day against iQ. |
| FR-7 | If the source count or the content digest differs because a delete was not synced, the system shall raise an alarm. |
| FR-8 | When such a difference is found, the system shall mark the affected days incomplete and request a backfill. |
| FR-9 | After the backfill completes, the source count and content digest for those days shall match and the days shall no longer be marked incomplete. |
| FR-10 | The feature shall apply to every new iQ table that CI reads, and shall not change change-tracking of tables CI does not read. |

## Non-Functional Requirements

- **Idempotency:** replayed delete events and re-run backfills must produce the same result (principle P6).
- **Auditability:** the alarm, the incomplete marking and the backfill are recorded as reconciliation controls, consistent with decision G that every feed run is reconciled against its source (`.../architecture/architecture-overview.md`).
- **Tenant isolation:** deletes and reconciliation are applied only within the routed tenant's database (decision H, routing by client name, unknown clients quarantined) (`.../integrations/freshness-options.md`).
- **Security and data handling:** no new data classes are ingested; the per-feed allowlist and never-ingested lists continue to apply, so delete handling must not widen the read set (`.../architecture/audit-and-security.md`).
- **Freshness:** a delete takes effect on the feed tier's latency: next nightly run for tier A, 5–15 minutes for tier B, seconds for tier C (`.../integrations/freshness-options.md`). Any stricter target is not stated (OQ-6).
- **Performance, availability and retention targets:** none stated for this feature (OQ-6).

## Applicable Engineering Guidance

Non-normative engineering guidance, selected from the Golden Repo; it does not add requirements:
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`: current-state and daily-fact recompute, the iQ delete gap, routing of iQ rows to tenants, and tier latencies.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`: principles P1, P4, P6, P12 and decisions G and H.
- `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`: staging version guard, source-count and content-digest checks, and backfill are designed but not yet built.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: allowlists and never-ingested data.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: ci-ingest staging and recompute are partial; iQ feed readers are not started.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`: iQ simulator and contract-test cases for the harness.

## Acceptance Scenarios

**AS-1: Deleted child row is removed from CI (happy path)**
- Given a child row exists in a new iQ table that CI reads and is counted in CI for a device and business day
- When the row is deleted in iQ and the next sync runs
- Then CI no longer counts the row
- And the counts and amounts for that device and business day exclude it.

**AS-2: Non-deleted rows are unchanged**
- Given several child rows exist for a device and business day, and one is deleted in iQ
- When the next sync runs
- Then the remaining rows are still counted in CI with unchanged values.

**AS-3: Multiple deletes on the same device-day**
- Given two child rows for one device and business day are deleted in iQ
- When the next sync runs
- Then both are excluded and the day's counts and amounts reflect only the remaining rows.

**AS-4: Replayed delete is idempotent**
- Given a delete has already been applied in CI
- When the same delete is received again
- Then CI's figures do not change.

**AS-5: Unsynced delete detected by the nightly check (failure path)**
- Given a delete in iQ was not synced to CI
- When the nightly source-count and content-digest check runs for the client, collection and business day
- Then the count or digest differs
- And an alarm is raised
- And the affected days are marked incomplete
- And a backfill is requested.

**AS-6: Backfill resolves the difference**
- Given days are marked incomplete after a detected difference
- When the backfill completes
- Then the source count and content digest for those days match
- And the days are no longer marked incomplete.

**AS-7: Matching check raises no alarm**
- Given all deletes in iQ have been synced
- When the nightly check runs
- Then the count and digest match, no alarm is raised and no day is marked incomplete.

**AS-8: Changed content detected by digest**
- Given the source count matches but a row's content differs from iQ
- When the nightly check runs
- Then the digest differs and the same alarm, incomplete marking and backfill occur.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-139 / Feature 10752 | FR-1, FR-2, BR-1 | A child row deleted in iQ in a new table that CI reads is no longer counted in CI after the next sync | AS-1, AS-4 |
| AF-139 / Feature 10752 | FR-3, BR-2, BR-4, BR-8 | A deleted child row does not contribute to the counts or amounts CI shows for its device and business day | AS-1, AS-3 |
| AF-139 / Feature 10752 | FR-4, BR-3 | Rows that were not deleted in iQ remain counted in CI with unchanged values | AS-2 |
| AF-139 / Feature 10752 | FR-6, FR-7, BR-5 | When the nightly source count or content digest for a client, collection and business day differs because a delete was not synced, the system raises an alarm | AS-5, AS-8; AS-7 (negative) |
| AF-139 / Feature 10752 | FR-8, BR-5 | When such a difference is found, the affected days are marked incomplete and a backfill is requested | AS-5 |
| AF-139 / Feature 10752 | FR-9, BR-6 | After the backfill completes, the source count and content digest for those days match and the days are no longer marked incomplete | AS-6 |
| AF-139 / Feature 10752 (Out of scope) | FR-10 | Change-tracking of tables that CI does not read is out of scope | Review of table list; no change-tracking added for unread tables |

## Open Questions

1. **OQ-1:** What application types and delivery order apply (user-selected application types / job-settings classification are not provided)?
2. **OQ-2:** How does iQ expose a child-row delete to CI for each new table (Mongo marker or soft-delete, Kafka tombstone, or other), and does the iQ team agree to retain deletes for new tables (§16 Q3)? Which new tables are in scope?
3. **OQ-3:** What fields and algorithm form the content digest, and at what granularity are source count and digest taken (client, collection, business day) for each new table?
4. **OQ-4:** Who receives the alarm, through which channel, and with what severity and response expectation? Is the alarm part of the existing breach-alerting lifecycle or a separate operational alarm?
5. **OQ-5:** How is a day marked incomplete surfaced to a cash operations user in existing pages (indicator, caveat text, exclusion from totals)? Are figures for incomplete days still shown?
6. **OQ-6:** What freshness or latency target applies to a delete taking effect (the PRD gives none; freshness tier is open, Q5), and what retention applies to deleted rows or tombstones, if any?
7. **OQ-7:** Does a delete of a parent row (as opposed to a child row) in a new table need equivalent handling? The source covers child rows only.
8. **OQ-8:** How is a backfill requested and bounded (date range, per client and collection), and what limits apply to concurrent backfills? The backfill request and run tables are designed but not yet built (TM measures in the code repository).
9. **OQ-9:** Is a deleted row physically removed from CI, soft-deleted or excluded by a flag, and is its history retained for audit?
10. **OQ-10:** Do existing devices and open downtime delete behaviours require any change to align with the new mechanism, or remain exactly as they are?

## Source References

- Feature ID / Reference: 10752 ("As a cash operations user, I want child rows deleted in iQ to be removed from CI so that counts and amounts are not over-counted").
- User story: US AF-139 (state New), including its six acceptance criteria and its description (context, current state, desired state, key functionality, out of scope).
- BRD references: none provided in SOURCE CONTEXT.
- Golden Repo files used:
  - `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
  - `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/extension-points.md`