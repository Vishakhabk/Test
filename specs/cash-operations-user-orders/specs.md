# Feature: As a cash operations user, I want orders archived into history tables every day so that order history stays available after daily purges
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash operations users need order history to remain available after the live order requests are purged each day. This feature archives orders into history tables once every day, so purged orders stay queryable from those tables.

The archive sits next to a tamper-resistant data-protection model that this feature must also deliver: a restricted database privilege model (no DROP or TRUNCATE for application, ETL or job accounts), a separate maintenance account for partition management, an append-only audit log with a per-tenant SHA-256 hash chain, a daily anchor of each tenant's chain head in the tenant's locked archive, and a per-run source-count check that compares each feed's row count per source table with the source and raises an alarm and requests a backfill when they differ.

Expected outcome: order history survives daily purges, the archive and audit data cannot be silently altered or removed, and gaps between staging and the source are detected and repaired.

## Scope

**In scope**
- Daily archiving of orders into history tables, with purged orders remaining queryable there.
- The database privilege model for application, ETL, job and maintenance accounts on the partitioned fact and history tables and on the audit log and audit chain head.
- The append-only audit log: INSERT-only application access, rejection of UPDATE and DELETE, per-tenant SHA-256 hash chain, system rows written by the maintenance account.
- Daily anchoring of each tenant's audit chain head (last audit id and hash) in the tenant's locked archive.
- Source-count checks per source table or collection after each feed run, including the CO run-complete count equality rule, and the alarm, incomplete-day marking and backfill request on mismatch.
- Retention rule that never drops audit log partitions.

**Out of scope** (not stated as part of this feature)
- Order-purge behavior itself and the live order request model.
- A user-facing screen or API for querying order history (none is specified; see Open Questions).
- Building the staging version guard, retention, backfill runs and the source-count reconciliation checks beyond what this feature's acceptance criteria require. The Golden Repo records these as designed but not yet built (DEC-026).
- The iQ nightly and weekly digest sweeps beyond the count and digest comparison named in the acceptance criteria.
- TDD test artifacts and delivery timelines (generation constraints).

## Application Type & Platform Context

- User-selected architecture style: monolith.
- User-selected application types / admitted job-settings classification: none provided in the source. The only platform hint is a non-normative heuristic ("api-service"), which is not treated as configuration or evidence. See Open Questions.
- The Golden Repo describes the database as MySQL 8 with one database per tenant, so the privilege and audit rules apply per tenant database (`cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`).

## Actors and Permissions

| Actor | Permissions required by this feature |
|---|---|
| Cash operations user | Benefits from order history remaining available. The mechanism by which this user queries history is not specified (Open Questions). |
| Application account (API/service) | Audit log: INSERT only. No DROP or TRUNCATE on any table. Not used for partition maintenance. |
| ETL or job accounts (including feeds) | No DROP or TRUNCATE on any table. Not used for partition maintenance. |
| Maintenance account | Separate account, not used by the API or by feeds. Holds ALTER, CREATE, INSERT and DROP only on the partitioned fact and history tables. Holds no such privileges on the audit log or the audit chain head. May insert its own `system` audit rows. |
| Verifier (maintenance job and archive) | Recomputes and checks the audit hash chain using shared service code. |

## Feature Development Intent

This is feature-development work: build the daily orders-to-history archive and the controls that keep archived and audit data tamper-resistant and complete. The delivered behavior is:
1. Orders are archived into history tables once every day, ahead of or independent of the daily purge, so history stays queryable.
2. Database privileges are set so that TRUNCATE and DROP cannot bypass the audit triggers.
3. The audit log is append-only and hash-chained per tenant, and each tenant's chain head is anchored daily in its locked archive.
4. Each feed run's source-checked counts are recorded and compared with the source, with alarm and backfill on mismatch.

## UI Design & Interaction Contract

