# Feature: As a cash operations user, I want the emergency indicator on an order detected on first sight so that emergency orders are not lost when requests are purged daily
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Cash operations users rely on emergency cash orders being identified so they can be prioritised. Order requests are purged daily, so an `IsEmergency` indicator that exists only on the originating request could disappear before it is ever recorded against the order, and an emergency order would then be treated as a routine one.

This feature makes the system evaluate the `IsEmergency` indicator the first time it sees an order and record the resulting emergency status with the order. The recorded status stays available after the originating request is purged and is not lost on a later run.

Expected outcome: an order whose `IsEmergency` indicator is set on first sight is permanently identifiable as an emergency order. An order without the indicator on first sight is not recorded as an emergency order.

## Scope

**In scope**
- Evaluating the `IsEmergency` indicator on an order the first time the order is seen (first ingestion).
- Recording an emergency status on the order when the indicator is set on first sight.
- Retaining the recorded emergency status after the originating order request is purged.
- Not recording an emergency status when the indicator is absent on first sight.

**Out of scope**
- Changing how orders are archived into history tables; this is covered by the daily archiving story (source: story description, "Out of scope").
- Any page, widget, export, alert or UI change that displays or acts on the emergency status. The source does not define any.
- Defining the source schema, endpoint, table or column through which the indicator is read or the status is stored (see Open Questions).
- TDD test artifacts and delivery timelines (generation constraints).

## Application Type & Platform Context

- User-selected architecture style: **monolith**.
- User-selected application types: none stated for this feature; the only application-type signal is an unclassified heuristic hint, so it is not relied upon. See Open Questions.
- Delivery context: Cash Intelligence (CI) is an ABS built on Crossroads Foundation (`cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`). CI is a read-mostly analytics product over cash records. It reads source systems through its own ingestion pipeline and does not change source applications. The source states "No changes in the source applications… There'll be a data pipeline." (same file).
- Order data context: order tables are the one area of the CO (Cash Optimizer) feed with a usable `UpdatedOn` watermark; other CO tables are re-read as a sliding window (`cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`). Which source system supplies `IsEmergency` is not stated in the source (see Open Questions).

## Actors and Permissions

| Actor | Role in this feature | Source |
|---|---|---|
| Cash operations user | Beneficiary: expects emergency orders not to be lost after the daily purge. | Story AF-119; label used in `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md` |
| System | Evaluates the `IsEmergency` indicator on first sight and records the emergency status. | Story AF-119 acceptance criteria |

- The source does not state whether "cash operations user" maps to the Admin, User or Service Provider role; this mapping is an open question in the Golden Repo (OQ-012, `personas-and-roles.md`).
- The source defines no user-initiated action for this feature, so no new permissions are specified.
- Where the recorded status is later viewed, existing scope rules apply: analytics are scoped to the user's assigned branches/sites and access fails closed with no scope rows (`personas-and-roles.md`; `architecture-overview.md` P9). The visibility of the emergency status itself is not defined (see Open Questions).

## Feature Development Intent

This is feature-development work. The behavior to build is a detection-and-record step in order ingestion:

1. On the first time an order is seen, evaluate its `IsEmergency` indicator.
2. If the indicator is set, record the order as an emergency order.
3. Keep that recorded status with the order independent of the originating request, so the daily purge of requests cannot remove it.

The delivered outcome is that emergency status is captured at the earliest point the system can observe it and survives the purge. This aligns with the CI design principles that CI keeps its own history and does not depend on re-reading source data later (P2), and that ingestion is idempotent and keyed on the source natural key (P6) (`architecture-overview.md`).

## UI Design & Interaction Contract

The source defines no screens, widgets, states, copy or interactions for this feature. The behavior is system-side detection and recording only.

No UI contract is specified. Whether and where the emergency status is displayed (for example on Cash Order Management at `/forecasting`) is not stated in the source and is listed under Open Questions.

