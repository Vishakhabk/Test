# Golden Repository Source Excerpts

These excerpts were copied from the vectorized Golden Repository cache during specs generation.

Repository: Selected Golden Repositories
Selection mode: selected mapped files
Source excerpts: 90

## 1. 1492375953:cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md #0

Score: 1.000

````text
---
id: ARC-KIN-CI-104
title: Cash Intelligence architecture — 13. Cross-cutting: audit and security
artifact_type: architecture
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-JIRA-BAP-001"
  - "SRC-XR-TDD-001"
  - "SRC-CI-RES-001"
last_updated: 2026-11-22
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
>
> **Legal review required.** This file covers audit, security controls and staff personal data. These touch compliance: Kinective's Legal team must review them before they are relied upon or selected as Astra context.
```sql
audit.audit_log (audit_id BIGINT AUTO_INCREMENT PK, tenant_id, occurred_at DATETIME(3) NOT NULL,
                 actor_type VARCHAR(8), actor_user_id INT NULL, action VARCHAR(48),
                 entity_type VARCHAR(48), entity_id VARCHAR(64), detail_json TEXT NULL, -- JSON_VALID
                 prev_hash BINARY(32), row_hash BINARY(32))                  -- per-tenant hash chain
audit.chain_head (tenant_id PK, last_audit_id BIGINT, last_hash BINARY(32))   -- locked FOR UPDATE by the insert trigger
```

- Rules, rule assignments, recipients, schedules, CI roles, service records, devices and locations are
  **versioned** (history tables, §15); settings and rule parameters are versioned and audited by the Platform Config
  Service (`CONFIG_CHANGED`, with actor and diff). `audit_log` records who and why: every admin write records before/after JSON in its own transaction,
  plus session creation and token-validation failures (§11) and sensitive exports (`audit_log_export`; audit report
  BAP-35). Application logs carry the KBOP user id and correlation id, never email or tokens. It is append-only: the app account has INSERT only,
  `BEFORE UPDATE/DELETE` triggers reject changes (offboarding removes the rows by dropping the whole database after archiving them, §14.1), and each row carries `row_hash` = SHA-256 of `prev_hash` followed by the row's canonical form, so tampering
  is detectable (MySQL has no ledger tables). The canonical form is defined here, not by any database's JSON output,
  so a verifier in any language recomputes it (DEC-028): the fields `tenant_id`, `audit_id`, `occurred_at`,
  `actor_type`, `actor_user_id`, `action`, `entity_type`, `entity_id`, `detail_json` in that order, each written as
  its UTF-8 length in bytes (decimal), a colon and its UTF-8 bytes, or as `~` when NULL; integers in decimal;
  `occurred_at` as UTC `YYYY-MM-DDTHH:MM:SS.mmmZ`. `detail_json` is the exact text the service wrote (canonical JSON:
  object keys sorted, no insignificant whitespace), kept as text with a `JSON_VALID` check, so the stored bytes are
  the hashed bytes. The insert trigger allocates `audit_id` and `occurred_at` and computes the hash, so no caller
  chooses them; the verifier is service code shared by the maintenance job and the archive. The maintenance job also
  anchors each tenant's chain head (last `audit_id` and hash) in the tenant's locked archive every day, so the log and
  its head cannot be rewritten together unnoticed (§16 Q66).
  `prev_hash` is never NULL: a tenant's first row uses 32 zero bytes, or the archived head hash after re-onboarding. The chain is per tenant; `audit.chain_head` serializes inserts and holds
  the head hash. Offboarding and re-onboarding preserve the chain through the audit archive (§14.1).
- **Append-only rests on privileges too.** `TRUNCATE` bypasses the rejecting triggers (`research/80` §6 test 16), so no
  application, ETL or job account has DROP or TRUNCATE on any table (TRUNCATE needs the DROP privilege). Partition
  maintenance (create and drop month partitions, §14) runs under a separate maintenance account with no API or feed
  use. That account holds the privileges `ALTER TABLE` needs for it (ALTER, CREATE, INSERT, and DROP for a partition
  drop) on the partitioned fact and history tables only, never on `audit_log` or `audit.chain_head`, and retention
  never drops `audit_log` partitions. The maintenance account also inserts its own `system` rows into `audit_log`
  (offboarding, a re-onboarded chain's genesis), which the triggers stamp and hash like any other. Legal review: the
  audit guarantee depends on these grants.
- Scope per §11; InnoDB data-at-rest encryption (or the managed service's); TLS in transit; no secrets in this schema.
- **Operational access.** In production nobody queries the databases directly, read access included: people use the
  product, and services use their own credentials (§14.1). An emergency uses the hosting provider's break-glass role (an AWS IAM
  role on AWS, the provider's equivalent if §16 Q21 chooses another), whose use is time-limited, logged and reviewed. DevOps owns and operates the databases until a DBA role exists. With AWS hosting, data stays in the US (§14.1 Disaster recovery);
  another provider must restate residency before go-live (§16 Q21, Q58). Legal review: client due-diligence answers rely on these statements.
- **Attachment rule.** Service-record attachments accept only the types the requirement lists (`REQ-CI-TDH-005`) (PDF, Word
  DOC and DOCX, JPEG, PNG) up to a size limit, are malware-scanned before anyone can read them, and the upload page tells
  the user not to attach check images or card data. Whether legacy DOC (binary, macro-capable) stays accepted is for
  the security review (§16 Q59). A file found to hold such data is deleted with an audit row. How "before
  anyone can read them" is built: the upload is written to the tenant bucket under a `pending/` prefix that no
  download path reads, with `scanStatus = pending` (as the contract returns); the scanner (the hosting provider's
  object-storage malware scanning, or a scanner job in CI's namespace, decided with §16 Q21) moves a clean file to
  its final key and sets `clean`, and deletes an infected one, setting `rejected` (the contract's terminal value) with
  an audit row. Downloads answer
  409 `scan_pending` until the file is `clean`. The size limit is part of §16 Q59. CI cannot inspect every image, so the
  rule limits rather than guarantees; the scope statement (§1) is about what CI ingests.
- **Archive.** The audit archive (§14.1) and service-record files are in the tenant's own S3 bucket, with its own KMS
  key; the archive uses Object Lock, and a legal hold on the tenant is an Object Lock legal hold on its bucket.
- **Never ingested:** Link `cfm_da_*`, credential tables (`cfm_credstore`, `cfm_credkey`, `cfm_key_control`,
  `cfm_email_setting`, `cfm_user.password`), free-text `cfm_journal.comments`/`tag`, `cfm_device_service_memo`; CO
  cardholder data; iQ service-record technician names. **EJ**: only Id, TenantId, TerminalId, TransactionTimeLocal,
  TransactionTime, TxnType, TxnName, TxnStatus, Result, TxnAmount, TxnCurrency and Ej_File_Date are read, plus a
  check-deposit flag computed in the source query (`CheckId IS NOT NULL`). Never read: Pan, every `Emv_*` column,
  AccountType, FromAccount, ToAccount, FromAccountType, ToAccountType, HostData, Ej_Data_Chunk (raw journal text, may
  hold PANs), CashDetails, CodeLine, CheckMICR, CheckNumber, CheckDepositDetails, TraceNumber, LinkingKey,
  ConsumerMessageId, the preference columns, and PanBinId/PanAccountId where present; also the `EJ_PAN_ACCOUNT` and
  `EJ_PAN_BIN` tables. **iQ** (Mongo `CFM`): only the `s4_sync_cfm_*` collections named in §5.2 are read, and within
  them the per-table column allowlist of §5.2; never `s4_sync_cfm_user`, `_role`, `_user_activity`,
  `_email_setting`, `_teller*`, `s4_raw_data` or `s4_sync_staging`. Enforced by
  `field_allowlist_json` and the onboarding schema check; reader accounts are not granted these tables or columns.
- **Defect to raise with the Link/S4 and iQ owners:** `cfm_email_setting`, a credential table, is change-tracked and
  sent to iQ by the existing S4 sync (raise it with the reference-table sync request, §4); the iQ test database holds copies of it (`s4_sync_cfm_email_setting`,
  `research/91`). Stopping the sync does not remove the copies; rotation and purge are open (§16 Q46).
CI holds no end-customer personal data (P10). It does hold **staff** personal data, in the tenant's own database and
bucket only:
| Data | Where | Why | Not sent to |
|---|---|---|---|
| User email, display name, optional phone | `acc.app_user` | Profile page; login mapping (cache of KBOP claims) | Logs (KBOP user id and correlation id only), exports |
| Alert recipient email addresses | `cfg.rule_alert_recipient` | Maintenance alerts (requirement) | The Platform Config Service, logs |
| Technician name, service notes | `ops.service_record` | Service records (requirement) | Exports and AI prompts by default; iQ seeding (P10) |
| Uploaded service files | Tenant S3 bucket; metadata in `ops.service_record_attachment` | Service records | — |
| Actor ids and before/after JSON | `audit.audit_log` | Audit | — |
None of it goes onto Crossroads: CI publishes no events and runs no journeys in R1, and the platform configuration
holds only thresholds, cadences and amounts. The alert email is where this data leaves Kinective. Retention and purge
are per tenant: dropping the tenant's database and emptying its bucket removes it, except the audit archive, which is
kept for its retention under Object Lock (§14.1). CI's ABS brief for Crossroads says
"holds staff personal data in its own store; none on the platform", not "PII-free". Kinective's Legal team should
review this section before it is relied on.
````

## 2. 1492375953:cash-intelligence-golden-repo/cash-intelligence/data/ddl-deviations.md #0

Score: 1.000

````text
---
id: DAT-KIN-CI-120
title: Cash Intelligence architecture — DDL deviations register
artifact_type: architecture
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "cash-intelligence-code-repo db/ (deviation notes D-A*, D-B*, D-F* in the changesets)"
last_updated: 2026-11-22
review_due: TBC
---
> **Approved (DEC-027, 2026-11-21).** Where the built DDL in the code repository departs from, or fills a gap in, the design
> sections it implements. Each row names the note in the code (search the code repository's `db/` for it), and is part
> of the design; a deviation that should no longer stand is changed in the code and removed here.
| Note | Design section | What the DDL does | Why |
|---|---|---|---|
| D-A3 | §14.1, §6 | Run-time catalogues (device models, error codes, model bin maps, service providers) are mastered in `ci_catalog`; seeded ones (denominations, device types, forecast models, activity map) by the versioned seed changeset written into every tenant | The design named "the global catalogue masters" without their shape (now stated in §14.1) |
| D-A4 | §13 | The audit archive is a database, `ci_audit_archive`, locally and in CI | Stand-in for the tenant's S3 bucket under Object Lock (§14.3) |
| D-A5 | §5.1 | `ingest_quarantine` in a tenant database has `tenant_id` NOT NULL, leading the key | A row reaches a tenant database only after routing; unrouted rows (`unknown_client`) stay in `ci_catalog.ingest_quarantine` |
| D-A6 | §11 | `acc_role_mapping` keys on a generated `tenant_scope` (`IFNULL(tenant_id, 0)`) | The design gives no key and `tenant_id` is nullable (§15 key helper) |
| D-A9 | §6 | `acceptor_capacity_source` is `VARCHAR(20)` | `cm_threshold_proxy` needs 18 (now in §6) |
| D-A10 | §6 | `ref_device_link` keys on (tenant, child device, effective from), with one active child | The design gives no key |
| D-A11 | §5.2 | `stg_link_start_inventory_line` holds the start inventory's lines | The design lists no line table; the source XML is shredded into it |
| D-A12 | §11 | `acc_user_capability` is versioned (`valid_from` and history) | So a revoked capability is never granted again (stated in §11) |
| D-B1 | §11, §14.1 | Scope views lead with `tenant_id` | So page joins can use `(tenant_id, id)` |
| D-B2 | §11 | An assigned region grants its branches and sites | §11 says "assigned branches/sites"; regions are assigned in practice |
| D-B9 | §13 | No audit purge procedure | A tenant's audit log goes with its database at offboarding, after archiving |
| D-B11 | §13 | The audit trigger allocates `audit_id` and stamps `occurred_at` | No caller can choose either |
| D-B21 | §7.3a | The coin roll-up (`cash.v_device_rollup`) is three views: current inventory, the daily map, and the design's shape. Current inventory takes each coin device's open link (`effective_to` NULL, one per child), not the link effective at the database clock | Each stays small or mergeable by the optimiser; no view reads the clock (DEC-028) |
| D-B22 | §10.2 | A branch's or site's vault minimum is its own assignment, else its region's, else the tenant default | §10.2 (`cfg.v_effective_rule`) resolves the target's own active assignment, else the tenant default; the DDL adds the region's assignment between the two, so a region's rule applies to its branches and sites (as D-B2 does for scope) |
| D-F1 | §14.2 | Every unit that commits a change other replicas must see bumps `change_signal`; api and jobs read run headers and checkpoints | The §14.2 grant list omitted these |
Designed but not yet built (DEC-026; built with staging, code repository `TEMPORARY-MEASURES.md`): the staging
version guard (`source_seq`, material hash), staging retention, the source-count and content-digest reconciliation
checks (`check_kind = 'source'`, `source_object`), and backfill requests and runs (§5.2, §5.3, §5.5).
````

## 3. 1492375953:cash-intelligence-golden-repo/repo-manifest.yaml #0

Score: 1.000

````text
golden_repo_id: GR-KIN-CI
name: Kinective Cash Intelligence Golden Repository
version: 0.1
status: draft
owner_role: Golden Repo Administrator (TBC)
authoritative_principle: confluence-source-grounded   # requirements; the architecture is approved design (DEC-006)
project_ref: projects/branch-automation-cash-intelligence
product_ref: products/cash-intelligence
source_registry_ref: projects/branch-automation-cash-intelligence/08-evidence-decisions/source-index.md
artifact_metadata_schema: shared/schemas/artifact-metadata.md
minimum_brd_context_pack: docs/minimum-brd-context-pack.md
architecture_context_pack: docs/architecture-context-pack.md
test_harness_context_pack: docs/test-harness-context-pack.md
prism_ui_context_pack: astra.yaml   # prism_ui_context_pack; no selection page yet
authoritative_systems:
  source_code: https://gitlab.com/kinective.io/internal/abs/cash-intelligence/cash-intelligence-code-repo   # code, migrations, deploy and local environment (DEC-011, §14.3)
last_updated: 2026-11-20
````

## 4. 1492375953:cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md #0

Score: 1.000

````text
---
id: GR-GOV-001
title: Golden Repo Charter
artifact_type: governance-charter
status: draft
content_state: derived
owner_role: Golden Repo Administrator
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-ASTRA-IMPL-001 §1-6, §14"
last_updated: 2026-10-28
review_due: TBC
---
Maintain reviewed, retrievable context so that Astra and delivery teams generate consistent SDLC artifacts without reconstructing project knowledge from chat, memory or unsupported assumptions.
1. Customer- and product-specific facts must trace to a registered source in the project's `source-index.md`.
2. Unknowns remain *Open Question*; they are never silently promoted to requirements.
3. All content is `draft` until an accountable owner approves it.
4. Secrets, credentials, uncontrolled production data and personal data are prohibited (see `global/04-security-privacy-regulatory/context-handling-baseline.md`).
5. Active guidance is focused, retrieval-friendly, non-duplicative and non-contradictory.
6. Paths stay stable once selected in Astra.
7. Structural patterns may be learned from reference repositories; reference-customer facts never transfer.
Conflicting sources, missing approvals or ambiguous requirements are surfaced through the open-questions register and decision log before downstream artifacts are treated as controlled baselines.
````

## 5. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/project-charter.md #0

Score: 1.000

````text
---
id: GOV-KIN-CI-001
title: Project Charter (draft)
artifact_type: project-charter
status: draft
content_state: derived
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Objective"
last_updated: 2026-10-28
review_due: TBC
---
**Initiative:** Cash Intelligence, documented in the Kinective Confluence space *Branch Automation* (BrAu).
**Stated objective (source-backed):** define the requirements for the Cash Intelligence Dashboard — an at-a-glance landing page that summarises cash operations across all views and links to each detailed page.
**Owners, sponsor, timeline, budget, risk tier:** not stated in any received source. All `TBC`.
**Golden Repo position:** Golden Repo is the first step in the Astra SDLC workflow. This charter will be revised when owners are assigned and the pending sources (prototype, PRISM UI) are admitted or formally excluded.
````

## 6. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md #0

Score: 1.000

````text
---
id: BUS-KIN-CI-003
title: Personas and Roles
artifact_type: personas
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Roles & Access Control"
  - "SRC-CONF-CIR-001 (user-story actors)"
last_updated: 2026-10-28
review_due: TBC
---
| Role | Access | Scoping |
|---|---|---|
| **Admin** | All analytics pages ("My institution" navigation) and the Admin section including Settings. | Not restricted by branch/site; not model-scoped. |
| **User** | All analytics pages. Cannot access the Admin section or Settings. | Analytics scoped to assigned branches/sites; not model-scoped. |
| **Service Provider** | Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages; all other pages and the Admin section are hidden; any other route redirects to TCR/TCD Maintenance Status. | Sees only devices whose model is in their serviced models (provided by the host system). No serviced models → no devices (fail-closed). |
The stories use these actor labels; the source does not map them to the three roles above except where noted:
- "cash operations user" (Dashboard layout)
- "user" / "signed-in user" (most pages; Profile)
- "service coordinator" (TCR Device Health summary, maintenance alerting)
- "analyst" (Overstock Analysis, TCR Usage Health)
- "admin" (all Settings stories)
- "system" (classification and flagging logic stories)
Whether "analyst", "service coordinator" and "cash operations user" are distinct roles or descriptive labels for Admin/User is not stated (OQ-012).
A user has: email (used for sign-in lookup, case-insensitive), name, avatar initials, phone, role, and Branches/Sites — either "All branches / sites" when the user has *enterprise access*, or a list of branches each with its region. "Enterprise access" is not defined (OQ-007).
````

## 7. 1492375953:cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md #0

Score: 1.000

````text
---
id: PROD-KIN-CI-002
title: Page and Widget Catalog
artifact_type: domain-catalog
status: draft
content_state: derived
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Dashboard"
  - "SRC-CONF-CIR-001 (all page sections)"
last_updated: 2026-10-28
review_due: TBC
---
**Derived** from the section headings and the Dashboard requirements in `SRC-CONF-CIR-001`. This is a navigation aid; the requirements themselves are in `projects/.../02-requirements/`.
| Widget (as named in source) | Route | Detail page section in source | Device scope stated |
|---|---|---|---|
| Current device inventory | `/inventory` | Current Device Inventory | ATMs and TCRs; Coin Dispensers rolled into linked TCR |
| Historical EOD inventory | `/historical` | Historic EOD Inventory | ATMs and TCRs; Coin Dispensers merged into linked TCR |
| ATM cash replenish history | `/replenish-history` | ATM Cash Replenish History | ATM devices only |
| Cash order management | `/forecasting` | Cash Order Management | ATMs and TCRs |
| Overstock analysis | `/overstock` | Overstock Analysis | ATMs and TCRs; Coin Dispensers excluded |
| TCR device health | `/health` | TCR Device Health (page title "TCR/TCD Maintenance Status") | TCR devices only |
| Device usage | `/usage` | ATM Usage | Widget: non-coin-dispenser devices; page: ATM devices only (see OQ-003) |
| Page section in source | Device scope stated | Notes |
|---|---|---|
| Branch Cash Positioning | Devices not on a scheduled order; overstocked TCRs | No route stated (OQ-004) |
| TCR Usage Health (page "TCR/TCD Usage and Health") | TCR devices only | No route stated (OQ-004); Service Provider accessible |
| Settings | — | Admin section; no route stated |
| Profile | — | Read-only; no route stated |
| Roles & Access Control | — | Cross-cutting, not a page |
````

## 8. 1492375953:cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md #0

Score: 1.000

````text
---
id: GR-ARC-006
title: Prism 2.0 — Naming and Casing (verbatim casing.md)
artifact_type: platform-obligations
status: draft
content_state: source-backed
owner_role: Product design owner (TBC)
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-PRISM-UI-001 ai-resources/casing.md"
last_updated: 2026-11-19
review_due: TBC
---
> **Verbatim copy, draft.** Everything below this line is ai-resources/casing.md from the Prism 2.0 repository
> (`SRC-PRISM-UI-001`, branch `monorepo`, commit `8c4c80bb`, release 3.0.0, blob `a32b2a15`), unchanged. It is refreshed
> from the Prism repository on each Prism release and never edited here (DEC-018). Relative links inside it point at
> the Prism repository, not at this one. Where it and the Prism repository differ, the repository wins.
Version 1.0.0 · 2026-08-20.
One rule underneath all of it, borrowed from Google's Material guidance:
> **Names are Title Case. Everything a person reads as ordinary language is sentence case.**
A "name" means a component, a page, a style, a defined term — something you could point at in a library. A
label, a heading, a button, a message, a tooltip, a description is ordinary language, so only the first word
and any proper nouns are capitalised.
| Thing | Pattern | Example |
|---|---|---|
| Primitive variable | `color/{hue}/{step}` · `dimension/{px}` · `font-size/{px}` | `color/blue/600` |
| Semantic colour | `{bg\|fg\|border}/{family}/{role}[-{state}]` — `chart`, `shadow`, `cursor` stay flat as `{group}/{role}` | `bg/primary/hover`, `bg/primary/subtle-hover`, `fg/neutral/default` |
| Dimension | `{space\|radius\|size\|border-width\|container}/{t-shirt}` | `space/2xl` |
| Typography | `font/{family\|weight\|size}/{t-shirt}` | `font/size/md` |
| Component | Title Case, singular | `Button`, `Icon Button`, `Field` |
| Variant property | `Property=Value` | `Variant=Primary`, `Size=Md`, `State=Hover` |
| Icon | `Icon / {lucide-name}` | `Icon / chevron-down` |
| Text style | `{Group}/{Step}` | `Body/S Strong`, `Heading/XL` |
| Effect style | `{Group}/{Number} {Name}` | `Elevation/02 Card` |
| Page | `{Level} · {Group}` | `Molecules · Fields` |
| Doc section frame | `section/{Component}` | `section/Table of Contents` |
`bg/primary/hover`, never `bg/Primary-Hover`. Slashes make the hierarchy, hyphens join words inside one
segment. Figma rejects `.` and `-` inside a *numeric* segment, which is why negative tracking values use safe
slugs: `tracking/n1-5` means −1.5, `tracking/p0-4` means +0.4.
The primary colour role is called **`primary`** throughout. There is no `brand` token. If you find `brand`
anywhere — a description, a comment, a code reference — it is a leftover and should be corrected to `primary`.
`Variant=Secondary` and `Variant=Tertiary` on Button and Icon Button describe **emphasis level** and are
drawn from the primary blue ramp. `Secondary neutral` and `Tertiary neutral` are the same two emphasis levels on
the neutral ramp. None of them uses the secondary (teal) or tertiary (navy) *colour* roles, which live in
`bg/secondary/default` and `bg/tertiary/default` and are for accents, tags, charts and marketing surfaces. A "secondary button"
is not teal. This trips people up more than anything else in the system.
| Context | Correct | Wrong |
|---|---|---|
| Button label | `Save changes` | `Save Changes` |
| Form label | `Account number` | `Account Number` |
| Section heading | `Rules of the road` | `Rules Of The Road` |
| Menu item | `Download statement` | `Download Statement` |
| Badge | `Pending review` | `Pending Review` |
| Empty state | `No transfers yet` | `No Transfers Yet` |
| Tab | `Overview` | (single word — same either way) |
| Overline / eyebrow | `Foundations` | `FOUNDATIONS` |
The Overline text style is small and letter-spaced but **not** forced to uppercase. Set the words in sentence
case and let the style do the work — `textCase` is left `ORIGINAL` on purpose, because Figma syncs text case
across every same-named layer in a component set, so a forced-caps style cannot be varied per variant.
- **No trailing colons** on form labels.
- **No terminal period** on labels, buttons, badges or single-phrase helper text. Full sentences in
  descriptions and error messages do take one.
- **Errors say how to fix it.** "Enter a date in DD / MM / YYYY format", not "Invalid date".
- **Switch labels describe the ON state.** "Email notifications", not "Disable email notifications".
- **Sentence case includes proper nouns**, so product and institution names keep their capitals: "Export to
  Meridian Credit Union".
- **Numerals** for everything countable, including under ten: "3 accounts", not "three accounts".
Everything illustrative in the library is fictional — "Meridian Credit Union", "Cascade Trust", reference
numbers like 8842. Keep it that way. **Never put real member names, account numbers, or any other
personally-identifiable data belonging to a financial institution's end customers into the design file, a token
name, a component description, or these documents.**
- The layer name is the **property anchor**. Renaming `Label` to something else breaks the text property bound
  to it.
- Set `autoRename = false` on every text node you create. `figma.createText()` returns a node already named
  `"Text"`, so assigning `t.name = 'Text'` is a no-op that leaves `autoRename` on — and the next `characters`
  assignment silently renames the layer to its own content, breaking the property link.
- Structural layers get structural names: `Rail`, `Cell`, `Items`, `Spacer`, `Content`, `Header`. Not
  `Frame 427`.
````

## 9. 1492375953:cash-intelligence-golden-repo/cash-intelligence/integrations/freshness-options.md #0

Score: 1.000

````text
---
id: INT-KIN-CI-001
title: Cash Intelligence architecture — 4. Freshness options
artifact_type: integration-design
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-CONF-PRD-001"
  - "SRC-CI-RES-001"
last_updated: 2026-11-05
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
Freshness is undefined in the PRD (§9) while the R1 brief says "real-time". The schema is **identical across all
three tiers**; only the feed configuration and refresh jobs change.
| Tier | Latency | TCR path (iQ) | ATM path (CO connector) | Notes |
|---|---|---|---|---|
| **A — Daily** | T+1 morning | Nightly read of iQ's Mongo copies (`s4_sync_cfm_*`) | Nightly 45-day window re-read | Satisfies every R1 page except intraday "current" inventory |
| **B — Micro-batch** | 5–15 min | Poll iQ's Mongo copies on a timer | Hourly 3-day window re-read; CO data itself is daily (imports) or hourly (EJ loads) | ATM latency is bounded by CO, not by CI |
| **C — Push** | seconds–1 min | Consume iQ's Kafka stream (`s4-sync-table` per iQ code comments; topic, key and retention to be confirmed) with CI's own consumer group | Not available without source changes | Highest TCR fidelity; needs the iQ team's agreement (§16 Q3) |
How the schema supports all three:
- **Current-state tables are versioned** (`cash.device_inventory_current*`, `health.device_status_current`): a trigger
  copies the prior row to a `_hist` table on every update (§15), so any tier gets intraday "as of".
- Every current row carries `as_of` (source event time) and `source_version`. The UI shows `as_of`.
- `ingest.feed.freshness_tier` and `schedule_expr` drive the jobs. Daily facts are recomputed for every touched
  `(device, business_date)`, so late, re-sent and mutated rows correct the day in place.
- A Kafka consumer that falls behind iQ's topic retention re-reads the gap from iQ's Mongo copies, keyed by
  `(client, id)`; the oldest `feed_checkpoint.source_watermark_at` of the feed alarms before the retention is reached,
  since a consumer can keep completing runs while one partition falls behind.
- **CO has no change tracking, CDC or rowversion** on its cash tables, and approvals change rows without touching
  `UploadedOn`. CO feeds therefore re-read a sliding `LoadDate` window every run and diff against staging; only order
  tables have a usable `UpdatedOn` watermark.
**TCR source: iQ only.** Link is not read directly, so no CI connector runs at the bank for TCRs. iQ has full raw
history (`research/91`) but lacks three things:
| Gap | What CI does |
|---|---|
| Reference tables never synced: `cfm_conf_cluster` and `cfm_conf_peripheral_device` (hubs, coin links, kiosk clusters); `cfm_error_code` (iQ's `s4_sync_cfm_error_code` is empty) | Ask the Link/S4 team to change-track them and add S4DataSync senders, and the iQ team to store them. `cfm_conf_cluster` must sync **safe columns only**: it holds `shared_token`, `cluster_public_key`, `os_upgrade_hub_password` and `repair_token` (`research/10`). Until a bank has upgraded, an admin uploads a **CSV** (`source_system = 'csv'`) |
| Deletes: S4 sends a delete for every change-tracked table, but iQ drops them except for devices (`sync_deleted`) and open downtime rows, which it saves as closed at its own processing time | Downtime deletes are detected and flagged approximate, with the stale rule as backstop (§8); ask iQ to keep deletes on more tables (they may be visible on Kafka, unverified) |
| Live status (`cfm_device_error_state`, `cfm_device_live_downtime`) not synced | Status comes from downtime rows and journals; ask for both |
The same request should fix the existing defect that `cfm_email_setting`, a credential table, is synced to iQ (§13).
**Routing iQ rows to tenants.** iQ is one shared, multi-tenant feed keyed by client name. ci-ingest maps each row to
its tenant through the routing copy of its external keys (`ci_catalog.tenant_key`, §14.1) and writes only to
that tenant's database. iQ has no immutable client id (§6), so routing is on the client name and a rename needs a re-map (§16 Q3). Rows from an unknown client are
held in `ingest.quarantine` (`unknown_client`), never written to a default database. A routing test runs at every
onboarding: rows from two clients land only in their own databases.
"Current" on the pages is not a daily figure. Each current value is a row that every feed run keeps up to date:
| Page shows | Read from | Updated |
|---|---|---|
| Current Inventory | `cash.device_inventory_current(_line)` | Replaced by every run that changes the device; the prior version moves to `_hist` |
| Device down now | Open `health.downtime_episode` (`ended_at` NULL), `health.device_status_current` | By every run that reads a downtime row |
| Days until empty | `cash.device_projection` | Refresh queued for the touched devices after each run |
| Today so far | Today's `cash.device_daily_activity` row (`is_complete = 0` until the day closes) | Recomputed for every touched device on each run |
- **Latency is the feed tier's:** A nightly; B every 5–15 min (a 100,000-row micro-batch — stage, resend, recompute,
  rollups, reconciliation — took 24 s, `research/80` §5); C seconds, through iQ's Kafka stream.
- **Source limits.** ATM current = the last approved EOD (`basis = 'last_eod'`): CO has no intraday data. The EJ column
  `RemainingNotesDetails` could supply ATM remaining notes if populated, but it is empty in the dev data
  (`research/90`) and is not on the EJ allowlist (§13). There are no per-transaction views (§1); if Product needs
  intraday trends, an optional device × hour activity table at the same pattern would serve them.
- **Change notifications.** After each feed run ci-service pushes a notification (server-sent events; the change
  signal in §14.2 tells whichever `api` replica holds the session) to sessions whose scope contains a touched device; the page then re-reads through its scoped queries, so a
  notification carries no data. Each run already records the devices it touched (its `ingest.reconciliation` rows
  and recompute-queue entries), so no schema change is needed. Filtering notifications by scope is access control:
  Legal review with §11.
- **R1 proposal (Q5):** Tier B or C for TCRs (Product must give a freshness target; the PRD has none); for ATMs the
  last approved EOD, shown with an "as of" label carrying the EOD time.
````

## 10. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/export-and-report-specifications.md #0

Score: 1.000

````text
---
id: ARC-KIN-CI-002
title: Export and Report Specifications
artifact_type: export-spec
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 (export acceptance criteria)"
last_updated: 2026-10-28
review_due: TBC
---
**Source-backed.** Filenames are reproduced exactly as written in the source, including "Meridian Bank" (see OQ-001).
| Export | Trigger / page | Filename (as stated) | Columns / content stated | Requirement |
|---|---|---|---|---|
| EOD CSV | Historic EOD Inventory, "Export to CSV" | `Meridian Bank End of Day Totals Report.csv` | Date, Region, Branch, Device, Type, End of day total, each denomination $100 → $0.01; coin dispensers merged into linked TCR; covers selected date range | `REQ-CI-HEOD-006` |
| EOD audit report | Historic EOD Inventory, "Download audit report" | Printable, Kinective-branded, titled `{Client} End of Day Totals Report` | Repeating branded header/footer per printed page; Date, Region, Branch/Site, Device, Type, End of day total (no denominations); shows period, generated timestamp, record count, note that coin dispensers are included in linked TCR totals | `REQ-CI-HEOD-007` |
| ATM transactions CSV | ATM Usage, "Download transactions CSV" | `Meridian Bank ATM Deposit-Dispense {date}.csv` | Per day, device and denomination: Deposited, Dispensed, Net; per-device daily total row; denominations with no activity skipped; scope and period metadata | `REQ-CI-AUSE-007` |
| Cash order estimate CSV | Cash Order Management, "Export CSV" (disabled when no results) | `Meridian Bank Cash Order {date}.csv` | Metadata (scope, period); per device: Device, Branch, Current Inventory, Predicted Usage, Recommended Order, $100/$50/$20/$10/$5/$1 bill counts; TOTAL row | `REQ-CI-COM-008` |
| TCR transactions CSV | TCR Usage Health | `Meridian Bank TCR Deposit-Dispense {date}.csv` | Date, Device, Branch, Denomination, Deposited, Dispensed, Net; $100 → $0.01 skipping inactive; per-device daily "Total (all denominations)" row; scope/period metadata | `REQ-CI-TUH-005` |
| TCR usage report CSV | TCR Usage Health | `Meridian Bank TCR-TCD Usage Report {date}.csv` | Device, Type, Model, Connected to Hub, Communication Mode, Branch, Chart Group (quadrant), Transactions, Notes Moved, Downtime %, Left/Right/Access Usage %, L/R Imbalanced, Severity 3 and Severity 2 error counts, most common Severity 3 and Severity 2 error; scope/period metadata | `REQ-CI-TUH-006` |
````

## 11. 1492375953:cash-intelligence-golden-repo/cash-intelligence/architecture/extension-points.md #0

Score: 1.000

````text
---
id: ARC-KIN-CI-103
title: Cash Intelligence architecture — 12. Extension points (R2, R3, adjacent initiatives)
artifact_type: architecture
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-XR-TDD-001"
  - "SRC-CI-RES-001"
last_updated: 2026-11-05
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
| Future need | Where it lands | Change required |
|---|---|---|
| **R2 AI forecasting** | `fcst.model` + `model_selection` | New model row |
| **R2 external signals** (Fed rate, weather, events, pay days) | `ext.series (series_id, series_key, provider, unit, frequency)`, `ext.observation (series_id, obs_date, location_id NULL, value)` | Add tables in R2 |
| **R2 ATM downtime / health** | `health.*` with `source_system = 'cash_optimizer'`; CO operating hours (`OPERHR` schedules) → `location_hours` | Feed + mapping only |
| **R3 vault and drawer positions** (DC Gateway) | `ref.location` types `vault`/`drawer`, `cash.inventory_snapshot`, `ops.vault_balance_entry.source = 'dc_gateway'` | New `location_type` values and a feed |
| **R3 Check21 deposit volumes** | New `cash.location_daily_check_activity` at the same grain | One table |
| **Maintenance Intelligence** | `health.*`, `ops.service_record` (`source = 'csv_import'`) | Work-order tables later |
| **Enterprise Cash Digital Twin** | Reads `cash.*`, `fcst.*` through views/APIs | None |
| **Cross-client peer comparison** | Not in this database; separate anonymized store | Legal review first |
| **KBOP product roles** (KBOP R2) | `acc.role_mapping` rows mapping a product-role claim to a CI role; `user_location_access.source = 'kbop_claim'` if KBOP adds locations | Mapping rows; no DDL |
| **Scope from token claims** (Crossroads Contract 16; shell and identity increment) | `acc.v_user_*_scope` read claim-supplied branch ids and serviced models instead of CI's tables | View inputs only; page queries unchanged (§11) |
| **Breaches in the shared work surface** (acknowledge, assign, escalate) | The evaluator publishes `ci.breach.opened` / `ci.breach.resolved` through CI's own interface whose real adapter is the Crossroads services SDK (DEC-022; the SDK's identity is §16 Q62); a Crossroads journey per breach, keyed by `breach_id` (device and rule only correlate), raises a work item and owns the alert lifecycle; `ops.breach` keeps the domain history and the service-record link | Journey, work-item descriptor, gateway tool for reminders; needs a work-item withdraw transition when a breach resolves on its own (§16 Q35) |
| **Kiosk device type** (Kiosk+Serve, Genix) | `ref.device_type` `KIOSK_RECYCLER` (family `tcr`) or a `kiosk` family, set from `is_kiosk`; coin stays `COIN_DISPENSER` and rolls into its kiosk recycler; per-device bin roles where an FI repurposes a cassette | Mapping rows and one classification rule; no new feed (`research/37`) |
| **Datava outcome write-back** (Crossroads Step 6) | Breach outcomes from `ops.breach` | Only if required (§16 Q35) |
````

## 12. 1492375953:cash-intelligence-golden-repo/cash-intelligence/strategy/product-overview.md #0

Score: 1.000

````text
---
id: PROD-KIN-CI-001
title: Cash Intelligence — Product Overview
artifact_type: product-overview
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Objective"
  - "SRC-CONF-CIR-001 §Background"
last_updated: 2026-10-28
review_due: TBC
---
**Source-backed.** The following is what `SRC-CONF-CIR-001` states about the product; nothing further is known from the sources received.
- The **Cash Intelligence Dashboard** is an at-a-glance landing page that summarises cash operations across all views and links to each detailed page.
- The Cash Intelligence prototype (named `cash-analytics`) presents a Dashboard composed of **seven clickable summary widgets**. Each widget summarises a deeper page and is driven by **configurable thresholds defined in Settings**.
- The source page documents the Dashboard requirements and the default threshold settings that drive widget calculations.
The device fleet addressed by the product consists of ATMs, TCRs (with linked Coin Dispensers) and, in page titles, TCR/TCD devices, organised as Region → Branch/Site → Device. See `domain/domain-model.md`.
````

## 13. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md #0

Score: 1.000

````text
---
id: DEL-KIN-CI-006
title: Code repository baseline — what is already built
artifact_type: delivery-status
status: draft
content_state: derived
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "cash-intelligence-code-repo main 1e663714eeb9a2160817db23585ab723ddc19c8d (2026-11-27)"
  - "cash-intelligence-code-repo README.md, AGENTS.md, TEMPORARY-MEASURES.md and the READMEs of each folder"
last_updated: 2026-12-01
review_due: TBC
---
> **For generated backlogs and specs.** Astra does not read the code repository when it generates a backlog. This
> page tells it what `cash-intelligence-code-repo` already holds, so generated work extends that code instead of
> planning it again. It describes `main` at commit `1e663714` (2026-11-27) and adds no design: the architecture
> (`products/cash-intelligence/`) and the requirements (`02-requirements/`) win where they differ. Update this page
> when a merge request to the code repository builds or changes an item below.
States: **Built** — it works and has its tests. **Partial** — some of it is built; the gap is named. **Not started** —
nothing is built yet (at most a folder with a README). Paths are relative to the code repository's root.
Kotlin on JDK 25 with Ktor (§2a). ci-service is one image with two deployment units (`api`, `jobs`), chosen by `CI_UNIT`, and the maintenance steps run from
the same image.
| Item | What it does | Path | State |
|---|---|---|---|
| Shared code | Settings, per-unit database pools, `/health` and `/ready`, tenant list (`Tenants`), `TenantDb.tx`, `AuditWriter`, the audit hash chain (`AuditChain`), work queue, lock order, typed `Refusal`, controlled clock (`CI_CLOCK`), `Mailer` (SMTP), catalogue access and the local catalogue copies (`LocalCatalog`) | `services/common/` | Built |
| Configuration interface | `ConfigSource` with its local file adapter (`FileConfigSource`), validating each document against the config schema and keeping the last good version | `services/common/.../config/` | Partial: the Crossroads services SDK adapter is not built (TM-06, Q62) |
| Rule evaluator | Rule decisions, alert schedule in the tenant's or alert's time zone, one device per transaction | `services/common/.../rules/` | Built |
| Location rollups | Location rollups shared by ci-service jobs and ci-ingest | `services/common/.../rollup/` | Built |
| api unit: sign-in and session (§11 steps 1–5) | KBOP token check, claim checks, tenant resolution (FI user from the token, partner user from `CI-Tenant`), session start that upserts the user and audits it, the bootstrap user-administration rule, security events in `ci_catalog.security_event` | `services/ci-service/` (`Main.kt`, `Session.kt`, `access/SessionStart.kt`) | Built. Not yet: the alarm on a rising rate of security events |
| api unit: `GET /session`, `GET /session/tenants` | The contract's `Session` and the tenants a user may select | `services/ci-service/.../Main.kt` | Built |
| api unit: `GET /inventory/summary` | Current Device Inventory summary cards: devices and current cash in the user's scope, filtered by `locationId` and `deviceType` (REQ-CI-CDI-001, REQ-CI-CDI-005) | `services/ci-service/.../Main.kt`, `inventory/db/` | Built (summary cards only; the rest of the CDI page is not) |
| api unit: write use cases | User administration (role, locations, enterprise access, capability; 409 `last_admin` when no administrator would remain), service providers and their device models (`access/UserAdmin`); rules, assignments, recipients and replenish schedules with their calendar (`config/RuleConfig`, `ScheduleCalendar`); service records, attachments, vault entries, export audit (`ops/ScopedWrites`). Each is one transaction with its audit row | `services/ci-service/.../access/`, `config/`, `ops/` | Partial: tested at integration level, but no API endpoint calls them yet (TM-16) |
| api unit: dev sign-in (development only) | `/mfe/ci/dev/open?user=` and `/mfe/ci/dev/token?user=`: the harness page signed in as a seeded user; routed only when `CI_DEV_SIGNIN_ISSUER` is set | `services/ci-service/.../DevSignIn.kt` | Built |
| jobs unit | Scheduler on job leases with an epoch fence: rule sweep, rule_eval queue items, reminders, alert sender, projection (days until empty and full), rollup items, calendar extension, TCR baseline forecast and its weekly archive, queue purge, configuration watermark | `services/ci-service/.../jobs/` | Built. Not yet: the change-signal poll |
| Job command line | Runs one job once for one tenant (`ci-service job <name> --tenant <id>`; locally `dev/ci.sh job ...`) | `services/ci-service/.../jobs/JobCommand.kt` | Built |
| Maintenance unit | Audit chain verification, audit archive and its verification, offboarding steps 1, 3, 6–7, re-onboarding from the archived head, month partitions; run as `ci-service maint <step>` | `services/ci-service/.../maint/` | Partial: no CronJob; the archive is a database stand-in, not the tenant's S3 bucket (TM-10) |
| ci-ingest: skeleton and catalogue refresh | `/health`, `/ready`, tenant wiring, refresh of each tenant's local catalogue copies on the change signal | `services/ci-ingest/` | Built |
| ci-ingest: CO batch interface (§5.5) | `POST /connector/v1/batches` and `GET /connector/v1/health`: token check, connector registration, tenant from the token only, shape check, idempotent storage in `ingest_connector_run` and `ingest_connector_batch` | `services/ci-ingest/.../ConnectorRoute.kt`, `ConnectorBatches.kt` | Built (transport only; stored batches are not staged, TM-08) |
| ci-ingest: staging, recompute, EOD capture | Stage Link journal rows, recompute device-day facts, error events, reconciliation controls and rollups, nightly EOD capture, close stale downtime episodes | `services/ci-ingest/.../staging/` | Partial: reached only through `ci-ingest job ...` (`dev/ci.sh ingest`); no iQ feed readers, no CO batch-to-staging, no EOD schedule, no reconciliation sweep (TM-16, TM-08) |
| Item | What it does | Path | State |
|---|---|---|---|
| CO connector | Runs at the bank: checks CO's catalogue fingerprint (fails closed on an unknown version), reads the allowlisted tables and columns over a 7-day window or whole, keeps runs in a durable outbox, sends them to ci-ingest with an OAuth client-credentials token, retries and parks as §5.5 says | `connectors/co-connector/` | Partial: no packaging, installer, updates or scheduler at the bank (Q43, Q52) |
| Item | What it does | Path | State |
|---|---|---|---|
| Micro-frontend | React 19 web component `kbop-cash-intelligence` from the Crossroads template, served by the api unit at `/mfe/ci/`, on the vendored Prism copy (TM-07) | `frontend/` | Built (skeleton) |
| Home view | Shows the signed-in user's institution, CI role and access, and the current cash summary card for admin and user roles | `frontend/src/app/views/HomeView.tsx` | Partial: the dashboard replaces it. No other page is built |
| Routes | One index route (Home) and a not-found route | `frontend/src/app/routes.tsx` | Partial |
| Partner tenant switcher | Lets a partner user choose an institution | — | Not started (TM-13) |
| Item | What it does | Path | State |
|---|---|---|---|
| Tenant tables by area | `ref_`, `ingest_`/`stg_`, `cash_`, `health_`, `fcst_`, `cfg_`/`ops_`, `acc_` | `db/tenant/V1_10` … `V1_70` | Built (the R1 baseline; edited in place until the first release) |
| History tables and triggers | Generated by `db/tools/gen_history_ddl.py` | `db/tenant/V1_75__history_triggers.sql` | Built |
| Scope views and read views | `acc_v_user_device_scope`, `acc_v_user_location_scope`, `acc_v_user_rollup_scope`; device rollup, effective rule and cash order views | `db/tenant/V1_80__views.sql` | Built |
| Audit log | `audit_audit_log` and `audit_chain_head`, with triggers for id, time, hash chain and append-only guards | `db/tenant/V1_60__cfg_ops.sql`, `V1_81__audit.sql` | Built |
| Grants | Every unit role's grants, table by table, matching `tests/db/expected_grants.txt` | `db/tenant/V1_85__grants.sql` | Built |
| Catalogue and audit archive | `ci_catalog` (tenants, partner grants, source instances, connector registration, job leases, security events, change signal) and the audit-archive stand-in | `db/catalog/`, `db/audit-archive/` | Built (the archive is a stand-in, TM-10) |
| Item | What it does | Path | State |
|---|---|---|---|
| Config schema (Contract 9) | JSON Schema of one tenant's configuration: every §10.1 setting with type, range and default, and the §10.2 rule parameters | `schemas/config/product.v1.json` | Built. Registration with the Platform Config Service waits for the services SDK (Q62) |
| Local tenant configurations | One document per seeded tenant | `dev/config/tenant-<id>.json` | Built |
Built from `05-delivery/harness/harness-intent.md`. Steps 1 to 6 are done; staging the CO batches is the next step.
| Item | What it does | Path | State |
|---|---|---|---|
| `dev/ci.sh` | One entry point for everything, in pinned Docker images: `up`, `seed`, `rebuild`, `reload`, `check`, `check-golden`, `sync-contract`, `lint`, `test-unit`, `test-service`, `test-quick`, `test-db`, `test-frontend`, `app`, `stack`, `smoke`, `e2e`, `ui-open`, `frontend-watch`, `token`, `job`, `ingest`, `maint`, `sources`, `check-sources`, `sim-iq`, `sim-co`, `test-contracts`, `test-connector`, `status`, `down`, `reset` | `dev/ci.sh`, `dev/README.md` | Built |
| Seed sets | `small`, `quick`, `roles`, `offboard`, `large`; deterministic synthetic data, checked by `check-seed` | `dev/seed/sets.json`, `tests/db/gen/` | Built |
| Source simulators | iQ (Mongo and Kafka) and Cash Optimizer with EJ (SQL Server); each prints a manifest of its behaviours with the outcome ingestion must produce (`build/sim/`) | `dev/sim/iq/`, `dev/sim/co/` | Built |
| Contract tests | iQ and CO recorded shapes with four fixture cases each; a copy of the API contract checked against every acceptance response | `tests/contracts/` | Built |
| Mock token issuer | KBOP-shaped tokens for the seeded users, bad-token variants, client-credentials tokens for development connectors | `dev/mock-issuer/` | Built |
| Dev sign-in | `dev/ci.sh ui-open [user]` opens the page signed in as a seeded user | `DevSignIn.kt` (see §1) | Built |
| Ingress stub | Stands in for the Crossroads Ingress Gateway in front of ci-ingest | `dev/ingress-stub/` | Built (local only; no route in `config/ingress/` yet) |
| Other stand-ins | Mailpit for email; MinIO buckets with Object Lock | `dev/compose.yaml`, `dev/minio/` | Built |
| Pipeline | `check`, then `unit`, `service`, `test-db`, `frontend`, `app` and `sources` lanes by what a merge request changes | `.gitlab-ci.yml` | Built |
| Lane | What it runs | Command | State |
|---|---|---|---|
| Unit | Untagged JUnit and ktlint, no database, including `PageScopeTest` (every registered page query names a scope view bound to `:user_id`); Vitest for the frontend | `dev/ci.sh test-unit`, `test-frontend` | Built |
| Integration | `@Tag("integration")` tests against a seeded database (keys, grants, tenancy, scope views, staging and recompute, audit chain, offboarding); `test-db` also runs the seed, reconciliation and lineage checks | `dev/ci.sh test-quick`, `test-db` | Built |
| End to end (API) | Cucumber features `session`, `partner`, `inventory`, each response checked against the API contract | `services/ci-service/src/test/resources/features/` | Built |
| End to end (browser) | Playwright: dev sign-in and Home | `frontend/e2e/`, `dev/ci.sh e2e` | Built |
| End to end (sources) | Simulators, contract tests, the CO connector sending a run to ci-ingest | `dev/ci.sh stack quick sources`, `test-contracts`, `test-connector` | Built |
| Page examples | Hand-worked cases for seven pages not built yet, to be turned into each page's tests | `services/ci-service/src/test/resources/acceptance-examples/` | Material only, not run (TM-15) |
Helm chart, Harness pipelines and OpenTofu modules (`deploy/`); the ingress route declaration (`config/ingress/`); the
ABS brief (`docs/brief.md`); every page, and every API endpoint of the contract except `/session`, `/session/tenants` and
`/inventory/summary`; the iQ feed readers; CO staging and the items under "Designed, not yet built" in the code
repository's `TEMPORARY-MEASURES.md`.
- **Extend what is listed here; do not plan it again.** A Built item gets no epic or story to create it. A Partial
  item gets stories only for its named gap.
- **A story that touches a listed item names the existing module or path** (for example "add the user-administration
  endpoints over `access/UserAdmin`", not "build user administration").
- **The harness is built** (DEC-014). A story uses `dev/ci.sh`, the seed sets, the simulators and their manifests, the
  mock issuer and the dev sign-in; it does not plan them.
- A temporary measure (`TM-nn`) ends by its exit condition in the code repository's `TEMPORARY-MEASURES.md`; a story
  that removes one names it.
````

## 14. 1492375953:cash-intelligence-golden-repo/docs/draft-status-and-gaps.md #0

Score: 1.000

````text
---
id: DOC-KIN-CI-GAPS
title: Draft Status and Known Gaps
artifact_type: status-note
status: draft
content_state: derived
owner_role: Golden Repo Administrator
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
last_updated: 2026-11-03
review_due: TBC
---
This is v0.1. The table shows which scaffold areas are populated from the source and which are empty because the source has nothing for them.
| Area | Status | Reason |
|---|---|---|
| `global/` operating guidance | Populated (derived from Astra guideline) | Not customer-specific |
| `products/cash-intelligence/strategy`, `domain` | Populated | Objective, background, pages, domain model are in the source |
| `products/.../architecture`, `data`, `integrations` | Populated, *approved-design* (DEC-006) | Architecture owner's design, approved 2026-11-05; Product Owner agreement and Legal review pending |
| `products/.../operations`, `evidence` | Empty | Runbooks and verification evidence not yet written; evidence is held outside the repo (`SRC-CI-RES-001`) |
| `global/03-engineering-architecture` | Crossroads ABS obligations | Source-backed from `SRC-XR-TDD-001` |
| `projects/.../00-governance` | Charter + intake status only | No roles, risks, regulatory or retention statements in source |
| `projects/.../01-business-product` | Populated | Source-backed; no success measures in source |
| `projects/.../02-requirements` | Fully populated | 84 rows + 16 thresholds |
| `projects/.../03-design-architecture` | Routes, exports, touchpoints | Touchpoints now point to the approved architecture; NFR targets still absent |
| `projects/.../04-data-ai` | Conceptual dictionary only | Derived from attribute names in source |
| `projects/.../05-delivery` | Delivery model; R1 harness specification and testing guide | Delivery model proposed (DEC-012); harness approved (DEC-014) and built in the code repository; testing guide approved (DEC-024) |
| `projects/.../07-release-operations`, `09-archive` | Empty | Not in source |
| `projects/.../06-quality-security` | Access-control extract only | Source has RBAC requirements; nothing else security-related |
| `projects/.../08-evidence-decisions` | Populated | Source record, source index, decision log |
Next inputs expected: prototype (if later admitted), owner assignments, a delivery plan, release and operations content, resolution of open questions, Product Owner agreement to DEC-006, DEC-007 and DEC-012, Legal review of the architecture's compliance topics, coding standards, NFR targets.
````

## 15. 1492375953:cash-intelligence-golden-repo/docs/minimum-brd-context-pack.md #0

Score: 1.000

````text
---
id: DOC-KIN-CI-BRD-PACK
title: Minimum BRD Context Pack
artifact_type: selection-guide
status: draft
content_state: derived
owner_role: Golden Repo Administrator
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-ASTRA-IMPL-001 §9-10"
  - "SRC-CONF-CIR-001"
last_updated: 2026-12-01
review_due: TBC
---
Use explicit Astra file selection for this pack when the goal is a source-grounded BRD. The pack is deliberately small; add the per-area `req-*.md` files when the flow needs full acceptance-criteria detail for a specific page.
| # | File | Why required |
|---|---|---|
| 1 | `projects/.../01-business-product/business-context.md` | Objective and background as stated in the source |
| 2 | `projects/.../01-business-product/scope-and-boundaries.md` | The pages in scope and what the source does not cover |
| 3 | `projects/.../01-business-product/personas-and-roles.md` | Admin / User / Service Provider and the actor wording used in stories |
| 4 | `projects/.../01-business-product/business-rules.md` | Classification, flagging, recommendation and rebalancing rules |
| 5 | `projects/.../01-business-product/glossary.md` | Terms as used in the source |
| 6 | `projects/.../02-requirements/requirements-index.md` | All 84 requirement IDs with their area and file |
| 7 | `projects/.../02-requirements/default-threshold-settings.md` | The 16 configurable defaults |
| 8 | `projects/.../02-requirements/assumptions-dependencies-open-questions.md` | Prevents silent invention where the source is incomplete |
| 9 | `projects/.../03-design-architecture/navigation-and-routes.md` | Routes, page titles and navigation stated in the source |
| 10 | `projects/.../03-design-architecture/external-touchpoints.md` | Host system, email alerting, exports, file upload as stated |
| 11 | `projects/.../04-data-ai/conceptual-data-dictionary.md` | Entities and attributes named in the source |
| 12 | `projects/.../08-evidence-decisions/source-index.md` | Provenance and authority rules |
| 13 | `projects/.../05-delivery/delivery-model-and-gates.md` | How a BRD relates to this repository: cite `REQ-CI-*`, add nothing (DEC-012, proposed) |
| 14 | `projects/.../05-delivery/code-repo-baseline.md` | What the code repository already holds, so a backlog extends it instead of planning it again |
Before generation, verify every selected file is vectorised and not stale (`SRC-ASTRA-IMPL-001` §10, §12).
````

## 16. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md #0

Score: 1.000

````text
---
id: REQ-CI-HEOD
title: Requirements — Historic EOD Inventory
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Historic EOD Inventory"
last_updated: 2026-10-28
review_due: TBC
---
**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *Historic EOD Inventory*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.
**User story:** As a user, I can view aggregate end-of-day balances over time so that I can see trends.
**Acceptance criteria:**
1. The view displays a multi-line chart of EOD totals over the selected date range.
2. One line is shown per region, branch, or device depending on the current drill level.
3. The Y-axis is abbreviated in thousands (k) and tooltip values are currency-formatted.
4. The chart is hidden when the selected range is a single day.
**User story:** As a user, I can drill from region to branch to device so that I can analyze at any level.
**Acceptance criteria:**
1. The default view level is regions.
2. Drill-down is performed via breadcrumb dropdown picker menus for region and branch.
3. The user can jump directly to any region or branch via these menus.
4. The breadcrumb path displays a count chip at each level.
5. The device level does not drill down further.
**User story:** As a user, I can choose a time period so that I can focus my analysis.
**Acceptance criteria:**
1. Preset periods are available: 7, 14, 30, 60, and 90 days, defaulting to 30 days.
2. Custom Start and End date pickers are available.
3. Selecting custom dates overrides the preset period and adds a 'Custom' option to the period selector.
**User story:** As a user, I can filter by device type so that I can focus on ATMs or TCRs.
**Acceptance criteria:**
1. A Device Type selector offers: Both (default), ATMs Only, TCRs Only.
2. The filter applies at all drill levels.
**User story:** As a user, I can see per-device EOD denomination detail so that I can inspect composition.
**Acceptance criteria:**
1. The denomination breakdown table is shown only at the device level.
2. The table is collapsible.
3. Columns are: Date, Device, EOD Total, and each denomination ($100 through $0.01).
4. The table is paginated with options of 10, 25, 50, and 100 rows per page, defaulting to 25.
**User story:** As a user, I can export EOD data to CSV so that I can analyze it externally.
**Acceptance criteria:**
1. An 'Export to CSV' action downloads a file named 'Meridian Bank End of Day Totals Report.csv'.
2. Columns are: Date, Region, Branch, Device, Type, End of day total, and each denomination ($100 through $0.01).
3. Coin dispensers are merged into their linked TCR and not exported as separate rows.
4. The export covers the selected date range.
**User story:** As a user, I can download a branded audit report so that I can share a print-ready EOD summary.
**Acceptance criteria:**
1. A 'Download audit report' action opens a printable, Kinective-branded report titled '{Client} End of Day Totals Report'.
2. The report has a repeating branded header and footer on each printed page.
3. Columns are: Date, Region, Branch/Site, Device, Type, and End of day total (no denomination columns).
4. The report displays the period, generated timestamp, record count, and a note that coin dispensers are included in linked TCR totals.
5. Coin dispensers are merged into their linked TCR and not shown as separate rows.
**User story:** As a user, I can see a TCR's coin inventory merged in so that EOD totals are complete.
**Acceptance criteria:**
1. Coin dispensers are not shown as separate entries.
2. A coin dispenser's EOD total and denominations are merged into its linked TCR.
3. TCR device labels are suffixed with '(+ coins)'.
4. This merging applies to the chart, denomination table, CSV export, and audit report.
````

## 17. 1492375953:cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md #0

Score: 1.000

````text
---
id: ARC-KIN-CI-100
title: Cash Intelligence architecture — overview and decisions
artifact_type: architecture-overview
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-JIRA-BAP-001"
  - "SRC-CONF-PRD-001"
  - "SRC-XR-TDD-001"
  - "SRC-CI-RES-001"
last_updated: 2026-11-05
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
>
> **Legal review required.** This file covers retention, staff-data handling, tenant isolation and fail-closed access scoping (detail in the linked files). These touch compliance: Kinective's Legal team must review them before they are relied upon or selected as Astra context.
Target: **MySQL 8** (InnoDB; 8.0.36+ and 8.4 LTS feature set only, so it runs unchanged on AWS RDS or Aurora MySQL 3
and on Oracle Cloud MySQL HeatWave; the hosting choice is open, §16 Q21). Naming: `snake_case`. CI is an ABS (Agentic
Banking Solution) built on the **Crossroads Foundation** platform (§2a). The logical areas (`ref`, `cash`, `cfg`, …) are
written `area.table` in this document for readability and implemented as **table-name prefixes in one database per
tenant** (`ref_device`, `cash_inventory_snapshot`). Only CI's own store is MySQL; the source systems are unchanged.
MySQL-specific implementation patterns are in §15. Scope: R1 design-complete; R2 (AI forecasting, external signals) and R3
(vault/drawer via DC Gateway, Check21) have extension points but no detailed tables.
The architecture was written and checked by the Cash Intelligence architecture owner against the registered sources: the Confluence requirements (`SRC-CONF-CIR-001`), the PRD (`SRC-CONF-PRD-001`), the Jira R1 stories (`SRC-JIRA-BAP-001`) and the Crossroads Foundation TDD v0.5 (`SRC-XR-TDD-001`). Source-system behaviour (Link/S4, S4DataSync, iQ, Cash Optimizer, KBOP) was verified in code, and the schema was built and tested on MySQL 8; those records are in `SRC-CI-RES-001`, cited as `research/nn`. Every acceptance criterion was traced to the design, every source-fed column has a registered origin (`lineage-register.md`), and a consistency review after the move onto Crossroads lists what must be re-run (`research/95`). The physical DDL and its tests are not in this repository; they will live with the code.
| # | Decision | Consequence |
|---|---|---|
| A | **Standalone data, platform services from Crossroads** — CI has its own ingestion, read model and breach alerting; hosting, identity, product configuration and tenancy follow Crossroads (§2a) | CI reads the source systems itself and shares no tables with other products. No cash data and no breach state goes onto Crossroads topics or Orkes |
| B | **MySQL 8**, decided; hosting open (AWS or Oracle Cloud) | Portable MySQL 8.0/8.4 features only; implementation patterns (versioning, filtered uniqueness, analytics) in §15 |
| C | **Freshness: design for options** | Same schema serves daily batch, micro-batch and push (§4) |
| D | **CI owns the configuration shape; the Crossroads Platform Config Service stores it** | Settings and rule parameters live in the platform, validated against CI's schema (§10). Rule identity, assignments, recipients and replenish schedules stay in CI's database. Values may be seeded from Cash Optimizer at onboarding |
| E | **Forecasting is pluggable; CI stores all forecasts with history** | Model registry + run vintages; R1 loads CO forecasts for ATMs and computes a baseline for TCRs (§9) |
| F | **Leave room for R2/R3** | Extension points in §12 |
| G | **No made-up data** | Every column has a registered origin (Appendix A). A value with no source is stored as NULL with a reason, never imputed silently. Every feed run is reconciled against its source (§5.3) |
| H | **One database and one object-storage bucket per tenant** (Crossroads D-22) | No pooled placement. Isolation between tenants is structural; `tenant_id` stays on every row for audit and portability (§14.1) |
| I | **Breach alerting stays in CI** | A three-state lifecycle over CI's own data needs no workflow engine. A Crossroads journey is the extension point if breaches join the shared work surface (§10.3, §12) |
One topic per file. Section numbers are kept so cross-references (§n) resolve through this table; a subsection (§7.3a, §10.1) lives in its parent's file unless listed.
| Section | Topic | File |
|---|---|---|
| §1–§2 | What CI is; design principles; decisions A–I | `products/cash-intelligence/architecture/architecture-overview.md` |
| — | How CI uses Crossroads in R1 (from the 2026-11-02 review) | `products/cash-intelligence/architecture/crossroads-platform-fit.md` |
| §2a | Platform and services | `products/cash-intelligence/architecture/platform-and-services.md` |
| §2b | ci-service API contract (DEC-016); the machine-readable contract is `ci-service-api.openapi.yaml` beside it | `products/cash-intelligence/architecture/api-contract.md` |
| §3 | Schema map and data flow | `products/cash-intelligence/data/schema-map.md` |
| §3.2 | Data processing flow | `products/cash-intelligence/data/data-processing-flow.md` |
| §4 | Freshness options | `products/cash-intelligence/integrations/freshness-options.md` |
| §5 | Ingestion, staging and reconciliation | `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` |
| §6 | Reference data | `products/cash-intelligence/data/reference-data.md` |
| §7 | Cash facts | `products/cash-intelligence/data/cash-facts.md` |
| §8 | Device health (BAP-21, BAP-85) | `products/cash-intelligence/data/device-health.md` |
| §9 | Forecasting | `products/cash-intelligence/data/forecasting.md` |
| §10 | Configuration, rules and CI-owned operational data (BAP-92, BAP-77, BAP-78) | `products/cash-intelligence/data/configuration-and-rules.md` |
| §10.3 | Rule state, breaches, alerts and service records | `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` |
| §11 | Identity and access (Roles stories, BAP-110, PRD §8) | `products/cash-intelligence/architecture/identity-and-access.md` |
| §12 | Extension points (R2, R3, adjacent initiatives) | `products/cash-intelligence/architecture/extension-points.md` |
| §13 | Cross-cutting: audit and security | `products/cash-intelligence/architecture/audit-and-security.md` |
| §14 | Physical design, volumes and retention | `products/cash-intelligence/data/physical-design-volumes-and-retention.md` |
| §14.1 | Tenancy and deployment model | `products/cash-intelligence/architecture/tenancy-and-deployment-model.md` |
| §14.2 | Deployment and scaling | `products/cash-intelligence/architecture/deployment-and-scaling.md` |
| §14.3 | Repositories, deployment and local development | `products/cash-intelligence/architecture/repositories-and-local-development.md` |
| §15 | MySQL implementation patterns (decision B) | `products/cash-intelligence/data/mysql-implementation-patterns.md` |
| — | DDL deviations register: where the built DDL departs from or fills a gap in these sections (DEC-027) | `products/cash-intelligence/data/ddl-deviations.md` |
| §16 | Open questions (Q1–Q64) and questions for the KBOP team | `products/cash-intelligence/architecture/open-questions.md` |
| Appendix A | Data lineage register | `products/cash-intelligence/data/lineage-register.md` |
CI is a **read-mostly analytics product over cash records** (positions, flows, orders, device health), unifying two
legacy estates that never shared data:
| Estate | Devices | Source of record | How CI gets it |
|---|---|---|---|
| Link/S4, through iQ | TCR, TCD, coin dispenser (kiosk recyclers arrive as TCRs, §6) | `cfm_*` database per bank (one DB may hold several clients), synced by S4DataSync to **iQ**, which is shared and multi-tenant on Kinective AWS | Read iQ's Kafka `s4-sync-table` or its Mongo copies (`s4_sync_cfm_*`). Link itself is not read (§4) |
| ESQ Cash Optimizer (CO) | ATM, CDM, recycler | `CashManagementDB` database per bank or cohort, on-prem | A CI-owned CO connector at the bank: windowed read-only extract (CO has no change tracking) |
| ESQ EJ parser (`SSTRMM`) | ATM | `EJ_TRANSACTIONS` | Through the same connector; ATM transaction counts only, strict allowlist (§7.3) |
Engineering's constraint (kickoff, 2026-10-22): **"No changes in the source applications… There'll be a data
pipeline."** CI is about cash records, not transactions, so it stores **daily device-level facts and
current state**, not a transaction ledger. Source journal rows exist only transiently in staging (§5). Line-level
journals and check images are out of scope: CI ingests no check images or card data from any source, and where
they live (a separate journal service is proposed) is open (§16 Q57); user uploads are limited by the attachment rule in §13. One request
goes beyond that constraint and needs the Link/S4 and iQ teams' agreement: syncing the reference tables iQ lacks (§4).
CI itself writes only: service records, breach and alert state, user-entered vault balances, rule assignments and
recipients, CI roles and access scope (until host claims carry them, §11), and its own forecasts. Settings and rule
parameters are written to the Platform Config Service (§10). Identity belongs to the host (KBOP); CI references it.
**Tenant.** A CI tenant is the **organisation that manages the cash and subscribes to CI**. That is usually a bank or
credit union, but it can be a non-bank, such as a processor or an ESQ client that runs ATMs for others. Being a bank is
not what makes a tenant; owning the cash operation and the subscription is. In Crossroads terms a tenant is one
**institution** (`institutionId`); in KBOP terms it is one FI entity (`entity_id`, the Kinective ID). One tenant can
span several Link clients, iQ clients or CO tenants (`ref.tenant_external_key`); one device belongs to exactly one
tenant. Where this document says "FI" or "bank" it means a tenant, except where it names KBOP's FI entity type. A
tenant that serves several banks' devices may need an optional grouping level above region (open, §16 Q34).
---
| # | Principle | Driven by |
|---|---|---|
| P1 | **Daily device facts are the core.** Grain: device × business date (× denomination). Every page in R1 is a slice or roll-up of these plus current state | All analytics pages; "cash records, not transactions" |
| P2 | **CI keeps its own history.** iQ's Mongo copies (`s4_sync_cfm_*`) keep raw journal, start-inventory and downtime rows indefinitely (back to 2023 in the test environment), so onboarding backfills from them; Link itself also retains journals and start inventory (purge is opt-in, disabled devices only). CO overwrites hopper profiles and `PreForecast` in place. CI snapshots what it ingests and never depends on re-reading history later | `research/60` C1, C2, C5; `research/82` S-N16, S-N20; `research/91` |
| P3 | **Explicit business date, assigned once per source with that source's own rule.** Link: UTC timestamp → branch IANA zone, then the EOD cutoff (before 09:00 local → previous day). CO: UTC − fixed `TermOffset` minutes (CO's own inverse, no DST); EJ auto-loads: the stored local date. Never re-derive one source's date with another's rule | `research/60` headline 2–3, C4 |
| P4 | **Counts are truth, amounts are derived.** Denomination detail stores counts and a `denomination_id`; amounts are persisted computed columns. Where a source gives amounts (CO tenants with `Cash_Mode = Amount`), counts are amount ÷ face value, rounded, with the residual kept in `amount_residual`; `Bill_Count` tenants already give counts. Money is `DECIMAL(19,4)` | NFR "exact money"; C18; `research/82` S-N4, S-N22 |
| P5 | **One database per tenant; `tenant_id` on every row anyway.** Tenants are separated by database and credential (decision H). `tenant_id` still leads every primary key (pre-tenant lookups and staging keys excepted, §15), so rows stay self-describing in audit, exports and moves, and a routing bug that reaches the wrong database still finds no matching tenant | Crossroads D-22, Contract 13 |
| P6 | **Idempotent, source-keyed ingestion.** Every ingested row has a natural key `(source_instance_id, source_table, source_pk)`. Source identities are per database, not global (Link `cfm_journal.id`, CO `TenantId = 100` everywhere). Replays upsert. Never key on payload hash | `research/60` C3, C13 |
| P7 | **Resolve identities through alias tables, with validity dates.** One device has four ids in Link; a CO terminal can change `TermId` over time. `*_source_xref` is the single resolution point | `research/60` C7 |
| P8 | **Config versioned, with defaults and explicit precedence.** Settings and rule parameters are versioned by the Platform Config Service against CI's schema; rule assignments and recipients are versioned rows in CI. Exclusive rule types resolve to exactly one rule per target, falling back to a tenant default rule | Settings epic; `research/50` G3; Crossroads Contract 9 |
| P9 | **Identity referenced, scope applied by the service, fail-closed.** CI stores host ids, not credentials. Branch and device-model scope is a join every page query makes on the caller's `user_id` (`acc.v_user_device_scope`); no scope rows means no data. Nothing depends on database session or connection state | Roles stories; G13; `research/81` N1; `research/35` D1–D3; Crossroads Contract 16 |
| P10 | **No end-customer PII, minimal staff data.** No member, account or card data in any ingested column. Staff data limited to what a story needs. Source free text excluded by per-feed allowlist. The staff data CI holds is listed in §13.1 | Org policy |
| P11 | **Derived values are computed at request time**, except rule/alert state, device projections and the optional dashboard 90-day aggregate (§15), which are materialized and **refreshed on any input change, including configuration changes** | Keeps Settings instantly effective; G4 |
| P12 | **Every value has a registered origin.** Source column, CI derivation, user entry, or not available (Appendix A). "Not available" columns are NULL plus a `*_source` or quality flag that tells the page to exclude, not to rank as zero | Decision G |
````

## 18. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/harness-intent.md #0

Score: 1.000

````text
---
id: DEL-KIN-CI-002
title: R1 harness — technical intent
artifact_type: technical-intent
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CI-RES-001"
  - "SRC-XR-TDD-001"
last_updated: 2026-12-07
review_due: TBC
---
> **Approved: R1 harness specification (DEC-014).** The harness is built directly from these files in `cash-intelligence-code-repo`, through reviewed merge requests, with no BRD or Jira backlog. Restates the approved architecture (§14.3, §15, §5.1–§5.4); it adds no design. Where it and the architecture differ, the architecture wins. Synthetic data only.
**Project:** Cash Intelligence · **Code:** `cash-intelligence-code-repo`
All other Cash Intelligence work (the R1 data platform and the R1 business features) is built, and tested by its
developers, in this harness. It has to come first. With it, developers and coding agents can build and test every
part of CI on their own machines and in CI pipelines, without access to any bank, iQ, Cash Optimizer, KBOP or
Crossroads environment, and with synthetic data only.
The design is decided. The harness is built from this intent and the architecture, not redesigned:
- `products/cash-intelligence/architecture/repositories-and-local-development.md` (§14.3): repository layout, `dev/`,
  the stand-in for every outside system.
- `products/cash-intelligence/data/mysql-implementation-patterns.md` (§15) and the Flyway changesets already in
  `db/` of the code repository: the database baseline, tested on MySQL 8.4.
- `products/cash-intelligence/architecture/deployment-and-scaling.md` (§14.2): two replicas per service, leases,
  epoch fencing, change signal.
Where this document and the architecture differ, the architecture wins.
In `cash-intelligence-code-repo` (`main`):
- The folder layout of §14.3, with a README per folder.
- `db/`: Flyway changesets for the tenant databases (`V1_00` … `V1_91`), the catalogue and the audit archive.
- `tests/db/`: the database test suite (42 correctness tests, 4 tenancy tests, a reconciliation oracle, page and job
  timings), a synthetic data generator (`tests/db/gen`) and `deploy.sh`, which applies the changesets the way Flyway
  would.
That was the state when this intent was approved. Since then H1 and H2 (§4) have been built in the code repository:
`dev/` (the environment, simulators and stubs), the service skeletons in `services/`, the CO connector's read side in
`connectors/`, and the `frontend/` skeleton; `dev/README.md` there is the developer's manual, and
`testing-with-the-harness.md` (this folder) says how specifications and test cases use it. `deploy/` is not started (§5).
One command starts a working local CI, and the same environment runs in the GitLab pipeline on every merge request.
Two increments. H1 unblocks the business-feature track and the data-platform work inside CI (staging to core
transforms, jobs, reconciliation, from seeded staging rows). H2 unblocks the data-platform work that reads a source
(connectors, reader adapters, per-run schema checks). Business features start once H1 is done; they do not wait for
H2.
1. **Compose and profiles.** `dev/compose.yaml` with profiles *db* (database only), *app* (database + services +
   stand-ins needed by the UI) and, in H2, *sources* and *all*.
2. **Database.** MySQL 8.4 with two tenant databases, the catalogue and the audit archive, built by **real Flyway**
   from `db/` (replacing `deploy.sh`'s emulation), plus a provisioning script that does what the platform's
   provisioning job does: create the databases and the per-unit logins (`ci_api`, `ci_jobs`, `ci_ingest`, `ci_maint`
   and their `_cat` logins) with credentials generated per run and never committed.
3. **Seed data.** The fact-table seed sets in `seed-data.md` (this folder), loaded by one command, repeatable.
4. **Service skeletons.** `services/ci-ingest` and `services/ci-service` (Kotlin, JDK 25, Ktor) that build, start,
   report health, connect to their tenant database through the per-unit login and read their configuration through
   CI's configuration interface (DEC-022). `ci-service` starts as two units (`api`, `jobs`); `api` is the Crossroads
   micro-frontend template's server half (`crcommons-mfe-server`, DEC-021), serving the frontend bundle and
   `/api/v1`, with CI's §11 checks on top of the library's. Two replicas of each run locally.
5. **Frontend skeleton.** `frontend/` React web component from the micro-frontend template on Prism React: the template's
   vendored Prism copy until a published release supports React 19, has the rail-panel Sidebar and Crossroads' web half is written against it (DEC-023, §16 Q60), that builds, loads in the template's development harness page and calls one
   `ci-service` endpoint with the token it is given.
6. **Identity stand-in.** The template server library's development token mode to run the app, and a mock token
   issuer with its own JWKS for the security tests: valid tokens per role (admin, user, service provider) and
   tenant, and bad ones (wrong signature, expired, wrong institution).
7. **Configuration stand-in.** The local adapter of CI's configuration interface (DEC-022): it reads `dev/config`,
   validates each document against `schemas/config/product.v1.json` and notifies subscribers when a document
   changes. No stand-in of the Config Service API; the real adapter is the Crossroads services SDK once delivered, or
   its test double (§16 Q49, Q62). H1 needs reads only: writing a configuration version and activating it (rule
   creation's "one rule, two stores, one write", §10.2, and the Settings pages) is added to the interface and the
   local adapter with the first feature that writes. The template's Crossroads libraries are a committed copy until they are published
   to JFrog (§16 Q61), a temporary measure in the code repository.
8. **Email and time.** Mailpit to capture outgoing email; a clock the tests control.
9. **Pipeline.** GitLab CI on every merge request: build, unit tests, start the *db* profile, run Flyway, run
   the database tests (Kotlin, next to the code they test, with the reconciliation oracle and the lineage check), start
   the *app* profile and run a smoke test. Harness pipelines
   come later (the Astra Harness adapter is not ready); `deploy/` stays a placeholder in this intent.
10. **Developer guide.** `dev/README.md`: prerequisites, one-command start per profile, reset, running each test suite.
1. **iQ:** Mongo with an iQ simulator writing the `s4_sync_cfm_*` documents, and one Kafka node with several
   partitions carrying the `s4-sync-table` messages.
2. **Cash Optimizer:** a CO database with the allowlisted tables, a CO simulator (daily imports, approvals that change
   rows, EJ loads) and the real CO connector reading it.
3. **Object storage:** MinIO with Object Lock, standing in for the per-tenant bucket.
4. **Ingress:** a gateway stub that checks the token, strips client-supplied institution headers and forwards to
   ci-ingest.
5. **Contract tests:** one test set per simulator, run against the simulator and (where access is granted) the real
   system's development instance, driven by the schema fixtures, with the four cases of §5.4 (allowlisted field
   present, missing, retyped, new field).
Source shapes, behaviours to simulate and the fixture rules are in `source-shapes.md` (this folder).
- Helm charts, Harness pipelines and OpenTofu modules (a later intent, once Crossroads publishes the ABS template or
  the Astra Harness adapter is ready).
- Any business feature, any ingestion logic beyond what the simulators need, any production or bank connectivity.
- **The developer harness is for developers (DEC-031).** The harness (its test lanes, its stand-ins, the development
  sign-in and its seeded data) exists so that developers can verify their own deliveries before a merge request
  merges; its tests are part of each development story. QA does not test on the harness and does not rely on its
  data. QA verifies the merged, deployed product in a real environment, against the requirements and the acceptance
  criteria.
- **Synthetic data only.** No production, bank or personal data in fixtures, seeds, scenarios, logs or screenshots.
  Client and institution names are invented.
- **No secrets in the repository.** Credentials are generated per run or supplied from the developer's environment.
- **No mode switches in code.** Each outside system sits behind an interface with a real adapter and a local one,
  chosen by configuration (§14.3).
- **Crossroads test doubles first.** Where Crossroads ships a test double (Foundations SDK, Config Client, token
  issuer), use it instead of building one (§16 Q49).
- **Third-party images and packages** come from the sources the team approves; pin exact versions.
- Given a clean machine with the prerequisites, when a developer runs the *app* profile, then the services and the
  frontend start, Flyway reports every changeset applied, the seed loads, and the dashboard skeleton shows seeded
  data for a signed-in admin of tenant 1.
- Given the *db* profile, when the database tests run (`dev/ci.sh test-db`), then every database test passes, none is
  skipped, and the reconciliation oracle finds no mismatch.
- Given a merge request, when the pipeline runs, then it executes the steps of H1.9 and fails the merge request on any
  failing step.
- Given a token for tenant 1, when it is presented to tenant 2's data, then access is refused; given each bad token,
  then the request is rejected.
- Given the environment is reset, when the seed is loaded twice, then the second load leaves the data unchanged.
- (H2) Given each simulator, when its contract tests run with the four fixture cases, then the expected outcome of each
  case is produced (read, feed stopped for that source instance, feed stopped, logged and not read).
- §16 Q50: who runs the tenant changesets when several units share one database; `V1_00` (definer and roles) is
  server-wide and may move to a cluster bootstrap step.
- §16 Q49: which Crossroads test doubles exist and when.
- §16 Q51–Q53: notice and contract-test agreements with the iQ, Link/S4 and Cash Optimizer teams (H2 contract tests
  against real development instances depend on them).
The Tech Lead approves this intent and reviews the harness merge requests, unless the Lead Product Owner decides
otherwise (`05-delivery/delivery-model-and-gates.md` §6).
````

## 19. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-usage-health.md #0

Score: 1.000

````text
---
id: REQ-CI-TUH
title: Requirements — TCR Usage Health
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §TCR Usage Health"
last_updated: 2026-10-28
review_due: TBC
---
**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *TCR Usage Health*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.
> Note: the source uses both *TCR Device Health* / *TCR Usage Health* (section headings) and *TCR/TCD Maintenance Status* / *TCR/TCD Usage and Health* (page titles and role-access wording) for the same pages. Both forms are retained as written. See `assumptions-dependencies-open-questions.md` OQ-003.
**User story:** As an analyst, I can scope by region and branch and choose a period so that I can focus the usage analysis.
**Acceptance criteria:**
1. The page includes TCR devices only.
2. Breadcrumb navigation drills region to branch.
3. A Period pill offers 7/30/60/90/180 days plus Custom, with Start and End date pickers.
4. The gauge, table, and exports respect the current scope and period.
5. Service Providers see only the device models they service; all other roles see every device.
**User story:** As an analyst, I can see the distribution of TCRs across health and utilization quadrants so that I can identify problem groups.
**Acceptance criteria:**
1. A four-quadrant chart categorizes TCRs by health (uptime at or above 97%) and utilization (transactions at or above the median vs below).
2. Each quadrant spans a fixed 90 degrees; its size scales with device count.
3. Slices and legend chips are clickable and show counts.
4. Selecting a quadrant reveals the detail table for that group.
**User story:** As an analyst, I can list the TCRs in a selected quadrant so that I can inspect per-device metrics.
**Acceptance criteria:**
1. The table is shown after selecting a quadrant slice or legend chip.
2. Columns are: Device (with an 'Imbalanced' warning chip when left/right usage differ by more than 30), Branch, Transactions, Errors (clickable when greater than 0), Uptime %, Downtime (Min), Left Side Usage, Right Side Usage, and Access Usage.
3. All columns are sortable, defaulting to Transactions descending; imbalanced rows are highlighted.
4. An empty-state message is shown when no TCRs are in the group for the current scope and period.
**User story:** As an analyst, I can open a device's errors grouped by message so that I can investigate recurring faults.
**Acceptance criteria:**
1. Clicking an error badge opens a dialog grouping errors by message with Occurrences, Total Downtime (Min), and Error Descriptions.
2. A 'View Details' control expands to individual occurrences with an index, formatted date & time, and per-occurrence downtime.
3. An empty-state message is shown when no errors are recorded for the device.
**User story:** As an analyst, I can download deposit and dispense data by denomination so that I can reconcile offline.
**Acceptance criteria:**
1. A CSV export includes Date, Device, Branch, Denomination, Deposited, Dispensed, and Net for the scoped TCRs and window.
2. Denominations $100 through $0.01 are included, skipping denominations with no activity.
3. A per-device daily 'Total (all denominations)' row is included, along with scope/period metadata.
4. The filename follows the pattern 'Meridian Bank TCR Deposit-Dispense {date}.csv'.
**User story:** As an analyst, I can download a per-device usage report so that I can review utilization and errors.
**Acceptance criteria:**
1. A CSV export includes Device, Type, Model, Connected to Hub, Communication Mode, Branch, Chart Group (quadrant), Transactions, Notes Moved, Downtime %, Left/Right/Access Usage %, L/R Imbalanced, Severity 3 and Severity 2 error counts, and the most common Severity 3 and Severity 2 error.
2. Scope and period metadata are included.
3. The filename follows the pattern 'Meridian Bank TCR-TCD Usage Report {date}.csv'.
````

## 20. 1492375953:cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml #0

Score: 1.000

````text
openapi: 3.2.0
info:
  title: Cash Intelligence ci-service API
  version: 0.1.0
  summary: Backend-for-frontend API of Cash Intelligence (CI), read by the CI micro-frontend in the KBOP shell.
  description: |
    Conventions, the session and tenant seams, and the endpoint map are in design §2b
    (`products/cash-intelligence/architecture/api-contract.md`). In short:
    - Scope is never a client parameter. ci-service binds the session's user to the scope views (§11); a device or
      location outside the caller's scope answers 404, exactly like one that does not exist.
    - Money is a decimal string (USD, up to 4 decimals); counts are integers; business dates are `YYYY-MM-DD` in the
      branch's local business day; instants are UTC RFC 3339.
    - Current values carry `asOf` and `basis` (§4); figures computed from settings carry `configVersion` (§10.1).
    - Writes take an `Idempotency-Key` (stored as `request_key`); a retry with the same key returns the first result.
    - Errors are RFC 9457 problem details with a stable `code` and the request's `correlationId`.
    Synthetic data only in examples (GOV-CI-006).
servers:
  - url: '{baseUrl}/api/v1'
    description: The route from the KBOP shell to ci-service is open (§16 Q48); the base URL is a deployment setting.
    variables:
      baseUrl:
        default: https://ci.example.invalid
security:
  - kbopBearer: []
tags:
  - name: Session
  - name: Reference
  - name: Dashboard
  - name: Current Device Inventory
  - name: Historic EOD Inventory
  - name: ATM Cash Replenish History
  - name: ATM Usage
  - name: Cash Order Management
  - name: Overstock Analysis
  - name: Branch Cash Positioning
  - name: TCR Device Health
  - name: TCR Usage Health
  - name: Settings
  - name: User administration
  - name: Profile
  - name: Exports
  - name: Live updates
paths:
/session:
    get:
      tags: [Session]
      operationId: getSession
      summary: The signed-in user's CI session (role, tenant, read-only flag)
      description: |
        Runs §11 token validation steps 1–5 (as on every call), then returns the session. A user with neither a CI
        role (`acc.user_role` row) nor the bootstrap user-administration capability (`acc.user_capability`) gets 403
        `no_ci_role`; a bootstrap user administrator gets a session with `ciRole` null and `canAdministerUsers` true.
        A partner user who has not selected a tenant gets 409
        `tenant_selection_required`.
      x-ci-roles: [admin, user, service_provider]
      x-ci-requirements: [REQ-CI-ROLE-001, REQ-CI-ROLE-002, REQ-CI-ROLE-003]
      x-ci-reads: ['§11 token validation', acc.app_user, acc.user_role, ci_catalog.tenant]
      parameters: [{ $ref: '#/components/parameters/TenantSelect' }]
      responses:
        '200':
          description: Session
          content:
            application/json:
              schema: { $ref: '#/components/schemas/Session' }
        '401': { $ref: '#/components/responses/Unauthenticated' }
        '403': { $ref: '#/components/responses/Forbidden' }
        '409': { $ref: '#/components/responses/Conflict' }
  /session/tenants:
    get:
      tags: [Session]
      operationId: listSelectableTenants
      summary: Tenants a partner user may select (one per session, §16 Q22)
      description: |
        Partner users only: the tenants granted to the user's partner in `ci_catalog.service_provider_tenant`. The
        chosen tenant is sent as `CI-Tenant` on every later request; it selects among these and never widens them.
        FI users get their own tenant only; an FI user who sends `CI-Tenant` is refused (403 `tenant_not_granted`),
        as on every other call. A granted tenant whose database cannot be reached is left out of the list.
      x-ci-roles: [admin, user, service_provider]
      x-ci-requirements: [REQ-CI-ROLE-003]
      x-ci-reads: ['§11 step 3', ci_catalog.service_provider_tenant]
      responses:
        '200':
          description: Selectable tenants
          content:
            application/json:
              schema:
                type: object
                required: [tenants]
                properties:
                  tenants:
                    type: array
                    items: { $ref: '#/components/schemas/TenantRef' }
        '401': { $ref: '#/components/responses/Unauthenticated' }
        '403': { $ref: '#/components/responses/Forbidden' }
  /locations:
    get:
      tags: [Reference]
      operationId: listLocations
      summary: Locations in the caller's scope, for breadcrumb pickers and labels
      description: Regions, branches and sites with their ancestors and device counts by type (count chips).
      x-ci-roles: [admin, user, service_provider]
      x-ci-requirements: [REQ-CI-CDI-002, REQ-CI-COM-002, REQ-CI-TDH-002, REQ-CI-TUH-001]
      x-ci-reads: [acc.v_user_location_scope, ref.location]
      parameters: [{ $ref: '#/components/parameters/TenantSelect' }]
      responses:
        '200':
          description: Location tree
          content:
            application/json:
              schema:
                type: object
                required: [locations]
                properties:
                  locations:
                    type: array
                    items: { $ref: '#/components/schemas/Location' }
        '401': { $ref: '#/components/responses/Unauthenticated' }
  /catalog/{catalog}:
    get:
      tags: [Reference]
      operationId: getCatalog
      summary: Global catalogues (device models, device types, denominations, error codes, forecast models)
      description: Readable by every role, Service Providers included; they hold no tenant data (§11).
      x-ci-roles: [admin, user, service_provider]
      x-ci-reads: [ref.device_model, ref.device_type, ref.denomination, ref.error_code, fcst.model]
      parameters:
        - name: catalog
          in: path
          required: true
          schema: { type: string, enum: [device-models, device-types, denominations, error-codes, forecast-models], x-pii: false }
      responses:
        '200':
          description: Catalogue rows
          content:
            application/json:
              schema:
                type: object
                required: [items]
                properties:
                  items:
                    type: array
                    items: { type: object, additionalProperties: true }
        '401': { $ref: '#/components/responses/Unauthenticated' }
/dashboard/widgets/{widget}:
    get:
      tags: [Dashboard]
      operationId: getDashboardWidget
      summary: One dashboard widget (the page calls the seven in parallel, §15 rule 3)
      description: |
        Widget totals and top-3 lists, computed at request time from the same sources as the detail page (§3.2).
        Thresholds come from the active configuration version (§10.1).
      x-ci-roles: [admin, user]
      x-ci-requirements: [REQ-CI-DASH-001, REQ-CI-DASH-002, REQ-CI-DASH-003, REQ-CI-DASH-004, REQ-CI-DASH-005,
                          REQ-CI-DASH-006, REQ-CI-DASH-007, REQ-CI-DASH-008, REQ-CI-DASH-009]
      x-ci-reads: ['§3.2 How the pages are served', cash.location_daily_activity]
      parameters:
        - { $ref: '#/components/parameters/TenantSelect' }
        - name: widget
          in: path
          required: true
          schema:
            type: string
            x-pii: false
            enum: [current-inventory, historical-eod, replenish-history, cash-orders, overstock, tcr-health, device-usage]
      responses:
        '200':
          description: Widget content
          content:
            application/json:
              schema: { $ref: '#/components/schemas/DashboardWidget' }
        '401': { $ref: '#/components/responses/Unauthenticated' }
        '403': { $ref: '#/components/responses/Forbidden' }
/inventory/summary:
    get:
      tags: [Current Device Inventory]
      operationId: getInventorySummary
      summary: Summary cards (total devices, total cash in fleet)
      description: |
        Whether the cards follow the Device Type filter is open (OQ-016); the response echoes the filters it applied
        (`appliedFilters`) so the page can label the cards.
      x-ci-roles: [admin, user]
      x-ci-requirements: [REQ-CI-CDI-001, REQ-CI-CDI-005]
      x-ci-reads: ['§7.1', cash.device_inventory_current, cash.v_device_rollup]
      parameters:
        - { $ref: '#/components/parameters/TenantSelect' }
        - { $ref: '#/components/parameters/LocationId' }
        - { $ref: '#/components/parameters/DeviceType' }
      responses:
        '200':
          description: Cards
          content:
            application/json:
              schema:
                type: object
                required: [totalDevices, totalCash, asOf, appliedFilters]
                properties:
                  totalDevices: { type: integer }
                  totalCash: { $ref: '#/components/schemas/Money' }
                  asOf: { $ref: '#/components/schemas/AsOf' }
                  appliedFilters: { $ref: '#/components/schemas/AppliedFilters' }
        '400': { $ref: '#/components/responses/BadRequest' }
        '401': { $ref: '#/components/responses/Unauthenticated' }
        '403': { $ref: '#/components/responses/Forbidden' }
        '404': { $ref: '#/components/responses/NotFound' }
  /inventory/items:
    get:
      tags: [Current Device Inventory]
      operationId: listInventoryItems
      summary: Items of the current drill level (regions, branches/sites or devices) with their cash
      description: |
        Coin dispensers are rolled into their linked TCR ("(+ coins)"); an unlinked coin dispenser's cash appears as
        an "Unlinked coin" line of its branch, flagged (§7.3a, REQ-CI-CDI-007). ATM values are the last approved EOD
        (`basis = last_eod`). The device level does not drill further. Sortable fields - name, cash; default `name`
        (the requirements name no sort for this list).
      x-ci-roles: [admin, user]
      x-ci-requirements: [REQ-CI-CDI-002, REQ-CI-CDI-005, REQ-CI-CDI-006, REQ-CI-CDI-007]
      x-ci-reads: [cash.device_inventory_current, cash.v_device_rollup, ref.device_link]
      parameters:
        - { $ref: '#/components/parameters/TenantSelect' }
        - { $ref: '#/components/parameters/Level' }
        - { $ref: '#/components/parameters/LocationId' }
        - { $ref: '#/components/parameters/DeviceType' }
        - { $ref: '#/components/parameters/Search' }
        - { $ref: '#/components/parameters/Sort' }
        - { $ref: '#/components/parameters/Cursor' }
        - { $ref: '#/components/parameters/Limit' }
      responses:
        '200':
          description: Items
          content:
            application/json:
              schema:
                allOf:
                  - { $ref: '#/components/schemas/PageInfo' }
                  - type: object
                    required: [items]
                    properties:
                      items:
                        type: array
                        items: { $ref: '#/components/schemas/InventoryItem' }
        '401': { $ref: '#/components/responses/Unauthenticated' }
        '403': { $ref: '#/components/responses/Forbidden' }
        '404': { $ref: '#/components/responses/NotFound' }
  /inventory/denominations:
    get:
      tags: [Current Device Inventory]
      operationId: getInventoryDenominations
      summary: Denomination breakdown of the current level (chart and tooltip)
      x-ci-roles: [admin, user]
      x-ci-requirements: [REQ-CI-CDI-003, REQ-CI-CDI-004]
      x-ci-reads: [cash.device_inventory_current_line]
      parameters:
        - { $ref: '#/components/parameters/TenantSelect' }
        - { $ref: '#/components/parameters/LocationId' }
        - { $ref: '#/components/parameters/DeviceType' }
      responses:
        '200':
          description: Breakdown
          content:
            application/json:
              schema: { $ref: '#/components/schemas/DenominationBreakdown' }
        '401': { $ref: '#/components/responses/Unauthenticated' }
        '403': { $ref: '#/components/responses/Forbidden' }
        '404': { $ref: '#/components/responses/NotFound' }
/eod/trend:
    get:
      tags: [Historic EOD Inventory]
      operationId: getEodTrend
      summary: EOD trend per day for the current level and period
      description: |
        Region and branch levels read the location rollups; the device level reads snapshots through
        `v_device_rollup` (coin merged into its TCR). Days on which not every device reported are marked
        (`reportingDevices < devices`).
      x-ci-roles: [admin, user]
      x-ci-requirements: [REQ-CI-HEOD-001, REQ-CI-HEOD-002, REQ-CI-HEOD-003, REQ-CI-HEOD-004, REQ-CI-HEOD-008]
      x-ci-reads: ['§7.2', '§7.3a', cash.location_daily_activity, cash.location_daily_denom, cash.inventory_snapshot]
      parameters:
        - { $ref: '#/components/parameters/TenantSelect' }
        - { $ref: '#/components/parameters/Level' }
        - { $ref: '#/components/parameters/LocationId' }
        - { $ref: '#/components/parameters/DeviceType' }
        - { $ref: '#/components/parameters/From' }
        - { $ref: '#/components/parameters/To' }
      responses:
        '200':
          description: Trend
          content:
            application/json:
              schema:
                type: object
                required: [series]
                properties:
                  series:
                    description: One line per region, branch or device of the current drill level (REQ-CI-HEOD-001 criterion 2).
                    type: array
                    items:
                      type: object
                      required: [points]
anyOf:
                        - required: [location]
                        - required: [device]
                      properties:
                        location: { $ref: '#/components/schemas/LocationRef' }
                        device: { $ref: '#/components/schemas/DeviceRef' }
                        points:
                          type: array
                          items:
                            type: object
                            required: [date, total, devices, reportingDevices]
                            properties:
                              date: { type: string, format: date, x-pii: false }
                              total: { $ref: '#/components/schemas/Money' }
                              devices: { type: integer }
                              reportingDevices: { type: integer }
        '400': { $ref: '#/components/responses/BadRequest' }
        '401': { $ref: '#/components/responses/Unauthenticated' }
        '403': { $ref: '#/components/responses/Forbidden' }
        '404': { $ref: '#/components/responses/NotFound' }
  /eod/denominations:
    get:
      tags: [Historic EOD Inventory]
      operationId: getEodDenominations
      summary: Denomination breakdown table for the current level and period
      x-ci-roles: [admin, user]
      x-ci-requirements: [REQ-CI-HEOD-005]
      x-ci-reads: [cash.inventory_snapshot_line, cash.location_daily_denom]
      parameters:
        - { $ref: '#/components/parameters/TenantSelect' }
        - { $ref: '#/components/parameters/Level' }
        - { $ref: '#/components/parameters/LocationId' }
        - { $ref: '#/components/parameters/DeviceType' }
        - { $ref: '#/components/parameters/From' }
        - { $ref: '#/components/parameters/To' }
      responses:
        '200':
          description: Breakdown by date
          content:
            application/json:
              schema:
                type: object
                required: [rows]
                properties:
                  rows:
                    type: array
                    items:
                      type: object
                      required: [date, breakdown]
                      properties:
                        date: { type: string, format: date, x-pii: false }
                        breakdown: { $ref: '#/components/schemas/DenominationBreakdown' }
        '400': { $ref: '#/components/responses/BadRequest' }
        '401': { $ref: '#/components/responses/Unauthenticated' }
        '403': { $ref: '#/components/responses/Forbidden' }
  /eod/export:
    get:
      tags: [Historic EOD Inventory, Exports]
      operationId: exportEodCsv
      summary: End of Day totals CSV (or the printable audit report data)
      description: |
        `format=csv`: one row per date and device (coin merged into its linked TCR), denomination columns
        $100…$0.01 (REQ-CI-HEOD-006). `format=audit-report`: the rows of the printable, branded report without
        denomination columns (REQ-CI-HEOD-007); the micro-frontend renders and prints it. Both stream and are logged by
        an export audit row (`audit.audit_log`, action `export`) with scope and period. File naming is open (OQ-001); the server sets Content-Disposition.
      x-ci-roles: [admin, user]
      x-ci-requirements: [REQ-CI-HEOD-006, REQ-CI-HEOD-007, REQ-CI-HEOD-008]
      x-ci-reads: ['§15 rule 4', cash.inventory_snapshot, cash.v_device_rollup, audit.audit_log]
      parameters:
        - { $ref: '#/components/parameters/TenantSelect' }
        - { $ref: '#/components/parameters/LocationId' }
        - { $ref: '#/components/parameters/DeviceType' }
        - { $ref: '#/components/parameters/From' }
        - { $ref: '#/components/parameters/To' }
        - name: format
          in: query
          required: true
          schema: { type: string, enum: [csv, audit-report], x-pii: false }
      responses:
        '200': { $ref: '#/components/responses/Export' }
        '202': { $ref: '#/components/responses/ExportQueued' }
        '400': { $ref: '#/components/responses/BadRequest' }
        '401': { $ref: '#/components/responses/Unauthenticated' }
        '403': { $ref: '#/components/responses/Forbidden' }
/replenish-history/summary: get: tags: [ATM Cash Replenish History] operationId: getReplenishSummary summary: Summary cards (orders, scheduled, unscheduled, unscheduled cost) description: Orders are classified against the device's replenish schedule (§7.4); rejected and superseded orders are excluded. x-ci-roles: [admin, user] x-ci-requirements: [REQ-CI-ARH-001, REQ-CI-ARH-002, REQ-CI-ARH-003, REQ-CI-ARH-008] x-ci-reads: ['§7.4', cash.v_cash_order_classified, cfg.schedule_calendar] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/LocationId' } - { $ref: '#/components/parameters/From' } - { $ref: '#/components/parameters/To' } responses: '200': description: Cards content: application/json: schema: type: object required: [flaggedAtms, atms, totalOrders, scheduled, unscheduled, unscheduledCost, configVersion] properties: flaggedAtms: { type: integer, description: ATMs over the unscheduled order threshold (REQ-CI-ARH-003 card 1). } atms: { type: integer, description: 'ATMs in scope: the "across X ATMs" figure of card 2.' } totalOrders: { type: integer } scheduled: { type: integer } unscheduled: { type: integer } unscheduledCost: { $ref: '#/components/schemas/Money' } configVersion: { type: integer } '400': { $ref: '#/components/responses/BadRequest' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } '404': { $ref: '#/components/responses/NotFound' } /replenish-history/chart: get: tags: [ATM Cash Replenish History] operationId: getReplenishChart summary: Replenishments vs cash orders per day, with the planned series from schedule lines x-ci-roles: [admin, user] x-ci-requirements: [REQ-CI-ARH-004] x-ci-reads: [cash.replenishment, cash.v_cash_order_classified, cfg.schedule_calendar] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/LocationId' } - { $ref: '#/components/parameters/From' } - { $ref: '#/components/parameters/To' } responses: '200': description: Series content: application/json: schema: { $ref: '#/components/schemas/DailySeries' } '400': { $ref: '#/components/responses/BadRequest' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } /replenish-history/flagged: get: tags: [ATM Cash Replenish History] operationId: listFlaggedAtms summary: ATMs whose unscheduled orders exceed the threshold description: Default sort `-unscheduled` (REQ-CI-ARH-006). Sortable fields - atm, branch, region, totalOrders, scheduled, unscheduled. x-ci-roles: [admin, user] x-ci-requirements: [REQ-CI-ARH-005, REQ-CI-ARH-006, REQ-CI-ARH-007] x-ci-reads: [cash.v_cash_order_classified] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/LocationId' } - { $ref: '#/components/parameters/From' } - { $ref: '#/components/parameters/To' } - { $ref: '#/components/parameters/Sort' } - { $ref: '#/components/parameters/Cursor' } - { $ref: '#/components/parameters/Limit' } responses: '200': description: Flagged ATMs content: application/json: schema: allOf: - { $ref: '#/components/schemas/PageInfo' } - type: object required: [items, configVersion] properties: configVersion: { type: integer } items: type: array items: type: object required: [device, region, scheduleName, scheduledDay, totalOrders, scheduled, unscheduled] properties: device: { $ref: '#/components/schemas/DeviceRef' } region: { $ref: '#/components/schemas/LocationRef' } scheduleName: { type: [string, 'null'], description: The replenish schedule the ATM is assigned to (REQ-CI-ARH-005 Scheduled Day column); null when none., x-pii: false } scheduledDay: { type: [string, 'null'], description: The schedule's day or cadence as shown in the column; null when none., x-pii: false } totalOrders: { type: integer } scheduled: { type: integer } unscheduled: { type: integer } '400': { $ref: '#/components/responses/BadRequest' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' }
/atm-usage/heatmap: get: tags: [ATM Usage] operationId: getAtmUsageHeatmap summary: Geographic heat map of ATM activity for the current level and period x-ci-roles: [admin, user] x-ci-requirements: [REQ-CI-AUSE-001, REQ-CI-AUSE-002, REQ-CI-AUSE-003] x-ci-reads: [cash.location_daily_activity, ref.location] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/Level' } - { $ref: '#/components/parameters/LocationId' } - { $ref: '#/components/parameters/From' } - { $ref: '#/components/parameters/To' } responses: '200': description: Buckets per location content: application/json: schema: type: object required: [items] properties: items: type: array items: type: object required: [location, deposits, dispenses] properties: location: { $ref: '#/components/schemas/LocationRef' } latitude: { type: [number, 'null'] } longitude: { type: [number, 'null'] } deposits: { $ref: '#/components/schemas/Money' } dispenses: { $ref: '#/components/schemas/Money' } '400': { $ref: '#/components/responses/BadRequest' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } /atm-usage/trend: get: tags: [ATM Usage] operationId: getAtmUsageTrend summary: Daily deposits and dispenses (line chart); with `date`, the per-item breakdown for that day x-ci-roles: [admin, user] x-ci-requirements: [REQ-CI-AUSE-004, REQ-CI-AUSE-005] x-ci-reads: [cash.location_daily_activity, cash.device_daily_activity] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/Level' } - { $ref: '#/components/parameters/LocationId' } - { $ref: '#/components/parameters/From' } - { $ref: '#/components/parameters/To' } - name: date in: query description: One day of the period; returns the breakdown per region, branch or device at the current level. schema: { type: string, format: date, x-pii: false } responses: '200': description: Series, or breakdown for one date content: application/json: schema: { $ref: '#/components/schemas/DailySeries' } '400': { $ref: '#/components/responses/BadRequest' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } /atm-usage/rankings: get: tags: [ATM Usage] operationId: getAtmUsageRankings summary: Bottom 5% and top 5% ATMs in scope for the period description: | Ranked by transaction count where the tenant's EJ transaction counts are available, otherwise by amount (§7.3 `txn_count_source`, §16 Q4); `rankedBy` says which, and the page shows it. x-ci-roles: [admin, user] x-ci-requirements: [REQ-CI-AUSE-006] x-ci-reads: [cash.device_daily_activity] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/LocationId' } - { $ref: '#/components/parameters/From' } - { $ref: '#/components/parameters/To' } responses: '200': description: Rankings content: application/json: schema: type: object required: [rankedBy, bottom, top] properties: rankedBy: { type: string, enum: [transactions, amount], x-pii: false } bottom: { type: array, items: { $ref: '#/components/schemas/UsageRank' } } top: { type: array, items: { $ref: '#/components/schemas/UsageRank' } } '400': { $ref: '#/components/responses/BadRequest' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } /atm-usage/export: get: tags: [ATM Usage, Exports] operationId: exportAtmTransactionsCsv summary: ATM deposit-dispense CSV per day, device and denomination, with daily totals and scope/period metadata x-ci-roles: [admin, user] x-ci-requirements: [REQ-CI-AUSE-007] x-ci-reads: ['§15 rule 4', cash.device_daily_activity_denom, audit.audit_log] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/LocationId' } - { $ref: '#/components/parameters/From' } - { $ref: '#/components/parameters/To' } responses: '200': { $ref: '#/components/responses/Export' } '202': { $ref: '#/components/responses/ExportQueued' } '400': { $ref: '#/components/responses/BadRequest' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' }
/cash-orders/summary: get: tags: [Cash Order Management] operationId: getCashOrderSummary summary: Summary cards (devices emptying soon, branches low, acceptors filling) description: | Days until empty from the materialized projection (§9.4). ATM acceptor fill has no source in CO (§16 Q16); ATM `daysUntilFull` is null until that is answered. x-ci-roles: [admin, user] x-ci-requirements: [REQ-CI-COM-001, REQ-CI-COM-002] x-ci-reads: ['§9.4', cash.device_projection] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/LocationId' } - { $ref: '#/components/parameters/Search' } responses: '200': description: Cards content: application/json: schema: type: object required: [devicesAtRisk, totalDevices, critical, acceptorsFillingSoon, configVersion] properties: devicesAtRisk: { type: integer, description: Unique flagged devices in scope (REQ-CI-COM-001 card 1). } totalDevices: { type: integer, description: 'All ATM and TCR devices in scope: the "out of" figure of card 1.' } critical: { type: integer, description: Devices projected empty within 3 days (card 2). } acceptorsFillingSoon: type: [integer, 'null'] description: ATMs projected to fill within the days-until-full threshold (card 3); null in R1, which has no acceptor fill source (§16 Q16). configVersion: { type: integer } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } /cash-orders/levels/{panel}: get: tags: [Cash Order Management] operationId: listCashLevels summary: Cash level status panels (ATM cash, branch cash, ATM bill acceptor) description: | Sortable fields per panel - `atm-cash`: device, branch, cash, daysUntilEmpty, nextScheduledOrder; `branch-cash`: device, type, branch, cash, daysUntilEmpty; `atm-acceptor`: device, region, branch, notes, daysUntilFull. Default: the most urgent first (`daysUntilEmpty`, or `daysUntilFull` for the acceptor panel); the requirements name no default, so this one is proposed. x-ci-roles: [admin, user] x-ci-requirements: [REQ-CI-COM-003, REQ-CI-COM-004, REQ-CI-COM-005] x-ci-reads: [cash.device_projection, cash.device_inventory_current] parameters: - { $ref: '#/components/parameters/TenantSelect' } - name: panel in: path required: true schema: { type: string, enum: [atm-cash, branch-cash, atm-acceptor], x-pii: false } - { $ref: '#/components/parameters/LocationId' } - { $ref: '#/components/parameters/Search' } - { $ref: '#/components/parameters/Sort' } - { $ref: '#/components/parameters/Cursor' } - { $ref: '#/components/parameters/Limit' } responses: '200': description: Rows content: application/json: schema: allOf: - { $ref: '#/components/schemas/PageInfo' } - type: object required: [items, configVersion] properties: configVersion: { type: integer } items: type: array items: { $ref: '#/components/schemas/CashLevelRow' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } /cash-orders/recommendations: post: tags: [Cash Order Management] operationId: createOrderRecommendation summary: Compute an order recommendation for selected branches and period (not stored, §16 Q12) description: | Per device max(0, predicted usage over the period − current dispensable inventory); branch vault funds available = max(0, entered vault total − effective vault-minimum rule), deducted with device orders scaled down proportionally; the denomination split follows `split_basis` (§9.3). The entered vault totals are stored by ci-service's scoped write (§10.4, §11), so the request needs an `Idempotency-Key`. Only branches with forecasts can be selected (REQ-CI-COM-006). Days beyond the forecast horizon (ATM 40, TCR 60) are refused with the reason. x-ci-roles: [admin, user] x-ci-requirements: [REQ-CI-COM-006, REQ-CI-COM-007] x-ci-reads: ['§9.3', '§10.4', '§9.1 current forecast', fcst.device_forecast_denom_current, ops.vault_balance_entry] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/IdempotencyKey' } requestBody: required: true content: application/json: schema: { $ref: '#/components/schemas/OrderRecommendationRequest' } responses: '200': description: Recommendation content: application/json: schema: { $ref: '#/components/schemas/OrderRecommendation' } '400': { $ref: '#/components/responses/BadRequest' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } '404': { $ref: '#/components/responses/NotFound' } '422': { $ref: '#/components/responses/Unprocessable' } /cash-orders/recommendations/export: post: tags: [Cash Order Management, Exports] operationId: exportOrderRecommendationCsv summary: Order estimate CSV for the same request (recomputed, not stored) description: Per-device rows, a TOTAL row, and scope/period metadata (REQ-CI-COM-008). Logged as an export audit row (`audit.audit_log`). x-ci-roles: [admin, user] x-ci-requirements: [REQ-CI-COM-008] x-ci-reads: ['§9.3', audit.audit_log] parameters: [{ $ref: '#/components/parameters/TenantSelect' }] requestBody: required: true content: application/json: schema: { $ref: '#/components/schemas/OrderRecommendationRequest' } responses: '200': { $ref: '#/components/responses/Export' } '202': { $ref: '#/components/responses/ExportQueued' } '400': { $ref: '#/components/responses/BadRequest' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } '422': { $ref: '#/components/responses/Unprocessable' }
/overstock/summary: get: tags: [Overstock Analysis] operationId: getOverstockSummary summary: Summary metrics, including the annual cost of excess cash for the given rates description: | Device-level daily SOD and dispensed facts only, never rollups; coin dispensers excluded; incomplete device-days excluded and counted (`incompleteDays`). The rates default to the settings `cost_of_funds_pct` and `insurance_pct`. Whether `overstock_lookback_days` or the page period drives the flag is open (§16 Q40). x-ci-roles: [admin, user] x-ci-requirements: [REQ-CI-OSA-001, REQ-CI-OSA-002, REQ-CI-OSA-003] x-ci-reads: ['§7.3', cash.device_daily_activity, cash.inventory_snapshot] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/LocationId' } - { $ref: '#/components/parameters/DeviceType' } - { $ref: '#/components/parameters/From' } - { $ref: '#/components/parameters/To' } - name: costOfFundsPct in: query schema: { type: number, minimum: 0, multipleOf: 0.25 } - name: insurancePct in: query schema: { type: number, minimum: 0, multipleOf: 0.25 } responses: '200': description: Metrics content: application/json: schema: type: object required: [overstockedDevices, excessCash, annualCostOfExcessCash, incompleteDays, configVersion] properties: overstockedDevices: { type: integer } excessCash: { $ref: '#/components/schemas/Money' } annualCostOfExcessCash: { $ref: '#/components/schemas/Money' } incompleteDays: { type: integer } configVersion: { type: integer } '400': { $ref: '#/components/responses/BadRequest' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } /overstock/chart: get: tags: [Overstock Analysis] operationId: getOverstockChart summary: SOD vs dispensed per day for the current scope x-ci-roles: [admin, user] x-ci-requirements: [REQ-CI-OSA-004] x-ci-reads: [cash.device_daily_activity, cash.inventory_snapshot] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/LocationId' } - { $ref: '#/components/parameters/DeviceType' } - { $ref: '#/components/parameters/From' } - { $ref: '#/components/parameters/To' } responses: '200': description: Series content: application/json: schema: { $ref: '#/components/schemas/DailySeries' } '400': { $ref: '#/components/responses/BadRequest' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } /overstock/flagged: get: tags: [Overstock Analysis] operationId: listOverstockedDevices summary: Flagged devices table description: | All columns sortable (REQ-CI-OSA-005) - device, type, region, branch, daysDispenseExceeded, daysAnalyzed, avgDiscrepancy, lowestDiscrepancy, highestDiscrepancy; default `-avgDiscrepancy`. x-ci-roles: [admin, user] x-ci-requirements: [REQ-CI-OSA-005] x-ci-reads: [cash.device_daily_activity, cfg.rule_assignment] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/LocationId' } - { $ref: '#/components/parameters/DeviceType' } - { $ref: '#/components/parameters/From' } - { $ref: '#/components/parameters/To' } - { $ref: '#/components/parameters/Sort' } - { $ref: '#/components/parameters/Cursor' } - { $ref: '#/components/parameters/Limit' } responses: '200': description: Flagged devices content: application/json: schema: allOf: - { $ref: '#/components/schemas/PageInfo' } - type: object required: [items, configVersion] properties: configVersion: { type: integer } items: type: array items: type: object required: [device, daysDispenseExceeded, daysAnalyzed, avgDiscrepancy, lowestDiscrepancy, highestDiscrepancy] properties: device: { $ref: '#/components/schemas/DeviceRef' } daysDispenseExceeded: { type: integer } daysAnalyzed: { type: integer } avgDiscrepancy: { $ref: '#/components/schemas/Money' } lowestDiscrepancy: { $ref: '#/components/schemas/Money' } highestDiscrepancy: { $ref: '#/components/schemas/Money' } '400': { $ref: '#/components/responses/BadRequest' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' }
/branch-positioning/summary: get: tags: [Branch Cash Positioning] operationId: getBranchPositioningSummary summary: Summary metrics for branches in scope (device-level facts, never rollups) x-ci-roles: [admin, user] x-ci-requirements: [REQ-CI-BCP-001, REQ-CI-BCP-002] x-ci-reads: ['§7.1', cash.device_daily_activity, cash.device_projection] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/LocationId' } - { $ref: '#/components/parameters/From' } - { $ref: '#/components/parameters/To' } responses: '200': description: Metrics content: application/json: schema: type: object required: [branches, flaggedBranches, overstockedTcrs, lowShareAtRisk, configVersion] properties: branches: { type: integer } flaggedBranches: { type: integer } overstockedTcrs: { type: integer, description: Overstocked TCRs within flagged branches (REQ-CI-BCP-002 card 2). } lowShareAtRisk: { type: integer, description: Low-share devices projected to run empty within a week (card 3). } configVersion: { type: integer } '400': { $ref: '#/components/responses/BadRequest' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } /branch-positioning/branches: get: tags: [Branch Cash Positioning] operationId: listFlaggedBranches summary: Branches table with the share spread and flag description: | The branch-level flagging rule is partly open (§16 Q40, "branch as a whole not overstocked"). Sortable fields (REQ-CI-BCP-003) - branch, region, shareSpreadPct, flagged; default `-shareSpreadPct`. x-ci-roles: [admin, user] x-ci-requirements: [REQ-CI-BCP-003, REQ-CI-BCP-004] x-ci-reads: [cash.device_daily_activity, cash.device_projection] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/LocationId' } - { $ref: '#/components/parameters/From' } - { $ref: '#/components/parameters/To' } - { $ref: '#/components/parameters/Sort' } - { $ref: '#/components/parameters/Cursor' } - { $ref: '#/components/parameters/Limit' } responses: '200': description: Branches content: application/json: schema: allOf: - { $ref: '#/components/schemas/PageInfo' } - type: object required: [items, configVersion] properties: configVersion: { type: integer } items: type: array items: type: object required: [branch, region, shareSpreadPct, flagged, flags] properties: branch: { $ref: '#/components/schemas/LocationRef' } region: { $ref: '#/components/schemas/LocationRef' } shareSpreadPct: { type: number } flagged: { type: boolean } flags: description: The chips of REQ-CI-BCP-003 criterion 3. type: object required: [unevenDistribution, overstockedTcrs, runningEmpty] properties: unevenDistribution: { type: boolean } overstockedTcrs: { type: integer } runningEmpty: { type: integer } '400': { $ref: '#/components/responses/BadRequest' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } /branch-positioning/branches/{locationId}: get: tags: [Branch Cash Positioning] operationId: getBranchPositioning summary: Per-device positioning in one branch and the rebalancing recommendation description: Rebalance moves keep each device above `rebalance_min_working_balance` toward `branch_rebalance_target_days`. x-ci-roles: [admin, user] x-ci-requirements: [REQ-CI-BCP-005, REQ-CI-BCP-006] x-ci-reads: [cash.device_daily_activity, cash.device_projection, cfg.rule_assignment] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/PathLocationId' } - { $ref: '#/components/parameters/From' } - { $ref: '#/components/parameters/To' } responses: '200': description: Devices and moves content: application/json: schema: type: object required: [devices, moves, configVersion] properties: configVersion: { type: integer } devices: type: array items: type: object required: [device, cash, sharePct, lowShare, avgOverstockedBy, avgDailyUsage] properties: device: { $ref: '#/components/schemas/DeviceRef' } cash: { $ref: '#/components/schemas/Money' } sharePct: { type: number } lowShare: { type: boolean, description: Below the branch's average share (REQ-CI-BCP-005 criterion 2). } avgOverstockedBy: { oneOf: [{ $ref: '#/components/schemas/Money' }, { type: 'null' }], description: Average amount over the acceptable level across the interval; null when not overstocked. } avgDailyUsage: { $ref: '#/components/schemas/Money' } moves: type: array items: type: object required: [fromDevice, toDevice, amount] properties: fromDevice: { $ref: '#/components/schemas/DeviceRef' } toDevice: { $ref: '#/components/schemas/DeviceRef' } amount: { $ref: '#/components/schemas/Money' } '400': { $ref: '#/components/responses/BadRequest' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } '404': { $ref: '#/components/responses/NotFound' }
/tcr-health/summary: get: tags: [TCR Device Health] operationId: getTcrHealthSummary summary: Tab counts (device down, preventative maintenance, proactive service), TCRs only x-ci-roles: [admin, user, service_provider] x-ci-requirements: [REQ-CI-TDH-001, REQ-CI-ROLE-003, REQ-CI-ROLE-004] x-ci-reads: ['§8', '§10.3', health.downtime_episode, ops.device_rule_state] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/LocationId' } - { $ref: '#/components/parameters/Search' } responses: '200': description: Counts content: application/json: schema: type: object required: [deviceDown, preventative, proactive, configVersion] properties: deviceDown: { type: integer } preventative: { type: integer } proactive: { type: integer } configVersion: { type: integer } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } /tcr-health/flagged: get: tags: [TCR Device Health] operationId: listTcrHealthFlagged summary: Flagged TCRs for one tab description: | Device down lists open, unacknowledged downtime episodes; the other tabs list open breaches of maintenance rules. Sortable fields (REQ-CI-TDH-004) - device, region, branch, value (the tab's value column: downtime, notes moved, or errors in 7 days); default `-value`. x-ci-roles: [admin, user, service_provider] x-ci-requirements: [REQ-CI-TDH-001, REQ-CI-TDH-002, REQ-CI-TDH-003, REQ-CI-TDH-004] x-ci-reads: [health.downtime_episode, ops.device_rule_state, ops.breach, ops.service_record] parameters: - { $ref: '#/components/parameters/TenantSelect' } - name: tab in: query required: true schema: { $ref: '#/components/schemas/MaintenanceType' } - { $ref: '#/components/parameters/LocationId' } - { $ref: '#/components/parameters/Search' } - { $ref: '#/components/parameters/Sort' } - { $ref: '#/components/parameters/Cursor' } - { $ref: '#/components/parameters/Limit' } responses: '200': description: Flagged TCRs content: application/json: schema: allOf: - { $ref: '#/components/schemas/PageInfo' } - type: object required: [items] properties: items: type: array items: { $ref: '#/components/schemas/TcrHealthRow' } '400': { $ref: '#/components/responses/BadRequest' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } /devices/{deviceId}/service-records: post: tags: [TCR Device Health] operationId: logServiceRecord summary: Log a service record for a device in scope description: | Written by ci-service's scoped write (device ∈ the caller's device scope, §11). A record clears every open flag of its type for the device (§10.3; whether it should clear every type is §16 Q24) and enqueues rule evaluation and projection refresh in the same transaction. A frozen tenant is read-only (403 `tenant_read_only`). x-ci-roles: [admin, user, service_provider] x-ci-requirements: [REQ-CI-TDH-005] x-ci-reads: ['§10.3', ops.service_record] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/PathDeviceId' } - { $ref: '#/components/parameters/IdempotencyKey' } requestBody: required: true content: application/json: schema: { $ref: '#/components/schemas/ServiceRecordCreate' } responses: '201': description: Created (or the original record for a repeated Idempotency-Key) content: application/json: schema: { $ref: '#/components/schemas/ServiceRecord' } '400': { $ref: '#/components/responses/BadRequest' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } '404': { $ref: '#/components/responses/NotFound' } '422': { $ref: '#/components/responses/Unprocessable' } /service-records/{serviceRecordId}/attachments: post: tags: [TCR Device Health] operationId: addServiceRecordAttachment summary: Upload an attachment to a service record description: | A scoped write (the record's device ∈ device scope, §11). Allowed types PDF, DOC, DOCX, JPEG, PNG (§10.3; whether DOC stays accepted and the size limit are §16 Q59). The file goes to the tenant's bucket with malware scanning; `scanStatus` starts `pending`. x-ci-roles: [admin, user, service_provider] x-ci-requirements: [REQ-CI-TDH-005] x-ci-reads: ['§10.3', '§13', ops.service_record_attachment] parameters: - { $ref: '#/components/parameters/TenantSelect' } - name: serviceRecordId in: path required: true schema: { type: integer, format: int64 } - { $ref: '#/components/parameters/IdempotencyKey' } requestBody: required: true content: multipart/form-data: schema: type: object required: [file] properties: file: description: The file's raw bytes (no type, so the part is binary, not text). encoding: file: contentType: application/pdf, application/msword, application/vnd.openxmlformats-officedocument.wordprocessingml.document, image/jpeg, image/png responses: '201': description: Stored content: application/json: schema: { $ref: '#/components/schemas/Attachment' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } '404': { $ref: '#/components/responses/NotFound' } '413': { $ref: '#/components/responses/TooLarge' } '415': { $ref: '#/components/responses/UnsupportedType' }
/tcr-usage/quadrants: get: tags: [TCR Usage Health] operationId: getTcrUsageQuadrants summary: Uptime vs utilization gauge (counts per quadrant), TCRs only description: Uptime is clipped to branch business hours and shown as n/a without hours (§8; business-hours vs wall-clock and the 97% cutoff are §16 Q19). x-ci-roles: [admin, user, service_provider] x-ci-requirements: [REQ-CI-TUH-001, REQ-CI-TUH-002] x-ci-reads: ['§8', cash.device_daily_activity, health.downtime_episode, ref.location_hours] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/LocationId' } - { $ref: '#/components/parameters/From' } - { $ref: '#/components/parameters/To' } responses: '200': description: Quadrant counts content: application/json: schema: type: object required: [quadrants, configVersion] properties: configVersion: { type: integer } quadrants: type: array items: type: object required: [quadrant, devices] properties: quadrant: { $ref: '#/components/schemas/Quadrant' } devices: { type: integer } '400': { $ref: '#/components/responses/BadRequest' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } /tcr-usage/devices: get: tags: [TCR Usage Health] operationId: listTcrUsageDevices summary: Quadrant detail table description: | All columns sortable (REQ-CI-TUH-003) - device, branch, transactions, errors, uptimePct, downtimeMinutes, leftSideUsagePct, rightSideUsagePct, accessUsagePct; default `-transactions`. `imbalanced` when left/right usage differ by more than `side_imbalance_pct`. x-ci-roles: [admin, user, service_provider] x-ci-requirements: [REQ-CI-TUH-003] x-ci-reads: [cash.device_daily_activity, health.device_error_event] parameters: - { $ref: '#/components/parameters/TenantSelect' } - name: quadrant in: query required: true schema: { $ref: '#/components/schemas/Quadrant' } - { $ref: '#/components/parameters/LocationId' } - { $ref: '#/components/parameters/From' } - { $ref: '#/components/parameters/To' } - { $ref: '#/components/parameters/Sort' } - { $ref: '#/components/parameters/Cursor' } - { $ref: '#/components/parameters/Limit' } responses: '200': description: Devices content: application/json: schema: allOf: - { $ref: '#/components/schemas/PageInfo' } - type: object required: [items] properties: items: type: array items: { $ref: '#/components/schemas/TcrUsageRow' } '400': { $ref: '#/components/responses/BadRequest' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } /devices/{deviceId}/errors: get: tags: [TCR Usage Health] operationId: listDeviceErrors summary: Error details dialog for one device and period x-ci-roles: [admin, user, service_provider] x-ci-requirements: [REQ-CI-TUH-004] x-ci-reads: [health.device_error_event, ref.error_code] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/PathDeviceId' } - { $ref: '#/components/parameters/From' } - { $ref: '#/components/parameters/To' } responses: '200': description: Errors content: application/json: schema: type: object required: [items] properties: items: type: array items: type: object required: [occurredAt, errorCode, severity, downtimeMinutes] properties: occurredAt: { type: string, format: date-time, x-pii: false } errorCode: { type: string, x-pii: false } downtimeMinutes: { type: [integer, 'null'], description: Per-occurrence downtime from the matching episode (REQ-CI-TUH-004); null when there is none. } description: { type: [string, 'null'], x-pii: false } severity: { type: [string, 'null'], x-pii: false } '400': { $ref: '#/components/responses/BadRequest' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } '404': { $ref: '#/components/responses/NotFound' } /tcr-usage/export: get: tags: [TCR Usage Health, Exports] operationId: exportTcrUsage summary: TCR deposit-dispense CSV (`report=transactions`) or the TCR-TCD usage report CSV (`report=usage`) x-ci-roles: [admin, user, service_provider] x-ci-requirements: [REQ-CI-TUH-005, REQ-CI-TUH-006] x-ci-reads: ['§15 rule 4', cash.device_daily_activity_denom, health.device_error_event, audit.audit_log] parameters: - { $ref: '#/components/parameters/TenantSelect' } - name: report in: query required: true schema: { type: string, enum: [transactions, usage], x-pii: false } - { $ref: '#/components/parameters/LocationId' } - { $ref: '#/components/parameters/From' } - { $ref: '#/components/parameters/To' } responses: '200': { $ref: '#/components/responses/Export' } '202': { $ref: '#/components/responses/ExportQueued' } '400': { $ref: '#/components/responses/BadRequest' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' }
/settings: get: tags: [Settings] operationId: getSettings summary: The tenant's active configuration (scalar settings and rule parameters) with ranges and defaults x-ci-roles: [admin] x-ci-requirements: [REQ-CI-SET-001, REQ-CI-SET-004, REQ-CI-SET-006, REQ-CI-SET-009, REQ-CI-ROLE-001, REQ-CI-ROLE-002] x-ci-reads: ['§10.1', 'Platform Config Service (Config Client)'] parameters: [{ $ref: '#/components/parameters/TenantSelect' }] responses: '200': description: Active configuration content: application/json: schema: { $ref: '#/components/schemas/Configuration' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } put: tags: [Settings] operationId: activateSettings summary: Activate a new configuration version (no approval step in R1, §16 Q35) description: | ci-service checks `ci_role = admin`, writes the candidate through the Config Client with the acting user as actor, activates it, writes `audit_log` with before/after values, and enqueues projection refresh and rule evaluation. `baseVersion` must equal the active version (409 `config_version_conflict` otherwise). Values outside a published range are refused (422); most ranges are open (§16 Q47). x-ci-roles: [admin] x-ci-requirements: [REQ-CI-SET-001, REQ-CI-SET-004, REQ-CI-SET-006, REQ-CI-SET-009] x-ci-reads: ['§10.1', '§11 Settings writes', audit.audit_log] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/IdempotencyKey' } requestBody: required: true content: application/json: schema: { $ref: '#/components/schemas/ConfigurationCandidate' } responses: '200': description: Activated content: application/json: schema: { $ref: '#/components/schemas/Configuration' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } '409': { $ref: '#/components/responses/Conflict' } '422': { $ref: '#/components/responses/Unprocessable' } /settings/preview: post: tags: [Settings] operationId: previewSettings summary: Preview a candidate configuration against current data without activating it (Contract 9) description: | Reports what would change, for example how many devices a new threshold would flag. Where the preview evaluator runs (in ci-service, or called by the Platform Config Service) is open (§16 Q35). x-ci-roles: [admin] x-ci-requirements: [REQ-CI-SET-001, REQ-CI-SET-004, REQ-CI-SET-006, REQ-CI-SET-009] x-ci-reads: ['§10.1 preview evaluator'] parameters: [{ $ref: '#/components/parameters/TenantSelect' }] requestBody: required: true content: application/json: schema: { $ref: '#/components/schemas/ConfigurationCandidate' } responses: '200': description: Effects of the candidate content: application/json: schema: type: object required: [effects] properties: effects: type: array items: type: object required: [key, currentlyFlagged, wouldBeFlagged] properties: key: { type: string, x-pii: false } currentlyFlagged: { type: integer } wouldBeFlagged: { type: integer } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } '422': { $ref: '#/components/responses/Unprocessable' } /rules: get: tags: [Settings] operationId: listRules summary: Rules of one type with parameters, assignment counts and recipients x-ci-roles: [admin] x-ci-requirements: [REQ-CI-SET-002, REQ-CI-SET-003, REQ-CI-SET-005, REQ-CI-SET-007, REQ-CI-SET-008] x-ci-reads: ['§10.2', cfg.rule, cfg.rule_assignment, cfg.rule_alert_recipient] parameters: - { $ref: '#/components/parameters/TenantSelect' } - name: type in: query required: true schema: { $ref: '#/components/schemas/RuleType' } responses: '200': description: Rules content: application/json: schema: type: object required: [items] properties: items: type: array items: { $ref: '#/components/schemas/Rule' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } post: tags: [Settings] operationId: createRule summary: Create a rule (one rule, two stores, one write, §10.2) description: | Allocates `rule_id` in `cfg.rule` (inactive), writes the parameters into a new configuration version, activates it, then sets `is_active`. Audited with before/after JSON. x-ci-roles: [admin] x-ci-requirements: [REQ-CI-SET-002, REQ-CI-SET-003, REQ-CI-SET-005, REQ-CI-SET-007, REQ-CI-SET-008] x-ci-reads: ['§10.2', cfg.rule] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/IdempotencyKey' } requestBody: required: true content: application/json: schema: { $ref: '#/components/schemas/RuleWrite' } responses: '201': description: Created content: application/json: schema: { $ref: '#/components/schemas/Rule' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } '409': { $ref: '#/components/responses/Conflict' } '422': { $ref: '#/components/responses/Unprocessable' } /rules/{ruleId}: parameters: - { $ref: '#/components/parameters/TenantSelect' } - name: ruleId in: path required: true schema: { type: integer } get: tags: [Settings] operationId: getRule summary: One rule with its parameters, assignments, recipients and schedule x-ci-roles: [admin] x-ci-requirements: [REQ-CI-SET-002, REQ-CI-SET-003, REQ-CI-SET-005, REQ-CI-SET-007, REQ-CI-SET-008] x-ci-reads: ['§10.2'] responses: '200': description: Rule content: application/json: schema: { $ref: '#/components/schemas/Rule' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } '404': { $ref: '#/components/responses/NotFound' } put: tags: [Settings] operationId: updateRule summary: Edit a rule's name, parameters, alert settings, recipients or schedule description: Parameter changes go through a new configuration version; `baseVersion` guards against concurrent edits. x-ci-roles: [admin] x-ci-requirements: [REQ-CI-SET-002, REQ-CI-SET-003, REQ-CI-SET-005, REQ-CI-SET-007, REQ-CI-SET-008] x-ci-reads: ['§10.2', cfg.rule, cfg.rule_alert_recipient, cfg.rule_replenish_schedule] parameters: [{ $ref: '#/components/parameters/IdempotencyKey' }] requestBody: required: true content: application/json: schema: { $ref: '#/components/schemas/RuleWrite' } responses: '200': description: Updated content: application/json: schema: { $ref: '#/components/schemas/Rule' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } '404': { $ref: '#/components/responses/NotFound' } '409': { $ref: '#/components/responses/Conflict' } '422': { $ref: '#/components/responses/Unprocessable' } delete: tags: [Settings] operationId: deleteRule summary: Delete a rule description: A rule with breach history is deactivated (logical delete, its breaches keep their rule); one without is removed with its state, assignments, recipients and schedule (§10.3). x-ci-roles: [admin] x-ci-requirements: [REQ-CI-SET-002, REQ-CI-SET-003, REQ-CI-SET-005, REQ-CI-SET-007, REQ-CI-SET-008] x-ci-reads: ['§10.2'] parameters: [{ $ref: '#/components/parameters/IdempotencyKey' }] responses: '204': { description: Deleted or deactivated } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } '404': { $ref: '#/components/responses/NotFound' } /rules/{ruleId}/assignments: put: tags: [Settings] operationId: setRuleAssignments summary: Replace a rule's device or location assignments description: | Exclusive types (acceptable discrepancy, vault minimum, replenish schedule) allow one active rule per target; a target already held by another rule fails with 409 `exclusive_assignment` naming the holder, so the page can explain why (§10.2). Vault-minimum rules target locations; the others target devices. x-ci-roles: [admin] x-ci-requirements: [REQ-CI-SET-002, REQ-CI-SET-003, REQ-CI-SET-005, REQ-CI-SET-007, REQ-CI-SET-008] x-ci-reads: ['§10.2', cfg.rule_assignment] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/IdempotencyKey' } - name: ruleId in: path required: true schema: { type: integer } requestBody: required: true content: application/json: schema: type: object required: [targets] properties: targets: type: array items: { $ref: '#/components/schemas/RuleTarget' } responses: '200': description: Assignments content: application/json: schema: type: object required: [targets] properties: targets: type: array items: { $ref: '#/components/schemas/RuleTarget' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } '404': { $ref: '#/components/responses/NotFound' } '409': { $ref: '#/components/responses/Conflict' } /rules/{ruleId}/default: put: tags: [Settings] operationId: setTenantDefaultRule summary: Make a rule its type's tenant default (exclusive types only; one active default per type) x-ci-roles: [admin] x-ci-requirements: [REQ-CI-SET-005, REQ-CI-SET-007, REQ-CI-SET-008] x-ci-reads: ['§10.2', cfg.rule] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/IdempotencyKey' } - name: ruleId in: path required: true schema: { type: integer } responses: '204': { description: Set } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } '404': { $ref: '#/components/responses/NotFound' } '409': { $ref: '#/components/responses/Conflict' }
/users: get: tags: [User administration] operationId: listUsers summary: CI users of the tenant with role, location access and enterprise access description: | Admins, and KBOP `FIUser_UserAdmin` users of their own FI through the bootstrap rule, which covers roles and location access only (§11). x-ci-roles: [admin, bootstrap_user_admin] x-ci-requirements: [REQ-CI-ROLE-001] x-ci-reads: ['§11', acc.app_user, acc.user_role, acc.user_location_access] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/Search' } - { $ref: '#/components/parameters/Cursor' } - { $ref: '#/components/parameters/Limit' } responses: '200': description: Users content: application/json: schema: allOf: - { $ref: '#/components/schemas/PageInfo' } - type: object required: [items] properties: items: type: array items: { $ref: '#/components/schemas/CiUser' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } /users/{userId}/access: put: tags: [User administration] operationId: setUserAccess summary: Set a user's CI role and branch/site access (versioned and audited) description: | Writes `acc.user_role` and `acc.user_location_access` through ci-service's admin writes; no role row means no access. Enterprise access is Admin-only (OQ-007 asks what it means); the bootstrap user admin may set role and locations only. x-ci-roles: [admin, bootstrap_user_admin] x-ci-requirements: [REQ-CI-ROLE-001, REQ-CI-ROLE-002] x-ci-reads: ['§11', acc.user_role, acc.user_location_access, audit.audit_log] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/IdempotencyKey' } - name: userId in: path required: true schema: { type: integer } requestBody: required: true content: application/json: schema: { $ref: '#/components/schemas/UserAccessWrite' } responses: '200': description: Updated content: application/json: schema: { $ref: '#/components/schemas/CiUser' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } '404': { $ref: '#/components/responses/NotFound' } '409': description: Refused with `last_admin`, removing or demoting the tenant's last administrator (§11). content: { application/problem+json: { schema: { $ref: '#/components/schemas/Problem' } } } '422': { $ref: '#/components/responses/Unprocessable' } /service-providers/{providerId}/models: get: tags: [User administration] operationId: getServicedModels summary: Device models a service provider services in this tenant x-ci-roles: [admin] x-ci-requirements: [REQ-CI-ROLE-004] x-ci-reads: ['§11', acc.service_provider_model] parameters: - { $ref: '#/components/parameters/TenantSelect' } - name: providerId in: path required: true schema: { type: integer } responses: '200': description: Models content: application/json: schema: { $ref: '#/components/schemas/ServicedModels' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } '404': { $ref: '#/components/responses/NotFound' } put: tags: [User administration] operationId: setServicedModels summary: Replace the serviced models (CI is the master in R1; which host system should provide them is OQ-002) x-ci-roles: [admin] x-ci-requirements: [REQ-CI-ROLE-004] x-ci-reads: ['§11 interim ownership', acc.service_provider_model, audit.audit_log] parameters: - { $ref: '#/components/parameters/TenantSelect' } - { $ref: '#/components/parameters/IdempotencyKey' } - name: providerId in: path required: true schema: { type: integer } requestBody: required: true content: application/json: schema: { $ref: '#/components/schemas/ServicedModels' } responses: '200': description: Updated content: application/json: schema: { $ref: '#/components/schemas/ServicedModels' } '401': { $ref: '#/components/responses/Unauthenticated' } '403': { $ref: '#/components/responses/Forbidden' } '404': { $ref: '#/components/responses/NotFound' }
/profile:
    get:
      tags: [Profile]
      operationId: getProfile
      summary: The signed-in user's own account details (read-only)
      description: |
        Looked up by the session's KBOP user id, not by email (email is an attribute, never a key, §11). `phone` is a
        CI-owned optional field (§16 Q25). Service Providers reach only the two TCR/TCD pages (REQ-CI-ROLE-003).
      x-ci-roles: [admin, user]
      x-ci-requirements: [REQ-CI-PROF-001]
      x-ci-reads: [acc.app_user, acc.user_role, acc.user_location_access]
      parameters: [{ $ref: '#/components/parameters/TenantSelect' }]
      responses:
        '200':
          description: Profile
          content:
            application/json:
              schema: { $ref: '#/components/schemas/Profile' }
        '401': { $ref: '#/components/responses/Unauthenticated' }
        '403': { $ref: '#/components/responses/Forbidden' }
/exports/{exportId}:
    get:
      tags: [Exports]
      operationId: getExportJob
      summary: Status of a background export; when done, a short-lived download link
      description: |
        Very large exports run as background jobs under the requesting user's scope and write a file to the tenant's
        bucket (§15 rule 4); only the requesting user can read the job. File retention needs Legal review.
      x-ci-roles: [admin, user, service_provider]
      x-ci-reads: ['§15 rule 4']
      parameters:
        - { $ref: '#/components/parameters/TenantSelect' }
        - name: exportId
          in: path
          required: true
          schema: { type: string, format: uuid, x-pii: false }
      responses:
        '200':
          description: Job
          content:
            application/json:
              schema: { $ref: '#/components/schemas/ExportJob' }
        '401': { $ref: '#/components/responses/Unauthenticated' }
        '404': { $ref: '#/components/responses/NotFound' }
/events:
    get:
      tags: [Live updates]
      operationId: streamEvents
      summary: Server-sent events telling the page that data in its scope changed
      description: |
        After each feed run (and service record, configuration change) ci-service notifies sessions whose scope
        contains a touched device (§4, §14.2 change signal). An event carries no data: the page re-reads through its
        scoped endpoints. A page reconnecting to another replica re-reads. Browsers' EventSource cannot send request
        headers, so the page reads the stream with fetch (the template's `useEventStream`), sending the bearer token
        and, for partner users, `CI-Tenant`.
        Filtering notifications by scope is access control: Legal review with §11.
      x-ci-roles: [admin, user, service_provider]
      x-ci-reads: ['§4 Change notifications', '§14.2 Change signal']
      parameters: [{ $ref: '#/components/parameters/TenantSelect' }]
      responses:
        '200':
          description: Event stream
          content:
            text/event-stream:
              itemSchema:
                type: object
                required: [event, data]
                properties:
                  event: { type: string, enum: [data-changed, config-changed, session-ending], x-pii: false }
                  data:
                    type: string
                    x-pii: false
                    description: JSON with the change kind and the run time only; never device or cash data.
        '401': { $ref: '#/components/responses/Unauthenticated' }
components:
  securitySchemes:
    kbopBearer:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: |
        The shell's Auth0 access token, sent with every call; there is no server-side session (the Crossroads
        micro-frontend template, DEC-021). Validated by §11 steps 1–5: the template's server library checks signature,
        issuers, audience and expiry; CI's layer requires `exp` and runs steps 2–5. The audience is §16 Q48.
parameters:
    TenantSelect:
      name: CI-Tenant
      in: header
      description: |
        Partner users only: the tenant chosen from `GET /session/tenants` (one per session, §16 Q22). It selects among
        the tenants granted to the user's partner and never widens them; FI users omit it (their tenant comes from the
        token; an FI user who sends it gets 403 `tenant_not_granted`).
      schema: { type: string, x-pii: false }
    IdempotencyKey:
      name: Idempotency-Key
      in: header
      required: true
      description: |
        Client-generated UUID, stored as `request_key` (unique per tenant); a retry with the same key writes once and
        returns the first result. The replay lookup runs after the session, role and scope checks (a caller who has
        lost access gets 401, 403 or 404, never a stored result) and before the configuration-version check, so a
        keyed retry of a write that succeeded returns its result, not 409 `config_version_conflict`.
      schema: { type: string, format: uuid, x-pii: false }
    Level:
      name: level
      in: query
      description: Drill level of the returned items. Default `region`; `branch` covers branches and sites; `device` does not drill further.
      schema: { type: string, enum: [region, branch, device], default: region, x-pii: false }
    LocationId:
      name: locationId
      in: query
      description: The parent location of the current drill level (a region or a branch/site); absent means all regions in scope.
      schema: { type: integer }
    PathLocationId:
      name: locationId
      in: path
      required: true
      schema: { type: integer }
    PathDeviceId:
      name: deviceId
      in: path
      required: true
      schema: { type: integer }
    DeviceType:
      name: deviceType
      in: query
      description: Device Type pill. Coin dispensers are never standalone; they roll into their linked TCR.
      schema: { type: string, enum: [both, atm, tcr], default: both, x-pii: false }
    From:
      name: from
      in: query
      required: true
      description: First business day of the period (inclusive). Presets and the default period are the page's (for example 30 or 90 days).
      schema: { type: string, format: date, x-pii: false }
    To:
      name: to
      in: query
      required: true
      description: Last business day of the period (inclusive).
      schema: { type: string, format: date, x-pii: false }
    Search:
      name: q
      in: query
      description: Case-insensitive name filter over devices, branches and regions at the current level.
      schema: { type: string, maxLength: 100, x-pii: false }
    Sort:
      name: sort
      in: query
      description: A sortable field of the table, `-field` for descending. Each operation names its fields and default.
      schema: { type: string, maxLength: 40, x-pii: false }
    Cursor:
      name: cursor
      in: query
      description: Opaque keyset cursor from the previous page's `nextCursor`.
      schema: { type: string, x-pii: false }
    Limit:
      name: limit
      in: query
      schema: { type: integer, minimum: 1, maximum: 500, default: 50 }
responses:
    BadRequest:
      description: Malformed request (bad date range, unknown sort field, …)
      content: { application/problem+json: { schema: { $ref: '#/components/schemas/Problem' } } }
    Unauthenticated:
      description: Missing, expired or invalid session or token (§11 steps 1–2)
      content: { application/problem+json: { schema: { $ref: '#/components/schemas/Problem' } } }
    Forbidden:
      description: |
        The caller's role may not call this operation (`role_not_permitted`), the user has no CI role (`no_ci_role`),
        an FI user sent `CI-Tenant` (`tenant_not_granted`), or the tenant is frozen and the call writes
        (`tenant_read_only`).
      content: { application/problem+json: { schema: { $ref: '#/components/schemas/Problem' } } }
    NotFound:
      description: Not found, or outside the caller's scope (the two are indistinguishable by design).
      content: { application/problem+json: { schema: { $ref: '#/components/schemas/Problem' } } }
    Conflict:
      description: Exclusive assignment held by another rule, stale configuration version, or tenant selection required.
      content: { application/problem+json: { schema: { $ref: '#/components/schemas/Problem' } } }
    Unprocessable:
      description: Valid shape but refused by a rule (a value outside its published range, a period past the forecast horizon, a branch without forecasts).
      content: { application/problem+json: { schema: { $ref: '#/components/schemas/Problem' } } }
    TooLarge:
      description: Attachment larger than the limit (the limit is §16 Q59).
      content: { application/problem+json: { schema: { $ref: '#/components/schemas/Problem' } } }
    UnsupportedType:
      description: Attachment type not allowed.
      content: { application/problem+json: { schema: { $ref: '#/components/schemas/Problem' } } }
    Export:
      description: |
        Streamed export. The server sets Content-Disposition (file naming is OQ-001). Logged as an export audit row (`audit.audit_log`)
        with scope and period. Staff free text (technician names, notes) is never exported (§13.1).
      headers:
        Content-Disposition:
          schema: { type: string, x-pii: false }
      content:
        text/csv:
          schema: { type: string, x-pii: false }
        application/json:
          schema:
            description: Audit report rows (`format=audit-report`), rendered and printed by the micro-frontend.
            type: object
            additionalProperties: true
    ExportQueued:
      description: The export is too large to stream and runs as a background job; poll `GET /exports/{exportId}`.
      headers:
        Location:
          schema: { type: string, x-pii: false }
      content:
        application/json:
          schema: { $ref: '#/components/schemas/ExportJob' }
schemas: Problem: type: object description: RFC 9457 problem details. required: [type, title, status, code, correlationId] properties: type: { type: string, format: uri-reference, x-pii: false } title: { type: string, x-pii: false } status: { type: integer } detail: { type: string, x-pii: false } code: type: string x-pii: false description: Stable machine-readable reason, for example `no_ci_role`, `role_not_permitted`, `tenant_not_granted`, `invalid_device_type`, `tenant_read_only`, `tenant_selection_required`, `exclusive_assignment`, `config_version_conflict`, `forecast_horizon`. correlationId: { type: string, x-pii: false } errors: type: array items: type: object properties: field: { type: string, x-pii: false } message: { type: string, x-pii: false } Money: type: string x-pii: false description: Decimal amount in USD with up to 4 decimals (DECIMAL(19,4)); the page formats it. pattern: '^-?[0-9]{1,15}(\.[0-9]{1,4})?$' examples: ['14880860.9000'] AsOf: type: object description: Freshness of a current value (§4). ATMs show the last approved EOD (`last_eod`) with its time. required: [at, basis] properties: at: { type: string, format: date-time, x-pii: false } basis: { type: string, enum: [live, last_eod], x-pii: false } AppliedFilters: type: object properties: locationId: { type: [integer, 'null'] } deviceType: { type: string, enum: [both, atm, tcr], x-pii: false } PageInfo: type: object required: [nextCursor] properties: nextCursor: { type: [string, 'null'], x-pii: false } total: { type: [integer, 'null'], description: Count of matching items when cheap to compute; else null. } TenantRef: type: object required: [tenantRef, name, status] properties: tenantRef: { type: string, description: Opaque tenant selector for `CI-Tenant`., x-pii: false } name: { type: string, x-pii: false } status: { type: string, enum: [active, frozen], x-pii: false } Session: type: object required: [userId, ciRole, tenant, readOnly] properties: userId: { type: integer } displayName: { type: [string, 'null'], x-pii: true } ciRole: { type: [string, 'null'], enum: [admin, user, service_provider, null], x-pii: false, description: Null for a bootstrap user administrator with no CI role (§11). } canAdministerUsers: { type: boolean, description: Admin, or the bootstrap rule (KBOP FIUser_UserAdmin of this FI). } hasEnterpriseAccess: { type: boolean } tenant: { $ref: '#/components/schemas/TenantRef' } readOnly: { type: boolean, description: True when the tenant is frozen. } configVersion: { type: integer } LocationRef: type: object required: [locationId, name, kind] properties: locationId: { type: integer } name: { type: string, x-pii: false } kind: { type: string, enum: [region, branch, site], x-pii: false } Location: allOf: - { $ref: '#/components/schemas/LocationRef' } - type: object properties: parentId: { type: [integer, 'null'] } deviceCounts: type: object properties: atm: { type: integer } tcr: { type: integer } tcd: { type: integer } DeviceRef: type: object required: [deviceId, name, type, branch] properties: deviceId: { type: integer } name: { type: string, x-pii: false } type: { type: string, enum: [atm, tcr, tcd], x-pii: false } model: { type: [string, 'null'], x-pii: false } branch: { $ref: '#/components/schemas/LocationRef' } region: { $ref: '#/components/schemas/LocationRef' } InventoryItem: type: object required: [kind, name, cash, asOf] properties: kind: { type: string, enum: [region, branch, site, device, unlinked_coin], x-pii: false } location: { $ref: '#/components/schemas/LocationRef' } device: { $ref: '#/components/schemas/DeviceRef' } name: { type: string, description: 'For a TCR with linked coin dispensers, the name carries "(+ coins)".', x-pii: false } cash: { $ref: '#/components/schemas/Money' } devices: { type: [integer, 'null'] } dataQualityFlag: { type: [string, 'null'], description: For example `unlinked_coin`., x-pii: false } asOf: { $ref: '#/components/schemas/AsOf' } DenominationBreakdown: type: object required: [lines] properties: lines: type: array items: type: object required: [denominationId, label, count, amount] properties: denominationId: { type: integer } label: { type: string, examples: ['$100'], x-pii: false } count: { type: [integer, 'null'], description: Null for unsorted rows (no counts). } amount: { $ref: '#/components/schemas/Money' } DailySeries: type: object required: [series] properties: date: { type: [string, 'null'], format: date, description: Set when the response is the breakdown of one day., x-pii: false } series: type: array items: type: object required: [name, points] properties: name: { type: string, description: 'For example replenishments, orders, planned, deposits, dispenses, sod, dispensed.', x-pii: false } item: $ref: '#/components/schemas/LocationRef' description: The region or branch/site a breakdown series belongs to (unset for device breakdowns). device: $ref: '#/components/schemas/DeviceRef' description: The device a breakdown series belongs to at the device level (unset otherwise). points: type: array items: type: object required: [date, value] properties: date: { type: string, format: date, x-pii: false } value: { $ref: '#/components/schemas/Money' } count: { type: [integer, 'null'] } UsageRank: type: object required: [device, value] properties: device: { $ref: '#/components/schemas/DeviceRef' } value: { type: string, description: Transaction count or amount, per `rankedBy`., x-pii: false } DashboardWidget: type: object required: [widget, configVersion] properties: widget: { type: string, x-pii: false } headline: { type: object, additionalProperties: true, description: The widget's totals (per REQ-CI-DASH-003…009). } top: type: array description: The widget's listed rows; three for most widgets, five for the Device Usage widget (REQ-CI-DASH-009). maxItems: 5 items: { type: object, additionalProperties: true } asOf: { $ref: '#/components/schemas/AsOf' } configVersion: { type: integer } CashLevelRow: type: object required: [name, cash, asOf] properties: device: { $ref: '#/components/schemas/DeviceRef' } branch: { $ref: '#/components/schemas/LocationRef' } name: { type: string, x-pii: false } cash: { $ref: '#/components/schemas/Money' } daysUntilEmpty: { type: [number, 'null'] } daysUntilFull: { type: [number, 'null'], description: Null for ATMs until §16 Q16 is answered. } notes: { type: [integer, 'null'], description: 'Notes in the bill acceptor (acceptor panel, REQ-CI-COM-005).' } nextScheduledOrder: type: [object, 'null'] description: The next scheduled order and its schedule (ATM cash panel, REQ-CI-COM-003). properties: date: { type: string, format: date, x-pii: false } scheduleName: { type: string, x-pii: false } flagged: { type: boolean } asOf: { $ref: '#/components/schemas/AsOf' } OrderRecommendationRequest: type: object required: [branches, from, to] properties: from: { type: string, format: date, x-pii: false } to: { type: string, format: date, x-pii: false } branches: type: array minItems: 1 items: type: object required: [locationId, vaultTotal] properties: locationId: { type: integer } vaultTotal: { $ref: '#/components/schemas/Money' } OrderRecommendation: type: object required: [from, to, branches, forecastRunDate, configVersion] properties: from: { type: string, format: date, x-pii: false } to: { type: string, format: date, x-pii: false } forecastRunDate: { type: string, format: date, x-pii: false } configVersion: { type: integer, description: The configuration version the calculation used (vault-minimum rules, defaults). } branches: type: array items: type: object required: [branch, vaultTotal, vaultMinimum, vaultAvailable, devices] properties: branch: { $ref: '#/components/schemas/LocationRef' } vaultTotal: { $ref: '#/components/schemas/Money' } vaultMinimum: { $ref: '#/components/schemas/Money' } vaultAvailable: { $ref: '#/components/schemas/Money' } devices: type: array items: type: object required: [device, currentInventory, predictedUsage, grossNeed, order, coveredByVault, splitBasis, notes] properties: device: { $ref: '#/components/schemas/DeviceRef' } currentInventory: { $ref: '#/components/schemas/Money' } predictedUsage: { $ref: '#/components/schemas/Money' } grossNeed: { $ref: '#/components/schemas/Money' } order: { $ref: '#/components/schemas/Money' } distributionPct: { type: number } coveredByVault: { type: boolean } splitBasis: { type: string, enum: [forecast, schedule, default], x-pii: false } notes: type: array items: type: object required: [denominationId, count] properties: denominationId: { type: integer } count: { type: integer, minimum: 0 } MaintenanceType: type: string x-pii: false enum: [device_down, preventative, proactive] TcrHealthRow: type: object required: [device] properties: device: { $ref: '#/components/schemas/DeviceRef' } downSince: { type: [string, 'null'], format: date-time, x-pii: false } downtimeMinutes: { type: [integer, 'null'] } notesMovedSinceService: { type: [integer, 'null'] } errors7d: { type: [integer, 'null'] } errors30d: { type: [integer, 'null'], description: Proactive tab only (REQ-CI-TDH-003). } lastServiceDate: { type: [string, 'null'], format: date, x-pii: false } lastServiceDateOnly: { type: boolean, description: True when the last service is a seeded date-only record (§10.3). } ServiceRecordCreate: type: object required: [maintenanceType, serviceDate] properties: maintenanceType: { $ref: '#/components/schemas/MaintenanceType' } serviceDate: { type: string, format: date, x-pii: false } technicianName: { type: [string, 'null'], maxLength: 100, x-pii: true } notes: { type: [string, 'null'], maxLength: 2000, x-pii: true } ServiceRecord: allOf: - { $ref: '#/components/schemas/ServiceRecordCreate' } - type: object required: [serviceRecordId, deviceId, createdAt] properties: serviceRecordId: { type: integer, format: int64 } deviceId: { type: integer } createdAt: { type: string, format: date-time, x-pii: false } Attachment: type: object required: [attachmentId, fileName, contentType, sizeBytes, scanStatus] properties: attachmentId: { type: integer, format: int64 } fileName: { type: string, x-pii: true } contentType: type: string x-pii: false enum: [application/pdf, application/msword, application/vnd.openxmlformats-officedocument.wordprocessingml.document, image/jpeg, image/png] sizeBytes: { type: integer } scanStatus: { type: string, enum: [pending, clean, rejected], x-pii: false } Quadrant: type: string x-pii: false enum: [high_uptime_high_use, high_uptime_low_use, low_uptime_high_use, low_uptime_low_use] TcrUsageRow: type: object required: [device, transactions, errors] properties: device: { $ref: '#/components/schemas/DeviceRef' } transactions: { type: integer } errors: { type: integer } uptimePct: { type: [number, 'null'], description: Null (n/a) without branch hours. } downtimeMinutes: { type: [integer, 'null'] } leftSideUsagePct: { type: [number, 'null'] } rightSideUsagePct: { type: [number, 'null'] } accessUsagePct: { type: [number, 'null'] } imbalanced: { type: boolean } Configuration: type: object required: [version, values, fields] properties: version: { type: integer } activatedAt: { type: string, format: date-time, x-pii: false } values: { type: object, additionalProperties: true, description: 'Setting key → value, per `schemas/config/product.v1.json`.' } fields: type: array items: type: object required: [key, type, default] properties: key: { type: string, x-pii: false } type: { type: string, x-pii: false } default: {} minimum: { type: [number, 'null'] } maximum: { type: [number, 'null'], description: Null where the range is still open (§16 Q47). } step: { type: [number, 'null'] } ConfigurationCandidate: type: object required: [baseVersion, values] properties: baseVersion: { type: integer } values: { type: object, additionalProperties: true } RuleType: type: string x-pii: false enum: [preventative_maintenance, proactive_service, acceptable_discrepancy, vault_minimum, replenish_schedule] RuleTarget: type: object required: [targetKind, targetId] properties: targetKind: { type: string, enum: [device, location], x-pii: false } targetId: { type: integer } RuleWrite: type: object required: [ruleType, name, baseVersion] properties: ruleType: { $ref: '#/components/schemas/RuleType' } name: { type: string, maxLength: 100, x-pii: false } baseVersion: { type: integer, description: Active configuration version the edit starts from. } isActive: { type: boolean } parameters: { type: object, additionalProperties: true, description: Per rule type (§10.2 rule parameters). } alert: type: object properties: cadence: { type: string, enum: [daily, weekly, biweekly, monthly], x-pii: false } alertLocalTime: { type: string, pattern: '^[0-2][0-9]:[0-5][0-9]$', x-pii: false } timezoneId: { type: [string, 'null'], x-pii: false } isEnabled: { type: boolean } recipients: type: array items: { type: string, format: email, x-pii: true } schedule: type: object description: Replenish schedules only. properties: frequency: { type: string, enum: [daily, weekly, biweekly, monthly], x-pii: false } daysOfWeek: { type: array, items: { type: string, enum: [sun, mon, tue, wed, thu, fri, sat], x-pii: false } } anchorDate: { type: [string, 'null'], format: date, x-pii: false } lines: type: array items: type: object required: [denominationId, noteCount] properties: denominationId: { type: integer } noteCount: { type: integer, minimum: 0 } Rule: allOf: - { $ref: '#/components/schemas/RuleWrite' } - type: object required: [ruleId, isTenantDefault, targets, assignmentCount] properties: ruleId: { type: integer } targets: type: array description: The rule's current assignments; `PUT /rules/{ruleId}/assignments` replaces this whole list. items: { $ref: '#/components/schemas/RuleTarget' } isTenantDefault: { type: boolean } origin: { type: string, enum: [ci, seeded_cm, seeded_iq], x-pii: false } assignmentCount: { type: integer } CiUser: type: object required: [userId, ciRole] properties: userId: { type: integer } displayName: { type: [string, 'null'], x-pii: true } email: { type: [string, 'null'], x-pii: true } userType: { type: string, enum: [FINANCIAL_INSTITUTION_USER, PARTNER_USER, KINECTIVE_EMPLOYEE, SYSTEM_ADMINISTRATOR], x-pii: false } ciRole: { type: [string, 'null'], enum: [admin, user, service_provider, null], x-pii: false } hasEnterpriseAccess: { type: boolean } locations: { type: array, items: { $ref: '#/components/schemas/LocationRef' } } lastSeenAt: { type: [string, 'null'], format: date-time, x-pii: false } UserAccessWrite: type: object required: [ciRole] properties: ciRole: { type: [string, 'null'], enum: [admin, user, service_provider, null], description: Null removes access., x-pii: false } locationIds: { type: array, items: { type: integer } } hasEnterpriseAccess: { type: boolean, description: Admin only. } ServicedModels: type: object required: [deviceModelIds] properties: deviceModelIds: { type: array, items: { type: integer } } Profile: type: object required: [displayName, ciRole, branches] properties: displayName: { type: [string, 'null'], x-pii: true } email: { type: [string, 'null'], x-pii: true } phone: { type: [string, 'null'], x-pii: true } ciRole: { type: string, enum: [admin, user, service_provider], x-pii: false } allBranches: { type: boolean, description: True with enterprise access ("All branches / sites"). } branches: { type: array, items: { $ref: '#/components/schemas/LocationRef' } } ExportJob: type: object required: [exportId, status] properties: exportId: { type: string, format: uuid, x-pii: false } status: { type: string, enum: [queued, running, done, failed], x-pii: false } downloadUrl: { type: [string, 'null'], format: uri, description: Short-lived link to the file in the tenant's bucket, when done., x-pii: false } expiresAt: { type: [string, 'null'], format: date-time, x-pii: false }
````

## 21. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md #0

Score: 1.000

````text
---
id: ARC-KIN-CI-004
title: Prism UI-Layer Map — Cash Intelligence Screens
artifact_type: navigation-spec
status: draft
content_state: proposed
owner_role: Lead Product Owner (TBC)
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Dashboard"
  - "SRC-CONF-CIR-001 §Roles & Access Control"
  - "SRC-PRISM-UI-001 ai-resources/design.md §Components"
  - "SRC-CLAUDE-PRISM-001 §Templates"
related_requirements:
  - REQ-CI-DASH-001
  - REQ-CI-DASH-002
  - REQ-CI-ROLE-001
  - REQ-CI-ROLE-003
last_updated: 2026-11-19
review_due: TBC
---
**Proposed, draft.** Each Cash Intelligence screen mapped to a Prism page template and its principal components,
so that every screen spec starts from the same answer. The screens, routes and common page patterns are the
source's (`navigation-and-routes.md`, `ARC-KIN-CI-001`); the mapping to Prism is this repository's proposal and
needs the Lead Product Owner's and the product design owner's confirmation. Template names come from
`prism-availability.md`; component status from `prism-design-rules.md §Components`. Nothing here adds a
requirement.
Sidebar with the two navigation groups the source states, "My institution" and "Admin" (`REQ-CI-ROLE-001/002`),
and Topbar with breadcrumb, search and account. Both are shipped **legacy** components. The Service Provider
restriction (`REQ-CI-ROLE-003`) is applied in the navigation data, not in Prism. Theme is set with `data-theme`
on `<html>` from the account menu.
| Screen (source name) | Route (`REQ-CI-DASH-002`) | Page template | Principal Prism components | Status of what it needs | Open question |
|---|---|---|---|---|---|
| Dashboard | not stated (OQ-004) | Dashboard | Page heading, Card (stat), Card with chart, responsive widget grid (`REQ-CI-DASH-001`) | Card, Page heading legacy; chart library and theme open (OQ-018) | OQ-017 |
| Current device inventory | `/inventory` | Catalog | Breadcrumb, Segment Group (device type pill), Select and Date picker (period), Data table, Pagination, Empty state | Data table legacy; Table bar not published | OQ-016, OQ-017, OQ-019 |
| Historical EOD inventory | `/historical` | Operations console | Breadcrumb, Segment Group, Date picker, Card (stat), chart, Data table, Pagination | as above | OQ-017, OQ-018 |
| ATM cash replenish history | `/replenish-history` | Operations console | Breadcrumb, Select (period), Date input (start, end), Card (stat) with Badge, chart, Data table with Badge status cells, Pagination | Badge on contract; rest legacy; chart library and theme open | OQ-017, OQ-018 |
| Cash order management | `/forecasting` | Catalog with Object detail | Data table, Toolbar on selection, Drawer or Object detail, Dialog (approve, cancel), Steps if ordering is a sequence | Dialog update in !33 (not in 3.0.0); Drawer legacy; Object detail is a reference-build template | OQ-017, OQ-019 |
| Overstock analysis | `/overstock` | Operations console | Breadcrumb, Segment Group, Card (stat), chart, Data table with Progress ring cells | legacy; chart library and theme open | OQ-017, OQ-018 |
| Branch cash positioning | not stated (OQ-004) | Operations console | Card (stat), chart, Data table | legacy | OQ-017 |
| TCR device health (page title TCR/TCD Maintenance Status, OQ-003) | `/health` | Activity log | Date picker range, Segment Group status filters, Data table of events | legacy | OQ-017 |
| Device usage (ATM usage, OQ-003) | `/usage` | Operations console | Breadcrumb, Select, Card (stat), chart, Data table | legacy; chart library and theme open | OQ-017, OQ-018 |
| TCR usage health | not stated (OQ-004) | Operations console | Filters, Card (stat), chart, Data table with Badge status | legacy | OQ-017 |
| Settings | not stated (OQ-004) | Settings | Fieldset, Field, Number input (thresholds), Switch, Checkbox Group, action bar | Sticky action bar not published; use Button row | OQ-017, OQ-019 |
| Profile | not stated (OQ-004) | Settings | Fieldset, Field, Input, Button | legacy | OQ-017 |
| Sign in | not stated | Login (signed-out) | Login, Multi-factor challenge, Password reset | reference-build only, not published | OQ-019 |
| Pattern stated in the source (`navigation-and-routes.md`) | Prism answer |
|---|---|
| Breadcrumb drill-down Region, Branch, Device with picker menus and count chips | Breadcrumb and Crumb; Menu from a Crumb for the picker; Badge for the count chip |
| Period presets with custom start and end date pickers | Select for the preset; Date input or Date picker for the custom range |
| Device Type pill: Both, ATMs Only, TCRs Only | Segment Group |
| Responsive widget grid, 1 column xs, 2 md, 3 lg | Layout glue bound to `space/*` tokens; no Prism grid component exists |
| Y-axis abbreviated in thousands, tooltips currency-formatted | Format for the labels; the chart library and theme are open (OQ-018) |
| Tables sortable; pagination 10/25/50/100; empty-state message when nothing is flagged | Data table (sortable header cells), Pagination, Empty state |
| Status vocabulary (flagged, scheduled, unscheduled, healthy, degraded) | Badge with tone; the label carries the meaning, never colour alone |
Written against `../02-requirements/req-atm-cash-replenish-history.md` using `shared/templates/spec-ui-layer-template.md`.
**Page template:** Operations console — a filtered report with a stat row and a titled chart over a flagged list.
| Region | Prism component(s) | Status | Variant or props | Data shown |
|---|---|---|---|---|
| Shell | Sidebar, Topbar | legacy | sidebar groups My institution, Admin | navigation, search, account |
| Heading | Page heading with Breadcrumb | legacy | breadcrumb Region, Branch, Device; no primary action on this view | title, scope, threshold text |
| Filters | Select (period preset), Date input (start), Date input (end) | legacy | custom range only when the preset is Custom | period, range |
| Stat row | Card (stat layout) x3; Badge (warning) on the flagged count | Card legacy, Badge contract | | flagged ATMs, unscheduled orders, cost |
| Chart | Card (header layout) wrapping the chart | Card legacy; chart library and theme OQ-018 | series `chart/1` replenished, `chart/2` cash order; legend below | amount vs order by date |
| Flagged list | Data table, Pagination, Empty state | legacy | status cell as Badge (danger); sortable on Unscheduled | flagged ATMs |
States: Skeleton for the stat cards, chart area and five rows on first load; content stays with a Spinner on a
filter change; Empty state "No ATMs flagged in this window" with no action; Alert (danger) above the stat row on
a load failure, stating what happened and what to do next. Modes: all eight; on Mobile the filters stack and the
chart and table scroll in their own regions. Primary action: none on this view; row actions through an Icon
Button opening a Menu. Gaps: chart library and theme (OQ-018); any AI summary the design adds (OQ-020).
Change a row only with the owners' confirmation, recording the decision in the decision log. When a Prism
component moves from legacy to the Figma contract, or a reference-build component publishes, update the
status column and the related open question.
````

## 22. 1492375953:cash-intelligence-golden-repo/cash-intelligence/data/data-processing-flow.md #0

Score: 1.000

````text
---
id: DATA-KIN-CI-002
title: Cash Intelligence architecture — 3.2 Data processing flow
artifact_type: data-architecture
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-CI-RES-001"
last_updated: 2026-11-21
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
**End to end.** Source systems are read, never changed. Everything to the right of *Ingest* is CI's, in the tenant's
own database.
```mermaid
flowchart LR
  subgraph SRC["Sources (unchanged)"]
    LINK[("Link/S4 cfm_*<br/>database per bank")]
    IQ[("iQ cloud<br/>Kafka / Mongo staging")]
    CO[("Cash Optimizer<br/>CashManagementDB")]
    EJ[("EJ parser<br/>EJ_TRANSACTIONS")]
    EXT[("External series<br/>FRED, R2")]
  end
  subgraph ING["1 Ingest (ci-ingest)"]
    CON["Readers<br/>iQ Kafka or Mongo, CO connector window re-read<br/>allowlist + checkpoint, route to tenant"]
    STG[("stg.*<br/>keyed by source instance + PK")]
    REC["Reconcile<br/>source vs CI control totals"]
  end
  subgraph NORM["2 Normalize"]
    N1["Resolve ids via *_source_xref<br/>business_date by source rule<br/>shred XML, unpivot hoppers via bin profile<br/>classify via activity_map"]
  end
  subgraph CORE["3 Core facts and state"]
    REF[("ref.*<br/>tenant, location, device, bins, link")]
    CUR[("current inventory + status<br/>versioned")]
    SNAP[("inventory_snapshot<br/>EOD / SOD")]
    DAY[("device_daily_activity<br/>+ _denom")]
    ORD[("cash_order<br/>replenishment")]
    HLT[("downtime_episode<br/>device_error_event")]
  end
  subgraph COMP["4 Compute jobs"]
    FC["Forecast<br/>load CO runs, CI baseline"]
    PRJ["Projection refresh"]
    RULE["Rule evaluator<br/>breach open / resolve"]
  end
  subgraph DER["5 Derived"]
    FT[("fcst.run<br/>device_forecast")]
    PJ[("device_projection")]
    RS[("device_rule_state, breach<br/>alert_dispatch")]
  end
  subgraph APP["6 Serve (ci-service)"]
    API["BFF<br/>validated JWT, user scope join"]
    UI["MFE pages in KBOP shell<br/>CSV, audit report"]
  end
  HOST["Host app KBOP"]
  PCS["Platform Config Service<br/>settings, rule parameters"]
  CFG[("cfg.*<br/>rules, assignments, recipients")]
  OPS[("ops.*<br/>service records, vault entries")]
  BLOB[("Tenant S3 bucket<br/>service files")]
  MAIL["Email service"]

  LINK -- "S4DataSync" --> IQ
  IQ --> CON
  CO --> CON
  EJ --> CON
  EXT --> CON
  CON --> STG --> N1
  STG --> REC
  N1 --> REF
  N1 --> CUR
  N1 --> SNAP
  N1 --> DAY
  N1 --> ORD
  N1 --> HLT
  DAY --> REC
  DAY --> FC
  FC --> FT
  FT --> PRJ
  CUR --> PRJ
  PCS --> PRJ
  PRJ --> PJ
  DAY --> RULE
  HLT --> RULE
  PCS --> RULE
  CFG --> RULE
  OPS --> RULE
  RULE --> RS
  RS --> MAIL
  CORE --> API
  DER --> API
  HOST -- "identity token" --> API
  UI <--> API
  API -- "Settings (Config Client)" --> PCS
  API -- "assignments, recipients" --> CFG
  API -- "service records, vault totals" --> OPS
  API -- "attachments" --> BLOB
```

**One feed run.** The same for every source and every freshness tier (§4); only the trigger and the change-detection
method differ.
```mermaid
sequenceDiagram
  participant SCH as Scheduler
  participant CON as Connector
  participant SRC as Source
  participant STG as stg
  participant CORE as Core tables
  participant Q as Work queue
  SCH->>CON: start ingest.run (feed, tier)
  CON->>CON: claim feed_lease (skip the feed if another replica holds it); read feed_checkpoint
  CON->>SRC: iQ - Kafka offset or Mongo watermark since last_version. CO - re-read LoadDate window
  SRC-->>CON: changed rows (allowlisted columns) + source control totals
  CON->>CON: route each row to its tenant database (iQ client, CO tenant). Unknown source key - hold, never default
  CON->>STG: upsert by (source_instance, table, PK). Resends overwrite
  CON->>CORE: resolve ids, assign business_date, upsert current state, snapshots, orders, episodes, events
  CON->>CORE: recompute daily facts for each touched (device, business_date) whose rows are all in staging
  CON->>CORE: rewrite location rollups for the touched (location, business_date) pairs, once per run
  CON->>STG: write ingest.reconciliation (source totals vs CI totals per touched day)
  CON->>Q: enqueue projection refresh and rule evaluation for touched devices (same transaction as the facts)
  CON->>CON: advance checkpoint only while the lease epoch is still held, close ingest.run, bump change_signal
  Note over CON,CORE: On failure the checkpoint is not advanced. The rerun is idempotent (P6).
```

Every feed path — iQ, Cash Optimizer and EJ — ends with the rollup step for the (location, business_date) pairs
it touched; a path that writes device facts without it leaves those branch-days with no rollup (`research/80` §6
test 14, ATM-only sites and days). See §5.2.

Unresolvable rows (unknown device, unknown activity alias, unparsable hours, bad XML, CO amount not divisible by its
denomination beyond tolerance) go to `ingest.quarantine`. They do not stop the run; resolving the cause and replaying
the quarantined keys recomputes their days.

**Jobs**

| Job | Trigger | Reads | Writes |
|---|---|---|---|
| Feed run (TCR) | Tier A nightly or B every 5–15 min (iQ Mongo), Tier C continuous (iQ Kafka) | iQ `s4_sync_cfm_*` copies or `s4-sync-table` stream | `stg.link_*`, `cash.*`, `health.*`; location rollups once per run |
| Feed run (ATM) | Hourly with a ~3-day `LoadDate` window; nightly with a ~45-day window; orders by `UpdatedOn` watermark | CashManagementDB base tables (+ order history, contract tariffs) | `stg.cm_*`, `cash.*`; location rollups once per run |
| ATM transaction counts | Nightly | `EJ_TRANSACTIONS` ∪ `_HISTORY` ∪ `_ARCHIVE` (allowlisted, per transaction) | `stg.ej_txn`, `cash.device_daily_activity` txn columns; location rollups once per run |
| Reference sync | Daily full snapshot, plus on demand | Branches, regions, devices, models, hours (iQ); error catalog and hub clusters (iQ once synced, else CSV, §4); **CO hopper profiles** | `ref.*` (incl. SCD2 `device_bin_profile`); unmatched branches → matching queue; device moves and link changes → rollup recompute |
| EOD capture | Inside the feed run | Staged `cfm_start_inventory` rows; approved CO balances | `cash.inventory_snapshot`; SOD for the next day |
| Forecast load (ATM) | After each CO `PreForecast` write (nightly Mon–Fri); must run before the next CO run, which overwrites it | `stg.cm_preforecast` | New `fcst.run` per (tenant, term type, upload); `fcst.device_forecast_denom_current`; a write not staged in time → `missed` run |
| Forecast compute (TCR) | Nightly, after EOD capture | `device_daily_activity_denom` | New `fcst.run` + rows (60-day horizon); `fcst.device_forecast_denom_current` |
| Schedule calendar | On every schedule write (same transaction); nightly extension | `cfg.rule_replenish_schedule`, assignments | `cfg.schedule_calendar` (≥ 60 days ahead) |
| Projection refresh | Queued by feed runs, forecast runs **and configuration changes** (the Config Client's change notification); nightly sweep | Current inventory, current forecast, schedule calendar, thresholds | `cash.device_projection` |
| Rule evaluation (ci-ingest and ci-service, one shared evaluator) | Queued by feed runs, service records, assignment changes and configuration changes; a sweep every 4 hours (requirement) | Daily facts, errors, open downtime, rule parameters, assignments, service records | `ops.device_rule_state`, `ops.breach` (open and resolve, incl. pairs that no longer apply), `ops.alert_dispatch` initial rows |
| Reminders (ci-service `jobs` scheduler) | Hourly | Open `ops.breach` rows whose `next_alert_due_at` has passed (computed in the alert's local zone) | The next reminder row in `ops.alert_dispatch` |
| Rollup recompute | Queued by a device move or coin-link change; batched per run | Device facts for the affected history | `cash.location_daily_*` |
| Alert sender (ci-service `jobs`) | Signalled by each commit that writes dispatch rows (through the change signal when the commit was on another replica, §14.2), plus a poll every minute for retries and expired leases | Unsent `alert_dispatch` rows, rule recipients | `sent_at`, status |
| Reconciliation sweep | Nightly | `ingest.reconciliation` over the last 45 days; rollups vs `v_device_rollup` | Alarms on unexplained breaks (§5.3), rollup parity breaks (and rewrites the rollups of those pairs), and `unlinked_coin` quarantine rows by age |
| Freshness monitor | Hourly | Oldest `feed_checkpoint.source_watermark_at` per feed (every partition, parked tenants included) and `last_success_at`; age of each current forecast run | Alarm when a feed falls behind (before iQ's Kafka retention is reached, §16 Q3); stale-forecast alarm past `forecast_stale_days` |
| Housekeeping | Daily / monthly | — | Purge staging past retention; copy the first run per device per week to `fcst.device_forecast_weekly`, then switch out partitions past retention (§14) |

**How the pages are served.** Flags are computed at request time (P11), so a Settings change takes effect on the
next page load; materialized projections and rule state are re-queued by the same change.

| Page | Reads | Computed at request time |
|---|---|---|
| Dashboard | Same sources as the detail pages, top-N each; EOD trend from `location_daily_activity` | Widget totals and top 3s |
| Current Device Inventory | `device_inventory_current*`, `v_device_rollup` | Drill-down totals, coin roll-up, branch "Unlinked coin" line |
| Historic EOD Inventory | `location_daily_*` (region/branch, `tcr` + `coin`), `inventory_snapshot*` via `v_device_rollup` (device level, CSV, audit) | Per-level trend, CSV, audit report (export logged by `audit_log_export`) |
| ATM Cash Replenish History | `v_cash_order_classified`, `replenishment`, `cfg.schedule_calendar` | Flagged ATMs, unscheduled cost; planned series from schedule lines on calendar dates |
| ATM Usage | `location_daily_activity` (`atm`) for map and line chart; `device_daily_activity*` (`txn_count_source` ≠ `none`) for rankings; `ref.location` geo | Heat-map buckets, top/bottom 5% |
| Cash Order Management | `device_projection`, current forecast, `device_forecast_denom_current`, effective vault-minimum rule; vault entries via `ops_add_vault_entry` | Order recommendation with `split_basis` (not stored) |
| TCR Device Health | Open unacknowledged `downtime_episode`, `device_rule_state`, `service_record`; writes via `ops_log_service_record`, `ops_add_attachment` | Tab counts; flagged lists |
| TCR Usage Health | `device_daily_activity`, `device_error_event` | Uptime %, utilization quadrant, imbalance |
| Overstock Analysis | Device-level daily SOD/dispensed (never rollups), effective acceptable-discrepancy rule | Flags, annual cost of excess cash |
| Branch Cash Positioning | Device-level daily EOD and usage (never rollups), `device_projection`, effective vault-minimum rule | Share spread, rebalance moves |
| Settings | Platform Config Service (settings, rule parameters: preview, activate, audited by the platform); `cfg.*` assignments, recipients and schedules through ci-service's admin writes, audited with before/after JSON | — |
| Profile | `acc.app_user`, `acc.user_role`, `user_location_access` | — |

Every page query joins the caller's scope view (§11). Service Provider users have device scope only and no rollup
scope.

**Trace: a TCR deposit**
timestamp) and updates `cfm_live_inventory`.
Tier A/B) and routes them by iQ client to the bank's database.
- The row is upserted into `stg.link_journal` keyed `(source_instance, id)`. A resend of the same row lands on the
     same key.
   - The device is resolved, and the UTC timestamp becomes the branch-local `business_date` (with the EOD cutoff).
   - `activity_map` puts TDpsit in category *customer*. The XML is shredded to counts; direction comes from
     `notesDeposited`, not from the alias.
- `device_daily_activity(_denom)` for that device and day is recomputed: deposited +$2,000, `txn_count` +1, the
     side counter +1, `notes_moved` up.
   - `device_inventory_current` is replaced; the prior version moves to its history table.
   - `ingest.reconciliation` records the staged deposit total for the day next to the CI total.
preventative rule assigned to the device.
day's cutoff becomes the day's EOD snapshot (§7.2), and the TCR baseline forecast reads the new daily row.
**Trace: a preventative maintenance alert**
1. Rule evaluation finds a device's notes moved since its last preventative service exceeds 400,000.
`initial` dispatch (alert 1). After commit the alert sender emails the rule's recipients and stamps `sent_at`.
3. The hourly reminder job writes alert 2, 3, … when `next_alert_due_at` passes, at the rule's cadence and local time.
record, resets the baseline to the service time, zeroes the counter and closes the breach with outcome
   `serviced`. Reminders stop, and the device leaves the flagged list for everyone, persistently.
````

## 23. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-cash-order-management.md #0

Score: 1.000

````text
---
id: REQ-CI-COM
title: Requirements — Cash Order Management
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Cash Order Management"
last_updated: 2026-10-28
review_due: TBC
---
**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *Cash Order Management*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.
**User story:** As a user, I can see at-risk counts so that I can gauge urgency.
**Acceptance criteria:**
- Devices at risk - count of unique flagged devices, out of the total ATM/TCR device count
   - Critical (<= 3 days) - count of devices projected empty within 3 days, captioned 'Need immediate attention'
   - Bill acceptors filling soon - count of ATMs projected to fill within the configurable days-until-full threshold
**User story:** As a user, I can scope by region and branch and search so that I can focus.
**Acceptance criteria:**
1. The default scope is 'All regions'.
2. Region and branch are selected via breadcrumb dropdown picker menus, each showing a count chip.
3. A search box filters by device, branch, or region name.
4. All panels react to the selected scope and search.
**User story:** As a user, I can see ATMs projected empty before their next scheduled order so that I can prevent outages.
**Acceptance criteria:**
1. A sortable, paginated table lists ATMs projected to run empty before their next scheduled order.
2. Columns are: ATM, Branch/Site, Current Inventory, Days Until Empty, and Next Scheduled Order (with schedule name).
3. Days Until Empty is color-coded: error at 3 or fewer days, warning at 7 or fewer, otherwise info; 0 days shows 'Empty now'.
4. Pagination options are 10, 25, 50, and 100 rows.
5. When none are projected empty, an empty-state message is shown.
**User story:** As a user, I can see unscheduled TCRs and ATMs projected empty within N days so that I can order for them.
**Acceptance criteria:**
1. A table lists TCRs and ATMs not tied to a cash order schedule projected to run empty within the configurable days-until-empty threshold.
2. Columns are: Device, Device Type, Branch, Current Inventory, and Days Until Empty.
3. Days Until Empty is color-coded: error at 3 or fewer days, warning at 7 or fewer, otherwise info.
4. A 'New Order Recommendation' action is available.
5. When none qualify, an empty-state message is shown.
**User story:** As a user, I can see ATMs filling up so that I can schedule emptying.
**Acceptance criteria:**
1. A table lists ATMs projected to reach bill acceptor capacity within the configurable days-until-full threshold.
2. Columns are: ATM, Region, Branch/Site, Current inventory (notes), and Days until full.
3. Days until full is color-coded: error at 3 or fewer days, warning at 7 or fewer, otherwise info.
4. When none exceed the threshold, an empty-state message is shown.
**User story:** As a user, I can request an order recommendation for branches so that I can order the right amount.
**Acceptance criteria:**
1. A dialog allows selecting one or more branches/sites via multi-select (only branches with forecasts).
2. For each selected branch, the user can enter the current vault total (seeded default $50,000), with the branch's vault minimum displayed.
3. The user selects a future start and end date; the dialog defaults the range to tomorrow through 14 days out and shows the period length.
4. The recommended order per device equals predicted usage over the period minus current inventory.
5. Available vault funds (vault total minus minimum) are deducted from the branch order total and device orders are scaled down proportionally.
6. Generation is disabled unless at least one branch is selected and the period is at least one day.
**User story:** As a user, I can review the recommendation so that I can act on it.
**Acceptance criteria:**
1. A results dialog shows the covered period and, when applicable, a per-branch vault-deduction summary.
2. Per device it shows: Current Inventory, Predicted Usage, Gross Need, Order (After Vault), Distribution %, and $100/$20/$10 bill breakdown.
3. A device fully covered by vault shows 'Covered by vault' instead of an order amount.
4. A totals row summarizes gross need, order total, distribution, and denomination counts when more than one device is shown.
**User story:** As a user, I can export the recommendation so that I can share it.
**Acceptance criteria:**
1. An 'Export CSV' action downloads a file named 'Meridian Bank Cash Order {date}.csv' and is disabled when there are no results.
2. The file includes metadata (scope and period).
3. Per-device rows include Device, Branch, Current Inventory, Predicted Usage, Recommended Order, and $100/$50/$20/$10/$5/$1 bill counts.
4. A TOTAL row is included.
````

## 24. 1492375953:cash-intelligence-golden-repo/cash-intelligence/architecture/tenancy-and-deployment-model.md #0

Score: 1.000

````text
---
id: ARC-KIN-CI-105
title: Cash Intelligence architecture — 14.1 Tenancy and deployment model
artifact_type: architecture
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-XR-TDD-001"
  - "SRC-CI-RES-001"
last_updated: 2026-11-22
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
>
> **Legal review required.** This file covers tenant isolation, per-tenant restore, legal hold and offboarding. These touch compliance: Kinective's Legal team must review them before they are relied upon or selected as Astra context.
**One database and one bucket per tenant** (decision H; Crossroads D-22, ADR-026). Each tenant has its own logical
MySQL database on shared database infrastructure, its own database credential for each CI service, and its own S3
bucket with its own KMS key. Nothing is separated by `tenant_id` filter or bucket prefix alone. There is no pooled
placement. A tenant whose contract requires it can be placed on dedicated database infrastructure; the database and
DDL are the same.
| Operation | How |
|---|---|
| Provision | The Crossroads provisioning job creates the database, credentials, bucket and key; the Flyway fleet runner brings the schema to head; CI's onboarding step (maintenance job) then creates the month partitions and seeds the tenant (below) |
| Retention | Month partitions dropped per tenant database (§14); bucket lifecycle from the tenant's retention period |
| Legal hold | `ci_catalog.tenant.legal_hold` is the master (it outlives the tenant database); `ref.tenant.legal_hold` is its copy in the tenant database, read by the jobs in their tenant transaction. Either suspends every partition drop, purge and offboarding step; the bucket gets an Object Lock legal hold |
| Restore | Managed MySQL restores point-in-time per instance or cluster, not per database. One tenant is restored by restoring the cluster to a side instance, dumping that tenant's database and re-importing it; the runbook and its timing are tested before go-live |
| Export | A dump or a CSV export of one database |
| Offboard | Below |
**Rules that keep tenants self-describing.** `tenant_id` is allocated centrally and never reused, every primary key
leads with it, and every foreign key and join uses `(tenant_id, <id>)`. In a single-tenant database this is not what
isolates tenants, but it keeps every row, export and audit record attributable on its own, makes a wrong-database
routing bug return nothing instead of another tenant's rows, and lets a database be copied to other infrastructure
without key collisions. The global catalogues (`ref.denomination`, `ref.device_type`, `ref.device_model` and its
`_xref`, `ref.error_code`, `fcst.model`, `ingest.activity_map`, `acc.service_provider`) are mastered in the
control-plane catalogue and copied into every tenant database with the same ids. The catalogues that grow at run time
(device models, error codes, model bin maps, service providers) are mastered in `ci_catalog`; the seeded ones
(denominations, device types, forecast models, the activity map) are mastered by the versioned seed changeset, which
writes identical rows into every tenant database. `ci_catalog` allocates
`device_model_id`, `error_code_id`, `source_instance_id` and `provider_id` by natural key through an idempotent
allocation call, and a reference sync that meets a new model or error code takes its id from there (`research/80` §7
D3). Seeded catalogue rows carry explicit values for every column, so they compare equal across databases.
**Control-plane catalogue** (`ci_catalog`, one small database outside the tenant databases, read by ci-ingest and
ci-service; free of personal data):
```sql
ci_catalog.tenant          (tenant_id INT PK,
                            institution_id VARCHAR(64) NOT NULL UNIQUE,  -- Crossroads institutionId
                            kinective_id CHAR(18) NOT NULL UNIQUE,       -- Salesforce Account ID, 18-char form (ASCII, binary collation)
                            db_cluster VARCHAR(128), db_name VARCHAR(64), bucket VARCHAR(63),
                            status VARCHAR(12),                          -- onboarding | active | frozen | offboarding | removed
                            legal_hold BOOLEAN DEFAULT 0,                -- master copy (§14.1 operations)
                            kbop_fi_status VARCHAR(16) NULL,             -- from KBOP fi-service
                            kbop_checked_at DATETIME(3) NULL,
                            updated_at DATETIME(3))
ci_catalog.tenant_key      (tenant_id, key_type, source_instance_id INT NULL,
                            external_key VARCHAR(128) COLLATE utf8mb4_bin,
                            instance_scope GENERATED ALWAYS AS (IFNULL(source_instance_id, 0)) STORED,
                            UNIQUE (key_type, instance_scope, external_key))   -- routing copy of ref.tenant_external_key
ci_catalog.service_provider_tenant (provider_id, tenant_id, PRIMARY KEY (provider_id, tenant_id))
ci_catalog.job_lease       (job_name VARCHAR(48), tenant_id INT,         -- one row per scheduled job per tenant (§14.2)
                            owner VARCHAR(64) NULL, lease_until DATETIME(3) NULL,
                            epoch BIGINT NOT NULL DEFAULT 0,
                            next_due_at DATETIME(3), last_succeeded_at DATETIME(3) NULL,
                            PRIMARY KEY (job_name, tenant_id))
ci_catalog.change_signal   (tenant_id INT PK,                          -- 0 = catalogue change, read by every replica
                            seq BIGINT NOT NULL,                       -- bumped by every commit other replicas must see
                            changed_at DATETIME(3))
ci_catalog.security_event (event_id BIGINT AUTO_INCREMENT PK,       -- validation failures before a tenant is resolved (§11)
                            occurred_at DATETIME(3), service VARCHAR(16), reason VARCHAR(32),
                            kbop_user_id VARCHAR(128) NULL, entity_id VARCHAR(128) NULL,   -- as wide as acc.app_user;
                            correlation_id VARCHAR(64))                                     -- a longer claim is denied (§11 step 2) and logged
                                                                       -- cut to 128 with reason claim_too_long
                                                                       -- INSERT only; retained like audit.audit_log
-- plus: the global catalogue masters and id allocators; ingest.source_instance, ingest.feed, ingest.feed_checkpoint, ingest.feed_lease,
-- ingest.ej_txn_type_map, ingest.run headers, and quarantine rows whose tenant is unknown (`unknown_client`)
```

Crossroads also keeps a control-plane database (institution directory, licences, schema versions). `ci_catalog`
holds only what is CI-specific; whether some of it can live in the platform's directory is open (§16 Q36). The three
identifiers of a tenant — Crossroads `institutionId`, KBOP `entity_id` (Kinective ID) and its source keys (iQ client,
CO tenants) — are held together in one place, `ci_catalog.tenant` and `tenant_key`. `kbop_fi_status` is refreshed
from KBOP so that a tenant KBOP disables (no active subscription) can be moved to `frozen` or `offboarding`
deliberately; the status mapping is a Product decision. One Kinective ID can be a holding company, so it is not
assumed to be one Link client or one CO tenant.

**Connections.** ci-ingest and ci-service reach every tenant database. They hold a bounded, evicting pool per tenant
(or use the proxy Crossroads chooses, §16 Q36) behind one connection interface, and nothing depends on connection
state (§11), so either works.

**Scale limits.** Each tenant database has about 115 tables, 60 triggers and monthly partitions. At hundreds of
tenants on one cluster that is hundreds of thousands of tablespace files, which strains the table and definition
caches, open-file limits and crash recovery. So: a cap on tenants per cluster, set by load test; partitions created
about three months ahead by the maintenance job rather than years ahead; small tables unpartitioned; pools with no
minimum size that evict idle tenants. ci-ingest parks a tenant whose database is unreachable so one tenant cannot stall the others: the feed's checkpoint
advances, and a `feed_checkpoint` row with `tenant_scope` = that tenant keeps the position where its rows stopped.
On recovery ci-ingest re-reads from that position for that tenant only (rows of other tenants are already applied,
P6), then deletes the row. The freshness alarm watches the oldest position of each feed, parked rows included, so
a tenant parked close to iQ's retention alarms before its rows are lost (§16 Q3).

**`ci_catalog` availability.** Every login and every routed row reads it, so both services cache it with a short TTL
and keep serving known tenants from the cache if it is briefly unavailable; a change (new key, frozen tenant) bumps
`change_signal` row 0, which every replica polls (§14.2), and the TTL is the backstop. How long the cache may serve
while the catalogue is down, and whether status and routing fail closed instead, is open (§16 Q45). It is migrated by CI's own Flyway job, because the Crossroads fleet runner migrates
institution databases only (TDD:402).

**Engine.** Crossroads lists the database engine as open (TDD:392, 405; R-36) and its fleet runner assumes one
engine (ADR-026). CI's MySQL decision therefore needs the platform's provisioning job, credential broker, Flyway
runner and backups to support MySQL for ABS databases (§16 Q21).

**Schema changes** ship as Flyway SQL migrations applied to every tenant database by the Crossroads fleet runner:
expand-then-contract, code runs against schema N and N−1, DDL and data changes are never in one migration, and each
migration is validated against a fresh database and a copy of the oldest live version. Seed data for the global
catalogues is a separate, repeatable migration.

**Onboarding:** allocate `tenant_id` → verify the Kinective ID exists and is active in KBOP and record the
Crossroads `institutionId` → provisioning job and Flyway (above) → the maintenance job creates the month partitions
(tables are created with their catch-all partition only, §14) → copy the global catalogues → seed `ref.tenant`, the
default rules and the tenant's configuration (defaults, via the Config Client) → map source instances and external
keys, in `ci_catalog.tenant_key` and `ref.tenant_external_key` → run the routing test (§4) → backfill (§7.2) → set
`active`.

**Offboarding:**
legal hold (`ci_catalog.tenant.legal_hold`) cannot proceed past this step. A hold can also be set during
   offboarding, so every destructive step (4, 5 and 6) re-reads `ci_catalog.tenant.legal_hold`, the master, never a
   copy, immediately before it starts, and stops with the tenant left in `offboarding` if it is set.
reconciliation totals.
bucket (Object Lock), verify the chain there, and retain it per Legal's retention rule.
close its sessions), and confirm none remains; then drop the database and every grant that names it (MySQL keeps
   object-level grants after `DROP DATABASE`).
5. Delete the bucket's other objects (service-record files, exports) once the archive's retention allows.
checkpoints and unrouted quarantine rows; keep only the `ci_catalog.tenant` row (status, hold, ids) so `tenant_id`
   is never reused.
7. Set `removed`.
Cluster snapshots and binary logs still hold the dropped database until they age out of the backup retention period;
that period is stated in the contract as the time to full erasure.
A re-onboarded tenant starts a new chain whose genesis row records the archived head hash as its `prev_hash`, so the
archived and new chains verify as one.
Offboarding, the audit archive and its retention need Kinective Legal review before go-live.
**Disaster recovery and data residency.** The primary region is AWS us-west-2 (Oregon); backups and the standby
are in us-east-2 (Ohio), so tenant data stays in the US. The managed MySQL service provides point-in-time recovery
and cross-region backup copies; `ci_catalog` and the per-tenant buckets (the Object Lock audit archive included)
replicate to the same secondary region. CI's architecture defines the standby and DevOps deploys and runs it; the
RPO and RTO targets are set with DevOps (§16 Q58). If the hosting choice (§16 Q21) puts the databases outside AWS,
every control above (point-in-time recovery, cross-region backup copies, the standby, `ci_catalog` and bucket
replication, residency and the secondary region) is restated for that provider before go-live.
**Purge and reload (break-glass).** When a source sent wrong data that passed every check (for example device ids
swapped at the source, or a test server licensed under a production client name), CI re-reads; it never edits a
fact by hand. Under an approved change: the operator obtains the maintenance role through the break-glass process
(§13), time-limited and tagged with the change reference, which is written to every audit row of the purge; the
access is revoked when the change closes.
1. Park the affected source instance for the tenant (parking, above), so nothing new lands.
source can replay all of it: iQ from its history; CO and EJ only within their re-read windows and history
   tables. If any source cannot, stop before deleting anything.
batch per transaction. Breach and alert history, service records and audit rows are kept.
`ci_catalog.change_signal` after it commits, and the replay waits until ci-ingest and ci-service have refreshed
   their routing caches (§14.2). Reset every affected checkpoint (each
   feed, source table and partition of the instance) to the window start; a Kafka feed re-reads the window from
   iQ's Mongo copy, since the topic may no longer hold it; CO and EJ run a one-off window re-read covering the purge
   window. Then unpark; the normal recompute and reconciliation rebuild the facts.
5. Write an audit row for each step with the operator, the change reference and row counts.
It is not a routine path: corrections the source makes reach CI through the normal recompute (§5.2), and a figure
the source will not correct is a product question (§16 Q54).
**Client identity changes.** iQ names a client by its Link client name, and the platform by Kinective ID; both can
change under CI.
- A renamed client: map the new name to the same source instance in `ci_catalog.tenant_key` and the tenant's
  `ref.tenant_external_key` (the onboarding step writes both) before the next run.
  Rows that arrive first are quarantined as `unknown_client` and replayed after the mapping.
- A test or second server sending under a production client name is a new source instance once found; data it has
  already sent is removed by purge and reload.
- A merger of two FIs: the surviving tenant keeps its database, and the absorbed tenant's source instances are
  remapped to it from an agreed date. The absorbed history is either reloaded into the survivor by purge and
  reload, or stays in its own database; the second option lets the survivor's users read another tenant's data, an
  exception to tenant isolation, so it needs its own design and approval first (routing, scope, audit and export
  records, legal hold and retention). Which one is a product decision (§16 Q55).
- When Link adopts the Kinective ID as its client key, `ci_catalog.tenant_key` and each tenant's
  `ref.tenant_external_key` gain that key type together, through the onboarding step; no schema change.
````

## 25. 1492375953:cash-intelligence-golden-repo/cash-intelligence/architecture/identity-and-access.md #0

Score: 1.000

````text
---
id: ARC-KIN-CI-102
title: Cash Intelligence architecture — 11. Identity and access (Roles stories, BAP-110, PRD §8)
artifact_type: architecture
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-JIRA-BAP-001"
  - "SRC-CONF-PRD-001"
  - "SRC-XR-TDD-001"
  - "SRC-CI-RES-001"
last_updated: 2026-11-22
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
>
> **Legal review required.** This file covers tenant isolation, fail-closed access scoping and staff identity data. These touch compliance: Kinective's Legal team must review them before they are relied upon or selected as Astra context.
```sql
acc.app_user              (user_id INT PK, tenant_id,
                           host_system VARCHAR(16),                    -- 'kbop'
                           host_subject VARCHAR(128),                  -- KBOP user_id (https://kinective.app/user_id)
                           auth0_sub VARCHAR(128) NULL,                -- secondary lookup, not unique
                           user_type VARCHAR(32),                      -- FINANCIAL_INSTITUTION_USER | PARTNER_USER
                                                                       -- | KINECTIVE_EMPLOYEE | SYSTEM_ADMINISTRATOR
                           kbop_entity_type VARCHAR(16) NULL, kbop_entity_id VARCHAR(128) NULL,
                           kbop_roles JSON NULL,                       -- snapshot at last login; audit only
                           email VARCHAR(320),                         -- lower-cased attribute, not a key; never logged
                           display_name VARCHAR(100) NULL,
                           phone VARCHAR(32) NULL,                     -- CI-owned, optional (§16 Q25)
                           has_enterprise_access BOOLEAN, last_seen_at,
                           UNIQUE (tenant_id, host_system, host_subject))   -- index (tenant_id, email), not unique;
                                                                       -- index (host_system, host_subject), not unique
acc.user_role             (tenant_id, user_id, ci_role VARCHAR(16),    -- admin | user | service_provider
                           granted_by INT NULL, granted_at DATETIME(3),
                           PRIMARY KEY (tenant_id, user_id),
                           valid_from, valid_to)                       -- versioned (history table)
acc.role_mapping          (host_system, host_role VARCHAR(64),         -- R1: one bootstrap row (below)
                           tenant_id INT NULL, grants VARCHAR(24))      -- manage_ci_users | ci_role:<role> (future)
acc.user_location_access  (tenant_id, user_id, location_id,
                           source VARCHAR(16),                         -- ci_admin (R1) | kbop_claim (future)
                           granted_by INT NULL, granted_at,
                           PRIMARY KEY (tenant_id, user_id, location_id))
acc.service_provider      (provider_id INT PK, host_entity_ref VARCHAR(128) NULL,   -- KBOP partner_id
                           name VARCHAR(100), status)
acc.service_provider_user (provider_id, user_id, PRIMARY KEY (provider_id, user_id))
acc.service_provider_model(provider_id, tenant_id, device_model_id, source VARCHAR(16),
                           PRIMARY KEY (provider_id, tenant_id, device_model_id))
```

`acc.service_provider` is a global catalogue (ids allocated centrally, copied into every tenant database), and the
partner → tenant grants live in the control-plane catalogue (`ci_catalog.service_provider_tenant`, §14.1), because
they are read before a tenant database is chosen.

**Interim ownership of roles and scope.** Crossroads' target is that authorization comes from token claims (Auth0 FGA
or organization roles carrying roles, licences and scope attributes such as branch ids and serviced device models;
Contract 16), not from product tables. KBOP's tokens carry none of these today, and Crossroads' shell and identity
increment is planned for 2026-12-16 to 2027-02-28. CI therefore holds roles and scope in these tables for R1, behind
one interface (`acc.v_user_*_scope`, below), so that switching the source to claims later changes the views' inputs,
not the page queries (§12, §16 Q1).

- **Host = KBOP.** CI owns no credentials or sessions. `app_user` is a cache refreshed from validated token claims at
  session start. KBOP tokens carry `user_id`, `user_type`, `entity_id`, `entity_type`, `roles`, `role`, `connection` and
  `connection_strategy` on both tokens, and `email` and `full_name` on the access token only (namespace
  `https://kinective.app/`). They carry no phone, branch, serviced-model or product-role claims. `full_name` is the
  KBOP record's first and last name; confirm it is live in each tenant (§16.1). The user is
  keyed by KBOP `user_id`, not `sub`, which changes when an FI moves the user to another connection. `display_name`
  comes from the access token's `full_name` claim and is refreshed at each session start; CI cannot call KBOP's user
  API (it is cluster-internal or KBOP-audience only). Email is an attribute, never a key, and never written
  to application logs (log the KBOP user id and the correlation id). A partner or Kinective user has one row in each
  tenant they use.
- **CI is the master for roles and scope in R1** (KBOP has no product roles before its R2, no branch concept and no
  partner → FI grants): `acc.user_role` (**no row = no access**), `user_location_access`, `ci_catalog.service_provider_tenant`
  and `service_provider_model`. Never authorise on KBOP's `role` claim (the alphabetically first of `roles`);
  `kbop_roles` is an audit snapshot. `acc.role_mapping` holds only the **bootstrap rule** — a KBOP `FIUser_UserAdmin`
  may administer CI users (roles and location access) of their own FI, matched exactly on the role name with
  `user_type = FINANCIAL_INSTITUTION_USER` and `entity_type = FI` (never a prefix, never the `role` claim) — and is the hook for a future KBOP product-role
  claim. The bootstrap rule grants exactly that and no more: a **user-administration capability**
  (`acc.user_role.ci_role` stays NULL, and the session reports `canAdministerUsers`), not the `admin` role, so a KBOP
  user administrator sees no cash data unless a CI admin also gives them a role. The capability is stored as a row of
  `acc.user_capability (tenant_id, user_id, capability = 'administer_users', granted_by NULL, granted_at)`, separate
  from `acc.user_role`, so a bootstrap user has no `user_role` row. The capability is versioned like a role: a
  revoked capability is not granted again at the next sign-in. It covers roles and location access, not enterprise
  access or service providers, which stay with the `admin` role. The session reports `ciRole` null and
  `canAdministerUsers` true; 403 `no_ci_role` is for a user with neither a role nor the capability. The contract
  already names it (`bootstrap_user_admin`). ci-service's session start applies this rule.
- **The last admin.** A tenant always keeps at least one user who can administer CI users: removing or
  changing the role of the last `admin`, when no bootstrap user administrator remains either, is refused (409
  `last_admin`). Recovery when a tenant has lost every administrator is a support action under §11's staff rules,
  audited.
- **Service providers.** `host_entity_ref` is the KBOP `partner_id` when the provider is a KBOP Partner (§16 Q2). For
  KBOP partner users `service_provider_user` is derived from the token (`entity_id` = partner) and checked against an
  active `service_provider` row; it is maintained by hand only for CI-local providers.
- **Kinective staff** (`SYSTEM_ADMINISTRATOR`, `KINECTIVE_EMPLOYEE`) get **no FI data by default**. Optional support
  access to one chosen tenant, with a reason, a time limit and an audit row, is an open question (§16 Q26). KBOP's own
  precedent is standing, role-based cross-FI access (Kinective Employee FI View Only and User Admin) without a reason or
  time limit. Staff tokens carry `entity_type` `SYSTEM` or `KINECTIVE` and no `entity_id`. This needs Kinective Legal
  review.

**Token validation** (in ci-service, before any tenant query):

1. Validate the token the micro-frontend sends with the call (`Authorization: Bearer`; there is no server-side session): RS256 against the Auth0 tenant's JWKS (cached, refreshed
   on an unknown `kid`, fail closed if unavailable), `iss` ∈ the configured issuers of the environment's Auth0 tenant (the canonical
   `https://<tenant>.us.auth0.com/` and, while KBOP migrates to its custom login domain, that domain too; both share
   the tenant's JWKS), `aud` = the audience configured explicitly for the environment (the candidates are CI's API identifier and KBOP's `api.kbop`, which the micro-frontend template defaults to; which one CI accepts is §16 Q48), `exp`/`iat`
   with at most 60 s clock skew.
`FINANCIAL_INSTITUTION_USER` and `PARTNER` for `PARTNER_USER`, each with a non-empty `entity_id`; `SYSTEM` or
   `KINECTIVE` with no `entity_id` for staff. Any other combination, a missing claim, or a claim longer than its `acc.app_user` column → deny. (KBOP's login action lets a login succeed without claims when its user-service is down.)
`status` is `active` or `frozen` (a frozen tenant is served read-only, step 4; any other status is refused); a 15-character `entity_id` is first converted to its 18-character form (Salesforce checksum
   suffix), any other length → deny; partner user → the tenant chosen in CI's tenant switcher, which must have a
   `ci_catalog.service_provider_tenant` grant for the user's partner (one tenant per session, §16 Q22); staff → none
   unless support access is granted. A launch parameter, URL path or header may only **select** among allowed
   tenants, never widen them.
tenant's rows — and start the session in one transaction (ci-service's session start; DEC-028): upsert `app_user`
   from the claims (KBOP user id, user type, entity id, KBOP roles, display name, email), apply `acc.role_mapping`
   (the bootstrap rule) and return `user_id`, `ci_role` and the mode applied. A tenant that is neither `active` nor
   `frozen` is refused; a `frozen` tenant is read-only.
   `kbop_roles` is stored only as the audit snapshot.
server-side session and every call runs step 4 (DEC-021), so the session is not recorded on every call: `session.create` is
   written at most once per user per 15 minutes while the claims are unchanged. A call by a user with a CI role, with
   unchanged claims, less than 15 minutes after that user's last recorded `session.create` writes nothing (no
   `app_user` update, no audit row); a continuously active user therefore gets one row about every 15 minutes, and
   `last_seen_at` is the time of the last recorded row, not of the last call. A first call and a call with changed
   claims always write. *(Proposed: not part of the approved baseline until the architecture owner approves it.)* Failures before
   that (missing claims, invalid token, JWKS unavailable, unknown or inactive tenant) have no tenant database and go
   to `ci_catalog.security_event`, append-only like the audit log; a rising rate alarms.
These steps validate **KBOP's claims**, the interim. Crossroads Contract 16 is the target: a shell token carrying
`institutionId`, `partnerId`, `roles[]`, `licences[]` and scope attributes (TDD:529). When it arrives, step 3
resolves the tenant from `institutionId` (`ci_catalog.tenant.institution_id`), a missing CI licence denies, and roles
and scope come from claims (§11, interim ownership).
KBOP's App Launcher opens CI's production URL with no parameters: there is no signed redirect, no launch-time
entitlement check and no launch audit, so CI treats every arrival as a direct visit and enforces tenant status and
entitlement itself. There is no server-side session (the Crossroads micro-frontend template, SRC-XR-MFE-001): the micro-frontend sends the shell's Auth0 access token with every `/api/v1` call, and ci-service validates it every time. The template's server library (`crcommons-mfe-server`, java-jwt) does step 1's signature, issuer, audience, expiry and issued-at checks, with 30 s leeway (inside step 1's 60 s); it does not require `exp` or check the claim combinations, so CI's own layer refuses a token without `exp` and runs steps 2–5. One exception: the KBOP App
Launcher widget in CI's top bar needs a browser-side access token for audience `https://kbop-api` (FI users only), so
hosting it needs a user grant for CI's client on that API and a decision on how the page obtains the token (§16 Q33).
KBOP access tokens last 30 minutes and its sign-in session 30 minutes idle / 8 hours at most, which bounds CI's
silent sign-on.
**Fail-closed scope, applied by ci-service.** Tenants are separated by database and credential (§14.1); within a
tenant, branch and device-model scope is a join every page query makes:
```sql
acc.v_user_device_scope   (user_id, device_id)      -- devices the user may see
acc.v_user_location_scope (user_id, location_id)    -- pickers and labels
acc.v_user_rollup_scope   (user_id, location_id)    -- location rollups (admin and user only)
```

- **What the views return.** Devices: admin → all in the tenant; user → devices at assigned branches/sites, or all
  with enterprise access; service provider → TCR/TCD whose model has a `service_provider_model` row (none means
  nothing). Locations: the locations of visible devices and the user's assigned branches/sites, each with its
  **ancestor regions** (so a page can label a device's region for a service provider too). Rollups: admin → all locations; user → assigned branches/sites, or all with enterprise access;
  **service provider → none**. A user with no `user_role` row gets no rows from any of them.
- **Every page query joins a scope view** on `user_id = ?`, bound from the validated session (never from the
  client): device-keyed reads join `v_user_device_scope`, location labels `v_user_location_scope`, the location
  rollups (`cash.location_daily_*`) `v_user_rollup_scope`. The queries live in one repository module, and a test
  (ci-service `PageScopeTest`) rejects a registered page query against a device- or location-keyed table that names no
  scope view or binds no session `:user_id` (a check of names, not a parse of the join; the plan test checks the join
  of the pages the §15 rules were written for). No scope rows
  means no data.
- **No connection state.** Scope is a bind parameter, not a session variable or a per-connection table, so any
  connection pool or proxy works and read replicas can serve page reads (§16 Q36).
- **Grants.** Business logic lives in the services; the database holds no stored procedures or functions (DEC-028).
  Each unit's account has SELECT on the base tables and scope views it reads, and INSERT, UPDATE or DELETE only on the
  tables its own writes change, granted table by table; no account has DDL, DROP or TRUNCATE (§13). Every write goes
  through ci-service's one write layer, which commits the change and its `audit_log` row (before/after JSON) in one
  transaction. **Admin writes** (assignments, recipients, schedules, roles, location and enterprise access, service
  providers) check the caller's `ci_role = 'admin'`; the user-administration writes also accept the bootstrap
  capability. **Scoped writes** check the target against the caller's scope view and stamp the session's `user_id`:
  - log a service record (device ∈ device scope)
  - add an attachment (the record's device ∈ device scope)
  - add a vault entry (location ∈ rollup scope, so not Service Providers)
  - record an audit export (its scope and period)

  The `api` account can therefore write those tables directly. What stands between a defect in ci-service and an
  unchecked or unaudited change is the write layer, the per-table grants, the history triggers (which record every
  writer, §15) and the anchored audit head (§13); §16 Q65 asks Legal and Security to accept this.
  Ingestion and jobs use a separate account per service with no API exposure. ci-service therefore runs as **two
  deployment units** from one codebase, each with its own credential per tenant (Crossroads issues one credential per
  institution per deployment unit, TDD:399): `api` (pages, exports, user writes; the grants above) and `jobs`
  (scheduler, shared rule evaluator, reminder job, alert sender; DML on `ops`, `cash` derived tables and queues, no
  inbound network route).
- **Settings writes.** Writes to the Platform Config Service go through ci-service, which checks `ci_role = 'admin'`
  before every Config Client write or activation and passes the acting user (KBOP user id) as the change's actor, so
  the platform's `CONFIG_CHANGED` audit names the CI user; ci-service also writes an `audit_log` row with the
  before/after values. A User or Service Provider token can never reach a Config Client write (requirement: Users
  cannot access Settings).
- **Scope audit.** Because the API account can read base tables, scope rests on the repository check above. A nightly
  job reads `performance_schema.events_statements_summary_by_digest` for the API account and alarms on any statement
  that reads a device- or location-keyed table without its scope view. Page reads stay scoped SQL in the service
  (§16 Q39, closed by DEC-028): every page query is a method of a read repository that takes the session user, so its
  scope join cannot be left out, and a test checks every registered query for it.
- **Global catalogues are readable by every role**, Service Providers included: `ref.device_model`, `ref.device_type`,
  `ref.denomination`, the generic rows of `ref.error_code` and `fcst.model` hold no tenant data. This is a deliberate
  exception to fail-closed: a Service Provider with no serviced models sees no device or location rows and only these
  catalogues (`research/80` §6 test 11). Legal review with the rest of this section.
- **Isolation test.** Crossroads' isolation harness runs against CI's BFF before go-live: every endpoint replayed
  with a second tenant's claims returns zero rows and zero bytes. CI adds its own scope tests (a User outside a branch,
  a Service Provider with and without serviced models) at the same level.
- **Performance** was measured with the view join (`research/86`: one 5,000-device tenant, 180 days, 306 users):
  every page is under 2 s warm by median without materialized scope tables. The views cost 2–25 ms when `user_id` is
  pushed into them; joined inside an outer join or beside another non-mergeable view, MySQL materializes one for
  every user (0.6–0.9 s), so page queries follow the §15 scope-join rule. The cost grows with users × access rows, so
  it is re-measured before go-live at the largest expected scope cardinality: the most users, the most access rows
  per user, and the most devices any tenant is expected to have. Views that union user and provider
  scope or walk region ancestors are not mergeable in MySQL; if the join is slow, the views read a materialized
  `acc.user_device_scope` / `acc.user_location_scope` table (user × device, user × location), refreshed in the same
  transaction as a role, branch/site access, enterprise-access flag, service-provider membership or status,
  provider-model, device or location-hierarchy change (a location's parent or region). The views check provider
  status on every request, so a deactivated provider loses access at its users' next request; no session holds scope. That is still keyed by `user_id`, not connection
  state.

Because this is access control with compliance implications, the scope design, the staff-access rule and the KBOP
identity mapping need Kinective Legal review before go-live.

- **Scope mismatch to settle**: providers are scoped by **model** (requirement) while Link links them per **device**
  (`cfm_device.service_provider_id`) (§16 Q2).
````

## 26. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md #0

Score: 1.000

````text
---
id: DEL-KIN-CI-005
title: Testing with the harness — guide for specs and test cases
artifact_type: guide
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "harness-intent.md (DEL-KIN-CI-002)"
  - "seed-data.md"
  - "source-shapes.md"
  - "cash-intelligence-code-repo dev/README.md"
last_updated: 2026-12-07
review_due: TBC
---
> **Approved (DEC-024).** How a Cash Intelligence specification or test case says how each acceptance criterion is verified in
> the R1 harness (`harness-intent.md`, built in `cash-intelligence-code-repo`). The code repository's `dev/README.md`
> is the developer's manual for running it; this page is what a spec or test case needs to name. It covers the
> developers' tests only: the harness is for developers (`harness-intent.md` §6, DEC-031). It adds no design: where it
> differs from the architecture or the harness files, they win. Synthetic data only.
Every acceptance criterion in a specification maps to at least one **automated test at a named level** (§2), with the
**data it runs on** (§3, §4) and the **file it goes in**. Tests are written **with the feature they test, in the same
merge request**: an endpoint, job or page lands with its tests and their data. Nothing is tested ahead of the code that
ships it (no test-only queries, no shared scenario sets; DEC-030). A criterion that no level can test (for example one that needs
a real bank system) says so and names the open question that blocks it. Specs use the `## Verification` section
(`shared/templates/spec-verification-template.md`); test cases use `shared/templates/test-case-template.md`.
Three levels, each a JUnit tag (a Gherkin `@e2e` for the API features) that a test command and a pipeline lane select. Pick the lowest level
that proves the criterion; add a higher one only for what the lower cannot show.
| Level | Use it for | Where the test goes (code repository) | Runs with |
|---|---|---|---|
| **Unit** | Logic with no database or network: parsing, calculations, mappings, decisions; what a view shows for given API answers | `services/<module>/src/test/kotlin/` (JUnit, untagged); `frontend/src/**/*.test.tsx` (Vitest) | `dev/ci.sh test-unit`; `dev/ci.sh test-frontend` |
| **Integration** | Shipped code against a real seeded database: a repository's SQL, a use case's transaction, a job's result, constraints, triggers, views, grants, scope and tenancy | `services/<module>/src/test/kotlin/` (JUnit `@Tag("integration")`) | `dev/ci.sh test-quick` (the `quick` set), `dev/ci.sh test-db` (the `small` and `offboard` sets) |
| **End to end** | Through the shipped entry point: an API endpoint for a signed-in user (Cucumber, against seeded data with mock KBOP tokens), a job through the scheduler, ingestion through the connector route and the simulators, a page through the browser (Playwright) | `@Tag("e2e")` tests and `features/*.feature` in the service; `frontend/e2e/*.spec.ts` (Playwright) for the browser | `dev/ci.sh test-quick` (API, jobs); `dev/ci.sh app`, then `dev/ci.sh e2e` (browser); the sources lane (ingestion) |
| Contract | That a source still has the shape CI reads (§5.4) | `tests/contracts/<source>/` | `dev/ci.sh test-contracts` |
| Connector | What a bank-side connector reads and refuses | `connectors/<connector>/src/test/` | `dev/ci.sh test-connector` |
A merge request runs the levels its changes reach (unit for every change but documentation); `main` runs all of them.
A page's merge request also measures its endpoint's time on the `large` set and quotes it: p95 under 2 s warm, on a
host with no other workload (`physical-design-volumes-and-retention.md`).
End-to-end API and browser tests and a developer's manual checks sign in with mock KBOP tokens for seeded users
(`dev/ci.sh token <user>`; browser tests and manual checks through the code repository's dev sign-in page,
`dev/ci.sh ui-open <user>`).
Name the user in the test; never invent one.
| User | Tenant | CI role and scope | Use it for |
|---|---|---|---|
| `t1-admin` | 1 | Admin, the whole tenant | The default for admin behaviour |
| `t1-scoped` | 1 | User with assigned branches | Scope: sees only those branches' devices and locations |
| `t1-enterprise` | 1 | User with enterprise access | A user who sees the whole tenant |
| `t1-sp` | 1 | Service provider with two device models | Service-provider pages; no inventory |
| `t1-sp-none` | 1 | Service provider with no models | A provider who sees nothing |
| `t1-norole` | 1 | No CI role | Refused with 403 `no_ci_role` |
| `t2-admin` (and the other `t2-` users) | 2 | As above | Tenant isolation: tenant 1's token never reaches tenant 2 |
Expected figures (device counts, current cash, scope sizes) come from `dev/seed/sets.json` in the code repository,
which the seed check verifies; quote them from there, not from a page.
| Set | Tenants | Use it for |
|---|---|---|
| `small` | 1, 2 | Daily development; integration tests |
| `quick` | 1, 2 | Fast end-to-end API tests in the merge request lane (the users of `small`, 14 days) |
| `roles` | users of 1, 2 | Access and scoping tests |
| `offboard` | 4 | Tenancy: offboarding and re-onboarding |
| `large` | 3 | Page timings |
**Feature data.** A test makes the data its criterion needs on top of a seeded set (in the test, restoring what it
changes), with a case on each side of the rule's threshold; there is no shared scenario set. Expected values are worked
out by hand from the architecture's rule and written in the test.
**Time.** The seed's reference date is 2026-10-26. Tests that depend on time fix it: services through the controlled
clock, the database through the session timestamp, as the seed's clock does. A test never reads the real time.
**Email.** Outgoing email is captured by Mailpit; a test asserts on the captured message, never on a real mailbox.
The source stand-ins (`source-shapes.md`; `dev/ci.sh sources`) are filled by simulators that write invented clients'
data and a **manifest**: each behaviour, the rows that carry it, and the outcome ingestion must produce (read, a staging
effect, or a quarantine reason code of §5.1).
| Source | Simulator | Manifest | Behaviours (examples) |
|---|---|---|---|
| iQ (Mongo and Kafka) | `dev/sim/iq` | `build/sim/iq-manifest.json` | unknown client, rows changed after insert, resend, several start inventories, device delete and rename, client rename, end-of-day cut-off, unknown zone, unknown and non-cash aliases, bad XML, a coin value that is no coin, negative amount, unlinked coin, unknown message type |
| Cash Optimizer and EJ (SQL Server) | `dev/sim/co` | `build/sim/co-load.json`, `co-advance.json` | approvals that change rows, rejected load, EJ auto-load, emergency request then purge, residual and negative amounts, PreForecast MERGE, archive into history, terminal rename, hopper change, EJ mover, free-text EJ types, check deposits, business date |
An ingestion spec names the behaviour (by its manifest name) for each criterion and the outcome it expects; the test
asserts the manifest's expected outcome. A behaviour the simulators do not produce yet is added to `source-shapes.md`
first. The contract tests (§5.4's four cases: present, missing, retyped, new field) guard the simulators against drift.
Screens are built against the unit level first (§2). To see a screen against the real API and seeded data, the code
repository's frontend mode serves the bundle from the developer's checkout (`dev/ci.sh frontend-watch`,
`CI_FRONTEND_DEV=1 dev/ci.sh app`, `dev/README.md` "Frontend development"). A UI spec's states table (loading, empty,
error, permission) maps to frontend unit tests; its permission rows to the seeded users of §3.
- It does not invent users or tenants: it names seeded ones, and makes the devices and amounts its criterion needs in its own test.
- It does not describe manual steps where an automated level exists; manual checks are for what no level covers, and
  say why.
- It does not use production, bank or personal data anywhere, including screenshots and logs.
````

## 27. 1492375953:cash-intelligence-golden-repo/cash-intelligence/data/device-health.md #0

Score: 1.000

````text
---
id: DATA-KIN-CI-005
title: Cash Intelligence architecture — 8. Device health (BAP-21, BAP-85)
artifact_type: data-architecture
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-JIRA-BAP-001"
last_updated: 2026-11-22
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
```sql
health.downtime_episode    (episode_id BIGINT PK, tenant_id, device_id,
                            source_system, source_instance_id, source_pk VARCHAR(64),
                            started_at DATETIME(3), ended_at DATETIME(3) NULL,
                            ended_by VARCHAR(16) NULL,                 -- source | source_delete | stale
                            initial_error_code_id INT NULL,
                            source_down_minutes INT NULL,              -- Link downlength (reconciliation only)
                            acknowledged_service_record_id BIGINT NULL,-- set by a 'device_down' service record
                            UNIQUE (source_instance_id, source_pk))
                            -- index (tenant_id, ended_at, device_id): ended_at IS NULL = currently down
health.device_error_event  (tenant_id, device_id, occurred_at DATETIME(3), business_date,
                            error_code_id INT, severity TINYINT,
                            downtime_minutes INT NULL,                 -- derived from the matching episode, else NULL
                            source_system, source_pk VARCHAR(64),
                            PRIMARY KEY (tenant_id, device_id, business_date, occurred_at, source_pk))
health.device_status_current (tenant_id, device_id PK, status, status_since,
                            open_downtime_episode_id NULL, last_error_at NULL, as_of,
                            valid_from, valid_to)
```

- **Downtime minutes and uptime %** clip episodes to `ref.location_hours` in branch time (iQ's rule). This makes
  uptime stricter than a wall-clock formula; whether the 97% cutoff assumes wall-clock uptime is open (§16 Q19). Where
  the branch hours are unknown (unparsable source), downtime and open minutes are NULL and uptime shows "n/a".
  The service computes each branch-day's hours window in the branch's zone with java.time and binds it to SQL in
  UTC (§15 Timestamps).
- A Link downtime row **deleted while open**: S4 sends the delete, and iQ saves it as a close with `downend` set to
  iQ's own processing time and `downlength` computed from it (`S4TableConverterDowntimeHandler`). The row then looks
  like a real close but its end time is approximate. ci-ingest detects it (a row that was open in staging closes with
  the delete-only payload pattern, or with `downend` within seconds of iQ's write time) and records
  `ended_by = 'source_delete'` with the end time flagged approximate; the iQ team should confirm a reliable marker
  (§16 Q3). As a backstop, an episode still open is closed as `ended_by = 'stale'` when the device has recorded
  journal activity after the episode started and iQ shows no open episode for it at the next reference sync; until
  then it is shown as open with a data-quality flag. Deletes of already-closed rows come from Link's purge and are
  ignored.
- **Needs attention now** = open episodes with no `acknowledged_service_record_id`, longer than
  `downtime_threshold_minutes`. Logging a *device down* service record acknowledges the open episode, removing the
  device from the list (BAP-77).
- Per-occurrence downtime (Error Details, BAP-89) is not on the journal; it is derived by matching the episode whose
  `initial_error_code` and start time match the error, else NULL.
- **ATM health** is R2. CO's `TermFaultDetails` (the only CO table with a rowversion) maps onto the same tables.
````

## 28. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/glossary.md #0

Score: 1.000

````text
---
id: BUS-KIN-CI-004
title: Glossary
artifact_type: glossary
status: draft
content_state: derived
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
last_updated: 2026-10-28
review_due: TBC
---
**Derived.** Each entry records how the term is used in `SRC-CONF-CIR-001`. Where the source does not define a term, the entry says so rather than supplying a definition.
| Term | Usage in source |
|---|---|
| ATM | A device type with cash inventory, a bill acceptor, replenish orders and optional replenish schedule. Not expanded in source. |
| TCR | A device type with notes moved, uptime/downtime, errors, left/right/access usage. Not expanded in source. |
| TCD | Appears in page titles "TCR/TCD Maintenance Status", "TCR/TCD Usage and Health" and filename "TCR-TCD Usage Report". Not defined (OQ-003). |
| Coin Dispenser | A device linked to a TCR; never shown standalone; merged into linked TCR totals; TCR label suffixed "(+ coins)". |
| Region / Branch / Branch/Site / Device | The three-level drill-down hierarchy. "Branch" and "Branch/Site" are used interchangeably. |
| EOD | End-of-day (cash total / balance). |
| SOD | Start of Day (cash amount), compared with Dispensed in Overstock Analysis. |
| Notes moved | A TCR counter used for the preventative-maintenance threshold (default 400,000). |
| Downtime | Time a TCR has been down; threshold default 240 minutes. |
| Scheduled / Unscheduled order | An ATM replenish order is scheduled if the schedule is daily or the order's weekday matches the schedule's day; otherwise unscheduled. No schedule → all orders unscheduled. |
| Flagged | A device/branch/ATM that meets a page's threshold rule (see `business-rules.md`). |
| Overstocked | A device whose effective average discrepancy exceeds the configurable threshold while having exceeded SOD fewer than the dispense-exceeds count. |
| Acceptable discrepancy | A per-device dollar amount subtracted from average discrepancy before overstock comparison. |
| Vault / Vault minimum / Vault total | Branch cash vault; minimum set by Vault Minimum Rules; total entered by the user in recommendations. |
| Predicted usage | Usage forecast over a period used in order recommendations. Method not stated (OQ-009). |
| Days until empty / Days until full | Projections used for ATM/TCR cash level and bill acceptor status. Method not stated (OQ-009). |
| Low-share device | A device below the branch average share of branch cash. |
| Cash share spread / discrepancy | Spread of average inventory share across a branch's non-scheduled devices. |
| Quadrant (TCR Usage Health) | Health (uptime ≥ 97%) × utilisation (transactions ≥ median) grouping. |
| Imbalanced | A TCR whose left/right usage differ by more than 30. |
| Proactive service | Health category for TCRs meeting an error-frequency rule in the last 7 days. |
| Needs attention now / Needs preventative maintenance | Health categories for downtime and notes-moved thresholds respectively. |
| Service record | A logged maintenance entry (type, date, technician, notes, file) that clears a flag. |
| Host system | The system that provides a Service Provider's serviced device models. Not identified (OQ-002). |
| My institution navigation | The navigation group containing the analytics pages. |
| Admin section | Navigation area containing Settings; Admin role only. |
| Enterprise access | Profile condition showing "All branches / sites". Not defined (OQ-007). |
| Client | Placeholder in the audit-report title "{Client} End of Day Totals Report". |
| Meridian Bank | Name appearing in four CSV export filenames. Whether it is a placeholder is not stated (OQ-001). |
````

## 29. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/requirements-index.md #0

Score: 1.000

````text
---
id: REQ-CI-INDEX
title: Requirements Index
artifact_type: requirement-index
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"   # the index is derived: the source page has no index section
last_updated: 2026-10-28
review_due: TBC
---
This index lists every requirement row captured from `SRC-CONF-CIR-001` and the file in this folder that holds its user story and acceptance criteria. Total: **84 requirement rows** across 13 functional areas.
Read the per-area files for full detail; this index is for navigation and traceability only.
| ID | Area | Requirement (as named in source) | File |
|---|---|---|---|
| `REQ-CI-ROLE-001` | Roles & Access Control | Roles - Admin Access | `req-roles-and-access-control.md` |
| `REQ-CI-ROLE-002` | Roles & Access Control | Roles - User Access | `req-roles-and-access-control.md` |
| `REQ-CI-ROLE-003` | Roles & Access Control | Roles - Service Provider Access | `req-roles-and-access-control.md` |
| `REQ-CI-ROLE-004` | Roles & Access Control | Roles - Service Provider Device Model Scoping | `req-roles-and-access-control.md` |
| `REQ-CI-DASH-001` | Dashboard | Dashboard - View Summary Layout | `req-dashboard.md` |
| `REQ-CI-DASH-002` | Dashboard | Dashboard - Navigate to Detail Pages | `req-dashboard.md` |
| `REQ-CI-DASH-003` | Dashboard | Dashboard - Current Inventory Widget | `req-dashboard.md` |
| `REQ-CI-DASH-004` | Dashboard | Dashboard - Historical EOD Widget | `req-dashboard.md` |
| `REQ-CI-DASH-005` | Dashboard | Dashboard - ATM Cash Replenish History Widget | `req-dashboard.md` |
| `REQ-CI-DASH-006` | Dashboard | Dashboard - Cash Order Management Widget | `req-dashboard.md` |
| `REQ-CI-DASH-007` | Dashboard | Dashboard - Overstock Analysis Widget | `req-dashboard.md` |
| `REQ-CI-DASH-008` | Dashboard | Dashboard - TCR Device Health Widget | `req-dashboard.md` |
| `REQ-CI-DASH-009` | Dashboard | Dashboard - Device Usage Widget | `req-dashboard.md` |
| `REQ-CI-CDI-001` | Current Device Inventory | Current Device Inventory - View Summary Cards | `req-current-device-inventory.md` |
| `REQ-CI-CDI-002` | Current Device Inventory | Current Device Inventory - Drill-Down Navigation | `req-current-device-inventory.md` |
| `REQ-CI-CDI-003` | Current Device Inventory | Current Device Inventory - Denomination Breakdown Chart | `req-current-device-inventory.md` |
| `REQ-CI-CDI-004` | Current Device Inventory | Current Device Inventory - Denomination Tooltip | `req-current-device-inventory.md` |
| `REQ-CI-CDI-005` | Current Device Inventory | Current Device Inventory - Filter by Device Type | `req-current-device-inventory.md` |
| `REQ-CI-CDI-006` | Current Device Inventory | Current Device Inventory - Search | `req-current-device-inventory.md` |
| `REQ-CI-CDI-007` | Current Device Inventory | Current Device Inventory - TCR Coin Dispenser Aggregation | `req-current-device-inventory.md` |
| `REQ-CI-HEOD-001` | Historic EOD Inventory | Historic EOD Inventory - View EOD Trend Chart | `req-historic-eod-inventory.md` |
| `REQ-CI-HEOD-002` | Historic EOD Inventory | Historic EOD Inventory - Drill-Down Navigation | `req-historic-eod-inventory.md` |
| `REQ-CI-HEOD-003` | Historic EOD Inventory | Historic EOD Inventory - Select Date Range | `req-historic-eod-inventory.md` |
| `REQ-CI-HEOD-004` | Historic EOD Inventory | Historic EOD Inventory - Filter by Device Type | `req-historic-eod-inventory.md` |
| `REQ-CI-HEOD-005` | Historic EOD Inventory | Historic EOD Inventory - Denomination Breakdown Table | `req-historic-eod-inventory.md` |
| `REQ-CI-HEOD-006` | Historic EOD Inventory | Historic EOD Inventory - Export to CSV | `req-historic-eod-inventory.md` |
| `REQ-CI-HEOD-007` | Historic EOD Inventory | Historic EOD Inventory - Download Audit Report | `req-historic-eod-inventory.md` |
| `REQ-CI-HEOD-008` | Historic EOD Inventory | Historic EOD Inventory - TCR Coin Dispenser Merging | `req-historic-eod-inventory.md` |
| `REQ-CI-ARH-001` | ATM Cash Replenish History | ATM Cash Replenish History - Drill-Down Navigation | `req-atm-cash-replenish-history.md` |
| `REQ-CI-ARH-002` | ATM Cash Replenish History | ATM Cash Replenish History - Select Date Range | `req-atm-cash-replenish-history.md` |
| `REQ-CI-ARH-003` | ATM Cash Replenish History | ATM Cash Replenish History - Summary Cards | `req-atm-cash-replenish-history.md` |
| `REQ-CI-ARH-004` | ATM Cash Replenish History | ATM Cash Replenish History - Replenishment vs Cash Order Chart | `req-atm-cash-replenish-history.md` |
| `REQ-CI-ARH-005` | ATM Cash Replenish History | ATM Cash Replenish History - Flagged ATMs Table | `req-atm-cash-replenish-history.md` |
| `REQ-CI-ARH-006` | ATM Cash Replenish History | ATM Cash Replenish History - Sort Flagged Table | `req-atm-cash-replenish-history.md` |
| `REQ-CI-ARH-007` | ATM Cash Replenish History | ATM Cash Replenish History - Drill from Table Row | `req-atm-cash-replenish-history.md` |
| `REQ-CI-ARH-008` | ATM Cash Replenish History | ATM Cash Replenish History - Scheduled vs Unscheduled Classification | `req-atm-cash-replenish-history.md` |
| `REQ-CI-AUSE-001` | ATM Usage | ATM Usage - Drill-Down Navigation | `req-atm-usage.md` |
| `REQ-CI-AUSE-002` | ATM Usage | ATM Usage - Date Range | `req-atm-usage.md` |
| `REQ-CI-AUSE-003` | ATM Usage | ATM Usage - Geographic Heat Map | `req-atm-usage.md` |
| `REQ-CI-AUSE-004` | ATM Usage | ATM Usage - Line Chart | `req-atm-usage.md` |
| `REQ-CI-AUSE-005` | ATM Usage | ATM Usage - Transaction Breakdown Drill-Down | `req-atm-usage.md` |
| `REQ-CI-AUSE-006` | ATM Usage | ATM Usage - Low & High Usage Devices | `req-atm-usage.md` |
| `REQ-CI-AUSE-007` | ATM Usage | ATM Usage - Export Transactions CSV | `req-atm-usage.md` |
| `REQ-CI-COM-001` | Cash Order Management | Cash Order Management - Summary Cards | `req-cash-order-management.md` |
| `REQ-CI-COM-002` | Cash Order Management | Cash Order Management - Drill-Down & Search | `req-cash-order-management.md` |
| `REQ-CI-COM-003` | Cash Order Management | Cash Order Management - ATM Cash Level Status | `req-cash-order-management.md` |
| `REQ-CI-COM-004` | Cash Order Management | Cash Order Management - Branch Cash Level Status | `req-cash-order-management.md` |
| `REQ-CI-COM-005` | Cash Order Management | Cash Order Management - ATM Bill Acceptor Status | `req-cash-order-management.md` |
| `REQ-CI-COM-006` | Cash Order Management | Cash Order Management - Generate Order Recommendation | `req-cash-order-management.md` |
| `REQ-CI-COM-007` | Cash Order Management | Cash Order Management - Order Recommendation Results | `req-cash-order-management.md` |
| `REQ-CI-COM-008` | Cash Order Management | Cash Order Management - Export Order Estimate | `req-cash-order-management.md` |
| `REQ-CI-TDH-001` | TCR Device Health | TCR Device Health - Summary Cards & Tabs | `req-tcr-device-health.md` |
| `REQ-CI-TDH-002` | TCR Device Health | TCR Device Health - Drill-Down & Search | `req-tcr-device-health.md` |
| `REQ-CI-TDH-003` | TCR Device Health | TCR Device Health - Flagged Devices Table | `req-tcr-device-health.md` |
| `REQ-CI-TDH-004` | TCR Device Health | TCR Device Health - Sort Table | `req-tcr-device-health.md` |
| `REQ-CI-TDH-005` | TCR Device Health | TCR Device Health - Log Service Record | `req-tcr-device-health.md` |
| `REQ-CI-TDH-006` | TCR Device Health | TCR Device Health - Maintenance Alerting | `req-tcr-device-health.md` |
| `REQ-CI-OSA-001` | Overstock Analysis | Overstock Analysis - Drill-Down & Filters | `req-overstock-analysis.md` |
| `REQ-CI-OSA-002` | Overstock Analysis | Overstock Analysis - Summary Metrics | `req-overstock-analysis.md` |
| `REQ-CI-OSA-003` | Overstock Analysis | Overstock Analysis - Cost of Excess Cash Rate Inputs | `req-overstock-analysis.md` |
| `REQ-CI-OSA-004` | Overstock Analysis | Overstock Analysis - SOD vs Dispensed Chart | `req-overstock-analysis.md` |
| `REQ-CI-OSA-005` | Overstock Analysis | Overstock Analysis - Flagged Devices Table | `req-overstock-analysis.md` |
| `REQ-CI-BCP-001` | Branch Cash Positioning | Branch Cash Positioning - Drill-Down & Interval | `req-branch-cash-positioning.md` |
| `REQ-CI-BCP-002` | Branch Cash Positioning | Branch Cash Positioning - Summary Metrics | `req-branch-cash-positioning.md` |
| `REQ-CI-BCP-003` | Branch Cash Positioning | Branch Cash Positioning - Flagged Branches Table | `req-branch-cash-positioning.md` |
| `REQ-CI-BCP-004` | Branch Cash Positioning | Branch Cash Positioning - Branch Flagging Logic | `req-branch-cash-positioning.md` |
| `REQ-CI-BCP-005` | Branch Cash Positioning | Branch Cash Positioning - Per-Device Cash Positioning | `req-branch-cash-positioning.md` |
| `REQ-CI-BCP-006` | Branch Cash Positioning | Branch Cash Positioning - Cash Rebalancing Recommendation | `req-branch-cash-positioning.md` |
| `REQ-CI-TUH-001` | TCR Usage Health | TCR Usage Health - Drill-Down & Date Range | `req-tcr-usage-health.md` |
| `REQ-CI-TUH-002` | TCR Usage Health | TCR Usage Health - Uptime vs Utilization Gauge | `req-tcr-usage-health.md` |
| `REQ-CI-TUH-003` | TCR Usage Health | TCR Usage Health - Quadrant Detail Table | `req-tcr-usage-health.md` |
| `REQ-CI-TUH-004` | TCR Usage Health | TCR Usage Health - Error Details Dialog | `req-tcr-usage-health.md` |
| `REQ-CI-TUH-005` | TCR Usage Health | TCR Usage Health - Export Transactions CSV | `req-tcr-usage-health.md` |
| `REQ-CI-TUH-006` | TCR Usage Health | TCR Usage Health - Export Usage Report | `req-tcr-usage-health.md` |
| `REQ-CI-SET-001` | Settings | Settings - TCR Maintenance Downtime Threshold | `req-settings.md` |
| `REQ-CI-SET-002` | Settings | Settings - Preventative Maintenance Threshold Rules | `req-settings.md` |
| `REQ-CI-SET-003` | Settings | Settings - Proactive Service Threshold Rules | `req-settings.md` |
| `REQ-CI-SET-004` | Settings | Settings - Overstock Thresholds | `req-settings.md` |
| `REQ-CI-SET-005` | Settings | Settings - Acceptable Discrepancy Rules | `req-settings.md` |
| `REQ-CI-SET-006` | Settings | Settings - Cash Order Thresholds | `req-settings.md` |
| `REQ-CI-SET-007` | Settings | Settings - Vault Minimum Rules | `req-settings.md` |
| `REQ-CI-SET-008` | Settings | Settings - ATM Replenish Order Schedules | `req-settings.md` |
| `REQ-CI-SET-009` | Settings | Settings - ATM Replenish History Thresholds | `req-settings.md` |
| `REQ-CI-PROF-001` | Profile | Profile - View Own Account Details | `req-profile.md` |
````

## 30. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/external-touchpoints.md #0

Score: 1.000

````text
---
id: ARC-KIN-CI-003
title: External Touchpoints Stated in Source
artifact_type: integration-notes
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-XR-TDD-001"
last_updated: 2026-11-03
review_due: TBC
---
**Source-backed.** This is not an integration catalog; the source names no systems, contracts, protocols or data feeds. It lists only the points where the source implies something outside the Cash Intelligence UI.
| Touchpoint | What the source says | Requirement | Gap |
|---|---|---|---|
| Host system | Provides a Service Provider's serviced device models. | `REQ-CI-ROLE-004` | System not identified (OQ-002) |
| Sign-in identity | The current user is looked up by their signed-in email (case-insensitive). | `REQ-CI-PROF-001` | Authentication mechanism not stated |
| Email alerting | Kinective-branded maintenance alert emails sent to rule recipients (who need not be existing users) on first breach and on a cadence; checker runs on page load and every 4 hours. | `REQ-CI-TDH-006`, `REQ-CI-SET-002` | Delivery mechanism not stated (OQ-010) |
| Geographic map | A geographic heat map with circle markers per branch and auto-fit bounds. | `REQ-CI-AUSE-003` | Map provider and branch geocoordinates source not stated |
| File upload | Service record dialog accepts pdf, doc, docx, jpg, png. | `REQ-CI-TDH-005` | Storage not stated |
| CSV / print exports | Six exports (see `export-and-report-specifications.md`). | various | — |
| Device, transaction, order and error data | Inventory, EOD/SOD, deposits/dispenses, replenish orders, TCR errors with severity/code, uptime — all assumed to arrive from somewhere. | whole source | Data sources not stated (OQ-006) |
*Approved design* (DEC-006), not source-backed: how the architecture serves each touchpoint above. The gaps stay open until
their owners accept the proposals (see the open-questions register).
| Touchpoint | Design | Still open | Where |
|---|---|---|---|
| Host system | KBOP shell hosts CI as a React micro-frontend; Auth0 tokens issued through KBOP | Serviced device models (Q2) | `products/cash-intelligence/architecture/identity-and-access.md` |
| Sign-in identity | The user is identified from the token's claims; email lookup is case-insensitive by collation | Contract 16 claim timeline (Q1) | `products/cash-intelligence/architecture/identity-and-access.md` |
| Email alerting | Breach state and an alert outbox in CI's database; CI's `jobs` service sends after commit and reminds until resolved; a sweep re-evaluates every 4 hours | Email sender (Q13, Q35b); alert time zone (Q42) | `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` |
| Geographic map | Branch coordinates from Cash Optimizer terminals, else geocoded from the address, else entered by an Admin | Geocoding service | `products/cash-intelligence/data/reference-data.md` |
| File upload | Service-record files in the tenant's own object-storage bucket, malware-scanned; the database holds metadata only | — | `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` |
| Device, transaction, order and error data | TCR data from Link/S4 through iQ; ATM data from Cash Optimizer through a bank-side connector; every feed run reconciled against its source | iQ feed agreement (Q3); ATM transaction counts (Q4) | `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md`, `products/cash-intelligence/integrations/freshness-options.md` |
````

## 31. 1492375953:cash-intelligence-golden-repo/global/00-control-plane/artifact-status-model.md #0

Score: 1.000

````text
---
id: GR-GOV-002
title: Artifact Status Model
artifact_type: governance-model
status: draft
content_state: derived
owner_role: Golden Repo Administrator
source_of_truth: golden-repo
source_refs:
  - "SRC-ASTRA-IMPL-001 §6, §11"
last_updated: 2026-10-28
review_due: TBC
---
| Status | Meaning |
|---|---|
| `draft` | Written from source; not yet reviewed by an accountable owner. Default for all v0.1 content. |
| `proposed` | Reviewed by author; awaiting owner approval. |
| `approved` | Approved by the named owner role; may be selected as active Astra context. |
| `deprecated` | Superseded; must be removed from active Astra selections and moved to an archive folder. |
Status is recorded in front matter and is a convention only; Astra does not validate it (`SRC-ASTRA-IMPL-001` §14). Label drafts, deprecated material and examples in the document body as well, because Astra retrieves content, not metadata.
````

## 32. 1492375953:cash-intelligence-golden-repo/cash-intelligence/architecture/deployment-and-scaling.md #0

Score: 1.000

````text
---
id: ARC-KIN-CI-106
title: Cash Intelligence architecture — 14.2 Deployment and scaling
artifact_type: architecture
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-XR-TDD-001"
last_updated: 2026-11-21
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
Every CI unit in EKS is stateless: it keeps no data between requests, any replica can serve any tenant, and a replica
that dies loses nothing. Shared state lives in the tenant databases and `ci_catalog`, and coordination uses only
MySQL (row locks, `SKIP LOCKED` queues and leases), so CI adds no infrastructure to the platform. Each unit has its
own credential per tenant (TDD:399), with grants on that tenant's database only: granted to the credential or to a
role per tenant and unit, never through a role shared by several tenant databases, which would let one tenant's
credential read another's. The DDL creates those roles per tenant database (`<database>__api`, `__jobs`, `__ingest`,
`__maint`; a role name has at most 32 characters, so a tenant database name has at most 24). No tenant credential has any grant on `ci_catalog`. Each unit has one more credential, for
`ci_catalog` only, shared by all tenants because the catalogue holds no tenant data: `api` reads the tenant
directory, routing keys and provider grants, reads and bumps `change_signal`, and inserts `security_event`; `jobs`
reads `tenant`, reads and bumps `change_signal`, and claims and renews `job_lease`; ci-ingest uses the ingest control
store and the id allocators and bumps `change_signal`; the freshness alarm reads run headers and checkpoints (an
`ingest` grant); the maintenance unit runs the offboarding steps on the catalogue (status, legal hold, removal). Offboarding revokes the tenant's credentials, not these
shared ones, which can no longer reach the dropped database.
| Unit | Runs | Scales on | How replicas share the work |
|---|---|---|---|
| **ci-ingest** | EKS Deployment, 2+ replicas | Kafka consumer lag; overdue feed leases | Kafka feeds: the consumer group assigns partitions. Mongo-poll and CO window feeds: one `feed_lease` per feed. CO batches arrive through the Ingress Gateway, are load-balanced across replicas, and are idempotent by source key |
| **ci-service `api`** | EKS Deployment, 2+ replicas | Request rate, CPU | Any replica serves any request; scope is a bind parameter (§11). Page reads may go to a read replica |
| **ci-service `jobs`** | EKS Deployment, 2+ replicas, no inbound route | Queue depth (`work_queue`, `alert_dispatch`); overdue job leases | Queue rows are claimed with `SKIP LOCKED`; each scheduled job runs per tenant under a `job_lease`, so a nightly job spreads across replicas and never runs twice |
| **maintenance** | Kubernetes CronJob | — (one run at a time) | Partition create and drop under the maintenance account (§13); CI's own Flyway job for `ci_catalog` (§14.1) |
| **CO connector** | At the bank, one per CO installation | Does not need to | One extract at a time per installation; a missed hour is covered by the next window (§4) |
| **CI micro-frontend** | Web-component bundle served by ci-service `api` under `/mfe/ci/` (the template's server library sets the cache headers), mounted by the KBOP shell. | With `api` | — |
| **Tenant databases** | Managed MySQL clusters | Add clusters | A cap on tenants per cluster, set by load test (§14.1 scale limits); one tenant is one primary |
**Leases.** `ingest.feed_lease` and `ci_catalog.job_lease` are claimed with
`UPDATE … SET owner = ?, lease_until = now + 60 s, epoch = epoch + 1 WHERE … AND (lease_until IS NULL OR lease_until < now)`,
and renewed every 20 s while the work runs with `UPDATE … SET lease_until = now + 60 s WHERE … AND owner = ? AND epoch = ?`;
a renewal that changes no row means the lease was lost, and the replica stops that work at once. A replica that stops
renewing loses the lease within a minute and another replica takes over. The **epoch fences a stale owner**: a feed run advances its checkpoint, and a job records success,
only in a transaction that confirms `epoch` still equals the one it claimed, so a replica that paused (GC, network)
and resumes after losing its lease cannot move a checkpoint backwards. The fenced advance is one transaction: lock
the lease row (`SELECT … FOR SHARE`), confirm `owner`, `epoch` and `lease_until > now`, then write the checkpoint (or
the job's success). A takeover's claim waits for that lock, so an expired but not yet re-claimed lease cannot
interleave with it. Kafka feeds have no lease: a consumer writes a partition's checkpoint only while the partition
is assigned to it, after the batch's tenant writes have committed (§5.2 "At least once"), and stops in the revoke
callback before the rebalance completes;
the advance is monotonic, so a late write from a revoked owner cannot move a checkpoint backwards. For Kafka,
`last_version` holds the offset as a decimal string, compared numerically: `UPDATE … SET last_version = ? WHERE … AND
(last_version IS NULL OR CAST(last_version AS UNSIGNED) < ?)`; a new partition's row starts with `last_version` NULL
(nothing read yet), so the first write always succeeds. The checkpoint tests cover 9 → 10, 10 → 9 and the first write. The fence is enforced in the services' code, not by grants (ci-ingest may update
`ingest.feed_checkpoint` directly), so the fenced advance lives in one repository method with its own test. Everything a feed or job writes is idempotent
(P6), so the worst case of a lost lease is repeated work, never wrong data. A replica releases its leases on
shutdown with the same owner-and-epoch condition (`SET owner = NULL, lease_until = NULL`), so a rolling deploy hands work over at once. `job_lease.next_due_at` is computed like reminders: the first
occurrence after now, so a job missed during an outage runs once on recovery, not once per missed slot. Leases live
in `ci_catalog`, so scheduled jobs and lease-based feeds pause while it is unreachable and resume on recovery; Kafka
feeds and queue workers carry on.
**Per-device serialization.** Fact recompute, the rule evaluator and the reminder job all lock the device's
`ref.device` row first (§10.3), and rollups lock the location's rollup rows first (§10.3). These are database locks,
so they hold across replicas and across units.
**Change signal.** A commit that other replicas must react to bumps the tenant's `ci_catalog.change_signal.seq` after
it commits: a feed run, a service record, a configuration change, a new `alert_dispatch` row. Every `api` and `jobs`
replica polls the table every 2 seconds (one indexed read of a few hundred rows). When a tenant's `seq` has moved:
- `api` replicas with open live-update sessions for that tenant read the devices touched since the last `seq` (from
  `ingest.run` and `ops.work_queue`) and notify the sessions whose scope contains one (§4, real-time behaviour);
- `jobs` replicas wake the alert sender for that tenant;
- row 0 invalidates the `ci_catalog` cache.
The signal carries no data and is only a hint: the page re-reads through its scoped queries, the alert sender's
one-minute poll and the cache TTL remain the backstops, so a missed bump delays a change by seconds and never loses
it. The added latency is at most the poll interval. Live updates use server-sent events; a page reconnecting to
another replica re-reads its data. If Crossroads offers a platform pub/sub, the signal moves there without a schema
change (§16 Q44).
**Connections.** Connections grow with replicas × tenants × pool size. Pools have no minimum and evict idle tenants
(§14.1). Each iQ client is its own feed, so feed leases also spread tenants across ci-ingest replicas; the Kafka feed
does not, because one topic carries every client. The hard limit is the connection layer Crossroads chooses (§16
Q36).
**Limits horizontal scaling does not remove.** One tenant is bounded by one MySQL primary (comfortable at the
measured volumes, §14); objects per cluster cap tenants per cluster (§14.1); the CO feed is bounded by CO, not CI
(§4). The load test before go-live sets the tenants-per-cluster cap and the replica counts.
````

## 33. 1492375953:cash-intelligence-golden-repo/cash-intelligence/architecture/crossroads-platform-fit.md #0

Score: 1.000

````text
---
id: ARC-KIN-CI-107
title: Cash Intelligence on Crossroads — platform fit (R1)
artifact_type: architecture
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-JIRA-BAP-001"
  - "SRC-XR-TDD-001"
  - "SRC-CI-RES-001"
last_updated: 2026-11-05
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
>
> **Legal review required.** This file covers staff personal data and Legal approval of anonymized benchmarks and email wording (*Personal data*, *What CI must not do*). These touch compliance: Kinective's Legal team must review them before they are relied upon or selected as Astra context.
Outcome of the 2026-11-02 design review that tested the Crossroads Foundation design with Cash Intelligence (CI) as a real ABS. Pinned to `SRC-XR-TDD-001` (TDD v0.5, commit 8c55357). The platform rules any ABS must follow are in `global/03-engineering-architecture/crossroads-abs-obligations.md`; this file records how CI applies them. Where this file and the topic files differ, the topic files win. `Fn` marks a finding raised with the Crossroads team (recorded in `SRC-CI-RES-001`, `research/39` §11); each maps to an open question in §16.
| Decision | Value |
|---|---|
| Database | **MySQL 8, decided.** Portable 8.0.36+/8.4 features only, nothing specific to Aurora or HeatWave |
| Hosting | Services on AWS EKS, namespace `ci` (TDD:387–388). Database hosting is **open**: AWS (RDS or Aurora MySQL 3) or Oracle Cloud (MySQL HeatWave). Crossroads lists it as open too (TDD:405, R-36 at TDD:1180), and notes that Oracle Cloud puts a cross-cloud hop between services and databases (finding F8) |
| Tenancy | One database and one S3 bucket per tenant (D-22, TDD:394–405), treated as decided. No pooled placement |
| Naming | Logical areas (`ref`, `cash`, `cfg`, `ops`, …) are written `area.table` in documents and implemented as **table-name prefixes** in the one database per tenant (`ops_breach`). In MySQL a schema is a database, so real schemas would mean several databases per tenant |
| Language | Kotlin on JDK 25 with Ktor (D-21, TDD:371–392). CI is greenfield. The micro-frontend template's JDK 17 is incidental (its author, 2026-11-19); CI stays on JDK 25 |
| Frontend | A **React** child micro-frontend of the KBOP shell on the React library of the Prism 2.0 design system, `@kinective/prism-react` (DEC-017): the template's vendored Prism copy until a published release supports React 19, has the rail-panel Sidebar and Crossroads' web half is written against it, then release-pinned packages from JFrog (DEC-023) (D-23, TDD:378), built from the Crossroads ABS micro-frontend template (SRC-XR-MFE-001): a web component served by ci-service's `api` unit through `crcommons-mfe-server`; the published 3.0.0 declares React 18 and Crossroads' web half is written against the vendored copy's API (DEC-023, §16 Q60). |
| Breach lifecycle | **Stays in CI.** No Orkes journey in R1 (see *Breach lifecycle in CI*) |
| Used | How |
|---|---|
| Runtime and stack | EKS namespace `ci`, Kotlin/Ktor, OpenAPI 3.2, React MFE |
| Identity and host | Auth0 tokens issued through the KBOP shell. Contract 16 (`institutionId`, `roles[]`, `licences[]`, scope attributes, TDD:529) is the target; until it arrives CI validates KBOP's own claims and resolves the tenant from KBOP `entity_id` (§11) |
| Product configuration | Platform Config Service (Contract 9; see *Configuration*), through CI's configuration interface whose real adapter is the Crossroads services SDK (DEC-022; whether that is the TDD's Foundations SDK is §16 Q62) |
| Tenancy and storage | Per-tenant database, bucket and credential; platform-owned provisioning and Flyway fleet runner (TDD:394–405) |
| Isolation test | Run against CI's BFF before go-live (Contract 13; Step 11, TDD:970) |
**Not used in R1:** Orkes journeys and schedules, the Data Triage service, platform event topics and the Platform
Gateway. CI has no workers. Whether such an ABS passes the go-live gates is finding F2.
| Deployable | Runs | What it does | Database access |
|---|---|---|---|
| **ci-ingest** | EKS, continuous | Reads iQ and receives Cash Optimizer extracts; writes current state and history into each tenant's database; reconciles; runs the rule evaluator on each change | Direct, per tenant |
| **ci-service** | EKS, two deployment units: `api` and `jobs`, each with its own credential | The BFF: pages, exports, service records, assignments, forecasts and order recommendations. The `jobs` unit runs CI's **scheduler**: nightly closing snapshot, forecast load, reconciliation sweep, reminders, housekeeping; and sends alert email | Direct, per tenant |
| **CO connector** | At the bank, next to Cash Optimizer; owned and built by CI | Windowed read-only extract of CO and EJ; sends batches to ci-ingest through the Crossroads Ingress Gateway, the only public ingress (D-19, TDD:863); ci-ingest binds the tenant from the forwarded token (F10) | Source only |
| CI micro-frontend | KBOP shell | Pages | Through ci-service; the browser route from the KBOP shell is open (Q48) |
Every EKS unit runs as stateless replicas; feeds and scheduled jobs are shared out by leases in `ci_catalog`, and a
polled change signal carries live updates between replicas, so CI adds no infrastructure (§14.2,
Q44). Partition maintenance runs as its own CronJob under the maintenance account.
| Source | Path into CI | Freshness |
|---|---|---|
| **TCR data (Link/S4)** | Link → S4DataSync (at the bank) → **iQ**, shared multi-tenant on Kinective AWS (research/30:161). ci-ingest reads iQ's Kafka `s4-sync-table` (needs the iQ team's agreement) or its Mongo copies | Near real time with Kafka; 5–15 min with Mongo |
| **Reference tables iQ lacks** (`cfm_conf_cluster`, `cfm_conf_peripheral_device`, `cfm_error_code`) | Ask the Link/S4 team for change tracking and S4DataSync senders, and the iQ team to store them. Until a bank has upgraded, a **CSV** | Slow-changing |
| **ATM data (Cash Optimizer)** | The CO connector | Last approved EOD; EJ activity hourly at best |
- Link/S4 is not read directly.
- Reading iQ's Kafka is a **source connector**, not a use of Crossroads topics. The "no raw Kafka client" rule
  (TDD:415) governs Crossroads platform topics (ruling in research/39a, V3).
- The `cfm_conf_cluster` sync must send safe columns only. It has credential-like columns: `shared_token`,
  `cluster_public_key`, `os_upgrade_hub_password`, `repair_token` (research/10:58). Raise the `cfm_email_setting`
  defect at the same time (research/10:258).
- Product must give a freshness number for TCRs. ATM pages show an "as of" label with the EOD time.
- No cash data goes onto Crossroads. The TDD itself says to publish state changes, not aggregates (TDD:1161), and
  that Crossroads is not a data pipeline (TDD:912).
**A breach** is a device breaking one of the bank's TCR maintenance rules: notes moved since the last service over a
threshold (*preventative*), or N errors at or above a severity in a window (*proactive*). It opens when the device
first breaks the rule, alerts, reminds on the rule's cadence, and closes when a service record is logged or the
condition clears. A later breach is a new breach (research/00:374–387). Device-down episodes do not alert in R1.
**Why not an Orkes journey** (decision of 2026-11-02, on merit):
- The requirement is three states over CI's own data. Durable state, timers, idempotent reminders, retries and
  multi-instance safety are a few tables and a scheduled job.
- On Crossroads the same reminder would pass through an Orkes schedule, a child run per tenant, a WAIT, a SWITCH, a
  worker task and the gateway into ci-service. Workers have no database access, so all of that is relay.
- Orkes is priced per task execution, and the TDD warns against polling loops in journeys (TDD:894). A
  remind-until-resolved journey sits close to that.
- What Orkes adds that CI lacks (a shared work surface, approvals, cross-system compensation) is not in the R1
  requirements. Acknowledge and assign appear only in the TDD fit table (TDD:1020–1028).
**Shape** (detail in §10.3):
- The rule evaluator is the only writer of breach state. It is shared by ci-ingest and ci-service, triggered by feed
  runs, service records, and rule, assignment or configuration changes, and serialized per device by locking the
  device's state rows.
- `ops.device_rule_state` holds the counter, baseline and open breach. `ops.breach` is the history; its outcome is
  `serviced`, `recovered` or `rule_changed`. There is no expiry: reminders continue until the breach is resolved
  (requirement).
- `ops.alert_dispatch` is an outbox with a unique key on (breach, alert number), written in the state-change
  transaction and sent after commit with retries.
- Reminders run hourly in ci-service's scheduler: "due and not yet sent" in the alert's local time zone, claimed
  with `SELECT … FOR UPDATE SKIP LOCKED` after locking the device. A sweep every 4 hours re-evaluates every assigned
  device (requirement).
**Crossroads rules this must respect:** "Keep run state anywhere but Conductor and the registry; ABS tables hold
domain data, not orchestration state" (TDD:991). CI's position is that with no run there is no run state, so breach
state is domain data. That needs a ruling (F2).
**Extension path:** if breaches join the shared work surface (acknowledge, assign, escalate), the evaluator publishes
`ci.breach.opened` / `ci.breach.resolved` through CI's own interface whose real adapter is the Crossroads services SDK (DEC-022; whether that is the TDD's Foundations SDK is §16 Q62), and a journey keyed `device + rule` raises the
work item and takes over reminders. `ops.breach` keeps the domain history. That path needs a work-item withdraw
transition (F4). To keep it cheap: one writer, a stable breach id, and outcome codes that `abs_state.outcome` can
carry.
| Where | What |
|---|---|
| **Platform Config Service** (CI's schema `product.v1.json`, Contract 9, TDD:472–478) | Rule thresholds and cadences, reminder time, EOD time, overstock defaults, freshness tier, and the required `version`, `inferenceGateField`, `autonomyLevel` (`off`) and numeric ranges |
| **CI's database** | Rule identity, device assignments, **alert recipients** and replenish schedules |
- The platform store is PII-free (TDD:478), so recipient email addresses cannot go there. Assignments are device-level
  data that changes when devices move. This contradicts "configuration is no longer held in any ABS domain store"
  (TDD:478); finding F5.
- Every schema also needs a `preview` mode with a CI-supplied sample evaluator (TDD:476). Where the evaluator runs is
  open (F11). Activation approval is the ABS's choice (TDD:922): **none in R1**; an Admin's activation takes effect
  at once. ci-service checks the Admin role before every Config Client write and passes the user as the actor.
- ci-ingest and ci-service read configuration through the Config Client and re-evaluate on the change notification
  (TDD:417, 477).
- Provisioning and the Flyway fleet runner are platform-owned. Every change is expand-then-contract; code runs against
  schema N and N−1.
- **Connections:** ci-ingest and ci-service connect to every tenant's database. Use whichever layer Crossroads picks for
  R-34 (TDD:1178). Never depend on connection or session state.
- **User scope** (branches, device models) is a filter applied in CI's queries from the user's identity. The database
  separates tenants.
- **Routing iQ data:** iQ is one shared feed keyed by client name. ci-ingest maps each row to the tenant and its
  database:
  - map on an immutable client id if iQ has one;
  - hold rows from unknown clients; never use a default database;
  - test that rows from two clients land only in their own databases;
  - keep the mapping between `institutionId`, KBOP `entity_id` and the iQ client in one place.
- A cash-managing processor that serves several banks must be modelled as an institution, not a partner. Confirm with
  Crossroads (§16 Q34).
- CI holds **staff** personal data in its own database and S3: alert recipient addresses, technician names and
  service notes, uploaded service files, user records.
- CI holds no bank-customer data.
- CI publishes nothing to Crossroads in R1. If breach events are published later, they carry device, rule and codes
  only, with every string flagged `x-pii: false` (Contract 17, TDD:534–543).
- The alert email is where staff data leaves Kinective. Sending it from ci-service is pending F3. The email is
  Kinective-branded; CMP-3 (TDD:101) requires Legal review of customer-facing wording produced by a workflow. The alert
  goes to bank staff, not customers, but have Legal confirm the template anyway.
- CI's brief says "holds staff personal data in its own store; none on the spine", not "PII-free".
- Retention and purge are per tenant: drop the tenant's database and bucket, after the audit archive and unless a legal
  hold is set (the hold's master copy is in `ci_catalog`, so it outlives the database).
From the TDD (TDD:988–995), the rules that apply in R1:
- publish to a Crossroads topic with a raw Kafka client, or without `institutionId`;
- run its own work queue or approval surface **for platform work items**. CI's internal recompute queue is part of
  its data pipeline, not a work surface;
- hold, cache or show another tenant's data anywhere, including benchmarks unless they are anonymized by design and
  approved by Legal (TDD:994);
- put CI-specific values into platform tables, enums or schemas.
If a journey is added later, the rest of the list applies too: no direct Conductor calls, no run state in CI tables,
workers with no database connection.
```
schemas/config/product.v1.json     CI configuration schema, with preview evaluator
services/ci-ingest, services/ci-service, connectors/co-connector
frontend/                          React MFE on Prism React
db/                                Flyway changesets: tenant databases, ci_catalog, audit archive
deploy/                            Helm chart, values per environment, Harness pipelines, OpenTofu modules
dev/                               local development environment and simulators
docs/brief.md                      entity key (device + rule, for the extension path), ingest modes,
                                   staff-PII statement, why no journey in R1
```

The full repository layout and the local environment are in §14.3
(`products/cash-intelligence/architecture/repositories-and-local-development.md`).

No `conductor/`, `config/work/` or `config/gateway/` entries in R1. Go-live: the isolation test against CI's BFF and
whatever the gate ruling (F2) requires.
````

## 34. 1492375953:cash-intelligence-golden-repo/cash-intelligence/data/physical-design-volumes-and-retention.md #0

Score: 1.000

````text
---
id: DATA-KIN-CI-009
title: Cash Intelligence architecture — 14. Physical design, volumes and retention
artifact_type: data-architecture
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-CI-RES-001"
last_updated: 2026-11-22
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
>
> **Legal review required.** This file covers data retention and purge. These touch compliance: Kinective's Legal team must review them before they are relied upon or selected as Astra context.
**Keys and indexes.** `INT` surrogates for tenant, location, device and rule; `BIGINT` for events and runs. Every
primary key — InnoDB's clustered index — leads with `tenant_id`, then the main access path: daily facts
`(tenant_id, device_id, business_date)`, so a device drill-down is one range read. Fleet-wide date ranges read the
location rollups (§7.3a); a secondary index `(tenant_id, business_date, device_id)` serves device-level date slices.
Large analytical tables may use `ROW_FORMAT=COMPRESSED` where the chosen host supports it (verify on Aurora and HeatWave). A compressed table cannot take `ALGORITHM=INSTANT` column additions, so every expand migration on it rebuilds the table in every tenant; decide per table after the load test, and keep the widest-changing tables uncompressed.
**Partitioning.** `RANGE COLUMNS` by month on `business_date` (device and location facts, snapshots, error events), on
`run_month` (forecast vintages) and on `run_week` (weekly forecast archive). MySQL requires the partition column in every unique key, which is why those tables use
natural keys, and partitioned tables cannot have foreign keys, so referential integrity for facts is enforced by the
ingestion step and checked by reconciliation (§5.3). Retention drops whole partitions (`ALTER TABLE … DROP PARTITION`),
never row deletes, under the maintenance account (§13); `audit_log` partitions are never dropped by retention jobs.
**Indicative volume** (largest single FI, ~5,000 devices): ~1.8M `device_daily_activity` rows/year; ~10M
`_denom` and ~10.5M snapshot lines (measured, below); ~0.3M `location_daily_activity`; ~2M forecast-denom rows per
40-day run. CO runs Mon–Fri, so about 22 runs a month, or ~130M rows in three months of vintages for the largest
tenant; if that proves heavy, keep only the current run plus the weekly totals archive. Current-inventory line history grows with every
inventory change (~500M rows/year at Tier B for 5,000 devices), hence its short retention.
**Measured** (`research/80`): one FI of 5,000 devices (400 branches and sites) with 25 months of daily facts, plus a
70-device second tenant, on 4 vCPU, 15 GB RAM and a 6 GB buffer pool.
| Measure | Result |
|---|---|
| Size | 13.5 GB data + index for both tenants; largest: `device_daily_activity` 3.8 M rows, `_denom` 20.0 M, snapshot lines 21.9 M, staged journals 6.6 M (45 days) |
| Yearly growth (5,000 devices) | 1.83 M `device_daily_activity`, 9.6 M `_denom` (~5.3 active denominations per device-day), 10.5 M snapshot lines, 0.29 M location rows |
| Pages, warm | p95 < 2 s for Admin, a 20-branch User and a Service Provider with the query rules of §15, except the Admin dashboard at 2.1 s with its widgets run one after another |
| Pages, re-measured (2026-11-22) | On a shared lab host (4 vCPU, 15 GB, another product's stack running; 180 days of facts): scoped user and service provider ≤ 0.5 s, Admin ≤ 1.9 s except the dashboard 4.2 s and ATM replenish history 3.0 s. The pre-refactor and the Kotlin queries time the same there and a 6 GB buffer pool changed nothing, so the port and the buffer pool are ruled out; the host load is the likely cause, not isolated (no measurement on an idle host yet). Each page's merge request measures its time on a host with no other workload (DEC-030) |
| Jobs | 100,000-row micro-batch 24 s; nightly EOD capture for 5,000 devices 20.5 s; month partition drop 0.2 s; history triggers +24 % per single-device update |
| Access | Fail-closed scoping held in every view (no scope, other user, other tenant: 0 rows), measured with scope materialized per request; to be repeated with the user-keyed scope views (§11) |
**Storage sizing.** Cold-cache pages took 1–16 s at enterprise scope on a ~200 IOPS virtual disk; the disk, not the
queries, was the constraint for cold reads and bulk loads (`research/80` §9 P7). Production needs SSD-class storage
(target ≥ 3,000 IOPS sustained) and a buffer pool sized for the hot working set — the last ~90 days of facts and
snapshots, current state and the current day's staging — warmed at restart from a buffer-pool dump (§16 Q29).
**Retention — open question (requires Legal review).**
| Data | Proposed hot retention |
|---|---|
| Daily facts and snapshots | 25 months (UI needs 180 days; R2 seasonality ≥ 13 months) |
| Staging | 45 days (iQ); CO window + margin |
| Reconciliation | 13 months |
| Forecast vintages (`device_forecast`, `_denom`) | ~3 months of monthly `run_month` partitions; before a month is dropped, its first run per device per week is copied to `device_forecast_weekly` |
| Weekly forecast archive (totals) | 25 months (proposed; for R2 model evaluation) |
| Current denomination split (`device_forecast_denom_current`) | Until superseded by a newer run for the device |
| Current-inventory history (`_hist`) | Header 25 months; lines 60 days (EOD snapshots keep the long view) |
| Service records and audit | Per Legal |
````

## 35. 1492375953:cash-intelligence-golden-repo/cash-intelligence/domain/domain-model.md #0

Score: 1.000

````text
---
id: PROD-KIN-CI-003
title: Domain Model
artifact_type: domain-model
status: draft
content_state: derived
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
last_updated: 2026-10-28
review_due: TBC
---
**Derived** by collecting the entities, hierarchy and relationships named in `SRC-CONF-CIR-001`. No entity or relationship has been added beyond what the source names. Attribute-level detail is in `projects/.../04-data-ai/conceptual-data-dictionary.md`.
`Region` → `Branch` (also written "Branch/Site" or "branches/sites") → `Device`. Drill-down, breadcrumbs and count chips follow this hierarchy throughout the source. The device level does not drill down further.
| Type | How the source uses it |
|---|---|
| ATM | Has cash inventory, bill acceptor, replenish orders and an optional ATM replenish order schedule; counted in transactions (deposits, dispenses). |
| TCR | Has cash inventory, notes moved, uptime/downtime, errors (with severity and error code), left/right/access usage, model, "Connected to Hub", communication mode; may have a linked Coin Dispenser. |
| TCD | Appears only in page titles ("TCR/TCD Maintenance Status", "TCR/TCD Usage and Health") and one export filename. Not defined in the source (OQ-003). |
| Coin Dispenser | Never shown as a standalone entry; its inventory, EOD total and denominations are rolled into its linked TCR, whose label is suffixed "(+ coins)". Excluded from Overstock Analysis and from the Device Usage widget. |
- Denominations supported: notes $100, $50, $20, $10, $5, $1; coins $0.25, $0.10, $0.05, $0.01 (`REQ-CI-CDI-003`).
- Measures named: cash on hand / current inventory, end-of-day (EOD) total, start-of-day (SOD), dispensed, deposited, net, amount replenished, cash order amount, predicted usage, average inventory, average discrepancy, cash share of branch cash.
- Currency is formatted as USD (`REQ-CI-DASH-003`, `REQ-CI-CDI-001`, others).
Downtime threshold; Preventative Maintenance Threshold Rules (with alert configuration); Proactive Service Threshold Rules; Overstock Thresholds; Acceptable Discrepancy Rules; Cash Order Thresholds; Vault Minimum Rules; ATM Replenish Order Schedules; ATM Replenish History Thresholds. Each "rule" or "schedule" has a name and assigned devices or branches. See `req-settings.md`.
Cash order (scheduled / unscheduled); service record (maintenance type, service date, technician name, notes, uploaded file); maintenance alert (initial and recurring reminder); error occurrence (message, date/time, downtime, severity, code); branch vault (total, minimum); user (email, name, phone, role, assigned branches/sites, serviced device models for Service Providers).
````

## 36. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-overstock-analysis.md #0

Score: 1.000

````text
---
id: REQ-CI-OSA
title: Requirements — Overstock Analysis
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Overstock Analysis"
last_updated: 2026-10-28
review_due: TBC
---
**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *Overstock Analysis*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.
**User story:** As an analyst, I can scope by region, branch, and device, and filter by type and date range so that I can target the analysis.
**Acceptance criteria:**
1. Breadcrumb navigation drills region to branch to device; clicking a table row drills to that device.
2. A Device Type pill offers Both, ATMs Only, TCRs Only.
3. A Period pill offers 30/60/90/120/180 days plus Custom, with Start and End date pickers.
4. The chart and table respect the current scope, device type, and date range.
5. Coin Dispensers are excluded from the analysis.
**User story:** As an analyst, I can see overstock summary metrics so that I can gauge the scale of excess cash.
**Acceptance criteria:**
1. A 'Flagged Devices' card shows the count of flagged devices over the configurable overstock lookback period.
2. A 'Total Avg Discrepancy (Flagged)' card shows the summed average discrepancy (USD).
3. An 'Annual Cost of Excess Cash' card estimates cost as total avg discrepancy x (cost of funds % + insurance %) / 100.
**User story:** As an analyst, I can enter cost-of-funds and insurance rates so that I can estimate annual carrying cost.
**Acceptance criteria:**
1. Two percentage inputs (cost of funds and insurance) are provided, each defaulting to 5%.
2. Inputs accept a minimum of 0 and step of 0.25 with a '%' adornment.
3. Changing the rates updates the Annual Cost of Excess Cash card live.
**User story:** As an analyst, I can see start-of-day versus dispensed over time so that I can visually spot overstocking.
**Acceptance criteria:**
1. An area chart plots Start of Day and Dispensed series aggregated per date across the current scope.
2. The Y-axis is abbreviated in thousands (k) and tooltip values are currency-formatted.
3. The chart title reflects the current scope.
**User story:** As an analyst, I can review flagged devices and their discrepancy statistics so that I can act on overstock.
**Acceptance criteria:**
1. A device is flagged when it exceeded SOD fewer than the configurable dispense-exceeds count AND its effective average discrepancy exceeds the configurable average discrepancy threshold over the lookback period.
2. Effective discrepancy subtracts a per-device acceptable discrepancy amount before comparison.
3. Columns are: Device, Type, Region, Branch/Site, # Dispensed > SOD (with days analyzed), Avg Discrepancy, Lowest Discrepancy, and Highest Discrepancy.
4. All columns are sortable, defaulting to Avg Discrepancy descending; pagination options are 10, 25, 50, 100.
5. Clicking a row drills to that device; an empty-state message is shown when none are flagged.
````

## 37. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/project-manifest.yaml #0

Score: 1.000

````text
project_id: PRJ-KIN-BRAU-CI
name: Cash Intelligence (Branch Automation)
status: draft
customer: Kinective
confluence_space: BrAu (Branch Automation)
product_ref: products/cash-intelligence
business_owner_role: TBC
executive_sponsor: TBC
technical_owner_role: TBC
security_owner_role: TBC
data_owner_role: TBC
delivery_owner_role: TBC
source_authority:
  - SRC-CONF-CIR-001
  - SRC-XR-TDD-001    # Crossroads platform rules (DEC-007)
  - SRC-PRISM-UI-001  # Prism 2.0 UI layer (DEC-017, proposed)
pending_sources:
  - SRC-PROTO-001   # prototype — excluded from this draft
risk_tier: TBC
deployment_profile: TBC
last_updated: 2026-10-28
````

## 38. 1492375953:cash-intelligence-golden-repo/global/03-engineering-architecture/prism-accessibility.md #0

Score: 1.000

````text
---
id: GR-ARC-005
title: Prism 2.0 — Accessibility (verbatim accessibility.md)
artifact_type: platform-obligations
status: draft
content_state: source-backed
owner_role: Product design owner (TBC)
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-PRISM-UI-001 ai-resources/accessibility.md"
last_updated: 2026-11-19
review_due: TBC
---
> **Verbatim copy, draft.** Everything below this line is ai-resources/accessibility.md from the Prism 2.0 repository
> (`SRC-PRISM-UI-001`, branch `monorepo`, commit `8c4c80bb`, release 3.0.0, blob `26eb2d4a`), unchanged. It is refreshed
> from the Prism repository on each Prism release and never edited here (DEC-018). Relative links inside it point at
> the Prism repository, not at this one. Where it and the Prism repository differ, the repository wins.
<!-- prism:stamp -->
> **Stamped 2026-11-06.** Describes `@kinective/prism-css` 3.0.0, `@kinective/prism-react` 3.0.0, `@kinective/prism-vue` 3.0.0, `@kinective/prism-contract` 3.0.0, `@kinective/prism-mcp` 3.0.0.
> Ark UI as declared: `@ark-ui/react` `5.40.0`, `@ark-ui/vue` `5.40.0`.
> Registry: `https://kinective.jfrog.io/artifactory/api/npm/kux-npm-dev-local/` (JFrog Artifactory, project `kux`; needs a token). Figma contract 1.0.0, file `Dbh3fLPGHxMLttXZVbpIMs`.
> Generated blocks come from `node ai-resources/build-agent-docs.mjs`; re-run it on every publish.
<!-- /prism:stamp -->
> **An authoring target, not a conformance claim.** Prism builds to WCAG 2.2 Level AA. Nothing in
> this file, in the packages, or in the contract certifies that Prism or a product built with it
> conforms to WCAG or to any law or regulation. Conformance can only be established by testing the
> assembled product with assistive technology and by expert review. **Kinective Legal must review
> any accessibility or conformance statement before it is relied on or made to a customer.**
> Where Prism's records cite a Level AAA criterion (2.3.3 Animation from Interactions appears in the
> motion facts), it is an extra goal and never inflates an AA claim.
These are the rules you build to. The per-component facts (role, name, keys, focus, announcements)
are in [`raw/a11y.psv`](raw/a11y.psv), one row per fact, and in the contract's `a11y` key. Both
are the 2026-10-01 export: where a component's states have changed since, [`components.md`](components.md)
is newer. `get_a11y_by_criterion` in `@kinective/prism-mcp` lists every component that owes a
given success criterion.
The contract carries a pair-by-pair contrast record measured on the Figma token values
(`get_tokens` / `check_drift`, or `contrast` in `prism.contract.json`). It is not a clean record:
- **`border/neutral/control` fails 1.4.11 non-text contrast** in both themes on both surfaces
  (1.87:1 to 2.14:1 against 3:1). It is the default boundary of an input, checkbox or radio. The fix
  is a design decision that is still open. Do not substitute another border token to make an audit
  pass, and do not describe Prism as having no contrast failures.
- **Deliberate exemptions.** `fg/neutral/disabled` is intentionally low: disabled controls are
  exempt from 1.4.3, and it must never be used for merely de-emphasised text (that is
  `fg/neutral/subtle`). `border/neutral/subtle` and `border/neutral/default` are decorative: they may
  separate content but must never be the only signal of a boundary, a control or an error. Anything
  load-bearing uses `border/neutral/strong`, `border/neutral/interactive` or a tone border.
Every status carries a second signal:
| Component | Second signal beyond colour |
|---|---|
| Helper text (error) | Warning glyph plus the message text |
| Alert, Toast | Leading tone icon |
| Input, Textarea (focus, error) | Border weight change |
| Option item (selected) | Trailing check, not just a tint |
| Listbox (multiple) | A real Checkbox per row |
| Steps | Check glyph on completed steps |
| Badge | The label itself states the status |
| Link (inline) | Underline at rest |
Focus is **additive**, never a variant. The focus ring (`Focus/Ring`, `--prism-effect-focus-ring`)
layers on top of whatever state the control is already in; `Focus/Ring Danger`,
`Focus/Ring Caution` and `Focus/Ring Success` are the same geometry in the tone colours.
- Never remove the ring without replacing it with something at least as visible.
- The ring must clear 3:1 against the adjacent background. Its dark-theme colour is deliberately
  bright because a blue ring disappears on a dark canvas.
- In menus and option lists, keyboard focus and hover share one visual state: there is only ever
  one active row.
Several controls render smaller than the 44px `size/touch-target` by design: small Buttons and Icon
Buttons, Close Button, Switch, Checkbox and Radio, and a Tag's remove control. Close the gap with
padding or a wrapping hit area (for Checkbox, Radio and Switch the label is part of the target),
never by enlarging the glyph. A Tag's remove control also needs its own accessible name.
- **Field**: associate the label (`for`/`id`), put helper text in `aria-describedby`, set
  `aria-invalid` on error. The red border is never the only signal.
- **Fieldset**: a real `<fieldset>` with a `<legend>`. Radio Group and Checkbox Group always need one.
- **Label**: associate it, or clicking it will not focus the field. Sentence case, no trailing colon.
- **Icon Button**: always an `aria-label`; there is no visible text.
- **Tooltip**: never the only source of information. It is unavailable on touch and to many
  screen-reader configurations, and nothing focusable may live inside it.
- **Menu section header**: an ARIA group label, not a list item, or keyboard users land on it.
- **Option item (disabled)**: stays in the DOM and stays announced; skipped by arrow keys.
- **Spinner**: announces nothing on its own. Pair it with a text status ("Saving…").
- **Avatar**: the person's name is the alternative text. An avatar is never decorative.
- **Scrim, Dialog, Drawer**: trap focus above the scrim, return it to the trigger on close, close
  on Escape. Do not dismiss on scrim click when there is unsaved input.
- **Password input**: the reveal toggle's name changes between "Show password" and "Hide
  password". Never block paste; password managers depend on it.
- Honour `prefers-reduced-motion`: drop the Marquee scroll, Carousel auto-advance and Skeleton pulse
  to a static state, and collapse exit transitions to none. Keep state changes (a tone change on
  hover) because they are feedback, not decoration.
- Skeleton is a slow opacity pulse, never a fast shimmer.
The semantic layer carries both themes, so theming is one attribute. Two things do not translate
automatically and are handled in the tokens: shadows stop separating surfaces on a dark canvas, so
raised surfaces also carry a border; and the scrim is deeper in dark (`bg/neutral/overlay`).
````

## 39. 1492375953:cash-intelligence-golden-repo/docs/architecture-context-pack.md #0

Score: 1.000

````text
---
id: DOC-KIN-CI-ARCH-PACK
title: Architecture Context Pack
artifact_type: selection-guide
status: draft
content_state: derived
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-ASTRA-IMPL-001 §9-10"
  - "SRC-XR-TDD-001"
last_updated: 2026-12-01
review_due: TBC
---
Use explicit Astra file selection for this pack when the flow produces technical specifications, data models or work
items that touch storage, ingestion, access or deployment. A flow that writes acceptance criteria, specifications or
test cases also selects the Test Harness Context Pack (`docs/test-harness-context-pack.md`), so each criterion names
how it is verified in the R1 harness. Add the Minimum BRD Context Pack
(`docs/minimum-brd-context-pack.md`) for requirement detail, and the remaining topic files under
`products/cash-intelligence/data/` and `integrations/` when the flow needs a specific area (cash facts, device health,
forecasting, configuration and rules, breaches and alerts, reference data, lineage).
**Selection gates.** The Cash Intelligence architecture files under `products/cash-intelligence/` are approved by
the architecture owner as the R1 design baseline (DEC-006, content state *approved-design*). Do not select this pack
for Astra generation until (1) the architecture and design review has accepted it (done, 2026-11-03), (2) the Golden
Repo Administrator and the product owner have agreed DEC-006 and DEC-007 (Golden Repo Administrator: the merge
request that approved the files; Product Owner: pending), and (3) Kinective's Legal team has reviewed every file
marked "Legal review required". Until then the pack is for review only. Once selected, generated specs follow these
files (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`) and
carry their open questions forward. The other files in the pack
keep their own status: the Crossroads obligations are source-backed rules every ABS must follow, and the decision log
and source index are the governance and provenance records.
| # | File | Why required |
|---|---|---|
| 1 | `products/cash-intelligence/architecture/architecture-overview.md` | Decisions A–I, design principles, and the map from each section number to its file (Legal review required) |
| 2 | `global/03-engineering-architecture/crossroads-abs-obligations.md` | Crossroads rules every ABS must follow, cited to TDD lines (Legal review required) |
| 3 | `products/cash-intelligence/architecture/crossroads-platform-fit.md` | How CI applies those rules in R1: what it uses, its deployables, breach lifecycle, configuration split (Legal review required) |
| 4 | `products/cash-intelligence/architecture/platform-and-services.md` | Services, platform obligations and the bank-side connector |
| 5 | `products/cash-intelligence/data/schema-map.md` | Every table by logical area |
| 6 | `products/cash-intelligence/data/data-processing-flow.md` | How a feed run, recompute and rule evaluation move data |
| 7 | `products/cash-intelligence/integrations/freshness-options.md` | Freshness tiers and real-time behaviour |
| 8 | `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` | Feeds, staging, quarantine and reconciliation controls |
| 9 | `products/cash-intelligence/architecture/identity-and-access.md` | Tokens, roles, scope and how every query is scoped (Legal review required) |
| 10 | `products/cash-intelligence/architecture/tenancy-and-deployment-model.md` | One database and bucket per tenant, catalogue, restore, offboarding (Legal review required) |
| 11 | `products/cash-intelligence/architecture/deployment-and-scaling.md` | Replicas, leases, change signal, connection limits |
| 12 | `products/cash-intelligence/data/mysql-implementation-patterns.md` | MySQL 8 patterns every implementation must follow |
| 13 | `products/cash-intelligence/architecture/open-questions.md` | The architecture questions Q1–Q64 and how the architecture answers OQ-001–OQ-015, which flows must carry forward |
| 14 | `projects/branch-automation-cash-intelligence/08-evidence-decisions/decision-log.md` | DEC-006 onward: what was added, approved and still pending |
| 15 | `projects/branch-automation-cash-intelligence/08-evidence-decisions/source-index.md` | Source authority, including `SRC-XR-TDD-001` and `SRC-CI-RES-001` |
| 16 | `products/cash-intelligence/architecture/repositories-and-local-development.md` | Code repository layout, database migrations, `deploy/` (Helm, Harness), local development environment |
| 17 | `products/cash-intelligence/architecture/api-contract.md` | ci-service API contract: conventions, endpoint map, the four shell seams (DEC-016) |
| 18 | `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` | The machine-readable contract (OpenAPI 3.2) the micro-frontend and ci-service build against (DEC-016) |
| 19 | `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` | What the code repository already holds: services, connector, frontend, migrations, harness, tests; work extends these |
Before generation, verify every selected file is vectorised and not stale (`SRC-ASTRA-IMPL-001` §10, §12).
````

## 40. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/scope-and-boundaries.md #0

Score: 1.000

````text
---
id: BUS-KIN-CI-002
title: Scope and Boundaries
artifact_type: scope-statement
status: draft
content_state: derived
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
last_updated: 2026-10-28
review_due: TBC
---
The source states **no explicit non-goals**. The only exclusions are repository-level and by instruction: the prototype is not represented in this draft; Prism 2.0 is, as the UI layer (DEC-017, proposed; see `00-governance/source-intake-status.md`).
Non-functional requirements, technology stack, hosting, data sources and ingestion, authentication mechanism, audit logging, localisation, accessibility, and rollout are not addressed in the source. Do not treat their absence as a decision.
````

## 41. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md #0

Score: 1.000

````text
---
id: REQ-CI-OQ
title: Assumptions, Dependencies and Open Questions
artifact_type: open-questions-register
status: draft
content_state: derived
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-XR-TDD-001"
  - "SRC-JIRA-BAP-001"
  - "SRC-CI-RES-001"
  - "SRC-PRISM-UI-001"
  - "SRC-CLAUDE-PRISM-001"
last_updated: 2026-11-19
review_due: TBC
---
Astra flows must carry these forward, not resolve them. Each item names the source gap that raised it.
| ID | Question | Where it arises |
|---|---|---|
| OQ-001 | Four CSV export filenames begin with "Meridian Bank" while the audit report title uses the placeholder "{Client}". Is "Meridian Bank" a sample/placeholder client name, and should filenames use the signed-in institution's name? | `REQ-CI-HEOD-006`, `REQ-CI-AUSE-007`, `REQ-CI-COM-008`, `REQ-CI-TUH-005/006` vs `REQ-CI-HEOD-007` |
| OQ-002 | Which "host system" provides a Service Provider's serviced device models, and how are roles and assigned branches/sites provisioned? | `REQ-CI-ROLE-004`, `REQ-CI-PROF-001` |
| OQ-003 | Naming consistency: section "TCR Device Health" vs page title "TCR/TCD Maintenance Status"; "TCR Usage Health" vs "TCR/TCD Usage and Health"; Dashboard widget "Device usage" (non-coin-dispenser devices) routes to `/usage` while the detail page "ATM Usage" is ATM-only. "TCD" is never defined. | `REQ-CI-ROLE-003`, `REQ-CI-DASH-002/009`, `REQ-CI-TDH-001`, `REQ-CI-AUSE-001`, `REQ-CI-TUH-006` |
| OQ-004 | Routes are stated only for the seven widget pages. What are the routes for Branch Cash Positioning, TCR Usage Health, Settings and Profile? | `REQ-CI-DASH-002` |
| OQ-005 | No non-functional requirements (performance, availability, security beyond RBAC, audit logging, accessibility, browser support, data retention) are stated. | Whole source |
| OQ-006 | Technology stack, hosting, data sources and ingestion for device, transaction, order, error and user data are not stated. | Whole source |
| OQ-007 | What is "enterprise access" on the Profile page, and how does it relate to the Admin role? | `REQ-CI-PROF-001` |
| OQ-008 | What is the "minimum working balance floor" used in the rebalancing target? No value or rule is given. | `REQ-CI-BCP-006` |
| OQ-009 | How are "predicted usage", "days until empty", "days until full" and "projected to run empty" computed? No forecasting method is stated. | `REQ-CI-COM-003/004/005/006`, `REQ-CI-BCP-002` |
| OQ-010 | How are alert emails sent, and how is "client local time" determined? | `REQ-CI-TDH-006`, `REQ-CI-SET-002` |
| OQ-011 | Order recommendation results show a $100/$20/$10 breakdown, but the CSV export lists $100/$50/$20/$10/$5/$1 bill counts. Is the difference intended? | `REQ-CI-COM-007` vs `REQ-CI-COM-008` |
| OQ-012 | Are "analyst", "service coordinator" and "cash operations user" distinct roles, or labels for Admin/User? | User-story actors |
| OQ-013 | The Dashboard has seven widgets, but Branch Cash Positioning and TCR Usage Health have no widget. Is that intended? | `REQ-CI-DASH-001` |
| OQ-014 | Every "Work Items" cell in the source is empty. Jira R1 stories exist (`SRC-JIRA-BAP-001`, project `BAP`), while the delivery model places the generated backlog in project `ACI`. Which project holds the R1 backlog, and how do the existing stories relate to the `REQ-CI-*` rows? | All requirement tables; `05-delivery/delivery-model-and-gates.md` |
| OQ-015 | Owner roles, sponsor, timeline and success measures are not stated anywhere. | Project charter |
| OQ-016 | Do the Current Device Inventory summary cards (Total devices, Total cash in fleet) follow the Device Type filter? `REQ-CI-CDI-005` says the filter applies at all drill levels; the cards are not a drill level, and `REQ-CI-CDI-001` says "all devices". Raised by Astra's backlog generation, 2026-11-12. | `REQ-CI-CDI-001`, `REQ-CI-CDI-005` |
| OQ-017 | Which Prism page template and components does each Cash Intelligence screen use? The source states routes, widgets and common page patterns but no design-system mapping; `03-design-architecture/prism-ui-layer-map.md` is a proposal awaiting the Lead Product Owner and the product design owner. | `REQ-CI-DASH-001/002`, every page area; `ARC-KIN-CI-004` |
| OQ-018 | Charts: the source states chart behaviour (thousands abbreviation, currency tooltips) on every report page. Prism supplies eight series colour tokens (`chart/1`–`chart/8`) and rules against decorative chart styling, but names no chart library and ships no chart theme. Which chart library and theme does Cash Intelligence use, and who owns the theme? | Every chart in the source; SRC-PRISM-UI-001 ai-resources/design.md §Reject generated-UI reflexes |
| OQ-019 | Proposed baseline: R1 specifies against the components of Prism 3.0.0 and builds on the template's vendored Prism copy until the DEC-023 switch, then on the first qualifying release, with every `@kinective` package on the same version. 85 of the 95 published components are *legacy* (original API, not yet matched to Figma), and 18 reference-build components, including Table bar, Table cell, Table footer, Table header cell, Table row, Sticky action bar, Login, Multi-factor challenge and Password reset, are not published. Which screens wait for component wave 1, and is the Dialog update (!33) expected before R1? | Every page area; SRC-PRISM-UI-001 docs/reference/README.md §What is still to come; `global/03-engineering-architecture/prism-availability.md` |
| OQ-020 | Does R1 require any component that exists only in Figma (the six AI organisms, the seven Workflow organisms, Quick action, Preview header, Detail line, Description item, Choice tile, Choice card, Promo card)? If so, which composition of shipped components stands in, and who decides? | `SRC-CLAUDE-PRISM-001 §Figma-only`; `ARC-KIN-CI-004` |
| OQ-021 | Accessibility is not stated as a requirement (OQ-005). Prism builds to WCAG 2.2 Level AA as an authoring target, not a conformance claim. Is WCAG 2.2 AA the Cash Intelligence requirement, who tests the assembled product, and what may be stated to customers? Kinective Legal review applies. | OQ-005; SRC-PRISM-UI-001 ai-resources/accessibility.md |
| OQ-022 | R1 business scope: the PRD proposes an MVP / fast-follow / later split, while this repository treats all 84 requirement rows as R1. Which rows are in R1, and who decides? | `SRC-CONF-PRD-001`; `05-delivery/delivery-model-and-gates.md` §3 |
| OQ-023 | User administration: Jira rejected the Users and Login epics and the PRD places user administration in the host system, yet granting a CI role, assigned branches and serviced device models needs a home. The architecture's API has user-administration operations (`GET /users`, `PUT /users/{userId}/access`) that no requirement row asks for. Does CI own these screens in R1, or the host (see OQ-002)? | `REQ-CI-ROLE-001`, `-002`, `-004`; `SRC-JIRA-BAP-001`; `SRC-CONF-PRD-001`; architecture §2b |
| OQ-024 | The source says every threshold is configurable in Settings, but no Settings requirement row covers the *branch cash variance threshold* (20%) or the *branch rebalance target days* (14). Are they configurable in R1, and on which Settings section? | `default-threshold-settings.md`; `req-settings.md`; `REQ-CI-BCP-004`, `-006` |
| OQ-025 | Overstock: is a device flagged over the page's Period pill or over the configurable lookback (90 days)? Neither Overstock Analysis nor TCR Usage Health states a default period. (The architecture's Q40 asks the same from the design side.) | `REQ-CI-OSA-002`, `-005`; `REQ-CI-TUH-002`; `default-threshold-settings.md` |
| OQ-026 | `REQ-CI-TDH-006` says the alert checker "runs on page load and every 4 hours", while reminders go "at the configured time of day". A page-load checker is a prototype mechanism; the architecture uses a background sweep. Is the requirement the outcome (first alert promptly, reminders at the configured time) rather than the mechanism, and how promptly is "immediately"? | `REQ-CI-TDH-006`; architecture §10.3 |
| OQ-027 | Profile is for any signed-in user (`REQ-CI-PROF-001`), but Service Providers are limited to two pages (`REQ-CI-ROLE-003`). May a Service Provider open Profile? The architecture's API excludes them. | `REQ-CI-PROF-001`; `REQ-CI-ROLE-003` |
| ID | Dependency | Status |
|---|---|---|
| DEP-001 | Cash Intelligence prototype (`cash-analytics`) as a possible future source | Excluded from this draft by instruction |
| DEP-002 | Prism 2.0 (`SRC-PRISM-UI-001`): until the switch, the Prism copy vendored in the Crossroads micro-frontend template; then, from JFrog Artifactory (`kux-npm-dev-local`, access token required), the first published release that supports React 19 and has the rail-panel Sidebar, with a matching `crcommons-mfe-web` (DEC-023); and the component waves tracked in Jira PDS | Ingested 2026-11-19 (DEC-017); screens waiting on wave 1 open (OQ-019) |
| DEP-003 | Host system providing roles, assigned branches/sites and serviced device models | Unidentified (OQ-002) |
| DEP-004 | Confluence page owner to confirm v30 as the approved baseline and resolve open questions | Pending |
| DEP-005 | Crossroads platform team: the services SDK and its Config Client (Q62), publishing of the Crossroads libraries (Q61), the Ingress Gateway route and batch interface for the CO connector (Q43), the browser route and token audience (Q48), email egress (Q13, Q35b), database hosting (Q21), the migration runner (Q50), go-live gates (Q35a), test doubles (Q49) | Open; accountable role and needed-by date TBC. The code repository's temporary measures TM-01, TM-02, TM-03, TM-06 and TM-08 wait on it |
| DEP-006 | KBOP identity: registration prerequisites, claims and partner sign-in (Q1, Q33) | Open; accountable role and needed-by date TBC |
| DEP-007 | iQ team: the feed agreement (Kafka topic, key, deletes, reference tables; Q3) and contract tests against a development instance (Q51, Q53) | Open; accountable role and needed-by date TBC |
| DEP-008 | Link/S4 and Cash Optimizer teams: notice of schema changes, CO versions in the field and contract tests against development instances (Q52, Q53, Q63); the ATM bill-acceptor fill source (Q16) | Open; accountable role and needed-by date TBC |
| DEP-009 | Prism design system: a release that supports React 19 and has the rail-panel Sidebar, with a matching `crcommons-mfe-web` (DEC-023, Q60); component wave 1 (OQ-019) | Open; accountable role and needed-by date TBC. Code repository TM-07 waits on it |
| DEP-010 | Kinective Legal: review of the architecture files marked "Legal review required" and of the compliance questions (Q11 retention, Q26 staff access, Q39, Q46, Q54, Q56; OQ-021 accessibility) | Not started; accountable role and needed-by date TBC. A gate for selecting the Architecture Context Pack (`docs/architecture-context-pack.md`) |
| DEP-011 | Lead Product Owner: agreement to DEC-006, DEC-007 and DEC-012, the R1 scope (OQ-022) and the product-owned open questions | Pending; needed-by date TBC |
| ID | Assumption | Basis |
|---|---|---|
| A-001 | Confluence page version 30 (2026-10-19) is the current working baseline for Cash Intelligence requirements. | It is the only version available; approval status is not recorded on the page. |
The architecture's own open questions (`Q1`–`Q63`) and how the architecture answers the OQs above are in `products/cash-intelligence/architecture/open-questions.md`. They are part of the architecture context, not of the business requirements.
````

## 42. 1492375953:cash-intelligence-golden-repo/cash-intelligence/data/forecasting.md #0

Score: 1.000

````text
---
id: DATA-KIN-CI-006
title: Cash Intelligence architecture — 9. Forecasting
artifact_type: data-architecture
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-JIRA-BAP-001"
last_updated: 2026-11-22
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
```sql
fcst.model          (model_id INT PK, model_key VARCHAR(32),          -- cm_lightgbm | ci_baseline_dow | ci_ai_v1 (R2)
                     version VARCHAR(16), producer VARCHAR(10),       -- external | ci
                     device_family VARCHAR(8) NULL, grain VARCHAR(4), unit VARCHAR(6),
                     point_statistic VARCHAR(12),                     -- mean | quantile
                     point_quantile DECIMAL(4,3) NULL,                -- one model-wide quantile only; NULL for CO (α per
                                                                      -- cluster, recorded in fcst.run.params_json)
                     has_intervals BOOLEAN, description, registered_at, retired_at NULL,
                     UNIQUE (model_key, version))
fcst.model_selection(tenant_id, device_family VARCHAR(8), model_id, effective_from DATE,
                     PRIMARY KEY (tenant_id, device_family, effective_from))
fcst.run            (run_id BIGINT PK, tenant_id, model_id,
                     source_partition VARCHAR(16) NULL,               -- CO TermType (ATM | CDM | RECYCLER)
                     data_cutoff_date DATE NULL,                      -- CI runs only; NULL for CO (not stored by CO)
                     generated_at DATETIME(3), horizon_days SMALLINT,
                     status VARCHAR(10),                              -- running | succeeded | partial | failed | missed
                     source_ref VARCHAR(128) NULL,                    -- CO UploadedOn
                     params_json JSON NULL, metrics_json JSON NULL,   -- CO: per-cluster α in params_json
                     run_month DATE GENERATED ALWAYS AS (first day of generated_at's month) STORED)   -- joins supply the partition key
fcst.device_forecast       (tenant_id, run_month DATE,                     -- first day of the run's month (partition key)
                            run_id, device_id, forecast_date,             -- PK (tenant_id, run_month, run_id, device_id, forecast_date)
                            dispense_amount, deposit_amount DECIMAL(19,4),
                            dispense_low, dispense_high, deposit_low, deposit_high DECIMAL(19,4) NULL)  -- CI models only
fcst.device_forecast_denom (tenant_id, run_month DATE, run_id, device_id, forecast_date, denomination_id,
                            dispense_count, deposit_count INT, amount_residual DECIMAL(19,4) NULL,
                            PRIMARY KEY (tenant_id, run_month, run_id, device_id, forecast_date, denomination_id))
fcst.device_forecast_weekly (tenant_id, run_week DATE,                    -- Monday of the run's week (partitioned by month)
                            device_id, forecast_date, run_id,
                            dispense_amount, deposit_amount DECIMAL(19,4),  -- totals only
                            PRIMARY KEY (tenant_id, run_week, device_id, forecast_date))
fcst.device_forecast_denom_current (tenant_id, device_id, forecast_date, denomination_id,
                            run_id, dispense_count, deposit_count INT,
                            PRIMARY KEY (tenant_id, device_id, forecast_date, denomination_id))
```

- **ATM → `cm_lightgbm`**: CO's per-terminal LightGBM quantile model (40-day horizon, nightly Mon–Fri). Each CO write
  (tenant × term type × `UploadedOn`) becomes one `fcst.run`; a write interrupted mid-batch is `partial` and not
  selected. CO keeps **no vintages**: `PreForecast` is overwritten in place, so CI stages each write before the next
  CO run (§5.2); a write CI did not stage in time is lost and recorded as a `missed` run with no rows. CO's values are
  **quantile predictions** (α 0.80–0.85, set per cluster and recorded in `params_json`), deliberately high, not means;
  `fcst.model` records that so no page compares them with mean forecasts unawares. In `Bill_Count` tenants the values
  are counts (§5.2). CO produces no intervals and no data cutoff; those columns stay NULL. Hourly-forecast tenants are
  aggregated to day.
- **TCR → `ci_baseline_dow`**: computed by CI from `device_daily_activity_denom` — windowed day-of-week mean and
  standard deviation per denomination, intervals = mean ± k·sd, **60-day horizon**. The requirement lets the order dialog take any future range; a range past the forecast horizon (ATM: CO's 40 days; TCR: 60) returns no recommendation for the uncovered days, with the reason shown (§16 Q32).
  A 30-day average is the fallback for devices with too little history.
- **R2** registers `ci_ai_v1` and switches `model_selection`; no schema change.
- **Current forecast**: for a device on a business day, the latest succeeded run of the model selected for the
  device's family on that day (and, for ATMs, of the device type's partition). One definition in ci-service with the
  day bound (the projection job's business date, the page's day), used by the projection and the page queries. It is
  not a view: a view could read the day only from the database clock (DEC-028).
- **Retention by partition** (§14): `device_forecast` and `_denom` keep about three months of vintages in monthly
  `run_month` partitions. Before a month is dropped, the first run per device per week is copied (totals only) into
  `device_forecast_weekly`.
- **Current denomination split**: `device_forecast_denom_current` holds the denomination rows of each device's current
  run (the current forecast's run: the selected model's) and is overwritten when a newer run of that model succeeds for
  the device (a small, unpartitioned table). R1 has one model per family, so the newest run is the selected model's; a
  model-selection change (R2) must rebuild the split from the newly selected model's run. The split therefore
  never disappears for a stale run. A current run older than `forecast_stale_days` raises the stale-forecast alarm.
| Page / story | Use |
|---|---|
| Cash Order Management — ATM cash level (BAP-67) | days until empty before next scheduled order |
| Branch cash level (BAP-68) | days until empty for unscheduled ATMs and TCRs |
| Bill acceptor status (BAP-69) | days until full = (capacity − acceptor notes) ÷ forecast deposit notes/day. **Not computed for ATMs in R1**: acceptor fill has no source (§7.1, §16 Q16) |
| Order recommendation (BAP-70/71) | predicted usage over the period; denomination split from `device_forecast_denom_current` per §9.3 |
Branch positioning rebalancing (BAP-120) uses **historical average daily usage** over the selected interval, as the
requirement states, not the forecast.
Computed on demand, not persisted (§16 Q12). Per device: max(0, predicted usage over the period − current dispensable
inventory) (§7.1), before vault allocation and denomination rounding, so no order or note count is negative. For ATMs the predicted usage sums CO's daily high-quantile forecasts, a conservative bias (§16 Q23).
Branch vault funds available = max(0, entered vault total − effective vault-minimum rule); deducted from the branch total, with
device orders scaled down proportionally; a device fully covered shows "Covered by vault". **Denomination split**: the
device's forecast denomination mix over the period (`fcst.device_forecast_denom_current`), else its schedule mix
(`rule_replenish_schedule_line`), else the tenant's default mix; rounded to whole notes. Each result row exposes
**`split_basis`** (`forecast` | `schedule` | `default`) and the current run's date.
```sql
cash.device_projection (tenant_id, device_id PK,
                        computed_at DATETIME(3), inventory_as_of DATETIME(3), forecast_run_id BIGINT,
                        config_version INT,                           -- configuration version used (§10.1)
                        projected_empty_date DATE NULL, days_until_empty SMALLINT NULL,
                        projected_full_date DATE NULL,  days_until_full SMALLINT NULL,   -- NULL for ATMs (§7.1)
                        next_scheduled_order_date DATE NULL,          -- next date in cfg.schedule_calendar
                        empty_before_next_order BOOLEAN)
```

Days until empty use dispensable inventory (§7.1). Refreshed when a device's inventory, current forecast, **schedule
rule or calendar, or a projection-relevant setting** changes (a schedule write or a configuration activation enqueues the affected devices), plus
a nightly sweep.
````

## 43. 1492375953:cash-intelligence-golden-repo/global/08-approved-patterns-templates/prism-build-stage-pattern.md #0

Score: 1.000

````text
---
id: GR-PAT-002
title: Prism Build-Stage Pattern for Code Repositories
artifact_type: content-pattern
status: draft
content_state: proposed
owner_role: Cash Intelligence architecture owner (TBC)
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-PRISM-UI-001 ai-resources/AGENTS.md"
  - "SRC-PRISM-UI-001 docs/USING-PRISM.md"
  - "SRC-PRISM-UI-001 ai-resources/design.md §What is checked, and what is not"
  - "SRC-PRISM-UI-001 packages/prism-mcp/README.md"
  - "SRC-MTG-PRISM-001"
last_updated: 2026-11-19
review_due: TBC
---
**Proposed, draft.** A recommendation for how a Cash Intelligence code repository wires Prism in so that a coding
agent builds on it by default. It needs the architecture owner's and the product design owner's approval
(DEC-018, DEC-020). The Prism facts it relies on are source-backed and cited; the wiring choices are this
repository's.
| Element | Where it lives | Source of the rule |
|---|---|---|
| Package access: an `.npmrc` that routes the `@kinective` scope to JFrog Artifactory (`kux-npm-dev-local`) with the token from `JFROG_NPM_TOKEN`; every `@kinective` package pinned to the same version, 3.0.0. *For Cash Intelligence (DEC-023): until the switch the frontend uses the micro-frontend template's vendored Prism copy and installs no `@kinective/prism-*` package; from the switch the pin is the first published release that meets DEC-023's conditions, not 3.0.0* | Code repository root, CI secret variable | SRC-PRISM-UI-001 docs/USING-PRISM.md |
| Agent instructions: a Prism section in the repository's `CLAUDE.md` (and `AGENTS.md` for other agents) that points at the Prism files in this Golden Repo, states the two hard rules, and tells the agent what to read before writing UI | Code repository root | SRC-PRISM-UI-001 ai-resources/AGENTS.md, `design.md §The two hard rules` |
| Token layer loaded once at the app root, six files in order with `prismFigma.css` last; per-component stylesheet imports; font files loaded by the app | App entry | SRC-PRISM-UI-001 ai-resources/AGENTS.md §What ships |
| `@kinective/prism-mcp` registered in `.mcp.json`, from a checkout or with `npx`, so the agent can look up tokens, component contracts, parts per state and accessibility facts instead of relying on memory | Code repository | SRC-PRISM-UI-001 packages/prism-mcp/README.md |
| An **advisory** adherence check (`prism-audit`) that reports on every agent edit and every merge request and blocks nothing: unknown or primitive token, hardcoded colour or length, a hand-built control where a Prism component exists, colours that ignore dark mode, sizes that ignore density. Prism documents these failures as silent and unchecked (`design.md §What is checked, and what is not`). It stays advisory until its rules are rebuilt from SRC-PRISM-UI-001; three rules of the current build (load order, theme and density placement, component props) were written against the Claude Design kit and flag correct code against the published packages (DEC-020) | Code repository hook and CI, reporting only | Proposed: built by the Cash Intelligence architecture owner; 13 of its rules reviewed as sound by the product design owner |
| Fixing by role, never by value: a finding is resolved by choosing the semantic token or the Prism component, not by matching the pixel or adding a suppression | Agent instructions | SRC-PRISM-UI-001 ai-resources/design.md §Working from a product Figma file |
| Human review limited to what the check cannot judge: composition and content against the product Figma frame, template choice, copy | Merge request review | `SRC-MTG-PRISM-001` (adherence validated with a designer) |
```markdown
All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii,
shadows, fonts or motion.
Before writing any UI, read, from the Golden Repo:
1. global/03-engineering-architecture/prism-design-rules.md (the rules and the vocabulary)
2. the screen's spec, section "UI layer" (template and components per region); if absent, stop and ask
3. global/03-engineering-architecture/prism-availability.md (what can be built today)
Look up a component's props, parts and accessibility facts with the prism MCP tools.
Rules:
- Bind the semantic layer, never a primitive. Never invent a token or a component; stop and ask.
- Mount the real component from @kinective/prism-react; never a styled <button>, <input>, <select>,
  <textarea> or <table>; never write data-scope or data-part attributes by hand.
- A legacy component is built with the props its package exports today.
- Theme and density are data-theme and data-density attributes; nearest ancestor wins; light and
  desktop are the defaults.
- One primary action per view; labels are verb phrases; icon-only controls have an accessible name.
- prism-audit is advisory. Fix what it reports by choosing the correct token role or component,
  never by matching the value. If a finding contradicts prism-design-rules.md or the props the
  package exports, follow those, leave the code as it is, and note the finding in the handover.
- Sample data is fictional; never real member names, account numbers or other end-customer data.
```
- When the adherence check becomes a merge gate: after its rules are rebuilt from SRC-PRISM-UI-001 and reviewed
  by the product design owner, who also sets severities (DEC-020).
- The home of the adherence checker (a package in the Prism repository, or a Cash Intelligence tool).
- Which screens wait for component wave 1 (OQ-019).
- The chart library and theme (OQ-018).
````

## 44. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-dashboard.md #0

Score: 1.000

````text
---
id: REQ-CI-DASH
title: Requirements — Dashboard
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Dashboard"
last_updated: 2026-10-28
review_due: TBC
---
**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *Dashboard*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.
**User story:** As a cash operations user, I can view an at-a-glance dashboard so that I can assess fleet cash status across all views at once.
**Acceptance criteria:**
1. The page displays a 'Dashboard' heading with descriptive subtext.
- 1 column on mobile (xs)
   - 2 columns on medium screens (md)
   - 3 columns on large screens (lg)
3. The page renders seven summary widgets: Current device inventory, Historical EOD inventory, ATM cash replenish history, Cash order management, Overstock analysis, TCR device health, and Device usage.
4. Each widget displays an icon, a title, and a divider above its content.
**User story:** As a user, I can click any widget so that I can open its corresponding full detail page.
**Acceptance criteria:**
1. Each widget is a single clickable action area.
- Current device inventory to /inventory
   - Historical EOD inventory to /historical
   - ATM cash replenish history to /replenish-history
   - Cash order management to /forecasting
   - Overstock analysis to /overstock
   - TCR device health to /health
   - Device usage to /usage
**User story:** As a user, I can see total cash on hand so that I know the fleet-wide cash position.
**Acceptance criteria:**
1. The widget displays total cash across all devices, formatted as USD with no decimal places.
2. The widget lists the top 3 devices by cash on hand.
3. Each listed device shows device name, branch name, and cash amount.
**User story:** As a user, I can view end-of-day cash trends by region so that I can spot patterns over time.
**Acceptance criteria:**
1. The widget displays a line chart of end-of-day cash totals per region over the last 10 days.
2. One line is shown per region.
3. Tooltip values are currency-formatted; the Y-axis is abbreviated in thousands (k).
**User story:** As a user, I can see ATM over-ordering and its cost so that I can spot inefficiency.
**Acceptance criteria:**
- Flagged ATMs - count of ATMs exceeding the unscheduled order threshold
   - Cost of unscheduled orders - total unscheduled orders multiplied by the configurable per-order cost
2. The widget lists the top 3 flagged ATMs by unscheduled order count, showing device name, branch, and count, in an alert (error) color.
3. When no ATMs are flagged, the widget displays 'None flagged'.
**User story:** As a user, I can see ATMs needing loading or acceptor emptying so that I can prioritize.
**Acceptance criteria:**
1. The 'Need loading' section lists the top 3 ATMs projected to run empty before their next scheduled order.
2. The 'Acceptor emptying' section lists the top 3 ATMs projected to reach bill acceptor capacity, showing days until full (or 'Full now').
3. Each listed device shows device name, branch, and the relevant metric.
4. When a section has no urgent devices, it displays 'None urgent'.
**User story:** As a user, I can see total cash overage so that I can identify overstocked devices.
**Acceptance criteria:**
1. The widget displays total cash overage (USD) across flagged devices, accounting for per-device acceptable-discrepancy rules.
2. The widget shows the flagged device count and the top 3 worst average discrepancies.
3. Each listed device shows device name, branch, and average discrepancy in a warning color.
4. When no devices are flagged, the widget displays 'None flagged'.
**User story:** As a user, I can see TCR device health status so that I can act on issues.
**Acceptance criteria:**
1. The widget displays summary chips for Downtime, Maintenance, and Proactive counts, calculated for TCR devices only using their configurable thresholds.
2. The widget lists the top 3 TCR devices with the longest current downtime, formatted in hours and minutes.
3. When no devices are in extended downtime, the widget displays 'No devices in extended downtime'.
**User story:** As a user, I can see the least-used devices so that I can evaluate utilization.
**Acceptance criteria:**
1. The widget lists the 5 least-used non-coin-dispenser devices over the last 90 days by transaction count.
2. Each listed device shows device name, branch, and transaction count.
````

## 45. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-context.md #0

Score: 1.000

````text
---
id: BUS-KIN-CI-001
title: Business Context
artifact_type: business-context
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Objective"
  - "SRC-CONF-CIR-001 §Background"
last_updated: 2026-10-28
review_due: TBC
---
**Source-backed.** `SRC-CONF-CIR-001` states the following and nothing more about the business context:
**Objective.** Define the requirements for the Cash Intelligence Dashboard, an at-a-glance landing page that summarises cash operations across all views and links to each detailed page.
**Background.** The Cash Intelligence prototype (cash-analytics) presents a Dashboard composed of seven clickable summary widgets. Each widget summarises a deeper page and is driven by configurable thresholds defined in Settings. The page documents the Dashboard requirements and the default threshold settings that drive widget calculations.
**Not stated in source:** business problem statement, target customers or institutions, commercial drivers, success measures, timeline. These remain open (see `02-requirements/assumptions-dependencies-open-questions.md`).
The user-story wording indicates the intended users are cash operations users, service coordinators, analysts, admins and contracted service providers at a financial institution operating ATMs and TCR/TCD devices across regions and branches/sites (see `personas-and-roles.md`).
````

## 46. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-roles-and-access-control.md #0

Score: 1.000

````text
---
id: REQ-CI-ROLE
title: Requirements — Roles & Access Control
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Roles & Access Control"
last_updated: 2026-10-28
review_due: TBC
---
**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *Roles & Access Control*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.
> Note: the source uses both *TCR Device Health* / *TCR Usage Health* (section headings) and *TCR/TCD Maintenance Status* / *TCR/TCD Usage and Health* (page titles and role-access wording) for the same pages. Both forms are retained as written. See `assumptions-dependencies-open-questions.md` OQ-003.
**User story:** As an Admin, I can access all analytics and configuration so that I can manage the platform.
**Acceptance criteria:**
1. An Admin can access all analytics pages (My institution navigation).
2. An Admin can access the Admin section, including Settings.
3. An Admin's analytics are not restricted by branch/site.
**User story:** As a User, I can view analytics for my assigned branches/sites so that I can do my work within my scope.
**Acceptance criteria:**
1. A User can access all analytics pages (My institution navigation).
2. A User's analytics are scoped to their assigned branches/sites.
3. A User cannot access the Admin section or Settings.
**User story:** As a Service Provider, I can access only the TCR/TCD pages so that I can service the devices I am contracted for.
**Acceptance criteria:**
1. A Service Provider can access only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages.
2. The navigation hides all other analytics pages and the Admin section for a Service Provider.
3. If a Service Provider navigates to any other route, they are redirected to the TCR/TCD Maintenance Status page.
**User story:** As a Service Provider, I can see only the device models I service so that I only work within my contracted scope.
**Acceptance criteria:**
1. A Service Provider sees only devices whose model is in their serviced models (provided by the host system).
2. This model scoping applies to the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages.
3. If a Service Provider has no serviced models, they see no devices (fail-closed).
4. All other roles (Admin, User) are not model-scoped and see every device model.
````

## 47. 1492375953:cash-intelligence-golden-repo/cash-intelligence/architecture/open-questions.md #0

Score: 1.000

````text
---
id: ARC-KIN-CI-109
title: Cash Intelligence architecture — 16. Open questions
artifact_type: open-questions-register
status: draft
content_state: open-question
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-XR-TDD-001"
  - "SRC-JIRA-BAP-001"
  - "SRC-CI-RES-001"
last_updated: 2026-11-21
review_due: TBC
---
> **Open questions of the approved architecture (DEC-006, DEC-013).** Generated output carries these forward and never
> answers them. The business open questions (`OQ-*`), dependencies and assumptions are in
> `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md`.
The architecture added on 2026-11-03 (content state *approved-design*, DEC-006) answers some of the questions above in part. Each OQ
stays open until its accountable owner accepts the answer; Astra flows must carry both the question and the proposal.
| OQ | Architecture's answer | Remaining open | Where |
|---|---|---|---|
| OQ-002 | The host is KBOP: CI is launched from the KBOP shell with Auth0 tokens. KBOP tokens carry no product-role, branch or provider claims (Q1), so CI holds roles, branch scope and provider scope in R1; KBOP's `roles` claim is kept only as an audit snapshot | Source of serviced device models and how service providers are modelled (Q2); claim timeline (Q1) | `products/cash-intelligence/architecture/identity-and-access.md` |
| OQ-005 | Freshness tiers (§4), volumes and retention (§14), deployment and scaling limits (§14.2) | Freshness target per page (Q5); performance, availability, accessibility and browser targets are not stated anywhere | `products/cash-intelligence/integrations/freshness-options.md`, `products/cash-intelligence/data/physical-design-volumes-and-retention.md`, `products/cash-intelligence/architecture/deployment-and-scaling.md` |
| OQ-006 | Crossroads stack (Kotlin/Ktor services on EKS, React micro-frontend), MySQL 8 with one database and bucket per tenant. TCR data from Link/S4 through iQ; ATM data from Cash Optimizer through a bank-side connector | Database hosting (Q21); iQ feed agreement (Q3); Crossroads rulings (Q35, Q36, Q43) | `products/cash-intelligence/architecture/platform-and-services.md`, `products/cash-intelligence/architecture/crossroads-platform-fit.md`, `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` |
| OQ-009 | Pluggable forecasting with run history: Cash Optimizer forecasts for ATMs, a day-of-week baseline computed by CI for TCRs | Usage convention (Q32) | `products/cash-intelligence/data/forecasting.md` |
| OQ-010 | Alerts go through an outbox and are sent by CI's `jobs` service after commit; reminders until resolved | Email sender and Crossroads ruling (Q13, Q35b); which time zone is "client local time" (Q42) | `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` |
Raised by the architecture. IDs `Q1`–`Q59` are the architecture's own and are cited as `§16 Qn` in the
architecture files. "Answered" rows record a resolution found in a registered source; the rest are open.
| # | Question | Owner | Design impact |
|---|---|---|---|
| Q1 | **Answered (`research/35`):** host = KBOP (shared Auth0 tenant; CI has its own Auth0 application and API audience; launched from the App Launcher, whose CI tile appears only for FI users whose FI holds an active licence for a SKU on CI's KBOP Product; the launcher only opens CI's URL). Tokens carry no branch, serviced-model or product-role claims, so CI holds roles, branch scope and provider scope in R1 (§11). Remaining: when do KBOP or Crossroads (Auth0 FGA or organization roles, Contract 16) emit roles and scope attributes as claims, and under what names? | KBOP / Crossroads | `acc.v_user_*_scope` inputs (§11, §12) |
| Q2 | Source of serviced device models; provider scope by model (requirement) or by device (Link)? Are FLM/CIT/service vendors KBOP Partners (CI owns partner → FI and partner → model grants), or FI users per FI? KBOP e-mail addresses are unique across the platform and a user belongs to one FI or partner, so "FI users per FI" means one address per FI for each vendor technician | Product / KBOP | `acc.service_provider_model` vs device-level; `service_provider.host_entity_ref` |
| Q3 | iQ team: is every target bank's Link syncing to iQ? Which AWS account and region does iQ run in? iQ has no immutable client id (S4 sends the client name; verified in code): will iQ add one, or notify CI of renames? Confirm the Kafka topic (`s4-sync-table` appears only in code comments), its key, payload and retention, and whether CI can have its own consumer group. Do deletes appear on Kafka, and can iQ keep a delete marker in Mongo (it drops them today, and closes deleted open downtime at its own processing time)? May CI import `cfmservicerecord` (Cassandra) once at onboarding? Who populates `s4_sync_cfm_error_code`? Link/S4 team: change-track and sync `cfm_conf_cluster` (safe columns only), `cfm_conf_peripheral_device`, `cfm_error_code`, `cfm_device_error_state` and `cfm_device_live_downtime`; carry deletes beyond devices; stop syncing `cfm_email_setting` | iQ team / Link team | §4 TCR source; error catalog, coin links, kiosk tagging; CSV until then |
| Q4 | ATM transaction counts: is `SSTRMM.EJ_TRANSACTIONS` available per FI and acceptable with a strict allowlist? Until it is confirmed for a tenant, **the R1 default** is that ATM Usage ranks by amount (`txn_count_source = 'none'`) and shows that it does; Product signs off the default | Architecture / ESQ / Product | §7.3 `txn_count_source` |
| Q5 | Freshness SLA per page. Proposal for R1 (§4 Real-time behaviour): Tier B (5–15 min) for TCRs, the last approved EOD for ATMs (CO has no intraday data), and change notifications pushed after each feed run. Accept it? Do any pages need intraday trends (optional device × hour table)? | Product | §4 |
| Q6 | Scheduled vs unscheduled: The design follows the requirement (weekday match, current schedule). Accept that biweekly/monthly off-weeks count as scheduled, or adopt the anchor-date rule? And how should CO `RunType` be reconciled? | Product | `v_cash_order_classified` |
| Q7 | Who signs off the merged region/branch/site hierarchy per tenant at onboarding? | Product / Implementation | §6 xref workflow |
| Q8 | Is "Access usage" = Link side 2 (remote-initiated)? | Link team | §7.3 |
| Q9 | Proactive rule severity: a minimum (≥) filter, or the rule's own label? Low/Medium/High = 1/2/3? | Product | `severity` rule parameter (§10.2) |
| Q10 | Sign-off on the activity categories, esp. vault transfers (VSell/VBuy) and the ambiguous aliases (Deposit, Deliver, DispAccept, HoldupDisp, Inventory, Reject) | Product / Link team | `ingest.activity_map` |
| Q11 | Data retention per §14 | Product + **Legal** | Partition windows |
| Q12 | Persist order recommendations for audit? | Product | Optional `ops.order_recommendation` |
| Q13 | Alert email provider, and the fallback if Crossroads rules that ci-service may not send directly (Q35b): an approved Kinective sender (for example SES under the platform's account) called the same way. Needed before R1 scope freeze, because alerts are an R1 requirement | Platform / Crossroads | `ops.alert_dispatch` sender |
| Q14 | Fleet sizes and device mix of early adopters. Measured: one 5,000-device FI with 25 months of history is 13.5 GB and meets the warm page targets; cold pages need SSD-class storage and a buffer pool for the hot ~90 days (§14). Is any early adopter larger? | Product | §14 sizing |
| Q15 | Add multi-tenancy, per-tenant retention and legal hold, and offboarding/export terms to the PRD's non-functional requirements | Product | §14.1; no DDL change |
| Q16 | ATM bill-acceptor **fill** has no source in CO. Is there one (EJ admin events? RMM?), or are BAP-69 days-until-full, the ATM acceptor table, its summary card and the dashboard "Acceptor emptying" section descoped for ATMs in R1? And is admin entry acceptable for acceptor capacity? **Decide before R1 scope freeze** | Product / CO team | `acceptor_capacity_*`; ATM `days_until_full` stays NULL until answered |
| Q17 | Is CO `PrvDayEnd` on a row dated *LoadDate* the EOD of *LoadDate* or *LoadDate − 1*? Zone of `ForecastDate`? (`CashRefillDate` is closed: UTC, shifted by `TermOffset`, §7.4) | CO team | `cm_prvdayend_offset_days`; date rules |
| Q18 | `Cash_Mode = Bill_Count`: balances, forecasts and order amounts are counts (verified in code); positions are inferred to be counts. Confirm positions, and the units of loads (manual and auto) | CO team | Count conversion (§5.2) |
| Q19 | Uptime: business-hours (iQ's rule, used here) or wall-clock? The 97% cutoff depends on it, and the cutoff value itself is unconfirmed | Product | §8 |
| Q20 | Monthly schedules: "same weekday each month" needs a week-of-month; or define monthly differently. Multi-day weekly schedules (Mon+Thu) are supported as a superset of the requirement's single day — confirm the Settings UI should allow them | Product | `rule_replenish_schedule` |
| Q21 | MySQL is decided; hosting is open: AWS (RDS or Aurora MySQL 3) or Oracle Cloud (MySQL HeatWave). Oracle Cloud puts a cross-cloud hop between CI's services on EKS and their databases and is outside Crossroads' AWS-only topology (R-36). Crossroads also lists the engine as open (TDD:392, 405) and its Flyway runner assumes one engine: the platform's provisioning, credential broker, fleet runner and backups must support MySQL for ABS databases (Crossroads finding F9) | Architecture / Crossroads | Network, backup, DR; no schema change (§15) |
| Q22 | **Decided:** one tenant per session, with an in-app tenant switcher for partner users; the tenant list comes from `ci_catalog.service_provider_tenant` (KBOP gives a partner user only the partner id) | Product | §11 token validation step 3 |
| Q23 | ATM order recommendations sum CO's daily high-quantile forecasts, a conservative (high) bias. Accept it, or use a CI mean model for ATMs in recommendations (`model_selection` per purpose)? | Product | §9.3 |
| Q24 | Should one service record clear every flag type for the device (today it clears its own type)? Should the dashboard's longest-downtime widget exclude acknowledged episodes, as the detail page does? | Product | §10.3, §8 |
| Q25 | Phone on the Profile page: KBOP has none. Keep it as a CI-owned optional entry, or drop it? | Product | `acc.app_user.phone` |
| Q26 | Kinective staff (`SYSTEM_ADMINISTRATOR`, `KINECTIVE_EMPLOYEE`): no FI data (default), or support access to a chosen tenant with a reason, time limit and audit? | Product + **Legal** | §11 |
| Q27 | KBOP has no per-product access switch in code. A user disabled in KBOP is blocked in Auth0 (no new login or refresh), a deleted user is removed from Auth0, and an FI that loses its licence is disabled nightly with its users; KBOP sends no events. Does KBOP plan a per-product switch? Until then CI's exposure after a KBOP disable is bounded by the access-token lifetime (≤ 30 min), and `app_user` needs a retention rule | Product / KBOP | §11; `app_user` retention |
| Q28 | **Answered (`research/36`):** the launcher refuses partner users, so Service Provider users use CI's URL and Universal Login. CI's Auth0 client must also be enabled on any partner enterprise connection (Q33) | Product / KBOP | §11 |
| Q29 | Storage on the chosen platform (Q21): can it provide SSD-class storage at ≥ 3,000 sustained IOPS and a buffer pool sized for each tenant database's hot working set on shared infrastructure, with buffer-pool warm-up at restart? | Architecture / DBA | §14 storage sizing; no schema change |
| Q30 | Maintenance rules (preventative, proactive), replenish schedules and acceptable-discrepancy rules are assigned to devices, so a region-wide rule becomes one row per device (one test tenant went from 2,261 to 7,189 assignments) and a new device needs an explicit assignment. Keep device-only targets, or allow a location target that covers its devices, present and future? | Product | `cfg.rule_assignment` CHECK; rule evaluation |
| Q31 | `Bill_Count` tenants: deposits on a hopper with no denomination in the bin profile are note counts with no face value. Show them as "n notes of unknown value" (the design), require an admin-entered face value or mix for such hoppers, or quarantine them? | Product / CO team | `deposited_unvalued_count`; ATM usage and EOD pages |
| Q32 | Conventions no requirement states: loaded = Σ deposited and removed = Σ dispensed over load, remove and vault-transfer rows, correction = Σ (deposited − dispensed); `notes_moved` counts every row except duplicates and quarantined rows; the not-divisible tolerance is $0.005; days until empty = first forecast date where cumulative dispense ≥ dispensable inventory; recycler current inventory follows iQ's rule even when `cfm_live_device_inventory` lags the book. Also: is "usage" in the order recommendation (predicted usage − inventory) and the rebalance target (average daily usage × days) gross dispense, or dispense − deposit for recyclers? And may the order dialog's range exceed the forecast horizon (§9.1)? Confirm each | Product / Architecture | §5.2, §7.1, §7.3, §9 |
| Q33 | KBOP registration prerequisites: (a) CI is a PUBLISHED KBOP Product carrying CI's SKUs — otherwise a CI-only customer is not a KBOP FI and the nightly licence reconciliation disables its users; (b) CI's Auth0 client id is in user-service `AUTH0_ENABLED_CLIENTS` in every environment (KBOP overwrites a connection's enabled clients with that list), otherwise FI and partner enterprise-SSO users cannot sign in to CI; (c) CI's client has a user grant on CI's API, and on `https://kbop-api` if it hosts the launcher widget; (d) how the page obtains the widget token | Product / KBOP / DevOps | §11; go-live |
| Q34 | Tenant definition (§1): a tenant is the organisation that manages the cash and subscribes to CI. For ESQ customers, is the CI tenant the ESQ client or the ESQ tenant? When a processor that serves several banks is the tenant, is an optional grouping level above region needed (pages per served bank, users limited to one bank)? Can a served bank ever be its own tenant for the same devices (one device belongs to one tenant)? Crossroads must model such a processor as an institution, not a partner | Product / Crossroads | §1, `ref.location`, §14.1 |
| Q35 | Crossroads rulings (findings in `research/39` §11): (a) does an ABS with no journeys in R1 pass the go-live gates (gate 6, workflows in the catalog)? (F2) (b) may ci-service send email directly, given the fit table expects email egress through the gateway (TDD:1027)? (F3, Q13) (c) Step 6 says an ABS with its own read model still records outcomes in Datava (TDD:946): must CI write breach outcomes with `datava.recordOutcome`? (F2) (d) **Decided by CI** (TDD:922 makes it the ABS's choice): activation needs no approval in R1 (§10.1). (e) if breaches later become journeys with work items, a resolved breach has no clean withdraw (F4) (f) does the Config Service run CI's preview evaluator by calling CI, which makes ci-service a gateway target (F11)? | Crossroads / Datava team | §2a, §10, §12 |
| Q36 | Connection layer for hundreds of tenant databases: bounded per-tenant pools or a proxy (R-34, F1)? A per-tenant credential rules out sharing one proxy connection across tenants. Does the credential broker issue role-specific credentials per deployment unit (CI needs `api`, `jobs`, ingest and maintenance accounts, §11, §13)? Can any of `ci_catalog` (tenant directory, licences, entitlement status) live in the Crossroads control plane instead? (F6) | Crossroads / Architecture | §14.1 connections; no schema change |
| Q37 | Kiosk recyclers arrive as TCRs through Link/S4 (`research/37`). (a) Should R1 TCR pages include, label or exclude them, and does R2 want a kiosk device family? (b) Kiosk+Serve team: does every Genix/Nomadix build post cash journals to S4 `/journal`, and which setting gates it (`AspynS4AuditingEnabled`?) (c) Which S4 model aliases are the NEXT/NEXT² recyclers? (d) Can the hub-cluster sync (Q3) carry `cluster_type` and the template type, to classify kiosks and set `hub_mode`? | Product / Kiosk+Serve team / Link team | `ref.device.is_kiosk`, `hub_mode`, §12 |
| Q38 | Does a device-down episode also send alerts and reminders, or only the maintenance rules (requirement)? | Product | §10.3 |
| Q39 | Scope enforcement: keep page reads as scoped SQL with a repository check and a nightly digest audit (§11), or move them to `SQL SECURITY DEFINER` procedures taking `p_user_id`, with an EXECUTE-only API account, which makes a missed scope join impossible but costs flexibility in paging and exports? Recommended: procedures for every page read and export. **Closed by DEC-028 (2026-11-21):** page reads stay scoped SQL in the service, through read repositories that take the session user; the database holds no procedures | Architecture + **Legal** | §11 grants |
| Q40 | Overstock: does the configurable `overstock_lookback_days` or the page's Period pill drive the flag? How is "the branch as a whole is not overstocked" computed (proposal: the summed device rule over the branch's devices with summed acceptable amounts)? In the EOD CSV and audit report, is an unlinked coin dispenser's cash shown as a branch-level "Unlinked coin" row (§7.3a)? | Product | §7, Overstock and Branch Cash Positioning pages |
| Q41 | Device Health flags devices by the default notes-moved (400,000) and error (5 in 7 days) thresholds, but in the design these are only new-rule defaults, so a device on no maintenance rule is never flagged. Seed a tenant-default preventative and proactive rule assigned to every TCR at onboarding, or keep flagging to assigned devices only? | Product | §10.2 defaults |
| Q42 | Alert and reminder times are "client local time": the design uses the rule's zone, else the tenant's. Confirm, rather than the recipient's or the branch's zone | Product | §10.3 |
| Q43 | CO connector ingress. Decided (DEC-025): the route and the pattern, that is, the connector reaches ci-ingest through the Crossroads Ingress Gateway on a direct service route, as the Fraud Review Portal's bank agent does. The interface itself (§5.5) is proposed. Still to confirm with Crossroads: that a direct route without the ingress topic (`crossroads.ci.ingress.v1`, Data Triage, TDD:517) is accepted, and when the gateway decision (ADR-024, D-19) is accepted; the `config/ingress/` format; who creates the per-connector client, and how its secret is handed to the bank and rotated; whether a client-credentials token carries the institution claim, and how a connector serving several institutions is handled; the gateway's body-size and idle limits, and whether large batches must use pre-signed uploads (TDD:856); whether the gateway strips client-supplied institution headers; per-institution rate limits. Still to design in CI: how the connector is packaged, installed, updated and operated at a bank (F10) | Crossroads; architecture owner | §2a CO connector; §5.5 |
| Q44 | Change signal between replicas (§14.2): CI polls `ci_catalog.change_signal` every 2 s, which needs no new infrastructure and adds up to 2 s to live updates and alert wake-ups. Does Crossroads offer a sanctioned pub/sub for intra-ABS signals (platform Kafka topics are for envelope events through the SDK, TDD:379, 990), and is 2 s acceptable for the freshness target (Q5)? | Crossroads / Architecture | §14.2; no schema change |
| Q45 | `ci_catalog` outage (§14.1): both services keep serving known tenants from cache while the catalogue is unavailable, so a tenant frozen, offboarded or re-routed during the outage keeps working until the cache refreshes, and the TTL is not stated. Choose: fail closed on tenant status and routing at once, or set a maximum staleness (proposal: 5 minutes, after which logins and routing stop and quarantine) and state the cache TTL | Architecture + Security | §14.1, §14.2 |
| Q46 | `cfm_email_setting` credentials are already copied into iQ, including the test database (§13). Stopping the sync leaves those copies. Who rotates the affected credentials, purges the iQ copies, and decides whether it is a reportable security incident? | Link/S4 and iQ owners, Security, **Legal** | §13 |
| Q47 | Settings ranges: Crossroads Contract 9 needs a published range for every numeric field, but the Settings stories give none for `overstock_avg_discrepancy_amount`, `branch_cash_variance_pct`, `branch_rebalance_target_days`, `default_notes_moved_threshold`, `default_error_frequency_7d`, `default_vault_total`, `rebalance_min_working_balance`, `uptime_healthy_pct`, `side_imbalance_pct`, `cm_prvdayend_offset_days`, `forecast_stale_days`, or the rule parameters `notes_moved_threshold`, error count, `amount` and `minimum_amount`. Set a minimum, maximum and step for each before the schema is registered | Product | §10.1, §10.2 |
| Q48 | Browser route to ci-service: ci-service has no public URL (D-24), and the Ingress Gateway carries data ingress. How do the micro-frontend's calls from the KBOP shell reach ci-service (a shell API proxy, a Crossroads route, or an internal load balancer behind the shell's domain), and which token audience does ci-service accept? **Partly answered by the micro-frontend template (SRC-XR-MFE-001):** one server per micro-frontend serves the bundle and `/api/v1`, and its server library's default audience is KBOP's `api.kbop` (Q1 assumed a CI API audience). Still open: how the shell's origin reaches that server in each environment, and which audience CI accepts. | Crossroads / KBOP | §2a, §11 |
| Q49 | Does Crossroads ship local test doubles for the Foundations SDK, the Config Client and the token issuer, or a local kit for ABS development? CI uses them instead of its own stand-ins (§14.3) **Partly answered (SRC-XR-MFE-001):** the template's server library has a development token mode (unsigned tokens) and test helpers (`crcommons-mfe-testing`); there is no local Config Service or token issuer, and no local kit (`crossroads-docker` does not exist yet). Platform services are to be reached through a Crossroads services SDK (Q62), so the test doubles that matter are the SDK's. | Crossroads | §14.3; no schema change |
| Q50 | The Flyway fleet runner is one Kubernetes Job per ABS deployment unit (TDD:402), but CI's units share one database per tenant. Confirm one migration job per ABS for the tenant changesets, run before any unit rolls out, and that CI's own job migrates `ci_catalog` | Crossroads | §14.1, §14.3 |
| Q51 | If S4 replaces the cassette XML with child tables: will iQ sync and store the new tables, deletes included, and on what timeline? Without that CI gets no denomination detail for the clients that switch. Is there a rollout notice, and does each client switch on one date? | iQ team / Link/S4 team | §5.4 |
| Q52 | Notice period: will the iQ, Link/S4 and CO teams give notice before changing a table or field CI reads, and which CO versions are in the field now? | iQ, Link/S4, CO teams | §5.4 |
| Q53 | Contract tests: will the iQ, Link/S4 and CO teams run CI's contract tests in their pipelines, and can CI read a development iQ and CO instance to check its simulators? | iQ, Link/S4, CO teams | §5.4, §14.3 |
| Q54 | Corrections: CI never edits a fact by hand, and a source correction reaches CI through the recompute. When a source figure is wrong and the source will not correct it (a deposit recorded as $2,000 that was $1,000), should CI offer a user-entered compensating adjustment (an `ops` record with reason and approver, shown separately and audited), or must every correction be made at the source? | Product + **Legal** | §5.3, §7 |
| Q55 | FI mergers and client renames: on a merger, keep the absorbed tenant's history read-only in its own database, or reload it into the survivor? Will Link adopt the Kinective ID as its client key, and when? | Product / Link team | §14.1 |
| Q56 | Long-term history: CI keeps 25 months of daily facts and 45 days of staging and relies on iQ keeping raw history (P2). If iQ is retired or its retention changes, where does raw history live (cold storage in the tenant's bucket, or a platform data lake)? How long must data be kept (Legal), and how much history do analytics and prediction need (Product; working assumption: no more than a year for prediction)? | Product, **Legal**, Crossroads | §14, P2 |
| Q57 | Shared data across ABS products: will Crossroads hold one client data store that every ABS reads, or does each ABS keep its own? Where do line-level transaction journals and check images live (a separate journal service), so CI stays free of check images and card data? | Crossroads / Architecture | §1, §14.1 |
| Q58 | DR targets and cost: set RPO and RTO with DevOps, confirm the regions (us-west-2 primary, us-east-2 secondary) for every store including the database hosting choice (Q21), and produce the cost model for one database per tenant (cluster sizing, per-tenant overhead, storage, backups) for product budget approval | Architecture + DevOps + Product | §14.1, §14.2 |
| Q59 | Service-record attachment types: the requirement accepts PDF, DOC, DOCX, JPEG and PNG. Confirm with Security and Product whether legacy DOC (binary, macro-capable) stays accepted, and the size limit | Security + Product | §13 |
| Q60 | Prism React and React 19: `@kinective/prism-react` 3.0.0 declares `react ^18`, while the KBOP shell platform and the micro-frontend template use React 19 (19.2). The template vendors a patched Prism copy (React 19 fixes) that it says was copied from the Cash Intelligence prototype's `prism/`, and the prototype is excluded (DEC-002, DEC-019). Will UX publish a prism-react that declares React 19 (preferred), and until then does CI build against the published 3.0.0 or the template's vendored copy? **Partly answered (DEC-023):** until a published prism-react supports React 19 and has the rail-panel Sidebar, and Crossroads' web half is moved to that published API, CI uses the template's vendored copy as Crossroads ships it (a narrow exception to DEC-002 and DEC-019), as the Fraud Review Portal does; Crossroads' web half `crcommons-mfe-web` 0.5.0 is written against that copy's API. Still open: when UX publishes that release and Crossroads moves `crcommons-mfe-web` to it. | UX / Crossroads | `frontend/`; DEC-017 |
| Q61 | Crossroads libraries: where and when are `crossroads-commons` (Maven `io.kinective.crcommons`, npm `@kinective/crcommons-mfe-web`) and `crossroads-dependency-catalog` published (JFrog), and how stable are they (the template is marked subject to change, and on 2026-11-19 `crossroads-commons` `develop` required dependency catalog 0.4.0 while the template required 0.5.0, with no tags)? The `@kinective` npm scope then comes from two repositories, Prism's `kux-npm-dev-local` and Crossroads' own, so one virtual repository or scoped routing must serve both | Crossroads / DevOps | §14.3 local development; the CI pipeline |
| Q62 | The Crossroads services SDK (DEC-022): when is it delivered, which platform services does it cover (CI needs the Platform Config Service in R1, and event publishing only if breach events are published later), is it the TDD's Foundations SDK, does it grow out of `crossroads-commons` (its Config Client) or stand apart, and does it ship local test doubles? Until then CI's local adapters stand in (code repository `TEMPORARY-MEASURES.md`) | Crossroads | §2a, §10.1, §14.3; no schema change |
| Q63 | CO version detection (§5.4): Cash Optimizer's database has no version marker. How does the CO connector detect a bank's CO version: a fingerprint of the allowlisted columns and their types read from the catalogue (what the R1 harness does), a version table or setting CO could add, or the version recorded at onboarding? An unknown version fails closed either way. Q52 asks which versions are in the field | CO team / architecture owner | §5.4; the CO connector |
| Q64 | Crossroads Contract 17 asks for `institutionId` in every operation of an ABS API. CI's contract carries no institution in its operations: an FI user's institution comes only from the verified token, and a partner user's from the `CI-Tenant` header checked against the partner's grants (§2b, §11), because an institution taken from the request is the risk §11 guards against. Does Crossroads accept the token-bound institution as meeting Contract 17, or must the operations carry `institutionId`, checked against the token? (`x-pii` on every string field is met.) | Crossroads | §2b; `ci-service-api.openapi.yaml` |
| Q65 | With business logic in the services (DEC-028), the `api` account holds INSERT, UPDATE and DELETE on the access, rule and operational tables it writes, instead of EXECUTE on audited procedures. A defect or an injection in ci-service could then change a role, a rule or a scope row without the role check or the audit row; the history triggers would still record the change, without its actor. Is that acceptable with the controls of §11 (one write layer, per-table grants, history triggers, the anchored audit head of §13)? | **Legal** + Security | §11 grants; §13 |
| Q66 | History tables are written by triggers, so they also record changes made outside the services (support or break-glass SQL); that is the main reason triggers stay in the database (DEC-028). Must history keep capturing such changes? And is the daily anchoring of each tenant's audit chain head in the locked archive (§13) enough to make a rewrite of the log and its head detectable? | **Legal** + Security | §13; §15 versioning |
| Q67 | The Crossroads design lists the database engine as open (D-22; its risk R-36 names CockroachDB or RDS PostgreSQL on AWS as the standing standards), while CI's design is MySQL 8.4 (DEC-009). Which engine will the platform provision for CI, and does the fleet runner create the per-tenant roles and grants of §14.2? | Crossroads | DEC-009; §14.1; §14.2; §15 |
The KBOP source answers the launch, claim-format, partner, lifecycle and branch questions (`research/36` §3). Still
open:
````

## 48. 1492375953:cash-intelligence-golden-repo/docs/file-inventory.md #0

Score: 1.000

````text
Generated 2026-10-28; updated 2026-12-01. Markdown and YAML files only; `.gitkeep` marks scaffold folders that are intentionally empty because the source has no content for them.
| Path | Bytes | Content state |
|---|---|---|
| `README.md` | 7821 | derived |
| `astra.yaml` | 5072 | manifest/convention |
| `docs/architecture-context-pack.md` | 5288 | derived |
| `docs/draft-status-and-gaps.md` | 2591 | derived |
| `docs/file-inventory.md` | 10212 | derived |
| `docs/minimum-brd-context-pack.md` | 2461 | derived |
| `docs/source-authority-and-provenance.md` | 2319 | derived |
| `docs/test-harness-context-pack.md` | 2472 | derived |
| `global/00-control-plane/artifact-status-model.md` | 946 | derived |
| `global/00-control-plane/golden-repo-charter.md` | 1433 | derived |
| `global/03-engineering-architecture/crossroads-abs-obligations.md` | 5136 | source-backed |
| `global/03-engineering-architecture/prism-accessibility.md` | 7102 | source-backed (verbatim Prism) |
| `global/03-engineering-architecture/prism-agent-instructions.md` | 7664 | source-backed (verbatim Prism) |
| `global/03-engineering-architecture/prism-availability.md` | 4094 | derived |
| `global/03-engineering-architecture/prism-design-rules.md` | 39106 | source-backed (verbatim Prism) |
| `global/03-engineering-architecture/prism-naming-and-casing.md` | 5886 | source-backed (verbatim Prism) |
| `global/03-engineering-architecture/prism-ui-layer.md` | 10114 | derived |
| `global/04-security-privacy-regulatory/context-handling-baseline.md` | 1311 | derived |
| `global/05-data-ai-governance/source-grounding-and-ai-output-standard.md` | 960 | derived |
| `global/08-approved-patterns-templates/prism-build-stage-pattern.md` | 5851 | proposed |
| `global/08-approved-patterns-templates/retrieval-friendly-content-pattern.md` | 906 | derived |
| `products/cash-intelligence/architecture/api-contract.md` | 11457 | approved-design |
| `products/cash-intelligence/architecture/architecture-overview.md` | 15264 | approved-design |
| `products/cash-intelligence/architecture/audit-and-security.md` | 9204 | approved-design |
| `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` | 108990 | approved-design |
| `products/cash-intelligence/architecture/crossroads-platform-fit.md` | 15953 | approved-design |
| `products/cash-intelligence/architecture/deployment-and-scaling.md` | 9186 | approved-design |
| `products/cash-intelligence/architecture/extension-points.md` | 3974 | approved-design |
| `products/cash-intelligence/architecture/identity-and-access.md` | 20554 | approved-design |
| `products/cash-intelligence/architecture/open-questions.md` | 29649 | open-question |
| `products/cash-intelligence/architecture/repositories-and-local-development.md` | 9430 | approved-design |
| `products/cash-intelligence/architecture/platform-and-services.md` | 6569 | approved-design |
| `products/cash-intelligence/architecture/tenancy-and-deployment-model.md` | 17239 | approved-design |
| `products/cash-intelligence/data/breaches-alerts-and-user-inputs.md` | 16551 | approved-design |
| `products/cash-intelligence/data/cash-facts.md` | 21350 | approved-design |
| `products/cash-intelligence/data/configuration-and-rules.md` | 13591 | approved-design |
| `products/cash-intelligence/data/data-processing-flow.md` | 14653 | approved-design |
| `products/cash-intelligence/data/ddl-deviations.md` | 4983 | approved-design |
| `products/cash-intelligence/data/device-health.md` | 4541 | approved-design |
| `products/cash-intelligence/data/forecasting.md` | 9154 | approved-design |
| `products/cash-intelligence/data/lineage-register.md` | 27164 | approved-design |
| `products/cash-intelligence/data/mysql-implementation-patterns.md` | 10222 | approved-design |
| `products/cash-intelligence/data/physical-design-volumes-and-retention.md` | 5879 | approved-design |
| `products/cash-intelligence/data/reference-data.md` | 16767 | approved-design |
| `products/cash-intelligence/data/schema-map.md` | 10918 | approved-design |
| `products/cash-intelligence/domain/domain-model.md` | 2914 | derived |
| `products/cash-intelligence/domain/page-and-widget-catalog.md` | 2014 | derived |
| `products/cash-intelligence/integrations/freshness-options.md` | 7399 | approved-design |
| `products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md` | 41383 | approved-design |
| `products/cash-intelligence/product-manifest.yaml` | 385 | manifest/convention |
| `products/cash-intelligence/strategy/product-overview.md` | 1251 | source-backed |
| `projects/branch-automation-cash-intelligence/00-governance/project-charter.md` | 959 | derived |
| `projects/branch-automation-cash-intelligence/00-governance/source-intake-status.md` | 1546 | derived |
| `projects/branch-automation-cash-intelligence/01-business-product/business-context.md` | 1487 | source-backed |
| `projects/branch-automation-cash-intelligence/01-business-product/business-rules.md` | 6032 | source-backed |
| `projects/branch-automation-cash-intelligence/01-business-product/glossary.md` | 3714 | derived |
| `projects/branch-automation-cash-intelligence/01-business-product/personas-and-roles.md` | 2089 | source-backed |
| `projects/branch-automation-cash-intelligence/01-business-product/scope-and-boundaries.md` | 1666 | derived |
| `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` | 11704 | derived |
| `projects/branch-automation-cash-intelligence/02-requirements/default-threshold-settings.md` | 2200 | source-backed |
| `projects/branch-automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md` | 4996 | source-backed |
| `projects/branch-automation-cash-intelligence/02-requirements/req-atm-usage.md` | 3970 | source-backed |
| `projects/branch-automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md` | 4883 | source-backed |
| `projects/branch-automation-cash-intelligence/02-requirements/req-cash-order-management.md` | 5880 | source-backed |
| `projects/branch-automation-cash-intelligence/02-requirements/req-current-device-inventory.md` | 4415 | source-backed |
| `projects/branch-automation-cash-intelligence/02-requirements/req-dashboard.md` | 5641 | source-backed |
| `projects/branch-automation-cash-intelligence/02-requirements/req-historic-eod-inventory.md` | 4895 | source-backed |
| `projects/branch-automation-cash-intelligence/02-requirements/req-overstock-analysis.md` | 3815 | source-backed |
| `projects/branch-automation-cash-intelligence/02-requirements/req-profile.md` | 1526 | source-backed |
| `projects/branch-automation-cash-intelligence/02-requirements/req-roles-and-access-control.md` | 3081 | source-backed |
| `projects/branch-automation-cash-intelligence/02-requirements/req-settings.md` | 5348 | source-backed |
| `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-device-health.md` | 4854 | source-backed |
| `projects/branch-automation-cash-intelligence/02-requirements/req-tcr-usage-health.md` | 4831 | source-backed |
| `projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md` | 10489 | source-backed |
| `projects/branch-automation-cash-intelligence/03-design-architecture/export-and-report-specifications.md` | 2555 | source-backed |
| `projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md` | 3642 | source-backed |
| `projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md` | 1915 | source-backed |
| `projects/branch-automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` | 7385 | proposed |
| `projects/branch-automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md` | 3834 | derived |
| `projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md` | 13332 | derived |
| `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` | 10403 | proposed |
| `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` | 10312 | approved-design |
| `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md` | 7525 | approved-design |
| `projects/branch-automation-cash-intelligence/05-delivery/harness/source-shapes.md` | 11254 | approved-design |
| `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` | 8214 | approved-design |
| `projects/branch-automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md` | 1430 | derived |
| `projects/branch-automation-cash-intelligence/08-evidence-decisions/decision-log.md` | 19797 | derived |
| `projects/branch-automation-cash-intelligence/08-evidence-decisions/source-index.md` | 7461 | derived |
| `projects/branch-automation-cash-intelligence/08-evidence-decisions/source-records/cash-intelligence-requirements-confluence-v30.md` | 45851 | source-backed |
| `projects/branch-automation-cash-intelligence/08-evidence-decisions/source-records/prism2.0-monorepo-8c4c80bb.md` | 2265 | source-backed |
| `projects/branch-automation-cash-intelligence/project-manifest.yaml` | 710 | manifest/convention |
| `repo-manifest.yaml` | 1120 | manifest/convention |
| `shared/controlled-vocabularies/artifact-status-vocabulary.md` | 437 | derived |
| `shared/controlled-vocabularies/content-state-vocabulary.md` | 959 | derived |
| `shared/schemas/artifact-metadata.md` | 904 | derived |
| `shared/templates/requirement-template.md` | 590 | derived |
| `shared/templates/spec-ui-layer-template.md` | 2767 | proposed |
| `shared/templates/spec-verification-template.md` | 2009 | approved-design |
| `shared/templates/test-case-template.md` | 1560 | approved-design |
Empty scaffold folders: global/01-company global/02-product-portfolio global/06-delivery-quality global/07-integrations-environments global/09-agent-registry global/10-reference-archive products/cash-intelligence/evidence products/cash-intelligence/operations projects/branch-automation-cash-intelligence/07-release-operations projects/branch-automation-cash-intelligence/09-archive
````

## 49. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-current-device-inventory.md #0

Score: 1.000

````text
---
id: REQ-CI-CDI
title: Requirements — Current Device Inventory
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Current Device Inventory"
last_updated: 2026-10-28
review_due: TBC
---
**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *Current Device Inventory*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.
**User story:** As a user, I can see fleet summary stats so that I understand overall inventory at a glance.
**Acceptance criteria:**
- Total devices - count of all devices
   - Total cash in fleet - sum of cash across all devices, formatted as USD with no decimals
**User story:** As a user, I can drill from region to branch to device so that I can explore inventory at any level.
**Acceptance criteria:**
1. The default view level is regions.
2. Drill-down is performed using the breadcrumb navigation: clicking a breadcrumb link or its down-arrow opens a picker menu.
3. At the regions level, a region picker menu lists all regions; selecting one drills into its branches.
4. At the branches level, a branch picker menu lists the selected region's branches; selecting one drills into its devices.
5. The user can jump directly to any region or branch via these menus.
6. A breadcrumb path ('All regions > Region > Branch') allows navigating back up to any level, and each level displays a count chip.
7. The device level does not drill down further.
**User story:** As a user, I can see inventory broken down by denomination so that I understand cash composition.
**Acceptance criteria:**
1. The view displays a stacked bar chart where each segment represents a denomination in dollar value.
2. Supported denominations are notes ($100, $50, $20, $10, $5, $1) and coins ($0.25, $0.10, $0.05, $0.01).
3. The Y-axis is abbreviated in thousands (k).
4. The legend shows only denominations present in the current data.
5. Bars are display-only; drill-down is performed via the breadcrumb navigation, not by clicking bars.
6. The chart caption reads 'Use the navigation above to drill down' at region/branch levels and 'Each bar shows denomination breakdown for a device' at device level.
**User story:** As a user, I can hover over a bar so that I can see per-denomination values and the total.
**Acceptance criteria:**
1. Hovering a bar displays a tooltip listing each denomination's dollar value, color-matched to the chart.
2. The tooltip displays a summed Total for that bar.
**User story:** As a user, I can filter by device type so that I can focus on ATMs or TCRs.
**Acceptance criteria:**
1. A Device Type pill selector offers: Both (default), ATMs Only, TCRs Only.
2. The filter applies at all drill levels.
3. Coin Dispensers are always excluded as standalone entries.
**User story:** As a user, I can search by name so that I can quickly find a region, branch, or device.
**Acceptance criteria:**
1. A search box filters the current level's items by name, case-insensitive.
2. The search input clears automatically when drilling to a different level.
**User story:** As a user, I can see a TCR's linked coin inventory included so that totals are complete.
**Acceptance criteria:**
1. Coin Dispensers are not shown as separate entries.
2. A Coin Dispenser's inventory is rolled into its linked TCR.
3. TCR device labels are suffixed with '(+ coins)'.
````

## 50. 1492375953:cash-intelligence-golden-repo/global/03-engineering-architecture/prism-design-rules.md #0

Score: 1.000

````text
---
id: GR-ARC-004
title: Prism 2.0 — Design Rules and Vocabulary (verbatim design.md)
artifact_type: platform-obligations
status: draft
content_state: source-backed
owner_role: Product design owner (TBC)
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-PRISM-UI-001 ai-resources/design.md"
last_updated: 2026-11-19
review_due: TBC
---
> **Verbatim copy, draft.** Everything below this line is ai-resources/design.md from the Prism 2.0 repository
> (`SRC-PRISM-UI-001`, branch `monorepo`, commit `8c4c80bb`, release 3.0.0, blob `885dabf8`), unchanged. It is refreshed
> from the Prism repository on each Prism release and never edited here (DEC-018). Relative links inside it point at
> the Prism repository, not at this one. Where it and the Prism repository differ, the repository wins.
<!-- prism:stamp -->
> **Stamped 2026-11-06.** Describes `@kinective/prism-css` 3.0.0, `@kinective/prism-react` 3.0.0, `@kinective/prism-vue` 3.0.0, `@kinective/prism-contract` 3.0.0, `@kinective/prism-mcp` 3.0.0.
> Ark UI as declared: `@ark-ui/react` `5.40.0`, `@ark-ui/vue` `5.40.0`.
> Registry: `https://kinective.jfrog.io/artifactory/api/npm/kux-npm-dev-local/` (JFrog Artifactory, project `kux`; needs a token). Figma contract 1.0.0, file `Dbh3fLPGHxMLttXZVbpIMs`.
> Generated blocks come from `node ai-resources/build-agent-docs.mjs`; re-run it on every publish.
<!-- /prism:stamp -->
You are building product UI with Prism, Kinective's design system. This file carries the judgment
to compose a screen, the closed vocabulary to build it from, and the list of components with each
one's status in this repository. Install and import instructions are in [`AGENTS.md`](AGENTS.md).
**Values are deliberately absent.** You do not need to know what `bg/primary/default` resolves to:
emit `var(--prism-bg-primary-default)` and the stylesheet resolves it at render time, in whichever
theme and density the page is running. If you need a resolved value for a contrast judgement, ask
`get_tokens` in `@kinective/prism-mcp`; do not inline it.
1. **Bind to the semantic layer, never to a primitive.** The names in [the vocabulary](#the-vocabulary)
   are the whole public API. Primitives (`color/blue/600` and friends) are private.
2. **Never invent a name.** If what you need is not below, stop and ask. A missing token is a
   design-system decision, not an implementation detail.
When these conflict, the higher one wins. Most bad UI comes from resolving a conflict at the wrong
level rather than from not knowing a rule.
1. **Correctness of the data.** Never round, truncate or reformat a number, name or status to make
   a layout work. Change the layout.
2. **Accessibility.** A keyboard path, an accessible name, and a visible focus ring are not
   negotiable against visual preference.
3. **The token and component contract.** Use what exists. A missing token is a design decision,
   not an implementation detail: stop and ask.
4. **Consistency with the rest of the product.** A screen that is locally elegant and globally
   foreign is a defect.
5. **Refinement.** Spacing, alignment, and polish, once the four above hold.
If a requirement is ambiguous and the answer changes the structure of the screen, ask. If it is
ambiguous and only changes a detail, choose the more conservative option and label the assumption.
Do not start by placing elements. Four passes, in order.
**1. Frame the task.** Privately establish who uses this screen, what they are trying to
accomplish, what they need to see to decide, and what they must not be able to do by accident.
Destructive actions, irreversible submissions and money movement change the composition; find them
now, not after the layout exists.
**2. Choose the composition.** Pick the shape from the work, not from a template. A list of things
to triage is not the same screen as a single record to edit, which is not the same as a form to
complete. Reject your first instinct if it is a grid of equal cards: that shape is almost always
the absence of a decision about what matters most.
**3. Build with the vocabulary.** Compose from existing components and semantic tokens. If you are
reaching past the vocabulary, the answer is to ask, not to improvise.
**4. Inspect privately, then deliver.** Run the checklist below. Fix the systemic problems, not the
cosmetic ones. Do not narrate the inspection or hand over a critique; deliver the corrected work.
Sometimes a prototype comes with its own Figma file, sometimes only with a brief. When there is a
file, it becomes the source of truth for **that screen**, but not for Prism. The split:
| The product file owns | Prism owns |
|---|---|
| What is on the screen, in what order, and what it says | Every token: colour, space, size, radius, type, motion, effect |
| The flow between screens | Every component, its variants and its behaviour |
| Copy, content and sample data | Accessibility: roles, names, keys, focus, announcements |
So when the frame and Prism disagree, **use the Prism version and say so**. Build the layout the
frame shows, out of Prism components and tokens, and list every divergence in your handover ("the
frame uses a detached button with a literal blue fill; built as `Button` variant primary"). Do not
quietly pick one.
- **Read the bindings, do not guess them.** If the frame binds a Prism token, use that token. If it
  shows a literal colour or a raw number, that is a divergence to report: find the semantic token
  by role, never by matching the value.
- **A detached or local copy of a Prism component is still that component.** Build the real one.
- **Ignore project-local collections.** Anything marked `(Local)`, or prefixed with the project's
  name, belongs to that product. Never alias a Prism token into it. If the product needs its own
  tokens, give them the product's prefix and declare them on `:root, [data-theme], [data-density]`.
- **Dev Mode code syntax is a hint, not the contract.** The names in [the vocabulary](#the-vocabulary)
  are what exist.
- **A Figma property is not a code prop until the component is on the Figma contract.** Check the
  component's status in [the component list](#components). For a legacy component, use the props its
  package exports today.
- **One primary action per view.** If two actions both look primary, neither is. Everything else
  steps down through Secondary and Tertiary emphasis.
- **Group by decision, not by data type.** Fields that are read together belong together, whatever
  their types.
- **Give the eye one column of prose.** Long-form reading text does not span a wide container; put
  it in a bounded measure and let tables and charts take the full width.
- **Tables are full-bleed within their container, never truncated.** If a table does not fit, remove
  columns deliberately or let it scroll in its own region. Never clip a value or use an ellipsis
  where a number belongs.
- **Density is a mode, not a design.** Do not hand-tighten spacing to fit more in. Set
  `data-density` and let the token layer re-resolve.
- **Empty, loading and error states are part of the composition.** A screen designed only in its
  happy state is unfinished.
Prism has three planes. The app frame never casts a shadow, the page sheet casts exactly one, and
everything else that does sits on the page.
- **The app frame**: the sidebar. No shadow, ever. It sits straight on the
  `bg/neutral/surface-sunken` canvas, and that ground is what holds it back.
- **The page sheet**: the content surface, `bg/neutral/surface`. It casts `Elevation/02 Card`
  and never takes a heavier step. The topbar is the sheet's first row, not a strip on the canvas
  above it, so it casts nothing of its own; the page content sits below it inside the same sheet.
- **Things on the page**: cards, inputs, raised controls, and above them overlays. Each takes the
  smallest step on the ramp that clears the panel: a card is `Elevation/02 Card`, an input or
  raised control `Elevation/Control Raised`, and popovers, menus and dialogs climb to
  `Elevation/04 Overlay` through `Elevation/06 Modal`.
In CSS each effect style is one token, `--prism-effect-*` (for example
`--prism-effect-elevation-card`), declared so a nested theme or density re-resolves it. Never
compose a shadow from the elevation dimension tokens yourself, never author a bespoke shadow, and
never stack two effect styles on one element to get both a shadow and a blur: nest an element.
`Button` and `Icon Button` take a `variant` of `primary`, `secondary`, `tertiary`,
`secondary-neutral`, `tertiary-neutral`, `danger` or `success`. Primary, Secondary and Tertiary are
*emphasis levels* on the **primary blue** ramp, not the teal and navy colour roles. Never build
button hierarchy out of `bg/secondary/default` or `bg/tertiary/default`; those are for accents,
tags, charts and marketing surfaces.
The two neutral variants are the Secondary and Tertiary shapes on the neutral ramp, for toolbars and
dense rows where only the one Primary should carry the brand colour. Danger and Success carry a
status meaning: Danger for a destructive action, Success for an affirmative decision that commits
an outcome (Approve), never for an ordinary primary action.
Tone tokens (`bg/danger/default`, `bg/warning/default`, `bg/success/default`, `bg/info/default`)
encode **state**, never rank. A button is not red because it is important; it is red because the
action destroys something.
| Use | Not | Because |
|---|---|---|
| `Field` | bare `Input` | Field wires label, control and helper so validation state cannot disagree with itself |
| `Switch` | `Checkbox` | Switch takes effect immediately. Checkbox is saved on submit |
| `Badge` | `Tag` | Badge is system status, read-only. Tag is user data, removable |
| `Popover` / `Hover Card` | `Tooltip` | Nothing focusable may live in a Tooltip: it vanishes on blur |
| `Progress` / `Skeleton` | `Spinner` | Past roughly ten seconds a spinner tells the user nothing |
| `Skeleton` | `Spinner` | First load. When refreshing data already on screen, keep the content and use a Spinner |
| `Alert` | `Progress` in a danger tone | A failed upload is an Alert, not a red progress bar |
| `Table of Contents` | `Tabs` | A ToC reflects reading position; it is not navigation |
| `Surface` | a hand-picked elevation | If you are choosing a shadow by hand you have skipped Surface |
- Use the component's own states. Do not hand-tint a hover or a pressed state.
- **Focus is additive.** The focus ring (`Focus/Ring`, `--prism-effect-focus-ring`) layers on top of
  whatever state the control is already in. There is deliberately no focus variant.
- `Read-only` and `Disabled` are not interchangeable. Read-only keeps the value selectable and
  copyable; Disabled removes interaction entirely.
- Status is never colour alone. Every tone ships a second signal: an icon, a glyph, a border-weight
  change, or a check.
- Overlays trap focus, return it to the trigger on close, and close on Escape. Do not dismiss on
  scrim click when there is unsaved input.
These are the defaults that make an interface look generated. None of them is forbidden by the
token layer, which is exactly why they need saying.
- A centred hero followed by a grid of three equal cards.
- A dashboard built from a row of identical metric boxes, none more important than the others.
- Cards nested inside cards. One border, one surface, one level.
- A shadow on the app frame, or anything heavier than `Elevation/02 Card` on the page sheet.
- Decorative gradients.
- Icon tiles: a large rounded square containing a glyph, used as ornament.
- ALL-CAPS eyebrow labels above headings. Prism is sentence case throughout.
- Tiny prose. If text is smaller than `Body/S`, it is either not important or not readable.
- A tooltip carrying information available nowhere else.
- Truncated table cells hiding the value the table exists to show.
- A summary section that restates the section above it in different words.
- Emoji as status indicators.
- Charts styled for decoration: gradient fills, drop shadows, 3D, non-zero baselines.
- Placeholder text used as a label.
- A spinner for an operation with a knowable duration.
- Narrating your own process in the delivered UI or its copy.
Sentence case everywhere except proper nouns and component names. No trailing colons on labels.
Buttons say what they do (`Save changes`, not `Submit` or `OK`). Error messages state what happened
and what to do next, never just "Invalid input." Details in [`casing.md`](casing.md). Never put real
member names, account numbers or any other personally identifiable data belonging to a financial
institution's end customers into copy, fixtures, stories or screenshots; all Prism sample data is
fictional.
In the Figma contract, Inter is the UI typeface and Haffer the display typeface. `font/family/sans`
(Inter) is for everything: body, labels, controls, captions and the smaller headings.
`font/family/display` (Haffer) is for page and display titles only: the Display L, M and S and
Heading XL and L text styles. `font/family/mono` is for code and identifiers.
In this repo, prefer the text-style tokens (`--prism-text-{style}-font-family`, `-font-size`,
`-font-weight`, `-line-height`, `-letter-spacing`) over the raw family and weight tokens: they
carry the right pairing. `--prism-font-family-sans` resolves to Inter and `--prism-font-weight-*`
to numbers only when `prismFigma.css` is loaded last, as [`AGENTS.md`](AGENTS.md) shows. Without
it, the older token files make sans Haffer and the weights face names ("Regular").
**Weights do not cross families.** `font/weight/*` pairs with `font/family/sans` and `mono`;
`font/weight/display/*` pairs with `font/family/display`.
For the components that have a parity test (`packages/prism-css/tests/*.parity.test.ts`), the
test rejects a stylesheet that uses a literal colour, length or typography value, or binds a token
the foundation does not define. **Nothing checks your application code.** These are the failures that are silent there, so check them yourself:
| Rule | Why it is silent |
|---|---|
| Unknown token | CSS does not error on an undefined custom property. It resolves to nothing and the element renders unstyled |
| Hardcoded colour | A hex, `rgb()`, `hsl()` or named colour where a semantic token belongs. It looks right in one theme only |
| Raw length | A `px`, `rem` or `em` number where a `space`, `size`, `radius` or `border-width` token belongs. It looks right in one density only |
| Token redefinition | Re-declaring a real Prism token desynchronises theme and density |
| Literal fallback | `var(--prism-…, <value>)` renders a stale literal after a rename instead of failing visibly |
| Root alias | Your own custom property built from Prism tokens and declared on `:root` only resolves once and freezes the root theme and density into every nested region |
| Raw motion | A literal duration or `cubic-bezier()` where a `duration/*` or `easing/*` token belongs |
Prism has no layer (`z-index`) tokens yet. If you set one, say which value you chose and why.
Answer each of these privately. Fix what fails, then hand over the work, not the review.
1. **First read.** Is the most important thing on the screen also the most visually prominent?
2. **One primary action.** Exactly one, and it is the action the user came to perform.
3. **Vocabulary.** Every colour, space, radius and duration is a semantic token in the list below,
   and not in its "Not yet defined" list. No hex, no raw px, no primitive, no invented name.
4. **Depth.** Nothing in the app frame casts a shadow, and the page sheet casts only
   `Elevation/02 Card`. Cards, inputs and overlays use their own step on the ramp, and no heavier.
5. **Keyboard.** Every interactive element is reachable, in a sensible order, with a visible focus
   ring, and no trap you cannot leave.
6. **Names.** Every icon-only control has an accessible name. Every input's label is associated.
7. **States.** Empty, loading, error and disabled all exist and all read correctly.
8. **Both themes, all four densities.** Nothing overflows, clips, or loses contrast.
9. **Colour alone.** Every status carries a second signal.
10. **Restraint.** Remove one decorative thing. If the screen is not worse, leave it removed.
- **`border/neutral/control` fails contrast** in both themes on both surfaces: four measured
  pairings, 1.87:1 to 2.14:1 against a 3:1 requirement (the contract's `contrast` record). Do not
  describe Prism as having a clean contrast record, and do not substitute a different border token
  to make an audit pass.
- **Most components are still legacy.** See [the component list](#components). A legacy
  component's props and look differ from its Figma component; that is expected until its update
  merges.
- **Gradients do not re-theme.** Figma cannot bind a variable to a gradient stop, so gradients in
  `Marquee`, `Carousel`, `Color picker` and `Image cropper` hold resolved values.
- **`QR Code` ships a placeholder pattern.** Replace it with real encoded output before anything is
  meant to be scanned.
- **Motion tokens are authored in Figma only.** Use `duration/*` and `easing/*` like any other
  token; never hardcode `150ms` or a raw cubic-bezier, and never add a parallel duration token.
  Easing tokens are named for their use, not their curve: `easing/enter` decelerates because
  entrances do.
A screen that a person can act on confidently, at speed, without being taught. Everything above is
in service of it.
<!-- prism:components -->
95 components ship in both bindings. **7 match the Figma contract**; 3 have an update in an open merge request; the rest are legacy (built before the Figma contract and still on their original API).
Every one is a named export of `@kinective/prism-react` and `@kinective/prism-vue`, with the
same export name in both.
| Component (Figma name) | Export | Behaviour | Status |
|---|---|---|---|
| Accordion | `Accordion` | Ark `accordion` | legacy |
| Alert | `Alert` | tier 3 | legacy |
| Angle Slider | `AngleSlider` | Ark `angle-slider` | legacy |
| Avatar | `Avatar` | Ark `avatar` | legacy |
| Avatar Group | `AvatarGroup` | Ark `avatar` | legacy |
| Badge | `Badge` | tier 3 | Figma contract |
| Breadcrumb | `Breadcrumb` | tier 3 | legacy |
| Button | `Button` | tier 3 | Figma contract |
| Card | `Card` | tier 3 | legacy |
| Carousel | `Carousel` | Ark `carousel` | legacy |
| Checkbox | `Checkbox` | Ark `checkbox` | legacy |
| Checkbox Group | `CheckboxGroup` | Ark `checkbox` | legacy |
| Clipboard | `Clipboard` | Ark `clipboard` | legacy |
| Close Button | `CloseButton` | tier 3 | Figma contract |
| Collapsible | `Collapsible` | Ark `collapsible` | legacy |
| Color picker | `ColorPicker` | Ark `color-picker` | legacy |
| Combobox | `Combobox` | Ark `combobox` | legacy |
| Command palette | `CommandPalette` | Ark `dialog+combobox` | legacy |
| Crumb | `Crumb` | tier 3 | legacy |
| Data table | `DataTable` | tier 3 | legacy |
| Date input | `DateInput` | Ark `date-input` | legacy |
| Date picker | `DatePicker` | Ark `date-picker` | legacy |
| Dialog | `Dialog` | Ark `dialog` | legacy; update in !33 |
| Divider | `Divider` | tier 3 | Figma contract |
| Divider with label | `DividerWithLabel` | tier 3 | legacy |
| Download Trigger | `DownloadTrigger` | Ark `download-trigger` | legacy |
| Drawer | `Drawer` | Ark `drawer` | legacy |
| Editable | `Editable` | Ark `editable` | legacy |
| Empty state | `EmptyState` | tier 3 | legacy |
| Field | `Field` | Ark `field` | legacy |
| Fieldset | `Fieldset` | Ark `fieldset` | legacy |
| File upload | `FileUpload` | Ark `file-upload` | legacy |
| Floating Panel | `FloatingPanel` | Ark `floating-panel` | legacy |
| Format | `Format` | Ark `format` | legacy |
| Helper text | `HelperText` | Ark `field` | legacy; update in !24 |
| Highlight | `Highlight` | Ark `highlight` | legacy |
| Hover Card | `HoverCard` | Ark `hover-card` | legacy |
| Icon Button | `IconButton` | tier 3 | Figma contract |
| Image cropper | `ImageCropper` | Ark `image-cropper` | legacy |
| Input | `Input` | tier 3 | legacy |
| JSON Tree View | `JSONTreeView` | Ark `json-tree-view` | legacy |
| Kbd | `Kbd` | tier 3 | Figma contract |
| Label | `Label` | Ark `field` | legacy; update in !27 |
| Link | `Link` | tier 3 | legacy |
| Listbox | `Listbox` | Ark `listbox` | legacy |
| Marquee | `Marquee` | Ark `marquee` | legacy |
| Menu | `Menu` | Ark `menu` | legacy |
| Menu item | `MenuItem` | Ark `menu` | legacy |
| Menu section header | `MenuSectionHeader` | Ark `menu` | legacy |
| Number input | `NumberInput` | Ark `number-input` | legacy |
| Option item | `OptionItem` | Ark `listbox` | legacy |
| Page heading | `PageHeading` | tier 3 | legacy |
| Page item | `PageItem` | Ark `pagination` | legacy |
| Pagination | `Pagination` | Ark `pagination` | legacy |
| Password input | `PasswordInput` | Ark `password-input` | legacy |
| Pin input | `PinInput` | Ark `pin-input` | legacy |
| Popover | `Popover` | Ark `popover` | legacy |
| Progress | `Progress` | Ark `progress` | legacy |
| Progress ring | `ProgressRing` | Ark `progress` | legacy |
| QR Code | `QRCode` | Ark `qr-code` | legacy |
| Radio | `Radio` | Ark `radio-group` | legacy |
| Radio Group | `RadioGroup` | Ark `radio-group` | legacy |
| Rating Group | `RatingGroup` | Ark `rating-group` | legacy |
| Scrim | `Scrim` | Ark `dialog` | legacy |
| Scroll Area | `ScrollArea` | Ark `scroll-area` | legacy |
| Segment Group | `SegmentGroup` | Ark `segment-group` | legacy |
| Select | `Select` | Ark `select` | legacy |
| Sidebar | `Sidebar` | tier 3 | legacy |
| Signature pad | `SignaturePad` | Ark `signature-pad` | legacy |
| Skeleton | `Skeleton` | tier 3 | legacy |
| Slider | `Slider` | Ark `slider` | legacy |
| Spinner | `Spinner` | tier 3 | legacy |
| Splitter | `Splitter` | Ark `splitter` | legacy |
| Step marker | `StepMarker` | Ark `steps` | legacy |
| Steps | `Steps` | Ark `steps` | legacy |
| Surface | `Surface` | tier 3 | legacy |
| Swap | `Swap` | Ark `swap` | legacy |
| Switch | `Switch` | Ark `switch` | legacy |
| Tab item | `TabItem` | Ark `tabs` | legacy |
| Table of Contents | `TableOfContents` | Ark `toc` | legacy |
| Tabs | `Tabs` | Ark `tabs` | legacy |
| Tag | `Tag` | tier 3 | legacy |
| Tags input | `TagsInput` | Ark `tags-input` | legacy |
| Textarea | `Textarea` | tier 3 | legacy |
| Timer | `Timer` | Ark `timer` | legacy |
| Toast | `Toast` | Ark `toast` | legacy |
| Toast region | `ToastRegion` | Ark `toast` | legacy |
| ToC item | `ToCItem` | Ark `toc` | legacy |
| Toggle | `Toggle` | Ark `toggle` | legacy |
| Toggle Group | `ToggleGroup` | Ark `toggle-group` | legacy |
| Toolbar | `Toolbar` | tier 3 | legacy |
| Tooltip | `Tooltip` | Ark `tooltip` | Figma contract |
| Topbar | `Topbar` | tier 3 | legacy |
| Tour | `Tour` | Ark `tour` | legacy |
| Tree View | `TreeView` | Ark `tree-view` | legacy |
Open merge requests that are not about a single component:
- **!32**: CI runs on merge requests, plus a typecheck job
- **!34**: Design decisions record (D1-D37) and the current Figma exports under docs/reference/
<!-- /prism:components -->
<!-- prism:vocabulary -->
Every semantic token in the Figma contract, by Figma name. The CSS custom property is the name
with `/` turned into `-` and a `--prism-` prefix: `bg/primary/default` is
`var(--prism-bg-primary-default)`. Bind these and nothing else.
`ai/edge-wash` · `ai/fill-end` · `ai/fill-mid` · `ai/fill-start` · `ai/label-from` · `ai/label-to` · `ai/orb-deep` · `ai/orb-deep-glow` · `ai/orb-light` · `ai/orb-mid` · `ai/spectrum-1` · `ai/spectrum-10` · `ai/spectrum-2` · `ai/spectrum-3` · `ai/spectrum-4` · `ai/spectrum-5` · `ai/spectrum-6` · `ai/spectrum-7` · `ai/spectrum-8` · `ai/spectrum-9`
`alpha/ai-glow-deep` · `alpha/ai-wash-rest` · `alpha/badge-border` · `alpha/badge-dot` · `alpha/highlight` · `alpha/invisible` · `alpha/ring` · `alpha/scrim` · `alpha/shadow-default` · `alpha/shadow-emphasis` · `alpha/shadow-medium` · `alpha/shadow-soft` · `alpha/shadow-strong` · `alpha/sidebar-edge` · `alpha/sidebar-mid` · `alpha/translucent`
`badge/danger/bg` · `badge/danger/border` · `badge/danger/fg` · `badge/info/bg` · `badge/info/bg-solid` · `badge/info/border` · `badge/info/fg` · `badge/info/fg-solid` · `badge/neutral/border` · `badge/primary/bg` · `badge/primary/border` · `badge/primary/fg` · `badge/success/bg` · `badge/success/border` · `badge/success/fg` · `badge/violet/bg` · `badge/violet/bg-solid` · `badge/violet/border` · `badge/violet/fg` · `badge/violet/fg-solid` · `badge/warning/bg` · `badge/warning/border` · `badge/warning/fg`
`bg/danger/active` · `bg/danger/default` · `bg/danger/hover` · `bg/danger/subtle` · `bg/danger/subtle-active` · `bg/danger/subtle-hover` · `bg/info/default` · `bg/info/subtle` · `bg/neutral/active` · `bg/neutral/canvas` · `bg/neutral/canvas-invisible` · `bg/neutral/canvas-translucent` · `bg/neutral/disabled` · `bg/neutral/hover` · `bg/neutral/inverse` · `bg/neutral/muted` · `bg/neutral/overlay` · `bg/neutral/selected` · `bg/neutral/skeleton` · `bg/neutral/subtle` · `bg/neutral/surface` · `bg/neutral/surface-raised` · `bg/neutral/surface-raised-translucent` · `bg/neutral/surface-sunken` · `bg/neutral/track` · `bg/primary/accent` · `bg/primary/accent-subtle` · `bg/primary/active` · `bg/primary/default` · `bg/primary/hover` · `bg/primary/subtle` · `bg/primary/subtle-active` · `bg/primary/subtle-hover` · `bg/secondary/accent` · `bg/secondary/active` · `bg/secondary/default` · `bg/secondary/hover` · `bg/secondary/subtle` · `bg/success/active` · `bg/success/default` · `bg/success/hover` · `bg/success/subtle` · `bg/success/subtle-active` · `bg/success/subtle-hover` · `bg/tertiary/active` · `bg/tertiary/default` · `bg/tertiary/hover` · `bg/tertiary/subtle` · `bg/warning/default` · `bg/warning/subtle`
`border/accent/subtle` · `border/danger/default` · `border/danger/subtle` · `border/info/subtle` · `border/neutral/control` · `border/neutral/decorative` · `border/neutral/default` · `border/neutral/disabled` · `border/neutral/hover` · `border/neutral/interactive` · `border/neutral/inverse` · `border/neutral/strong` · `border/neutral/subtle` · `border/primary/default` · `border/primary/focus` · `border/primary/subtle` · `border/secondary/default` · `border/secondary/subtle` · `border/success/default` · `border/success/subtle` · `border/tertiary/default` · `border/tertiary/subtle` · `border/warning/default` · `border/warning/subtle`
`border-width/focus` · `border-width/medium` · `border-width/thick` · `border-width/thin`
`chart/1` · `chart/2` · `chart/3` · `chart/4` · `chart/5` · `chart/6` · `chart/7` · `chart/8`
`cursor/body` · `cursor/outline`
`duration/alert` · `duration/context-enter` · `duration/dwell` · `duration/enter` · `duration/exit` · `duration/expand` · `duration/hover-intent` · `duration/instant` · `duration/large` · `duration/loop-fast` · `duration/loop-slow` · `duration/micro` · `duration/zoom-enter`
`easing/attention` · `easing/enter` · `easing/exit` · `easing/fade` · `easing/move` · `easing/overshoot`
`effect/ai/glow` · `effect/ai/hover-glow` · `effect/blur/backdrop` · `effect/elevation/card` · `effect/elevation/card-hover` · `effect/elevation/control-raised` · `effect/elevation/control-raised-with-depth` · `effect/elevation/hairline` · `effect/elevation/modal` · `effect/elevation/overlay` · `effect/elevation/popover` · `effect/elevation/raised` · `effect/focus/ring` · `effect/focus/ring-caution` · `effect/focus/ring-danger` · `effect/focus/ring-success` · `effect/inner/subtle`
`elevation/backdrop/blur` · `elevation/card-hover/1/blur` · `elevation/card-hover/1/offset-y` · `elevation/card-hover/1/spread` · `elevation/card-hover/2/blur` · `elevation/card-hover/2/offset-y` · `elevation/card-hover/2/spread` · `elevation/card/1/blur` · `elevation/card/1/offset-y` · `elevation/card/1/spread` · `elevation/card/2/blur` · `elevation/card/2/offset-y` · `elevation/card/2/spread` · `elevation/control/blur` · `elevation/control/inner-blur` · `elevation/control/inner-offset-y` · `elevation/control/inner-spread` · `elevation/control/offset-y` · `elevation/control/spread` · `elevation/focus/blur` · `elevation/focus/offset-y` · `elevation/focus/spread` · `elevation/glass/blur` · `elevation/hairline/blur` · `elevation/hairline/offset-y` · `elevation/hairline/spread` · `elevation/inner/blur` · `elevation/inner/offset-y` · `elevation/inner/spread` · `elevation/modal/1/blur` · `elevation/modal/1/offset-y` · `elevation/modal/1/spread` · `elevation/modal/2/blur` · `elevation/modal/2/offset-y` · `elevation/modal/2/spread` · `elevation/overlay/1/blur` · `elevation/overlay/1/offset-y` · `elevation/overlay/1/spread` · `elevation/overlay/2/blur` · `elevation/overlay/2/offset-y` · `elevation/overlay/2/spread` · `elevation/popover/1/blur` · `elevation/popover/1/offset-y` · `elevation/popover/1/spread` · `elevation/popover/2/blur` · `elevation/popover/2/offset-y` · `elevation/popover/2/spread` · `elevation/raised/1/blur` · `elevation/raised/1/offset-y` · `elevation/raised/1/spread` · `elevation/raised/2/blur` · `elevation/raised/2/offset-y` · `elevation/raised/2/spread`
`fg/accent/on-accent` · `fg/danger/default` · `fg/danger/on-danger` · `fg/info/default` · `fg/info/on-info` · `fg/neutral/default` · `fg/neutral/disabled` · `fg/neutral/faint` · `fg/neutral/inverse` · `fg/neutral/muted` · `fg/neutral/placeholder` · `fg/neutral/subtle` · `fg/primary/default` · `fg/primary/hover` · `fg/primary/link` · `fg/primary/link-hover` · `fg/primary/link-visited` · `fg/primary/on-primary` · `fg/secondary/default` · `fg/secondary/on-secondary` · `fg/success/default` · `fg/success/on-success` · `fg/tertiary/default` · `fg/tertiary/on-tertiary` · `fg/warning/default` · `fg/warning/on-warning`
`font/family/display` · `font/family/mono` · `font/family/sans` · `font/size/2xl` · `font/size/2xs` · `font/size/3xl` · `font/size/4xl` · `font/size/5xl` · `font/size/6xl` · `font/size/7xl` · `font/size/control/lg` · `font/size/control/md` · `font/size/control/sm` · `font/size/control/xs` · `font/size/lg` · `font/size/md` · `font/size/sm` · `font/size/xl` · `font/size/xs` · `font/weight/bold` · `font/weight/display/bold` · `font/weight/display/medium` · `font/weight/display/regular` · `font/weight/display/semibold` · `font/weight/medium` · `font/weight/regular` · `font/weight/semibold`
`illustration/accent-wash`
`letter-spacing/body` · `letter-spacing/display` · `letter-spacing/heading` · `letter-spacing/heading-lg` · `letter-spacing/heading-sm` · `letter-spacing/heading-xl` · `letter-spacing/label` · `letter-spacing/none` · `letter-spacing/wide` · `letter-spacing/wider`
`line-height/2xl` · `line-height/2xs` · `line-height/3xl` · `line-height/4xl` · `line-height/5xl` · `line-height/6xl` · `line-height/7xl` · `line-height/control/lg` · `line-height/control/md` · `line-height/control/sm` · `line-height/control/xs` · `line-height/lg` · `line-height/md` · `line-height/sm` · `line-height/tight-lg` · `line-height/tight-md` · `line-height/tight-sm` · `line-height/tight-xl` · `line-height/xl` · `line-height/xs`
`logo/accent` · `logo/gradient-1` · `logo/gradient-2` · `logo/gradient-3` · `logo/gradient-4` · `logo/ink` · `logo/ink-fixed` · `logo/ink-secondary` · `logo/plate` · `logo/plate-edge` · `logo/shade`
`radius/2xl` · `radius/2xs` · `radius/3xl` · `radius/3xs` · `radius/full` · `radius/lg` · `radius/md` · `radius/none` · `radius/sm` · `radius/xl` · `radius/xs`
`scale/zoom-from`
`shadow/default` · `shadow/emphasis` · `shadow/inner-highlight` · `shadow/medium` · `shadow/ring` · `shadow/ring-caution` · `shadow/ring-danger` · `shadow/ring-success` · `shadow/soft` · `shadow/strong`
`sidebar/bg/edge` · `sidebar/bg/mid` · `sidebar/bg/start`
`size/animation/backdrop` · `size/arrow/md` · `size/avatar/2xl` · `size/avatar/lg` · `size/avatar/md` · `size/avatar/sm` · `size/avatar/xl` · `size/avatar/xs` · `size/badge/icon-slot/md` · `size/badge/icon-slot/sm` · `size/badge/icon/md` · `size/badge/icon/sm` · `size/badge/md` · `size/badge/sm` · `size/calendar/cell` · `size/calendar/header` · `size/caret/height` · `size/caret/width` · `size/checkbox/md` · `size/checkbox/sm` · `size/color-picker/hue` · `size/color-picker/saturation` · `size/connector/thickness` · `size/container/2xl` · `size/container/lg` · `size/container/md` · `size/container/sm` · `size/container/xl` · `size/container/xs` · `size/content-max` · `size/control/2xl` · `size/control/2xs` · `size/control/3xl` · `size/control/icon/2xs` · `size/control/icon/lg` · `size/control/icon/md` · `size/control/icon/sm` · `size/control/icon/xs` · `size/control/lg` · `size/control/max-width/lg` · `size/control/max-width/md` · `size/control/max-width/sm` · `size/control/max-width/xs` · `size/control/md` · `size/control/min-width/lg` · `size/control/min-width/md` · `size/control/min-width/sm` · `size/control/min-width/xs` · `size/control/sm` · `size/control/textarea/lg` · `size/control/textarea/md` · `size/control/textarea/sm` · `size/control/textarea/xs` · `size/control/xl` · `size/control/xs` · `size/divider` · `size/dot/2xs` · `size/dot/lg` · `size/dot/md` · `size/dot/sm` · `size/dot/xs` · `size/empty-icon` · `size/field/width` · `size/form/measure` · `size/form/nav` · `size/handle/md` · `size/icon/2xl` · `size/icon/2xs` · `size/icon/3xl` · `size/icon/lg` · `size/icon/md` · `size/icon/sm` · `size/icon/xl` · `size/icon/xs` · `size/illustration/lg` · `size/illustration/md` · `size/illustration/sm` · `size/logo/height` · `size/logo/lockup/height` · `size/logo/lockup/width` · `size/logo/md` · `size/logo/sm` · `size/logo/width` · `size/menu/width` · `size/panel/2xl` · `size/panel/2xs` · `size/panel/lg` · `size/panel/md` · `size/panel/sm` · `size/panel/xl` · `size/panel/xs` · `size/pin/cell/lg/height` · `size/pin/cell/lg/width` · `size/pin/cell/md/height` · `size/pin/cell/md/width` · `size/pin/cell/sm/height` · `size/pin/cell/sm/width` · `size/pin/cell/xs/height` · `size/pin/cell/xs/width` · `size/pin/slot/lg/height` · `size/pin/slot/lg/width` · `size/pin/slot/md/height` · `size/pin/slot/md/width` · `size/pin/slot/sm/height` · `size/pin/slot/sm/width` · `size/pin/slot/xs/height` · `size/pin/slot/xs/width` · `size/progress/ring` · `size/progress/track` · `size/radio/md` · `size/radio/sm` · `size/rail` · `size/sidebar/collapsed` · `size/sidebar/expanded` · `size/skeleton/line` · `size/spinner/lg` · `size/spinner/md` · `size/spinner/sm` · `size/splitter/handle-length` · `size/splitter/handle-thickness` · `size/splitter/hit-area` · `size/stepper/lg/height` · `size/stepper/lg/width` · `size/stepper/md/height` · `size/stepper/md/width` · `size/stepper/sm/height` · `size/stepper/sm/width` · `size/stepper/xs/height` · `size/stepper/xs/width` · `size/swatch/md` · `size/switch/height/md` · `size/switch/height/sm` · `size/switch/thumb/md` · `size/switch/thumb/sm` · `size/switch/width/md` · `size/switch/width/sm` · `size/table/header/comfortable` · `size/table/header/compact` · `size/table/header/spacious` · `size/table/row/comfortable` · `size/table/row/compact` · `size/table/row/spacious` · `size/tag/icon/md` · `size/tag/icon/sm` · `size/tag/md` · `size/tag/sm` · `size/timer/unit` · `size/toast` · `size/touch-target`
`space/0` · `space/2xl` · `space/2xs` · `space/3xl` · `space/3xs` · `space/4xl` · `space/5xl` · `space/6xl` · `space/7xl` · `space/8xl` · `space/9xl` · `space/badge/padding/md` · `space/badge/padding/sm` · `space/container/gap/lg` · `space/container/gap/md` · `space/container/gap/sm` · `space/container/gap/xl` · `space/container/gap/xs` · `space/container/padding/lg` · `space/container/padding/md` · `space/container/padding/sm` · `space/container/padding/xl` · `space/container/padding/xs` · `space/control/gap/2xl` · `space/control/gap/lg` · `space/control/gap/md` · `space/control/gap/sm` · `space/control/gap/xl` · `space/control/gap/xs` · `space/control/inset/2xs` · `space/control/inset/lg` · `space/control/inset/md` · `space/control/inset/sm` · `space/control/inset/xs` · `space/control/label-padding/lg` · `space/control/label-padding/md` · `space/control/label-padding/sm` · `space/control/label-padding/xs` · `space/control/nest/lg` · `space/control/nest/md` · `space/control/nest/sm` · `space/control/nest/xs` · `space/control/padding/lg` · `space/control/padding/md` · `space/control/padding/sm` · `space/control/padding/xs` · `space/lg` · `space/md` · `space/px` · `space/sidebar/logo-inset` · `space/sm` · `space/switch/inset` · `space/tag/padding/md` · `space/tag/padding/sm` · `space/wordmark/padding/bottom` · `space/wordmark/padding/top` · `space/xl` · `space/xs`
`Body/L` · `Body/L Strong` · `Body/M` · `Body/M Strong` · `Body/S` · `Body/S Strong` · `Body/XS` · `Caption` · `Code/M` · `Code/S` · `Control/L` · `Control/M` · `Control/S` · `Control/XS` · `Display/L` · `Display/M` · `Display/S` · `Heading/L` · `Heading/M` · `Heading/S` · `Heading/XL` · `Heading/XS` · `Label/2XL` · `Label/3XL` · `Label/L` · `Label/M` · `Label/S` · `Label/XL` · `Label/XS` · `Overline`
`AI/Glow` · `AI/Hover Glow` · `Blur/Backdrop` · `Elevation/01 Hairline` · `Elevation/02 Card` · `Elevation/03 Raised` · `Elevation/04 Overlay` · `Elevation/05 Popover` · `Elevation/06 Modal` · `Elevation/Card Hover` · `Elevation/Control Raised` · `Elevation/Control Raised with depth` · `Focus/Ring` · `Focus/Ring Caution` · `Focus/Ring Danger` · `Focus/Ring Success` · `Inner/Subtle`
None: every name above resolves in prism-css.
<!-- /prism:vocabulary -->
````

## 51. 1492375953:cash-intelligence-golden-repo/global/03-engineering-architecture/prism-ui-layer.md #0

Score: 1.000

````text
---
id: GR-ARC-002
title: Prism 2.0 — The UI Layer for Cash Intelligence
artifact_type: platform-obligations
status: draft
content_state: derived
owner_role: Product design owner (TBC)
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-PRISM-UI-001 README.md §Keeping Figma, tokens, components and Claude Design in agreement"
  - "SRC-PRISM-UI-001 CHANGELOG.md §3.0.0"
  - "SRC-PRISM-UI-001 docs/USING-PRISM.md"
  - "SRC-PRISM-UI-001 ai-resources/AGENTS.md"
  - "SRC-PRISM-UI-001 ai-resources/design.md §Components"
  - "SRC-PRISM-UI-001 docs/reference/README.md"
  - "SRC-XR-TDD-001"
  - "SRC-MTG-PRISM-001"
last_updated: 2026-11-19
review_due: TBC
---
**Derived, draft.** Reorganised from the registered Prism sources; it adds no rules of its own. Where this
summary and `prism-design-rules.md` or `prism-agent-instructions.md` differ, those two (verbatim copies of
the Prism repository's own agent documents) win, and the Prism repository wins over them.
The Crossroads Foundation Technical Design Document requires every ABS frontend to be React with the Prism 2.0
React library, `@kinective/prism-react`, shipped as child micro-frontends of the KBOP shell (`SRC-XR-TDD-001`
TDD:378, carried in `crossroads-abs-obligations.md`). The 2026-10-29 Prism meeting agreed that the Golden Repo
carries a few curated Markdown files rather than the Figma file (`SRC-MTG-PRISM-001`). Every screen specified or
built for Cash Intelligence therefore uses Prism components and `--prism-*` tokens; styling outside Prism is a
defect to report, not a choice.
| Place | What it holds | Readable by Astra |
|---|---|---|
| Figma file `Dbh3fLPGHxMLttXZVbpIMs` (`SRC-FIGMA-PRISM-001`) | The source of truth: every token, component, variant, state and accessibility annotation | No |
| Tokens: packages/prism-css/tokens/ and packages/prism-contract/prism.contract.json | The Figma variables as CSS custom properties, and the machine-readable contract | Through this repository's copies |
| Components: packages/prism-css/components/, `prism-react`, `prism-vue` | The same component API and markup in both bindings, styled only through the tokens | No (code) |
| Claude Design kit *Prism Design System* (`SRC-CLAUDE-PRISM-001`) | A rendering of the Figma-matched reference build, for prototyping | No (artifact) |
Change order is Figma, then tokens, then components, then the Claude Design kit, then the docs. When two of them
disagree, that is drift: Figma wins and the other is fixed (SRC-PRISM-UI-001 README.md).
Prism 3.0.0 was released on 2026-11-13 (SRC-PRISM-UI-001 CHANGELOG.md §3.0.0). All five packages share one
version and are released together:
| Package | What it is | Version |
|---|---|---|
| `@kinective/prism-css` | The token layer (`tokens/*.css`) and one stylesheet per component | 3.0.0 |
| `@kinective/prism-react` | React 18 components, named exports, one stylesheet per component | 3.0.0 |
| `@kinective/prism-vue` | Vue 3.5 components, plus a `createPrism()` plugin | 3.0.0 |
| `@kinective/prism-contract` | `prism.contract.json`: tokens, component API, accessibility facts, contrast results | 3.0.0 |
| `@kinective/prism-mcp` | A read-only MCP server over the contract: `get_tokens`, `get_component_contract`, `get_component_parts`, `get_a11y_by_criterion`, `check_drift` | 3.0.0 |
Ark UI is pinned to 5.40.0 in both bindings.
**Where the packages come from.** Kinective's JFrog Artifactory, project `kux`, repository `kux-npm-dev-local`;
anonymous access is off. A project reaches them with an `.npmrc` that routes only the `@kinective` scope there and
takes the access token from the `JFROG_NPM_TOKEN` environment variable, never from a committed file. The setup
steps, from getting a token to loading the tokens, are in SRC-PRISM-UI-001 docs/USING-PRISM.md. Keep every
`@kinective` package on the same version and upgrade them together: `prism-react` and `prism-vue` 3.0.0 depend on
exactly `prism-css` 3.0.0.
- 95 components ship in both bindings.
- 9 match the Figma contract: Badge, Button, Close Button, Divider, Helper text, Icon Button, Kbd, Label,
  Tooltip (SRC-PRISM-UI-001 CHANGELOG.md §3.0.0). The component table inside `prism-design-rules.md` still shows
  Helper text and Label with an update in an open merge request; it is corrected at the next refresh (DEC-018).
- Dialog has a Figma-contract update in merge request !33, not part of 3.0.0; its status is to be confirmed.
- 85 are **legacy**: built before the Figma contract and still on their original API and look. A legacy component
  is built with the props its package exports today, never with properties read from its Figma frame.
- 18 components exist only in the Figma-matched reference build and are not published; 20 exist in Figma only.
  Both lists are in `prism-availability.md`.
- The repository is brought up to Figma one component per merge request, tracked in Jira project PDS: wave 1 is
  the 39 components Signing Room needs, up to Sidebar, Topbar and Data table; wave 2 is everything else.
From SRC-PRISM-UI-001 ai-resources/AGENTS.md and docs/USING-PRISM.md:
- Install the binding and `@kinective/prism-css` at the same version, e.g. `@kinective/prism-react@3.0.0` and
  `@kinective/prism-css@3.0.0`.
- Import a component and its stylesheet: `import { Button } from '@kinective/prism-react'` and
  `import '@kinective/prism-react/Button.css'` (or `index.css` for every component).
- Load the token layer once, at or above the app root, in this order: `prismPrimitive.css`, `prismTheme.css`,
  `prismToken.css`, `prismSize.css`, `prismTypography.css`, then `prismFigma.css` **last**. `prismFigma.css`
  defines the Figma code-syntax names (`--prism-bg-primary-default`) that the vocabulary uses; without it the UI
  typeface resolves to Haffer instead of Inter.
- Theme and density are attributes on any element, nearest ancestor wins: `data-theme="light"` or `"dark"`
  (light is the default; there is no automatic `prefers-color-scheme` switch), and `data-density="touch"`,
  `"kiosk"` or `"mobile"` (desktop is the default). Density is a device class, not a breakpoint. Both bindings
  export theme helpers (`applyPrismTheme`, `usePrismTheme`) that set these attributes.
- The packages do not ship font files: the app loads Inter and Haffer itself.
- The MCP server runs from a checkout (`node packages/prism-mcp/src/server.mjs`) or with
  `npx -y @kinective/prism-mcp`, which needs the two `.npmrc` lines in the user's own `~/.npmrc`.
The rules themselves are in `prism-design-rules.md` (verbatim `design.md`): the two hard rules (bind the semantic
layer, never a primitive; never invent a name), the priority order (correctness of the data, accessibility, the
token and component contract, consistency, refinement), the four passes, the split between a product Figma file
and Prism, composition, depth, emphasis, state, the generated-UI reflexes to reject, copy, typefaces, the silent
failures nobody checks, the inspection checklist, and the known gaps. `prism-accessibility.md` holds the
accessibility rules and `prism-naming-and-casing.md` the naming and casing rules. None of them is restated here.
| File | Tier | Content state | Use it when |
|---|---|---|---|
| `global/03-engineering-architecture/prism-ui-layer.md` (this file) | global | derived | Orientation |
| `global/03-engineering-architecture/prism-agent-instructions.md` | global | source-backed, verbatim ai-resources/AGENTS.md | Installing, importing, what to read next |
| `global/03-engineering-architecture/prism-design-rules.md` | global | source-backed, verbatim ai-resources/design.md | Composing or reviewing any screen; the token vocabulary and the component status list |
| `global/03-engineering-architecture/prism-accessibility.md` | global | source-backed, verbatim ai-resources/accessibility.md | Accessibility rules; Legal review before any conformance statement |
| `global/03-engineering-architecture/prism-naming-and-casing.md` | global | source-backed, verbatim ai-resources/casing.md | Writing UI copy, naming |
| `global/03-engineering-architecture/prism-availability.md` | global | derived | Which components can be built today, which cannot |
| `global/08-approved-patterns-templates/prism-build-stage-pattern.md` | global | proposed | Wiring Prism, its MCP server and an advisory adherence check into a code repository |
| `shared/templates/spec-ui-layer-template.md` | shared | proposed | The UI-layer section a screen spec carries |
| `projects/branch-automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md` | project | proposed | Cash Intelligence screens mapped to Prism templates and components |
The verbatim files carry a short repository preface and front matter and nothing else of ours. They are refreshed
from the Prism repository on each Prism release and never edited here (DEC-018). The Prism repository's
ai-resources/components.md (per-component Figma properties and usage) and `raw/` exports are not copied: look
them up in the repository or through `@kinective/prism-mcp`. docs/USING-PRISM.md is cited, not copied: it is
setup for a code repository, not context for a spec.
- The legacy Prism v0.1 steering file held in the ESP repository: it predates the Prism 2.0 contract and calls
  itself a single source of truth with older token names.
- The styling of the Cash Intelligence prototype `cash-analytics` (DEC-002): it uses unprefixed tokens and
  resolved colour values.
If either reaches an Astra selection, remove it: two Prisms in context produce conflicting UI.
Prism builds to WCAG 2.2 Level AA as an authoring target, not a conformance claim. Kinective Legal must review
any accessibility or conformance statement before it is relied on or made to a customer
(`prism-accessibility.md`).
````

## 52. 1492375953:cash-intelligence-golden-repo/cash-intelligence/data/schema-map.md #0

Score: 1.000

````text
---
id: DATA-KIN-CI-001
title: Cash Intelligence architecture — 3. Schema map and data flow
artifact_type: data-architecture
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
last_updated: 2026-11-21
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
The map is split by area so each diagram stays readable. Table names are the MySQL names (area prefix + table);
only key columns are shown, and every key also carries `tenant_id` as described in §15. Full column lists are in the
sections named under each diagram.
**Areas and how they depend on each other**
```mermaid
%%{init: {"flowchart": {"useMaxWidth": false}}}%%
flowchart LR
  ING["ingest + stg<br/>feeds, staging, reconciliation"] --> REF["ref<br/>tenant, location, device"]
  ING --> CASH["cash<br/>inventory, snapshots, daily facts, orders"]
  ING --> HEALTH["health<br/>downtime, errors"]
  ING --> FCST["fcst<br/>forecast runs"]
  REF --> CASH
  REF --> HEALTH
  REF --> FCST
  PCS["Platform Config Service<br/>settings, rule parameters"] -.-> CFG
  CFG["cfg<br/>rules, assignments, recipients, schedules"] --> OPS["ops<br/>breaches, alerts, service records"]
  CASH --> OPS
  HEALTH --> OPS
  FCST --> CASH
  ACC["acc<br/>users, roles, scope"] -.-> CASH
  ACC -.-> HEALTH
  ACC -.-> OPS
  CAT["ci_catalog<br/>global ids, tenant identity"] -.-> REF
```

Dotted lines are access control (acc scopes what each request can read), configuration read from the platform, and
the control-plane catalogue. Every area lives in each tenant's own database except `ci_catalog`, which also holds the feed control tables (`ingest.source_instance`, `feed`, `feed_checkpoint`, `feed_lease`, run headers and unrouted quarantine; §14.1) and the job leases and change signal (§14.2). `ci_catalog` holds the masters of `ingest.source_instance` and `ingest.ej_txn_type_map`; each tenant database keeps a read-only copy of only the source instances that route to that tenant and their EJ type maps, written from the catalogue by ci-ingest on every change signal (only the ingest role can write the copy), for its keys and joins. A source instance with a routing key in the catalogue (an iQ client, a CO `TenantId`) is copied by that key; an EJ source instance has none, so onboarding adds it to its tenant's copy and the refresh keeps it current.

**Reference data** (§6)
```mermaid
%%{init: {"er": {"useMaxWidth": false}}}%%
erDiagram
    ref_tenant ||--o{ ref_tenant_external_key : "known as"
    ref_tenant ||--o{ ref_location : has
    ref_location ||--o{ ref_location : "region of"
    ref_location ||--o{ ref_location_source_xref : "matched to"
    ref_location ||--o{ ref_location_hours : opens
    ref_location ||--o{ ref_device : hosts
    ref_device_model ||--o{ ref_device : "model of"
    ref_device_model ||--o{ ref_error_code : "error catalog"
    ref_device ||--o{ ref_device_source_xref : "source ids"
    ref_device ||--o{ ref_device_bin_profile : bins
    ref_device ||--o{ ref_device_link : "coin to TCR"
    ref_tenant { int tenant_id PK }
    ref_location { int location_id PK
                   int parent_location_id FK
                   varchar location_type }
    ref_device { int device_id PK
                 int location_id FK
                 int device_model_id FK
                 varchar device_type_code }
    ref_device_bin_profile { int device_id PK
                             tinyint bin_no PK
                             date valid_from PK
                             smallint denomination_id }
    ref_device_link { int parent_device_id FK
                      int child_device_id FK
                      datetime effective_from }
```

**Cash facts** (§7, §9.4)
```mermaid
%%{init: {"er": {"useMaxWidth": false}}}%%
erDiagram
    ref_device ||--|| cash_device_inventory_current : "current state"
    cash_device_inventory_current ||--o{ cash_device_inventory_current_line : lines
    ref_device ||--o{ cash_inventory_snapshot : "EOD and SOD"
    cash_inventory_snapshot ||--o{ cash_inventory_snapshot_line : lines
    ref_device ||--o{ cash_device_daily_activity : "per day"
    cash_device_daily_activity ||--o{ cash_device_daily_activity_denom : "per denomination"
    ref_location ||--o{ cash_location_daily_activity : "branch rollup"
    cash_location_daily_activity ||--o{ cash_location_daily_denom : "per denomination"
    ref_device ||--o{ cash_cash_order : ordered
    cash_cash_order ||--o{ cash_cash_order_line : lines
    cash_cash_order ||--o{ cash_replenishment : "fulfilled by"
    cash_replenishment ||--o{ cash_replenishment_line : lines
    ref_device ||--|| cash_device_projection : projection
    cash_inventory_snapshot { int device_id PK
                              date business_date PK
                              varchar snapshot_kind PK }
    cash_device_daily_activity { int device_id PK
                                 date business_date PK }
    cash_location_daily_activity { int location_id PK
                                   date business_date PK
                                   varchar device_family PK }
    cash_cash_order { bigint cash_order_id PK
                      int device_id FK }
    cash_replenishment { bigint replenishment_id PK
                         int device_id FK
                         bigint cash_order_id FK }
```

**Device health and forecasting** (§8, §9)
```mermaid
%%{init: {"er": {"useMaxWidth": false}}}%%
erDiagram
    ref_device ||--o{ health_downtime_episode : down
    ref_device ||--o{ health_device_error_event : errors
    ref_device ||--|| health_device_status_current : status
    ref_error_code ||--o{ health_device_error_event : "coded as"
    fcst_model ||--o{ fcst_model_selection : "selected for"
    fcst_model ||--o{ fcst_run : produces
    fcst_run ||--o{ fcst_device_forecast : "device days"
    fcst_run ||--o{ fcst_device_forecast_denom : "denomination split"
    fcst_run ||--o{ fcst_device_forecast_weekly : "weekly archive"
    ref_device ||--o{ fcst_device_forecast_denom_current : "current split"
    health_downtime_episode { bigint episode_id PK
                              int device_id FK
                              datetime ended_at "NULL = down now" }
    fcst_run { bigint run_id PK
               int model_id FK }
    fcst_device_forecast { date run_month PK
                           bigint run_id PK
                           int device_id PK
                           date forecast_date PK }
```

**Configuration and operations** (§10)
```mermaid
%%{init: {"er": {"useMaxWidth": false}}}%%
erDiagram
    cfg_rule ||--o{ cfg_rule_assignment : "assigned to"
    cfg_rule ||--o| cfg_rule_replenish_schedule : details
    cfg_rule ||--o{ cfg_rule_alert_recipient : recipients
    cfg_rule ||--o{ cfg_schedule_calendar : "occurs on"
    cfg_rule ||--o{ ops_device_rule_state : "evaluated as"
    ops_device_rule_state ||--o| ops_breach : "open breach"
    ops_breach ||--o{ ops_alert_dispatch : alerts
    ref_device ||--o{ ops_service_record : serviced
    ops_service_record ||--o{ ops_service_record_attachment : files
    cfg_rule { int rule_id PK
               varchar rule_type
               boolean is_active }
    ops_breach { bigint breach_id PK
                 int rule_id FK
                 int device_id FK
                 varchar outcome }
    cfg_rule_assignment { int rule_id FK
                          varchar target_kind
                          int target_id }
```

**Access** (§11)
```mermaid
%%{init: {"er": {"useMaxWidth": false}}}%%
erDiagram
    acc_app_user ||--o| acc_user_role : "CI role"
    acc_app_user ||--o{ acc_user_location_access : "branch scope"
    acc_service_provider ||--o{ acc_service_provider_model : "serves model"
    acc_service_provider ||--o{ acc_service_provider_user : staff
    acc_app_user { int user_id PK
                   varchar host_subject }
    acc_user_location_access { int user_id PK
                               int location_id PK }
```

Page queries join the views `acc.v_user_device_scope`, `acc.v_user_location_scope` and `acc.v_user_rollup_scope`,
derived from these tables, on the caller's `user_id` (§11).

**Ingestion and reconciliation** (§5)
```mermaid
%%{init: {"er": {"useMaxWidth": false}}}%%
erDiagram
    ingest_source_instance ||--o{ ingest_feed : "read by"
    ingest_feed ||--o{ ingest_feed_checkpoint : checkpoints
    ingest_feed ||--o{ ingest_run : executes
    ingest_run ||--o{ ingest_quarantine : quarantines
    ingest_run ||--o{ ingest_reconciliation : "checked by"
    ingest_source_instance ||--o{ ingest_ej_txn_type_map : "EJ code map"
    ingest_feed { int feed_id PK
                  int source_instance_id FK
                  varchar extract_mode }
    ingest_run { bigint run_id PK
                 int feed_id FK }
    ingest_reconciliation { bigint run_id PK
                            date business_date PK
                            varchar measure PK
                            int device_id PK }
```

| Schema | Area | Section |
|---|---|---|
| `ref` | Tenant, location hierarchy, device registry, bin profiles, denominations, error catalog | §6 |
| `ingest`, `stg` | Source instances, feeds, checkpoints, runs, reconciliation, quarantine; transient per-source staging | §5 |
| `cash` | Current inventory, snapshots, daily activity, orders, replenishments, projections | §7, §9.4 |
| `health` | Downtime, errors, device status | §8 |
| `fcst` | Forecast models, runs, device forecasts, weekly archive, current denomination split | §9 |
| `cfg` | Rule identity, assignments, alert recipients, replenish schedules, schedule calendar (settings and rule parameters are in the Platform Config Service) | §10 |
| `ops` | Service records, rule state, breaches, alert outbox, user-entered balances, recompute queue | §10 |
| `acc` | User cache, CI roles, bootstrap role rule, location access, service providers, scope views | §11 |
| `ext` | External series (R2) | §12 |
| `audit` | Audit log | §13 |
````

## 53. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-atm-usage.md #0

Score: 1.000

````text
---
id: REQ-CI-AUSE
title: Requirements — ATM Usage
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §ATM Usage"
last_updated: 2026-10-28
review_due: TBC
---
**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *ATM Usage*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.
**User story:** As a user, I can drill from region to branch to device so that I can scope usage analysis.
**Acceptance criteria:**
1. The page includes ATM devices only.
2. The default view level is regions.
3. Region and branch are selected via breadcrumb dropdown picker menus, each showing a count chip.
4. The device level does not drill down further.
5. All panels react to the selected scope.
**User story:** As a user, I can choose a period so that I can focus my analysis.
**Acceptance criteria:**
1. Period presets are available: 30, 60, 90, 120, and 180 days, defaulting to 90 days.
2. Custom Start and End date pickers override the preset and add a 'Custom' option.
**User story:** As a user, I can see transaction volume by location so that I can spot hotspots.
**Acceptance criteria:**
1. A geographic map displays a circle marker per branch, scoped to the current selection.
2. Marker size and color scale with transaction volume, categorized as Low (navy), Medium (teal), and High (purple), with a legend.
3. The map auto-fits its bounds to the visible markers.
4. A marker popup shows branch name, region, transaction count, and device count.
**User story:** As a user, I can see transaction trends over time so that I can see patterns.
**Acceptance criteria:**
1. The user can toggle between Heat map and Line chart views.
2. The line chart plots daily transaction counts per region, branch, or device according to the current drill level, over the selected date range.
**User story:** As a user, I can click a chart point so that I can see that day's breakdown.
**Acceptance criteria:**
1. Clicking a point on the line chart opens a dialog for that date.
2. The dialog shows Deposits, Dispenses, and Total per item (region, branch, or device according to the current level).
3. The dialog includes a summed Total row when more than one item is shown.
**User story:** As a user, I can see outlier devices so that I can act on utilization.
**Acceptance criteria:**
1. Two tables are displayed: Bottom 5% (low usage) and Top 5% (high usage) by total transactions within the current scope and window.
2. Low usage totals are shown in an error color; high usage totals in a success color.
3. Columns are: Device, Type, Branch/Site, and Total Txns.
**User story:** As a user, I can download transaction data so that I can analyze it externally.
**Acceptance criteria:**
1. A 'Download transactions CSV' action exports per day, device, and denomination Deposited, Dispensed, and Net values.
2. A per-device daily total row is included; denominations with no activity are skipped.
3. Scope and period metadata are included.
4. The filename follows the pattern 'Meridian Bank ATM Deposit-Dispense {date}.csv'.
````

## 54. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/06-quality-security/access-control-and-security-relevant-requirements.md #0

Score: 1.000

````text
---
id: SEC-KIN-CI-001
title: Access-Control and Security-Relevant Requirements (extract)
artifact_type: security-extract
status: draft
content_state: derived
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Roles & Access Control"
  - "SRC-CONF-CIR-001 §Profile"
last_updated: 2026-10-28
review_due: TBC
---
**Derived** index of the security-relevant statements in the source; the full text is in `02-requirements/req-roles-and-access-control.md` and `req-profile.md`. The source contains no other security, audit or privacy requirements.
- Role model: Admin, User, Service Provider (`REQ-CI-ROLE-001`–`003`).
- Branch/site scoping for Users; none for Admins (`REQ-CI-ROLE-001/002`).
- Service Provider page restriction, navigation hiding and route redirect (`REQ-CI-ROLE-003`).
- Service Provider device-model scoping from the host system, **fail-closed** when no serviced models (`REQ-CI-ROLE-004`).
- Profile lookup by signed-in email, case-insensitive; page fully read-only (`REQ-CI-PROF-001`).
- Alert recipients need not be existing users (`REQ-CI-SET-002`) — note for security review.
- Service-record file upload types: pdf, doc, docx, jpg, png (`REQ-CI-TDH-005`) — note for security review.
No test strategy, acceptance process or control-to-evidence mapping exists in the source.
````

## 55. 1492375953:cash-intelligence-golden-repo/global/03-engineering-architecture/prism-availability.md #0

Score: 1.000

````text
---
id: GR-ARC-007
title: Prism 2.0 — Component Availability
artifact_type: platform-obligations
status: draft
content_state: derived
owner_role: Product design owner (TBC)
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-PRISM-UI-001 CHANGELOG.md §3.0.0"
  - "SRC-PRISM-UI-001 ai-resources/design.md §Components"
  - "SRC-PRISM-UI-001 docs/reference/README.md §What is still to come"
  - "SRC-CLAUDE-PRISM-001 §Figma-only"
  - "SRC-CLAUDE-PRISM-001 §Templates"
last_updated: 2026-11-19
review_due: TBC
---
**Derived, draft.** Which Prism components a Cash Intelligence screen can be built from today, and which it cannot.
The full list of the 95 shipped components is the `Components` table in `prism-design-rules.md`; it is not
repeated here. State as of Prism release 3.0.0 (2026-11-13) and the Claude Design kit version 44 (2026-10-22).
Badge, Button, Close Button, Divider, Helper text, Icon Button, Kbd, Label, Tooltip
(SRC-PRISM-UI-001 CHANGELOG.md §3.0.0). The component table in `prism-design-rules.md` still lists Helper text
and Label as "update in an open merge request"; the release notes are the later statement and win until the
table is corrected and recopied (DEC-018).
Dialog: update in merge request !33, not part of 3.0.0. Status to be confirmed with the product design owner.
Every other shipped component, including the ones Cash Intelligence screens lean on most: Data table, Sidebar,
Topbar, Page heading, Select, Date input, Date picker, Field, Input, Number input, Card, Tabs, Pagination,
Breadcrumb, Empty state, Skeleton, Spinner, Progress, Progress ring, Switch, Checkbox, Radio Group, Menu, Drawer,
Toast. A legacy component keeps its original API until its update merges; build with the props its package
exports today (SRC-PRISM-UI-001 ai-resources/AGENTS.md §Which components match Figma).
Color swatch, Command item, Customize sidebar, Field group, Level header, Login, Multi-factor challenge, Nav group
header, Nav item, Password reset, Rail tile, Reorder row, Sticky action bar, Table bar, Table cell, Table footer,
Table header cell, Table row (SRC-PRISM-UI-001 docs/reference/README.md §What is still to come). They arrive as
new components following the repository's conventions; no date is stated.
Quick action, Preview header, Detail line, Description item, Choice tile, Choice card, Promo card; the seven
Workflow organisms (Workflow node, Node icon, Connector, Step panel, Workflow canvas, Canvas controls, Panel
section); the six AI organisms (AI summary, Prompt input, Tool call card, Confirmation card, Question card, AI
edge) (`SRC-CLAUDE-PRISM-001 §Figma-only`).
The reference build documents eleven page templates as compositions to copy, not exports: App shell, Dashboard,
Operations console, Workspace home, Settings, Catalog, Activity log, Object detail, Workflow builder, Login
(signed-out), and the empty and loading variants that go with them (`SRC-CLAUDE-PRISM-001 §Templates`). Several
compose components from the two lists above; a template is only buildable once its components ship.
- Name the component from the shipped list and state its status; a spec that names a reference-only or
  Figma-only component records it as a gap (OQ-019, OQ-020) and the composition chosen instead.
- Do not imitate a missing component with custom styling, and do not copy a Figma property onto a legacy
  component as if it were a prop (`prism-design-rules.md §Working from a product Figma file`).
- Specify against Prism 3.0.0's components; the build uses the template's vendored Prism copy until the DEC-023
  switch, then the first qualifying release. Which screens wait for component wave 1 is open (OQ-019).
````

## 56. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/seed-data.md #0

Score: 1.000

````text
---
id: DEL-KIN-CI-004
title: R1 harness — seed data for development and tests
artifact_type: technical-reference
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CI-RES-001"
  - "SRC-XR-TDD-001"
last_updated: 2026-11-22
review_due: TBC
---
> **Approved: R1 harness specification (DEC-014).** The harness is built directly from these files in `cash-intelligence-code-repo`, through reviewed merge requests, with no BRD or Jira backlog. Restates the approved architecture (§14.3, §15, §5.1–§5.4); it adds no design. Where it and the architecture differ, the architecture wins. Synthetic data only.
The business-feature track builds the `ci-service` read APIs and the frontend against seeded tenant databases, before
any connector exists. The seed sets below are that stand-in. When the data platform delivers, real ingested data
replaces the seed in the same tables, so nothing above the database changes. The schema is the contract: tables and
columns are those of the Flyway changesets in `db/`.
- Synthetic only. Institution, branch, region, device and user names are invented; email addresses use a reserved
  test domain. No production, bank or personal data.
- Repeatable: loading a seed twice gives the same data; a reset returns to the seeded state. Every set has a fixed
  reference date stored with it; history is generated relative to that date, never to today, and the test clock starts
  there.
- Generated, not hand-written: the existing generator (`tests/db/gen`) is the starting point. It already writes the
  catalogue rows, the tenant's reference data, staged iQ journals and the facts derived from them, and the tenant's
  configuration document.
- Every seed set states what it contains and the results the tests should see (counts, totals, flags), so the tests
  check the seed and the seed checks the code.
| Set | Purpose | Shape |
|---|---|---|
| `small` | Daily development, unit and API tests | 2 tenants on one catalogue; per tenant 2 regions, a few branches, a mix of ATMs, TCRs/TCDs and linked coin dispensers; about 200 days of history ending on the set's reference date, the last 45 days also staged |
| `roles` | Access and scoping tests | `small` plus users per role: admin, user with assigned branches, user with enterprise access, service provider with assigned device models, service provider with none (no device or location rows; the global catalogues stay readable, §11); a partner serving both tenants |
| `large` | Page timings | One tenant with 5,000 devices, 180 days, 14 staged (as the existing timing runs) |
| `offboard` | Tenancy tests | A third tenant to offboard and re-onboard |
Feature behaviour (a rule on each side of its threshold) is not a seed set: each feature's tests make their own data
on top of these sets (`testing-with-the-harness.md` §4).
- **Catalogue:** tenants, routing keys, source instances and feeds, run headers, service providers and their tenant
  grants.
- **Reference:** locations (region → branch), devices, device models and bin profiles, denominations, error catalogue.
- **Facts:** current inventory, EOD and SOD snapshots, daily activity, location rollups, cash orders and loads,
  device health and downtime, forecasts and projections.
- **Configuration:** the tenant's configuration document (settings and rule parameters) with the defaults of
  `02-requirements/default-threshold-settings.md`, plus a non-default variant for the settings tests.
- **Access:** CI users, roles, branch assignments, service-provider model grants.
- **Operational:** rule state, breaches, alerts and service records from the seed's jobs.
- Given the `roles` set, when each role signs in, then it sees exactly its scope; the service provider with no models
  gets no device or location rows and only the global catalogues (§11).
- Given a seed set, when it is loaded, then its counts, dates and totals match `dev/seed/sets.json` and no row crosses
  tenants.
- Given the seed is loaded twice, then the data is unchanged; given a reset, then the seeded state returns.
- Whether the generator stays SQL (as today) or moves into the Kotlin test tooling with the services.
- None on dates: every set has a fixed reference date (§1).
````

## 57. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/delivery-model-and-gates.md #0

Score: 1.000

````text
---
id: DEL-KIN-CI-001
title: Delivery model — how requirements, BRDs, backlog and specs relate
artifact_type: delivery-model
status: proposed
content_state: proposed
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-ASTRA-IMPL-001"
  - "SRC-CONF-CIR-001"
last_updated: 2026-12-07
review_due: TBC
---
> **Proposed: not yet approved (DEC-012).** A recommendation by the Cash Intelligence architecture owner. It needs the
> Lead Product Owner and the Golden Repo Administrator to agree before Astra flows treat it as a rule. Until then, generated
> output may follow it but must not cite it as approved.
| Layer | Where | Role |
|---|---|---|
| Requirements (`REQ-CI-*`), business rules, thresholds, glossary | This repository, `02-requirements/` and `01-business-product/` | The editable source. Every change is made here first, through a merge request |
| Architecture (§1–§16, Appendix A) | This repository, `products/cash-intelligence/` | The design baseline (DEC-006). Specs follow it |
| BRD | Astra | A snapshot of the requirements for one release. Generated, reviewed, approved; never edited by hand and never a second source |
| Backlog (Initiative › Feature Release › Epic › Story › Task) | Jira `ACI`, generated by Astra | Generated only from an approved BRD |
| Specs | Astra, one per epic or story | Generated from the approved backlog and this repository |
| Code | `cash-intelligence-code-repo` (DEC-011) | Written from the specs; reviewed by people and CodeRabbit |
Rules:
- **GOV-CI-001 Golden repo wins.** Where a BRD, backlog item or spec differs from this repository, this repository is
  right. The fix is either a change here (merge request) followed by regeneration, or a correction of the generated
  item to match this repository.
- **GOV-CI-002 BRDs restate, they do not add.** Every functional requirement in a business BRD cites the `REQ-CI-*`
  row it comes from. Every requirement in a technical BRD (harness, data platform) cites the architecture section it
  comes from (`§n`, or the file under `products/cash-intelligence/`), or a `REQ-CI-*` row where one applies. A BRD
  requirement that cites nothing is rejected in review. A gap found while reviewing is recorded in
  `02-requirements/assumptions-dependencies-open-questions.md`, not answered in the BRD.
- **GOV-CI-003 Backlog only from an approved BRD.** The backlog workflow attaches the approved BRD. The one exception is
  the R1 harness (§3, DEC-014): it is built directly from `05-delivery/harness/` through reviewed merge requests in
  the code repository, with no BRD or Jira backlog.
- **GOV-CI-004 Specs follow the architecture.** A spec uses the tables, columns, services, units and rules of the
  architecture and the Flyway changesets in the code repository. A spec that needs something different is not
  approved; the difference becomes a change to the architecture here first (and to `db/` through a new changeset),
  then the spec is regenerated.
- **GOV-CI-005 Change paths.** A wrong detail in one story: correct the story and regenerate its spec. A wrong feature
  or requirement: change this repository, regenerate the BRD from the reviewed version, close the old stories in Jira
  and regenerate stories and specs.
- **GOV-CI-006 Synthetic data only** in fixtures, seeds, scenarios, generated examples and screenshots.
- **Guideline selection:** the Minimum BRD Context Pack (`docs/minimum-brd-context-pack.md`) and this file for
  business BRDs and backlogs; add the
  Architecture Context Pack (`docs/architecture-context-pack.md`) once its selection gates are met. The project keeps
  one saved selection. A new BRD starts from it and then keeps its own copy, so several BRDs can be drafted at once
  with different packs; a BRD keeps the file list, not the file contents, so regenerating it reads the current
  files. The backlog Workflow and Specs use the project selection, so set it to the right pack before each of those
  runs and agree changes with everyone generating in the project.
- **Content goes in selected files, not attachments.** Astra reads selected golden repo files fully; uploaded files
  are only partly retrieved. Content a BRD must restate (scope, acceptance criteria) lives in this repository.
- **BRD form input:** short. Link the Confluence requirements page as additional context instead of retyping
  requirements; the requirements come from the selected files.
- **Backlog workflow:** AI Enhance off (content matches the approved BRD), Golden Repo guidance on, acceptance
  criteria in Gherkin (Given/When/Then), quality mode Full. These are Chat Settings of each workflow session and are
  not saved for the project, so set them at the start of every session.
- **Issue types:** Epic and Story definitions are maintained in Astra to match §5.
R1 has one scope decision (Lead Product Owner), the harness and two BRDs:
| Part | Covers | Source in this repository |
|---|---|---|
| R1 harness (technical, no BRD; DEC-014) | The developers' local environment and test lanes, seed data, simulators, pipeline | `05-delivery/harness/` (intent, source shapes, seed data); §14.3 `repositories-and-local-development.md`; §15 |
| R1 data platform (technical) | Connectors, ingestion, staging, reconciliation, reference sync, daily facts, jobs, tenancy | `integrations/`, `data/`, §14 |
| R1 business | The 84 `REQ-CI-*` requirements: pages, roles, settings, alerts | `02-requirements/`, `01-business-product/`; architecture for how |
If the business BRD is too large to review well, it is split by Jira Feature Release under the same R1 scope.
**Order.** The harness comes first. Its first increment (H1: database, Flyway, seed data, service and frontend
skeletons, identity and configuration stand-ins, pipeline) unblocks the business work. Its second (H2: source
simulators and contract tests) unblocks the data-platform work that reads a source: connectors, reader adapters and
the per-run schema checks. Data-platform work inside CI (staging to core transforms, jobs, reconciliation) can start
after H1, from seeded staging rows. Both tracks then run in parallel and meet at an integration milestone where
ingested data replaces the seed.
Astra generates each backlog on its own and does not link items across BRDs. The schema is the contract between them:
business features read CI's tables, the data platform fills them, and until it does a named seed set stands in.
| Business area (`REQ-CI-*`) | Reads | Filled by (data platform) | Stand-in until then |
|---|---|---|---|
| Roles & Access Control, Profile (`ROLE`, `PROF`) | `acc_*`, scope views | CI admin and KBOP token (§11) | Mock token issuer; `roles` seed |
| Dashboard (`DASH`) | the tables of the areas below | as below | `small` seed |
| Current Device Inventory (`CDI`) | `cash_device_inventory_current`, `ref_device`, `ref_location` | iQ live inventory (TCR), CO balances (ATM), reference sync | `small` seed |
| Historic EOD Inventory (`HEOD`) | `cash_inventory_snapshot` | iQ start inventory, CO balances, EOD job | `small` seed |
| ATM Cash Replenish History (`ARH`) | `cash_cash_order`, `cash_replenishment` | CO orders and loads | `small` |
| Cash Order Management (`COM`) | `cash_device_projection`, `fcst_*`, `cash_cash_order` | CO PreForecast, TCR forecast and projection jobs | `small` |
| Branch Cash Positioning (`BCP`) | `cash_location_daily_activity`, `ops_vault_balance_entry`, `ref_location` | rollup step, user entry | `small` |
| Overstock Analysis (`OSA`) | `cash_device_daily_activity`, `cash_inventory_snapshot` | iQ journals, CO positions, EJ | `small` |
| TCR Device Health, TCR Usage & Health (`TDH`, `TUH`) | `health_*`, `ops_*` rule state and service records, `cash_device_daily_activity` | iQ journals and downtime, rule sweep | `small` |
| ATM Usage (`AUSE`) | `cash_device_daily_activity` | CO positions, EJ | `small` |
| Settings (`SET`) | configuration document, `cfg_rule*` | Platform Config Service (§10) | File-backed Config Client |
Seed sets are defined in `05-delivery/harness/seed-data.md`. Area codes are the prefixes in `02-requirements/requirements-index.md`.
After each backlog is pushed, the Jira items that depend on another BRD's items are linked ("is blocked by").
A story is ready for a spec and a coding agent when:
- it cites its `REQ-CI-*` rows (business stories) or its architecture sections (technical stories);
- its acceptance criteria are Gherkin scenarios that can be run as tests, including the role and tenant boundaries
  that apply;
- the tables, services and settings it touches exist in the architecture;
- every upstream dependency is done, or a named stand-in from §4 is in place;
- open questions that block it (`§16 Qn`, `OQ-n`) are answered, or the story states the interim behaviour the
  architecture gives;
- it has a named owner.
A story is done when its code is merged with all automated tests passing, including its own tests at the levels of
`harness/testing-with-the-harness.md` §2, written in the same merge request (an endpoint with its end-to-end API test,
a page with its browser test and its measured time), its acceptance criteria pass against the seed or ingested data, review
comments are resolved, and any change to the architecture or requirements it needed is merged here.
Roles are named here; the people who hold them are assigned in the Astra project and Jira, and can change without a
change to this repository.
| Role | In this model |
|---|---|
| Lead Product Owner (one) | Approves the R1 scope and release boundary; agrees DEC-006, DEC-007 and DEC-012; decides when area Product Owners disagree |
| Area Product Owner (one or more) | Reviews and approves the business BRD sections and backlog items for the areas they own (by `REQ-CI-*` area); one owner per area. With no area owner, the Lead Product Owner covers the area |
| Cash Intelligence architecture owner (Tech Lead) | Owns the architecture; reviews every BRD for traceability; approves technical BRDs and the harness specification (DEC-014) unless the Lead Product Owner decides otherwise |
| Golden Repo Administrator | Approves changes to this repository and the Astra file selection |
````

## 58. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/default-threshold-settings.md #0

Score: 1.000

````text
---
id: REQ-CI-THRESH
title: Default Threshold Settings
artifact_type: configuration-defaults
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Default Threshold Settings"
related_requirements:
  - "REQ-CI-SET-001..009"
last_updated: 2026-10-28
review_due: TBC
---
**Source:** `SRC-CONF-CIR-001` §Default Threshold Settings. Source-backed; values transcribed without modification.
The source states: these are the default values that drive the Dashboard widget calculations, and all values are configurable in Settings.
| Setting | Default | Used by |
|---|---|---|
| Downtime threshold | 240 minutes (4 hours) | TCR Device Health |
| Maintenance threshold (notes moved) | 400,000 | TCR Device Health |
| Error frequency threshold | 5 errors in last 7 days | TCR Device Health (proactive) |
| Overstock dispense-exceeds count | 10 | Overstock Analysis |
| Overstock average discrepancy | $20,000 | Overstock Analysis |
| Overstock lookback | 90 days | Overstock Analysis |
| Bill acceptor days-until-full threshold | 3 days | Cash Order Management |
| Days-until-empty threshold | 5 days | Cash Order Management |
| Unscheduled order threshold | 2 | ATM Cash Replenish History |
| Vault minimum (default rule) | $25,000 | Cash Order Management |
| Acceptable discrepancy (default rule) | $5,000 | Overstock Analysis |
| Unscheduled order cost | $350 | ATM Cash Replenish History |
| Maintenance alert frequency (default) | Once a week | TCR/TCD Maintenance alerting |
| Maintenance alert time (default) | 23:00 (client local) | TCR/TCD Maintenance alerting |
| Branch cash variance threshold | 20% | Branch Cash Positioning |
| Branch rebalance target days | 14 days | Branch Cash Positioning |
- The source does not state a default for the *branch rebalance minimum working balance floor* referenced in `REQ-CI-BCP-006`, nor for the cost-of-funds/insurance inputs beyond the 5% screen default in `REQ-CI-OSA-003`. See open questions.
- Threshold ranges and step sizes (where the source specifies them) are captured in `req-settings.md`, not here.
````

## 59. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/navigation-and-routes.md #0

Score: 1.000

````text
---
id: ARC-KIN-CI-001
title: Navigation and Routes
artifact_type: navigation-spec
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Dashboard"
  - "SRC-CONF-CIR-001 §Roles & Access Control"
last_updated: 2026-10-28
review_due: TBC
---
**Source-backed.** Only what the source states.
- "My institution" navigation — contains the analytics pages (`REQ-CI-ROLE-001/002`).
- "Admin" section — contains Settings; Admin only (`REQ-CI-ROLE-001/002`).
- For Service Providers, navigation hides all pages except TCR/TCD Maintenance Status and TCR/TCD Usage and Health; any other route redirects to TCR/TCD Maintenance Status (`REQ-CI-ROLE-003`).
| Widget | Route |
|---|---|
| Current device inventory | `/inventory` |
| Historical EOD inventory | `/historical` |
| ATM cash replenish history | `/replenish-history` |
| Cash order management | `/forecasting` |
| Overstock analysis | `/overstock` |
| TCR device health | `/health` |
| Device usage | `/usage` |
Routes for Branch Cash Positioning, TCR Usage Health, Settings, Profile and the Dashboard itself are not stated (OQ-004).
- Breadcrumb drill-down Region → Branch → Device with picker menus and count chips; device level does not drill further.
- Period presets with Custom start/end date pickers (presets vary by page; see per-area requirement files).
- Device Type pill: Both (default), ATMs Only, TCRs Only (Current Device Inventory, Historic EOD Inventory, Overstock Analysis).
- Responsive widget grid: 1 column xs, 2 md, 3 lg (`REQ-CI-DASH-001`).
- Y-axis abbreviated in thousands (k); tooltips currency-formatted.
- Tables: sortable; pagination 10/25/50/100; empty-state message when nothing is flagged.
````

## 60. 1492375953:cash-intelligence-golden-repo/cash-intelligence/product-manifest.yaml #0

Score: 1.000

````text
product_id: PROD-KIN-CI
name: Cash Intelligence
status: draft
business_owner_role: TBC
technical_owner_role: TBC
data_owner_role: TBC
primary_domains:
  - cash-operations-analytics
  - device-inventory-and-forecasting
  - tcr-tcd-device-health-and-usage
source_refs:
  - SRC-CONF-CIR-001
last_updated: 2026-10-28
````

## 61. 1492375953:cash-intelligence-golden-repo/global/04-security-privacy-regulatory/context-handling-baseline.md #0

Score: 1.000

````text
---
id: GR-SEC-001
title: Context Handling Baseline
artifact_type: security-baseline
status: draft
content_state: derived
owner_role: Security Lead (TBC)
source_of_truth: golden-repo
source_refs:
  - "SRC-ASTRA-IMPL-001 §4, §6, §8"
last_updated: 2026-10-28
review_due: TBC
---
- Never store passwords, PATs, API keys, private keys, certificates, connection strings or session tokens in this repository. Provider credentials are entered only through Astra source configuration.
- Never store personal data of financial-institution end customers or members (names, account numbers, SSNs or any other PII), uncontrolled production data, or customer data outside its approved boundary. Field *names* such as "Technician Name" or "Recipient emails" may be documented; field *values* may not.
- Use a separate repository where customer, tenant, legal-entity, data-residency or jurisdictional separation is required. A top-level folder is not a security boundary.
- Use provider-side repository permissions, branch protection, required pull requests and CODEOWNERS to control change. Astra does not enforce these.
- Any legal, compliance or regulatory guidance added to this repository must be reviewed by Kinective's Legal team before it is relied upon or selected as Astra context.
````

## 62. 1492375953:cash-intelligence-golden-repo/cash-intelligence/architecture/repositories-and-local-development.md #0

Score: 1.000

````text
---
id: ARC-KIN-CI-108
title: Cash Intelligence architecture — 14.3 Repositories, deployment and local development
artifact_type: architecture
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-XR-TDD-001"
  - "SRC-CI-RES-001"
last_updated: 2026-12-07
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
**Repositories.** CI has two: the golden repo (requirements, architecture, decisions and open questions, read by Astra
and reviewers) and one code repository, `cash-intelligence-code-repo` (https://gitlab.com/kinective.io/internal/abs/cash-intelligence/cash-intelligence-code-repo), laid out as the Crossroads ABS repository convention
expects. One code repository, because ci-ingest and ci-service share one schema, so a schema change and the code that
uses it ship in one merge request, and the registration tooling expects one repository per ABS. The CO connector,
which runs at the bank and is released on its own schedule, has its own pipeline in the same repository.
```
cash-intelligence-code-repo/
  services/ci-ingest/  services/ci-service/   Kotlin and Ktor; ci-service builds the api and jobs units
  connectors/co-connector/
  frontend/                       React web component on Prism React (Crossroads micro-frontend template), served by ci-service api
  schemas/config/product.v1.json  configuration schema (Contract 9)
  config/ingress/                 ingress routes (D-19)
  db/tenant/                      Flyway changesets for every tenant database (platform fleet runner)
  db/catalog/  db/audit-archive/  Flyway changesets for ci_catalog and the audit archive (CI's own job, §14.1)
  db/tools/                       history-trigger generator (§15 Versioning)
  tests/db/                       data generator, seed checks, reconciliation oracle, lineage check (the database
                                  tests are Kotlin, next to the code they test)
  dev/                            local environment (below)
  deploy/                         Helm chart, values per environment, Harness pipelines, OpenTofu modules
  docs/brief.md
```

- **Database.** Migrations live in `db/`, not in a service, because both services use the schema and migrations run
  before either rolls out. The baseline is the tested DDL (`research/86`), with the seed data in a changeset of its own.
  Every later change is a new changeset (§14.1 Schema changes); one that alters a versioned table regenerates its
  history triggers. Who runs the tenant changesets when several units share one database is open (§16 Q50).
- **Deployment.** `deploy/` holds a Helm chart for CI's deployables (ci-ingest, ci-service `api` and `jobs`, the
  maintenance and migration jobs) with values per environment, the Harness pipeline definitions, and OpenTofu modules
  (ADR-027) for what CI owns outside the chart: namespace resources, IAM roles and caller identities per unit, alarms.
  It holds non-secret values only. Secrets stay in AWS Secrets Manager and `deploy/` only names them; product and
  tenant settings live in the Platform Config Service (§10.1); tenant databases, buckets and credentials are
  provisioned by the platform (§14.1). Crossroads has published no ABS repository template yet; its micro-frontend template (SRC-XR-MFE-001) shapes ci-service `api` and `frontend/`, and CI adopts a repository template when one is published.

**Local development environment.** CI is developed, and tested end to end by its developers (DEC-031), without any outside system. Each outside
system sits behind an interface in the services, with a real adapter and a local one chosen by configuration, so no
code branches on a development mode. `dev/` holds one Docker Compose file with profiles (database only; with the
sources; everything):

| Outside system | Local stand-in |
|---|---|
| Tenant databases, `ci_catalog`, audit archive, Flyway fleet runner | MySQL 8.4 with two tenants, the catalogue and the archive, built by the same changesets and a script that does what the platform's provisioning job does |
| Audit archive in the tenant's S3 bucket under Object Lock (§13) | A database, `ci_audit_archive`, holding the archived audit rows and chain segments of every tenant, written only by the maintenance job's archive login; append-only by its own triggers. |
| Per-tenant S3 bucket with Object Lock | MinIO, which supports Object Lock. MinIO no longer publishes container images, so the stand-in is built from its last source release *(Proposed: not part of the approved baseline until the architecture owner approves it.)* |
| iQ's Mongo copies (`s4_sync_cfm_*`) | Mongo with an iQ simulator that writes documents for two clients, including deletes, renames and an unknown client. The stand-in runs MongoDB 7.0: 8.x exits at start on Linux 6.19 to 7.0.13 (MongoDB SERVER-121912), which shared lab hosts run; iQ's own version is part of §16 Q3 *(Proposed: not part of the approved baseline until the architecture owner approves it.)* |
| iQ Kafka topic (tier C) | One Kafka node with several partitions, so per-partition checkpoints and parking are exercised |
| Cash Optimizer and `EJ_TRANSACTIONS` at the bank | A CO database with the allowlisted tables and a CO simulator (daily imports, approvals that change rows, EJ loads), read by the real CO connector. Until the batch interface through the Ingress Gateway is designed (§5, §16 Q43), the connector has its read side only and writes its batches to a local outbox *(Proposed: not part of the approved baseline until the architecture owner approves it.)* |
| Crossroads Ingress Gateway | A stub that checks the token, strips client-supplied institution headers and forwards to ci-ingest |
| Auth0 through KBOP | The template server library's development mode (`AUTH_MODE=dev`: unsigned tokens, as the shell's DevLogin mints them) to run the app, and a mock token issuer with its own JWKS for the security tests: tokens per role and tenant, and bad ones (wrong signature, expired, wrong institution). |
| KBOP shell | The template's development harness page (`@kinective/crcommons-mfe-web`), which mounts the micro-frontend and passes it a token. |
| Platform Config Service | CI's configuration interface with a local adapter that reads `dev/config`, validates each document against CI's schema and notifies on change; no stand-in of the Config Service API. The real adapter is the Crossroads services SDK once delivered, or its test double if Crossroads ships one (§16 Q49, Q62). |
| Crossroads libraries | The template's libraries (`crcommons-mfe-server` and the modules it needs, and later `@kinective/crcommons-mfe-web`) as a committed copy built from a pinned `crossroads-commons` commit, a temporary measure in the code repository until they are published to JFrog (§16 Q61); Prism as the template's vendored copy until a published release supports React 19, has the rail-panel Sidebar and Crossroads' web half is written against it, then from JFrog Artifactory (`kux-npm-dev-local`) (DEC-023). |
| Secret store | Local credentials per tenant and unit, never committed |
| Email | Mailpit, which captures outgoing email so tests can check alerts and reminders |
| Time | A clock the tests control, so cut-offs, snapshots, reminders and lease expiry run without waiting |

- Two replicas of each service run, so leases, epoch fencing and the change signal (§14.2) are exercised.
- Data is synthetic only, from scenario files; each scenario states its expected result and the end-to-end tests check
  it. No production or personal data enters the environment.
- Contract tests run the same checks against each simulator and, where access is granted, against the real system's
  development instance, so the simulators do not drift (§16 Q53). The schema fixtures of §5.4 feed both.
- Where Crossroads ships test doubles (the services SDK, the token issuer), CI uses them instead (§16 Q49): today the template's development token mode and its test helpers (`crcommons-mfe-testing`).
- Every Crossroads platform service CI's services call sits behind an interface of CI's own, with a local adapter for
  development and tests and the Crossroads services SDK as the real adapter (DEC-022). In R1 that is the
  Platform Config Service, unless the open Crossroads rulings add one (§16 Q35: email egress through the gateway, b;
  outcomes recorded in Datava, c): CI publishes no events, and the Ingress Gateway is a route into ci-ingest, not a
  service CI calls. The micro-frontend template's libraries are not part of the SDK and are used directly (DEC-021).
````

## 63. 1492375953:cash-intelligence-golden-repo/global/03-engineering-architecture/crossroads-abs-obligations.md #0

Score: 1.000

````text
---
id: GR-ARC-001
title: Crossroads Foundation — Obligations for an ABS (TDD v0.5)
artifact_type: platform-obligations
status: draft
content_state: source-backed
owner_role: Crossroads Foundation architecture owner (TBC)
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-XR-TDD-001"
last_updated: 2026-11-03
review_due: TBC
---
**Source-backed, draft.** Every rule below is stated in `SRC-XR-TDD-001`: the Crossroads Foundation Technical Design
Document v0.5 (Draft, 2026-10-29), `kinective.io/internal/platform/crossroads/crossroads-foundation`, commit
`8c55357`, file `docs/architecture/crossroads-technical-design.md`. `TDD:n` is line n of that file at that commit. The
TDD is itself a draft: re-check these lines when a newer version is published, and treat the TDD, not this summary, as
authoritative. This file holds no product facts; how Cash Intelligence applies each rule is in
`products/cash-intelligence/architecture/crossroads-platform-fit.md`.
| Rule | TDD |
|---|---|
| One stack for the platform and every ABS (D-21): Kotlin on JDK 25 LTS with Ktor, Gradle with Kotlin DSL; no second server framework | TDD:371–377 |
| One OpenAPI 3.2 document per API, with `institutionId` in every operation and `x-pii` on every string field (Contract 17); one AsyncAPI document per ABS. *CI: `x-pii` is met; `institutionId` is bound from the token instead, asked as §16 Q64* | TDD:382–383 |
| Shared cache: every key carries the institution; nothing PII-bearing in a shared cache | TDD:380 |
| Frontend: React with the Prism 2.0 React library (`@kinective/prism-react`), shipped as child micro-frontends of the KBOP shell (D-23) | TDD:378 |
| Every service containerized; AWS only (D-10); Amazon EKS, with separate node pools for platform services and ABS workloads. The TDD still lists the database engine and hosting as open (TDD:405, below); Cash Intelligence tracks the gap as Q21 and finding F8 | TDD:387 |
| Service packaging is the ABS's choice: one deployable each or split by solution, scaling profile or blast radius | TDD:511 |
| No platform or ABS service gets a public endpoint; the Platform Gateway reaches targets over internal networking | TDD:863 |
| Rule | TDD |
|---|---|
| One logical database per institution per ABS, and one object-storage bucket per institution per ABS | TDD:394–396, 386 |
| One database credential per institution per deployment unit, brokered from the platform secret store, so a mis-routed connection fails at authentication | TDD:399 |
| Migrations are Flyway SQL changesets, one history table per institution database, applied across the fleet by a platform-owned runner | TDD:402 |
| Open: connection fan-out at hundreds of institutions (R-34), and the database engine and hosting | TDD:405 |
| Rule | TDD |
|---|---|
| Publish only through the Foundations SDK, which validates the envelope against the registered schema and refuses to publish without `institutionId` | TDD:415 |
| The Platform Gateway is the only way a worker or agent reaches any system, including the ABS's own (D-24) | TDD:464 |
| The Data Triage service is the only consumer of every `crossroads.<abs>.ingress.v1` topic; batch and file facts arrive there through the SDK's batch processing | TDD:517 |
| Publish state changes, not aggregates (R-17) | TDD:1161 |
| Crossroads is a shared execution spine, not a replacement for an ABS's own systems | TDD:912 |
| Rule | TDD |
|---|---|
| Contract 16: the OIDC token from the KBOP shell carries `institutionId`, `partnerId` where relevant, roles and scope | TDD:529 |
| Contract 9: product configuration is a JSON Schema per ABS; every schema needs a `version`, an `inferenceGateField`, an `autonomyLevel` and a published range for every numeric field | TDD:472, 476 |
| The configuration store is the platform `config` schema, PII-free, one per institution | TDD:478 |
| The ABS defines the parameters FI staff may set; whether activation needs approval is the ABS's choice | TDD:922 |
| An ABS declares which facts and outcomes it writes back to Datava, through `datava.recordOutcome` | TDD:946 |
| Rule | TDD |
|---|---|
| Step 11: verification and the cross-institution isolation test | TDD:970 |
| Definition of done: seven go-live gates | TDD:975 |
| Do not publish with a raw Kafka client, publish to the audit or errors topics, or publish without `institutionId` | TDD:990 |
| Do not keep run state anywhere but Conductor and the registry; ABS tables hold domain data, not orchestration state | TDD:991 |
| Do not hold, cache or display another institution's data in any store, prompt or view, including aggregate benchmarks unless they are anonymized by design and approved by Legal | TDD:994 |
> **Legal review required.** The isolation, benchmark and personal-data rules above touch compliance. Kinective's Legal
> team must review any reliance on them before it is treated as approved guidance.
````

## 64. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/08-evidence-decisions/source-index.md #0

Score: 1.000

````text
---
id: EVID-KIN-CI-001
title: Source Index and Authority Register
artifact_type: source-index
status: draft
content_state: derived
owner_role: Golden Repo Administrator
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-ASTRA-IMPL-001"
  - "SRC-REF-GR-001"
  - "SRC-XR-TDD-001"
  - "SRC-JIRA-BAP-001"
  - "SRC-CONF-PRD-001"
  - "SRC-CI-RES-001"
  - "SRC-PRISM-UI-001"
  - "SRC-FIGMA-PRISM-001"
  - "SRC-CLAUDE-PRISM-001"
  - "SRC-DOC-PRISM-001"
  - "SRC-MTG-PRISM-001"
last_updated: 2026-11-19
review_due: TBC
---
| Source ID | Source | Authority for Cash Intelligence facts | Usage |
|---|---|---|---|
| `SRC-CONF-CIR-001` | Confluence page *Cash Intelligence Requirements*, space BrAu (Branch Automation), page ID 2473689093, version 30, last modified 2026-10-19, read 2026-10-28 | **Primary and only authoritative source** | All requirements, rules, roles, thresholds |
| `SRC-ASTRA-IMPL-001` | *Astra Golden Repository Guideline — Current Implementation Standard* (uploaded file `Astra_Golden_Repo_Current_Implementation_Guideline.md`) | Not a Cash Intelligence source | Repository structure, content rules, Astra boundaries |
| `SRC-REF-GR-001` | *Northline Grocers Golden Repo v2* (uploaded zip) | **Never authoritative** | Structural pattern reference only |
| `SRC-PROTO-001` | Cash Intelligence prototype `cash-analytics` | Not ingested | Excluded from this draft by instruction |
| `SRC-PRISM-UI-001` | Prism 2.0 design-system repository: GitLab `kinective.io/internal/ux/prism/prism2.0`, branch `monorepo`, commit `8c4c80bb` (2026-11-18), release 3.0.0 (2026-11-13); files read: `ai-resources/AGENTS.md`, `design.md`, `accessibility.md`, `casing.md`, `CHANGELOG.md`, `README.md`, `docs/USING-PRISM.md`, `docs/reference/README.md`, `packages/prism-mcp/README.md`, `docs/DECISIONS.md`; read 2026-11-19 (record: `source-records/prism2.0-monorepo-8c4c80bb.md`) | **Authoritative for the Prism UI layer** (tokens, components and their status, agent rules, accessibility targets, naming, package access); not a source of Cash Intelligence product facts. Wins over `SRC-CLAUDE-PRISM-001` and `SRC-DOC-PRISM-001` where they differ. Ingested from 2026-11-19 (DEC-017); the hold of DEC-003 is lifted | UI-layer rules, the token and component vocabulary, component availability, build-stage wiring; cited `SRC-PRISM-UI-001 <path> §<heading as written>` |
| `SRC-FIGMA-PRISM-001` | Figma file *Prism 2.0*, `Dbh3fLPGHxMLttXZVbpIMs` | Prism's own design source of truth (SRC-PRISM-UI-001 README.md); **not ingested**: not readable by Astra | Referenced only; its values reach this repository through `SRC-PRISM-UI-001` |
| `SRC-CLAUDE-PRISM-001` | Claude Design artifact *Prism Design System*, claude.ai artifact `7i5rg89uGXunHyDUEAzHnY`, version 44, synced from the Prism Figma-matched reference build on 2026-10-22; read 2026-10-27 | Secondary: renders the reference build, which is ahead of the published packages; `SRC-PRISM-UI-001` wins where they differ | The Figma-only component list, the page templates |
| `SRC-DOC-PRISM-001` | *Prism and the Golden Repo*, Word document by the Sr. Product Design Manager, 2026-10-22, shared in Slack (`prism_and_the_golden_repo.docx`) | Secondary: intent and plan for Prism in the Golden Repo; superseded by `SRC-PRISM-UI-001` where they differ | Tier placement of Prism content; the precedence between a product Figma file and Prism |
| `SRC-MTG-PRISM-001` | Meeting *Prism UI Layer — Golden Repo — Cash Intelligence*, 2026-10-29, Teams transcript | Secondary: decisions and instructions only, no product facts | Curate Markdown rather than ingest Figma; validate adherence with a designer |
| `SRC-XR-TDD-001` | Crossroads Foundation *Technical Design Document* v0.5 (Draft, 2026-10-29): GitLab `kinective.io/internal/platform/crossroads/crossroads-foundation`, commit `8c55357`, `docs/architecture/crossroads-technical-design.md` | Authoritative for **Crossroads platform rules**; not a source of Cash Intelligence product facts | Platform obligations, CI's platform fit; cited `TDD:n` (line n at that commit) |
| `SRC-XR-MFE-001` | Crossroads ABS micro-frontend template, GitLab `kinective.io/internal/platform/crossroads/crossroads-abs-mfe-template`, branch `develop` at `029dde3a` (2026-11-17), with its platform libraries `crossroads-commons` (`develop` at `efef8bec`) and `crossroads-dependency-catalog`. Shared by the Crossroads platform engineer on 2026-11-17 as still subject to change; on 2026-11-19 the same engineer confirmed that `crossroads-docker` does not exist yet and that the template's JDK 17 is incidental (direct messages with the Tech Lead) | Authoritative for **how an ABS frontend is hosted and authenticated on Crossroads** (web component, server half, bearer tokens, Config Client); not a source of Cash Intelligence product facts | §2a, §2b, §11, §14.2, §14.3, DEC-021; cited by repository and commit |
| `SRC-JIRA-BAP-001` | Jira feature release *Cash Intelligence R1* (`BAP-14`) and its epics and stories (`BAP-nn`) | Secondary: reference for the initial scope. `SRC-CONF-CIR-001` wins where they differ | Story keys cited in the architecture |
| `SRC-CONF-PRD-001` | Confluence *Cash Intelligence PRD* v0.1, space BrAu, page ID 2604695582 | Secondary: `SRC-CONF-CIR-001` wins where they differ | Cited as `PRD §n` in the architecture |
| `SRC-CI-RES-001` | Cash Intelligence architecture research and verification notes (`research/00`–`research/95`): source-system code checks (Link/S4, S4DataSync, iQ, Cash Optimizer, KBOP) with file:line evidence, MySQL build and reconciliation runs, the draft DDL and page-query tests (`ddl/`, `tests/`), requirement traces, the Crossroads review and its findings for the Crossroads team. Held by the Cash Intelligence architecture owner; **not in this repository** | Evidence behind the architecture; code wins over notes where they differ | Cited as `research/nn`; available from the architecture owner on request |
Citations use the Confluence section headings as written, e.g. `SRC-CONF-CIR-001 §Cash Order Management`, and the repository requirement IDs `REQ-CI-<AREA>-<nnn>`. No page or paragraph numbers are fabricated. The architecture cites `TDD:n` for line n of `SRC-XR-TDD-001`, `BAP-nn` for Jira stories and `research/nn` for `SRC-CI-RES-001`. Prism is cited by file path and section heading, e.g. `SRC-PRISM-UI-001 ai-resources/design.md §Components`.
Prism's own agent documents are carried verbatim in `global/03-engineering-architecture/prism-*.md` (DEC-018) and refreshed from `SRC-PRISM-UI-001` on each Prism release. The legacy Prism v0.1 steering file in the ESP repository and the prototype's styling are excluded (DEC-019).
The architecture files (content state *approved-design*, DEC-006) are authored in this repository by the Cash Intelligence architecture owner. They are not a registered source: they are a design grounded in the sources above, approved by its owner on 2026-11-05 as the R1 baseline.
The verbatim page body is retained at `source-records/cash-intelligence-requirements-confluence-v30.md`. The record for `SRC-PRISM-UI-001` is the Git commit itself, with the files and blob IDs listed in `source-records/prism2.0-monorepo-8c4c80bb.md`. Source records are immutable evidence; edit the derived files, not the record.
````

## 65. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md #0

Score: 1.000

````text
---
id: DATA-KIN-CI-001
title: Conceptual Data Dictionary
artifact_type: data-dictionary
status: draft
content_state: derived
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
last_updated: 2026-10-28
review_due: TBC
---
**Derived.** Attributes are collected from the column lists, dialog fields and rule definitions in `SRC-CONF-CIR-001`. Types, keys, retention and sources are not stated and are not inferred.
| Entity | Attributes named in source | Where |
|---|---|---|
| Region | name; count of branches | drill-down, breadcrumbs |
| Branch / Site | name; region; geolocation (implied by map marker); vault total; vault minimum; forecast availability; cash share discrepancy; flags | `REQ-CI-AUSE-003`, `REQ-CI-COM-006`, `REQ-CI-BCP-003` |
| Device (common) | name; type (ATM / TCR / Coin Dispenser); model; branch; region; cash on hand / current inventory; denomination breakdown ($100…$0.01); EOD total; SOD; dispensed; deposited; net; average inventory; average discrepancy (lowest, highest); transaction count | multiple |
| ATM (specific) | bill acceptor level, days until full; days until empty; next scheduled order; replenish schedule; total / scheduled / unscheduled orders; amount replenished; cash order amount; predicted usage; recommended order; bill breakdown | `REQ-CI-ARH-*`, `REQ-CI-COM-*` |
| TCR (specific) | notes moved; uptime %; downtime (min); current downtime (h:m); errors (7d, 30d); left / right / access usage %; L/R imbalanced; Connected to Hub; Communication Mode; last service; linked Coin Dispenser | `REQ-CI-TDH-*`, `REQ-CI-TUH-*` |
| Error occurrence | message / description; error code; severity (Low/Medium/High; Severity 2, Severity 3 in export); occurrences; date & time; per-occurrence downtime | `REQ-CI-TUH-004/006`, `REQ-CI-SET-003` |
| Cash order | ATM; date / day of week; classification (scheduled / unscheduled); amount | `REQ-CI-ARH-008` |
| ATM replenish order schedule | name; frequency (Daily/Weekly/Every 2 weeks/Monthly); scheduled day of week; per-denomination note counts with computed values and totals; assigned ATMs | `REQ-CI-SET-008` |
| Preventative maintenance rule | name; notes-moved number; assigned devices; recipient emails; alert frequency; alert time (HH:mm client local) | `REQ-CI-SET-002` |
| Proactive service rule | name; rule type (Severity / Error Code); severity; frequency over 7 days; assigned devices; trigger error codes grouped by model | `REQ-CI-SET-003` |
| Acceptable discrepancy rule | name; acceptable dollar amount; assigned devices | `REQ-CI-SET-005` |
| Vault minimum rule | name; minimum dollar amount; assigned branches | `REQ-CI-SET-007` |
| Threshold settings | downtime threshold (min); dispense-exceeds count; average discrepancy threshold ($); overstock lookback (days); days-until-empty; bill-acceptor days-until-full; unscheduled order threshold; unscheduled order cost ($) | `req-settings.md` |
| Service record | device; maintenance type (Device down / Preventative / Proactive service); service date; technician name; service notes; uploaded file | `REQ-CI-TDH-005` |
| Maintenance alert | rule; device; branch; initial vs reminder; alert tracking cleared on resolution | `REQ-CI-TDH-006` |
| Rebalancing move | move from; move to; amount (rounded to $100); vault cash drawn; shortfall | `REQ-CI-BCP-006` |
| User | email; name; avatar initials; phone; role (Admin / User / Service Provider); assigned branches/sites; enterprise access; serviced device models (Service Provider) | `REQ-CI-ROLE-*`, `REQ-CI-PROF-001` |
Personal data note: user name, email and phone, and technician name, are personal-data fields. Values must never be stored in this repository (`global/04-security-privacy-regulatory/context-handling-baseline.md`).
````

## 66. 1492375953:cash-intelligence-golden-repo/astra.yaml #0

Score: 1.000

````text
version: 1
project: branch-automation-cash-intelligence
source_authority:
  - SRC-CONF-CIR-001
minimum_brd_context_pack:
  - projects/branch-automation-cash-intelligence/01-business-product/business-context.md
  - projects/branch-automation-cash-intelligence/01-business-product/scope-and-boundaries.md
  - projects/branch-automation-cash-intelligence/01-business-product/personas-and-roles.md
  - projects/branch-automation-cash-intelligence/01-business-product/business-rules.md
  - projects/branch-automation-cash-intelligence/01-business-product/glossary.md
  - projects/branch-automation-cash-intelligence/02-requirements/requirements-index.md
  - projects/branch-automation-cash-intelligence/02-requirements/default-threshold-settings.md
  - projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md
  - projects/branch-automation-cash-intelligence/03-design-architecture/navigation-and-routes.md
  - projects/branch-automation-cash-intelligence/03-design-architecture/external-touchpoints.md
  - projects/branch-automation-cash-intelligence/04-data-ai/conceptual-data-dictionary.md
  - projects/branch-automation-cash-intelligence/08-evidence-decisions/source-index.md
  - projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md   # DEC-012, proposed
  - projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md   # what the code repo already holds
full_requirement_detail:
  - projects/branch-automation-cash-intelligence/02-requirements/req-*.md
source_authority_platform:
  - SRC-XR-TDD-001
architecture_context_pack:   # approved design (DEC-006); selection gates in docs/architecture-context-pack.md
  - products/cash-intelligence/architecture/architecture-overview.md
  - global/03-engineering-architecture/crossroads-abs-obligations.md
  - products/cash-intelligence/architecture/crossroads-platform-fit.md
  - products/cash-intelligence/architecture/platform-and-services.md
  - products/cash-intelligence/architecture/api-contract.md   # DEC-016
  - products/cash-intelligence/architecture/ci-service-api.openapi.yaml   # DEC-016
  - products/cash-intelligence/data/schema-map.md
  - products/cash-intelligence/data/data-processing-flow.md
  - products/cash-intelligence/integrations/freshness-options.md
  - products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md
  - products/cash-intelligence/architecture/identity-and-access.md
  - products/cash-intelligence/architecture/tenancy-and-deployment-model.md
  - products/cash-intelligence/architecture/deployment-and-scaling.md
  - products/cash-intelligence/architecture/repositories-and-local-development.md
  - products/cash-intelligence/data/mysql-implementation-patterns.md
  - products/cash-intelligence/architecture/open-questions.md
  - projects/branch-automation-cash-intelligence/08-evidence-decisions/decision-log.md
  - projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md   # DEC-012, proposed
  - projects/branch-automation-cash-intelligence/08-evidence-decisions/source-index.md
  - projects/branch-automation-cash-intelligence/05-delivery/code-repo-baseline.md   # what the code repo already holds
full_architecture_detail:
  - products/cash-intelligence/architecture/*.md
  - products/cash-intelligence/data/*.md
  - products/cash-intelligence/integrations/*.md
source_authority_ui:
  - SRC-PRISM-UI-001
prism_ui_context_pack:   # DEC-017, DEC-018, proposed; the UI layer for the spec and build stages, not for BRDs
  - global/03-engineering-architecture/prism-ui-layer.md
  - global/03-engineering-architecture/prism-agent-instructions.md
  - global/03-engineering-architecture/prism-design-rules.md
  - global/03-engineering-architecture/prism-accessibility.md
  - global/03-engineering-architecture/prism-naming-and-casing.md
  - global/03-engineering-architecture/prism-availability.md
  - global/08-approved-patterns-templates/prism-build-stage-pattern.md
  - shared/templates/spec-ui-layer-template.md
  - projects/branch-automation-cash-intelligence/03-design-architecture/prism-ui-layer-map.md
  - projects/branch-automation-cash-intelligence/08-evidence-decisions/source-index.md
test_harness_context_pack:   # with architecture_context_pack, for specs, test cases and work items with acceptance criteria;
- projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md
  - projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md   # DEC-014
  - projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md
  - projects/branch-automation-cash-intelligence/05-delivery/harness/source-shapes.md
  - products/cash-intelligence/architecture/repositories-and-local-development.md
  - shared/templates/spec-verification-template.md
  - shared/templates/test-case-template.md
````

## 67. 1492375953:cash-intelligence-golden-repo/global/03-engineering-architecture/prism-agent-instructions.md #0

Score: 1.000

````text
---
id: GR-ARC-003
title: Prism 2.0 — Instructions for Coding Agents (verbatim AGENTS.md)
artifact_type: platform-obligations
status: draft
content_state: source-backed
owner_role: Product design owner (TBC)
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-PRISM-UI-001 ai-resources/AGENTS.md"
last_updated: 2026-11-19
review_due: TBC
---
> **Verbatim copy, draft.** Everything below this line is ai-resources/AGENTS.md from the Prism 2.0 repository
> (`SRC-PRISM-UI-001`, branch `monorepo`, commit `8c4c80bb`, release 3.0.0, blob `7aaad9b5`), unchanged. It is refreshed
> from the Prism repository on each Prism release and never edited here (DEC-018). Relative links inside it point at
> the Prism repository, not at this one. Where it and the Prism repository differ, the repository wins.
You are building product UI with Prism 2.0, Kinective's design system, from the packages this
repository publishes. This file says what to install, what to import, and which file to read next.
<!-- prism:stamp -->
> **Stamped 2026-11-06.** Describes `@kinective/prism-css` 3.0.0, `@kinective/prism-react` 3.0.0, `@kinective/prism-vue` 3.0.0, `@kinective/prism-contract` 3.0.0, `@kinective/prism-mcp` 3.0.0.
> Ark UI as declared: `@ark-ui/react` `5.40.0`, `@ark-ui/vue` `5.40.0`.
> Registry: `https://kinective.jfrog.io/artifactory/api/npm/kux-npm-dev-local/` (JFrog Artifactory, project `kux`; needs a token). Figma contract 1.0.0, file `Dbh3fLPGHxMLttXZVbpIMs`.
> Generated blocks come from `node ai-resources/build-agent-docs.mjs`; re-run it on every publish.
<!-- /prism:stamp -->
| Package | What it is |
|---|---|
| `@kinective/prism-css` | The token layer (`tokens/*.css`) and one stylesheet per component (`components/*.css`). Both bindings render the same markup against these stylesheets. |
| `@kinective/prism-react` | React 18 components. Named exports, one per component, plus a stylesheet per component. |
| `@kinective/prism-vue` | Vue 3.5 components. Named exports, plus a `createPrism()` plugin and a stylesheet per component. |
| `@kinective/prism-contract` | `prism.contract.json`: the Figma contract (tokens, component API, a11y facts, contrast results), machine-readable. |
| `@kinective/prism-mcp` | An MCP server over the contract: `get_tokens`, `get_component_contract`, `get_component_parts`, `get_a11y_by_criterion`, `check_drift` (plus `get_component`, an alias of `get_component_contract` kept for older clients). |
Packages install from Kinective's JFrog Artifactory (the address is in the stamp above). It
needs an access token, so a project installs them only after its `.npmrc` routes the
`@kinective` scope there with a token; the repository README shows the two lines.
```ts
// React
import { Button } from '@kinective/prism-react'
import '@kinective/prism-react/Button.css' // or '@kinective/prism-react/index.css' for every component
```
```ts
// Vue
import { Button } from '@kinective/prism-vue'
import '@kinective/prism-vue/styles/button.css' // or '@kinective/prism-vue/styles' for every component
```

Load the token layer once, at or above the app root, in this order:
```css
@import '@kinective/prism-css/tokens/prismPrimitive.css';
@import '@kinective/prism-css/tokens/prismTheme.css';
@import '@kinective/prism-css/tokens/prismToken.css';
@import '@kinective/prism-css/tokens/prismSize.css';
@import '@kinective/prism-css/tokens/prismTypography.css';
@import '@kinective/prism-css/tokens/prismFigma.css'; /* Figma code-syntax names; load last */
```

`prismFigma.css` defines the token names Figma uses (`--prism-bg-primary-default`), which is the
vocabulary in [`design.md`](design.md), including the effect composites (`--prism-effect-*`) and
the alpha tokens. Load it last: it is also where the Figma values win over older ones in the files
above it, so without it `--prism-font-family-sans` resolves to Haffer instead of Inter.

Theme and density are attributes on any element; the nearest ancestor wins:

- `data-theme="light"` or `"dark"`. Light is the default; there is no automatic
  `prefers-color-scheme` switch, so set `dark` explicitly. Put a page-level theme on `<html>`.
- `data-density="touch"`, `"kiosk"` or `"mobile"`. Desktop is the default and needs no attribute.
  Density is a device class, not a breakpoint.
[`design.md`](design.md) is the file to load first: the judgment for composing a screen, the full
token vocabulary, and the component list with each component's status. Everything else is a
lookup:
| File | When |
|---|---|
| [`components.md`](components.md) | A component's Figma properties, variant axes and usage |
| [`accessibility.md`](accessibility.md) | The accessibility rules you build to |
| [`raw/a11y.psv`](raw/a11y.psv) | One component's accessibility facts, row by row |
| [`raw/ark-mapping.psv`](raw/ark-mapping.psv) | Which Ark UI machine a component is built on |
| [`casing.md`](casing.md) | You are writing UI copy |
**Do not take token names from `raw/`.** The files there are the Figma export of 2026-10-01 that
the prism-css tests and generators are pinned to. The colour, dimension, typography and
code-syntax files predate the token renames (`bg/primary`, not `bg/primary/default`) and the
Inter/Haffer split, and some component facts predate later Figma changes. The vocabulary in
`design.md` and the property lists in `components.md` are current; where `raw/` disagrees, they
win.
`packages/prism-css/ai/` holds the earlier foundation-layer docs (`llms.txt`, `design-policy.md`,
`accessibility-policy.md`). They predate the components; where they disagree with this folder,
this folder wins.
The Figma file is the source of truth, and this repo is being brought up to it one component at a
time. A component marked **legacy** in `design.md` still has its original API and look: build with
its current props, and do not copy an API from a Figma frame or from another codebase onto it. A
component marked **Figma contract** matches the Figma component's properties and visuals.
If you find the Figma file, the tokens, a component and these docs disagreeing anywhere else, that
is drift, not a choice: build from the token and component the package ships, and report the
disagreement in your handover. Keeping them in agreement is described in the repository
[`README.md`](../README.md#keeping-figma-tokens-components-and-claude-design-in-agreement).
1. **Bind to the semantic layer, never to a primitive.** `bg/primary/default`, not `color/blue/600`.
   `prismPrimitive.css` is published only so the semantic tokens resolve.
2. **Never invent a token or a component.** If what you need is not in `design.md`, stop and ask. A
   missing token is a design-system decision, not an implementation detail.
There is no automated output checker in this repo yet. Check by hand, against `design.md`, that:
- every `var(--prism-…)` you wrote is in the vocabulary and not in its "Not yet defined" list;
- you used no hex, rgb, px or millisecond literal where a token exists;
- you gave no `var()` a literal fallback.
`get_tokens` and `check_drift` in `@kinective/prism-mcp` answer the same questions when you have
tool access.
Never put real member names, account numbers, SSNs or any other personally identifiable data
belonging to a financial institution's end customers into code, fixtures, stories, screenshots or
documentation. Prism sample data is fictional and stays that way. If you are handed real data, flag
it and ask for it to be removed.
````

## 68. 1492375953:cash-intelligence-golden-repo/docs/source-authority-and-provenance.md #0

Score: 1.000

````text
---
id: DOC-KIN-CI-PROV
title: Source Authority and Provenance Notes
artifact_type: generation-notes
status: draft
content_state: derived
owner_role: Golden Repo Administrator
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-ASTRA-IMPL-001"
  - "SRC-REF-GR-001"
last_updated: 2026-11-03
review_due: TBC
---
- All Cash Intelligence facts in this repository were taken from `SRC-CONF-CIR-001` (Confluence page ID 2473689093, space BrAu, version 30, last modified 2026-10-19, read on 2026-10-28). The page body is retained verbatim in `projects/.../08-evidence-decisions/source-records/cash-intelligence-requirements-confluence-v30.md`.
- Requirement files under `02-requirements/` were generated mechanically from that source record: requirement name, user story and acceptance criteria are copied unchanged; only repository IDs (`REQ-CI-…`) and list formatting were added. The source's `Work Items` column is empty for every row and was omitted.
- The Astra guideline (`SRC-ASTRA-IMPL-001`) was used for repository structure, content rules and the global operating guidance. It is not a source of Cash Intelligence facts.
- The Northline Grocers reference repo (`SRC-REF-GR-001`) was used only for structural patterns (front matter, source index, open-questions register, context pack). No Northline content was transferred.
- The Cash Intelligence prototype was not consulted (DEC-002). Prism 2.0 (`SRC-PRISM-UI-001`) was ingested on 2026-11-19 as the UI layer (DEC-017, proposed); the build's vendored Prism copy reaches CI only through the Crossroads template (DEC-023). See `repo-manifest.yaml` and the decision log.
- No page or paragraph numbers were fabricated.
- Added 2026-11-03 (DEC-006, DEC-007): the architecture files were split from the architecture owner's design document, one topic per file, keeping its section numbers and open-question IDs. Platform rules come from `SRC-XR-TDD-001` at commit 8c55357, verified line by line. Source-system facts were verified in code and are recorded in `SRC-CI-RES-001`, which is not in this repository. Statements that relied on the excluded prototype were restated (DEC-008). Source citations use the Confluence section headings (e.g. `§Cash Order Management`).
````

## 69. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-atm-cash-replenish-history.md #0

Score: 1.000

````text
---
id: REQ-CI-ARH
title: Requirements — ATM Cash Replenish History
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §ATM Cash Replenish History"
last_updated: 2026-10-28
review_due: TBC
---
**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *ATM Cash Replenish History*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.
**User story:** As a user, I can drill from region to branch to device so that I can scope the analysis.
**Acceptance criteria:**
1. The page includes ATM devices only.
2. The default scope is 'All regions'.
3. Region and branch are selected via breadcrumb dropdown picker menus; a device is selected by clicking a table row.
4. The breadcrumb path displays a count chip at each level.
5. All panels (summary cards, chart, and table) react to the selected scope.
**User story:** As a user, I can choose a period so that I can analyze the right window.
**Acceptance criteria:**
1. Period presets are available: 30, 60, 90, 120, and 180 days, defaulting to 90 days.
2. Custom Start and End date pickers are available.
3. Selecting custom dates overrides the preset period and adds a 'Custom' option.
**User story:** As a user, I can see flagged counts and cost so that I can gauge the problem at a glance.
**Acceptance criteria:**
- Flagged ATMs - count of ATMs exceeding the unscheduled order threshold, with a warning icon and a '> N unscheduled orders' caption
   - Total Unscheduled Orders - sum of unscheduled orders, with an 'across X ATMs in [scope]' caption
   - Total Cost of Unscheduled Orders - total unscheduled orders multiplied by the configurable per-order cost, with an 'N orders x $cost' caption
2. All cards respond to the current breadcrumb scope and date window.
**User story:** As a user, I can compare actual replenishment to planned orders so that I can spot over- or under-supply.
**Acceptance criteria:**
1. The view displays an area chart over the selected date window for the current scope.
2. The chart plots 'Amount Replenished' (actual) against 'Cash Order Amount' (planned, equal to the configured schedule order value).
3. The Y-axis is abbreviated in thousands (k) and tooltip values are currency-formatted.
4. The chart title reflects the current scope.
**User story:** As a user, I can see which ATMs are flagged so that I can act.
**Acceptance criteria:**
1. The table lists only flagged ATMs within the current scope (unscheduled orders over the threshold in the selected window).
2. Columns are: ATM, Branch/Site, Region, Scheduled Day (with schedule name), Total Orders, Scheduled, Unscheduled (emphasized), and Status (Flagged chip).
3. When no ATMs are flagged, an empty-state message is shown.
**User story:** As a user, I can sort the table so that I can prioritize.
**Acceptance criteria:**
1. Sortable columns are: ATM name, Branch, Region, Total Orders, Scheduled, and Unscheduled.
2. The default sort is Unscheduled, descending.
3. Clicking a sortable column toggles ascending/descending order.
**User story:** As a user, I can click a flagged ATM so that I can focus the view on it.
**Acceptance criteria:**
1. Clicking a table row sets the scope to that device (region, branch, and device).
2. The summary cards and chart narrow to that ATM.
**User story:** As a system, I classify each order so that off-schedule orders are identified.
**Acceptance criteria:**
1. An order is classified as 'scheduled' if the ATM's schedule is daily, or if the order's day of week matches the schedule's day.
2. Otherwise the order is classified as 'unscheduled'.
3. ATMs with no schedule have all orders counted as unscheduled.
4. An ATM is flagged when its unscheduled order count exceeds the configurable unscheduled order threshold.
````

## 70. 1492375953:cash-intelligence-golden-repo/global/05-data-ai-governance/source-grounding-and-ai-output-standard.md #0

Score: 1.000

````text
---
id: GR-AI-001
title: Source Grounding and AI Output Standard
artifact_type: ai-governance-standard
status: draft
content_state: derived
owner_role: Golden Repo Administrator
source_of_truth: golden-repo
source_refs:
  - "SRC-ASTRA-IMPL-001 §6, §10, §14"
last_updated: 2026-10-28
review_due: TBC
---
1. Generation flows must be grounded in selected, vectorised Golden Repo files; verify selection and vectorisation before running a flow.
2. Generated artifacts must cite the Golden Repo file path and, where available, the requirement ID (`REQ-…`) they rely on.
3. Where the Golden Repo records an *Open Question*, generated output must carry the question forward, not answer it.
4. Astra provides no conflict resolution across contradictory files; content owners must keep active guidance non-contradictory.
5. Review skipped-file and missing-file warnings and re-run chunking when source content changes.
````

## 71. 1492375953:cash-intelligence-golden-repo/cash-intelligence/data/configuration-and-rules.md #0

Score: 1.000

````text
---
id: DATA-KIN-CI-007
title: Cash Intelligence architecture — 10. Configuration, rules and CI-owned operational data (BAP-92, BAP-77, BAP-78)
artifact_type: data-architecture
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-JIRA-BAP-001"
  - "SRC-XR-TDD-001"
last_updated: 2026-11-21
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
Configuration is split by what it is (decision D):
| Kind | Where | Why |
|---|---|---|
| Scalar settings (§10.1) and rule **parameters** (thresholds, cadences, alert time, amounts) | **Crossroads Platform Config Service**, per tenant, against CI's registered schema `schemas/config/product.v1.json` | The platform versions, validates against published ranges, previews, activates and audits (`CONFIG_CHANGED`) every change, so CI builds none of that |
| Rule identity, device and location **assignments**, alert **recipients**, replenish **schedules** and their calendar (§10.2) | CI's database (`cfg.*`) | Device-level data that changes when devices move, thousands of rows per tenant, and recipient email addresses, which the platform's configuration store must not hold (it is free of personal data) |
CI's configuration schema holds every scalar setting below as a typed field with its range, step and default; the
Platform Config Service holds each tenant's values and versions. CI's database has **no settings table**. The schema
also carries what Crossroads requires of every schema (Contract 9): a `version`; the `inferenceGateField` (declared;
CI R1 has no inference) and `autonomyLevel` `off`; a published range for every numeric field; and a **preview**
evaluator CI supplies, which runs a candidate configuration against the tenant's current data and reports what would
change (for example how many devices a new threshold would flag) without activating it. Activation needs no approval
work item in R1; an Admin's activation takes effect at once (§16 Q35).
Defaults come from the requirements' defaults table. Ranges and steps from the Settings stories are shown in brackets. Contract 9 needs a published range for every
numeric field; the stories give none for the other settings or for the rule parameters (`notes_moved_threshold`,
the error count, `amount`, `minimum_amount`), so those ranges are open (§16 Q47).
| `setting_key` [range] | Default |
|---|---|
| `downtime_threshold_minutes` [30–4320, step 30] | 240 |
| `overstock_dispense_exceeds_count` [1–30] | 10 |
| `overstock_avg_discrepancy_amount` | 20,000 |
| `overstock_lookback_days` [14–180] | 90 |
| `days_until_empty_threshold` [1–10] | 5 |
| `acceptor_days_until_full_threshold` [1–10] | 3 |
| `unscheduled_order_threshold` [0–15] | 2 |
| `unscheduled_order_cost` [0–1000, step 25] | 350 |
| `branch_cash_variance_pct` | 20 |
| `branch_rebalance_target_days` | 14 |
| `default_notes_moved_threshold` (new-rule default) | 400,000 |
| `default_error_frequency_7d` (new-rule default) | 5 |
| `default_alert_cadence` / `default_alert_local_time` | weekly / 23:00 |
| `default_vault_total` (order dialog seed) | 50,000 |
| `rebalance_min_working_balance` | 2,000 (provisional: the configuration schema needs a default, and the source gives no value or rule, OQ-008; replace it when that is answered) |
| `uptime_healthy_pct` | 97 |
| `side_imbalance_pct` | 30 |
| `eod_cutoff_local_time` (exclusive: local time before it belongs to the previous business day) | 09:00 |
| `cm_prvdayend_offset_days` | 0 (see §16 Q17) |
| `cost_of_funds_pct` / `insurance_pct` (page defaults) [min 0, step 0.25] | 5 / 5 |
| `forecast_stale_days` (stale-forecast alarm) | 4 |
ci-ingest and ci-service hold the tenant's active configuration version in memory through CI's own configuration
interface, whose real adapter is the Crossroads services SDK's Config Client (Contract 9; DEC-022), and
refresh it on the platform's change notification. A query that needs a setting receives the value
as a bind parameter; nothing in SQL reads a settings table. Rows derived from configuration (`cash.device_projection`,
`ops.device_rule_state`) record the `config_version` they were computed with, so a page can show and an auditor can
trace which version produced a figure. A configuration change enqueues projection refresh and rule evaluation for the
tenant (§10.3). Business constants are settings, not code. The cost-of-funds and insurance rates are only the
**initial values** of the Overstock page inputs; an analyst's changes on that page are a what-if, not saved
(BAP-82), because Users cannot write Settings.
```sql
cfg.rule               (rule_id INT PK, tenant_id,
                        rule_type VARCHAR(24),                        -- preventative_maintenance | proactive_service
                                                                      -- | acceptable_discrepancy | vault_minimum | replenish_schedule
                        name VARCHAR(100), is_active BOOLEAN,
                        is_tenant_default BOOLEAN DEFAULT 0,              -- exclusive types only
                        origin VARCHAR(12), origin_ref VARCHAR(128) NULL,   -- ci | seeded_cm | seeded_iq
                        created_by, created_at, updated_by, updated_at,
                        UNIQUE (tenant_id, rule_type, name), UNIQUE (tenant_id, rule_id, rule_type),
                        default_slot VARCHAR(24) GENERATED ALWAYS AS
                          (IF(is_tenant_default AND is_active, rule_type, NULL)) STORED,
                        UNIQUE (tenant_id, default_slot),             -- one active default per exclusive type
                        CHECK (rule_type IN ('preventative_maintenance', 'proactive_service',
                                             'acceptable_discrepancy', 'vault_minimum', 'replenish_schedule')),
                        valid_from, valid_to)                          -- versioned (history table)
cfg.rule_assignment    (tenant_id, rule_id, rule_type,
                        rule_active BOOLEAN,                           -- copy of cfg.rule.is_active, set by the same write
                        target_kind VARCHAR(8), target_id INT,         -- device | location
                        is_exclusive GENERATED ALWAYS AS (CASE WHEN rule_type IN ('acceptable_discrepancy','vault_minimum',
                                                                     'replenish_schedule') THEN 1 END) STORED,
                        PRIMARY KEY (tenant_id, rule_id, target_kind, target_id),
                        FOREIGN KEY (tenant_id, rule_id, rule_type) REFERENCES cfg.rule (tenant_id, rule_id, rule_type),
                        CHECK (target_kind = CASE WHEN rule_type = 'vault_minimum' THEN 'location' ELSE 'device' END),
                        excl_target VARCHAR(48) GENERATED ALWAYS AS
                          (IF(is_exclusive AND rule_active, CONCAT(rule_type, ':', target_kind, ':', target_id), NULL)) STORED,
                        UNIQUE (tenant_id, excl_target),              -- one active exclusive rule per type and target
                        valid_from, valid_to)                          -- versioned (history table)
cfg.rule_alert_recipient (tenant_id, rule_id, email VARCHAR(320) CHECK (email COLLATE utf8mb4_bin = LOWER(email)),
                        PRIMARY KEY (tenant_id, rule_id, email),
                        valid_from, valid_to)                          -- versioned (history table)
cfg.rule_replenish_schedule (rule_id PK,
                        frequency VARCHAR(8),                          -- daily | weekly | biweekly | monthly
                        days_of_week_mask TINYINT NULL,                -- bit 0 = Sunday … bit 6 = Saturday; NULL when daily
                                                                       -- (several days allowed: CO schedules are often e.g. Mon+Thu)
                        anchor_date DATE NULL,                         -- defaults to first matching weekday on/after creation
                        recurrence_rule VARCHAR(200) NULL)             -- RFC 5545 RRULE, for CO seeding/round-trip
cfg.rule_replenish_schedule_line (rule_id, denomination_id, note_count INT,
                        PRIMARY KEY (rule_id, denomination_id))
cfg.schedule_calendar  (tenant_id, rule_id, occurrence_date DATE,      -- materialized expansion of a schedule
                        PRIMARY KEY (tenant_id, rule_id, occurrence_date))
```

**Rule parameters** are in the configuration schema, one entry per `rule_id` (Platform Config Service, §10):

| Rule type | Parameters (in the platform) |
|---|---|
| preventative_maintenance | `notes_moved_threshold`, optional `device_model_id` |
| proactive_service | `match_kind` (severity \| error_code), `severity` (Low/Medium/High as entered, §16 Q9), `occurrences_7d` (≥ 1), `error_code_ids[]` |
| acceptable_discrepancy | `amount` |
| vault_minimum | `minimum_amount` |
| maintenance rules' alerts | `cadence` (daily \| weekly \| biweekly \| monthly), `alert_local_time`, `timezone_id` (NULL = tenant default), `is_enabled` |

`rule_replenish_schedule` and its lines stay in CI: a schedule is per-denomination note counts plus dates, read by
SQL with the calendar, and seeded from CO.

- **One rule, two stores, one write.** ci-service creates a rule by allocating `rule_id` in `cfg.rule`
  (inactive), writing its parameters into a new configuration version, and activating that version through the
  Config Client; only then does it set `is_active`. Deleting or deactivating reverses the order. A rule whose
  parameters are missing from the active version is treated as inactive by the evaluator and raises an alarm, so a
  failure between the two steps can never evaluate a rule with no thresholds.

- **Explicit precedence.** Exclusive rule types (acceptable discrepancy, vault minimum, replenish schedule) allow one
  assignment per target; a second fails, and the Settings UI must explain why (no silent "first rule wins"). Maintenance rules are non-exclusive and evaluated independently.
- **Defaults.** Each exclusive type except schedules has one tenant default rule, seeded at onboarding ($25,000 vault
  minimum, $5,000 acceptable discrepancy). `cfg.v_effective_rule(rule_type, target)` returns the assigned **active**
  rule, else the active tenant default; inactive rules are ignored. A device with no schedule has no schedule.
- **Inactive rules release their slots.** The exclusive-target and default-slot keys (§15) include the active flag, so
  deactivating a rule frees its targets and its default slot. `rule_assignment.rule_active` is a copy because a
  generated column cannot read `cfg.rule`, and MySQL does not allow a cascading foreign key to update the base column
  of a stored generated column; the write that changes `is_active` updates both in one transaction.
- **Target kinds** are fixed per rule type by the CHECK: vault minimum → location; schedule, acceptable discrepancy and
  maintenance rules → device (§16 Q30). The composite foreign key keeps `rule_assignment.rule_type` equal to the rule's type.
- **Schedule calendar.** `cfg.schedule_calendar` is the one expansion of a schedule (frequency, weekday mask, anchor)
  into dates, used by the projection's next-order date and by the planned series (§7.4). Every schedule write rewrites
  the rule's rows in the same transaction; a nightly job keeps every rule at least **60 days ahead**. Rows also reach back
  over the retention window, so the planned series can be drawn for any page range under the current schedule, as
  classification does. Classification itself stays weekday-in-mask (§7.4) as the requirement says. Monthly expansion
  waits for §16 Q20; until then a monthly schedule writes no calendar rows and its next order date shows as unknown.
- **Change history.** `cfg.rule`, `rule_assignment`, recipients and schedules are versioned in CI, and every admin
  write also writes an `audit.audit_log` row with before/after JSON in the same transaction, so a deletion records who deleted. Parameter
  history is the platform's configuration versions and its `CONFIG_CHANGED` audit records.
- **Seeding from CO** (decision D): CO RRULE event groups attached through `TermLoadProfile.LoadEventGroupId`, with
  denomination mixes from `TermHopperProfile`, become `replenish_schedule` rules with `origin = 'seeded_cm'`; CI owns
  them from then on.
- **Thresholds compare strictly**: "over" in the requirements is `>` (notes moved > threshold).
- **Error-code proactive rules** (BAP-95) are new; iQ has the column but never evaluates it.
````

## 72. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/08-evidence-decisions/decision-log.md #0

Score: 1.000

````text
---
id: EVID-KIN-CI-002
title: Decision Log
artifact_type: decision-log
status: draft
content_state: derived
owner_role: Golden Repo Administrator
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
last_updated: 2026-12-07
review_due: TBC
---
| ID | Date | Decision | Rationale / instruction | Status |
|---|---|---|---|---|
| DEC-001 | 2026-10-28 | Create Golden Repo v0.1 from the Confluence requirements page only. | Only product source received; Golden Repo is the first step in the Astra SDLC workflow. | Recorded |
| DEC-002 | 2026-10-28 | Exclude the Cash Intelligence prototype (`cash-analytics`) from this draft. | Instruction: not to be considered for the Golden Repo for now. | Recorded |
| DEC-003 | 2026-10-28 | Hold PRISM UI integration until the Thursday 2026-10-30 meeting. | Instruction. | Closed by DEC-017 |
| DEC-004 | 2026-10-28 | Assign repository requirement IDs (`REQ-CI-…`) and keep source wording unchanged. | Traceability without altering source content. | Recorded |
| DEC-005 | 2026-10-28 | Record all source gaps as open questions; write no NFRs, architecture, delivery or risk content. | Instruction: do not invent anything not provided. | Recorded; amended for architecture by DEC-006 |
| DEC-006 | 2026-11-03 | Add the Cash Intelligence architecture, data, integration and platform-fit content as *proposed*, authored by the architecture owner. NFR targets, delivery plans, test strategy and risk content are still not written. | The Golden Repo was missing architecture and data-integration context (`docs/draft-status-and-gaps.md`). Proposed content is labelled in front matter and body so Astra flows treat it as a recommendation. Compliance topics carry a Legal-review notice. | Approved by the architecture owner 2026-11-05 (after the 2026-11-03 design review); Golden Repo Administrator: this merge request; Lead Product Owner agreement pending |
| DEC-007 | 2026-11-03 | Register `SRC-XR-TDD-001`, `SRC-JIRA-BAP-001`, `SRC-CONF-PRD-001` and `SRC-CI-RES-001`. | Every architecture claim must trace to a registered source (charter rule 1). | Approved by the architecture owner 2026-11-05 (after the 2026-11-03 design review); Golden Repo Administrator: this merge request; Lead Product Owner agreement pending |
| DEC-008 | 2026-11-03 | Keep the prototype excluded (DEC-002). Architecture statements that referred to it were restated on their own terms; where a value may have come from it (the 97% uptime cutoff), the question stays open (Q19). | DEC-002 instruction. | Recorded |
| DEC-009 | 2026-11-03 | Record architecture decisions A–I and the platform rulings of 2026-11-02: MySQL 8 decided, database hosting open; one database and bucket per tenant; TCR data through iQ only, not direct from Link; breach alerting in CI, not in Orkes; settings and rule parameters in the Platform Config Service, assignments, recipients and schedules in CI. | Detail and rationale in `products/cash-intelligence/architecture/architecture-overview.md` and `crossroads-platform-fit.md`. | Accepted at the 2026-11-03 design review and approved with the architecture (DEC-006); the database hosting choice (§16 Q21) stays open |
| DEC-010 | 2026-11-03 | Carry the architecture's open questions Q1–Q44 in the open-questions register, keeping their IDs. | One register, stable IDs that match the architecture files. | Recorded |
| DEC-011 | 2026-11-04 | Two repositories: this golden repo and one code repository, `cash-intelligence-code-repo` (https://gitlab.com/kinective.io/internal/abs/cash-intelligence/cash-intelligence-code-repo), in the Crossroads ABS layout. Database migrations (Flyway) in `db/`, outside any service; deployment in `deploy/` (Helm chart, values per environment, Harness pipelines, OpenTofu modules; non-secret values only); a self-contained local development environment in `dev/` with stand-ins for every outside system (§14.3). | Both services share one schema, so a schema change and its code ship together; the registration tooling expects one repository per ABS; Crossroads has no ABS template yet and leaves CI/CD conventions open (TDD "Still to pick"), so Helm and Harness are the architecture owner's choice until it decides. | Proposed; code repository created 2026-11-04 |
| DEC-012 | 2026-11-05 | Delivery model (`05-delivery/delivery-model-and-gates.md`): this repository is the editable source of requirements and design; a BRD is an approved snapshot for one release that cites `REQ-CI-*` rows and adds nothing; the backlog is generated only from an approved BRD; specs follow the architecture. R1 has three BRDs (harness, data platform, business) under one scope decision, the harness first; cross-BRD dependencies use named seed stand-ins. | Astra test runs on 2026-11-04 and 2026-11-05 generated BRDs and a backlog from one file and form text, which contradicted the design. | Proposed (Lead Product Owner and Golden Repo Administrator) |
| DEC-013 | 2026-11-05 | Add the R1 harness intake (`05-delivery/harness/`: intent, source shapes, seed data) as proposed, and move the architecture's open questions (Q1–Q59) and its answers to the OQs into `products/cash-intelligence/architecture/open-questions.md`, so the BRD context pack carries business questions only. | A trial harness BRD (2026-11-05) read uploaded attachments only in part and invented acceptance criteria; the architecture questions were 41% of the BRD pack and leaked stale design detail into it. | Proposed (Golden Repo Administrator) |
| DEC-014 | 2026-11-12 | Build the R1 development and test harness directly from `05-delivery/harness/` (intent, source shapes, seed data), now approved as its specification, through reviewed merge requests in `cash-intelligence-code-repo`, with no Astra BRD and no Jira backlog. R1 keeps two BRDs (data platform, business); the harness context pack is removed from `astra.yaml`. Supersedes the harness BRD of DEC-012 and DEC-013. | Four harness BRD runs from the same five files (2026-11-05 and 2026-11-06) were inconsistent: one covered seed data only, the best covered the core harness but none of the source stand-ins, and two ticked sections went missing. The design is already decided, so a BRD only restated it and delayed the work that every other track depends on. | Approved (Tech Lead) |
| DEC-015 | 2026-11-12 | Add OQ-016 (do the Current Device Inventory summary cards follow the Device Type filter). A derived `domain.md` was also added the same day (MR !10) and removed again (MR !11): Astra's backlog Workflow reads no golden repo files for this project (`403 RBAC_FORBIDDEN`, activity `SDLC_BACKLOG_VIEW`; "ownership could not be verified"), so the file could not help. | Astra's backlog Workflow (2026-11-12, demo flow) raised the summary-cards gap; the `domain.md` trial is recorded in the Astra trace. | Proposed (Golden Repo Administrator) |
| DEC-016 | 2026-11-17 | Add the ci-service API contract (§2b, `products/cash-intelligence/architecture/api-contract.md` and `ci-service-api.openapi.yaml`, OpenAPI 3.2): the contract between the CI micro-frontend and ci-service's `api` unit, written before the KBOP micro-frontend framework is settled, with the shell-dependent parts kept as four seams tied to open questions (Q48, Q33, Q1). | Contract-first lets the frontend build against a mock and ci-service implement against the same file; the endpoints follow the approved design and do not depend on the shell. | Approved by the architecture owner (2026-11-20) |
| DEC-017 | 2026-11-19 | Lift the DEC-003 hold: Prism 2.0 is the UI layer for every screen specified or built for Cash Intelligence, against release 3.0.0. Register `SRC-PRISM-UI-001` (the Prism repository at `monorepo` `8c4c80bb`), `SRC-FIGMA-PRISM-001`, `SRC-CLAUDE-PRISM-001`, `SRC-DOC-PRISM-001` and `SRC-MTG-PRISM-001`, with `SRC-PRISM-UI-001` winning where they differ. | The 2026-10-29 Prism meeting agreed to curate a few Markdown files rather than ingest the Figma file (`SRC-MTG-PRISM-001`), and the Crossroads TDD requires the Prism 2.0 React library for every ABS frontend (`SRC-XR-TDD-001` TDD:378). | Proposed (Golden Repo Administrator). Product design owner reviewed the earlier draft (branch `gr/prism-ui-layer-20261111`); corrections applied; approval pending |
| DEC-018 | 2026-11-19 | Carry Prism's own agent documents (`AGENTS.md`, `design.md`, `accessibility.md`, `casing.md`) verbatim in the global tier as `global/03-engineering-architecture/prism-*.md`, with a repository preface and front matter only; refresh them from `SRC-PRISM-UI-001` on each Prism release and never edit them here. Next refresh: `design.md`, when its component table records Helper text and Label as matching the Figma contract. This repository's additions (orientation, availability, build-stage pattern, spec UI-layer template, Cash Intelligence screen map) are *derived* or *proposed*, labelled in front matter and body. | One place for each fact (charter rule 5): a hand-written digest of `design.md` would drift from it. | Proposed (Golden Repo Administrator). Product design owner reviewed the earlier draft (branch `gr/prism-ui-layer-20261111`); corrections applied; approval pending |
| DEC-019 | 2026-11-19 | Exclude from any ingestion the legacy Prism v0.1 steering file held in the ESP repository and the styling of the Cash Intelligence prototype (`cash-analytics`, DEC-002). | Both predate the Prism 2.0 contract and contradict `SRC-PRISM-UI-001`; two Prisms in context produce conflicting UI. | Proposed (Golden Repo Administrator) |
| DEC-020 | 2026-11-19 | The Prism adherence check (`prism-audit`) in `prism-build-stage-pattern.md` runs advisory: it reports on every agent edit and merge request and blocks nothing until its rules are rebuilt from `SRC-PRISM-UI-001` and reviewed by the product design owner, who sets severities. | The product design owner's review: 13 rules are sound; the load-order, theme-and-density-placement and component-props rules were written against the Claude Design kit and flag correct code against the published packages. | Proposed (architecture owner); requested by the product design owner |
| DEC-021 | 2026-11-19 | Build the Cash Intelligence frontend and ci-service's `api` unit on the Crossroads ABS micro-frontend template (`SRC-XR-MFE-001`): the frontend is a web component the KBOP shell mounts; `api` is the template's server half on `crcommons-mfe-server`, serving the bundle, `config.json`, `nav.json` and `/api/v1`, and reads configuration through the Crossroads Config Client. There is no server-side session: every call carries the shell's Auth0 access token (§11; §2b seam 2 decided). CI keeps JDK 25 and its own §11 checks on top of the library's. Open: Q60 (Prism React and React 19), Q61 (publishing of the Crossroads libraries); Q48 and Q49 partly answered. | The template is how Crossroads hosts every ABS frontend in the KBOP shell; adopting it replaces a CI-specific shell integration and token handling, and its Config Client is the real Contract 9 client rather than a stand-in. | Approved by the architecture owner (2026-11-20) |
| DEC-022 | 2026-11-19 | CI reaches Crossroads platform services only through the Crossroads services SDK that the Crossroads team will deliver. CI's code depends on an interface of its own for each such service, with a local adapter for development and tests and the SDK as the real adapter (or its test double, if Crossroads ships one). In R1 that is the Platform Config Service, unless the open Crossroads rulings add one (Q35b: email egress through the gateway; Q35c: recording breach outcomes in Datava): CI publishes no events, and the Ingress Gateway is a route into ci-ingest rather than a service CI calls. The SDK does not cover the micro-frontend template's libraries, which CI uses directly (DEC-021). Narrows DEC-021's reading of configuration through `crcommons-config-client`. Open: Q62 (SDK delivery, scope, relation to `crossroads-commons`, test doubles); Q35b and Q35c (whether R1 calls further platform services). | The Tech Lead's information from the Crossroads team (2026-11-19): services reach the platform through an SDK they will deliver, not through the platform APIs or today's `crossroads-commons` modules directly. CI's own interfaces keep the business code independent of when and in what shape the SDK arrives, and the local adapters need no stand-in of the Config Service API. | Approved by the architecture owner (2026-11-20) |
| DEC-023 | 2026-11-20 | Until a published `@kinective/prism-react` supports React 19 and has the rail-panel Sidebar, and a `@kinective/crcommons-mfe-web` written against that published API is available (Crossroads moves its web half with it), CI's frontend uses the Prism copy vendored in the Crossroads ABS micro-frontend template (`web-app/vendor/prism`, SRC-XR-MFE-001), as the template and Crossroads' web half (`@kinective/crcommons-mfe-web` 0.5.0) ship it, the same approach as the Fraud Review Portal. Every further local change to the copy is recorded in its `PATCHES.md`. When all three hold, the frontend moves to the JFrog packages (`@kinective/prism-react` and `@kinective/prism-css`, `kux-npm-dev-local`) at one pinned version: the first published release that meets those conditions, which replaces DEC-017's release 3.0.0 as the pinned version; the pipeline then reads JFrog with a service-account token (`JFROG_NPM_TOKEN`). This is a narrow exception to DEC-002 and DEC-019: the vendored copy came from the Cash Intelligence prototype's `prism/` by way of kbop-mfe-cash-analytics (its `PATCHES.md`), and it is used only as Crossroads ships it in the template; the prototype stays excluded from ingestion and from any other use. Amends DEC-017 and the Prism build-stage pattern GR-PAT-002 (`prism-build-stage-pattern.md`: package access and pin, agent instruction heading): until the switch, the vendored copy in place of 3.0.0; from the switch, the qualifying release in place of 3.0.0. Answers Q60 in part. | Crossroads' web half is written against the vendored copy's API: on 2026-11-20 `crcommons-mfe-web` 0.5.0 called `createToastController` and `PrismTheme` and imported `@kinective/prism-css` as a whole, none of which the published 3.0.0 offers (it has `createPrismToaster`, `applyPrismTheme` and per-file `tokens/*` and `components/*`). React 19 alone is not the obstacle: a differential check rendered all 142 exports of the published 3.0.0 under React 19.2.4 and under 18.3.1 with identical results (108 render server-side and in a DOM; 34 fail identically without required props or a provider). The vendored copy also carries the rail-panel Sidebar the shell's navigation uses, which 3.0.0 lacks. Following the template keeps both ABSs on one setup; patching Crossroads' web half for 3.0.0 was rejected. Risk: the copy predates 3.0.0 (no Inter or Figma token values; Ark UI 5.39 against 5.40), so screens change appearance at the switch. | Decided by the architecture owner (2026-11-20; option B of Q60, as the Fraud Review Portal) |
| DEC-024 | 2026-11-20 | Every Cash Intelligence specification and test case says how each acceptance criterion is verified in the R1 harness, as `05-delivery/harness/testing-with-the-harness.md` sets out: an automated test at a named level, on seeded users, seed sets, scenarios or simulator behaviours it names, in a named file of the code repository; what no level covers says why and names its open question. Specifications carry the `## Verification` section (`shared/templates/spec-verification-template.md`); test cases use the test case template's level, data, signs-in-as and automated-in fields. Spec and test-case stages attach the Test Harness Context Pack (`docs/test-harness-context-pack.md`; `astra.yaml` `test_harness_context_pack`) with the Architecture Context Pack. | Generated specifications otherwise describe manual steps on invented data that the team must map onto the harness by hand; naming levels and seeded data makes each criterion directly automatable and keeps specs consistent with the harness (DEC-014). | Approved by the architecture owner (2026-11-20); scoped to the developers' tests by DEC-031 |
| DEC-025 | 2026-11-20 | The CO connector at a bank delivers its batches to ci-ingest through the Crossroads Ingress Gateway on a direct service route, the same way the Fraud Review Portal's bank agent reaches its service: HTTPS started by the connector, OAuth client credentials with one client per connector, ci-ingest verifying the token itself and taking the tenant only from its institution claim, idempotent batches, and an outbox with retries at the bank. The interface is §5.5 (`products/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md`), proposed in its details. Narrows Q43 to what Crossroads must still confirm. | The architecture owner's decision (2026-11-20): the gateway is CI's route, and Fraud Review already has this part, so CI uses a similar solution. One pattern for both ABSs' bank-side components keeps the gateway registration, credentials and operations alike. Note: Fraud Review's own gateway entry is still an assumption there and the gateway decision (ADR-024, D-19) is proposed in the Crossroads TDD, so this is a shared pattern to confirm with Crossroads, not a Crossroads ruling. | Decided by the architecture owner (route and pattern); §5.5 details proposed |
| DEC-026 | 2026-11-21 | Fixes to design defects found in the 2026-11-20 review: ingestion at least once with version-guarded idempotent staging, the checkpoint advanced after every tenant write (§5.1, §5.2, §14.2); Mongo poll change detection by window re-read and material hash; a staging retention job; late corrections beyond the staging horizon recovered by a backfill (iQ from its Mongo copy, CO by a backfill request the connector collects, §5.5); reconciliation also counted at the source (§5.3); a quarantined row keeps its device-day incomplete until resolved or accepted (§5.3, §7.3); the bootstrap rule grants a user-administration capability, not the admin role, and the last administrator cannot be removed (§11); attachments held under a pending prefix until scanned clean (§13); Crossroads Contract 17: `x-pii` on every string field of the API contract, the institution bound from the token for an FI user and from `CI-Tenant` checked against the partner's grants for a partner user, not from an `institutionId` parameter (§16 Q64); per-database definers and no cross-database reads from tenant procedures (§15). | The review found these defects in approved text; each fix keeps the approved intent and closes the gap. The code follows each rule once approved. Two departures the review listed are not live: the reminder time is a SQL stand-in read as UTC (deviation D-B3) until the jobs service computes it in the client's zone as §10.3 says, and 9 of the 11 keyed writes have no idempotency key yet because no API operation calls them; each is built to the existing rule (§2b Writes) with its operation. | Approved by the architecture owner (2026-11-21) |
| DEC-027 | 2026-11-21 | Accept into the design the deviations the built DDL makes from it, listed in `products/cash-intelligence/data/ddl-deviations.md` (D-A3 … D-F2: keys and columns the design left open, the audit-archive database stand-in, the UTC alert-time stand-in until the jobs service), and the per-tenant, per-unit database roles and the rule that no tenant credential has a grant on `ci_catalog` (§14.2, built in the code repository). | A full review of the code repository against the design (2026-11-21) found these recorded only in code comments; each either fills a gap the design left or is a stand-in already declared. Recording them keeps the design the source of truth. | Approved by the architecture owner (2026-11-21) |
| DEC-028 | 2026-11-21 | Business logic lives in the services, not in the database. No stored procedures or functions in any CI database. Decisions are service code with unit tests; bulk work (staging, fact recompute, rollups, end-of-day capture) is set-based SQL the service issues in a transaction it owns; SQL lives only in repository classes, with time and configuration bound as parameters. The database keeps tables, keys, constraints, generated columns, views, the audit and history triggers, and per-table grants per unit. The audit hash is computed over a canonical form the design defines (§13), not over MySQL's JSON text, and the chain head is anchored daily in the locked archive. Page reads stay scoped SQL in the service (closes §16 Q39). Supersedes, for routines, the per-database definers of DEC-026 (views and triggers keep them) and amends the deviations DEC-027 accepted: notes that lived in procedures leave the register as the code moves. Nothing has been delivered, so the V1 baseline is edited in place: no migration. | Testability: logic in procedures could be tested only through a seeded MySQL, in a second language, and was slow to change; some rules existed only in tests. Portability: procedural SQL is the least portable part of the system, and the Crossroads design still lists the engine as open (§16 Q67). Three independent reviews of both repositories (2026-11-21) found no requirement, decision or platform contract that needs logic in the database. Cost: the `api` account gains table writes on what it changes (§16 Q65); the triggers stay so every writer is still recorded (§16 Q66). **Legal review required** (§11, §13). | Approved by the architecture owner (2026-11-21); built in the code repository |
| DEC-029 | 2026-11-22 | Data access in the Kotlin services: plain JDBC repository objects in `db` packages, one method per statement, with named parameters (`NamedSql`). No ORM (Hibernate, Exposed DAO), no SQL DSL, no generic CRUD base class, no CQRS, no job plugin framework and no dependency-injection container: each service wires its objects with constructor calls in its `Main.kt`. jOOQ is the deferred fallback. The code repository's `dev/ci.sh check` refuses these libraries. | The SQL is the design's (set-based work, scope joins, pinned plans) and must stay visible and reviewable; a framework would hide it or need its own workarounds. Same decision as the Fraud Review Portal's DEC-041. | Approved by the architecture owner (2026-11-22) |
| DEC-030 | 2026-11-22 | Tests are written with the feature they test, in the same merge request, at three levels: unit (no database), integration (a real seeded database), end to end (the API, a job through the scheduler, ingestion, the browser); each level selected by a test command and a pipeline lane, so a merge request runs only the levels its changes reach. Nothing is tested ahead of the code that ships it: the pre-built page queries and the shared scenarios set are retired; a test makes its own data on a seeded set. | Tests written ahead of their feature proved only that the schema could serve it, and could disagree with the endpoint that is built later; separate levels keep merge request pipelines short. | Approved by the architecture owner (2026-11-22) |
| DEC-031 | 2026-12-07 | The developer harness is for developers. Its test lanes, stand-ins, development sign-in and seeded data are the developers' verification of their own deliveries before a merge request merges, and its tests are part of each development story. QA does not test on the harness and does not rely on its data; QA verifies the merged, deployed product in a real environment, against the requirements and the acceptance criteria. The rule is stated in `05-delivery/harness/harness-intent.md` §6; the specifications and test cases of DEC-024 are the developers'. Not decided: the QA environment, and how QA automates its tests. | Instruction of the architecture owner. The harness runs on synthetic data and stand-ins for every outside system; QA's verification is independent of them. | Approved by the architecture owner (2026-12-07) |
````

## 73. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md #0

Score: 1.000

````text
---
id: BUS-KIN-CI-005
title: Business Rules
artifact_type: business-rules
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 (system stories and acceptance criteria)"
last_updated: 2026-10-28
review_due: TBC
---
**Source-backed.** Each rule is restated from the acceptance criteria of the cited requirement; wording is kept as close to the source as possible. Threshold defaults are in `02-requirements/default-threshold-settings.md`; ranges are in `req-settings.md`.
1. An order is *scheduled* if the ATM's schedule is daily, or if the order's day of week matches the schedule's day.
2. Otherwise the order is *unscheduled*.
3. ATMs with no schedule have all orders counted as unscheduled.
4. An ATM is flagged when its unscheduled order count exceeds the configurable unscheduled order threshold (default 2).
Total unscheduled orders × configurable per-order cost (default $350).
1. A device is flagged when it exceeded SOD fewer than the configurable dispense-exceeds count (default 10) **and** its effective average discrepancy exceeds the configurable average discrepancy threshold (default $20,000) over the lookback period (default 90 days).
2. Effective discrepancy subtracts the device's acceptable discrepancy amount (default rule $5,000) before comparison.
3. Coin Dispensers are excluded (`REQ-CI-OSA-001`).
Total average discrepancy (flagged) × (cost of funds % + insurance %) / 100. Both rates default to 5% on screen, minimum 0, step 0.25.
1. ATM Cash Level Status: ATMs projected to run empty before their next scheduled order; no configuration.
2. Branch Cash Level Status: TCRs and ATMs **not** tied to a cash order schedule, projected empty within the days-until-empty threshold (default 5 days).
3. ATM Bill Acceptor Status: ATMs projected to reach bill acceptor capacity within the days-until-full threshold (default 3 days).
4. "Critical" = projected empty within 3 days.
5. Colour coding for days until empty/full: error ≤ 3 days, warning ≤ 7 days, otherwise info; 0 days shows "Empty now" / "Full now".
1. Only branches with forecasts are selectable.
2. Recommended order per device = predicted usage over the period − current inventory.
3. Available vault funds = vault total − vault minimum (default rule $25,000); these are deducted from the branch order total and device orders are scaled down proportionally.
4. A device fully covered by vault shows "Covered by vault".
5. Default period: tomorrow through 14 days out; generation requires ≥ 1 branch and a period ≥ 1 day. Vault total seeded default $50,000.
6. Results show $100/$20/$10 bill breakdown; the CSV export lists $100/$50/$20/$10/$5/$1 bill counts (OQ-011).
1. Needs attention now: down longer than the downtime threshold (default 240 min).
2. Needs preventative maintenance: over the notes-moved threshold of an assigned rule (default 400,000).
3. Proactive service: errors at or above the error-frequency threshold in the last 7 days (default 5), by Severity or by Error Code rule.
4. Submitting a service record removes the device from the flagged lists (`REQ-CI-TDH-005`).
1. First breach of a preventative maintenance rule → immediate alert email to the rule's recipients.
2. Recurring reminders on the rule's cadence (daily, weekly, biweekly, monthly) at the configured time, client local time (defaults: once a week, 23:00).
3. Alert checker runs on page load and every 4 hours. Rules with no recipients are skipped.
4. When a breach is resolved, alert tracking is cleared so a future breach re-alerts.
1. Cash share spread is computed across the branch's devices **not** on a scheduled order, using average inventory over the interval.
2. Flag only when spread ≥ branch cash variance threshold (default 20%) **and** at least one overstocked TCR **and** the branch as a whole is not overstocked.
3. Overstock here mirrors BR-03.
1. Device target = average daily usage × rebalance target days (default 14), with a minimum working balance floor (value not stated — OQ-008).
2. Surplus devices fund deficit devices first; remaining deficit is drawn from the branch vault down to its minimum; transfers rounded to the nearest $100.
3. A shortfall chip indicates when an external cash order is needed.
1. Health: uptime ≥ 97%. Utilisation: transactions ≥ median vs below.
2. "Imbalanced" when left/right usage differ by more than 30.
1. Never a standalone entry; inventory/EOD totals/denominations merged into the linked TCR; TCR label suffixed "(+ coins)".
2. Merging applies to charts, denomination tables, CSV exports and the audit report.
3. Excluded from Overstock Analysis; the Device Usage widget lists non-coin-dispenser devices.
Bottom 5% and Top 5% of devices by total transactions in scope/window; Dashboard widget shows the 5 least-used devices over the last 90 days.
See `personas-and-roles.md`. Service Provider model scoping is fail-closed.
````

## 74. 1492375953:cash-intelligence-golden-repo/docs/test-harness-context-pack.md #0

Score: 1.000

````text
---
id: DOC-KIN-CI-TEST-PACK
title: Test Harness Context Pack
artifact_type: selection-guide
status: draft
content_state: derived
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md"
last_updated: 2026-12-07
review_due: TBC
---
Select this pack, with the Architecture Context Pack (`docs/architecture-context-pack.md`), when a flow produces
technical specifications, test cases or work items with acceptance criteria. It tells the flow how each criterion is
verified in the R1 harness: the test levels, the seeded users and data, the data a test makes and the simulator behaviours to
name, and the sections a specification and a test case carry for them. It covers the developers' tests only: QA does
not test on the harness (`harness-intent.md` §6 in the same folder as file 1, DEC-031). The harness files are approved (DEC-014), and so
are the guide and the templates in this pack (DEC-024).
`astra.yaml` lists the pack (`test_harness_context_pack`) as a convention only: attach these files to the flow's stage
explicitly, and record what was attached in the stage's trace.
| # | File | Why required |
|---|---|---|
| 1 | `projects/branch-automation-cash-intelligence/05-delivery/harness/testing-with-the-harness.md` | The test levels, seeded users, seed sets, test data and simulator manifests a spec or test case names (approved, DEC-024) |
| 2 | `projects/branch-automation-cash-intelligence/05-delivery/harness/harness-intent.md` | What the harness is and its acceptance (approved, DEC-014) |
| 3 | `projects/branch-automation-cash-intelligence/05-delivery/harness/seed-data.md` | The seed sets a test runs on (a rule or flag's test makes its own cases on them) (approved) |
| 4 | `projects/branch-automation-cash-intelligence/05-delivery/harness/source-shapes.md` | The source shapes and simulator behaviours an ingestion criterion is tested with (approved) |
| 5 | `products/cash-intelligence/architecture/repositories-and-local-development.md` | Where code and tests live in the code repository, and the local stand-ins (§14.3) |
| 6 | `shared/templates/spec-verification-template.md` | The `## Verification` section every specification carries (approved, DEC-024) |
| 7 | `shared/templates/test-case-template.md` | The test case fields: level, data, signs in as, automated in (approved, DEC-024) |
Before generation, verify every selected file is vectorised and not stale (`SRC-ASTRA-IMPL-001` §10, §12).
````

## 75. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-profile.md #0

Score: 1.000

````text
---
id: REQ-CI-PROF
title: Requirements — Profile
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Profile"
last_updated: 2026-10-28
review_due: TBC
---
**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *Profile*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.
**User story:** As a signed-in user, I can view my profile so that I can confirm my access.
**Acceptance criteria:**
1. The page looks up the current user by their signed-in email (case-insensitive).
2. It displays the user's avatar (initials), name, and role chip (Admin emphasized).
3. It shows read-only Email, Phone, Role, and Branches/Sites fields.
4. Branches/Sites shows an 'All branches / sites' chip when the user has enterprise access, otherwise a chip per branch with its region.
5. The page is fully read-only, with no edit controls.
6. When no matching user is found, an 'No profile information available' empty state is shown.
````

## 76. 1492375953:cash-intelligence-golden-repo/cash-intelligence/data/breaches-alerts-and-user-inputs.md #0

Score: 1.000

````text
---
id: DATA-KIN-CI-008
title: Cash Intelligence architecture — 10.3 Rule state, breaches, alerts and service records
artifact_type: data-architecture
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-JIRA-BAP-001"
  - "SRC-XR-TDD-001"
last_updated: 2026-11-22
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
>
> **Legal review required.** This file covers staff personal data in alert recipients, technician names and service notes, and the alert email wording. These touch compliance: Kinective's Legal team must review them before they are relied upon or selected as Astra context.
```sql
ops.device_rule_state  (tenant_id, rule_id, device_id,               -- PK
                        counter_value BIGINT,                         -- notes moved since baseline | errors in 7d after baseline
                        baseline_at DATETIME(3) NULL,              -- last matching service record (or seeded history)
                        open_breach_id BIGINT NULL,                   -- the open ops.breach row, NULL when none
                        evaluated_at DATETIME(3), config_version INT, row_version INT UNSIGNED)
ops.breach             (tenant_id, breach_id BIGINT,                  -- PK (tenant_id, breach_id)
                        rule_id, device_id,
                        opened_at DATETIME(3), counter_at_open BIGINT,
                        resolved_at DATETIME(3) NULL,
                        outcome VARCHAR(12) NULL,                     -- serviced | recovered | rule_changed
                        resolved_by_service_record_id BIGINT NULL,
                        alerts_sent INT DEFAULT 0,
                        next_alert_due_at DATETIME(3) NULL,           -- UTC; computed in the alert's local zone; NULL when closed
                        config_version INT,                           -- version in force when it opened
                        open_slot VARCHAR(41) GENERATED ALWAYS AS
                          (IF(resolved_at IS NULL, CONCAT(rule_id, ':', device_id), NULL)) STORED,
                        UNIQUE (tenant_id, open_slot))                -- one open breach per rule and device (§15)
                        -- index (tenant_id, next_alert_due_at) for the reminder job
ops.alert_dispatch     (tenant_id, breach_id, alert_no INT,           -- PK: one row per alert of a breach
                        alert_kind VARCHAR(8),                        -- initial | reminder
                        due_at, attempts TINYINT DEFAULT 0, sent_at NULL,
                        status VARCHAR(24),                           -- queued | sending | sent | failed | skipped | skipped_no_recipients
                        lease_until DATETIME(3) NULL,                 -- set while `sending`; an expired lease may be re-claimed
                        recipient_count SMALLINT, provider_message_ref VARCHAR(128) NULL)
ops.work_queue         (tenant_id, queue_id BIGINT PK,
                        job_kind VARCHAR(16),                         -- projection | rule_eval | rollup
                        device_id INT NULL,                           -- NULL = whole tenant
                        location_id INT NULL,                         -- rollup: each location the device was at; NULL = all
                        from_date DATE NULL, to_date DATE NULL,       -- rollup: affected business dates
                        reason VARCHAR(48), enqueued_at DATETIME(3), done_at DATETIME(3) NULL,
                        pending_key VARCHAR(64) GENERATED ALWAYS AS (IF(done_at IS NULL,
                          CONCAT(job_kind,':',IFNULL(device_id,0),':',IFNULL(location_id,0)), NULL)) STORED,
                        UNIQUE (tenant_id, pending_key))              -- one pending item per job and target (§15)
ops.config_applied     (tenant_id, service VARCHAR(16),              -- ci_ingest | ci_service
                        config_version INT, applied_at DATETIME(3),   -- last version picked up (its re-evaluation enqueued)
                        PRIMARY KEY (tenant_id, service))
ops.service_record     (service_record_id BIGINT PK, tenant_id, device_id,
                        maintenance_type VARCHAR(12),                 -- device_down | preventative | proactive
                        service_date DATE NOT NULL,
                        serviced_at DATETIME(3) NULL,                 -- NULL only on date-only seeded rows (flagged)
                        technician_name VARCHAR(100) NULL, notes VARCHAR(2000) NULL,   -- never seeded
                        source VARCHAR(12),                           -- ci | iq | csv_import
                        source_ref VARCHAR(128) NULL,
                        created_by_user_id INT NULL, created_at,
                        request_key CHAR(36) NULL,                    -- client idempotency key; UNIQUE (tenant_id, request_key)
                        valid_from, valid_to)                          -- versioned (history table)
ops.service_record_attachment (attachment_id BIGINT PK, service_record_id, tenant_id,
                        storage_key VARCHAR(400), file_name VARCHAR(255),
                        content_type VARCHAR(100) CHECK (content_type IN ('application/pdf','application/msword',
                          'application/vnd.openxmlformats-officedocument.wordprocessingml.document','image/jpeg','image/png')),
                        size_bytes BIGINT, sha256 BINARY(32), scan_status VARCHAR(10),
                        uploaded_by_user_id, uploaded_at)
```

- **Rule evaluation is server-side** (BAP-78). A breach is one device breaking one
  rule; it opens when the device first breaks the rule and closes once. A later breach of the same rule is a new
  `ops.breach` row, so it re-alerts (requirement), and the history gives time-to-resolve reporting. Breaches come
  from the maintenance rules only; device-down episodes are shown but do not alert in R1 (§16 Q38).
- **One evaluator, one writer.** The rule evaluator is a module shared by ci-ingest and ci-service and the only code
  that writes `device_rule_state`, `breach` and initial `alert_dispatch` rows. It runs for a device when anything that
  can change the device's state commits: a feed run's facts, a service record, an assignment or rule change, or a
  configuration change. Feed runs, service records and assignment changes enqueue `rule_eval` in `ops.work_queue` in
  their own transaction. A configuration activation happens in the Platform Config Service, so it cannot share a
  transaction with CI: each service records the last configuration version it has picked up per tenant
  (`ops.config_applied`; recorded in the same transaction that enqueues the tenant's re-evaluation, so a version is
  never marked picked up without its work queued), and on the change notification, on start-up and on every sweep it compares that with the
  active version and enqueues the tenant if they differ, so a missed notification is caught.
  **Lock order.** Every writer of a device's breach state (the evaluator and the reminder job) first locks the
  device's `ref.device` row (`SELECT … FOR UPDATE`; it always exists, unlike lazily created rule-state rows), then
  the rule-state and breach rows in `rule_id` order. Workers run at READ COMMITTED, so no gap locks are taken. So a
  service record and a feed run cannot race and cannot deadlock. The fact recompute for a (device, day) batch takes
  the same `ref.device` lock first, so two feeds or two replicas touching one device (a CO and an EJ run, or two
  Kafka partitions) cannot overwrite each other's recompute from a stale read. A sweep every 4 hours re-evaluates every assigned
  device, one device per transaction (requirement); it also catches a missed queue item. Evaluation also runs when
  the data behind a page changes, which is a superset of the requirement's "on page load" trigger: a page load never
  needs to evaluate, because the state it would compute is already current.
- **Opening.** In one transaction: insert `ops.breach`, set `open_breach_id`, insert `alert_dispatch` alert 1
  (`initial`; `queued`, or `skipped` when the rule's alert is disabled, so the history shows why no email went, or
  `skipped_no_recipients` when the rule has none), compute `next_alert_due_at` from the rule's cadence and local time
  in the alert's zone.
- **Closing.** The evaluator closes the open breach with the outcome taken from what changed: a newer matching service
  record → `serviced` (with `resolved_by_service_record_id`); the rule deactivated or deleted, its threshold raised past
  the counter (the counter has not fallen below its value at opening), or the device unassigned or retired →
  `rule_changed`; otherwise the condition cleared on its own (a proactive rule's errors aging out of the window) →
  `recovered`. When several hold, a rule that no longer applies to the device wins over a service record, and a
  service record over a raised threshold. A preventative breach cannot recover by itself,
  because notes moved since the last service only grows. Closing clears `open_breach_id` and `next_alert_due_at`; any
  unsent dispatch row for it is marked `skipped`. When a rule stops applying to a device (deactivated, deleted,
  unassigned, or the device retired), the evaluator also deletes the device's `device_rule_state` row for it; the
  breach rows keep the history, and the state is computed afresh if the rule applies again. Deleting a rule is
  logical when it has breach history (it is deactivated, so its breaches keep their rule) and physical only when it
  has none; the physical delete removes the rule's state rows, assignments, recipients and schedules in the same
  transaction, before the rule row, so no foreign key blocks it.
- **Reminders** run hourly in ci-service's scheduler, per tenant, and continue until the breach is resolved
  (requirement; there is no expiry). For each open breach with `next_alert_due_at <= now`, claimed with
  `SELECT … FOR UPDATE SKIP LOCKED` after the device lock above: insert the next `alert_dispatch` row with
  `alert_no` = MAX(`alert_no`) + 1 for the breach (so a rerun or a second instance hits the primary key and sends
  nothing twice, and an unsent earlier alert does not block it), set `next_alert_due_at` to the **first** occurrence
  of the rule's cadence and local time strictly after now, and commit. One reminder is sent after an outage, not one
  per missed period. Local times are computed in the service with java.time in the alert's IANA zone: a local time
  that falls in a daylight-saving gap moves to the first valid instant after it, and in an overlap the earlier
  instant is used.
- **Alert outbox.** `ops.alert_dispatch` is written in the same transaction as the state change and sent after
  commit by ci-service's sender, which a commit that wrote dispatch rows signals directly (from ci-ingest, an internal
  call), so the initial alert goes out at once (requirement); a poll every minute is the backstop. The sender claims
  a `queued` row (or a `sending` row whose lease has expired) by setting `sending` and `lease_until`, reads the rule's
  recipients, sends one email with `breach_id:alert_no` as the provider's idempotency key, and records `sent_at`,
  `provider_message_ref` and `sent`. Delivery is at least once; the idempotency key keeps a crash between sending and
  recording from producing a second email where the provider supports it. A failure is queued again after a
  backoff of 2^`attempts` minutes (at most 2^10) and marked `failed` after 5 attempts; the completion names the
  `attempts` its claim set, so a sender whose lease expired and was claimed again changes nothing. Only `queued` and
  lease-expired rows are claimed, so a `skipped` row is never sent; a rule with no
  recipients writes `skipped_no_recipients`. The email's content is Kinective-branded and names the device, branch and rule; reminders
  are marked as reminders (requirement). Sending email from ci-service directly is pending a Crossroads ruling
  (§16 Q35).
- **`ops.work_queue`** is CI's durable recompute queue: feed runs, configuration changes, assignment writes and
  service records enqueue projection refresh and rule evaluation for the affected devices in the same transaction as
  their change, so a restart never loses one. A worker lists pending items without marking them and runs each in one
  transaction: its device or location locks first, then the item's queue row (`FOR UPDATE`; an item another worker
  completed meanwhile is skipped, so two replicas never both run it), the work, and `done_at` set only if
  `enqueued_at` is not newer than the version it locked. A crash leaves the item pending, and an enqueue during the
  work waits for that transaction and then leaves a pending item behind, so it is never lost. A whole-tenant
  item (`device_id` NULL, after a configuration change) is worked only by the `jobs` unit, under the tenant's `sweep`
  job lease (§14.2), which it shares with the 4-hourly sweep: a replica that cannot claim the lease leaves the item
  for the holder, so one replica sweeps a tenant at a time, and the lease's epoch fences the done stamp. It is worked
  like the sweep, one device per transaction under that device's lock, and stamped done, under the same condition,
  after its last device, or at once when the tenant has no device; a crash restarts it, and re-evaluation is
  idempotent. A device move or a coin-link change enqueues a
  `rollup` item for the old and new locations over the affected dates; the rollup job merges overlapping items per
  location and rewrites those (location, day) rows (§7.3a). One pending item per job kind and target: an enqueue
  of a target that is already pending upserts it (`ON DUPLICATE KEY UPDATE`, widening a rollup's date range and setting `enqueued_at` to the later of
  now and the old value + 1 ms, so it strictly increases even within one millisecond), so a
  Tier B feed adds no rows for a device still waiting. Done rows are purged daily. Rollup items are serialized per
  location (the job locks the location's rollup rows first), so a concurrent Cash Optimizer and EJ run cannot
  overwrite each other's rollup from a stale read. It is internal to CI's data pipeline, not a platform task
  queue.
- **Writes by Users and Service Providers** go through ci-service's scoped writes: log a service record and add an
  attachment (§11).
- **A service record clears every flag of its type** (BAP-77): *preventative* resets the notes-moved baseline;
  *proactive* resets the error baseline (errors after `baseline_at` only); *device down* acknowledges the open
  downtime episode (§8). The device leaves the flagged list for everyone. Whether one record should clear every flag
  type is open (§16 Q24).
- **Pre-CI history**: a one-time onboarding import of iQ's `cfmservicerecord` (Cassandra, read through iQ's data connector; neither the Kafka stream nor the Mongo copies, so it needs the iQ team's agreement, §16 Q3) or a CSV import seeds
  `service_record` with `source` set, so "Last Service" and notes-moved baselines exist from day one. iQ holds a date
  only and two types: only preventative and proactive records are seeded (there is no device-down type), with
  `serviced_at` NULL (flagged as date-only; a baseline then starts at the end of `service_date`). Technician names are
  not seeded (iQ keys on them; P10).
- Technician name and notes are staff free text: excluded from exports and AI prompts by default (§13.1). Files live
  in the tenant's S3 bucket with malware scanning; SQL holds only metadata.
```sql
ops.vault_balance_entry (entry_id BIGINT PK, tenant_id, location_id, balance_amount DECIMAL(19,4),
                         entered_by_user_id, entered_at,
                         request_key CHAR(36) NULL,                    -- client idempotency key; UNIQUE (tenant_id, request_key)
                         source VARCHAR(12) DEFAULT 'user')            -- user | dc_gateway (R3)
```

The order dialog seeds the vault total from `default_vault_total` ($50,000), as the requirement states. Entries are
written through `ops_add_vault_entry` (§11) and stored for audit and as R3's landing place for DC Gateway balances; R1 does not pre-fill one user's entry for others.
````

## 77. 1492375953:cash-intelligence-golden-repo/cash-intelligence/integrations/ingestion-staging-and-reconciliation.md #0

Score: 1.000

````text
---
id: INT-KIN-CI-002
title: Cash Intelligence architecture — 5. Ingestion, staging and reconciliation
artifact_type: integration-design
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-CI-RES-001"
last_updated: 2026-11-05
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
```sql
ingest.source_instance (source_instance_id INT PK,
                        source_system VARCHAR(16),                    -- iq_sync | cash_optimizer | ej_parser | csv | fred
                        instance_ref VARCHAR(128),                    -- server/DB identifier as registered at onboarding
                        tenant_hint INT NULL,                         -- when one instance serves one tenant
                        source_version VARCHAR(32) NULL,              -- current detected version; each run's is on ingest.run (§5.4)
                        UNIQUE (source_system, instance_ref))
ingest.feed            (feed_id INT PK, source_instance_id,
                        extract_mode VARCHAR(16),                     -- mongo_poll | kafka | window_reread | full_snapshot | file | api
                        freshness_tier CHAR(1), schedule_expr NULL,
                        window_days SMALLINT NULL,                    -- window_reread only
                        connector_config_json,                        -- non-secret only; secrets in vault
                        field_allowlist_json NOT NULL,                -- P10: a column is read only if listed
                        active BOOLEAN, created_at, updated_at)
ingest.feed_checkpoint (feed_id, source_table VARCHAR(128),
                        source_partition INT NOT NULL DEFAULT 0,      -- Kafka partition (0 for Mongo and CO); a partition's
                                                                      -- offset advances only after every tenant write of its
                                                                      -- batch has committed (§5.2 "At least once"), and the
                                                                      -- consumer seeks from it on assignment
                        tenant_scope INT NOT NULL DEFAULT 0,          -- 0 = the feed; a tenant id = that tenant is parked (§14.1)
                        last_version VARCHAR(64),                     -- Kafka offset / Mongo or identity watermark
                        source_watermark_at DATETIME(3) NULL,         -- UTC source write time of the last row read in order
                        last_success_at DATETIME(3),
                        PRIMARY KEY (feed_id, source_table, source_partition, tenant_scope))
ingest.feed_lease      (feed_id INT PK,                               -- not used by Kafka feeds (the consumer group assigns partitions)
                        owner VARCHAR(64) NULL,                       -- replica id
                        lease_until DATETIME(3) NULL,
                        epoch BIGINT NOT NULL DEFAULT 0)              -- incremented on every claim; fences a stale owner (§14.2)
ingest.run             (run_id BIGINT PK, feed_id, started_at, ended_at NULL,
                        source_version VARCHAR(32) NULL,              -- source version this run detected and read with (§5.4)
                        status,                                       -- running | succeeded | failed | partial
                        rows_read, rows_upserted, rows_quarantined, days_recomputed, days_skipped_partial,
                        error_summary NULL)
ingest.quarantine      (quarantine_id BIGINT PK, run_id, tenant_id NULL, source_table, source_pk,
                        reason_code,                                  -- unknown_device | unknown_alias | unexpected_movement
                                                                      -- | unparsable_hours | bad_xml | amount_not_divisible
                                                                      -- | negative_amount | unlinked_coin | no_branch_tz
                                                                      -- | unknown_client | schema_mismatch | children_missing
                                                                      -- | unknown_message
                        payload_excerpt VARCHAR(4000) NULL,          -- allowlisted columns only
                        quarantined_at, resolved_at NULL, resolution NULL)
ingest.activity_map    (source_system, source_code VARCHAR(48),
                        category VARCHAR(20),                         -- customer | customer_reversal | load | remove
                                                                      -- | vault_transfer | correction | ignore_duplicate
                                                                      -- | ignore_noncash | ambiguous
                        effective_from DATE, effective_to DATE NULL,
                        PRIMARY KEY (source_system, source_code, effective_from))
ingest.ej_txn_type_map (source_instance_id, txn_type VARCHAR(100), txn_status VARCHAR(150),   -- free text, per vendor/language
                        category VARCHAR(12),                         -- dispense | deposit | other
                        is_success BOOLEAN,
                        PRIMARY KEY (source_instance_id, txn_type, txn_status))
```

A tenant is resolved per row (iQ client; CO `TenantId` scoped by source instance), not per feed, because iQ serves
every bank and one Link or CO database can hold several clients. A feed and its checkpoints live in ci-ingest's
control store (§14.1); each resolved row is written to its tenant's database, and that database keeps its own copy of
`ingest.run`, `quarantine` and `reconciliation` rows for its tenant. A row that cannot be resolved stays in the
control store's quarantine (`unknown_client`) and is never written to a tenant database.

**Activity classification** (proposal in `research/60` §7, re-checked in `research/82` §3.9; product sign-off needed on
*vault_transfer* and the *ambiguous* set, Q10). An alias maps to a **category**; the **direction** (into or out of the
device) always comes from the XML `notesDeposited`/`notesDispensed` fields, because one row can carry both and both S4
and iQ sum the XML.

| Category | Aliases |
|---|---|
| customer | TDisp, TDpsit, MDDMDisp, MDDMDpsit, SummitDisp; TCDpsit (role **unverified**: the driver overwrites its alias with Close, so it may never carry notes) |
| customer_reversal (nets against the same side) | UndoDpsit, MDDMUndoDpsit |
| load | Load, LdCassette, LdCoins, DispLoad, Replenish |
| remove | Unload, EmptyCassette, Empty, EmptyAll, UnLdCoins, DispUnLoad, DispRmInve, DispRmPartInve, Deplete |
| vault_transfer (TCR ↔ branch vault; treated like load/remove pending sign-off) | VSell, VBuy, UndoVtSell |
| correction (excluded from usage) | CDisp, CDpsit, AudCDisp, AudCDpsit, LastCorrect, Self-audit |
| ignore_duplicate | DpsitAccept, StartDeposit |
| ignore_noncash | TSDpsit (the open-bracket command of a two-phase deposit; the counted deposit is journaled as TDpsit), and the device-command aliases listed in `research/60` §7 (AlarmOff … WithdrawBook, plus the Java-only spellings) |
| ambiguous (excluded from facts until sampled and mapped) | Deposit, Deliver, DispAccept, DispByNeom, DispByCassette, HoldupDisp (a real duress dispense on kiosk/Aspyn devices, `AspynUtils`; likely *customer*, Q10), Inventory, Reject, Unknown |

Unknown aliases are quarantined (`unknown_alias`); an `ignore_noncash` or `ambiguous` row that carries XML movement is
quarantined (`unexpected_movement`).
Staging holds narrow, allowlisted copies of source rows **keyed by the source's own primary key within its source
instance**, so that rows which mutate after insert (Link `side`, `close_flag`, re-dated start inventory; CO approvals
and order status) and rows that arrive twice (S4DataSync resends) upsert cleanly and the affected days are
recomputed. Each iQ client is its own source instance (`instance_ref` = the client), because Link ids restart in every
Link database. Retention: 45 days for iQ rows, the re-read window plus margin for CO. Staging is not queried by the
product.
| Staging table | Source | Key | Notes |
|---|---|---|---|
| `stg.link_journal` (+ `_denom`, XML shredded on load) | `cfm_journal` | `(source_instance_id, id)` | Tenant from the iQ client (Link `client_id` is NOT NULL since the S4 upgrade). Purge deletes (disabled devices) are ignored |
| `stg.link_start_inventory` | `cfm_start_inventory` | `(source_instance_id, id)` | **Many rows per device per day** (auto balance, manual balance, backfill); a row can be re-dated in place (§7.2). Purge deletes are ignored |
| `stg.link_live_inventory` | `cfm_live_inventory`, `cfm_live_device_inventory` | `(source_instance_id, table, id)` | `cfm_live_device_inventory` has no UNIQUE on device; take the latest per device |
| `stg.link_downtime` | `cfm_device_downtime` | `(source_instance_id, id)` | iQ carries no deletes for downtime; open episodes close by the stale rule (§8) |
| `stg.cm_order`, `stg.cm_order_detail` | `CashOrders`, `CashOrderDetails` ∪ their `*History`; `CashOrderRequests.IsEmergency` | `(source_instance_id, CashOrderId)`; `(source_instance_id, CashOrderDetailsId)` | Dedupe on id preferring live; orders are archived daily. `IsEmergency` is captured on first sight (requests are purged daily and their history omits it). Per-terminal state is `CashOrderDetails.TermStatus` |
| `stg.cm_contract_tariff` | `ContractRulesDetails` (+ the order → contract-rule mapping in `ContractCashOrderMap`) | `(source_instance_id, source PK)` | `ExecutionRunCost` per contract rule and run type, for `cash_order.cost_amount`. `ContractCashOrderMap.RunCost` is always 0 and is not read |
| `stg.cm_load_manual` | `DailyCashLoadDetails` ∪ history | `(source_instance_id, TenantId, TermId, CashOrderId)` | Read base tables, not `view_DailyCashLoadDetailsComposite` (no `TenantId`, no history) |
| `stg.cm_load_auto` | `DailyCashLoadDetails_Auto` | `(source_instance_id, CashLoadId)` | One row per terminal per day, accumulated in place. Staged `Hn_Amount`/`HnD_Amount` and the stored `CashOrderId` (0 → NULL) |
| `stg.cm_balance`, `stg.cm_position` | `DailyCashBalanceDetails`, `DailyCashPositionsDetails` ∪ history | Live `(source_instance_id, TenantId, TermId, LoadDate)`; history `(source_instance_id, HistoryId)` | History rows exist only after a terminal rename and keep the **old** `TermId`. `Total_DispensedAmount`, `Total_DepositedAmount` and `Total_PrvDayEnd` are staged for the independent check (§5.3) |
| `stg.cm_hopper_profile` | `TermHopperProfile` | `(source_instance_id, TermKey)` | No `TenantId` in the source: tenant via `TermProfile`. Daily diff → `ref.device_bin_profile` SCD2 (CO keeps no as-of history) |
| `stg.cm_preforecast` | `PreForecast` | `(source_instance_id, TenantId, TermId, TermType, ForecastDate, UploadedOn)` | CO MERGEs each run over the last on `(ForecastDate, TenantId, TermId)`, so every write must be staged before the next CO run (Mon–Fri nightly). A write not staged in time is lost and recorded as a `missed` run (§9.1) |
| `stg.ej_txn` | `EJ_TRANSACTIONS` ∪ `_HISTORY` ∪ `_ARCHIVE` | `(source_instance_id, TenantId, Id)` | One allowlisted row per transaction (§13): no card, account, check or EMV content. A check-deposit flag is computed in the source query |
Source transforms that must happen in the staging→core step:
- **Link cassette XML** → (denomination value, currency, counts). Coin `value` is in cents; divide by 100 for `cdisp`/`crcyr` devices (S4's own rule). `vault_coin` units are unverified: check a sample before applying ÷100. Multi-denomination cassettes are kept (iQ drops them and undercounts). Bin role comes from `ref.device_bin_profile` (model-level), because the XML has no bin-type element. - **Link timestamps** are UTC (S4 forces its JVM zone to UTC). Store them as `DATETIME(3)` UTC, then assign `business_date` in the branch's `timezone_id` (journal: `cfm_journal.branch_id`'s branch, else the device's) in ci-ingest with java.time (§15). Journal rows use the **same cutoff as the TCR EOD** (`eod_cutoff_local_time`, §7.2): a row stamped before the cutoff local time belongs to the previous business day, so each day's flows fall between its SOD and EOD and the balance identity holds. Downtime and open minutes stay on the branch-hours calendar day (§8). Link stores Java zone ids, including legacy `US/*` links, which java.time resolves; an unknown id is quarantined (`no_branch_tz`). - **CO dates**: `business_date = DATE(LoadDate + INTERVAL TermOffset MINUTE)`, which is CO's own conversion back to terminal-local time; EJ auto-loads use the date part of `LoadDate` unchanged (CO stores the EJ file date there; its zone is unverified). - **CO hoppers** H1..H6 are positional. Unpivot through `ref.device_bin_profile` valid on the business date. For history before onboarding, use the `CashOrderDetails.Hn_Value` of the latest order loaded **on or before** the day (an order describes the cassettes it loads) and mark the snapshot or day `derivation = 'nearest_order'`; with no such order use the current profile and mark it `current_profile`. Both are inferred: a hopper change CO did not keep can put a day's counts on the wrong denomination while its totals stay right. - **CO amounts → counts** branch on the RBAC tenant attribute `Cash_Mode`, copied to `ref.tenant.cm_cash_mode` by the reference sync (a CO tenant with no value is quarantined, never assumed): - `Amount` tenants: count = amount ÷ face value, rounded; the remainder is kept in `amount_residual`. A residual above tolerance or a negative value is quarantined. - `Bill_Count` tenants: balances (`Hn_PrvDayEnd`), positions, order amounts and `PreForecast` values are already counts and are used as counts directly (amount = count × face value). CO recomputes `Total_PrvDayEnd` after its own conversion, so it is not trusted there. Positions are inferred to be counts; load units are unverified (§16 Q18). - **CO approval**: only `ApprovalStatus` 2 (Approved) and 4 (Approved/Updated) feed facts; pending rows are staged and promoted when approved; rejected rows never feed facts. Treating EJ auto-loads (written as `'0'`) as approved is a **CI convention**, not a CO rule. CO's own screens use unapproved balances for end cash and unfiltered positions for forecasting, so CI totals can differ from CO screens. - **EJ transactions**: TxnType and TxnStatus are free text that varies by vendor and language, so each source instance has its own `ingest.ej_txn_type_map` (category and success). Check deposits are excluded. Business date = `DATE(TransactionTimeLocal)`, not `Ej_File_Date`. Rows move to `_HISTORY` after ~90 days and `_ARCHIVE` after ~180 (configurable at the source), so the feed reads all three. The source schema is checked on every run (§5.4). - **At least once, made idempotent.** A feed's checkpoint lives in ci-ingest's control store and its staging rows in each tenant's database, so the two cannot share a transaction. A batch is therefore processed at least once: ci-ingest writes each tenant's rows in that tenant's own transaction, and only when every tenant write of the batch has committed does it advance the checkpoint (fenced, §14.2). A crash in between replays the batch from the old checkpoint, and the version guard below makes the replay harmless. A tenant whose write keeps failing is parked (`tenant_scope`, §14.1) so the others advance. - **Version guard.** Every staging row carries `source_seq`, the position of the source write it came from: the Kafka offset (iQ's topic is keyed by client, table and id, so one row's versions arrive on one partition in order), the CO connector run's `asOf` followed by its run id, or, for a Mongo poll, the time the poll read it. An upsert ignores a row whose `source_seq` is older than the stored one. A newer row with the same material hash (the allowlisted columns) only moves the stored `source_seq` forward, recomputing nothing, so a delayed older version that arrives later is still recognised as older; a newer row with a different hash replaces the staged row and its day is recomputed. A replay or a resend therefore changes nothing. - **Mongo poll change detection.** iQ replaces a document in place when its Link row changes, and its documents carry no reliable update stamp (`iq_sync` is a candidate, unconfirmed: §16 Q3). The Mongo poll (the interim path until the Kafka feed is agreed) therefore re-reads a window by `rec_timestamp` (the last `window_days`, as the CO connector does) and stages a document only when its material hash differs from the staged row's. A change to a document older than the window is caught by the content check of §5.3 ("Counted at the source") and recovered as a late correction (below). - **Staging retention.** The maintenance job deletes staged rows whose `business_date` is older than the feed's horizon (45 days for iQ; `window_days` plus 14 for CO; the stored CO batches of §5.5 with their run), in batches by primary key, never by a whole-table statement, and records what it removed on the run. A staged row is never deleted while its day is incomplete. - **Late corrections.** A source change for a day older than the staging horizon cannot be recomputed from staging. ci-ingest then marks the day incomplete for that device and asks for a **backfill** of that device-day: for iQ it re-reads the day's documents from iQ's Mongo copy, which keeps full history; for CO it posts a backfill request that the connector collects from `GET /connector/v1/health` and answers with a run for that table and date range (§5.5). When the day's rows are staged again it is recomputed and reconciled. - **Recompute only complete days.** A touched `(device, business_date)` is recomputed only if all of that day's source rows are still in staging; otherwise the change is logged, the day counted in `days_skipped_partial` and a backfill requested (above). - **Rollups on every feed path.** iQ (TCR), Cash Optimizer and EJ runs each end with the location-rollup step for the (branch or site, business_date) pairs they touched (§7.3a). Without it, branch-days fed only by ATMs have no rollup (`research/80` §6 test 14); the nightly reconciliation sweep checks rollup parity and rewrites any pair that breaks. - **Tenant on staging rows.** Rows are routed to their tenant before staging (the source key that names the tenant — iQ client, CO `TenantId` within its instance — is resolved first), so staging lives in the tenant's database and every staging row, parent and child (`_denom`, `_line`), carries a non-NULL `tenant_id`; their keys are the source keys above. - **Source formats are adapters.** Staging is in CI's row shape, not the source's: column names are source-neutral (e.g. `source_value`, not an XML element name). A reader adapter in ci-ingest owns the source's **shape** only: it parses the source (shreds the cassette XML, reads child tables) into staging rows that keep the source's values in each staging column's declared unit; an adapter for a new format converts its values to those same units. The **value rules** of this section (direction, coin cents, CO amount → count, approval) are applied once, by the staging → core transform, for every format. The adapter is selected by source instance, entity and effective date (the format register below). A new source format — for example S4 replacing the cassette XML with child tables, possibly for new clients only — adds an adapter that fills the same staging rows; core tables, jobs and pages do not change. When a second format first appears, a dated format register per source instance and entity is added (an additive migration; existing instances default to the current format). The Kafka consumer does not process message types it does not know, so new source tables on iQ's topic never stall the feed, but it does not drop them either: each is quarantined as `unknown_message` with its identity only (topic, partition, offset, source table and key; no payload), before the checkpoint advances. When an adapter for that type arrives, those rows are re-read from iQ's Mongo copy, which keeps full history, so Kafka retention never loses them. Detection and migration are in §5.4.
Only the reader adapters and staging see a source's structure (§5.2); core tables, jobs, pages and the UI see CI's
model. An upstream change is therefore contained to one adapter and at most one staging table, shipped as an
expand-only migration. What the design adds is detecting a change and stopping safely.
- **Checked on every run, not only at onboarding.** Each run compares what the source holds with what the adapter
  expects for that source instance: the columns and types for CO and EJ (from the source's catalogue), and the fields
  of every document or message for iQ (Mongo and Kafka have no fixed schema).
  - An allowlisted field missing or retyped stops the feed for that source instance only. Its checkpoint holds
    (parking, §14.1), other instances and tenants keep flowing, and an alarm is raised. Once the adapter is fixed the
    feed re-reads from the held position: iQ's copies keep their history, and CO and EJ are re-read over a window.
  - A new field is logged and reported but never read (P10); nothing stops.
  - A document with a required field absent or of the wrong type is quarantined as `schema_mismatch`. A rate above
    the per-run threshold stops the feed as above, so a rename upstream cannot fill CI with NULLs.
- **Versions per source instance.** CO runs at each bank, and banks upgrade on their own schedule, so the connector
  supports several CO versions at once: each run records the version it detected in `ingest.run.source_version`
  (`ingest.source_instance.source_version` holds the current one), so a replay of earlier rows uses the adapter their
  run used; the connector picks the adapter for that version range, and an unknown version fails closed for that instance. iQ
  and Link/S4 change once for every tenant; the per-run check catches them.
- **Format migrations.** A new source format (for example S4 replacing the cassette XML with child tables, possibly
  for new clients only) adds an adapter that fills the same staging rows (§5.2), and the format register records each
  source instance's format with the date it took effect. A run uses one adapter per (source instance, entity), so
  `ingest.run.source_version` identifies the adapter of every row it staged; while a client switches, the old and new
  forms are read by separate runs. Rows can arrive in both forms: CI
  reads both, uses the new one, and compares them per row as an extra reconciliation measure, matched on the logical
  identity both formats share: journal id, device, bin and denomination. A row present in only one form is a
  reconciliation break, and so is a matched pair whose values differ; two matches for one identity are quarantined.
  A break holds the day incomplete (§5.3); the new-format row stays the one used while it is open. The two adapters
  never write the same staging row: from the switch date only the new format's adapter fills staging, the old
  format's rows go to a comparison store added with the format register, and an old-format row for that instance
  dated after the switch (a retry or replay) is never staged. The old path is retired
  for that client once the comparison stays clean for an agreed period. The new risks are in how rows arrive:
  - Parent and child rows arrive separately (different messages or collections). A parent waits for its children,
    only complete days are recomputed (§5.2), and a parent still incomplete after the wait is quarantined as
    `children_missing`. A child that arrives later looks up a quarantined parent by its key, releases it and requeues
    the day's recompute; the nightly sweep retries the rest within the 45-day window, after which the quarantine is
    final and the day stays a reconciliation break. Source totals (§5.3) are the backstop.
  - Deleted child rows. iQ drops deletes except for devices (§4); with child tables, a delete that never reaches CI
    is over-counted. iQ must sync deletes for any new table CI reads (§16 Q51).
  - Lineage. Appendix A rows that cite an XML element get a second origin for the table format.
- **Early warning.** Each source version CI supports has a recorded schema fixture in CI's repository; the same
  fixtures drive the iQ and CO simulators (§14.3). Each fixture set has the four cases the per-run check handles (an
  allowlisted field present, missing, retyped, and a new field), and every simulator's contract test runs all four. CI asks the iQ, Link/S4 and CO teams for notice before any change
  to the tables and fields CI reads, and to run CI's contract tests in their own pipelines (§16 Q51–Q53).
```sql
ingest.reconciliation (run_id, tenant_id, business_date,
                       device_id INT NOT NULL DEFAULT 0,              -- 0 = aggregate row (a PK column cannot be NULL)
                       measure VARCHAR(24),                           -- row_count | dispensed_amount | deposited_amount
                                                                      -- | loaded_amount | removed_amount | correction_amount
                                                                      -- | eod_amount | ordered_amount | txn_count
                                                                      -- | error_count | downtime_minutes
                       check_kind VARCHAR(8),                         -- equal | bound (source is an upper bound)
                                                                      -- | source (read at the source itself, below)
                       source_value DECIMAL(19,4),                    -- computed from staged source rows
                       ci_value DECIMAL(19,4),                        -- computed from CI core tables
                       excluded_value DECIMAL(19,4),                  -- see below
                       difference GENERATED ALWAYS AS (source_value - excluded_value - ci_value) STORED,
                       status VARCHAR(8),                             -- match | break | explained
                       source_object VARCHAR(128) NOT NULL DEFAULT '',  -- the source table or collection of a 'source' check
                       PRIMARY KEY (tenant_id, run_id, business_date, measure, device_id, check_kind, source_object))
```

Every feed run writes control totals for each touched day. `source_value` is computed **only from staged source
rows** with the documented filters; `ci_value` only from CI's core tables. `excluded_value` is the staged movement CI
deliberately leaves out of the measure: quarantined and unapproved rows, **and movement in other categories** (for a
usage measure: load, remove, correction, vault transfer, ignored and ambiguous rows). So the source side sums every
alias except the source's own duplicate (DpsitAccept, as S4 does) and never reuses `activity_map`. An `equal` check
breaks on any non-zero `difference`; a `bound` check breaks when `ci_value` exceeds the bound. A break alarms, and the
day is marked `is_complete = 0` until explained. The nightly sweep re-checks 45 days, so a late source change that CI
missed also surfaces as a break.

- **Counted at the source.** The checks above compare staging with core, so a row the reader never staged is
  missing from both sides and matches. Each feed is therefore also checked against the source itself, with
  `check_kind = 'source'` on the `row_count` measure, one row per source table or collection (`source_object`). The
  count compared is every row of that table inside the run's window that is in staging after the run, whether the run
  wrote it or found it unchanged: for CO, it must equal the connector's `runComplete` count for the table, read at the
  bank (§5.5); for iQ, the nightly sweep counts the documents per client, collection and business day in iQ's Mongo
  copy over the staging horizon and compares them with the staged rows for those days. Counts alone miss a changed
  amount, so iQ's sweep also compares a **content digest** per client, collection and business day (an order-free
  hash over the allowlisted fields, computed by an aggregation in Mongo and by ci-ingest over the staged rows); and
  because staging keeps only its horizon, ci-ingest keeps each device-day's digest after the rows are purged, and a
  weekly sweep compares the digests over iQ's full history. A difference in a count or a digest is a break: it
  alarms, marks the days incomplete and requests a backfill (§5.2).
- **Quarantined rows keep a day incomplete.** A quarantined row whose tenant and device are resolved belongs
  to a device-day, and that day is `is_complete = 0` whatever its measures say, until the row is processed again after
  the fix (an alias mapped, a zone corrected, a coin dispenser linked) or a person accepts the day with a reason,
  which is audited and writes `explained`. So a day can no longer look complete because the rows that would have
  changed it were set aside. A quarantined row with no device (`unknown_client`, `unknown_device`) belongs to no
  device-day; it alarms per source instance instead.

- **Customer reversals.** UndoDpsit returns notes through the dispensed column but nets against deposits (§7.3). For
  `deposited_amount`, `excluded_value` therefore adds the reversal: Σ deposited movement in other categories
  + Σ dispensed movement of `customer_reversal` rows (a $100 deposit and a $20 reversal: 100 − 20 − 80 = 0). For `dispensed_amount` the reversal rows are part of the excluded
  movement.
- **Explained automatically.** A balance-identity break on *d* or *d+1* where the EOD of *d* is `source_backfill`
  is written as `explained` with the reason `source_backfill`, and the page shows those days as backfilled. Every
  other `explained` status is set by a person, with an audit row.

Not every measure can be independent of CI's own transform. Those are marked, and each has a cross-check instead:

| Measure | Independent source query | Cross-check where not independent |
|---|---|---|
| row_count (all feeds) | Yes | — |
| Link dispensed / deposited | Yes: Σ value × `notesDispensed`/`notesDeposited` over all aliases except DpsitAccept, other categories in `excluded_value` | — |
| Link loaded / removed / correction | **No** (needs the category map) | S4 balance identity per device: start inventory + movement = live inventory at the next auto balance |
| Link eod_amount | **No** (EOD selection is CI's rule) | Latest day vs S4's latest-row rule; iQ day summary where available |
| Link txn_count | **No** (customer category) | `bound`: distinct `transaction_id` over all aliases, or iQ `CFMJournalDaySummary.numberOfTransactions` for calendar-day totals only (iQ dates journals by branch-local calendar day with no 09:00 cutoff, so it bounds a two-day sum, not one CI day) |
| Link error_count | Yes: journal rows carrying `<errorCode>` | — |
| Link downtime_minutes | **No** (CI clips to branch hours) | `bound`: Σ `downlength` of the day's episodes |
| CO dispensed / deposited, eod_amount | Yes for `Amount` tenants (`Total_*` columns, approved); **no** for `Bill_Count` (needs the bin profile; `Total_PrvDayEnd` not trusted) | `Bill_Count`: row_count plus Σ hopper counts per row |
| CO loaded / removed | Yes: Σ `H1..H6_Amount` / `HnD_Amount` over manual ∪ auto loads | — |
| CO ordered_amount | Partly (repeats the effective-order rule) | Σ `Hn_ActualAmount` (+ buffer), independent of `TotalAmount` |
| EJ txn_count | Yes: staged per-transaction rows, counted per mapped type | `bound`: all staged rows for the terminal-day, no type filter |

This is the production guarantee that no figure on a page is made up: every daily total is tied back to source rows by
an independent calculation where one exists, and by a stated cross-check where it cannot.
How the CO connector at a bank delivers what it reads (§5.1) to ci-ingest. The route and the pattern are decided
(DEC-025): the Crossroads Ingress Gateway, the same way the Fraud Review Portal's bank agent reaches its service. The
details below are the interface CI builds against; what Crossroads must still confirm is in §16 Q43.
*(Proposed: not part of the approved baseline until the architecture owner approves it.)*
- **Route.** The connector calls out over HTTPS (443) to the Ingress Gateway, which forwards to a route of ci-ingest in CI's namespace, declared in `config/ingress/`. Every call is started by the connector; nothing calls in to the bank. No ingress topic and no Data Triage step is used in R1. - **Endpoint.** `POST /connector/v1/batches`: one batch per call. `GET /connector/v1/health` needs a token and answers the connector's registration status, for the installer and for monitoring. - **Authentication.** OAuth 2.0 client credentials, one client per installed connector (per bank), issued by the platform's identity provider with the ingestion audience. The secret reaches the connector from the bank host's protected store or its environment, never from a file in the installation and never in a log. The connector caches the token until shortly before it expires. - **What ci-ingest checks itself**, whatever the gateway has already checked: the token's signature against the platform JWKS, issuer, audience and expiry; that the token's client is a registered connector that is `active` (two new columns on `ingest.source_instance`: `connector_client_id` and `connector_status` `active` | `revoked`; else 403 `connector_not_registered` or `connector_revoked`); and the tenant, taken only from the token's verified institution claim (§11), never from the batch, a header or the path. The tenant must be `active` (a frozen tenant is read-only, §11, and ci-ingest writes); a connector whose source instance names another tenant (`tenant_hint`) is refused as not registered. CO `TenantId` values in a batch are resolved only within that tenant's routing keys (§6); a row for another institution is quarantined, never routed. - **Batch.** JSON, gzip-compressed (`Content-Encoding: gzip`): `connectorVersion`, `sourceVersion` (§5.4), `runId` (one per connector run), `asOf`, `database`, `table`, `mode` (`window_reread` or `full_snapshot`), the `window` for a windowed table, `columns`, `part` and `parts` (a table's rows are split so that a batch stays under 4 MiB uncompressed), and `rows` as arrays in column order. Only allowlisted columns and computed values appear (P10). A windowed batch's window ends where the table's read ends, the day after `asOf` plus the table's look-ahead (`feeds.json`); a catch-up run widens only the start. After a run's last table the connector sends a batch with `"runComplete": true` (a JSON boolean) and `rowCounts`, the row count per table, naming every table of the source version (an empty table is sent as one empty part), so ci-ingest knows the run is whole before it applies a `full_snapshot` or closes a window. Dates must lie in MySQL's `DATE` range; the body must be valid UTF-8. - **Idempotency.** The key is (connector, `runId`, `database`, `table`, `part`). ci-ingest stores the batch and its answer's body in the same transaction; a repeat of a stored batch stages nothing twice (see Answers). The run id is compared exactly (run ids differing in case are different runs). A repeat whose content differs from the stored batch gets the stored answer and is logged. - **Answers.** 202 accepted (stored; staging follows) for a batch seen for the first time; 200 for a repeat of a stored batch, with the same body as the first answer, so the connector treats both as delivered; 400 malformed; 401 token refused; 403 connector revoked or not registered; 409 `source_version_unknown` (the feed stops for that source instance, §5.4); 413 too large; 422 a batch that can never be accepted (unknown table, columns outside the allowlist, a window that does not end where the table's read ends, a batch after its run is complete, a `runComplete` that does not match what is stored); 426 a `Connector-Version` missing or no longer supported; 429 and 5xx try again later. - **Delivery from the bank.** The connector's outbox is the durable store: a run is written whole (§5.1), then sent oldest run first, tables in order, parts in order. 2xx marks a part sent; 400, 413 and 422 park the run and raise an alarm (they need a new connector or configuration, not a retry); 401, 403, 409, 426, 429, 5xx, any other answer and timeouts stop the cycle and retry with backoff from 30 seconds to 15 minutes with jitter, the run staying queued (409 and 426 also raise an alarm). Every call has a deadline for the whole exchange, body included. Progress is kept per part, so a restarted connector resumes where it stopped. A run is removed from the outbox only after its `runComplete` batch is accepted. - **Gaps.** While the bank is cut off from the gateway the connector keeps reading on schedule and its runs wait in the outbox, each covering its own window, so nothing is lost as long as the connector runs. When the connector itself did not run for longer than the window (host down, credential to CO revoked), rows changed in that span would fall outside the next window. So the connector keeps the `asOf` of its last completed read (recovered from the runs still in its outbox if it stopped before recording it), and a run whose normal window would start after that date (with 7-day windows, a read 7 or more days later) widens its window back to it (a catch-up run, marked `catchUp` with the span in each batch). ci-ingest checks the same from its side: when a run's window does not reach back to the last accepted run's `asOf` for that connector, it accepts the run, marks the uncovered business days incomplete for that source instance (§5.3) and raises an alarm; those days stay incomplete until a catch-up run or a backfill covers them. How far back CO keeps the rows a catch-up needs is part of §16 Q52. - **Backfill requests** (approved with DEC-026; the transport details stay as proposed as the rest of this section). ci-ingest cannot call the bank, so a backfill it needs (§5.2 "Late corrections", §5.3 "Counted at the source") is queued for the connector and returned in the answer to `GET /connector/v1/health`, which the connector calls before each send cycle: table, date range and a request id. The connector answers with a **backfill run**: its own `runId`, `mode` `backfill` and the `backfillRequestId` in each batch, the requested range as the batch `window` (a backfill's window is the request's range, not the read window ending after `asOf`), and a `runComplete` whose `rowCounts` names only the requested table. ci-ingest validates a backfill run against its open request (table and range must match, else 422 `backfill_mismatch`), closes the request when the run completes, and skips the gap check for it. The range is limited to what CO still keeps (§16 Q52). - **Operation at the bank.** The connector sends `Connector-Version` on every call; ci-ingest answers 426 to a version it no longer supports. Packaging, installation, updates and who operates the connector at a bank are not designed yet (§16 Q43). - **Local development.** The harness's ingress stub (§14.3) stands in for the gateway, and the mock token issuer for the identity provider, issuing client-credentials tokens for a registered connector. - **As built in R1** (code repository, `connectors/co-connector`, `services/ci-ingest`): received batches are stored whole in the tenant database (`ingest.connector_run`, `ingest.connector_batch`) and not yet turned into staging rows, so the uncovered days of a gap are recorded on the run and logged but not yet marked incomplete (§5.3), and CO `TenantId` values are not yet resolved; both come with staging (code repository temporary measure TM-08).
````

## 78. 1492375953:cash-intelligence-golden-repo/README.md #0

Score: 1.000

````text
---
id: GR-KIN-CI-README
title: Kinective Cash Intelligence Golden Repository v0.1 (initial draft)
artifact_type: golden-repo-readme
status: draft
content_state: derived
owner_role: Golden Repo Administrator
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-ASTRA-IMPL-001"
  - "SRC-REF-GR-001"
last_updated: 2026-11-03
review_due: TBC
---
This repository is the **initial draft** context package for the Kinective **Cash Intelligence** initiative (Branch Automation). It follows the Astra Golden Repository guideline (`SRC-ASTRA-IMPL-001`) scaffold and is intended for Astra retrieval across BRD, Workflow, Specs, QE and related SDLC generation flows.
**Contains:** everything stated in the Confluence page *Cash Intelligence Requirements* (`SRC-CONF-CIR-001`, page version 30, last modified 2026-10-19). That page provides 84 requirement rows (user story + acceptance criteria) across 13 functional areas, plus a table of 16 default threshold settings.
**Does not contain:**
- The Cash Intelligence prototype (`cash-analytics`) — explicitly excluded from this draft.
- The published Prism packages as the build's UI source: until the DEC-023 switch the frontend builds on the Prism copy vendored in the Crossroads micro-frontend template. (The Prism 2.0 design-system guidance itself is included, see below.)
- Any non-functional requirement target, delivery plan, release or operations content, risk register, success metric or regulatory statement, nor a test strategy beyond how specifications and test cases are verified in the R1 harness (DEC-024) and whom the harness is for (DEC-031). None of these are in the source, so none have been written. The corresponding folders are present but empty (`.gitkeep`). The one exception is `projects/branch-automation-cash-intelligence/05-delivery/`: the delivery model (DEC-012), which sets how requirements, BRDs, backlog and specs relate, and the R1 harness specification (DEC-013, DEC-014), from which the harness is built directly. Neither is a delivery plan.
**Added 2026-11-19 (DEC-017, DEC-018, proposed):** the Prism 2.0 design-system guidance under `global/03-engineering-architecture/prism-*.md`, the build-stage pattern and the screen map (`03-design-architecture/prism-ui-layer-map.md`). **Added 2026-11-20 (DEC-024):** the harness testing guide, the spec Verification and test case templates, and the Test Harness Context Pack (`docs/test-harness-context-pack.md`).
**Added 2026-11-03 (DEC-006), approved 2026-11-05 as the R1 design baseline:** the Cash Intelligence architecture — technology and platform, data model, integrations, identity and access, tenancy, deployment and scaling, and the data lineage register — under `products/cash-intelligence/architecture/`, `data/` and `integrations/`, plus the Crossroads Foundation rules every ABS follows under `global/03-engineering-architecture/`. Start at `products/cash-intelligence/architecture/architecture-overview.md`; the selection guide is `docs/architecture-context-pack.md`.
Nothing in this repository has been invented. Architecture content is *approved-design*: authored by the Cash Intelligence architecture owner, traced to the registered sources, and approved by that owner as the R1 design baseline. How requirements, BRDs, backlog and specs relate is in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md` (DEC-012, proposed). Where the source is silent, ambiguous or internally inconsistent, the gap is recorded as an open question in `projects/branch-automation-cash-intelligence/02-requirements/assumptions-dependencies-open-questions.md` rather than resolved.
1. `SRC-CONF-CIR-001` — Confluence *Cash Intelligence Requirements*: the only authoritative Kinective product/business source in this draft.
2. `SRC-ASTRA-IMPL-001` — Astra Golden Repository Guideline: governs repository organisation and Astra usage, not Cash Intelligence facts.
3. `SRC-REF-GR-001` — Northline Grocers reference Golden Repo: structural pattern reference only. No Northline facts, requirements, systems, risks or controls have been transferred.
4. `SRC-XR-TDD-001` — Crossroads Foundation TDD v0.5: authoritative for Crossroads platform rules only.
5. `SRC-JIRA-BAP-001`, `SRC-CONF-PRD-001` — Jira R1 stories and the PRD: secondary product sources; `SRC-CONF-CIR-001` wins where they differ.
6. `SRC-CI-RES-001` — the architecture research and verification notes, held outside this repository by the architecture owner.
- Code: `cash-intelligence-code-repo` (https://gitlab.com/kinective.io/internal/abs/cash-intelligence/cash-intelligence-code-repo) — services, CO connector, frontend, Flyway migrations, `deploy/` and the local development environment (DEC-011; layout in `products/cash-intelligence/architecture/repositories-and-local-development.md`). Canonical requirements, architecture and decisions stay in this repository.
- **Source-backed** — explicitly stated in a registered authoritative source, within that source's scope (`SRC-CONF-CIR-001` for the initiative; see `docs/source-authority-and-provenance.md`).
- **Derived** — a conservative reorganisation of source-backed content (e.g. a glossary, a route list) that adds no new requirement.
- **Proposed** — a recommendation that needs owner approval; used for the delivery model (DEC-012).
- **Approved design** — authored and approved by an owner role; the design baseline generated output follows. Used for the architecture content.
- **Open Question** — information missing or inconsistent in the source; must be resolved by an accountable Kinective stakeholder.
No *Assumption* content has been written beyond the minimal planning assumptions listed in the open-questions file.
- `global/` — reusable Golden Repo operating guidance drawn from the Astra guideline, and the Crossroads Foundation obligations for any ABS. No customer facts.
- `products/cash-intelligence/` — reusable product context: what the product is, its pages, its domain model, and the approved architecture (`architecture/`, `data/`, `integrations/`).
- `projects/branch-automation-cash-intelligence/` — the requirement baseline, business rules, personas, glossary, data dictionary, open questions, source records and decision log.
- `shared/` — templates, controlled vocabularies and the metadata convention.
- `docs/` — provenance, selection guidance and the file inventory. Do not select these as business context.
Folder names, manifests, YAML front matter and `astra.yaml` are organisational conventions. Astra consumes selected and vectorised file content and paths; it does not execute this governance schema (`SRC-ASTRA-IMPL-001` §14). Project administrators must explicitly select and vectorise the intended files.
Each file's front matter gives its status. The requirement and business files are `draft` with owner role `TBC`, because the source names none and the page owner has not confirmed version 30 as the baseline (DEP-004); the architecture, the harness files and the testing guide are approved by the architecture owner (DEC-006, DEC-014, DEC-024); the delivery model and several decisions are still proposed (see the decision log). Approval by the architecture owner is a design approval, not a legal one: the architecture files marked "Legal review required" have not yet been reviewed by Kinective's Legal team (DEP-010), and neither they nor any legal, compliance or regulatory content added later may be relied upon until that review is done.
````

## 79. 1492375953:cash-intelligence-golden-repo/cash-intelligence/architecture/api-contract.md #0

Score: 1.000

````text
---
id: ARC-KIN-CI-110
title: Cash Intelligence architecture — 2b. ci-service API contract
artifact_type: architecture
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-XR-TDD-001"
  - "SRC-CI-RES-001"
last_updated: 2026-11-17
review_due: TBC
---
> **Approved (DEC-016, 2026-11-20).** Part of the approved design baseline.
The CI micro-frontend talks to one backend: ci-service's `api` unit, the BFF (§2a, §11). The contract between them is
written first, in `products/cash-intelligence/architecture/ci-service-api.openapi.yaml` (OpenAPI 3.2) in the golden
repository, so that the frontend can build against a mock generated from it and ci-service can implement against the
same file. It follows this design (GOV-CI-004): a change to the contract is made in that file first, then in code.
Every operation names the CI roles that may call it (`x-ci-roles`), the `REQ-CI-*` rows it serves
(`x-ci-requirements`) and the sections and tables it reads or writes (`x-ci-reads`).
**What does not depend on the KBOP shell.** The endpoints, request and response shapes, authorization and scope, paging,
exports and live updates follow from this design and the requirements, and are fixed now. What depends on the shell
or on Crossroads is kept to four seams (below), each tied to an open question, so their answers change the base URL
and the session hand-off, not the endpoints. How the micro-frontend is loaded into the shell (module federation,
shared dependencies, manifest, routes; ADR-028) is the frontend build's concern, not this contract's.
**Conventions**
| Topic | Rule |
|---|---|
| Base path | `{baseUrl}/api/v1`. The base URL is a deployment setting (seam 1). A breaking change gets `/v2`; additions stay in `v1`. The same unit serves the micro-frontend's bundle under `/mfe/ci/` (§2a); with the template's server library the API sits under that path, so `{baseUrl}` ends in `/mfe/ci` (`/mfe/ci/api/v1`, DEC-021) |
| Scope | Never a client parameter. ci-service binds the session's `user_id` to the scope views on every read (§11). A device or location outside the caller's scope answers 404, exactly like one that does not exist; lists simply omit it |
| Roles | Per operation (`x-ci-roles`); any other role gets 403. Service Providers reach only TCR Device Health and TCR Usage Health (REQ-CI-ROLE-003), plus the session, locations, catalogues, export jobs and events. Settings, rules and serviced models are Admin only. User administration is Admin, or a KBOP `FIUser_UserAdmin` of the same FI through the bootstrap rule for roles and location access only (§11) |
| Tenant | FI users: from the token; an FI user who sends `CI-Tenant` is refused with 403 `tenant_not_granted`, never redirected. Partner users: the `CI-Tenant` header carries the tenant chosen from `GET /session/tenants` (one per session, §16 Q22); it selects among the partner's granted tenants and never widens them. Staff: none (§16 Q26). A frozen tenant is read-only: writes answer 403 `tenant_read_only` |
| Drill-down and filters | `level` (`region`, `branch` — branches and sites — or `device`) with `locationId`, the parent of the current level (absent = all regions in scope); `deviceType` (`both`, `atm`, `tcr`; coin dispensers always roll into their linked TCR); `q`, a case-insensitive name filter |
| Periods | `from` and `to`, inclusive business dates (`YYYY-MM-DD`, the branch's local business day, §15). Presets and default periods are the page's |
| Values | Money is a decimal string in USD with up to 4 decimals (`DECIMAL(19,4)`); the page formats it. Counts are integers. Instants are UTC RFC 3339 |
| Freshness and configuration | Current values carry `asOf` with its `basis` (`live`, or `last_eod` for ATMs, §4). Figures computed from settings carry the `configVersion` they used (§10.1) |
| Lists | Keyset paging: `cursor` (opaque, from the previous `nextCursor`) and `limit` (default 50, at most 500). `sort` names a field, `-field` for descending; each operation lists its fields and default |
| Writes | Every write takes an `Idempotency-Key` header (a UUID), stored as `request_key`; a retry with the same key writes once and returns the first result. The replay lookup runs after the session, role and scope checks (a caller who has lost access never gets a stored result) and before the configuration-version check, so a keyed retry of a write that succeeded is never answered 409. Settings and rule edits also carry `baseVersion` and answer 409 `config_version_conflict` when another edit activated first |
| Crossroads Contract 17 | Every string field carries `x-pii` (`true` for personal data: names, emails, phone, technician name, notes, file names). `institutionId` is not an operation parameter: the institution comes from the token, or for a partner user from `CI-Tenant` (§16 Q64) |
| Errors | RFC 9457 problem details (`application/problem+json`) with a stable `code` and the request's `correlationId`. 400 a malformed parameter (`invalid_<parameter>`, for example `invalid_device_type`); 401 invalid session or token; 403 role not permitted for the operation (`role_not_permitted`), no CI role (`no_ci_role`), a tenant not granted (`tenant_not_granted`) or read-only tenant; 404 not found or out of scope; 409 exclusive assignment held (`exclusive_assignment`, naming the holder), stale configuration, tenant selection required; 422 a value outside its published range, a period past the forecast horizon, a branch without forecasts. Exception: a 401 for a token the template's server library refuses (signature, issuer, audience, expiry) and the library's own 403 and 404 come with no body, before CI's code runs (DEC-021; code repository temporary measure TM-03, until the library returns problem details or this row allows bare codes) |
| Exports | `text/csv`, streamed in primary-key order with denominations pivoted and coin merged in the API (§15 rule 4); every export is logged by `audit_log_export` with its scope and period; staff free text is never exported (§13.1). The server names the file (Content-Disposition); the names are open (OQ-001). An export too large to stream answers 202 and runs as a background job under the user's scope (`GET /exports/{id}`, then a short-lived link); file retention needs Legal review |
| Dashboard | One request per widget, run in parallel (§15 rule 3) |
| Live updates | `GET /events`, server-sent events. After a feed run, service record or configuration change, sessions whose scope contains a touched device get an event with no data, and the page re-reads through its endpoints (§4, §14.2). Filtering events by scope is access control: Legal review with §11 |
**Endpoints**
| Page | Endpoints | Roles | Requirements |
|---|---|---|---|
| Session and reference | `GET /session`, `GET /session/tenants`, `GET /locations`, `GET /catalog/{catalog}` | all | ROLE-001…003 |
| Dashboard | `GET /dashboard/widgets/{widget}` (seven widgets) | admin, user | DASH-001…009 |
| Current Device Inventory | `GET /inventory/summary`, `/inventory/items`, `/inventory/denominations` | admin, user | CDI-001…007 |
| Historic EOD Inventory | `GET /eod/trend`, `/eod/denominations`, `/eod/export?format=csv\|audit-report` | admin, user | HEOD-001…008 |
| ATM Cash Replenish History | `GET /replenish-history/summary`, `/chart`, `/flagged` | admin, user | ARH-001…008 |
| ATM Usage | `GET /atm-usage/heatmap`, `/trend` (with `date`: one day's breakdown), `/rankings`, `/export` | admin, user | AUSE-001…007 |
| Cash Order Management | `GET /cash-orders/summary`, `/cash-orders/levels/{panel}`; `POST /cash-orders/recommendations`, `/recommendations/export` | admin, user | COM-001…008 |
| Overstock Analysis | `GET /overstock/summary` (with the two rates), `/chart`, `/flagged` | admin, user | OSA-001…005 |
| Branch Cash Positioning | `GET /branch-positioning/summary`, `/branches`, `/branches/{locationId}` | admin, user | BCP-001…006 |
| TCR Device Health | `GET /tcr-health/summary`, `/tcr-health/flagged?tab=`; `POST /devices/{deviceId}/service-records`, `/service-records/{id}/attachments` | admin, user, service provider | TDH-001…005 |
| TCR Usage Health | `GET /tcr-usage/quadrants`, `/tcr-usage/devices?quadrant=`, `/devices/{deviceId}/errors`, `/tcr-usage/export?report=transactions\|usage` | admin, user, service provider | TUH-001…006 |
| Settings | `GET`/`PUT /settings`, `POST /settings/preview`; `GET`/`POST /rules`, `GET`/`PUT`/`DELETE /rules/{ruleId}`, `PUT /rules/{ruleId}/assignments`, `PUT /rules/{ruleId}/default` | admin | SET-001…009 |
| User administration | `GET /users`, `PUT /users/{userId}/access`; `GET`/`PUT /service-providers/{providerId}/models` | admin (users: also the bootstrap user admin) | ROLE-001, -002, -004 |
| Profile | `GET /profile` (by the session's KBOP user id, not by email) | admin, user | PROF-001 |
| Exports and events | `GET /exports/{exportId}`, `GET /events` | all | — |
The behaviour behind each endpoint is the design's: the order recommendation is computed on request and not stored
(§9.3, §16 Q12) while the entered vault totals are stored through `ops_add_vault_entry` (§10.4); ATM Usage ranks by
transaction count where the tenant's EJ counts exist and by amount otherwise, and says which (`rankedBy`, §16 Q4); a
service record clears the open flags of its type (§10.3, §16 Q24); settings are previewed and activated through the
Platform Config Service with the acting user as actor (§10.1, §11). Where the requirements leave a point open, the
contract carries the question and does not answer it: whether the inventory summary cards follow the Device Type filter
(OQ-016; the response echoes the filters it applied), ATM acceptor fill (§16 Q16; `daysUntilFull` stays null for
ATMs), the overstock look-back (§16 Q40), most settings ranges (§16 Q47; `maximum` is null where open), attachment DOC
and size limit (§16 Q59), and where the settings preview runs (§16 Q35).
**Seams**
| # | Seam | Depends on | In the contract |
|---|---|---|---|
| 1 | How the browser reaches ci-service, and its base URL | §16 Q48 | `baseUrl` server variable; no host in any path |
| 2 | How the session is carried | **Decided** by the Crossroads micro-frontend template (SRC-XR-MFE-001; DEC-021): no server-side session; every call sends the shell's Auth0 access token as `Authorization: Bearer`, validated by §11 steps 1–5. Its audience is §16 Q48 | `kbopBearer` only. EventSource cannot send request headers, so the page reads `/events` with fetch (the template's `useEventStream`) |
| 3 | Cross-origin requests | Same as seam 1 | Left to the route decision; same-origin through the shell needs no CORS. Bearer tokens involve no cookies |
| 4 | Claims-based roles and scope (Crossroads Contract 16) | §16 Q1, §12 | None: scope is server-side, so moving its source from CI's tables to claims changes no endpoint |
**Not in this contract:** the KBOP App Launcher widget's browser token for `https://kbop-api` (§16 Q33), the
micro-frontend's loading contract with the shell, the ingestion path from the CO connector through the Ingress Gateway
(§5), the Platform Config Service and Crossroads isolation-test interfaces (§10.1, §11), and health and readiness
probes, which are deployment concerns (§14.2).
````

## 80. 1492375953:cash-intelligence-golden-repo/global/08-approved-patterns-templates/retrieval-friendly-content-pattern.md #0

Score: 1.000

````text
---
id: GR-PAT-001
title: Retrieval-Friendly Content Pattern
artifact_type: content-pattern
status: draft
content_state: derived
owner_role: Golden Repo Administrator
source_of_truth: golden-repo
source_refs:
  - "SRC-ASTRA-IMPL-001 §6-7"
last_updated: 2026-10-28
review_due: TBC
---
- One topic per file; prefer focused documents over large mixed-purpose ones.
- Open with the source reference and content state so a retrieved chunk is self-describing.
- Write explicit requirements, rules, examples and exceptions; do not rely on folder names to carry meaning.
- Use stable IDs for requirements, rules, open questions and decisions.
- Supported formats: `.md`, `.txt`, `.yaml`/`.yml`, `.pdf`, `.docx`; files ≤ 5 MB; no images or binaries as retrievable guidance.
- Keep filenames and paths descriptive; Astra uses paths for selection, warnings and attribution.
````

## 81. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/00-governance/source-intake-status.md #0

Score: 1.000

````text
---
id: GOV-KIN-CI-002
title: Source Intake Status
artifact_type: intake-register
status: draft
content_state: derived
owner_role: Golden Repo Administrator
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
last_updated: 2026-11-03
review_due: TBC
---
| Source | Status in this draft | Instruction / reason |
|---|---|---|
| Confluence *Cash Intelligence Requirements* (`SRC-CONF-CIR-001`) | **Ingested** — v30, 2026-10-19 | Only product source received |
| Cash Intelligence prototype `cash-analytics` (`SRC-PROTO-001`) | **Excluded** | "Let's not consider this for Golden Repo for now" |
| Prism 2.0 design system (`SRC-PRISM-UI-001`) | **Ingested** — release 3.0.0, 2026-11-19 (DEC-017, proposed) | UI layer guidance for specs and builds; the build uses the template's vendored copy until the DEC-023 switch |
| Crossroads Foundation TDD v0.5 (`SRC-XR-TDD-001`) | **Ingested** — commit 8c55357, 2026-10-29 | Platform rules for the architecture (DEC-007) |
| Jira R1 stories (`SRC-JIRA-BAP-001`) | **Cited** | Story keys in the architecture; Confluence wins (DEC-007) |
| Cash Intelligence PRD v0.1 (`SRC-CONF-PRD-001`) | **Cited** | Section references in the architecture (DEC-007) |
| Architecture research notes (`SRC-CI-RES-001`) | **Cited, held outside this repo** | Evidence behind the architecture (DEC-007) |
When a held source is admitted, register it in `08-evidence-decisions/source-index.md`, add a decision-log entry, and re-vectorise affected files.
````

## 82. 1492375953:cash-intelligence-golden-repo/cash-intelligence/data/cash-facts.md #0

Score: 1.000

````text
---
id: DATA-KIN-CI-004
title: Cash Intelligence architecture — 7. Cash facts
artifact_type: data-architecture
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-JIRA-BAP-001"
last_updated: 2026-11-22
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
```sql
cash.device_inventory_current      (tenant_id, device_id PK,
                                    as_of DATETIME(3), source_system, source_version VARCHAR(64),
                                    basis VARCHAR(12),                -- live | last_eod
                                    total_amount DECIMAL(19,4),
                                    valid_from, valid_to)             -- versioned (history table)
cash.device_inventory_current_line (tenant_id, device_id, bin_role, denomination_id,
                                    note_count INT, face_value DECIMAL(9,2),
                                    amount GENERATED ALWAYS AS (note_count * face_value) STORED,
                                    capacity_count INT NULL,
                                    amount_residual DECIMAL(19,4) NULL, -- CO Amount tenants only (P4)
                                    derivation VARCHAR(16),           -- source | nearest_order | current_profile
                                    PRIMARY KEY (tenant_id, device_id, bin_role, denomination_id),
                                    valid_from, valid_to)
```

- **TCR**: which Link table is "current" follows iQ's code, in this order: (1) if only one table has inventory XML for
  the device, it wins; (2) model aliases `LgLta350`, `HyosungMS400A` and `HyosungMS500` use `cfm_live_inventory`; (3) if exactly one table is
  non-empty, it wins; (4) `cfm_live_inventory` when the `cfm_lookup_value` entry `NormAsPrimaryWS` is set (synced to
  iQ; the device column is not) or the device is a dispenser, else
  `cfm_live_device_inventory`. A change to either table re-evaluates the rule. `cfm_live_device_inventory` refreshes
  only on device checks and can lag.
- **ATM**: CO has no intraday inventory. ATM current = the last approved EOD (`basis = 'last_eod'`), and the UI shows
  its date. Counts follow the tenant's `Cash_Mode` (§5.2).
- **ATM acceptor notes** (BAP-69) have **no source**: CO records no deposit-bin removal (`HnD_Amount` is a positional
  "recover" amount on the dispense hoppers). No deposit line is written for ATMs, and ATM days-until-full is not
  computed unless a real source is found (§16 Q16).
- **Dispensable inventory** (Cash Order Management "Current Inventory" and days-until-empty) = lines with
  `bin_role IN ('dispense', 'recycle')`; deposit and reject bins are excluded.
```sql
cash.inventory_snapshot      (tenant_id, device_id, business_date DATE,
                              snapshot_kind VARCHAR(8),               -- eod | sod   (one row per kind per day)
                              captured_at DATETIME(3),
                              source_system, source_instance_id, source_pk VARCHAR(64),
                              derivation VARCHAR(16),                 -- source | source_backfill | prior_eod
                                                                      -- | journal_replay | current_profile
                              total_amount DECIMAL(19,4),
                              PRIMARY KEY (tenant_id, device_id, business_date, snapshot_kind))
cash.inventory_snapshot_line (tenant_id, device_id, business_date, snapshot_kind,
                              bin_role, denomination_id, note_count INT,
                              face_value DECIMAL(9,2), amount GENERATED ALWAYS AS (note_count * face_value) STORED,
                              amount_residual DECIMAL(19,4) NULL,     -- CO Amount tenants only (P4)
                              PRIMARY KEY (tenant_id, device_id, business_date, snapshot_kind, bin_role, denomination_id))
```

Both tables use the natural key (no surrogate id) so they can be partitioned by `business_date` (§15). Intraday states
live in the current-inventory history tables, not here.

- **TCR EOD** for business date *d* = the **latest** `cfm_start_inventory` row whose branch-local time is at or after
  the cutoff on *d* and before the cutoff on *d+1* (setting `eod_cutoff_local_time`, default **09:00, exclusive**: a
  row stamped before 09:00 local belongs to the previous business day). This reproduces iQ's rule (local hour ≤ 8 →
  previous day). iQ falls back to US/Mountain for a branch with no zone; CI quarantines instead (`no_branch_tz`).
  `cfm_start_inventory` keeps many rows per device (auto balance, manual balance, backfill), so the EOD is chosen,
  not overwritten.
- **Re-dated source rows.** Link's backfill re-dates the device's latest start-inventory row in place, once per missing
  day, so the genuine EOD of the old date disappears from the source. CI **never deletes or re-derives a captured
  snapshot because its source row was re-dated**: it keeps the old snapshot, adds the new date, and marks the new
  snapshot `source_backfill`. Link writes no marker; the observable signal is an in-place change of `rec_timestamp` on a
  start-inventory `id` CI has already staged (iQ resends the same id with the new time). The snapshot captured under the old time is kept, and the date the row moves to is `source_backfill`. Link's
  backfill also replaces the row's XML with the last journal's cassettes, so a backfilled EOD can carry a later day's
  state (§5.3 explains the resulting breaks). Rows from historical repair scripts are treated the same way. Backfill rows may collapse all denominations into one cassette; counts per denomination
  survive.
- **ATM EOD** = approved `DailyCashBalanceDetails.Hn_PrvDayEnd` (amounts or counts per `Cash_Mode`, §5.2), unpivoted
  through the bin profile valid on that date, dated by CO's offset rule. Whether `PrvDayEnd` on a row dated *LoadDate* is the EOD of *LoadDate* or of
  *LoadDate − 1* is unconfirmed (§16 Q17); the mapping is one setting so it can be corrected without reprocessing logic.
- **SOD** for *d* = EOD of *d−1* (`prior_eod`) unless a source supplies one.
- **Backfill at onboarding**: retained `cfm_start_inventory` rows, read from iQ's Mongo copy
  `s4_sync_cfm_start_inventory` (same rows, same selection rule); CO balance history (with the hopper caveat above).
  About 1% of device-days have several start-inventory rows in the iQ test data, so the selection rule always applies.
```sql
cash.device_daily_activity       (tenant_id, device_id, business_date,       -- PK; clustered
                                  dispensed_amount, deposited_amount,         -- customer category only
                                  loaded_amount, removed_amount,              -- load / remove categories
                                  correction_amount NULL,                     -- excluded from usage, kept for audit
                                  dispense_txn_count, deposit_txn_count, txn_count INT NULL,
                                  txn_count_source VARCHAR(12),               -- link_journal | ej | none
                                  txn_count_left, txn_count_right, txn_count_access INT NULL,   -- TCR only
                                  notes_moved BIGINT NULL,                    -- Σ cfm_journal.notesio (TCR)
                                  sod_amount, eod_amount DECIMAL(19,4) NULL,  -- copied from snapshots
                                  open_minutes INT NULL, downtime_minutes INT NULL,   -- NULL when branch hours unknown
                                  error_count_total, error_count_sev1, error_count_sev2, error_count_sev3 INT,
                                  is_complete BOOLEAN,                        -- CI rule, below
                                  derivation VARCHAR(16) NULL,                -- NULL | nearest_order | current_profile (CO backfill)
                                  flow_missing_reason VARCHAR(12) NULL,       -- ATM: pending | rejected | quarantined | no_row
                                  deposited_unvalued_count INT NULL,          -- CO Bill_Count: notes on hoppers with no denomination
                                  recomputed_at DATETIME(3))
cash.device_daily_activity_denom (tenant_id, device_id, business_date, denomination_id,   -- PK
                                  dispensed_count, deposited_count, loaded_count, removed_count INT NULL,
                                  face_value DECIMAL(9,2) NULL,
                                  deposited_unsorted_amount DECIMAL(19,4) NULL,   -- 'Unsorted' row only
                                  amount_residual DECIMAL(19,4) NULL,         -- CO Amount tenants: Σ |residual| over measures
                                  dispensed_amount GENERATED ALWAYS AS (dispensed_count * face_value) STORED,
                                  deposited_amount GENERATED ALWAYS AS
                                    (COALESCE(deposited_count * face_value, deposited_unsorted_amount)) STORED)
```

- **TCR** amounts come from the cassette XML per journal row, summed by `activity_map` category (§5.1). DpsitAccept
  is excluded (it duplicates the deposit). UndoDpsit nets against deposits, not a dispense (iQ files it as a
  dispense). Load/unload is replenishment, not usage.
- **TCR transaction count** = distinct `transaction_id` over **customer** rows only. **Side usage**:
  `remoteTransactionId` present ⇒ access, else `side` 0/1 ⇒ left/right (assumption, §16 Q8).
- **ATM amounts** come from approved `DailyCashPositionsDetails` (dispensed and deposited per hopper per day; amounts
  or counts per `Cash_Mode`, §5.2). Deposits on a hopper with no denomination in the bin profile (a deposit-only
  acceptor) cannot be attributed to a denomination: they are stored on the **Unsorted** row
  (`deposited_unsorted_amount`, counts NULL), exported as an "Unsorted" denomination row, and the export metadata says
  so. In a `Bill_Count` tenant such a deposit is a note count with no face value, so it has no amount: it is kept in
  `device_daily_activity.deposited_unvalued_count`, deposits are shown as "$x + n notes of unknown value", and
  nothing is dropped (§16 Q31).
- **ATM transaction counts** come from the EJ parser's `EJ_TRANSACTIONS` (live, `_HISTORY` and `_ARCHIVE`), staged
  one allowlisted row per transaction (§5.2) and counted per device-day through the instance's
  `ingest.ej_txn_type_map`; successful dispense and deposit transactions only, check deposits excluded, dated by
  `TransactionTimeLocal`. Card, PAN, account, check and EMV columns are never selected (§13). Where no EJ feed exists,
  `txn_count` is NULL and `txn_count_source = 'none'`; usage pages **exclude** such devices instead of ranking them as
  least used.
- `error_count_total` includes severity 0 (unknown), so error totals are not lost.
- **`is_complete`** is a CI rule, since no source signals "all rows landed": 1 when no reconciliation break is open for
  the device-day, **no quarantined row of the device-day is unresolved** (§5.3), **and** every feed serving
  the device has read its source up to the end of the business day, taken in
  the branch's zone, plus that feed's expected lag: the lowest `feed_checkpoint.source_watermark_at` (UTC) over the
  feed's partitions, and over the tenant's parked row if any, is past that point. `last_version` (an offset) is not
  compared.
- **ATM days with no approved position.** When a day's only `DailyCashPositionsDetails` row is pending, rejected or
  quarantined, or there is none, the dispensed and deposited columns are **NULL**, not 0, and `flow_missing_reason`
  says why (decision G). A pending row that is approved later fills the day. Such days are `is_complete = 0`.
- **Incomplete days.** Device-days with `is_complete = 0` are excluded from overstock statistics and branch
  positioning and counted separately ("n days incomplete"). Trend charts mark days where `reporting_device_count < device_count` (§7.3a).
```sql
cash.location_daily_activity (tenant_id, location_id, business_date,
                              device_family VARCHAR(8),               -- atm | tcr | coin
                              linked BOOLEAN NOT NULL DEFAULT 1,      -- coin rows: 0 = unlinked coin
                              device_count, reporting_device_count, incomplete_device_count INT,
                              dispensed_amount, deposited_amount, loaded_amount, removed_amount,
                              sod_amount, eod_amount DECIMAL(19,4),
                              txn_count, dispense_txn_count, deposit_txn_count INT NULL, txn_reporting_device_count INT,
                              downtime_minutes, open_minutes, error_count_total INT,
                              recomputed_at DATETIME(3),
                              PRIMARY KEY (tenant_id, location_id, business_date, device_family, linked))
cash.location_daily_denom    (tenant_id, location_id, business_date, device_family, linked, denomination_id,   -- PK
                              eod_count, dispensed_count, deposited_count BIGINT)
```

Branch-level (and site-level) sums of the device facts. Each device-day is attributed to the device's location **as
of that `business_date`** (versioned `ref.device.location_id`); a device move or a coin-link change re-queues the
rollup recompute for the affected history. Rollup rows are rewritten once per feed run for the touched (location, day)
pairs, not once per device-day, to avoid write contention on branch rows. A rollup writer first locks the touched
`ref.location` rows in ascending `location_id` order, so two writers of one branch-day (a feed run and a queued rollup)
serialise instead of losing an update. Region and enterprise totals sum branch rows
(≤ a few hundred per day). Coin is kept as its **own `device_family = 'coin'` rows** (`linked = 0` for unlinked coin):
"(+ coins)" pages add `coin` to `tcr`; coin-excluding pages never add it.

**Which pages may read the rollups:** Dashboard EOD trend, Historic EOD chart at region and branch level (`tcr` +
`coin`, `atm`), ATM Usage map and line chart (`atm`, including the date dialog's deposit/dispense split). **Never:**
Overstock Analysis and Branch Cash Positioning (coin and scheduled-device exclusions need device facts), device-level
tables and exports, and any Service Provider session (rollups mix families and models; §11). Every rollup row is
reconciled against the sum of its device rows nightly (§5.3).

**Device roll-up view.** `cash.v_device_rollup` is the single place where coin merges into a TCR, for current
inventory, snapshots and daily facts:

- one `row_kind = 'device'` row per listed device (TCR, TCD, ATM) and date: the device's own facts plus those of every
  coin device linked to it **on that date** (`ref.device_link` with `effective_from <= day < effective_to`, open-ended
  when `effective_to` is NULL; for current inventory, the link active now);
- one `row_kind = 'unlinked_coin'` row per branch and date: the sum of coin devices with no link on that date, carrying
  the data-quality flag.

The nightly reconciliation checks parity: per branch and day, Σ `v_device_rollup` (both kinds) = Σ location rollup
(`tcr` + `coin` + `atm`).
```sql
cash.cash_order        (cash_order_id BIGINT PK, tenant_id, device_id,
                        source_system, source_instance_id,
                        source_order_ref VARCHAR(64), source_detail_ref VARCHAR(64),  -- CashOrderId, CashOrderDetailsId
                        planned_load_date DATE,                       -- DATE(CashRefillDate + INTERVAL TermOffset MINUTE)
                        created_at_source DATETIME(3) NULL,
                        position_type VARCHAR(8),                     -- refill | withdraw
                        status VARCHAR(24),                           -- order-level Status/SubStatus, refined per device by TermStatus:
                                                                      -- unapproved | approved | dispatched | pending_replenishment
                                                                      -- | in_transit | partially_replenished | replenished
                                                                      -- | vault_report_uploaded | rejected | revised
                        source_status VARCHAR(48),                    -- order-level Status/SubStatus
                        source_run_type VARCHAR(12) NULL,             -- scheduled | unscheduled (CO RunType)
                        is_emergency BOOLEAN NULL,                    -- captured on first sight; NULL if the request was gone
                        ordered_amount DECIMAL(19,4),
                        cost_amount DECIMAL(19,4) NULL,               -- CO contract tariff ExecutionRunCost (D)
                        parent_cash_order_id BIGINT NULL,             -- CO revisions (0 → NULL)
                        is_full_replenishment BOOLEAN NULL,               -- CO ≥ 1.6 only
                        UNIQUE (source_instance_id, source_detail_ref))
cash.cash_order_line   (cash_order_id, denomination_id, ordered_count INT, forecast_amount DECIMAL(19,4) NULL,
                        amount_residual DECIMAL(19,4) NULL,           -- CO Amount tenants only (P4)
                        PRIMARY KEY (cash_order_id, denomination_id))
cash.replenishment     (replenishment_id BIGINT PK, tenant_id, device_id, business_date,
                        occurred_at DATETIME(3) NULL,              -- TCR only; CO loads are daily
                        source_system, source_instance_id, source_pk VARCHAR(128),
                        replenishment_type VARCHAR(8) NULL,           -- add_on | swap | empty | unload
                        cash_order_id BIGINT NULL,
                        match_method VARCHAR(12) NULL,                -- source_fk | none
                        loaded_amount, removed_amount DECIMAL(19,4),
                        UNIQUE (source_instance_id, source_pk))
cash.replenishment_line(replenishment_id, denomination_id, loaded_count, removed_count,
                        amount_residual DECIMAL(19,4) NULL,           -- CO Amount tenants: Σ |residual| over measures
                        PRIMARY KEY (replenishment_id, denomination_id))
```

Views (all replenish-history queries go through them):

- `cash.v_cash_order_effective` — refill orders only, excluding `rejected` and every order that has been superseded
  by a revision (keeps the latest in each `parent_cash_order_id` chain).
- `cash.v_cash_order_classified` — adds `ci_schedule_class`, **computed at query time** from the device's **current**
  exclusive schedule rule, as the requirement states (BAP-44): scheduled if the schedule is daily or the order's
  weekday is one of the schedule's days; else unscheduled; no schedule ⇒ unscheduled. Editing a schedule
  reclassifies history on the next page load. (An anchor-date rule is an alternative for Product to consider, §16 Q6.) This
  **deliberately differs** from `cfg.schedule_calendar` (§10.2), which also applies frequency and anchor: a biweekly
  off-week order counts as scheduled here although the calendar has no occurrence that week.
- The **planned series** on the replenished-vs-ordered chart (BAP-40) is the configured schedule order value from
  `cfg.rule_replenish_schedule_line` on the dates in `cfg.schedule_calendar`, per the requirement — not CO order
  amounts.
- **Planned load date**: CO stores `CashRefillDate` in UTC, shifted by the first terminal's `TermOffset`, so
  `planned_load_date = DATE(CashRefillDate + INTERVAL TermOffset MINUTE)`.
- **Unscheduled cost** (BAP-39) uses the setting `unscheduled_order_cost`. `cost_amount` is derived from CO's contract
  tariff (`ContractRulesDetails.ExecutionRunCost` for the order's contract rule and run type, as CO's own cost report
  does) and kept for reconciliation; `ContractCashOrderMap.RunCost` is always 0 and is not used.
- **Loads**: CO manual loads link to an order by `CashOrderId` (`source_fk`); EJ auto-loads link by the stored
  `DailyCashLoadDetails_Auto.CashOrderId` (`source_fk`; 0 → NULL and `none`, which is common because dispatched orders
  lose the SubStatus CO filters on). TCR loads and empties come from Link load/remove activities, with no order behind
  them.
- ATM orders exist only for tenants that run CO; elsewhere these tables are empty.
````

## 83. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-settings.md #0

Score: 1.000

````text
---
id: REQ-CI-SET
title: Requirements — Settings
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Settings"
last_updated: 2026-10-28
review_due: TBC
---
**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *Settings*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.
**User story:** As an admin, I can set the downtime threshold so that TCR downtime flagging matches our policy.
**Acceptance criteria:**
1. A slider sets the downtime threshold in minutes, ranging 30 to 4320, in steps of 30.
2. Marks are shown at 30m, 4h, 12h, 24h, 48h, and 72h; the label formats to hours/minutes.
3. The value drives TCR Device Health downtime flagging.
**User story:** As an admin, I can manage preventative maintenance rules and their alerts so that devices are flagged and the right people are notified.
**Acceptance criteria:**
1. The user can add, edit, and delete rules.
2. Each rule has a name, a 'notes moved' number, and assigned devices.
- Recipient emails (entered as chips, validated and de-duplicated; recipients need not be existing users)
   - Alert frequency (Every day, Once a week, Every 2 weeks, Once a month)
   - Alert time (HH:mm, client local time)
4. Rules drive Device Health preventative maintenance flagging and the maintenance alert emails.
**User story:** As an admin, I can manage proactive service rules so that devices with frequent errors are flagged.
**Acceptance criteria:**
1. The user can add, edit, and delete rules.
2. Each rule has a name, a rule type (Severity or Error Code), a severity (Low/Medium/High), a frequency over 7 days (minimum 1), and assigned devices.
3. When the rule type is Error Code, one or more trigger error codes can be selected, grouped by the assigned devices' models.
4. Rules drive Device Health proactive service flagging.
**User story:** As an admin, I can configure overstock thresholds so that overstock flagging matches our policy.
**Acceptance criteria:**
1. A slider sets the dispense-exceeds count, ranging 1 to 30.
2. A currency input sets the average discrepancy threshold.
3. A slider sets the overstock lookback days, ranging 14 to 180.
**User story:** As an admin, I can manage acceptable discrepancy rules so that expected discrepancies are excluded from overstock flagging.
**Acceptance criteria:**
1. The user can add, edit, and delete rules.
2. Each rule has a name, an acceptable dollar amount, and assigned devices.
3. The acceptable amount is subtracted from a device's average discrepancy before overstock flagging.
**User story:** As an admin, I can configure cash order thresholds so that forecasting flags devices appropriately.
**Acceptance criteria:**
1. A slider sets the days-until-empty threshold, ranging 1 to 10 (Branch Cash Level Status).
2. A slider sets the bill acceptor days-until-full threshold, ranging 1 to 10.
3. ATM Cash Level Status requires no configuration; ATMs are flagged when projected empty before their next scheduled order.
**User story:** As an admin, I can manage vault minimum rules so that available vault cash is deducted from order recommendations.
**Acceptance criteria:**
1. The user can add, edit, and delete rules.
2. Each rule has a name, a minimum dollar amount, and assigned branches.
3. Vault cash above the minimum is deducted from order recommendations for those branches.
**User story:** As an admin, I can manage ATM replenish schedules so that forecasting knows next-order dates and can flag off-schedule orders.
**Acceptance criteria:**
1. The user can add, edit, and delete schedules.
2. Each schedule has a name, a frequency (Daily/Weekly/Every 2 weeks/Monthly), a scheduled day of week (disabled when Daily), per-denomination note counts with computed values and totals, and assigned ATMs.
3. Schedules drive next-order dates and ATM flagging in Cash Order Management.
**User story:** As an admin, I can configure replenish history thresholds so that off-schedule ordering is flagged and costed.
**Acceptance criteria:**
1. A slider sets the unscheduled order threshold, ranging 0 to 15 (flag ATMs with more than N unscheduled orders).
2. A slider sets the unscheduled order cost, ranging $0 to $1000 in steps of $25.
````

## 84. 1492375953:cash-intelligence-golden-repo/cash-intelligence/data/mysql-implementation-patterns.md #0

Score: 1.000

````text
---
id: DATA-KIN-CI-010
title: Cash Intelligence architecture — 15. MySQL implementation patterns (decision B)
artifact_type: data-architecture
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-CI-RES-001"
last_updated: 2026-11-22
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
| Need | Pattern |
|---|---|
| **Logical areas** | One database per tenant; table-name prefixes `ref_`, `cash_`, `cfg_`, … (`area.table` in this document). `ci_catalog` is its own database |
| **Portability** | MySQL 8.0.36+/8.4 features only, nothing specific to Aurora or HeatWave, so the open hosting choice (§16 Q21) needs no schema change. Schema changes are Flyway migrations (§14.1). The database holds no stored procedures or functions (DEC-028); views and triggers still have a definer, the per-database owner account of the row below (`'<database>__owner'@'%'`, and the catalogue's and the archive's own), never `@localhost`, and setting another DEFINER needs `SET_USER_ID` on 8.0 but `SET_ANY_DEFINER` on 8.4; creating triggers with binary logging on needs `log_bin_trust_function_creators = 1` in the parameter group (RDS/Aurora; verify on HeatWave); history triggers are generated from the table definition and regenerated by every migration that changes a versioned table |
| **Where logic lives** | In the services (DEC-028). Decisions are service code with unit tests. Bulk work (staging, fact recompute, rollups, end-of-day capture) is set-based SQL that the service issues on one connection in a transaction it owns; it is not rewritten row by row. SQL lives only in repository classes; time and configuration are bound as parameters, never read by the SQL (`UTC_TIMESTAMP()` and JSON reads of configuration stay out of statements). The database holds tables, keys, CHECK constraints, generated columns, views, the audit and history triggers, and grants declared table by table per role. Upserts keep MySQL's syntax; there is no dialect layer |
| **Definers and cross-database reads** | Views and triggers have a definer whose rights stop at its database: a locked account per tenant database (`<database>__owner`), one for the catalogue and one for the audit archive. Nothing in one database names another. The tenant's status, Kinective id and legal hold, its partners' grants, its source instances and EJ maps are local copies that ci-ingest writes on every change signal: it reads the catalogue with its catalogue credential and writes the copies with the tenant credential; only the ingest role can write them. An EJ source instance has no routing key in the catalogue (EJ rows route by the CO `TenantId`), so it enters a tenant's copy at onboarding and is then refreshed like the others; a provider grant missing from the catalogue is removed from the copy. Id allocation, the change-signal bump and job leases are statements the service runs with its catalogue credential before or after the tenant transaction, and a job confirms its lease there before it writes; audit archiving and offboarding run as steps of the maintenance job, each with the credential of the database it touches. A partner's grant is removed in the tenant first, so the partner is refused at once, then in the catalogue, which ci-service retries until it succeeds. So the catalogue, the archive and a dedicated tenant can sit on different MySQL instances (§14.1). The definers hold no global privilege. |
| **Tenant on every table** | Every table, including child and detail tables (lines, rule details, attachments, recipients), carries `tenant_id`, and its primary key leads with it — even where a snippet above omits it for brevity: `x_id BIGINT PK` is shorthand for `PRIMARY KEY (tenant_id, x_id)`, and an `AUTO_INCREMENT` id also gets its own index, which InnoDB requires (§14.1 says why, in a database per tenant). Exceptions: the global catalogues (including `ref.model_bin_map`), the tenant database's read-only copies of `ci_catalog` tables (`ingest.source_instance`, `ingest.ej_txn_type_map`; only the instances that route to that tenant, keyed like their masters), the `ci_catalog` tables, `acc.role_mapping` (`tenant_id` NULL = every tenant) and staging, keyed by source keys with `tenant_id` stamped at routing (§5.2) |
| **Timestamps** | `DATETIME(3)` holding **UTC** by convention (not `TIMESTAMP`, which ends in 2038). Session `time_zone = '+00:00'`. Branch-local conversion is done in one place, the services' java.time code with the JVM's tz database (business dates at ingestion, alert due times), never `CONVERT_TZ`, so two tz databases cannot drift apart. Pages that show local times convert in the service |
| **Versioning** (marked "versioned" above) | A `<table>_hist` copy with `valid_from`/`valid_to`, written by `AFTER UPDATE` and `AFTER DELETE` triggers; current rows carry `valid_from`. "As of" queries union current and history. History tables are partitioned by `valid_to` month for retention |
| **Filtered uniqueness** | A stored generated column that is NULL when the rule does not apply, under a UNIQUE index (MySQL allows many NULLs). Examples: `excl_target = IF(is_exclusive AND rule_active, CONCAT(rule_type,':',target_kind,':',target_id), NULL)`; `default_slot = IF(is_tenant_default AND is_active, rule_type, NULL)`; `active_child = IF(effective_to IS NULL, child_device_id, NULL)`; `open_slot = IF(resolved_at IS NULL, CONCAT(rule_id,':',device_id), NULL)` (one open breach per rule and device). Inactive rules release their slots. Conversely, a nullable column that must be unique as NULL is replaced in the key by a stored `IFNULL(col, 0)` column (`instance_scope`, `model_scope`, `tenant_scope`) |
| **Access scope** | Tenants by database and credential; within a tenant, every page query joins `acc.v_user_*_scope` on a bound `user_id` (§11). No session variables or per-connection state, so pools, proxies and read replicas all work |
| **Scope joins** | Bind the scope view on `user_id` in a top-level join or semi-join (`… IN (SELECT location_id FROM acc.v_user_rollup_scope WHERE user_id = ?)`), never inside an outer join or beside another non-mergeable view, where MySQL materializes it for every user; where the device scope must not drive a per-device view, fix the order with `JOIN_ORDER` / `STRAIGHT_JOIN` (`NO_MERGE` only materializes, it does not order); each page query's test checks its plan with `EXPLAIN ANALYZE` (§11 Performance) |
| **Queues and outboxes** | `ops.work_queue` and `ops.alert_dispatch` are written in the same transaction as the change that causes them; workers claim rows with `SELECT … FOR UPDATE SKIP LOCKED`; feeds and scheduled jobs are claimed by leases with a fencing epoch (§14.2); a natural primary key (`breach_id`, `alert_no`) makes a rerun a no-op |
| **Computed columns** | `GENERATED ALWAYS AS (…) STORED` |
| **Upserts** | `INSERT … ON DUPLICATE KEY UPDATE` (row alias syntax). Staging and fact recompute run in one transaction per (device, day) batch; location rollups are rewritten once per run |
| **Date arithmetic** | `DATE(x + INTERVAL n MINUTE)` for fixed offsets in SQL; IANA-zone conversion only in the services' java.time code (Timestamps row above) |
| **Analytical reads** | No columnstore: location rollup tables (§7.3a), compact natural-key clustering, and partition pruning. CSV exports stream with server-side cursors, not one big result set |
| **Median / percentiles** (TCR usage quadrant, top/bottom 5%) | Window functions: `ROW_NUMBER()` and `COUNT(*) OVER ()` (no built-in percentile function) |
| **Append-only audit** | INSERT-only grant, rejecting triggers and a hash chain (§13) |
| **JSON** | Native `JSON` type for configuration and run metadata only; never for queried facts |
| **Character set** | `utf8mb4` with `utf8mb4_0900_ai_ci` (case-insensitive email lookup works natively) |
| **Encryption** | InnoDB tablespace encryption, or the managed service's at-rest encryption |
**Query rules** (measured in `research/80` §9, warm, Admin; each page's queries ship with its endpoint, whose end-to-end test checks
their scope binding and time):
1. **Filter and join on stored key columns** — `device_id`, `location_id`, `business_date` — never on generated,
   computed or roll-up-derived columns (`v_device_rollup.rollup_*` is a `COALESCE` and cannot use an index). Filter a
   device drill by the device's own `location_id` (a coin sits in its TCR's branch); join aggregates on `device_id`.
   Historic EOD 180 d went from 3.2 s to 0.35 s and Branch Cash Positioning 180 d from 26 s to 1.2 s.
2. **Resolve effective rules once per rule, not per device-day**: count devices per effective schedule first, then
   expand the few schedules over the dates. ATM Replenish History 90 d went from 4.2 s to 1.0 s.
3. **Dashboard widgets run in parallel** — each widget a separate API request on its own connection — or read a small materialized per-device 90-day aggregate, refreshed like projections (P11). Run one
   after another, the Admin dashboard took 2.1 s.
4. **Exports stream** raw lines in primary-key order through a server-side cursor; the API pivots denominations into
   columns and merges coin. Never `GROUP BY` the whole export in SQL: the enterprise 90-day CSV's first row went from
   20.8 s to 2.5 ms. Very large exports run as background jobs, under the requesting user's scope, that write a
   file to the tenant's bucket; the export is logged by `audit_log_export`, and the file's retention needs Legal review.
Source systems are read by the ingestion connectors with their own drivers; nothing in CI depends on the sources'
database engine.
````

## 85. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-branch-cash-positioning.md #0

Score: 1.000

````text
---
id: REQ-CI-BCP
title: Requirements — Branch Cash Positioning
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §Branch Cash Positioning"
last_updated: 2026-10-28
review_due: TBC
---
**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *Branch Cash Positioning*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.
**User story:** As a user, I can scope by region and branch and choose an interval so that I can focus the analysis.
**Acceptance criteria:**
1. The default view lists branches; a region picker filters to a region, and clicking a branch row drills into that branch.
2. An Interval control offers presets 30, 60, 90, 120, and 180 days, defaulting to 90 days.
3. Custom Start and End date pickers override the preset and add a 'Custom' option.
4. All panels respect the selected scope and interval.
**User story:** As a user, I can see positioning summary metrics so that I can gauge the scale of the issue.
**Acceptance criteria:**
1. A 'Flagged branches' card shows the count of flagged branches, captioned with the flagging rule (variance threshold, overstocked TCR, branch not overstocked overall).
2. An 'Overstocked TCRs' card shows the total overstocked TCRs within flagged branches.
3. A 'Low-share devices at risk' card shows the number of low-share devices projected to run empty within a week.
**User story:** As a user, I can review flagged branches so that I can act on uneven cash distribution.
**Acceptance criteria:**
1. The table lists only flagged branches.
2. Columns are: Branch, Region, Cash share discrepancy (shown with a percentage and bar), and Flags.
3. Flags are shown as chips: 'Uneven distribution', 'N overstocked TCR(s)', and 'N running empty'.
4. Columns Branch, Region, Cash share discrepancy, and Flags are sortable, defaulting to discrepancy descending.
5. Clicking a row drills into the branch; an empty-state message is shown when no branches are flagged.
**User story:** As a system, I flag branches with uneven cash distribution so that users can rebalance.
**Acceptance criteria:**
1. Cash share spread is computed across a branch's devices that are NOT on a scheduled order, using average inventory over the interval.
2. A branch is flagged only when the spread is at or above the configurable branch cash variance threshold AND the branch has at least one overstocked TCR AND the branch as a whole is not overstocked.
3. Overstock flagging mirrors the Overstock Analysis rule (acceptable discrepancy subtracted before comparison).
4. Devices on a scheduled order are excluded from the variance calculation.
**User story:** As a user, I can drill into a branch so that I can see per-device cash positioning.
**Acceptance criteria:**
1. The drill-down table shows, per device: Device, Type, Average inventory, Avg share of branch cash (with a bar), and Average overstocked by.
2. Low-share devices (below the branch average share) are highlighted.
3. Average inventory and share are averaged over the selected interval.
**User story:** As a user, I can see recommended cash moves so that each device can run the target number of days.
**Acceptance criteria:**
1. Each device's target equals its average daily usage multiplied by the configurable rebalance target days (with a minimum working balance floor).
2. Surplus devices fund deficit devices first; any remaining deficit is drawn from the branch vault down to its minimum; transfers are rounded to the nearest $100.
3. A 'Current vault total' input lets the user provide the branch vault balance; available cash respects the branch vault minimum.
4. Recommended moves are listed as Move from, Move to, and Amount.
5. A chip indicates vault cash drawn, and a shortfall chip indicates when an external cash order is needed to reach the target.
6. When no moves are needed, a message states every device already holds enough cash for the target days.
````

## 86. 1492375953:cash-intelligence-golden-repo/cash-intelligence/data/reference-data.md #0

Score: 1.000

````text
---
id: DATA-KIN-CI-003
title: Cash Intelligence architecture — 6. Reference data
artifact_type: data-architecture
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-JIRA-BAP-001"
  - "SRC-CONF-PRD-001"
  - "SRC-XR-TDD-001"
  - "SRC-CI-RES-001"
last_updated: 2026-11-21
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
```sql
ref.tenant              (tenant_id INT PK, display_name VARCHAR(100),   -- used in export file names (PRD §5.3)
                         default_timezone VARCHAR(64), default_currency CHAR(3) DEFAULT 'USD',
                         cm_cash_mode VARCHAR(10) NULL,               -- amount | bill_count; CO tenants only (§5.2)
                         legal_hold BOOLEAN DEFAULT 0,                -- suspends purge, partition drops, offboarding (§14.1)
                         status, created_at)
ref.tenant_external_key (tenant_id, key_type,                         -- institution_id (Crossroads) | kinective_id (= KBOP FI entity_id)
                                                                       -- | link_client | link_client_uuid | cm_tenant | esq_rbac_tenant | iq_client
                         source_instance_id INT NULL,                  -- required for instance-scoped keys (link_client, cm_tenant)
                         external_key VARCHAR(128) COLLATE utf8mb4_bin, -- exact match, as in ci_catalog
                         instance_scope GENERATED ALWAYS AS (IFNULL(source_instance_id, 0)) STORED,   -- 0 = global key (§15)
                         UNIQUE (key_type, instance_scope, external_key))
```

`cfm_client.id` restarts in every Link database and CO's `TenantId` defaults to 100 everywhere, so those keys are
unique only within a source instance. Link's `cfmuuid` is globally unique but is **not synced to iQ** (S4DataSync's
client and device models carry no such column), so it is unavailable on the iQ path. iQ has **no immutable client
id**: S4 sends `cfm_client.name` and iQ keys every document by (client name, id). The name is stored only as an
`iq_client` external key, never displayed, exported or written to logs. A client rename in Link re-keys every iQ
document, so the freshness monitor alarms on rows from an unknown client name and an admin re-maps it (§16 Q3).

This table is the tenant's own copy of its keys. The keys that route rows or requests before a tenant database is
chosen (`iq_client`, `cm_tenant`, `kinective_id`, `institution_id`) are mastered in the control-plane catalogue
(`ci_catalog.tenant_key`, §14.1), which enforces uniqueness across tenants; the two are kept identical by the
onboarding step.
```sql
ref.location            (location_id INT PK, tenant_id,
                         location_type VARCHAR(12),                    -- region | branch | site  (R3: vault | drawer)
                         parent_location_id NULL,                      -- branch/site → region
                         name VARCHAR(255), code VARCHAR(32) NULL,     -- code: admin-entered (no source)
                         timezone_id VARCHAR(64) NULL,                 -- IANA; required for branch/site unless utc_offset set
                         utc_offset_minutes SMALLINT NULL,             -- CO-only sites: TermOffset fallback, no DST
                         timezone_source VARCHAR(12),                  -- link | admin | cm_offset
                         city, state_code, postal_code NULL,
                         latitude DECIMAL(9,6) NULL, longitude DECIMAL(9,6) NULL,
                         geo_source VARCHAR(12) NULL,                  -- cm_terminal | geocoded | manual
                         status, valid_from, valid_to)                 -- versioned (history table)
                         -- CHECK (location_type = 'region' OR timezone_id IS NOT NULL OR utc_offset_minutes IS NOT NULL)
ref.location_source_xref(tenant_id, location_id, source_instance_id,
                         source_entity VARCHAR(32),                    -- cfm_region | cfm_branch | cm_region_text | rbac_org
                         source_key VARCHAR(128),
                         match_method VARCHAR(8),                      -- exact | rule | manual
                         matched_by NULL, matched_at,
                         PRIMARY KEY (source_instance_id, source_entity, source_key))
ref.location_hours      (location_id, day_of_week TINYINT, open_time TIME NULL, close_time TIME NULL,
                         is_closed BOOLEAN NULL,                       -- all three NULL = unknown (source unparsable)
                         effective_from DATE,
                         PRIMARY KEY (location_id, day_of_week, effective_from))
```

- **Region** exists as an entity only in Link (`cfm_region`, one level). CO stores region as free text; RBAC has
  Region orgs. CI owns the hierarchy; sources map in via `location_source_xref`. A TCR branch from Link and an ATM
  branch from CO/RBAC may be the same branch — onboarding matches them (rule, then manual).
- **Site** covers off-site ATMs ("Branch/Site" in the requirements); it is a peer of branch under a region.
- **Time zone**: Link branches carry an IANA `timezone_id`. CO has none; a CO-only site gets an admin-entered zone,
  or falls back to the terminal's fixed `TermOffset` (`timezone_source = 'cm_offset'`), which has no DST — alert and
  hours logic then uses the fixed offset.
- **Geo** (BAP-47): Link has none; CO has per-terminal `TermCustomData` coordinates, where (0,0) means missing. Branch
  coordinates are the terminals' centroid, else geocoded from city/state/zip, else admin-entered.
- **Hours** come from `cfm_branch_hours` text, parsed to minutes with explicit AM/PM (S4's own parser assumes whole
  hours and a PM close, so CI downtime minutes will differ slightly from Link's `downlength`). Unparsable hours are
  stored as unknown (NULL) and flagged (`unparsable_hours` quarantine row); no default is applied (decision G). That
  branch's `open_minutes` and downtime minutes are NULL and uptime shows "n/a". CO-only sites have no hours in R1 (ATM
  health is R2).
```sql
ref.device_type         (device_type_code VARCHAR(16) PK,             -- ATM | CDM | RECYCLER | TCR | TCD | COIN_DISPENSER
                                                                       -- | VAULT | COIN_VAULT
                         device_family VARCHAR(8),                     -- atm | tcr | coin | vault
                         display_name, holds_coin BOOLEAN, listed_standalone BOOLEAN)
ref.device_model        (device_model_id INT PK, manufacturer VARCHAR(64) NULL,   -- admin-entered; no source
                         model_code VARCHAR(64), display_name, device_type_code,
                         end_of_life BOOLEAN NULL,                     -- admin-entered; no source
                         UNIQUE (model_code, device_type_code))
ref.device_model_xref   (device_model_id, source_system, source_key,  -- cfm_device_model.alias / CO Make+Model text
                         PRIMARY KEY (source_system, source_key))
ref.device              (device_id INT PK, tenant_id, location_id,
                         device_type_code, device_model_id NULL,
                         name VARCHAR(256), serial_no VARCHAR(64) NULL, -- Link only; CO has no serial
                         connected_to_hub BOOLEAN NULL, communication_mode VARCHAR(32) NULL,
                         hub_mode VARCHAR(8) NULL,                     -- sap | aap | unknown (below)
                         is_kiosk BOOLEAN NULL,                        -- Genix hub cluster; NULL = unknown (below)
                         acceptor_capacity_notes INT NULL,             -- ATM bill acceptor (BAP-69)
                         acceptor_capacity_source VARCHAR(20) NULL,    -- manual | cm_threshold_proxy
                         status VARCHAR(12),                           -- incl. excluded (CO ApprovalStatus_1)
                         administratively_offline BOOLEAN,
                         commissioned_at NULL, decommissioned_at NULL, -- no reliable source; admin-entered or NULL
                         valid_from, valid_to)                         -- versioned (history table)
ref.device_source_xref  (tenant_id, device_id, source_instance_id,
                         id_kind VARCHAR(16),                          -- s4_id | physical_id | serial | cfmuuid | cm_termid | cm_termkey | ej_terminal
                         external_id VARCHAR(128),
                         valid_from DATE, valid_to DATE NULL,          -- CO TermId renames
                         PRIMARY KEY (source_instance_id, id_kind, external_id, valid_from))
ref.device_bin_profile  (tenant_id, device_id, bin_no TINYINT,         -- Link cassette position / CO hopper 1..6
                         bin_role VARCHAR(8),                          -- dispense | recycle | deposit | reject | coin
                         denomination_id SMALLINT NULL, capacity_count INT NULL,
                         origin VARCHAR(20),                           -- cm_hopper_profile | link_model_map | manual
                         valid_from DATE, valid_to DATE NULL,          -- SCD2 maintained by daily diff
                         PRIMARY KEY (tenant_id, device_id, bin_no, valid_from))
ref.device_link         (tenant_id, parent_device_id, child_device_id,
                         link_type VARCHAR(12) DEFAULT 'coin_rollup',
                         origin VARCHAR(20),                           -- hub_cluster | workstation | comm_mode | physical_id | manual
                         effective_from DATETIME(3), effective_to NULL, set_by NULL)
                         -- UNIQUE (tenant_id, child_device_id) WHERE effective_to IS NULL
```

- **Device types.** Every source type maps to one code; unmapped types are quarantined (`unknown_device`).

  | Source type | `device_type_code` | Family | Listed in R1 |
  |---|---|---|---|
  | Link `rcyr` (recycler) | TCR | tcr | yes |
  | Link `disp` (dispenser) | TCD | tcr | yes |
  | Link `cdisp`, `crcyr` (coin) | COIN_DISPENSER | coin | no: rolled into the linked TCR |
  | Link `vault` | VAULT | vault | no (R3) |
  | Link `vault_coin` | COIN_VAULT | vault | no (R3) |
  | CO `ATM` | ATM | atm | yes |
  | CO `CDM` | CDM | atm | yes |
  | CO `Recycler` | RECYCLER | atm | yes |

- **Coin → TCR link** (BAP-28, BAP-36). Link has no FK. Ingestion derives it in priority order — same hub cluster
  (`cfm_conf_peripheral_device`, once synced to iQ, else the cluster CSV, §4), same workstation (`cfm_workstation_device`), coin device
  "Operated by CDR" (communication mode 4/6) in the same branch, or `device_physical_id = <cluster>-COIN_DISPENSER`
  — and an admin can override. All "(+ coins)" roll-ups go through `cash.v_device_rollup` (§7.3a). **An unlinked coin
  device is not listed as a device**, as the requirement says. Its cash still counts in branch and region totals and
  appears as a branch-level "Unlinked coin" line with a data-quality flag; its `unlinked_coin` quarantine row alarms by
  age until an admin links it. In the EOD CSV and audit report that line is one row per branch and day with Device
  "Unlinked coin", so the export still sums to the branch total (confirm, §16 Q40).
- **Bin profiles** replace CO's missing hopper history: a daily diff of `TermHopperProfile` writes SCD2 rows. For Link,
  bin role comes from a model-level map, `ref.model_bin_map (device_model_id, bin_no, bin_role, denomination_id)`, a global catalogue mastered in `ci_catalog` (origin `link_model_map`), because cassette XML has no bin type.
- **Connected to hub**: N.O.R.M* **and** Aspyn (iQ's rule misses Aspyn). **`hub_mode`**: from the device's hub
  cluster when cluster data is available: template type `aspyn` → `aap`. The template type is not a database column:
  S4 reads it from its template configuration by the cluster's `template_id` (`TemplateUtil`), so the sync or CSV
  (§4) must carry it, not only `cfm_conf_cluster`. (`cluster_type` is 2 Kiosk, 3 Nomadix, 4 Aspyn, 5 Norm; that
  template `aspyn` coincides with types 2–4 is inferred.) Without them, a proxy from communication mode: TCP/IP or Serial Converter → `sap` (S4 drives the device);
  N.O.R.M* → `unknown` (SaP, NaP or AaP; current S4 code gives AaP cluster recyclers `N.O.R.M. IP/Serial`, and the
  `Aspyn` mode belongs to a retired registration path, `research/37`). To be confirmed with the Link team.
- **Kiosk recyclers** (Kiosk+Serve, Genix) are ordinary Link devices: the kiosk's recycler (alias `SourceTech`, type
  `rcyr`) and coin dispenser (`CFMAspynCoin`) journal through S4 `/journal` into `cfm_journal`, `cfm_live_inventory`
  and `cfm_device_downtime`, so they already arrive as TCRs and coin (`research/37`; the kiosk-side posting is
  unconfirmed). R1 **tags** them with `ref.device.is_kiosk`, set from the hub cluster (`cfm_conf_cluster.cluster_type
  = 2`, Genix) when cluster rows are available. Until then the iQ-path proxy of `research/37` sets it, flagged as
  inferred: `device_physical_id LIKE '%-CDR'` with a kiosk model alias (`SourceTech`, `CFMAspynCoin`). The journal
  `tag` is never ingested (§13), so it is not used as a proxy. The proxy misfires for Nomadix-only towers, so with
  neither source the flag stays NULL (unknown). Pages can then label or exclude them once Product
  decides (§16 Q37). A kiosk device type is an R2 extension (§12). CI never reads the kiosk session stream (iQ
  `ssk_sync_*`) or the kiosk transaction database: they hold member data.
- **Status**: Link `offline_flag` plus open downtime; CO `TermStatus`, `MarkedForDelete`, `BlackListed`. CO terminals
  with `TermProfile.ApprovalStatus = ApprovalStatus_1` are `excluded`, as CO excludes them, and feed no page.
- **Bill-acceptor capacity** has no source: CO has no deposit hoppers. Admin-entered; CO's `HigherThreshold` (an
  amount) is offered as a proxy and flagged. Acceptor **fill** has no source either (§7.1).
```sql
ref.denomination        (denomination_id SMALLINT PK, currency_code CHAR(3),
                         face_value DECIMAL(9,2) NULL,                 -- NULL only on the 'Unsorted' row
                         media_type VARCHAR(8),                        -- note | coin | unsorted
                         display_label VARCHAR(8), sort_order,
                         face_scope DECIMAL(9,2) GENERATED ALWAYS AS (IFNULL(face_value, 0)) STORED,  -- 0 = Unsorted (§15)
                         UNIQUE (currency_code, face_scope, media_type))
ref.error_code          (error_code_id INT PK, device_model_id NULL,  -- NULL = generic
                         source_code VARCHAR(255), description VARCHAR(1500) NULL,
                         severity TINYINT,                             -- 0 unknown | 1 warning | 2 recoverable | 3 fatal
                         severity_band GENERATED ALWAYS AS (CASE severity WHEN 3 THEN 'high' WHEN 2 THEN 'medium'
                                                         WHEN 1 THEN 'low' ELSE 'unknown' END) STORED,
                         source_system,
                         model_scope INT GENERATED ALWAYS AS (IFNULL(device_model_id, 0)) STORED,  -- 0 = generic (§15)
                         UNIQUE (model_scope, source_code))
```

"Severity 3 / Severity 2" in the requirements are Link's Fatal / Recoverable; Low/Medium/High map to 1/2/3 (assumed,
§16 Q9). `cfm_error_code` is not change-tracked, so the catalog comes from iQ once it is synced (§4), and until then
from `cfm_error_code.csv`. Codes seen in journals but missing from the catalog are inserted with `description = NULL`.

`ref.denomination` has one special **Unsorted** row per currency (`media_type = 'unsorted'`, `face_value` NULL) for ATM
deposits that cannot be attributed to a denomination (§7.3).
````

## 87. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/harness/source-shapes.md #0

Score: 1.000

````text
---
id: DEL-KIN-CI-003
title: R1 harness — source shapes for the simulators and schema fixtures
artifact_type: technical-reference
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CI-RES-001"
  - "SRC-XR-TDD-001"
last_updated: 2026-11-12
review_due: TBC
---
> **Approved: R1 harness specification (DEC-014).** The harness is built directly from these files in `cash-intelligence-code-repo`, through reviewed merge requests, with no BRD or Jira backlog. Restates the approved architecture (§14.3, §15, §5.1–§5.4); it adds no design. Where it and the architecture differ, the architecture wins. Synthetic data only.
This lists, for each outside system CI reads, what the local simulator must produce: the source objects, their keys,
the fields CI reads, the fields CI must never read, and the behaviours the ingestion code has to survive. It is a
summary for building simulators and fixtures. The authority is the golden repository: §5.1–§5.4 (feeds, staging,
reconciliation, source changes), §6–§8 and Appendix A (lineage register). Staging column definitions are in
`db/tenant/V1_20__ingest_stg.sql`.
All values in simulators and fixtures are synthetic. Client and institution names are invented.
- **Allowlist.** CI reads a field only if it is in the feed's `field_allowlist_json` (P10). Simulators also emit the
  never-read fields listed below, filled with obvious dummy values, so tests can prove they are never read, staged or
  logged.
- **Schema fixtures.** Each supported source version has a recorded fixture set in the code repository, with four
  cases (§5.4): every allowlisted field present; one missing; one retyped; one new field. The same fixtures drive the
  simulators and the contract tests.
- **Expected outcomes** for the four cases: read normally; feed stopped for that source instance only, checkpoint held,
  alarm raised; same as missing; new field logged and reported, never read, nothing stops.
- **Scenario files.** Each scenario states its input events and its expected result (staged rows, facts, quarantine
  rows by reason code, reconciliation status), so end-to-end tests can check it.
Link/S4 runs at the bank; S4DataSync sends its tables to iQ, which keeps per-client copies in Mongo and publishes
changes on Kafka. CI reads iQ, never Link directly.
Collections `s4_sync_cfm_<table>`, one document per Link row, keyed by `client` (an FI **name** string; in simulators
an invented name) plus the Link row `id`. iQ keeps full history.
| Collection | Fields CI reads | Staged as |
|---|---|---|
| `s4_sync_cfm_journal` | `id`, `client`, device and branch ids, `rec_timestamp`, `activity_type_alias`, `transaction_id`, `transaction_sequence_id`, `remote_transaction_id`, `side`, `close_flag`, `notes_io`, error code and severity, `cfm_cassette_xml` (string) | `stg_link_journal` + `stg_link_journal_denom` (XML shredded) |
| `s4_sync_cfm_start_inventory` | `id`, `client`, `device_id`, `rec_timestamp`, `inventory_version`, `cfmcassettesxml` (string) | `stg_link_start_inventory` + `_line` |
| `s4_sync_cfm_live_inventory`, `s4_sync_cfm_live_device_inventory` | as start inventory | `stg_link_live_inventory` + `_line` |
| `s4_sync_cfm_device_downtime` | `id`, device id, `downstart`, `downend`, `downlength`, `initialdownerrorcode` | `stg_link_downtime` |
| `s4_sync_cfm_device` | `communication_mode`, `device_model_alias`, `device_physical_id`, `serial_id`, `offline_flag`, `service_provider_id`, `sync_deleted` | reference sync (§6) |
| `s4_sync_cfm_branch`, branch hours, region | `region_id`, `timezone_id`, `city`, `state`, `zip`; the seven day-text hours columns | reference sync (§6) |
| `s4_sync_cfm_workstation_device` | coin dispenser → TCR link | reference sync (§6) |
| `s4_sync_cfm_generic_error_code` | error catalogue | reference sync (§6) |
Note the spelling: the journal's XML field is `cfm_cassette_xml`, the inventories' is `cfmcassettesxml`.
**Never read** (emit as dummy values): journal `comments`, `bank_user`, `teller_id`, `supervisor_id`,
`overrider_id`, `tag`; the collections `s4_sync_cfm_user`, `s4_sync_cfm_email_setting`, `s4_sync_cfm_role`,
`s4_sync_cfm_user_activity`. The `client` value is used only to resolve the tenant and is never shown or exported.
**Cassette XML.** One element per cassette: denomination value, currency, notes deposited, notes dispensed (journal)
or notes available and capacity (inventories). Coin values are in cents. Multi-denomination cassettes occur. There is
no bin-type element.
One message per changed Link row, several partitions. CI processes the message types for the tables above; any other
type is quarantined as `unknown_message` with its identity only (topic, partition, offset, source table, key; no
payload), and the checkpoint advances.
- Several clients on one iQ, including an **unknown client** (expected: a quarantine row `unknown_client` in ci-ingest's control store, never
  written to a tenant database).
- **Rows that change after insert:** journal `side` and `close_flag`; a start-inventory row **re-dated** in place.
- **Resends** of the same row (S4DataSync).
- **Several start-inventory rows** for one device and day (auto balance, manual balance, backfill).
- **No deletes** except devices (`sync_deleted`); an open downtime episode that never closes.
- **Device renames and replacements**; a client rename.
- Journal rows close to the **end-of-day cut-off** in the branch's time zone, and an unknown time zone id
  (`no_branch_tz`).
- **Activity aliases** from every category in §5.1, plus an unknown alias (`unknown_alias`) and a non-cash alias that
  carries movement (`unexpected_movement`).
- **Bad XML** (`bad_xml`), a coin amount not divisible as expected (`amount_not_divisible`), a negative amount, an
  unlinked coin dispenser.
- Kafka: messages spread over partitions, a consumer restart mid-stream, an unknown message type.
CO runs at each bank (SQL Server). The CO connector, deployed at the bank, reads base tables only, through an
allowlist, and sends rows to ci-ingest. One CO database can hold several tenants (`TenantId`).
| Source table(s) | Key | What CI reads | Staged as |
|---|---|---|---|
| `CashOrders` ∪ `CashOrdersHistory`; `CashOrderRequests.IsEmergency` | `CashOrderId` | status, sub-status, run type, request, generated and refill dates, parent order | `stg_cm_order` |
| `CashOrderDetails` ∪ history | `CashOrderDetailsId` | terminal, `TermStatus`, position type, offset, contract rule, total, per-hopper actual, value and forecast amounts, buffer, full replenishment | `stg_cm_order_detail` |
| `ContractRulesDetails` (+ `ContractCashOrderMap` mapping) | source PK | run type, `ExecutionRunCost` | `stg_cm_contract_tariff` |
| `DailyCashLoadDetails` ∪ history | `(TenantId, TermId, CashOrderId)` | load date, offset, `ApprovalStatus`, per-hopper `Hn_Amount`, `HnD_Amount` | `stg_cm_load_manual` |
| `DailyCashLoadDetails_Auto` | `CashLoadId` | as above, accumulated in place per terminal per day | `stg_cm_load_auto` |
| `DailyCashBalanceDetails` ∪ history | live `(TenantId, TermId, LoadDate)`; history `HistoryId` | `Hn_PrvDayEnd`, `Total_PrvDayEnd`, `ApprovalStatus`, uploaded on | `stg_cm_balance` |
| `DailyCashPositionsDetails` ∪ history | as balance | per-hopper dispensed and deposited | `stg_cm_position` |
| `TermHopperProfile` (tenant via `TermProfile`) | `TermKey` | per-hopper denomination and capacity | `stg_cm_hopper_profile` |
| `PreForecast` | `(TenantId, TermId, TermType, ForecastDate, UploadedOn)` | forecast dispensed and deposited, total and per hopper | `stg_cm_preforecast` |
| `TermProfile`, `SiteProfile` | `TermKey`; `(TenantId, TermId)` | terminal type, site, parent branch, free-text region, status flags, parent terminal | reference sync (§6) |
Hoppers H1..H6 are positional. The tenant attribute `Cash_Mode` (`Amount` or `Bill_Count`) comes from RBAC and decides
whether amounts are money or counts.
- Two tenants in one CO database; one with `Cash_Mode` = `Amount`, one with `Bill_Count`; one with no value
  (expected: quarantined, never assumed).
- **Approvals that change rows:** pending → approved (2) or approved/updated (4) → promoted; rejected rows never feed
  facts. EJ auto-loads written with approval `'0'`.
- **Daily archiving** of orders into history tables; requests purged daily (so `IsEmergency` must be caught on first
  sight).
- **Terminal rename:** history rows keep the old `TermId`.
- **PreForecast MERGE:** each nightly run (Mon–Fri) overwrites the previous one for the same day and terminal; a run
  not staged before the next is recorded as `missed`.
- A hopper profile change, an amount not divisible by the face value (residual), a negative amount.
- **Version:** each simulated CO instance reports a version; an unknown version fails closed for that instance.
Read by the CO connector from `EJ_TRANSACTIONS` ∪ `_HISTORY` ∪ `_ARCHIVE` (rows move after about 90 and 180 days).
Key `(TenantId, Id)`. CI reads terminal, local and UTC transaction time, `TxnType`, `TxnName`, `TxnStatus`, result,
amount, currency, EJ file date; a check-deposit flag is computed in the source query (`CheckId IS NOT NULL`).
**Never read:** card, account, check or EMV content (§13). The simulator emits these columns with dummy values.
Behaviours: `TxnType` and `TxnStatus` as free text varying by vendor and language; check deposits (excluded); rows
moving between the three tables; business date from `TransactionTimeLocal`, not the file date.
- **KBOP / Auth0 token (mock issuer).** Claims CI uses: the KBOP user id (`https://kinective.app/user_id`), Auth0
  `sub`, user type (`FINANCIAL_INSTITUTION_USER`, `PARTNER_USER`, `KINECTIVE_EMPLOYEE`, `SYSTEM_ADMINISTRATOR`),
  entity type and id (the FI's 18-character id, or the partner id), roles, email and name. CI's own roles and scope
  (admin, user, service provider; branches; serviced device models) are held in CI's tables for R1 (§11), so the
  seed sets assign them. Bad tokens: wrong signature, expired, wrong institution.
- **Platform Config Service (file-backed Config Client).** One configuration document per tenant: the scalar settings
  of §10.1 and the rule parameters of §10.2, validated against `schemas/config/product.v1.json`, with change
  notifications.
- Exact Kafka topic, key, message envelope, retention and consumer-group access need the iQ team (§16 Q3; change notice
  and contract tests: Q51–Q53).
- `vault_coin` value units are unverified (§5.2); fixtures should include both readings until a sample is checked.
- `TCDpsit` role and the `ambiguous` alias set await product sign-off (Q10).
````

## 88. 1492375953:cash-intelligence-golden-repo/automation-cash-intelligence/02-requirements/req-tcr-device-health.md #0

Score: 1.000

````text
---
id: REQ-CI-TDH
title: Requirements — TCR Device Health
artifact_type: requirement-register
status: draft
content_state: source-backed
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001 §TCR Device Health"
last_updated: 2026-10-28
review_due: TBC
---
**Source:** `SRC-CONF-CIR-001` (Confluence page *Cash Intelligence Requirements*, section *TCR Device Health*, page version 30, last modified 2026-10-19).
**Content state:** Source-backed. Requirement names, user stories and acceptance criteria are transcribed from the source without modification. The `Work Items` column in the source is empty for every row and is therefore omitted here. Requirement IDs (`REQ-CI-…`) are assigned by this repository for traceability; they do not exist in the source.
> Note: the source uses both *TCR Device Health* / *TCR Usage Health* (section headings) and *TCR/TCD Maintenance Status* / *TCR/TCD Usage and Health* (page titles and role-access wording) for the same pages. Both forms are retained as written. See `assumptions-dependencies-open-questions.md` OQ-003.
**User story:** As a service coordinator, I can see health category counts so that I can focus on the right issue.
**Acceptance criteria:**
1. The page is titled 'TCR/TCD Maintenance Status' and includes TCR devices only.
- Needs attention now - devices down longer than the configurable downtime threshold
   - Needs preventative maintenance - devices over the configurable notes-moved threshold
   - Proactive service - devices with errors at or above the configurable error frequency threshold in the last 7 days
3. Selecting a card highlights it and drives the table contents.
4. Service Providers see only the device models they service; all other roles see every device.
**User story:** As a user, I can scope by region and branch and search so that I can focus.
**Acceptance criteria:**
1. The default view level is regions.
2. Region and branch are selected via breadcrumb dropdown picker menus, each showing a count chip.
3. A search box filters by device, branch, or region name.
4. The table reacts to the selected scope and search.
**User story:** As a user, I can see flagged TCRs so that I can act.
**Acceptance criteria:**
1. A sortable, paginated table shows the flagged devices for the active tab.
2. Base columns are: Device, Region, Branch/Site, and a value column that changes per tab (Downtime, Notes Moved, or Errors (7d)).
3. The Maintenance tab adds a 'Last Service' column; the Proactive tab adds an 'Errors (30d)' column.
4. Pagination options are 10, 25, 50, and 100 rows.
5. When no devices are flagged, an empty-state message is shown.
**User story:** As a user, I can sort the table so that I can prioritize.
**Acceptance criteria:**
1. Sortable columns are: Device, Region, Branch, and the active tab's value column.
2. The default sort is the value column, descending.
3. Clicking a sortable column toggles ascending/descending order.
**User story:** As a user, I can log a service record so that I can track maintenance and clear a flag.
**Acceptance criteria:**
1. Clicking a table row opens a service record dialog for that device.
2. The dialog includes a read-only Maintenance Type auto-set from the active tab (Device down / Preventative / Proactive service), plus Service Date (defaulting to today), Technician Name, Service Notes, and an Upload Service Record file field (pdf, doc, docx, jpg, png).
3. Submitting requires a service date.
4. After submission, the device is removed from the flagged lists.
**User story:** As a service coordinator, I can receive maintenance alerts by email so that I act before a device fails.
**Acceptance criteria:**
1. When an assigned device first breaks a preventative maintenance rule, an initial alert email is sent immediately to the rule's recipients.
2. Recurring reminder alerts are then sent on the rule's configured cadence (daily, weekly, biweekly, or monthly) at the configured time of day (client local time).
3. The alert checker runs on page load and every 4 hours.
4. Rules with no recipient emails are skipped.
5. Alert emails are Kinective-branded and include the device, branch, and rule description; recurring alerts are marked as reminders.
6. When a device's breach is resolved, its alert tracking is cleared so a future breach re-alerts.
````

## 89. 1492375953:cash-intelligence-golden-repo/cash-intelligence/architecture/platform-and-services.md #0

Score: 1.000

````text
---
id: ARC-KIN-CI-101
title: Cash Intelligence architecture — 2a. Platform and services
artifact_type: architecture
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-XR-TDD-001"
  - "SRC-CI-RES-001"
last_updated: 2026-11-05
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
CI is built on **Crossroads Foundation**, Kinective's shared platform for ABSs
(`gitlab.com/kinective.io/internal/platform/crossroads/crossroads-foundation`, technical design v0.5; `research/39`,
`research/39a`). CI takes from it what a regular service would otherwise rebuild, and keeps its data
work in its own services.
| From Crossroads | How CI uses it |
|---|---|
| Runtime | AWS (or Oracle Cloud for the database, §16 Q21); containers on EKS in namespace `ci`; Kotlin on JDK 25 with Ktor |
| Host and identity | A React child micro-frontend of the KBOP shell on Prism React (Crossroads D-23), built from the Crossroads ABS micro-frontend template (SRC-XR-MFE-001): a web component the shell mounts, whose bundle, `config.json` and `nav.json` ci-service's `api` unit serves under `/mfe/ci/` through the template's server library (`crcommons-mfe-server`, §2b); Auth0 tokens issued through KBOP and sent with every `/api/v1` call (§11). |
| Product configuration | The Platform Config Service holds every tenant's settings and rule parameters against CI's schema (§10) |
| Tenancy and storage | One MySQL database and one S3 bucket per tenant, one credential per tenant per service; provisioning and the Flyway fleet runner are platform-owned (§14.1) |
| Isolation test | Run against CI's BFF before go-live (§11) |
**Not used in R1:** Orkes journeys, the Data Triage service, platform event topics and the Platform Gateway (D-24). CI's
breach lifecycle (open, alert, remind, close) runs over CI's own data, and durable state, timers, idempotent
reminders and retries are a few tables and a scheduled job (§10.3); no cash data goes onto Crossroads. A journey is
the extension point if breaches move into the shared work surface (§12). Whether an ABS with no journeys meets
Crossroads' go-live gates is open (§16 Q35).
**Gateway-target obligations.** No run calls ci-service in R1, so it is not yet a Platform Gateway target. It becomes
one if the Platform Config Service runs CI's preview evaluator by calling CI (TDD:476; where preview runs is open,
§16 Q35), or when a journey is added. ci-service is built to the target rules now (TDD:466–470):
- the institution in the header credential (user token or journey assertion, verified against the platform JWKS)
  must equal `institutionId`; a target still in warn mode is a go-live blocker;
- no public URL; reached only over in-cluster networking (D-24). How the micro-frontend's calls from the KBOP shell
  reach it is open (§16 Q48);
- write operations take an idempotency key: `ops_log_service_record` and `ops_add_vault_entry` take a client
  `request_key`, unique per tenant, so a retried call writes once;
- a conformance probe (R-25).
The TDD's fit table expects CI's only egress to be email notifications through the gateway (TDD:1027), which is the
open ruling on direct email (§16 Q35).
**Services**
| Service | Runs | What it does | Database access |
|---|---|---|---|
| **ci-ingest** | EKS, continuous | Reads iQ and receives CO/EJ extracts; stages, normalizes, writes current state and history into each tenant's database; reconciles; runs the rule evaluator on every change | Direct, per tenant |
| **ci-service** | EKS, two deployment units (`api`, `jobs`; §11) | The BFF for the micro-frontend (API contract: §2b): pages, exports, service records, vault entries, rule assignments, forecasts and order recommendations, live-update notifications. Runs CI's **scheduler**: nightly closing snapshot, forecast load and the TCR baseline, reconciliation sweep, breach alert and reminder email (provider and egress path pending, §16 Q13, Q35b), housekeeping | Direct, per tenant |
| **CO connector** | At the bank, next to Cash Optimizer; owned and built by CI | Windowed read-only extract of `CashManagementDB` and `EJ_TRANSACTIONS` with the allowlist; sends batches to ci-ingest through the Crossroads **Ingress Gateway** (the only public ingress under D-19, which is still proposed in the Crossroads TDD; routes in `config/ingress/`), authenticated per bank. ci-ingest verifies the forwarded token as ci-service does (platform JWKS signature, issuer, audience, expiry), takes the tenant only from its verified institution claim, never from the batch or a client-supplied header, and resolves CO `TenantId`s only within that tenant's keys. The route is direct to ci-ingest (decided, DEC-025) and the batch interface is §5.5 (proposed); what Crossroads must still confirm is in §16 Q43 | Source only (read-only) |
| CI micro-frontend | KBOP shell | Pages | Through ci-service only |
The rule evaluator is one shared module used by both services and serialized per device, so a service record, a
rule change and a feed run cannot race on the same breach (§10.3). Both services read configuration from the Platform
Config Service (Contract 9) through CI's own configuration interface, whose real adapter is the Crossroads services SDK,
and refresh on its change notification (DEC-022). Neither depends on connection state, so they
work with whichever connection layer Crossroads chooses for hundreds of tenant databases (§16 Q36). Every unit
runs as several stateless replicas; feeds and scheduled jobs are shared out by leases in `ci_catalog`, and changes
reach other replicas through a change signal (§14.2).
````

## 90. 1492375953:cash-intelligence-golden-repo/cash-intelligence/data/lineage-register.md #0

Score: 1.000

````text
---
id: DATA-KIN-CI-011
title: Cash Intelligence architecture — Appendix A — Data lineage register
artifact_type: data-lineage-register
status: approved
content_state: approved-design
owner_role: Cash Intelligence architecture owner
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-XR-TDD-001"
last_updated: 2026-11-22
review_due: TBC
---
> **Approved architecture: the R1 design baseline (DEC-006).** Approved by the Cash Intelligence architecture owner on 2026-11-05, after the 2026-11-03 design review. Generated specs follow it; a spec that needs something different is a change here first (GOV-CI-004 in `projects/branch-automation-cash-intelligence/05-delivery/delivery-model-and-gates.md`). Open questions (§16) stay open until answered. Section numbers (§n), open questions (Qn) and decisions (A–I) use the architecture's own numbering; `products/cash-intelligence/architecture/architecture-overview.md` maps each section to its file, and the open questions are in `products/cash-intelligence/architecture/open-questions.md`. Citations: `BAP-nn` = `SRC-JIRA-BAP-001`, `TDD:n` = line n of `SRC-XR-TDD-001`, `research/nn` = `SRC-CI-RES-001` (see the source index).
Every column in the schema has one origin per source or release; where that differs, the row lists both (`D / N`)
or notes the later origin (`R3: DC Gateway, S`). **S** = source column (with transform). **D** = derived by CI from
named CI columns. **U** = user-entered. **C** = CI system value (keys, timestamps, versioning, origin flags).
**N** = not available from any source: stored NULL, flagged, never imputed. Columns not listed in a table below are
**C**: surrogate keys, `tenant_id`, `valid_from/valid_to` (except where noted), `created_*`, `updated_*`,
`recomputed_at`, `row_version`, `hist_id` and `hist_op` (update | delete) on every `_hist` table, `source_system`, `source_instance_id`, `source_pk`, `source_version`, the stored key-helper columns of §15
(`*_scope`, `*_slot`, `excl_target`), and **all
`ingest.*`, `stg.*` (key and load columns), `audit.*` and `ci_catalog.*` columns** except those listed below. The DDL
test suite asserts that every column in the database appears here or is in that list.
Abbreviations: **L** = Link/S4 (`cfm_*`), **IQ** = iQ, **CO** = Cash Optimizer, **EJ** = `SSTRMM.EJ_TRANSACTIONS`,
**KBOP** = KBOP token claims or services.
| Table.column | Origin | Source / formula |
|---|---|---|
| stg.* business columns | S | Verbatim copies of the allowlisted source columns named in §5.2, at the source column's width (codes such as `CASH_POSITION_WITHDRAW` exceed 16 characters) |
| stg.ej_txn check-deposit flag | S→D | EJ `CheckId IS NOT NULL`, computed in the source query |
| ci_catalog.tenant.kinective_id | U / S | Entered at onboarding, verified against KBOP fi-service `salesforce_account_id`; equals the FI token's `entity_id` in 18-character form |
| ci_catalog.tenant.institution_id | U / S | Crossroads `institutionId`, from the platform's institution directory at onboarding |
| ci_catalog.tenant.db_cluster, db_name, bucket | C | Written by the provisioning step (§14.1) |
| ci_catalog.tenant.kbop_fi_status, kbop_checked_at | S / C | KBOP fi-service FI status; time of the check |
| ci_catalog.tenant_key.* | U | Onboarding; identical to the tenant's `ref.tenant_external_key` rows for routing keys |
| ci_catalog.service_provider_tenant | U | CI admin (CI is the master in R1) |
| ci_catalog.job_lease.* | C | Scheduler: replica holding the (job, tenant), lease expiry, claim counter, next due time (first occurrence after now), last success (§14.2) |
| ci_catalog.change_signal.seq, changed_at | C | Bumped after each commit other replicas must react to; row 0 for catalogue changes (§14.2) |
| Table.column | Origin | Source / formula |
|---|---|---|
| ingest.source_instance.instance_ref, tenant_hint | U | Registered at onboarding: the iQ client, or the CO server/database identifier; the tenant when one instance serves one tenant |
| ingest.feed.extract_mode, freshness_tier, schedule_expr, window_days, connector_config_json, field_allowlist_json, active | U | Feed configuration set at onboarding (§4, §5.1); the allowlist follows §13 |
| ingest.feed_checkpoint.source_table, source_partition, last_version, source_watermark_at | S | Source table or collection, Kafka partition, its offset or watermark, and the source write time of the last row read in order |
| ingest.feed_checkpoint.last_success_at | C | Time of the last successful run |
| ingest.feed_lease.owner, lease_until, epoch | C | Replica holding the feed, lease expiry, claim counter (§14.2) |
| ingest.run.started_at, ended_at, status, rows_read, rows_upserted, rows_quarantined, days_recomputed, days_skipped_partial, error_summary | C | Written by the feed run |
| ingest.quarantine.run_id, source_table, reason_code, quarantined_at | C | Run, source table and reason that quarantined the row |
| ingest.quarantine.payload_excerpt | S | Allowlisted source columns of the row only |
| ingest.quarantine.resolved_at, resolution | U / C | Operator's resolution; time stamped |
| ingest.activity_map.source_code | S | The source's activity alias or code (§5.1) |
| ingest.activity_map.category, effective_from, effective_to | U | CI classification with product sign-off (Q10) |
| ingest.ej_txn_type_map.txn_type, txn_status | S | EJ `TxnType`, `TxnStatus` values seen per source instance |
| ingest.ej_txn_type_map.category, is_success | U | Mapped per source instance (§5.2) |
| ingest.reconciliation.business_date | D | Touched business date |
| ingest.reconciliation.measure, check_kind | C | Control measure and check (§5.3) |
| ingest.reconciliation.source_value, excluded_value | S→D | Computed from staged source rows only (§5.3) |
| ingest.reconciliation.ci_value | D | Computed from CI core tables only |
| ingest.reconciliation.difference, status | D | `source_value − excluded_value − ci_value`; match or break (`explained`: U) |
| audit.audit_log.occurred_at, actor_type, actor_user_id, action, entity_type, entity_id | C | `audit_id` and `occurred_at` stamped by the insert trigger; the rest written by ci-service's write layer; actor from the validated session (§11) |
| audit.audit_log.detail_json | D | Before/after JSON of the change, or the export's scope and period |
| audit.audit_log.prev_hash, row_hash | D | Hash chain (§13); a genesis row's `prev_hash` is the archived head hash (§14.1) |
| audit.chain_head.last_audit_id, last_hash | D | Head of the tenant's chain |
| Table.column | Origin | Source / formula |
|---|---|---|
| tenant.display_name, default_timezone, default_currency | U | Onboarding |
| tenant.cm_cash_mode | S | CO RBAC tenant attribute `Cash_Mode`, by reference sync; NULL for tenants without CO |
| tenant.status | C | Lifecycle status, as in `ci_catalog.tenant.status` |
| tenant.legal_hold | U | Set by an authorized Kinective role on Legal's instruction |
| tenant_external_key.key_type, instance_scope | C | Kind of key; `IFNULL(source_instance_id, 0)` for the unique key (§15) |
| tenant_external_key.external_key | S | IQ client name (`iq_client`); L `cfm_client.id`; CO `TenantId`; KBOP `entity_id` (Kinective ID). `cfmuuid` is N on the iQ path (not synced) |
| location.name (region) | S | L `cfm_region.description`; CO `TermProfile.Region` text; else U |
| location.name (branch/site) | S | L `cfm_branch.name`; CO `SiteProfile.SiteName` via `TermProfile.SiteKey`; else U |
| location.code | U | No source (Link has no branch code) |
| location.parent_location_id | S / U | L `cfm_branch.region_id`; CO region text, matched; else U |
| location.location_type, timezone_source, geo_source, status | D | Lineage and type flags set by ingestion or onboarding |
| location.timezone_id | S / U | L `cfm_branch.timezone_id` (Java zone ids); U for CO-only sites |
| location.utc_offset_minutes | S | CO `TermProfile.TermOffset` (per terminal) |
| location.city, state_code | S | L `cfm_branch.city/state`; CO `TermProfile.City/State` |
| location.postal_code | S / N | L `cfm_branch.zip`; N for CO-only sites |
| location.latitude, longitude | S / D / U | CO `TermCustomData` per terminal → centroid (D); geocoded (D); else U |
| location_hours.* | S→D / N | L `cfm_branch_hours` text, parsed; unparsable → NULL (N) and flagged, no default |
| location_source_xref.source_key, match_method, matched_by | S / D / U | Source keys; rule or manual match |
| location_source_xref.source_entity, matched_at | C | Kind of source entity; time of the match |
| device_type.* | C | Seeded catalog and source-type mapping (§6) |
| device_model.model_code, display_name, device_type_code | S | L `cfm_device_model` (alias, name, type); CO `TermProfile.Make/Model` |
| device_model.manufacturer, end_of_life | U / N | No source in either system; admin-entered, else NULL |
| device_model_xref.source_key | S | L `cfm_device_model.alias`; CO Make+Model text |
| device.location_id | S | L `cfm_device.branch_id`; CO `TermProfile.SiteKey`/`ParentBranch`, resolved via `location_source_xref` |
| device.device_model_id | S | L `cfm_device.device_model_id`/`device_model_alias`; CO Make/Model via `device_model_xref` |
| device.name | S | L `device_physical_id`; CO `TermId` |
| device.serial_no | S / N | L `serial_id`; N for CO |
| device.device_type_code | S | L model → `cfm_device_type`; CO `TermType`; mapping in §6 |
| device.connected_to_hub, communication_mode | S | L `communication_mode` (N.O.R.M* or Aspyn ⇒ connected) |
| device.hub_mode | D | Proxy from `communication_mode` (§6); `unknown` for N.O.R.M* |
| device.is_kiosk | D | Hub cluster type first (`cfm_conf_cluster.cluster_type = 2`, Genix ⇒ true; other types ⇒ false); else the iQ-path proxy (physical-id pattern with a kiosk model alias; the journal `tag` is never ingested, §13), flagged inferred (§6); NULL = neither source available (§16 Q37) |
| device.acceptor_capacity_notes | U / N | Admin entry; CO `HigherThreshold` offered as proxy only |
| device.acceptor_capacity_source | D | `manual` or `cm_threshold_proxy` |
| device.status, administratively_offline | S | L `offline_flag` + open downtime; CO `TermStatus`, `MarkedForDelete`, `BlackListed`, `ApprovalStatus_1` → `excluded` |
| device.commissioned_at, decommissioned_at | N / U | No reliable source (`cfm_device.rec_timestamp` is unreliable per S4); admin-entered, else NULL |
| device_source_xref.external_id | S | L `id`, `device_physical_id`, `serial_id` (via IQ); `cfmuuid` N on the iQ path; CO `TermKey`, `TermId`; EJ `TerminalId` with the CO tenant |
| device_source_xref.id_kind | C | Kind of id |
| device_source_xref.valid_from, valid_to | S | CO TermId renames (`TermProfileHistory`); not system versioning |
| model_bin_map.bin_no, bin_role | U / S | Link model bin map (origin `link_model_map`), a global catalogue maintained at onboarding |
| device_bin_profile.* | S / U | CO `TermHopperProfile` Hn_Denomination, Hn_MaxCapacity (daily diff; tenant via `TermProfile`); L model map (U, maintained) |
| device_link.parent/child | D / U | L hub cluster, workstation, comm mode, physical-id pattern; admin override |
| device_link.link_type, origin, effective_from/to, set_by | D / U | Set by derivation or admin |
| denomination.* | C | Seeded catalog, incl. one Unsorted row per currency |
| error_code.* | S | L `cfm_error_code`, `cfm_generic_error_code`; unseen codes from journal `<errorCode>` with NULL description |
| Table.column | Origin | Source / formula |
|---|---|---|
| device_inventory_current_line.bin_role, face_value, inventory_snapshot_line.bin_role, face_value, device_daily_activity_denom.face_value (every fact line; denomination_id likewise) | D | Bin profile; L XML `value` + `currency`; CO `Hn_Value`/`Hn_Denomination` |
| device_inventory_current_line.amount, inventory_snapshot_line.amount, device_daily_activity_denom.dispensed_amount, deposited_amount | D | Generated: count × `face_value` (deposited: else the Unsorted amount) |
| device_daily_activity.business_date, device_daily_activity_denom.business_date, inventory_snapshot_line.business_date, snapshot_kind | D | Business date by the source's own rule (P3); detail rows copy their header's date and kind |
| Every CO-derived line's amount_residual | D | CO `Amount` tenants: source amount − count × face value (Σ absolute values where a line holds several measures); NULL otherwise |
| device_inventory_current.as_of | S | L `rec_timestamp` (UTC); ATM: approved EOD date |
| device_inventory_current.basis | D | `live` (TCR) / `last_eod` (ATM) |
| device_inventory_current.total_amount | D | Σ lines.amount |
| device_inventory_current_line.note_count (TCR) | S | L `cfm_live_inventory`/`cfm_live_device_inventory` XML `notesAvailable` per denomination |
| device_inventory_current_line.note_count (ATM dispense) | S | CO approved `Hn_PrvDayEnd` via bin profile: ÷ face value (`Amount`) or as counts (`Bill_Count`) |
| device_inventory_current_line (ATM acceptor notes) | N | No source: CO records no deposit-bin removal. No line is written |
| device_inventory_current_line.capacity_count | S / N | L XML `<capacity>` summed over the cassettes of that role and denomination (N for multi-denomination cassettes); CO bin-profile max; else N |
| device_inventory_current_line.derivation | D | `source`, `nearest_order` or `current_profile` |
| inventory_snapshot.captured_at | S | L `cfm_start_inventory.rec_timestamp`; CO `LoadDate` |
| inventory_snapshot.business_date | D | TCR: local time before `eod_cutoff_local_time` (09:00, exclusive) → previous day; CO: offset rule |
| inventory_snapshot.derivation | D | Per §7.2; `source_backfill` when a staged start-inventory id's `rec_timestamp` changes in place |
| inventory_snapshot.snapshot_kind, total_amount | D | Kind; Σ lines |
| inventory_snapshot_line.note_count | S / D | L start-inventory XML; CO `Hn_PrvDayEnd` per `Cash_Mode`; SOD = prior EOD (D) |
| device_daily_activity.dispensed/deposited_amount | S→D | L Σ XML counts × value over customer category; CO approved `Hn_DispensedAmount`/`Hn_DepositedAmount` per `Cash_Mode` |
| device_daily_activity.loaded/removed_amount | S→D | L load/remove categories; CO manual `Hn_Amount`/`HnD_Amount`; auto staged `Hn_Amount`/`HnD_Amount` (= Σ `Cassette_n_Added/Subtracted`; units unverified) |
| device_daily_activity.correction_amount | S→D | L correction category |
| device_daily_activity.txn_count, dispense/deposit_txn_count | S→D / N | L distinct `transaction_id` over customer rows; EJ rows per instance type map, successful, no check deposits, dated by `TransactionTimeLocal`; else N |
| device_daily_activity.txn_count_source, derivation | D | Which source fed the counts; CO hopper fallback |
| device_daily_activity.txn_count_left/right/access | S→D / N | L `side`, `remoteTransactionId`; N for ATMs |
| device_daily_activity.notes_moved | S→D / N | L Σ `notesio`; N for ATMs |
| device_daily_activity.sod/eod_amount | D | `inventory_snapshot` totals |
| device_daily_activity.open_minutes | D / N | `location_hours`; N when hours are unknown |
| device_daily_activity.downtime_minutes | D / N | `downtime_episode` clipped to hours; N when hours are unknown |
| device_daily_activity.error_count_* | S→D | L journal `<errorSeverity>` counts |
| device_daily_activity.is_complete | D | CI rule: no open reconciliation break, no unresolved quarantined row of the device-day, and every serving feed's lowest `source_watermark_at` past day end + lag |
| device_daily_activity_denom.*_count | S→D | As the amounts above, per denomination; NULL on the Unsorted row |
| device_daily_activity_denom.deposited_unsorted_amount | S | CO `Hn_DepositedAmount` of a hopper with no denomination in the bin profile |
| cash_order.device_id, source_order_ref, source_detail_ref | S | CO `CashOrderDetails.TermId`/`TermKey` (resolved), `CashOrderId`, `CashOrderDetailsId` |
| cash_order.planned_load_date | S→D | `DATE(CashRefillDate + INTERVAL TermOffset MINUTE)` (CO stores UTC; first terminal's offset) |
| cash_order.created_at_source | S | CO `GeneratedOn` (UTC) |
| cash_order.position_type | S | CO `CashOrderDetails.CashPositionType` |
| cash_order.status | S→D | CO `CashOrders.Status`/`SubStatus` (rejected, revised, unapproved, approved, in transit, vault report uploaded); `CashOrderDetails.TermStatus` refines dispatched / replenished per device |
| device_daily_activity.flow_missing_reason | D | ATM: why no approved position fed the day (§7.3) |
| device_daily_activity.deposited_unvalued_count | S→D | CO `Bill_Count` `Hn_DepositedAmount` of hoppers with no denomination in the bin profile |
| cash_order.source_status | S | CO `Status`/`SubStatus` (order level) |
| cash_order.source_run_type | S | CO `RunType` |
| cash_order.is_emergency | S / N | CO `CashOrderRequests.IsEmergency` via `RequestId`, captured on first sight; N for orders first seen after the request was purged (not in CO history) |
| cash_order.ordered_amount | S | CO `CashOrderDetails.TotalAmount` per `Cash_Mode` |
| cash_order.cost_amount | D | CO `ContractRulesDetails.ExecutionRunCost` for the order's contract rule and run type (`ContractCashOrderMap.RunCost` is always 0, not used) |
| cash_order.parent_cash_order_id | S | CO `ParentCashOrderId` (0 → NULL) |
| cash_order.is_full_replenishment | S / N | CO `AdditionalAttributes.$.fullReplenishment` (≥ 1.6), else N |
| cash_order_line.ordered_count | S→D | CO `Hn_ActualAmount` per `Cash_Mode` (+ `CashOrderBufferAmount` joined on detail and denomination) |
| cash_order_line.forecast_amount | S | CO `Hn_ForecastAmount` |
| v_cash_order_classified.ci_schedule_class | D | Current schedule rule's weekday mask vs order weekday |
| v_cash_order_classified.schedule_rule_id, schedule_name, schedule_frequency, schedule_days_of_week_mask | D | The device's current exclusive schedule rule (`cfg.v_effective_rule`) |
| v_device_rollup.* | D | Device facts + coin linked on each `business_date`; unlinked coin per branch (§7.3a) |
| location_daily_activity.*, location_daily_denom.* | D | Σ device facts per location as of each `business_date`; coin as its own family with `linked` |
| replenishment.device_id | S | Resolved source device |
| replenishment.business_date | S→D | L journal timestamp; CO `LoadDate` (manual: offset rule; auto: stored EJ file date, zone unverified) |
| replenishment.occurred_at | S / N | L journal timestamp; N for CO |
| replenishment.replenishment_type | S / N | L activity; CO `TermLoadProfile.LoadType` (current value only) |
| replenishment.cash_order_id, match_method | S | CO `CashOrderId` (manual); stored `DailyCashLoadDetails_Auto.CashOrderId` (auto; 0 → NULL, `none`) |
| replenishment.loaded/removed_amount, lines | S→D | As daily loaded/removed |
| device_projection.* | D | Current dispensable inventory, current forecast, schedule calendar, thresholds; `config_version` = the active configuration version used |
| device_projection.projected_full_date, days_until_full (ATM) | N | No ATM acceptor-fill source |
| Table.column | Origin | Source / formula |
|---|---|---|
| downtime_episode.started_at, ended_at | S | L `downstart`, `downend` (UTC) |
| downtime_episode.ended_by | D | `source`, `stale` (§8), or `source_delete` (detection time) once iQ carries deletes |
| downtime_episode.initial_error_code_id | S | L `initialdownerrorcode` |
| downtime_episode.source_down_minutes | S | L `downlength` (reconciliation only) |
| downtime_episode.acknowledged_service_record_id | D | Set by a `device_down` service record |
| device_error_event.occurred_at, error_code_id, severity | S | L journal `rec_timestamp`, `<errorCode>`, `<errorSeverity>` |
| device_error_event.business_date | D | Business date of `occurred_at` by the journal rule (branch zone, 09:00 cutoff), so Σ events per day = `error_count_total` |
| device_error_event.downtime_minutes | D / N | Matched episode; else N |
| device_status_current.* | D | Open episode, last error, `offline_flag` |
| Table.column | Origin | Source / formula |
|---|---|---|
| model.*, model_selection.* | C / U | Registered models; per-tenant selection |
| model.point_quantile | C / N | One model-wide quantile only; N for CO (α per cluster) |
| run.generated_at, source_ref, source_partition | S | CO `UploadedOn`, `TermType`; CI run time |
| run.model_id, horizon_days, status | C / D | 40 days (CO config), 60 days (CI baseline); `missed` for an unstaged CO write |
| run.params_json, metrics_json | C / S | CO per-cluster α (CO config); CI parameters and metrics |
| run.data_cutoff_date | D / N | CI runs; N for CO |
| run.run_month | D | First day of the month of `generated_at` |
| device_forecast.run_month, device_forecast_denom.run_month | D | Copied from `fcst.run.run_month` (partition key) |
| current forecast (model_id, run_month, forecast_date, per device and denomination); device_forecast_denom_current.forecast_date, run_id | D | From the current run on the bound day (§9.1); `device_forecast_denom_current` stores no model or vintage, which come through `run_id` → `fcst.run` |
| device_forecast.forecast_date, device_forecast_denom.forecast_date | S / D | CO `PreForecast.ForecastDate` (zone unverified, Q17); CI horizon dates |
| device_forecast.dispense/deposit_amount | S / D | CO `Total_Dispensed`/`Total_Deposit` (quantile; counts × face value in `Bill_Count` tenants); CI baseline mean |
| device_forecast.*_low/_high | D / N | CI baseline ± k·sd; N for CO |
| device_forecast_denom.*_count | S→D / D | CO `Hn_Dispensed`/`Hn_Deposit` via bin profile per `Cash_Mode`; CI per denomination |
| device_forecast_weekly.* | D | Copy of the first run per device per week from `device_forecast` (totals) |
| device_forecast_denom_current.* | D | Copy of the current run's `device_forecast_denom` rows per device |
| Table.column | Origin | Source / formula |
|---|---|---|
| Settings and rule parameters (Platform Config Service) | U / S | Admin via Settings (Config Client preview and activate); defaults from CI's configuration schema; `seeded_cm` values from CO at onboarding |
| cfg.rule, rule_assignment, rule_alert_recipient, rule_replenish_schedule* | U / S | Admin via Settings; `seeded_cm` rows from CO `EventsProfile`, `TermHopperProfile`, `VaultEntityMapping` |
| cfg.rule_assignment.rule_active | D | Copy of `cfg.rule.is_active` |
| cfg.schedule_calendar.occurrence_date | D | Expansion of the schedule rule (frequency, mask, anchor) |
| ops.device_rule_state.* | D | Rule evaluator over daily facts, errors, service records, assignments and rule parameters; `config_version` = the active configuration version used |
| ops.breach.opened_at, counter_at_open, resolved_at, outcome, resolved_by_service_record_id | D | Rule evaluator (§10.3) |
| ops.breach.config_version | C | Active configuration version when the breach opened (§10.3) |
| ops.config_applied.service, config_version, applied_at | C | Last configuration version each service picked up for the tenant, recorded with the enqueue of its re-evaluation (§10.3) |
| ops.breach.alerts_sent, next_alert_due_at | D | Evaluator and reminder job: cadence and local time from the rule parameters |
| ops.alert_dispatch.* | D / S | Evaluator (initial), reminder job (reminders); `sent_at`, `provider_message_ref`, status from the email provider |
| ops.work_queue.job_kind, device_id, location_id, from_date, to_date, reason, enqueued_at, done_at | C | Written by feed runs, configuration writes and service records; closed by the job (§10.3) |
| ops.service_record.* | U / S | Technician entry through ci-service's scoped write (§11); `source = iq` from IQ `cfmservicerecord` (preventative/proactive, date only); CSV import |
| ops.service_record.serviced_at (seeded) | N | iQ holds a date only |
| ops.service_record.technician_name (seeded) | N | Not seeded (P10) |
| ops.service_record_attachment.* | U | Upload metadata via `ops_add_attachment` |
| ops.vault_balance_entry.balance_amount, location_id | U | User entry via `ops_add_vault_entry` (R3: DC Gateway, S) |
| ops.vault_balance_entry.entered_by_user_id, entered_at, source | C | Stamped from the validated session |
| ops.vault_balance_entry.request_key | C | Client idempotency key (§11) |
| acc.app_user.host_subject, auth0_sub, user_type, kbop_entity_type, kbop_entity_id, kbop_roles, email | S | KBOP token claims (`user_id`, `sub`, `user_type`, `entity_type`, `entity_id`, `roles`, `email`); `user_id` is a KBOP UUID, `entity_id` a Salesforce Account ID (FI) or a partner UUID |
| acc.app_user.display_name | S / N | KBOP access-token `full_name` claim; else N |
| acc.app_user.phone | U / N | Not in KBOP; optional CI entry (Q25) |
| acc.app_user.has_enterprise_access | U | CI admin |
| acc.app_user.host_system, last_seen_at | C | Constant `kbop`; session time |
| acc.user_role.* | U | CI admin |
| acc.user_capability.* | U | Bootstrap rule (`role_mapping`, KBOP `FIUser_UserAdmin`); versioned, so a revoked capability is not granted again |
| acc.service_provider_tenant.* | C | Read-only copy of `ci_catalog.service_provider_tenant` for this tenant, refreshed by ci-ingest |
| acc.role_mapping.* | C / U | Bootstrap rule; future product-role mappings |
| acc.user_location_access, service_provider_model | U | CI admin (CI is the master in R1) |
| acc.service_provider.host_entity_ref | S / U | KBOP `partner_id` when the provider is a KBOP Partner; else NULL |
| acc.service_provider.name, status | U | CI admin |
| acc.service_provider_user | D / U | From the token for KBOP partner users; CI admin for CI-local providers |
| acc.v_user_device_scope, v_user_location_scope, v_user_rollup_scope | D | Views over `user_role`, `user_location_access`, `service_provider_model`, `ref.device`, `ref.location` (§11) |
| Value | Page behaviour |
|---|---|
| ATM transaction counts without an EJ feed | Device excluded from count-based rankings; shown as "—" |
| ATM intraday inventory | Shows last EOD with its date |
| ATM bill-acceptor capacity | Admin-entered; until then days-until-full is not computed for that ATM |
| ATM bill-acceptor fill (notes in the acceptor) | No source: days-until-full is not computed for ATMs; the acceptor card and table show "n/a" (Q16) |
| ATM deposits with no denomination | Exported as an "Unsorted" row; noted in the export metadata |
| Unparsable branch hours | Open and downtime minutes NULL; uptime shown as "n/a" |
| CO forecast intervals and data cutoff | Not shown for ATMs |
| CO forecast vintages CI did not stage in time | Recorded as `missed` runs; no history for those dates |
| CO replenishment time of day | Date only |
| CO emergency flag for orders first seen after the request was purged | Shown as unknown |
| Device serial for CO terminals | Not shown |
| Device commissioned/decommissioned dates, model manufacturer and end of life | Shown only if admin-entered |
| Time of seeded (pre-CI) service records | Date only |
| User phone | Shown only if entered in CI |
````