The source specifies no screens, layouts, navigation, copy or interaction behavior for this feature. No UI contract is defined. Whether and how order history is exposed in the UI is an Open Question. If a UI is later added, the Golden Repo Prism naming and casing rules (names in Title Case, ordinary-language text in sentence case, no trailing colons or terminal periods on labels, errors that say how to fix the problem) would apply (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`).

## API Contract

The source defines no API operations, inputs, outputs or errors for this feature. No endpoint, method or schema is specified for querying history tables, triggering the archive or requesting a backfill. See Open Questions.

## Business Logic & Rules

1. **Daily archive.** The system archives orders into history tables once every day. Orders purged from the live order requests remain queryable in the history tables.
2. **No DROP/TRUNCATE.** No application, ETL or job account holds DROP or TRUNCATE privileges on any table, so TRUNCATE cannot bypass the audit triggers (TRUNCATE requires the DROP privilege).
3. **Partition maintenance.** Creating and dropping month partitions runs only under a separate maintenance account that the API and feeds never use.
4. **Maintenance grants.** The maintenance account holds ALTER, CREATE, INSERT and DROP only on the partitioned fact and history tables, and has no such privileges on the audit log or the audit chain head.
5. **Retention.** Retention never drops audit log partitions.
6. **Append-only audit.** The application account can only INSERT into the audit log. Any attempted UPDATE or DELETE on an audit row is rejected (by triggers).
7. **Hash chain.** Each audit row stores a SHA-256 hash of the previous hash followed by the row's canonical form, so a verifier can detect tampering. The chain is per tenant. A tenant's first row uses 32 zero bytes as the previous hash, or the archived head hash after re-onboarding. The previous hash is never NULL.
8. **System rows.** Audit rows written by the maintenance account (such as offboarding and re-onboarding genesis rows) are stored as system rows, stamped and hashed by the triggers like any other row.
9. **Chain-head anchor.** The maintenance job anchors each tenant's chain head (last audit id and hash) in the tenant's locked archive every day.
10. **Source-checked count.** For each source table or collection, the system records a source-checked row count of every row inside the run's window that is in staging after the run, whether the run wrote it or found it unchanged.
11. **CO equality.** For CO feeds, the source-checked count must equal the connector's run-complete count for that table.
12. **Mismatch handling.** When a source-checked count or content digest differs from the source, the system raises an alarm, marks the affected days incomplete and requests a backfill.
13. **iQ sweeps (context from the story description).** For iQ, a nightly sweep compares counts and content digests per client, collection and business day, and a weekly sweep compares the retained digests over iQ's full history. The acceptance criteria do not state iQ-specific behavior, so the detail is limited to this description.

## Data Model & Validation

Only source-supported structures are listed; no additional fields are invented.

**Audit log** (Golden Repo `audit-and-security.md`)
- `audit.audit_log`: `audit_id` (BIGINT, allocated by the insert trigger), `tenant_id`, `occurred_at` (DATETIME(3), stamped by the trigger), `actor_type`, `actor_user_id`, `action`, `entity_type`, `entity_id`, `detail_json` (text, JSON_VALID), `prev_hash` (BINARY(32), never NULL), `row_hash` (BINARY(32)).
- `audit.chain_head`: `tenant_id` (PK), `last_audit_id`, `last_hash`; locked by the insert trigger to serialize inserts.

**Validation rules**
- `row_hash` = SHA-256 of `prev_hash` followed by the row's canonical form. The canonical form is defined in the Golden Repo (fields `tenant_id`, `audit_id`, `occurred_at`, `actor_type`, `actor_user_id`, `action`, `entity_type`, `entity_id`, `detail_json` in that order, each as its UTF-8 byte length, a colon and its bytes, or `~` for NULL; `occurred_at` as UTC `YYYY-MM-DDTHH:MM:SS.mmmZ`).
- No caller chooses `audit_id` or `occurred_at`; the trigger allocates them.
- UPDATE or DELETE on an audit row is rejected.
- First-row `prev_hash` is 32 zero bytes, or the archived head hash after re-onboarding.

**Archive and history**
- The names and columns of the order history tables are not specified in the source (Open Questions).
- The audit archive is a database (`ci_audit_archive`) locally and in CI as a stand-in for the tenant's S3 bucket under Object Lock (deviation D-A4).

**Reconciliation records**
- Per source table or collection: a source-checked row count per run window and a content digest. Their storage shape (`check_kind = 'source'`, `source_object`) is designed but not yet built (DDL deviations register, DEC-026).

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | The system shall archive orders into history tables once every day. |
| FR-2 | Orders purged from the live order requests shall remain queryable in the history tables. |
| FR-3 | No application, ETL or job account shall hold DROP or TRUNCATE privileges on any table. |
| FR-4 | Month-partition creation and dropping shall run only under a separate maintenance account not used by the API or by feeds. |
| FR-5 | The maintenance account shall hold ALTER, CREATE, INSERT and DROP only on the partitioned fact and history tables, and no such privileges on the audit log or the audit chain head. |
| FR-6 | Retention shall never drop audit log partitions. |
| FR-7 | The application account shall have INSERT-only access to the audit log, and any attempted UPDATE or DELETE on an audit row shall be rejected. |
| FR-8 | Each audit row shall store a SHA-256 hash of the previous hash followed by the row's canonical form. A tenant's first row shall use 32 zero bytes as previous hash, or the archived head hash after re-onboarding. |
| FR-9 | Audit rows written by the maintenance account shall be stored as system rows stamped and hashed by the triggers. |
| FR-10 | The maintenance job shall anchor each tenant's chain head (last audit id and hash) in the tenant's locked archive every day. |
| FR-11 | For each source table or collection, the system shall record a source-checked row count of every row inside the run's window that is in staging after the run, whether written by the run or found unchanged. |
| FR-12 | For CO feeds, the source-checked count shall equal the connector's run-complete count for that table. |
| FR-13 | When a source-checked count or content digest differs from the source, the system shall raise an alarm, mark the affected days incomplete and request a backfill. |

## Non-Functional Requirements

- **Integrity / tamper resistance:** the audit hash chain lets a verifier detect tampering; the append-only guarantee rests on privileges as well as triggers because TRUNCATE bypasses rejecting triggers.
- **Security / least privilege:** separate maintenance account; no DROP or TRUNCATE for application, ETL or job accounts; maintenance account excluded from the audit log and chain head.
- **Auditability:** every audit row is stamped and hashed by triggers; callers cannot choose `audit_id` or `occurred_at`.
- **Completeness and observability:** alarm, incomplete-day marking and backfill request on any count or digest mismatch.
- **Compliance:** the Golden Repo marks the audit and security content as requiring Kinective Legal review; the audit guarantee depends on these grants.
- **Tenant isolation:** one database per tenant, `tenant_id` on every row, and the hash chain per tenant.
- Performance targets, archive run windows and retention periods for history tables are not stated (Open Questions).

## Applicable Engineering Guidance

Non-normative engineering guidance from the selected Golden Repo; none of it is promoted to a requirement beyond what the acceptance criteria already state.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md` (non-normative): append-only audit log design, canonical form for hashing, privilege model, archive under Object Lock, and the note that the audit guarantee depends on these grants.
- `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md` (non-normative): the audit archive is a database stand-in (D-A4), the audit trigger allocates `audit_id` and `occurred_at` (D-B11), no audit purge procedure exists (D-B9), and the source-count and content-digest checks plus backfill are designed but not yet built (DEC-026).
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md` (non-normative): CO has no change tracking, so CO feeds re-read a sliding `LoadDate` window and diff against staging.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` (non-normative): the existing maintenance unit already verifies and archives the audit chain, and this feature extends it rather than rebuilding it. Daily chain-head anchoring and the source-count checks fall in its named gaps (TM-10, TM-08, TM-16).

## Acceptance Scenarios

**AS-1 Daily archive (happy path)**
- Given orders exist in the live order requests
- When the daily archive runs
- Then those orders are present in the history tables

**AS-2 Purged orders remain queryable**
- Given an order has been purged from the live order requests
- When the history tables are queried for that order
- Then the order is returned

**AS-3 No DROP/TRUNCATE**
- Given any application, ETL or job account
- When it attempts DROP or TRUNCATE on any table
- Then the statement is refused for lack of privilege

**AS-4 Maintenance account separation**
- Given partition create or drop is required
- When it runs
- Then it runs under the maintenance account and the API and feeds do not use that account

**AS-5 Maintenance grant boundary**
- Given the maintenance account
- When it attempts ALTER, CREATE, INSERT or DROP on the audit log or the audit chain head
- Then the statement is refused, while the same operations on the partitioned fact and history tables are permitted

**AS-6 Retention never drops audit partitions**
- Given the retention process runs
- When it evaluates partitions
- Then audit log partitions are never dropped

**AS-7 Append-only audit**
- Given the application account
- When it attempts UPDATE or DELETE on an audit row
- Then the attempt is rejected, and INSERT succeeds

**AS-8 Hash chain integrity**
- Given a tenant's audit rows
- When a verifier recomputes each hash from the previous hash and the row's canonical form
- Then all hashes match; and when a row is altered the verifier detects the mismatch

**AS-9 First-row and re-onboarding previous hash**
- Given a tenant with no audit rows
- When its first row is written
- Then `prev_hash` is 32 zero bytes
- And after re-onboarding, the first row uses the archived head hash

**AS-10 System rows**
- Given the maintenance account writes an offboarding or re-onboarding genesis row
- When the row is stored
- Then it is stored as a system row stamped and hashed by the triggers

**AS-11 Daily chain-head anchor**
- Given the daily maintenance job runs
- When it completes for a tenant
- Then the tenant's last audit id and hash are anchored in the tenant's locked archive

**AS-12 Source-count check passes**
- Given a feed run completes
- When the source-checked count is recorded for a table
- Then it counts every in-window row in staging after the run, and for CO equals the connector's run-complete count

**AS-13 Source-count mismatch (failure path)**
- Given a source-checked count or content digest differs from the source
- When the check is evaluated
- Then an alarm is raised, the affected days are marked incomplete and a backfill is requested

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-118 | FR-1 | System archives orders into history tables once every day | AS-1 |
| AF-118 | FR-2 | Purged orders remain queryable in history tables | AS-2 |
| AF-118 | FR-3 | No account holds DROP or TRUNCATE on any table | AS-3 |
| AF-118 | FR-4 | Partition create/drop runs only under a separate maintenance account | AS-4 |
| AF-118 | FR-5 | Maintenance account grants limited to fact and history tables | AS-5 |
| AF-118 | FR-6 | Retention never drops audit log partitions | AS-6 |
| AF-118 | FR-7 | Audit log is append-only (INSERT only; UPDATE/DELETE rejected) | AS-7 |
| AF-118 | FR-8 | SHA-256 hash chain; first-row previous hash rule | AS-8, AS-9 |
| AF-118 | FR-9 | Maintenance-account audit rows stored as system rows | AS-10 |
| AF-118 | FR-10 | Daily anchor of chain head in tenant's locked archive | AS-11 |
| AF-118 | FR-11 | Source-checked row count recorded per source table | AS-12 |
| AF-118 | FR-12 | CO count equals connector run-complete count | AS-12 |
| AF-118 | FR-13 | Mismatch raises alarm, marks days incomplete, requests backfill | AS-13 |

## Open Questions

1. **History table design:** what are the names, columns, partitioning scheme and keys of the order history tables, and which source tables hold live order requests?
2. **Archive timing and window:** at what time of day does the archive run, and how is it ordered relative to the daily purge so no order is purged before being archived?
3. **Querying history:** is order history exposed through a UI or API for the cash operations user, and if so with what contract, scope and permissions? Neither is specified.
4. **History retention:** how long are history tables retained, and how are month partitions of history tables rotated? The source says only that audit partitions are never dropped.
5. **Alarm and backfill specifics:** what channel, severity and recipients apply to the mismatch alarm, how is the backfill requested and run, and how are "incomplete" days surfaced? The Golden Repo notes backfill requests and source-count checks are designed but not yet built (DEC-026).
6. **iQ digest sweeps:** are the nightly and weekly iQ digest sweeps in scope for this story, given the acceptance criteria only name count and content-digest mismatch handling?
7. **Archive storage:** the audit archive is currently a database stand-in for the tenant's S3 bucket under Object Lock (deviation D-A4, TM-10). Is the real S3 archive required for this feature?
8. **Legal review:** the audit and security rules require Kinective Legal review before reliance; is this review complete?
9. **Application type and platform:** no user-selected application types or job-settings classification are provided. Confirm the delivery surface beyond the monolith architecture style.
10. **Role mapping:** is "cash operations user" a distinct role or a label for Admin/User (OQ-012 in the Golden Repo)?

## Source References

- Feature ID: 10731 (feature reference 10731)
- User story: AF-118 (acceptance criteria and description as provided)
- Golden Repo files used:
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
  - `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`
  - `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`