If a display is later specified, the following existing conventions apply:
- Labels, headings, buttons and messages use sentence case; names of components, pages and defined terms use Title Case (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`).
- No terminal period on labels, buttons, badges or single-phrase text; errors state how to fix the problem (same file).

## API Contract

The source defines no API operation, request, response, error or idempotency contract for this feature. No endpoints, methods, schemas, jobs or queues are specified here.

The following existing platform behavior constrains any implementation but does not itself define an API for this feature:
- Ingestion is idempotent and source-keyed: every ingested row has a natural key `(source_instance_id, source_table, source_pk)`, and replays upsert. Payload hash is never used as the key (`architecture-overview.md` P6).
- The ci-service API contract (including the machine-readable `ci-service-api.openapi.yaml`) does not, in the provided source, include any emergency-order operation. Whether one is required is an open question.

## Business Logic & Rules

| ID | Rule | Source |
|---|---|---|
| BR-1 | The system evaluates the `IsEmergency` indicator on an order the first time the order is seen. | AF-119 AC1 |
| BR-2 | An order whose `IsEmergency` indicator is set on first sight is recorded as an emergency order. | AF-119 AC2 |
| BR-3 | The recorded emergency status remains available for the order after the order request is purged. | AF-119 AC3 |
| BR-4 | An order whose request is purged before a later run still carries the emergency status detected on first sight. | AF-119 AC4 |
| BR-5 | An order without the `IsEmergency` indicator on first sight is not recorded as an emergency order. | AF-119 AC5 |

Supporting platform principles (non-normative guidance, not additional requirements):
- CI snapshots what it ingests and never depends on re-reading history later (P2).
- No value is imputed silently; a value with no source is stored as NULL with a reason (decision G, P12) (`architecture-overview.md`).

Not defined in the source (see Open Questions): whether an emergency status can later be cleared or changed if the indicator changes after first sight, and how "first sight" is determined when an order is re-ingested.

## Data Model & Validation

The source names one input attribute and one recorded outcome:
- **`IsEmergency` indicator** on an order (input). The data type and representation in the source are not stated.
- **Emergency status** recorded with the order (output). The field name, type and storage location are not stated.

Validation and quality constraints supported by the source:
- Emergency status is recorded only when `IsEmergency` is set on first sight (BR-2, BR-5).
- The recorded status persists independently of the originating order request (BR-3, BR-4).

Applicable platform data rules (non-normative guidance):
- Tenant data lives in one database per tenant, with `tenant_id` leading every primary key (`architecture-overview.md` decision H, P5).
- Every column has a registered origin in the lineage register; a column with no source is NULL plus a quality flag (P12, Appendix A). Any new field for this feature requires a lineage entry.
- No end-customer personal data in any ingested column (P10).

No fields, tables or columns are invented here. The physical model is an open question.

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| FR-1 | The system SHALL evaluate the `IsEmergency` indicator of an order the first time the order is seen. | AF-119 AC1 |
| FR-2 | The system SHALL record an order as an emergency order when its `IsEmergency` indicator is set on first sight. | AF-119 AC2 |
| FR-3 | The system SHALL keep the recorded emergency status available for the order after the originating order request is purged. | AF-119 AC3 |
| FR-4 | The system SHALL ensure an order whose request is purged before a later run still carries the emergency status detected on first sight. | AF-119 AC4 |
| FR-5 | The system SHALL NOT record an order as an emergency order when the `IsEmergency` indicator is not set on first sight. | AF-119 AC5 |
| FR-6 | The emergency detection SHALL NOT alter how orders are archived into history tables. | AF-119 description, "Out of scope" |

## Non-Functional Requirements

The source states no performance, accessibility or availability targets for this feature. The following apply from the Golden Repo as non-normative engineering guidance; they are not additional functional requirements:
- Reliability / idempotency: replays upsert on the source natural key, so repeated ingestion does not duplicate or corrupt the recorded status (`architecture-overview.md` P6).
- Data integrity: no silent imputation; unsourced values are NULL with a reason (decision G, P12).
- Security / privacy: no end-customer personal data ingested (P10); the app account has no DROP/TRUNCATE on tables (`cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`).
- Auditability: if an administrator-driven write changes this status, it must be audited per the audit rules; no such write is specified in the source (`audit-and-security.md`).

## Applicable Engineering Guidance

Non-normative engineering guidance. None of this is promoted to a Functional or Non-Functional Requirement.

- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`: P2 (CI keeps its own history), P6 (idempotent source-keyed ingestion), P10 (no end-customer PII), P12 and decision G (every value has a registered origin).
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`: order tables have a usable `UpdatedOn` watermark; the CO feed otherwise re-reads a sliding window each run. This bears on how "first sight" may be determined.
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`: append-only audit and privilege rules, relevant if status writes are ever audited.
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`: sentence-case copy rules, relevant only if a UI display is later added.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`: extend what is already built (ci-ingest staging and recompute, CO connector) rather than planning it again; a Built item gets no story to recreate it.
- `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`: where the built DDL departs from the design, relevant when locating any order tables.

## Acceptance Scenarios

**Scenario 1: Emergency indicator set on first sight (happy path)**
- Given an order that the system has not seen before
- And its `IsEmergency` indicator is set
- When the system first ingests the order
- Then the order is recorded as an emergency order

**Scenario 2: Emergency status survives the purge**
- Given an order recorded as an emergency order on first sight
- When the originating order request is purged
- Then the recorded emergency status remains available for the order

**Scenario 3: Request purged before a later run**
- Given an order first seen with `IsEmergency` set and recorded as an emergency order
- And its request is purged before a later run
- When the later run processes the order
- Then the order still carries the emergency status detected on first sight

**Scenario 4: No emergency indicator on first sight (alternate path)**
- Given an order that the system has not seen before
- And its `IsEmergency` indicator is not set
- When the system first ingests the order
- Then the order is not recorded as an emergency order

**Scenario 5: Archiving behavior unchanged (boundary)**
- Given the daily archiving of orders into history tables
- When emergency detection is in place
- Then the archiving behavior is unchanged by this feature

**Scenario 6: Failure path**
- The source defines no failure behavior for this feature (for example, an unreadable indicator). See Open Questions.

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AF-119 | FR-1, BR-1: evaluate `IsEmergency` on first sight | AC1: system evaluates the indicator the first time the order is seen | Scenario 1, Scenario 4 |
| AF-119 | FR-2, BR-2: record emergency order when indicator set | AC2: order with indicator set on first sight is recorded as emergency | Scenario 1 |
| AF-119 | FR-3, BR-3: status available after request purge | AC3: recorded status remains available after request is purged | Scenario 2 |
| AF-119 | FR-4, BR-4: status carried when purged before a later run | AC4: purged-before-later-run order still carries first-sight status | Scenario 3 |
| AF-119 | FR-5, BR-5: do not record non-emergency orders | AC5: order without indicator on first sight is not recorded as emergency | Scenario 4 |
| AF-119 | FR-6: archiving unchanged | Story description "Out of scope": archiving covered by the daily archiving story | Scenario 5 |
| Feature 10732 | Detect on first sight so emergency orders are not lost to the daily purge | Feature title and story AF-119 | Scenarios 1–4 |

## Open Questions

1. **Source system and field.** Which source supplies the `IsEmergency` indicator (Cash Optimizer order tables, iQ or another), and what are its table, column name and data type? The Golden Repo does not state this.
2. **Storage of recorded status.** Where and in what field is the emergency status recorded with the order (existing CI table or new column)? Any new field needs a lineage-register entry and a DDL changeset (`architecture-overview.md` Appendix A; `ddl-deviations.md`).
3. **Definition of "first sight".** How is the first time an order is seen determined across re-reads, replays and the sliding-window re-read of CO tables? Is it keyed on the source natural key `(source_instance_id, source_table, source_pk)`?
4. **Later changes to the indicator.** If the `IsEmergency` indicator changes after first sight (set later, or cleared), should the recorded status change? AC5 only covers an order without the indicator on first sight, and AC2–AC4 only cover the indicator set on first sight.
5. **Orders already seen.** Is there a backfill or one-time handling for existing orders already ingested before this feature (including onboarding backfill)? The source is silent.
6. **Purge mechanism and timing.** What is the daily purge (which request records, what schedule), and how does it relate to the daily archiving story that is out of scope here?
7. **Consumption of the status.** Does any page, widget, export, alert or API consume the emergency status (for example Cash Order Management at `/forecasting`)? If so, what is the UI and API contract, role visibility and scope? The source defines none.
8. **Failure handling.** What should happen if the indicator cannot be read or evaluated on first sight (quarantine, retry, flag)? Existing ingestion has a quarantine for unmapped or invalid rows, but its applicability here is not stated.
9. **Application type.** The user-selected application types and delivery order are not stated for this feature, and only a heuristic "unknown" hint exists. Confirm the platform context.
10. **Actor mapping.** Does "cash operations user" correspond to Admin or User? This is open in the Golden Repo (OQ-012).
11. **Audit and retention.** Must creation or change of the emergency status be audited, and is there a retention expectation for the recorded status beyond the order's own retention?
12. **Concurrency.** What is expected if the same order is first seen by overlapping runs? Replay idempotency (P6) is stated generally, but no concurrency requirement is specified for this feature.

## Source References

**Backlog items**
- Feature ID 10732 (Reference 10732): "As a cash operations user, I want the emergency indicator on an order detected on first sight so that emergency orders are not lost when requests are purged daily" (state: New).
- User story AF-119 (state: New), including its five acceptance criteria and its description (context, desired state, key functionality, out of scope).
- Feature-level constraints: monolith architecture, TDD artifacts excluded, Open Questions carried forward unanswered.

**Golden Repo files used**
- `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`
- `cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md`
- `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
- `cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`

**Golden Repo files considered but not applied.** The following were in the selected context but contain no rule that applies to emergency-order detection, so they were not forced into this spec: the Historic EOD Inventory and TCR Usage Health requirement registers, the export and report specifications, the page and widget catalog, the product overview, the extension points, and the harness intent.