# Golden Repository Implementation Guidelines

Generated for: awsqa111226Large FRS
Repository: Selected Golden Repositories
Generated at: 2026-12-14T11:06:42.640Z
File selection mode: selected mapped files

## Warnings

- None

## How To Use

- Read this file before implementation in the IDE.
- Use `golden-repo-sources.md` for exact source excerpts and file-path attribution.
- Use Golden Repo guidance for conventions, patterns, validation expectations, architecture style, testing expectations, and implementation constraints.
Golden Repo grounding rules:
- If a selected Golden Repo reference states a rule, constraint, term, or pattern that applies to this feature, the spec must reflect it and cite that file path in Source References.
- Do not force unrelated Golden Repo concepts into the specification. If a reference does not apply to this feature, leave it out.
- Do not invent implementation details that are absent from the Golden Repo or the requirement. Exact endpoints, hosts, schemas, tables, queue names, and infrastructure components that are not stated must be marked Validate or left as Open Questions.
- Also incorporate applicable UI design guidelines, architecture guidelines, policies, business rules, standards, and validation expectations when they apply to this feature.
- If a relevant Golden Repo rule applies but the feature source lacks a product decision, write the gap under Open Questions instead of inventing behavior.
- If a user story conflicts with a Golden Repo example, follow the user story for what to build and keep only the Golden Repo terminology and rules that still apply.
- Cite the Golden Repo file paths of the references you actually used in Source References.
- Existing code patterns in the target workspace override generic Golden Repo guidance when they conflict on stack mechanics.
- Do not require live Golden Repository access inside the implementation workspace.

## Extracted Guidance

## Architecture & System Design

### Authority & Source Hierarchy

- [G1] `SRC-CONF-CIR-001` (Confluence *Cash Intelligence Requirements*) is the primary and only authoritative source for CI requirements, rules, roles and thresholds. Where secondary sources differ (`SRC-CONF-PRD-001`, `SRC-JIRA-BAP-001`), the CIR page wins.
- [G2] Crossroads platform rules are authoritative from `SRC-XR-TDD-001` (Technical Design Document v0.5); it is not a source of CI product facts.
- [G3] ABS frontend hosting/authentication on Crossroads is authoritative from `SRC-XR-MFE-001` (ABS micro-frontend template plus `crossroads-commons` and `crossroads-dependency-catalog`): web component, server half, bearer tokens, Config Client.
  - The template is still subject to change; `crossroads-docker` does not exist yet; JDK 17 in the template is incidental.
- [G4] Architecture files carry content state `approved-design` (R1 baseline, approved 2026-11-05 by the CI architecture owner). They are a design grounded in registered sources, not a registered source themselves.
- [G5] Reference-only / never authoritative:
  - `SRC-REF-GR-001` (Northline Grocers Golden Repo v2): structural pattern only.
  - Astra guideline `SRC-ASTRA-IMPL-001`: governs repository structure/content rules and Astra boundaries, not CI facts.
- [G6] The prototype `cash-analytics` (`SRC-PROTO-001`) is excluded and must not be ingested.
- [G7] Evidence behind the architecture (`SRC-CI-RES-001`, `research/00`–`research/95`) is held by the architecture owner and is not in the repo; where code and notes differ, code wins.
- [G8] Governance (GOV-CI-004): generated specs must follow this approved baseline; a spec needing something different from this architecture requires a change to the architecture first.
- [G9] Design decisions are recorded as D1–D37; current Figma exports live under `docs/reference/` (!34).

### Product Shape & Scope

- [G10] CI is a read-mostly analytics product over cash records (positions, flows, orders, device health). It stores daily device-level facts and current state, not a transaction ledger; source journal rows exist only transiently in staging.
- [G11] Dashboard of seven clickable summary widgets, each summarising a deeper page, driven by configurable thresholds defined in Settings.
- [G12] Device hierarchy: Region → Branch/Site → Device (ATMs, TCRs with linked Coin Dispensers, TCR/TCD).
- [G13] Scope:
  - R1 is design-complete.
  - R2 (AI forecasting, external signals) and R3 (vault/drawer via DC Gateway, Check21) have extension points but no detailed tables.
- [G14] No check images or card data are ingested from any source.
- [G15] CI itself writes only: service records, breach/alert state, user-entered vault balances, rule assignments and recipients, CI roles and access scope (until host claims carry them), and its own forecasts. Identity belongs to the host (KBOP); CI references it.

### Architecture Principles & Key Decisions

- [G16] **Standalone data, platform services from Crossroads (decision A):**
  - CI has its own ingestion, read model and breach alerting; shares no tables with other products.
  - Hosting, identity, product configuration and tenancy follow Crossroads.
  - No cash data and no breach state goes onto Crossroads topics or Orkes.
  - Constraint: no changes in source applications; use a data pipeline.
- [G17] **P1:** Daily device facts are the core; grain is device × business date (× denomination).
- [G18] **P2:** CI keeps its own history. Snapshot what is ingested and never depend on re-reading source history later (CO overwrites hopper profiles and `PreForecast` in place). Onboarding backfills from iQ Mongo copies.
- [G19] **P11:** Derived values are computed at request time, except rule/alert state, device projections and the optional dashboard 90-day aggregate. These are materialized and refreshed on any input change, including configuration changes.
- [G20] **Freshness (decision C):** design for options; the same schema serves daily batch, micro-batch and push.
- [G21] **Forecasting (decision E):** pluggable; store all forecasts with history via model registry + run vintages. R1 loads CO forecasts for ATMs and computes a baseline for TCRs.
- [G22] **Configuration (decision D):**
  - CI owns the config shape; the Crossroads Platform Config Service stores settings and rule parameters validated against CI's schema.
  - Rule identity, assignments, recipients and replenish schedules stay in CI's database.
  - Values may be seeded from Cash Optimizer at onboarding.
- [G23] **Breach alerting (decision I):** stays in CI; three-state lifecycle over CI's own data, no workflow engine. A Crossroads journey is the extension point if breaches join the shared work surface.
- [G24] **Business logic in services, not the database (DEC-028):**
  - No stored procedures or functions in any CI database.
  - Decisions are service code with unit tests; bulk work (staging, fact recompute, rollups, end-of-day capture) is set-based SQL issued by the service in a transaction it owns.
  - The database keeps only: tables, keys, constraints, generated columns, views, audit/history triggers, per-table grants per unit.
  - Page reads stay scoped SQL in the service.
- [G25] **Platform rulings (2026-11-02):**
  - MySQL 8 decided; database hosting open (Q21).
  - One database and one bucket per tenant.
  - TCR data comes through iQ only, never direct from Link.
  - Breach alerting lives in CI, not in Orkes.
  - Settings and rule parameters live in the Platform Config Service; assignments, recipients and schedules live in CI.
- [G26] Services wire their own objects with constructor calls in `Main.kt`; no DI container.

### Tenancy & Data Model

- [G27] **Tenancy (decision H, Crossroads D-22):**
  - One database and one object-storage bucket per tenant; no pooled placement.
  - A tenant is the organisation managing the cash and subscribing to CI (Crossroads `institutionId`; KBOP `entity_id`/Kinective ID).
  - One tenant may span several Link/iQ/CO sources (`ref.tenant_external_key`); one device belongs to exactly one tenant.
  - Every key also carries `tenant_id`.
- [G28] **Logical areas and naming:**
  - Areas: `ref`, `ingest`/`stg`, `cash`, `health`, `fcst`, `cfg`, `ops`, `acc`, `ext` (R2), `audit`.
  - Areas are implemented as table-name prefixes in the tenant database (`ref_device`, `cash_inventory_snapshot`); table names are `<area>_<table>` in MySQL. `area.table` notation is used in docs only.
  - Every area lives in each tenant's own database, except `ci_catalog`.
- [G29] **Area dependencies:**
  - `ingest`/`stg` feeds `ref`, `cash`, `health`, `fcst`.
  - `ref` is the base for `cash`, `health`, `fcst`.
  - `cfg`, `cash`, `health` feed `ops`.
  - `fcst` feeds `cash`.
  - Non-data (dotted) dependencies: `acc` scopes reads on `cash`, `health`, `ops`; Platform Config Service supplies settings and rule parameters to `cfg`; `ci_catalog` supports `ref` (global ids, tenant identity).
- [G30] **Global catalogues** hold no tenant data: `ref.device_model`, `ref.device_type`, `ref.denomination`, `ref.error_code`, `fcst.model`. Tenant-scoped data comes from schemas such as `cash.*`, `ref.*`, `cfg.*`, `acc.*`, `audit.*`.
- [G31] **`cfg` contents:** `cfg` holds only rule identity, assignments, alert recipients, replenish schedules and schedule calendar. Settings and rule parameters live in the Platform Config Service, not in `cfg` tables.
- [G32] **`ci_catalog` (control-plane catalogue) holds:**
  - Feed control tables: `ingest.source_instance`, `feed`, `feed_checkpoint`, `feed_lease`, run headers, unrouted quarantine.
  - Job leases and the change signal.
  - The masters of `ingest.source_instance` and `ingest.ej_txn_type_map`.
  - Partner → tenant grants (`ci_catalog.service_provider_tenant`), read before a tenant database is chosen.
- [G33] **Tenant-database copies of source instances:**
  - Each tenant DB keeps a read-only copy of only the source instances routed to that tenant, plus their EJ type maps, used for keys and joins.
  - Written from the catalogue by ci-ingest on every change signal; only the ingest role may write the copy.
  - A source instance with a catalogue routing key (iQ client, CO `TenantId`) is copied by that key. An EJ source instance has no routing key, so onboarding adds it to its tenant's copy and the refresh keeps it current.
- [G34] **Read paths:**
  - Region/branch levels read location rollups (`cash.location_daily_*`).
  - Device level reads snapshots via `cash.v_device_rollup` (coin dispenser merged into its linked TCR, shown as "(+ coins)"); device level does not drill further.
  - Unlinked coin dispenser cash appears as a flagged "Unlinked coin" line of its branch.
  - ATM inventory values are the last approved EOD (`basis = last_eod`).

### Data Ingestion & Sources

- [G35] Link itself is not read. Read iQ's Kafka `s4-sync-table` or its Mongo copies (`s4_sync_cfm_*`).
- [G36] CO ingestion: CI-owned CO connector at the bank; windowed read-only extract (CO has no change tracking).
- [G37] EJ parser (`SSTRMM`, `EJ_TRANSACTIONS`) goes through the same connector; ATM transaction counts only, strict allowlist.
- [G38] CO connector at a bank delivers batches to ci-ingest through the Crossroads Ingress Gateway on a direct service route (DEC-025): connector-initiated HTTPS, outbox with retries at the bank, idempotent batches.
- [G39] Ingestion is at least once with version-guarded idempotent staging; the checkpoint advances after every tenant write.
- [G40] Mongo poll change detection by window re-read and material hash.
- [G41] Staging retention job is required; late corrections beyond the staging horizon are recovered by backfill (iQ from its Mongo copy; CO via a backfill request the connector collects).
- [G42] Reconciliation is also counted at the source.
- [G43] A quarantined row keeps its device-day incomplete until resolved or accepted.
- [G44] Attachments are held under a pending prefix until scanned clean.

### Source Simulators (Local Dev & Testing)

- [G45] Source stand-ins are filled by simulators that write invented client data plus a **manifest** (behaviour, rows carrying it, expected ingestion outcome):
  - iQ (Mongo and Kafka): `dev/sim/iq` → `build/sim/iq-manifest.json`.
  - Cash Optimizer and EJ (SQL Server): `dev/sim/co` → `build/sim/co-load.json`, `co-advance.json`.
- [G46] iQ behaviours include: unknown client, rows changed after insert, resend, several start inventories, device delete/rename, client rename, end-of-day cut-off, unknown zone, unknown/non-cash aliases, bad XML, coin value that is no coin, negative amount, unlinked coin, unknown message type.
- [G47] CO/EJ behaviours include: approvals that change rows, rejected load, EJ auto-load, emergency request then purge, residual/negative amounts, PreForecast MERGE, archive into history, terminal rename, hopper change, EJ mover, free-text EJ types, check deposits, business date.
- [G48] The pre-built page queries and shared scenarios set are retired; tests create their own data.

### Technology Stack & Platform

- [G49] Single stack for platform and every ABS (D-21): Kotlin on JDK 25 LTS, Ktor, Gradle with Kotlin DSL; no second server framework. CI keeps JDK 25 and its own checks on top of the library's.
- [G50] Frontend: React with the Prism 2.0 React library (`@kinective/prism-react`), shipped as child micro-frontends of the KBOP shell (D-23).
  - Until the DEC-023 switch, the frontend builds on the Prism copy vendored in the Crossroads micro-frontend template and installs no `@kinective/prism-*` package.
  - After the switch, the pin is the first published release meeting DEC-023's conditions, not 3.0.0.
- [G51] Every service is containerized; AWS only (D-10); Amazon EKS with separate node pools for platform services and ABS workloads.
- [G52] Service packaging is the ABS's choice: one deployable each, or split by solution, scaling profile or blast radius.
- [G53] No platform or ABS service gets a public endpoint; Platform Gateway reaches targets over internal networking.
- [G54] Platform Gateway is the only way a worker or agent reaches any system, including the ABS's own (D-24).
- [G55] Crossroads is a shared execution spine, not a replacement for an ABS's own systems. Do not keep run state anywhere but Conductor and the registry; ABS tables hold domain data, not orchestration state.
- [G56] Open platform items: database engine and hosting; connection fan-out at hundreds of institutions (R-34).

### Crossroads Platform Integration

- [G57] Frontend and ci-service `api` unit are built on the Crossroads ABS micro-frontend template (`SRC-XR-MFE-001`):
  - The frontend is a web component mounted by the KBOP shell.
  - `api` is the template's server half on `crcommons-mfe-server`, serving the bundle, `config.json`, `nav.json` and `/api/v1`.
  - No server-side session; every call carries the shell's Auth0 access token.
- [G58] CI reaches Crossroads platform services only through the Crossroads services SDK:
  - CI code depends on its own interface per platform service, with a local adapter for dev/tests and the SDK as the real adapter (or its test double).
  - R1 platform service is the Platform Config Service only, unless open rulings add more (Q35b email egress via gateway; Q35c breach outcomes in Datava).
  - CI publishes no events; the Ingress Gateway is a route into ci-ingest, not a service CI calls.
  - The SDK does not cover the micro-frontend template libraries; CI uses those directly.
  - Config is read through the SDK, not directly via `crcommons-config-client`.
- [G59] Config writes go through the Platform Config Service (Config Client) with the acting user as actor.

### Service API & Frontend Contracts

- [G60] ci-service is a backend-for-frontend (BFF) consumed by the CI micro-frontend inside the KBOP shell; base URL is a deployment setting (`{baseUrl}/api/v1`).
- [G61] Every endpoint declares `x-ci-roles`, `x-ci-requirements` (REQ-CI-*), and `x-ci-reads` (tables/sections).
- [G62] The Dashboard page calls its seven widget endpoints in parallel (§15 rule 3); widgets are computed at request time from the same sources as the detail pages (§3.2).
- [G63] Export endpoints support 200 (stream) and 202 (queued) responses. Very large exports run as background jobs under the requesting user's scope, write to the tenant's bucket; only the requesting user can read the job; a short-lived download link is provided when done.
- [G64] **Live updates via SSE at `/events`:**
  - Events carry no data; the page re-reads through scoped endpoints. Event types: `data-changed`, `config-changed`, `session-ending`. `data` is JSON with change kind and run time only; never device or cash data.
  - Notify sessions after each feed run, service record and configuration change, only for sessions whose scope contains a touched device.
  - A page reconnecting to another replica must re-read.
  - EventSource cannot send headers: read the stream with `fetch` (template's `useEventStream`), sending the bearer token and, for partner users, `CI-Tenant`.
- [G65] **Rule creation ("one rule, two stores, one write"):** allocate `rule_id` in `cfg.rule` (inactive) → write params into a new config version → activate → set `is_active`. Audited with before/after JSON.

### Identity, Access & Scoping

- [G66] No server-side session; the shell's Auth0 JWT bearer is sent on every call (DEC-021).
- [G67] Host = KBOP: CI owns no credentials or sessions; `acc.app_user` is a cache refreshed from validated token claims at session start.
- [G68] Interim: CI holds roles and scope in its own tables for R1 behind a single interface (`acc.v_user_*_scope` views). A later switch to token claims (Auth0 FGA / org roles) must change only the views' inputs, not page queries.
- [G69] `acc.service_provider` is a global catalogue (ids allocated centrally, copied into every tenant database).
- [G70] Partner → tenant grants live in `ci_catalog.service_provider_tenant`.
- [G71] A partner or Kinective user has one `app_user` row in each tenant they use.

### Repository Structure & Delivery

- [G72] **Golden Repo organisation:**
  - `global/`: reusable operating guidance, Crossroads Foundation obligations; no customer facts.
  - `products/cash-intelligence/`: product context + approved architecture under `architecture/`, `data/`, `integrations/`.
  - `projects/<project>/`: requirement baseline, business rules, personas, glossary, data dictionary, open questions, sources, decision log.
  - `shared/`: templates, controlled vocabularies, metadata convention.
  - `docs/`: provenance, selection guidance, inventory; not business context.
- [G73] **Two repositories only:** this golden repo and one code repo `cash-intelligence-code-repo`, in the Crossroads ABS layout (registration tooling expects one repo per ABS).
  - The code repo holds services, CO connector, frontend, Flyway migrations, `deploy/` and the local dev environment. Canonical requirements, architecture and decisions stay in the Golden Repo.
  - Architecture content is *approved design* (R1 baseline), authored/approved by the architecture owner and traced to registered sources. Generated output must follow it.
- [G74] **Code repo layout:**
  - Flyway database migrations in `db/`, outside any service (both services share one schema; schema change and code ship together).
  - Deployment in `deploy/`: Helm chart, values per environment, Harness pipelines, OpenTofu modules; non-secret values only.
  - Self-contained local dev environment in `dev/` with stand-ins for every outside system.
  - Helm and Harness are the architecture owner's choice until Crossroads settles CI/CD conventions (TDD "Still to pick").
- [G75] **Delivery model:**
  - The golden repo is the editable source of requirements and design.
  - A BRD is an approved snapshot for one release, cites `REQ-CI-*` rows, and adds nothing.
  - Backlog is generated only from an approved BRD; specs follow the architecture.
  - R1 has two BRDs (data platform, business). The R1 dev/test harness is built directly from `05-delivery/harness/` (intent, source shapes, seed data) via reviewed merge requests, with no BRD or Jira backlog.
  - Cross-BRD dependencies use named seed stand-ins.

## API & Integration Conventions

### Contract-First API Structure

- [G76] Contract-first: the ci-service API contract is `api-contract.md` plus `ci-service-api.openapi.yaml` (OpenAPI 3.2), between the CI micro-frontend and ci-service's `api` unit.
  - The frontend builds against a mock; ci-service implements against the same file.
  - Shell-dependent parts are kept as four seams tied to open questions (Q48, Q33, Q1); seam 2 (auth) is decided.
- [G77] One OpenAPI 3.2 document per API; `institutionId` appears in every operation; `x-pii` on every string field (Contract 17).
  - CI exception: `institutionId` is bound from the token instead of being an operation parameter.
- [G78] One AsyncAPI document per ABS.
- [G79] Versioned base path `/api/v1`; security scheme `kbopBearer` applied globally.
- [G80] Each operation carries `operationId`, tags, and extension fields: `x-ci-roles`, `x-ci-requirements` (REQ-CI-* IDs), `x-ci-reads` (tables/views/design sections).
- [G81] Tags group endpoints by CI feature area (Session, Reference, Dashboard, Current Device Inventory, Historic EOD Inventory, ATM Cash Replenish History, ATM Usage, etc.).
- [G82] All endpoints take the `TenantSelect` parameter; mutating endpoints take `IdempotencyKey`.
- [G83] Standard shared parameters: `TenantSelect` (`CI-Tenant` header), `LocationId`, `DeviceType`, `Level`, `Search`, `Sort`, `Cursor`, `Limit`, `From`, `To`.

### Schema and Data-Type Conventions

- [G84] OpenAPI 3.x-style schemas: nullable fields use `type: [T, 'null']` (e.g. `type: [string, 'null']`).
- [G85] Required fields are declared explicitly per schema (`required` lists); optional/unknown values are modeled as nullable rather than omitted where shown.
- [G86] Response objects use `allOf` composition (e.g. `PageInfo` + items).
- [G87] Reuse shared components via `$ref` (`DeviceRef`, `LocationRef`, `Money`, `AsOf`).
- [G88] Create/read split via `allOf`: `*Create`/`*Write` request schema plus a response schema that adds server fields.
  - `ServiceRecord` adds `serviceRecordId` (int64), `deviceId`, `createdAt`.
  - `Rule` adds `ruleId`, `targets`, `isTenantDefault`, `origin`, `assignmentCount`.
- [G89] Value formats:
  - Money: decimal string (USD, up to 4 decimals), using the `Money` schema (not raw numbers). Exception: `UsageRank.value` is a string (transaction count or amount per `rankedBy`).
  - Counts: integers.
  - Business dates: `YYYY-MM-DD` (`format: date`) in the branch's local business day.
  - Instants/timestamps: UTC RFC 3339 (`format: date-time`).
- [G90] Closed, explicit enumerations:
  - `MaintenanceType`: `[device_down, preventative, proactive]`
  - `RuleType`: `[preventative_maintenance, proactive_service, acceptable_discrepancy, vault_minimum, replenish_schedule]`
  - `Quadrant`: `[high_uptime_high_use, high_uptime_low_use, low_uptime_high_use, low_uptime_low_use]`
  - `scanStatus`: `[pending, clean, rejected]`
  - `origin`: `[ci, seeded_cm, seeded_iq]`
  - `splitBasis`: `[forecast, schedule, default]`
- [G91] Catalog endpoint `/catalog/{catalog}` enum: `device-models, device-types, denominations, error-codes, forecast-models`.
- [G92] Dashboard widget enum: `current-inventory, historical-eod, replenish-history, cash-orders, overstock, tcr-health, device-usage`.
  - Widget `top` list: `maxItems: 5` (3 rows for most widgets, 5 for the Device Usage widget).

### Freshness, Versioning and Concurrency

- [G93] Current values carry `asOf` (`AsOf`) and `basis`; figures computed from settings carry `configVersion` (§10.1). `forecastRunDate` is carried on order recommendations.
- [G94] Optimistic concurrency: edits carry `baseVersion` (the active configuration version the edit starts from) on `RuleWrite` and `ConfigurationCandidate`; responses carry `configVersion` (widgets, order recommendations).
- [G95] Summary endpoints echo applied filters (`appliedFilters`) so the UI can label cards.
- [G96] Ranking responses state their basis (`rankedBy`: `transactions` | `amount`); transactions are used where tenant EJ transaction counts exist, else amount.

### Common Query and Path Parameters

- [G97] `level`: enum `region|branch|device`, default `region`. `branch` covers branches and sites; `device` does not drill further.
- [G98] `locationId`: integer parent location of the current drill level; absent means all regions in scope.
- [G99] `deviceType`: enum `both|atm|tcr`, default `both`. Coin dispensers are never standalone; they roll into their linked TCR.
- [G100] `from` / `to`: required `date`, inclusive first/last business day of the period.
- [G101] `q`: case-insensitive name filter over devices, branches and regions at the current level, maxLength 100.
- [G102] `sort`: sortable field name, `-field` for descending, maxLength 40; each operation names its sortable fields and default (default `name` for inventory items; default `-unscheduled` for flagged ATMs).
- [G103] `cursor`: opaque keyset cursor taken from the previous page's `nextCursor`.
- [G104] `limit`: integer, min 1, max 500, default 50.
- [G105] Path params: `locationId` and `deviceId` are required integers.

### Pagination

- [G106] List endpoints use keyset (cursor-based) pagination: `Cursor`, `Limit`, `Sort`, `PageInfo` + `items`.
- [G107] `PageInfo` has required `nextCursor` (string|null) and `total` (integer|null, only when cheap to compute, else null).

### Headers: Tenant Selection and Idempotency

- [G108] `CI-Tenant` header (partner users only):
  - Selects a tenant from `GET /session/tenants`; one tenant per session.
  - Selects among tenants granted to the partner's user and never widens them.
  - FI users must omit it; their tenant comes from the token.
- [G109] Crossroads Contract 17: institution is bound from the token for an FI user, and from the `CI-Tenant` header (checked against the partner's grants) for a partner user; never from an `institutionId` parameter.
- [G110] `Idempotency-Key` header (required on writes):
  - Client-generated UUID, stored as `request_key`, unique per tenant.
  - A retry with the same key writes once and returns the first result.
  - Replay lookup runs after session, role and scope checks, so a caller who lost access gets 401/403/404, never a stored result.
  - Replay lookup runs before the configuration-version check, so a keyed retry of a successful write returns its result, not 409 `config_version_conflict`.
  - Keyed writes follow the existing rule (§2b Writes); each is built with its API operation.

### Error Handling

- [G111] Errors use RFC 9457 `application/problem+json` (`Problem` schema).
  - Required: `type` (uri-reference), `title`, `status`, `code`, `correlationId`.
  - Optional: `detail`, `errors[]` (`field`, `message`).
- [G112] `code` is a stable machine-readable reason. Known values: `no_ci_role`, `role_not_permitted`, `tenant_not_granted`, `invalid_device_type`, `tenant_read_only`, `tenant_selection_required`, `exclusive_assignment`, `config_version_conflict`, `forecast_horizon`, `last_admin`.
- [G113] Standard shared responses: `BadRequest` (400), `Unauthenticated` (401), `Forbidden` (403), `NotFound` (404), `Conflict` (409), `Unprocessable` (422), `TooLarge` (413), `UnsupportedType` (415).
  - 400: malformed request (bad date range, unknown sort field).
  - 401: missing, expired or invalid session/token.
  - 403: `role_not_permitted`, `no_ci_role`, `tenant_not_granted` (FI user sent `CI-Tenant`), `tenant_read_only` (frozen tenant and call writes).
    - `no_ci_role` is for a user with neither a role nor the `administer_users` capability.
  - 404: not found or outside the caller's scope; indistinguishable by design.
  - 409: exclusive assignment held by another rule, stale configuration version, tenant selection required, or `last_admin` (refused removal/change of the last administrator).
  - 413: attachment exceeds the limit.
  - 415: attachment type not allowed.
  - 422: valid shape but refused by a rule (value outside published range, period past forecast horizon, branch without forecasts).

### Endpoint Specifications

#### TCR usage and devices
- [G114] `/tcr-usage/quadrants` GET: params `TenantSelect`, `LocationId`, `From`, `To`; returns `{configVersion, quadrants:[{quadrant, devices}]}`.
- [G115] `/tcr-usage/devices` GET: required `quadrant`; all columns sortable (device, branch, transactions, errors, uptimePct, downtimeMinutes, leftSideUsagePct, rightSideUsagePct, accessUsagePct); default sort `-transactions`; items are `TcrUsageRow`.
- [G116] `/devices/{deviceId}/errors` GET: items `{occurredAt (date-time), errorCode, severity, downtimeMinutes (int|null), description (string|null)}`; `downtimeMinutes` is per-occurrence from the matching episode, null if none.
- [G117] `/tcr-usage/export` GET: required `report` enum `transactions` (TCR deposit-dispense CSV) | `usage` (TCR-TCD usage CSV); returns 200 direct export or 202 `ExportQueued`.

#### Exports
- [G118] `/exports/{exportId}` GET: path `exportId` uuid; returns `ExportJob`.
- [G119] Export endpoints take a `format` query param (`csv`, `audit-report`).
- [G120] Streamed `Export`: server sets `Content-Disposition`; `text/csv` or `application/json`. JSON is used for audit-report rows (`format=audit-report`), rendered and printed by the micro-frontend.
- [G121] Large exports return `ExportQueued` with a `Location` header and an `ExportJob` body, run as a background job; poll `GET /exports/{exportId}`.
- [G122] `ExportJob`: `exportId` (uuid), `status` enum `[queued, running, done, failed]`, `downloadUrl` (short-lived URI to the file in the tenant's bucket, only when done), `expiresAt`.
- [G123] Each export is logged as an export audit row in `audit.audit_log` with scope and period.
- [G124] Staff free text (technician names, notes) is never exported.
- [G125] 'Download transactions CSV' export:
  - Per day, device, and denomination: Deposited, Dispensed, Net values.
  - Include a per-device daily total row; skip denominations with no activity.
  - Include scope and period metadata.
  - Filename pattern: `Meridian Bank ATM Deposit-Dispense {date}.csv`

#### Settings
- [G126] `/settings`: GET returns the active config with ranges/defaults; PUT activates a new version (no approval step in R1).
  - `baseVersion` must equal the active version, else 409 `config_version_conflict`.
  - Values outside the published range are refused with 422.
- [G127] `/settings/preview` POST (Contract 9): returns `effects:[{key, currentlyFlagged, wouldBeFlagged}]`; does not activate.

#### Rules
- [G128] `/rules`: GET requires `type` (`RuleType`); POST create → 201 `Rule` from `RuleWrite`.
- [G129] `/rules/{ruleId}`: GET; PUT (edit; `baseVersion` guards concurrent edits); DELETE → 204.
- [G130] Delete semantics: a rule with breach history is deactivated (logical delete; breaches keep their rule); one without is removed along with state, assignments, recipients and schedule.
- [G131] `/rules/{ruleId}/assignments` PUT: full-replace of targets (`RuleTarget[]`, where `RuleTarget` = `{targetKind: device|location, targetId}`); returns `{targets}`.
- [G132] Exclusive rule types (acceptable discrepancy, vault minimum, replenish schedule): one active rule per target; conflict → 409 `exclusive_assignment` naming the holder. Vault-minimum rules target locations; others target devices.
- [G133] `/rules/{ruleId}/default` PUT → 204: sets the tenant default; exclusive types only; one active default per type.

#### Users, service providers, profile
- [G134] `/users` GET (`Search`, `Cursor`, `Limit`): CI users with role, location access, enterprise access.
- [G135] `/users/{userId}/access` PUT (`UserAccessWrite`): versioned and audited; 409 `last_admin` when removing/demoting the tenant's last administrator.
- [G136] `/service-providers/{providerId}/models` GET/PUT (`ServicedModels`): CI is master in R1 (host system is open, OQ-002); PUT replaces and is audited.
- [G137] `/profile` GET: read-only; looked up by the session's KBOP user id, never by email.

#### Order recommendations
- [G138] Request: `from`, `to`, `branches` (minItems 1), each `{locationId, vaultTotal: Money}`.

### Authentication and Identity

- [G139] Connector auth to ci-ingest: OAuth client credentials, one client per connector; ci-ingest verifies the token itself and takes the tenant only from the institution claim.
- [G140] ABS frontends on Crossroads use a web component plus a server half, bearer-token authentication, and Config Client (per `SRC-XR-MFE-001`).
- [G141] KBOP token claims (namespace `https://kinective.app/`):
  - On both tokens: `user_id`, `user_type`, `entity_id`, `entity_type`, `roles`, `role`, `connection`, `connection_strategy`.
  - On the access token only: `email` and `full_name`.
  - Tokens carry no phone, branch, serviced-model or product-role claims.
- [G142] `full_name` = KBOP first + last name; confirm live per tenant (§16.1).
- [G143] CI cannot call KBOP's user API (cluster-internal / KBOP-audience only); derive identity solely from token claims.
- [G144] `host_entity_ref` = KBOP `partner_id` when the provider is a KBOP Partner (Q2).

### Event Publishing (Crossroads / Foundations SDK)

- [G145] Publish events only through the Foundations SDK, which validates the envelope against the registered schema and refuses to publish without `institutionId`.
- [G146] Never publish with a raw Kafka client, to the audit or errors topics, or without `institutionId`.
- [G147] The Data Triage service is the only consumer of every `crossroads.<abs>.ingress.v1` topic; batch/file facts arrive there through the SDK's batch processing.
- [G148] Publish state changes, not aggregates (R-17).
- [G149] An ABS declares which facts and outcomes it writes back to Datava, via `datava.recordOutcome`.

### Data Ownership and Integration Boundaries

- [G150] CI shares no tables with other products and reads source systems itself.
- [G151] Source systems (Link/S4, S4DataSync, iQ, Cash Optimizer, KBOP) are unchanged; only CI's own store is MySQL.
- [G152] Syncing reference tables iQ lacks requires agreement from the Link/S4 and iQ teams.

### Tooling and Package Conventions

- [G153] The `@kinective` npm scope is routed to JFrog Artifactory (`kux-npm-dev-local`) via a code-repo-root `.npmrc`, with the token from the `JFROG_NPM_TOKEN` CI secret variable.
- [G154] All `@kinective` packages are pinned to the same version (3.0.0, subject to the DEC-023 exception).
- [G155] Register `@kinective/prism-mcp` in `.mcp.json` (from a checkout or via `npx`) so agents look up tokens, component contracts, parts per state, and accessibility facts instead of relying on memory.

### Open Questions and Unresolved Dependencies

- [G156] OQ-023: the architecture API includes user-administration operations (`GET /users`, `PUT /users/{userId}/access`) that no requirement row asks for.
- [G157] OQ-027: the architecture API excludes Service Providers from Profile.
- [G158] OQ-011: order recommendation results show a $100/$20/$10 breakdown while the CSV export lists $100/$50/$20/$10/$5/$1 bill counts; intent is unresolved.
- [G159] Dependencies to carry forward unresolved:
  - DEP-003: host system for roles/branches/serviced models.
  - DEP-006: KBOP identity.
  - DEP-007: iQ feed (Kafka topic, key, deletes, reference tables).
  - DEP-008: Link/S4 and Cash Optimizer contract tests.

## Data Model & Validation

### Platform & Storage Conventions

- [G160] Database: MySQL 8 (InnoDB; 8.0.36+ and 8.4 LTS feature set only), portable across AWS RDS/Aurora MySQL 3 and Oracle Cloud MySQL HeatWave. Use only portable features. MySQL 8 patterns apply to implementations (per `mysql-implementation-patterns.md`).
- [G161] Naming: `snake_case`.
- [G162] Money is `DECIMAL(19,4)`.
- [G163] Migrations are Flyway SQL changesets, one history table per institution database, applied across the fleet by a platform-owned runner.
  - V1 baseline DDL is edited in place (nothing delivered yet): no migration.
  - Built-DDL deviations (D-A3 … D-F2) are accepted into the design and listed in `products/cash-intelligence/data/ddl-deviations.md`.
  - Reminder/alert time is a UTC SQL stand-in (D-B3) until the jobs service computes it in the client's zone (§10.3).
- [G164] Shared cache: every key carries the institution; nothing PII-bearing in a shared cache.
- [G165] Configuration store is the platform `config` schema: PII-free, one per institution.
- [G166] Product configuration is a JSON Schema per ABS (Contract 9); every schema requires:
  - `version`
  - `inferenceGateField`
  - `autonomyLevel`
  - a published range for every numeric field
- [G167] The ABS defines which parameters FI staff may set; whether activation needs approval is the ABS's choice.

### Data Model Principles

- [G168] **P3 – Explicit business date**: assigned once per source with that source's own rule; never re-derive one source's date with another's rule.
  - Link: UTC timestamp → branch IANA zone, then EOD cutoff (before 09:00 local → previous day).
  - CO: UTC − fixed `TermOffset` minutes (no DST).
  - EJ auto-loads: the stored local date.
- [G169] **P4 – Counts are truth, amounts are derived**:
  - Denomination detail stores counts and a `denomination_id`; amounts are persisted computed columns.
  - For CO tenants with `Cash_Mode = Amount`, counts = amount ÷ face value, rounded, residual kept in `amount_residual`; `Bill_Count` tenants already give counts.
- [G170] **P5 – Tenant keying**: `tenant_id` leads every primary key (pre-tenant lookups and staging keys excepted) and is on every row, even though tenants are separated by database and credential.
- [G171] **P6 – Idempotent, source-keyed ingestion**:
  - Natural key `(source_instance_id, source_table, source_pk)`; replays upsert.
  - Source identities are per database, not global (Link `cfm_journal.id`, CO `TenantId = 100`).
  - Never key on payload hash.
- [G172] **P7 – Identity resolution**: resolve identities through alias tables with validity dates; `*_source_xref` is the single resolution point (one device has four ids in Link; a CO terminal can change `TermId`).
- [G173] **P8 – Versioned config**: config is versioned with defaults and explicit precedence; rule assignments and recipients are versioned rows in CI. Exclusive rule types resolve to exactly one rule per target, falling back to a tenant default rule.
- [G174] **P12 / decision G – Registered origin**: every value has a registered origin (source column, CI derivation, user entry, or not available; lineage register Appendix A). Source-fed columns need a registered origin.
  - A value with no source is stored as NULL with a reason, never imputed silently.
  - "Not available" columns are NULL plus a `*_source` or quality flag so pages exclude rather than rank as zero.
- [G175] Every feed run is reconciled against its source (§5.3).

### Schema & Table Reference

Tables referenced across the design: `cash.device_daily_activity`, `cash.device_daily_activity_denom`, `health.downtime_episode`, `health.device_error_event`, `ref.location_hours`, `ref.error_code`, `cfg.rule`, `cfg.rule_assignment`, `cfg.rule_alert_recipient`, `cfg.rule_replenish_schedule`, `acc.app_user`, `acc.user_role`, `acc.user_location_access`, `acc.service_provider_model`, `audit.audit_log`.

#### ref

- [G176] Tables: `ref_tenant`, `ref_tenant_external_key`, `ref_location`, `ref_location_source_xref`, `ref_location_hours`, `ref_device`, `ref_device_model`, `ref_error_code` (per-model error catalog), `ref_device_source_xref`, `ref_device_bin_profile`, `ref_device_link`.
- [G177] `ref_location` is self-referencing via `parent_location_id` (hierarchy/region) with `location_type`.
- [G178] `ref_device` has `location_id`, `device_model_id`, `device_type_code`.
- [G179] `ref_device_bin_profile` PK = (`device_id`, `bin_no` tinyint, `valid_from` date); carries `denomination_id` smallint (time-versioned bins).
- [G180] `ref_device_link` links parent→child device (coin to TCR) with `effective_from` datetime.

#### cash

- [G181] `cash_device_inventory_current` is 1:1 with device, with `_line` children.
- [G182] `cash_inventory_snapshot` PK = (`device_id`, `business_date`, `snapshot_kind`), where kind covers EOD/SOD; `_line` children.
- [G183] `cash_device_daily_activity` PK = (`device_id`, `business_date`), with `_denom` children.
- [G184] `cash_location_daily_activity` PK = (`location_id`, `business_date`, `device_family`), with `cash_location_daily_denom` children (branch rollup).
- [G185] `cash_cash_order` (PK `cash_order_id` bigint, FK `device_id`) with `_line` children.
- [G186] `cash_replenishment` (PK `replenishment_id` bigint, FK `device_id`, FK `cash_order_id`) with `_line` children; fulfils orders.
- [G187] `cash_device_projection` is 1:1 with device.

#### health

- [G188] `health_downtime_episode` (PK `episode_id` bigint, FK `device_id`); `ended_at` NULL means the device is down now.
- [G189] `health_device_error_event` references `ref_error_code`.
- [G190] `health_device_status_current` is 1:1 with device.

#### fcst

- [G191] `fcst_model`, `fcst_model_selection`, `fcst_run` (PK `run_id` bigint, FK `model_id`).
- [G192] `fcst_device_forecast` PK = (`run_month` date, `run_id`, `device_id`, `forecast_date`).
- [G193] `fcst_device_forecast_denom` (denomination split per run), `fcst_device_forecast_weekly` (weekly archive), `fcst_device_forecast_denom_current` (current split per device).

#### cfg / ops

- [G194] `cfg_rule` (PK `rule_id`, `rule_type`, `is_active` boolean).
- [G195] `cfg_rule_assignment` (FK `rule_id`, `target_kind`, `target_id`).
- [G196] `cfg_rule_replenish_schedule` (0..1 per rule), `cfg_rule_alert_recipient`, `cfg_schedule_calendar`.
- [G197] `ops_device_rule_state` (rule evaluated per device) → 0..1 open `ops_breach` (PK `breach_id` bigint, FK `rule_id`, FK `device_id`, `outcome`) → `ops_alert_dispatch` (alert outbox).
- [G198] `ops_service_record` per device with `ops_service_record_attachment` files.
- [G199] `ops` also holds user-entered balances and the recompute queue.

#### acc

- [G200] `acc_app_user` (PK `user_id`, `host_subject`), `acc_user_role` (0..1 CI role per user), `acc_user_location_access` (PK `user_id`, `location_id`).
- [G201] `acc_service_provider`, `acc_service_provider_model`, `acc_service_provider_user`.
- [G202] Also includes the bootstrap role rule.

#### ingest

- [G203] `ingest_source_instance`, `ingest_feed` (PK `feed_id`, FK `source_instance_id`, `extract_mode`), `ingest_feed_checkpoint`, `ingest_run` (PK `run_id` bigint, FK `feed_id`), `ingest_quarantine`, `ingest_ej_txn_type_map` (EJ code map per source instance).
- [G204] `ingest_reconciliation` PK = (`run_id`, `business_date`, `measure`, `device_id`).

### Users, Roles & Access Model

#### User attributes and profile

- [G205] User attributes: email (case-insensitive sign-in lookup), name, avatar initials, phone, role, Branches/Sites.
- [G206] Branches/Sites is either "All branches / sites" (user has *enterprise access*) or a list of branches, each with its region.
- [G207] Profile user lookup is by signed-in email, case-insensitive.
- [G208] Email is an attribute, never a key.
- [G209] `phone` is a CI-owned optional profile field (Q25).
- [G210] Service Provider has a set of serviced device models (from host system).

#### `acc.app_user`

- [G211] `UNIQUE (tenant_id, host_system, host_subject)`; `host_system` = 'kbop'; `host_subject` = KBOP `user_id` (`https://kinective.app/user_id`), VARCHAR(128).
- [G212] `auth0_sub` is a secondary, non-unique lookup (it changes when an FI moves a user to another connection); never key on `sub`.
- [G213] `user_type` ∈ `FINANCIAL_INSTITUTION_USER | PARTNER_USER | KINECTIVE_EMPLOYEE | SYSTEM_ADMINISTRATOR`.
- [G214] `email` is lower-cased, an attribute not a key; non-unique index `(tenant_id, email)`; non-unique index `(host_system, host_subject)`.
- [G215] `kbop_roles` JSON is an audit-only snapshot at last login.
- [G216] `display_name` VARCHAR(100) from access-token `full_name`, refreshed at each session start.
- [G217] A claim longer than its `acc.app_user` column → deny.

#### Roles, capabilities, and location access

- [G218] `acc.user_role`: PK `(tenant_id, user_id)`, `ci_role` ∈ `admin | user | service_provider`, versioned via `valid_from`/`valid_to` + history table. No row = no access.
- [G219] `acc.user_capability (tenant_id, user_id, capability = 'administer_users', granted_by NULL, granted_at)` is separate from `user_role`; versioned like a role (a revoked capability is not re-granted at next sign-in).
- [G220] `acc.role_mapping (host_system, host_role, tenant_id NULL, grants)`; grants = `manage_ci_users` | `ci_role:<role>` (future). R1 has one bootstrap row.
- [G221] `acc.user_location_access`: PK `(tenant_id, user_id, location_id)`; `source` = `ci_admin` (R1) | `kbop_claim` (future).

#### Service providers

- [G222] `acc.service_provider (provider_id PK, host_entity_ref NULL = KBOP partner_id, name, status)`.
- [G223] `acc.service_provider_user` PK `(provider_id, user_id)`.
- [G224] `acc.service_provider_model` PK `(provider_id, tenant_id, device_model_id)` with `source`.

### Rules, Schedules & Alerts

#### Shared behavior

- [G225] Rule/schedule entities (maintenance, proactive service, acceptable discrepancy, vault minimum, replenish schedule) all support add, edit, delete.
- [G226] Rule `name` maxLength 100.
- [G227] Recipient emails are entered as chips; validated and de-duplicated; recipients need not be existing users.
- [G228] Alert time: HH:mm in client local time.
- [G229] Alert frequency options: Every day, Once a week, Every 2 weeks, Once a month.

#### Rule types

- [G230] **Preventative maintenance rule**: name, 'notes moved' number, assigned devices, recipient emails, alert frequency, alert time.
- [G231] **Proactive service rule**: name, rule type (Severity | Error Code), severity (Low/Medium/High), frequency over 7 days (min 1), assigned devices.
  - Error Code type: one or more trigger error codes selectable, grouped by assigned devices' models.
- [G232] **Acceptable discrepancy rule**: name, acceptable dollar amount, assigned devices.
- [G233] **Vault minimum rule**: name, minimum dollar amount, assigned branches.
- [G234] **ATM replenish schedule**: name, frequency (Daily/Weekly/Every 2 weeks/Monthly), scheduled day of week (disabled when Daily), per-denomination note counts with computed values and totals, assigned ATMs.

### Settings & Thresholds

#### Setting ranges

- [G235] Downtime threshold: 30–4320 min, step 30.
- [G236] Dispense-exceeds count: 1–30.
- [G237] Average discrepancy threshold: currency input.
- [G238] Overstock lookback: 14–180 days.
- [G239] Days-until-empty (Branch Cash Level Status): 1–10.
- [G240] Bill acceptor days-until-full: 1–10.
- [G241] Unscheduled order threshold: 0–15.
- [G242] Unscheduled order cost: $0–$1000, step $25.
- [G243] Cost-of-funds/insurance inputs: min 0, step 0.25, '%' adornment.

#### Thresholds that drive flagging

- [G244] Configurable thresholds drive flagging: downtime threshold, notes-moved threshold, error frequency threshold (7-day window).
- [G245] `imbalanced` flag when left/right usage differ by more than `side_imbalance_pct`.
- [G246] Uptime is clipped to branch business hours; shown as `n/a` when the branch has no hours (§8).

#### Configuration payload

- [G247] Configuration: `values` keyed by setting key per `schemas/config/product.v1.json`; `fields` describe `key`, `type`, `default`, `minimum`, `maximum` (null where range open), `step`.
- [G248] `ConfigurationCandidate` = `{baseVersion, values}`.

#### Open questions

- [G249] Configurable thresholds are expected in Settings, but the branch cash variance threshold (20%) and branch rebalance target days (14) have no Settings requirement row (OQ-024).
- [G250] Undefined: "minimum working balance floor" for rebalancing target (OQ-008).
- [G251] Undefined: forecasting method for predicted usage, days until empty/full, projected to run empty (OQ-009).

### Service Record Validation

- [G252] Service Date is required.
- [G253] Upload file types limited to pdf, doc, docx, jpg, png.
- [G254] Attachment `contentType` allow-list: PDF, DOC, DOCX, JPEG, PNG; attachments carry `sizeBytes` and malware `scanStatus`.
- [G255] `technicianName` maxLength 100; service-record `notes` maxLength 2000.
- [G256] `lastServiceDateOnly` flag is true when last service is a seeded date-only record.

### API Contract Schemas

#### Cross-cutting conventions

- [G257] Every string field of the API contract carries `x-pii` (true/false). Path/query/enum schemas carry `x-pii: false`; PII-bearing fields must be annotated accordingly.
  - PII-true examples: `technicianName`, service `notes`, `Attachment.fileName`, user `displayName`/`email`/`phone`, rule alert `recipients`.
  - Non-PII (`x-pii: false`) examples: `errorCode`, `severity`, `description`, `occurredAt`.
- [G258] Counts non-negative: note `count`/`noteCount` `minimum: 0`.
- [G259] Nullable-metric convention: metrics unavailable due to missing data are `null` (e.g. `uptimePct` null/"n/a" without branch hours; `daysUntilFull` null for ATMs; `errors30d` proactive tab only).
- [G260] `alertLocalTime` pattern `^[0-2][0-9]:[0-5][0-9]$`; `timezoneId` nullable.
- [G261] Alert `cadence` and schedule `frequency` enum `[daily, weekly, biweekly, monthly]`; `daysOfWeek` enum `[sun..sat]`; `anchorDate` nullable date; alert `recipients` are `format: email`.

#### Shared types

- [G262] `Money`: string (not number), USD, up to 4 decimals (DECIMAL(19,4)), pattern `^-?[0-9]{1,15}(\.[0-9]{1,4})?$`, e.g. `14880860.9000`; the page formats it.
- [G263] `AsOf`: required `at` (date-time) and `basis` (`live|last_eod`). ATMs show the last approved EOD (`last_eod`) with its time.
- [G264] `TenantRef`: `tenantRef` (opaque selector for `CI-Tenant`), `name`, `status` (`active|frozen`).
- [G265] `Session`: `userId`, `displayName` (nullable, PII), `ciRole` (`admin|user|service_provider|null`; null for a bootstrap user administrator with no CI role), `canAdministerUsers` (admin, or bootstrap rule), `hasEnterpriseAccess`, `tenant`, `readOnly` (true when tenant frozen), `configVersion`.
- [G266] `LocationRef`: `locationId`, `name`, `kind` (`region|branch|site`). `Location` adds `parentId` (nullable) and `deviceCounts` (`atm`, `tcr`, `tcd`).
- [G267] `DeviceRef`: `deviceId`, `name`, `type` (`atm|tcr|tcd`), `model` (nullable), `branch` (required), `region`.
- [G268] `AppliedFilters`: `locationId` (integer|null), `deviceType` (`both|atm|tcr`).

#### Inventory and breakdowns

- [G269] `InventoryItem`:
  - `kind`: `region|branch|site|device|unlinked_coin`.
  - Required: `kind`, `name`, `cash` (Money), `asOf`.
  - Optional: `location`, `device`, `devices` (integer|null), `dataQualityFlag` (nullable, e.g. `unlinked_coin`).
  - A TCR with linked coin dispensers has "(+ coins)" in its name.
- [G270] `DenominationBreakdown.lines[]`: `denominationId`, `label` (e.g. `$100`), `count` (null for unsorted rows with no counts), `amount` (Money).
- [G271] `DailySeries`: `series[]` of named point series (e.g. replenishments, orders, planned, deposits, dispenses, sod, dispensed); `date` is set when the response is a one-day breakdown; breakdown series carry the region or branch/site `item` (`LocationRef`).

#### Trends, usage, and classification

- [G272] Day-level trend points include `date, total, devices, reportingDevices`; a day with `reportingDevices < devices` is marked as incomplete.
- [G273] Trend series items require either `location` or `device` (`anyOf`), one line per region/branch/device of the current drill level.
- [G274] `Quadrant` and `imbalanced` classification fields on `TcrUsageRow`; usage percentages (`leftSideUsagePct`, `rightSideUsagePct`, `accessUsagePct`) nullable.

#### Replenishment, flagged ATMs, and heat map

- [G275] Replenish orders are classified scheduled/unscheduled against the device's replenish schedule (§7.4); rejected and superseded orders are excluded.
- [G276] Replenish summary requires `flaggedAtms, atms, totalOrders, scheduled, unscheduled, unscheduledCost, configVersion`.
- [G277] Flagged ATM items: `device, region, scheduleName (nullable), scheduledDay (nullable), totalOrders, scheduled, unscheduled`.
- [G278] Heat map items: `location, latitude (nullable), longitude (nullable), deposits, dispenses`.

### Exports (CSV)

- [G279] **Usage report CSV** columns: Device, Type, Model, Connected to Hub, Communication Mode, Branch, Chart Group (quadrant), Transactions, Notes Moved, Downtime %, Left/Right/Access Usage %, L/R Imbalanced, Severity 3 and Severity 2 error counts, most common Severity 3 and Severity 2 error. Include scope and period metadata.
- [G280] **Deposit/Dispense CSV** columns: Date, Device, Branch, Denomination, Deposited, Dispensed, Net.
  - Includes a per-device daily 'Total (all denominations)' row and scope/period metadata.
  - Covers the scoped TCRs and window.
- [G281] **EOD CSV**: one row per date and device (coin merged into linked TCR), denomination columns $100…$0.01.

### Audit, Tenancy & Isolation

- [G282] Audit hash is computed over a canonical form defined by the design (§13), not MySQL's JSON text; the chain head is anchored daily in the locked archive.
- [G283] Per-tenant, per-unit database roles; no tenant credential has any grant on `ci_catalog`.
- [G284] No cross-database reads from tenant procedures (§15).
- [G285] Audit and history triggers remain so every writer is recorded.
- [G286] The `api` account gains table writes on what it changes.

## Security & Compliance

### Scope of Stated Security Requirements

- [G287] RBAC is the only stated security requirement in the source; no other security NFRs, audit logging, retention, privacy requirements, test strategy, acceptance process, or control-to-evidence mapping are defined (OQ-005).
- [G288] No regulatory statements, risk register, or non-functional targets exist in the sources; none may be invented.
- [G289] The authentication mechanism is not stated in the source; do not treat that absence as a decision.
- [G290] Open questions: Service Provider access to Profile (OQ-027); "enterprise access" definition (OQ-007); user/role provisioning ownership (OQ-002, OQ-023).

### Roles & Access Control

- [G291] Role model: `admin`, `user`, `service_provider` (`REQ-CI-ROLE-001`–`003`); plus the `bootstrap_user_admin` capability (not a role, see below). `ciRole` accepts `admin`, `user`, `service_provider`; `null` removes access.
- [G292] `userType` values: `FINANCIAL_INSTITUTION_USER`, `PARTNER_USER`, `KINECTIVE_EMPLOYEE`, `SYSTEM_ADMINISTRATOR`.
- [G293] No CI role row means no access. A user with no CI role is refused with 403 `no_ci_role`.
- [G294] **Admin**
  - All analytics pages ("My institution" navigation) plus the Admin section incl. Settings.
  - Not restricted by branch/site; not model-scoped (sees all device models).
  - Settings, rules, and service-provider models are admin only.
  - Profile: admin and user only.
- [G295] **User**
  - All analytics pages; no access to the Admin section or Settings.
  - Analytics scoped to assigned branches/sites (`locationIds`); not model-scoped.
- [G296] **Service Provider**
  - Only the TCR/TCD Maintenance Status and TCR/TCD Usage and Health pages are visible (`REQ-CI-ROLE-003`).
  - Navigation hides all other analytics pages and the Admin section.
  - Navigating to any other route redirects to TCR/TCD Maintenance Status.
  - Device visibility is limited to devices whose model is in the provider's serviced models (`ServicedModels.deviceModelIds`), supplied by the host system; applies to both TCR/TCD pages.
  - **Fail-closed**: no serviced models means no devices shown (`REQ-CI-ROLE-004`).
  - May read global catalogues only; no tenant data.
- [G297] **Scoping summary**
  - Branch/site scoping applies to Users; none for Admins (`REQ-CI-ROLE-001/002`).
  - Device-model scoping applies to Service Providers; all other roles see all devices.
- [G298] `hasEnterpriseAccess` is assignable by Admin only; profile `allBranches` is true with enterprise access.
- [G299] CI is master for roles and scope in R1 (`user_role`, `user_location_access`, `ci_catalog.service_provider_tenant`, `service_provider_model`).
- [G300] Profile lookup is by signed-in email, case-insensitive; the profile page is fully read-only (`REQ-CI-PROF-001`).

### Bootstrap User Administration

- [G301] A KBOP `FIUser_UserAdmin` may list users and set role and location access only for their own FI.
- [G302] Match the role name exactly (never a prefix, never the `role` claim), with `user_type = FINANCIAL_INSTITUTION_USER` and `entity_type = FI`.
- [G303] The rule grants only the user-administration capability, not the `admin` role: `ci_role` stays NULL, the session reports `ciRole` null and `canAdministerUsers` true. The user sees no cash data unless a CI admin also grants a role.
- [G304] Covers roles and location access only; enterprise access and service providers stay with the `admin` role.
- [G305] Applied by ci-service at session start; the contract names it `bootstrap_user_admin`.
- [G306] Session with no CI role and no bootstrap user-admin capability → 403 `no_ci_role`; a bootstrap admin gets `ciRole` null and `canAdministerUsers` true.
- [G307] Never authorize on KBOP's `role` claim (the alphabetically-first of `roles`); `kbop_roles` is for audit only.
- [G308] **Last admin**: a tenant must always keep at least one user who can administer CI users. Removing or changing the role of the last `admin` (with no bootstrap user administrator remaining) is refused with 409 `last_admin`. Recovery is an audited support action under §11 staff rules.

### Partner and Kinective Staff Access

- [G309] Partner (service provider) users must select a tenant via the `CI-Tenant` header.
  - Missing header → 409 `tenant_selection_required`.
  - The tenant must be among those granted in `ci_catalog.service_provider_tenant` (selection never widens access); one tenant per session.
  - Granted tenants whose DB is unreachable are omitted from the selectable list.
  - Partner → tenant is chosen via CI's tenant switcher, which requires a granted partner → tenant grant.
- [G310] `service_provider_user` is derived from the token (`entity_id` = partner) and checked against an active `service_provider` row; maintained by hand only for CI-local providers.
- [G311] FI users sending `CI-Tenant` are refused with 403 `tenant_not_granted`.
- [G312] Kinective staff (`SYSTEM_ADMINISTRATOR`, `KINECTIVE_EMPLOYEE`) get no FI data by default.
  - Optional support access to one tenant (reason, time limit, audit row) is open (Q26).
  - Staff tokens carry `entity_type` `SYSTEM` or `KINECTIVE` and no `entity_id`.

### Authentication & Token Validation

- [G313] Every call carries the shell's Auth0 bearer access token (OIDC token from the KBOP shell, Contract 16, carrying `institutionId`, `partnerId` where relevant, roles and scope); there is no server-side session.
- [G314] Crossroads authentication for ABS frontends uses bearer tokens (per `SRC-XR-MFE-001`).
- [G315] Every call runs §11 token validation steps 1–5 in ci-service before any tenant query; CI's layer requires `exp` and runs steps 2–5.
  - Validate the bearer token: RS256 against the Auth0 tenant JWKS (cached, refreshed on unknown `kid`, fail closed if unavailable); signature check via the template's server library.
  - `iss` ∈ configured issuers of the environment's Auth0 tenant (canonical `https://<tenant>.us.auth0.com/` and, during migration, the custom login domain; both share JWKS).
  - `aud` = explicitly configured audience per environment (candidates: CI API identifier, KBOP `api.kbop`; Q48 undecided).
  - `exp`/`iat` with at most 60 s clock skew.
  - Claim shape: `FINANCIAL_INSTITUTION_USER` and `PARTNER` for `PARTNER_USER`, each with non-empty `entity_id`; `SYSTEM` or `KINECTIVE` with no `entity_id` for staff. Any other combination or missing claim → deny (KBOP's login action can succeed without claims when its user-service is down).
  - Tenant `status` is `active` or `frozen`; a frozen tenant is served read-only; any other status is refused.
  - A 15-character `entity_id` is converted to 18-character form (Salesforce checksum suffix); any other length → deny.
- [G316] Authorization check order: session, role and scope first, then idempotency replay, then configuration-version check.
- [G317] Role names in endpoint contracts are enforced per endpoint via `x-ci-roles`.
- [G318] Nothing depends on database session or connection state.

### Tenant Isolation

- [G319] A token from one tenant must never reach another tenant's data.
- [G320] Tenant is derived only from token claims (FI users) or the grant-checked `CI-Tenant` header (partner users), never from client-supplied parameters.
- [G321] Isolation is structural: database/credential per tenant, with `tenant_id` on every row so a routing bug reaching the wrong database finds no matching tenant.
- [G322] One database credential per institution per deployment unit, brokered from the platform secret store, so a mis-routed connection fails at authentication.
- [G323] Do not hold, cache or display another institution's data in any store, prompt or view; aggregate benchmarks only if anonymized by design and approved by Legal.
- [G324] Frozen tenants are read-only; writes are rejected with 403 `tenant_read_only`.
- [G325] Verification requires a cross-institution isolation test (Step 11); the definition of done is seven go-live gates.

### Access Scoping (Fail-Closed)

- [G326] Identity is referenced, not stored (P9): CI stores host ids, not credentials.
- [G327] Scope is never a client parameter: ci-service binds the session user to scope views (§11).
- [G328] Page queries must join the views `acc.v_user_device_scope`, `acc.v_user_location_scope`, and `acc.v_user_rollup_scope` on the caller's `user_id`; the views are derived from the `acc` tables.
- [G329] No scope rows means no data (fail-closed).
- [G330] Out-of-scope device/location resources return 404 (not 403), identical to non-existent, to avoid revealing existence.
- [G331] Filtering SSE notifications by scope is access control (Legal review with §11).
- [G332] Exports run under the requesting user's scope.
- [G333] The tenant copy of ingest source-instance data is writable only by the ingest role.

### Data Protection & PII

- [G334] No end-customer PII (P10): no member, account or card data in any ingested column.
  - Staff data is limited to what a story needs (listed in §13.1).
  - Source free text is excluded by a per-feed allowlist.
  - User uploads are limited by the attachment rule in §13.
- [G335] Fields carry an `x-pii` flag; PII classification is mandatory per field. Personal data (e.g. `displayName`) is `x-pii: true`; non-personal fields are explicitly marked `x-pii: false`.
- [G336] Alert recipients need not be existing users (`REQ-CI-SET-002`); flag in security review.
- [G337] Prohibited in the repository: secrets, credentials, uncontrolled production data, personal data. Only non-secret values belong in `deploy/`.
- [G338] Sample and example data must be synthetic/fictional (GOV-CI-006); never real member names, account numbers, or other end-customer data.

### Uploads, Attachments & Exports

- [G339] Service-record file upload types are limited to pdf, doc, docx, jpg, png (`REQ-CI-TDH-005`); flag in security review.
- [G340] Uploaded attachments are scanned (`pending → clean | rejected`) and restricted to allowed content types; attachments are not served until scanned clean.
- [G341] Exports are readable only by the requesting user and run under the requesting user's scope.
- [G342] Export downloads are short-lived links, with explicit expiry, to files in the tenant's own bucket.
- [G343] Export file retention needs Legal review.

### Audit Logging

- [G344] The audit log lives in the `audit` schema (§13), `audit.audit_log`.
- [G345] Settings and access changes write `audit.audit_log` entries with before/after values.
- [G346] Exports are audit-logged (action `export`) with scope and period.
- [G347] Support recovery actions (e.g., last-admin recovery, staff tenant access) are audited under §11 staff rules.

### Legal & Compliance Review

- [G348] Compliance topics carry a Legal-review notice. Kinective Legal review applies to compliance items (Q11 retention, Q26 staff access, Q39, Q46, Q54, Q56) and accessibility claims (OQ-021).
- [G349] Legal review is required before relying on, or selecting as Astra context: tenant isolation, fail-closed access scoping, staff identity data/staff-data handling, retention, isolation and benchmark rules, and personal-data rules.
- [G350] Legal review is also required for the audit-hash and DB-logic changes (§11, §13).
- [G351] Architecture files marked "Legal review required" must not be relied upon (nor any later legal/compliance/regulatory content) until Kinective Legal review is complete (DEP-010).
- [G352] Architecture-owner approval is a design approval, not a legal one.

## Testing & Quality Expectations

### Core Principles

- [G353] Tests are written with the feature in the same merge request (DEC-030); nothing is tested ahead of the code that ships it (no test-only queries, no shared scenario sets).
- [G354] Every acceptance criterion maps to at least one automated test at a named level, naming the data it runs on and the file (in the code repository) it goes in. This is the R1 harness verification obligation (DEC-024).
- [G355] A criterion no level can test (e.g. needs a real bank system) must say so, state why, and name the blocking open question.
- [G356] Do not describe manual steps where an automated level exists; manual checks are allowed only for what no level covers, with the reason stated.
- [G357] Business logic in services must have unit tests.
- [G358] A cross-institution (tenant) isolation test is mandatory.
- [G359] Test data is synthetic only; no production, bank or personal data anywhere, including screenshots and logs.
- [G360] Open items tracked in the spec (e.g. §16 Q16 `daysUntilFull` for ATMs, §16 Q47 open config ranges) are implemented as nullable until resolved.
- [G361] No broader test strategy exists in the sources beyond the R1 harness (DEC-024) and its audience rules (DEC-031).

### Spec and Test-Case Documentation Requirements

- [G362] Specifications carry a `## Verification` section using `shared/templates/spec-verification-template.md`.
- [G363] Test cases use `shared/templates/test-case-template.md`, with the fields: level, data, signs in as, automated in.
- [G364] Specs and test cases name: test levels, seeded users, seed sets, test data the test creates, and simulator behaviours/manifests.
- [G365] Spec and test-case stages (and any flow producing acceptance criteria, specifications, test cases, or work items with acceptance criteria) attach the Test Harness Context Pack (`docs/test-harness-context-pack.md`; `astra.yaml` `test_harness_context_pack`) alongside the Architecture Context Pack.
- [G366] Ingestion specs name the behaviour (by manifest name) per criterion and the expected outcome (read, staging effect, or quarantine reason code of §5.1); the test asserts the manifest's expected outcome.
- [G367] UI specs: the states table (loading, empty, error, permission) maps to frontend unit tests; permission rows map to seeded users.
- [G368] Rule/flag tests make their own cases on the seed sets.

### Test Levels

Pick the lowest level that proves the criterion; add a higher level only for what the lower level cannot show. Levels are JUnit tags (Gherkin `@e2e` for API features), selected by test commands and pipeline lanes. Three core levels exist: unit (no database), integration (real seeded database), end to end (API, job through the scheduler, ingestion, browser); contract and connector levels cover external shapes.

- [G369] **Unit**: no DB/network (parsing, calculations, mappings, decisions, what a view shows for given API answers).
  - JUnit untagged in `services/<module>/src/test/kotlin/`; Vitest in `frontend/src/**/*.test.tsx`.
  - Run: `dev/ci.sh test-unit`, `dev/ci.sh test-frontend`.
- [G370] **Integration**: shipped code against a real seeded DB (repository SQL, use-case transaction, job result, constraints, triggers, views, grants, scope, tenancy).
  - JUnit `@Tag("integration")`.
  - Run: `dev/ci.sh test-quick` (`quick` set), `dev/ci.sh test-db` (`small`, `offboard` sets).
- [G371] **End to end**: through the shipped entry point.
  - API endpoint as signed-in user (Cucumber, seeded data, mock KBOP tokens); job via scheduler; ingestion via connector route + simulators; page via browser (Playwright).
  - `@Tag("e2e")` tests and `features/*.feature` in the service; `frontend/e2e/*.spec.ts` for browser.
  - Run: `dev/ci.sh test-quick` (API, jobs); `dev/ci.sh app` then `dev/ci.sh e2e` (browser); sources lane (ingestion).
- [G372] **Contract**: verifies the source still has the shape CI reads. Located in `tests/contracts/<source>/`; run `dev/ci.sh test-contracts`.
  - Covers four cases: present, missing, retyped, new field.
  - Guards simulators against drift.
- [G373] **Connector**: verifies what a bank-side connector reads and refuses. Located in `connectors/<connector>/src/test/`; run `dev/ci.sh test-connector`.

### Pipeline and Merge Request Rules

- [G374] Each level has its own test command and pipeline lane.
- [G375] A merge request runs the levels its changes reach (unit for every change except documentation); `main` runs all levels.
- [G376] CI runs on merge requests, including a typecheck job (!32).
- [G377] A page's merge request measures its endpoint's time on the `large` set and quotes it: p95 < 2 s warm, on a host with no other workload.

### Seeded Users

Name a seeded user in the test; never invent users or tenants.

- [G378] `t1-admin` (tenant 1, Admin, whole tenant): default for admin behaviour.
- [G379] `t1-scoped` (tenant 1, User with assigned branches): scope; sees only those branches' devices/locations.
- [G380] `t1-enterprise` (tenant 1, User with enterprise access): sees whole tenant.
- [G381] `t1-sp` (tenant 1, Service provider with two device models): SP pages; no inventory.
- [G382] `t1-sp-none` (tenant 1, Service provider with no models): provider sees nothing.
- [G383] `t1-norole` (tenant 1, no CI role): refused with 403 `no_ci_role`.
- [G384] `t2-admin` and other `t2-` users (tenant 2): tenant isolation; tenant 1's token never reaches tenant 2.

### Seed Sets

- [G385] `small` (tenants 1, 2): daily dev; integration tests.
- [G386] `quick` (tenants 1, 2): fast e2e API tests in the MR lane (users of `small`, 14 days).
- [G387] `roles` (users of 1, 2): access and scoping tests.
- [G388] `offboard` (tenant 4): offboarding and re-onboarding tenancy.
- [G389] `large` (tenant 3): page timings.

### Test Data, Time, and Email

- [G390] Expected figures (device counts, current cash, scope sizes) come from `dev/seed/sets.json` (verified by the seed check); quote from there, not from a page.
- [G391] Feature data: a test creates the data its criterion needs on top of a seeded set (restoring what it changes), with a case on each side of the rule's threshold; no shared scenario set. Expected values are hand-computed from the architecture's rule and written in the test.
- [G392] Time: the seed reference date is 2026-10-26. Time-dependent tests fix time (services via the controlled clock, DB via session timestamp); never read real time.
- [G393] Email: outgoing email is captured by Mailpit; assert on the captured message, never a real mailbox.

### Ingestion, Simulators, and Stand-Ins

- [G394] Ingestion criteria are tested with the harness source shapes and simulator behaviours.
- [G395] A behaviour the simulators don't produce yet is added to `source-shapes.md` first.
- [G396] Local adapters of CI's own platform-service interfaces are used for dev and tests, so no stand-in of the Config Service API is needed.

### Frontend / UI Testing

- [G397] Screens are built against the unit level first.
- [G398] To see a screen against the real API/seed data, use frontend mode (`dev/ci.sh frontend-watch`, `CI_FRONTEND_DEV=1 dev/ci.sh app`).
- [G399] Validate UI adherence to Prism with a designer (per `SRC-MTG-PRISM-001`).

### Prism Adherence Check (`prism-audit`)

- [G400] Defined in `prism-build-stage-pattern.md`. It is **advisory**: it reports on every agent edit and every merge request and blocks nothing.
- [G401] Checks: unknown/primitive token, hardcoded colour or length, hand-built control where a Prism component exists, colours ignoring dark mode, sizes ignoring density.
- [G402] It becomes a merge gate only after its rules are rebuilt from `SRC-PRISM-UI-001` and reviewed by the product design owner, who also sets severities (DEC-020).
- [G403] Three current rules (load-order, theme-and-density-placement, component-props) were written against the Claude Design kit and flag correct code against published packages. If a finding contradicts `prism-design-rules.md` or exported package props, follow those, leave the code, and note the finding in the handover.
- [G404] Human review is limited to what the check cannot judge: composition and content against the product Figma frame, template choice, and copy.

### Audience and Scope of the Harness

- [G405] The developer harness (lanes, stand-ins, dev sign-in, seeded data) is for developers' own verification before merge; harness tests are part of each development story (DEC-031).
- [G406] The harness covers developers' tests only. QA does not test on or rely on the harness; QA verifies the merged, deployed product in a real environment against requirements and acceptance criteria.

## UI/UX & Accessibility

### Prism UI Layer: Baseline and Authority

- [G407] Prism 2.0 is the UI layer for every screen specified or built for Cash Intelligence, against release 3.0.0 (DEC-017, proposed; the prototype is not represented). The Crossroads TDD requires the Prism 2.0 React library (`@kinective/prism-react`) for every ABS frontend.
- [G408] Prism baseline (proposed, OQ-019): specify against Prism 3.0.0 components; build on the template's vendored Prism copy until the DEC-023 switch, then on the first qualifying release (React 19 support, rail-panel Sidebar, matching `crcommons-mfe-web`) from JFrog Artifactory (`kux-npm-dev-local`, access token required). All `@kinective` packages must be on the same version.
- [G409] Prism 2.0 (`SRC-PRISM-UI-001`, Prism repo, `monorepo` `8c4c80bb`) is authoritative for the UI layer: tokens, components and their status, agent rules, accessibility targets, naming, package access. It is not a source of CI product facts.
- [G410] Source precedence:
  - `SRC-PRISM-UI-001` wins over `SRC-CLAUDE-PRISM-001` (Claude Design artifact) and `SRC-DOC-PRISM-001` (Word doc) where they differ.
  - The Figma file `SRC-FIGMA-PRISM-001` is Prism's design source of truth but is not ingested (not readable by Astra); its values reach the repo only via `SRC-PRISM-UI-001`.
  - The reference build (`SRC-CLAUDE-PRISM-001`) is ahead of published packages; use it only for the Figma-only component list and page templates.
  - The relationship/precedence between a product Figma file and Prism is defined in `SRC-DOC-PRISM-001`.
- [G411] Curate Markdown for UI guidance rather than ingesting Figma; validate adherence with a designer.
- [G412] Exclude from UI guidance and from any ingestion: the legacy Prism v0.1 steering file in the ESP repo and the `cash-analytics` prototype styling (they contradict Prism 2.0).
- [G413] Prism template/component mapping per screen is a proposal pending approval (OQ-017).
- [G414] Open items: Q60 (Prism React and React 19); OQ-016 (whether Current Device Inventory summary cards follow the Device Type filter).

### Prism Agent Documents

- [G415] Prism's agent documents (`AGENTS.md`, `design.md`, `accessibility.md`, `casing.md`) are carried verbatim as `global/03-engineering-architecture/prism-*.md`.
  - Only a repository preface and front matter are added.
  - Refresh from `SRC-PRISM-UI-001` on each Prism release; never edit locally.
- [G416] Before writing UI, read in order:
  1. `global/03-engineering-architecture/prism-design-rules.md`
  2. The screen spec's "UI layer" section (template and components per region; if absent, stop and ask)
  3. `global/03-engineering-architecture/prism-availability.md`
- [G417] Look up props, parts, and accessibility facts via the Prism MCP tools.

### Prism Packaging, Vendored Copy, and Switch Criteria

- [G418] Frontend CI uses the vendored Prism copy from the Crossroads ABS micro-frontend template (`web-app/vendor/prism`), as shipped with `@kinective/crcommons-mfe-web` 0.5.0 (DEC-023). Record every further local change in its `PATCHES.md`.
- [G419] The vendored copy reaches CI only through the Crossroads template (DEC-023).
- [G420] Vendored copy's API: `createToastController`, `PrismTheme`, whole-package `@kinective/prism-css` import, rail-panel Sidebar.
- [G421] Published 3.0.0 instead has `createPrismToaster`, `applyPrismTheme`, per-file `tokens/*` and `components/*`, and lacks the rail-panel Sidebar.
- [G422] Switch to JFrog packages (`@kinective/prism-react`, `@kinective/prism-css`, `kux-npm-dev-local`) only when all hold:
  - Published `@kinective/prism-react` supports React 19.
  - It has the rail-panel Sidebar.
  - A `@kinective/crcommons-mfe-web` written against the published API exists.
- [G423] At the switch:
  - Pin one version (the first qualifying published release, replacing 3.0.0 from DEC-017).
  - The pipeline reads JFrog with service-account token `JFROG_NPM_TOKEN`.
  - Expect appearance changes (vendored copy lacks Inter/Figma token values; Ark UI 5.39 vs 5.40).
- [G424] Amends DEC-017 and GR-PAT-002 (`prism-build-stage-pattern.md`, package access and pin): vendored copy until the switch, qualifying release after.
- [G425] Narrow exception to DEC-002 and DEC-019: the vendored copy is used only as Crossroads ships it in the template; the Cash Intelligence prototype stays excluded from ingestion and any other use.

### Prism Component Availability and Gaps

- [G426] 85 of 95 published components are *legacy* (original API, not yet matched to Figma). A legacy component is built with the props its package exports today.
- [G427] 18 reference-build components are not published (e.g., Table bar, Table cell, Table footer, Table header cell, Table row, Sticky action bar, Login, Multi-factor challenge, Password reset).
- [G428] Figma-only components: six AI organisms, seven Workflow organisms, Quick action, Preview header, Detail line, Description item, Choice tile, Choice card, Promo card.
  - Any R1 need requires a stand-in composition of shipped components and a named decision owner (OQ-020).

### Prism Implementation Rules

- [G429] All UI uses Prism 2.0 components and `var(--prism-…)` tokens. Never hardcode colours, lengths, radii, shadows, fonts, or motion.
- [G430] Token layer is loaded once at the app root: six files in order with `prismFigma.css` last; per-component stylesheet imports; font files loaded by the app.
- [G431] Bind the semantic token layer, never a primitive.
- [G432] Never invent a token or component; stop and ask.
- [G433] Mount real components from `@kinective/prism-react`; never use a styled `<button>`, `<input>`, `<select>`, `<textarea>`, or `<table>`; never hand-write `data-scope` or `data-part`.
- [G434] Theme and density are set via `data-theme` and `data-density` attributes; nearest ancestor wins; defaults are light and desktop.
- [G435] One primary action per view; labels are verb phrases; icon-only controls need an accessible name.
- [G436] Fix review findings by role, never by value: choose the semantic token or Prism component; do not match pixels or add suppressions.
- [G437] Follow Prism accessibility rules, design rules, naming/casing, and agent instructions.

### Accessibility

- [G438] Accessibility is not stated as a source requirement. Prism targets WCAG 2.2 Level AA as an authoring target, not a conformance claim (OQ-021).
- [G439] Do not make customer-facing conformance claims without Legal review.

### Charts

- [G440] Source requires thousands abbreviation (k) on the Y-axis and currency-formatted tooltip values on every report page.
- [G441] Prism provides eight series color tokens (`chart/1`–`chart/8`) and rules against decorative chart styling; no chart library or theme is chosen (OQ-018).
- [G442] Chart titles reflect the current scope.
- [G443] Historic EOD: multi-line chart, one line per region/branch/device per current drill level.
- [G444] Overstock: area chart with Start of Day and Dispensed series aggregated per date across current scope.
- [G445] ATM Cash Replenish History: area chart over the selected window, 'Amount Replenished' (actual) vs 'Cash Order Amount' (planned).
- [G446] ATM Usage line chart: daily transaction counts per region/branch/device per current drill level over the selected range.

### Shared Scope, Drill, and Period Behavior

**Scope and drill (ATM Cash Replenish History and ATM Usage)**
- [G447] Pages include ATM devices only.
- [G448] Drill hierarchy: region → branch → device. Region and branch are selected via breadcrumb dropdown pickers; the breadcrumb path shows a count chip at each level.
- [G449] Replenish History: default scope 'All regions'; device is selected by clicking a table row.
- [G450] ATM Usage: default view level is regions; the device level does not drill down further.
- [G451] All panels (cards, charts, tables, maps) react to the selected scope.

**Period**
- [G452] Presets: 30, 60, 90, 120, 180 days; default 90 days.
- [G453] Custom Start/End date pickers override the preset and add a 'Custom' option.

### ATM Cash Replenish History

- [G454] Summary cards (respond to breadcrumb scope and date window):
  - Flagged ATMs: count with warning icon and '> N unscheduled orders' caption.
  - Total Unscheduled Orders: 'across X ATMs in [scope]' caption.
  - Total Cost of Unscheduled Orders: 'N orders x $cost' caption.
- [G455] Table lists only flagged ATMs in scope.
  - Columns: ATM, Branch/Site, Region, Scheduled Day (with schedule name), Total Orders, Scheduled, Unscheduled (emphasized), Status (Flagged chip).
  - Show an empty-state message when none are flagged.
  - Sortable columns: ATM name, Branch, Region, Total Orders, Scheduled, Unscheduled. Default sort: Unscheduled descending. Clicking a column toggles asc/desc.
- [G456] Clicking a row sets scope to that device (region, branch, device); cards and chart narrow to that ATM.

### ATM Usage

- [G457] Geographic map: one circle marker per branch, scoped to the current selection.
  - Marker size and color scale with transaction volume: Low (navy), Medium (teal), High (purple), with a legend.
  - Map auto-fits bounds to visible markers.
  - Popup shows branch name, region, transaction count, device count.
- [G458] Toggle between Heat map and Line chart views.
- [G459] Clicking a line chart point opens a dialog for that date showing Deposits, Dispenses, and Total per item (region/branch/device per level); include a summed Total row when more than one item is shown.
- [G460] Two outlier tables (Bottom 5%, Top 5%); columns: Device, Type, Branch/Site, Total Txns. Low-usage totals use the error color; high-usage totals use the success color.

### Historic EOD and Overstock

**Navigation and controls**
- [G461] Historic EOD drill via breadcrumb dropdown picker menus (region, branch); direct jump to any region/branch; count chip at each breadcrumb level.
- [G462] Overstock: breadcrumb drill region → branch → device; clicking a table row drills to that device; Device Type pill and Period pill; chart and table respect scope, device type, and date range.
- [G463] Changing cost-of-funds/insurance rates updates the Annual Cost card live.

**Tables**
- [G464] Historic EOD denomination table: collapsible; columns Date, Device, EOD Total, each denomination ($100 through $0.01); pagination 10/25/50/100, default 25.
- [G465] Overstock flagged-devices table:
  - Columns: Device, Type, Region, Branch/Site, # Dispensed > SOD (with days analyzed), Avg Discrepancy, Lowest Discrepancy, Highest Discrepancy.
  - All columns sortable; default Avg Discrepancy descending.
  - Pagination 10/25/50/100; empty-state message when none flagged.

### Device Health

**Summary cards and scope navigation**
- [G466] Selecting a summary card highlights it and drives table contents.
- [G467] Region and branch are selected via breadcrumb dropdown picker menus, each with a count chip. Default view level is regions.
- [G468] Search box filters by device, branch, or region name; the table reacts to scope and search.

**Flagged devices table**
- [G469] Sortable and paginated; page sizes 10, 25, 50, 100.
- [G470] Base columns: Device, Region, Branch/Site, plus a per-tab value column (Downtime, Notes Moved, or Errors (7d)).
  - Maintenance tab adds 'Last Service'; Proactive tab adds 'Errors (30d)'.
- [G471] Sortable columns: Device, Region, Branch, and the active tab's value column. Default sort is the value column, descending. Clicking a sortable column toggles asc/desc.
- [G472] Empty-state message when no devices are flagged.

**Service record dialog**
- [G473] Opens on table row click for that device.
- [G474] Fields: read-only Maintenance Type, Service Date (defaults to today), Technician Name, Service Notes, Upload Service Record file (pdf, doc, docx, jpg, png).
- [G475] Service Date is required to submit.

### Usage Health

- [G476] Breadcrumb drill region → branch.
- [G477] Period pill: 7/30/60/90/180 days plus Custom with Start/End date pickers.
- [G478] Gauge, table, and exports respect current scope and period.
- [G479] Quadrant slices and legend chips are clickable and show counts; selecting one reveals the detail table.

**Quadrant detail table**
- [G480] Columns: Device (with 'Imbalanced' warning chip), Branch, Transactions, Errors (clickable when > 0), Uptime %, Downtime (Min), Left Side Usage, Right Side Usage, Access Usage.
- [G481] All columns sortable; default Transactions descending.
- [G482] Imbalanced rows are highlighted.
- [G483] Empty-state message when no TCRs are in the group for the scope/period.

**Error details dialog**
- [G484] Opened by clicking an error badge.
- [G485] Errors are grouped by message, showing Occurrences, Total Downtime (Min), and Error Descriptions.
- [G486] 'View Details' expands to individual occurrences (index, formatted date & time, per-occurrence downtime).
- [G487] Empty-state message when no errors are recorded.

### Settings Controls

- [G488] Downtime slider marks at 30m, 4h, 12h, 24h, 48h, 72h; label formats to hours/minutes.

### Profile Page

- [G489] Avatar (initials), name, role chip (Admin emphasized).
- [G490] Read-only Email, Phone, Role, Branches/Sites fields; no edit controls.
- [G491] Branches/Sites: 'All branches / sites' chip for enterprise access; otherwise one chip per branch with its region.
- [G492] Empty state 'No profile information available' when no matching user.

### Export and Report

**CSV**
- [G493] 'Export to CSV' action; file name `Meridian Bank End of Day Totals Report.csv`.
- [G494] Columns: Date, Region, Branch, Device, Type, End of day total, each denomination ($100 through $0.01).
- [G495] Covers the selected date range.

**Audit report**
- [G496] 'Download audit report' action opens a printable Kinective-branded report titled `{Client} End of Day Totals Report`.
- [G497] Repeating branded header/footer on each printed page.
- [G498] Columns: Date, Region, Branch/Site, Device, Type, End of day total (no denomination columns).
- [G499] Shows period, generated timestamp, and record count.

## Domain & Business Rules

### Source Authority & Content Governance

- [G500] **Requirement baseline:** `SRC-CONF-CIR-001` (Confluence *Cash Intelligence Requirements*, v30): 84 requirement rows across 13 functional areas, plus 16 default threshold settings.
  - Wins over Jira R1 stories (`SRC-JIRA-BAP-001`) and the PRD (`SRC-CONF-PRD-001`) where they differ.
- [G501] **Platform rules:** `SRC-XR-TDD-001` (Crossroads Foundation TDD v0.5) is authoritative for Crossroads platform rules only.
- [G502] **Structural reference:** `SRC-REF-GR-001` (Northline) is structural reference only; no facts are transferred.
- [G503] **Requirement IDs:**
  - Requirements are cited by `REQ-CI-*` IDs (84 rows); generated artifacts cite them and add nothing.
  - `REQ-CI-…` IDs are repo-assigned for traceability and do not exist in the source.
- [G504] **Content states:**
  - **Source-backed**
  - **Derived** (adds no new requirement)
  - **Proposed** (needs owner approval)
  - **Approved design**
  - **Open Question** (missing/inconsistent source info; needs an accountable stakeholder)
- [G505] **Unknowns and gaps:**
  - Unknowns remain Open Questions; never promote them silently to requirements.
  - Nothing may be invented; gaps are recorded as open questions, not resolved.
- [G506] **Scope exclusions:**
  - Excluded: the `cash-analytics` prototype (DEC-002; statements are restated on their own terms), non-functional targets, delivery plans, release/ops content, risk register, success metrics, regulatory statements.
  - No explicit non-goals are stated in the source.
- [G507] **Naming note:** both "TCR Device Health"/"TCR Usage Health" and "TCR/TCD Maintenance Status"/"TCR/TCD Usage and Health" are used for the same pages; retain both forms as written (OQ-003).

### Scope of Business Rules

- [G508] Business rules cover classification, flagging, recommendation and rebalancing.
- [G509] Dashboard widgets are driven by 16 configurable default thresholds defined in Settings.
- [G510] The Dashboard has seven widgets; Branch Cash Positioning and TCR Usage Health have no widget (OQ-013).
- [G511] Dashboard widget requirement refs: REQ-CI-DASH-003…009, REQ-CI-COM-003/005, REQ-CI-TDH-003.

### Default Thresholds (all configurable in Settings; drive Dashboard widget calculations)

- [G512] **TCR Device Health**
  - Downtime threshold: 240 minutes (4 hours)
  - Maintenance threshold (notes moved): 400,000
  - Error frequency (proactive): 5 errors in last 7 days
- [G513] **Overstock Analysis**
  - Dispense-exceeds count: 10
  - Average discrepancy: $20,000
  - Lookback: 90 days (configurable)
  - Acceptable discrepancy (default rule): $5,000
- [G514] **Cash Order Management**
  - Bill acceptor days-until-full: 3 days
  - Days-until-empty: 5 days
  - Vault minimum (default rule): $25,000
- [G515] **ATM Cash Replenish History**
  - Unscheduled order threshold: 2
  - Unscheduled order cost: $350 per order
- [G516] **TCR/TCD Maintenance alerting**
  - Frequency: once a week
  - Time: 23:00 (client local)
- [G517] **Branch Cash Positioning**
  - Branch cash variance threshold: 20%
  - Rebalance target days: 14
- [G518] **Missing defaults (treat as open questions; do not invent)**
  - No source default exists for the branch rebalance minimum working balance floor (REQ-CI-BCP-006).
  - No source default exists for cost-of-funds/insurance inputs beyond the 5% screen default (REQ-CI-OSA-003).
- [G519] Threshold ranges and step sizes are defined in `req-settings.md`, not in the defaults table.
- [G520] Thresholds (e.g., unscheduled order threshold, dashboard widgets) come from the active configuration version (§10.1); responses include `configVersion`.

### Order Classification (ATM Cash Replenish History)

- [G521] An order is 'scheduled' if the ATM's schedule is daily OR the order's day of week matches the schedule's day; otherwise 'unscheduled'.
- [G522] ATMs with no schedule: all orders count as unscheduled.
- [G523] An ATM is flagged when its unscheduled order count exceeds the configurable unscheduled order threshold (strictly greater than).
  - Flagged ATMs = those whose unscheduled orders exceed the threshold.
- [G524] Total cost of unscheduled orders = total unscheduled orders × configurable per-order cost.
- [G525] Planned 'Cash Order Amount' = configured schedule order value.

### ATM Usage Outlier Rules

- [G526] Bottom 5% (low usage) and Top 5% (high usage) by total transactions within the current scope and window.
- [G527] Ranking: bottom 5% and top 5% of ATMs in scope for the period.

### Coin Dispenser Merging

- [G528] Applies to the chart, denomination table, CSV export, and audit report.
- [G529] Coin dispensers (TCD) are never shown as separate entries/rows and are never standalone in device-type views.
- [G530] A coin dispenser's EOD total and denominations merge into its linked TCR.
- [G531] TCR device labels are suffixed with `(+ coins)`.
- [G532] The audit report includes a note that coin dispensers are included in linked TCR totals.
- [G533] Unlinked coin dispensers are flagged `unlinked_coin`.
- [G534] Coin Dispensers are excluded entirely from Overstock Analysis.

### Historic EOD Inventory

- [G535] Drill hierarchy: region (default) → branch → device; device level does not drill further.
- [G536] Device Type filter: Both (default), ATMs Only, TCRs Only; applies at all drill levels.
- [G537] Period presets: 7, 14, 30 (default), 60, 90 days; custom Start/End dates override the preset and add a 'Custom' option.
- [G538] Chart is hidden when the selected range is a single day.
- [G539] Denomination breakdown table appears only at device level.
- [G540] Deposit/dispense CSV denominations: $100 through $0.01; denominations with no activity are skipped.
- [G541] Audit report (`format=audit-report`) returns printable, branded report rows without denomination columns; the micro-frontend renders/prints.
- [G542] Open: whether inventory summary cards follow the Device Type filter (OQ-016); file naming for EOD export (OQ-001).

### Overstock Analysis

- [G543] **Flag rule:** a device is flagged when, over the lookback period, it exceeded SOD fewer than the configurable dispense-exceeds count AND its effective average discrepancy exceeds the configurable average discrepancy threshold.
- [G544] **Effective discrepancy** = average discrepancy minus the per-device acceptable discrepancy amount (applied before comparison).
- [G545] **Annual Cost of Excess Cash** = total avg discrepancy × (cost of funds % + insurance %) / 100.
  - Cost of funds and insurance rates each default to 5%.
- [G546] **Metric cards:** Flagged Devices (count), Total Avg Discrepancy (Flagged) (USD), Annual Cost of Excess Cash.
- [G547] **Period options:** 30/60/90/120/180 days plus Custom.
- [G548] Open: period basis — page Period pill vs configurable 90-day lookback (OQ-025).

### TCR Device Health ("TCR/TCD Maintenance Status")

- [G549] Covers TCR devices only; health category cards:
  - **Needs attention now:** devices down longer than the configurable downtime threshold.
  - **Needs preventative maintenance:** devices over the configurable notes-moved threshold.
  - **Proactive service:** devices with errors at or above the configurable error frequency threshold in the last 7 days.
- [G550] **Role visibility:** Service Providers see only the device models they service; all other roles see every device (applies to both Device Health and Usage Health).
- [G551] **Service record / flag clearing**
  - Maintenance Type is read-only and auto-set from the active tab (Device down / Preventative / Proactive service).
  - Submitting a service record removes the device from the flagged lists.
  - Service record requires `maintenanceType` and `serviceDate`; technician name and notes are optional/nullable.

### TCR Usage Health Quadrants

- [G552] Health = uptime ≥ 97% (the 97% cutoff remains open, Q19).
- [G553] Utilization = transactions ≥ median vs below median.
- [G554] Four quadrants; each spans a fixed 90°, with size scaling by device count.
- [G555] **Imbalanced** flag: left/right usage differ by more than 30.

### Settings-Driven Business Rules

- [G556] Downtime threshold drives TCR Device Health downtime flagging.
- [G557] Preventative maintenance rules drive Device Health preventative maintenance flagging and maintenance alert emails.
- [G558] Proactive service rules drive Device Health proactive service flagging.
- [G559] Acceptable discrepancy rules (name, acceptable dollar amount, assigned devices): the amount is subtracted from average discrepancy before overstock flagging.
- [G560] Vault minimum rules (name, minimum dollar amount, assigned branches): vault cash above the minimum is deducted from order recommendations for those branches.
- [G561] ATM replenish schedules drive next-order dates and ATM flagging in Cash Order Management.
- [G562] ATM Cash Level Status needs no configuration; ATMs are flagged when projected empty before the next scheduled order.
- [G563] Replenish history: flag ATMs with more than N unscheduled orders; the unscheduled order cost is used for costing.

### Business-Rule Error Conditions & Versioning

- [G564] Forecast-related requests: a period past the forecast horizon or a branch without forecasts is refused with 422 (`forecast_horizon`).
- [G565] Exclusive assignment: a rule already held by another rule yields 409 `exclusive_assignment`.
- [G566] Configuration is versioned (`configVersion`); stale versions yield 409 `config_version_conflict`.

### Domain Data Shapes (Business-Rule Outputs)

- [G567] **Order recommendation**
  - Per branch: `vaultTotal`, `vaultMinimum`, `vaultAvailable`.
  - Per device: `currentInventory`, `predictedUsage`, `grossNeed`, `order`, `distributionPct`, `coveredByVault`, `splitBasis`, and a note breakdown by `denominationId`/`count`.
  - Computed using a specific configuration version (vault-minimum rules, defaults).
- [G568] **Cash level row:** `daysUntilEmpty`/`daysUntilFull`, bill-acceptor `notes`, `nextScheduledOrder` `{date, scheduleName}`, `flagged`; `daysUntilFull` is null for ATMs pending §16 Q16.
- [G569] **TCR health row:** `downSince`, `downtimeMinutes`, `notesMovedSinceService`, `errors7d`, `errors30d`, `lastServiceDate`.
- [G570] **Rules:** types as enumerated; replenish schedules include `schedule` (frequency, days, anchor date) and `lines` (denomination/noteCount); alert config (`cadence`, `alertLocalTime`, `timezoneId`, `isEnabled`, `recipients`); `isTenantDefault` marks tenant default rules.

### Actors

- [G571] Story actor labels: "cash operations user", "user/signed-in user", "service coordinator", "analyst", "admin", "system".
- [G572] Open: mapping of analyst / service coordinator / cash operations user to roles is not stated (OQ-012).

## Naming, Structure & Code Patterns

### Requirement & Artifact Identifiers

- [G573] Requirement IDs use the repository-assigned `REQ-CI-<AREA>-<nnn>` pattern (e.g. `REQ-CI-TDH-001`, `REQ-CI-TUH-001`, `REQ-CI-ROLE-…`, `REQ-CI-DASH-…`, `REQ-CI-SET-…`, `REQ-CI-HEOD`, `REQ-CI-OSA`, `REQ-CI-PROF`). The `REQ-CI-…` prefix does not exist in the source; it is assigned by the repository for traceability. Source wording is kept unchanged.
- [G574] Use stable IDs for requirements (`REQ-…`), rules, open questions, and decisions (e.g. `DEC-###`, `OQ-###`, `DEP-###`).
- [G575] Decision numbering: architecture decisions A–I, open questions Q1–Q64, sections §n.
- [G576] Architecture open questions keep stable IDs Q1–Q59+ in `products/cash-intelligence/architecture/open-questions.md`; business questions live only in the BRD context pack.
- [G577] One requirements file per functional area; the index (84 rows, 13 areas) is for navigation/traceability only.
- [G578] Spec cross-references use `REQ-CI-*` requirement IDs and `§` section/open-question numbers in descriptions.

### Front Matter, Status & Document Structure

- [G579] Every file and derived artifact carries YAML front matter: `id`, `title`, `artifact_type`, `status`, `content_state`, `owner_role`, `applies_to`, `source_of_truth`, `source_refs`, `last_updated`, `review_due`.
- [G580] Requirement docs must be transcribed from source without modification.
- [G581] Statuses: `draft`, `proposed`, `approved`, `deprecated`.
  - Content is labelled *proposed*/*derived* in front matter and in the body so Astra flows treat it as a recommendation.
  - Also label drafts, deprecated material, and examples in the document body (Astra retrieves content, not metadata).
- [G582] Paths stay stable once selected in Astra; deprecated material is removed from active selections and archived.
- [G583] Retrieval-friendly content:
  - One topic per file; open with the source reference and content state.
  - Write explicit requirements, rules, examples, and exceptions rather than relying on folder names.
  - Use descriptive filenames and paths (Astra uses paths for selection, warnings, attribution).
- [G584] Supported formats: `.md`, `.txt`, `.yaml`/`.yml`, `.pdf`, `.docx`; files ≤ 5 MB; no images/binaries as retrievable guidance.
- [G585] Source records (e.g. `source-records/cash-intelligence-requirements-confluence-v30.md`, `source-records/prism2.0-monorepo-8c4c80bb.md`) are immutable evidence; edit derived files, never the record.
- [G586] Every architecture claim must trace to a registered source (charter rule 1); keep one place for each fact (charter rule 5).

### Source Citation Conventions

- [G587] Confluence: `SRC-CONF-CIR-001 §<heading as written>`, e.g. `§Cash Order Management`.
- [G588] Prism: `SRC-PRISM-UI-001 <path> §<heading as written>`, e.g. `ai-resources/design.md §Components`.
- [G589] Crossroads TDD: `TDD:n` = line n of `SRC-XR-TDD-001` (at commit `8c55357`).
- [G590] Jira stories: `BAP-nn` = `SRC-JIRA-BAP-001`.
- [G591] PRD: `PRD §n`.
- [G592] Research notes: `research/nn` = `SRC-CI-RES-001`.
- [G593] Do not fabricate page or paragraph numbers.

### Source Naming Inconsistencies (carry forward, do not resolve)

- [G594] Retain both forms as written in source:
  - "TCR Device Health" (section) vs "TCR/TCD Maintenance Status" (page title).
  - "TCR Usage Health" vs "TCR/TCD Usage and Health".
- [G595] Dashboard widget "Device usage" (non-coin-dispenser devices) routes to `/usage`, while the detail page "ATM Usage" is ATM-only.
- [G596] "TCD" is never defined in the source.
- [G597] CSV export filenames:
  - Four begin with "Meridian Bank" (e.g. `Meridian Bank TCR Deposit-Dispense {date}.csv`, `Meridian Bank TCR-TCD Usage Report {date}.csv`), while the audit report title uses the placeholder `{Client}`.
  - Whether filenames should use the signed-in institution's name is unresolved (OQ-001).
- [G598] Routes are stated only for the seven widget pages; routes for Branch Cash Positioning, TCR Usage Health, Settings, and Profile are unspecified (OQ-004).
- [G599] The inconsistencies above are tracked under OQ-003.

### Repository Layout & Code Locations

- [G600] Code repository layout, database migrations, `deploy/` (Helm, Harness), and local dev are defined in `repositories-and-local-development.md`; new work extends the existing code repository baseline rather than replanning it.
- [G601] Test locations:
  - `services/<module>/src/test/kotlin/`
  - `frontend/src/**/*.test.tsx`
  - `frontend/e2e/*.spec.ts`
  - `features/*.feature`
  - `tests/contracts/<source>/`
  - `connectors/<connector>/src/test/`
- [G602] Test auth: mock KBOP tokens via `dev/ci.sh token <user>`; browser tests/manual checks via the dev sign-in page and `dev/ci.sh ui-open <user>`.
- [G603] Physical DDL and its tests live with the code, not in this repository; DDL deviations are tracked in the DDL deviations register (DEC-027).
- [G604] Agent instructions: add a Prism section to the code repo's `CLAUDE.md` (and `AGENTS.md` for other agents) that points at the Golden Repo Prism files, states the two hard rules, and tells the agent what to read before writing UI.

### Kotlin Data-Access Patterns

- [G605] Use plain JDBC repository objects in `db` packages: one method per statement, named parameters via `NamedSql`.
- [G606] SQL lives only in repository classes; time and configuration are bound as parameters.
- [G607] Prohibited: ORM (Hibernate, Exposed DAO), SQL DSL, generic CRUD base class, CQRS, job plugin framework, DI container. jOOQ is the deferred fallback.
- [G608] `dev/ci.sh check` refuses the prohibited libraries.

### API / OpenAPI Naming & Reuse

- [G609] Reuse shared OpenAPI components via `$ref` (parameters, responses, and schemas such as `Problem`, `Money`, `AsOf`, `PageInfo`, `LocationRef`).
- [G610] Header names: `CI-Tenant`, `Idempotency-Key`.
- [G611] Error `code` values are lower snake_case.
- [G612] Schema names are PascalCase; properties are camelCase.
- [G613] IDs are suffixed `Id` (`serviceRecordId`, `attachmentId`, `denominationId`, `locationId`).
- [G614] Entity IDs are `integer`; use `int64` for large/growing keys (`serviceRecordId`, `attachmentId`) and `uuid` for export jobs.
- [G615] Reference types for cross-entity links: `DeviceRef`, `LocationRef`. Breakdown series use `device` (device level) or a branch reference, unset otherwise.

### MySQL / Database Naming

- [G616] Table names = area prefix + table (e.g. `cash_inventory_snapshot`, `ref_device_bin_profile`); views are schema-qualified (`acc.v_*`).
- [G617] Every key carries `tenant_id` (§15), even where diagrams omit it.
- [G618] Transient per-source staging lives in the `stg` schema.
- [G619] MySQL-specific patterns (versioning, filtered uniqueness, analytics) belong in §15.

### Prism UI Component Naming & Structure

- [G620] Prism naming and casing, design rules, and accessibility rules are source-backed verbatim Prism files and must be followed.
- [G621] Component names are PascalCase React-style identifiers (e.g. `DataTable`, `CommandPalette`, `JSONTreeView`, `QRCode`, `ToCItem`); acronyms stay uppercase (`JSON`, `QR`, `ToC`).
- [G622] Each component is sourced from one of two bases: an Ark UI primitive (e.g. Ark `combobox`, `dialog`, `tabs`) or "tier 3" (custom-built, no Ark primitive).
- [G623] Composite components may combine primitives: `CommandPalette` = Ark `dialog+combobox`.
- [G624] Sub-parts reuse their parent's Ark primitive instead of creating new ones:
  - `MenuItem`, `MenuSectionHeader` → `menu`
  - `OptionItem` → `listbox`
  - `PageItem` → `pagination`
  - `TabItem` → `tabs`
  - `StepMarker` → `steps`
  - `ToCItem` → `toc`
  - `Radio` → `radio-group`
  - `ToastRegion` → `toast`
  - `ProgressRing` → `progress`
  - `Scrim` → `dialog`
  - `Label`, `HelperText` → `field`
- [G625] Tier 3 components (no Ark base): Crumb, DataTable, Divider, DividerWithLabel, EmptyState, IconButton, Input, Kbd, Link, PageHeading, Sidebar, Skeleton, Spinner, Surface, Tag, Textarea, Toolbar, Topbar.
- [G626] Status tags in the component table: `legacy` (pre-existing, not yet aligned) vs `Figma contract` (conforms to the Figma contract). Contract-conformant: Divider, IconButton, Kbd, Tooltip.
- [G627] Pending updates are tracked by merge request (e.g. Dialog in !33, HelperText in !24, Label in !27).

## Error Handling & Resilience

### Authorization and Security Failure Modes (Fail-Closed)

- [G628] Service Provider authorization is fail-closed: no serviced models means no devices are visible.
- [G629] Token and claim handling denies on any uncertainty:
  - JWKS unavailable → deny.
  - Unrecognised claim combinations → deny.
  - Missing claims → deny.
  - Oversize claims → deny.
  - Unknown tenant status → refuse.

### API Error Contract

- [G630] Errors are returned as RFC 9457 problem details (`application/problem+json`, `Problem` schema).
  - Each error carries a stable `code` and the request's `correlationId`.
  - Examples of stable codes: `last_admin`, `config_version_conflict`, `exclusive_assignment`.
- [G631] Use the standard shared responses:
  - `BadRequest` (400)
  - `Unauthenticated` (401)
  - `Forbidden` (403)
  - `NotFound` (404)
  - `Conflict` (409)

### Concurrency and Idempotency

- [G632] Optimistic concurrency uses `baseVersion` on config/rule writes; a version mismatch returns 409.
- [G633] Idempotency keys are required on all mutating calls.

### Graceful Degradation

- [G634] Long or large exports degrade to a queued background job: return 202 (`ExportQueued`) instead of streaming a 200 response.

### Ingestion Resilience and Data Delivery

- [G635] Ingestion uses staging, quarantine, and reconciliation controls.
- [G636] The bank-side connector uses an outbox with retries.
- [G637] Idempotent batches and version-guarded idempotent staging make at-least-once delivery safe.
- [G638] Replay uses idempotent upserts keyed on the natural source key.
- [G639] Every feed run is reconciled against its source.
- [G640] Late corrections beyond the staging horizon are handled by backfill.

### Maintenance Alerting Reliability

- [G641] Treat the requirement as the outcome, not the mechanism: send the first alert promptly and send reminders at the configured time of day.
  - The source describes a checker that "runs on page load and every 4 hours"; the architecture instead uses a background sweep.
  - "Immediately" is undefined (OQ-026).
- [G642] Open questions (OQ-010): the alert email delivery mechanism and how "client local time" is determined are unspecified.

### Freshness and Scaling References

- [G643] Freshness tiers and real-time behaviour are defined in `freshness-options.md`.
- [G644] Deployment scaling covers replicas, leases, change signal, and connection limits.

## Performance & Observability

### Open Gaps and Unstated Requirements

- [G645] Non-functional requirements are not stated: performance, availability, audit logging, browser support, data retention (OQ-005). NFR targets are not yet defined (known gap).
- [G646] Technology stack, hosting, data sources and ingestion are not stated (OQ-006); do not treat their absence as a decision.
- [G647] NFR targets, delivery plans, test strategy and risk content are not yet written; do not invent them.
- [G648] Connection fan-out at hundreds of institutions (R-34) is an open platform risk.

### Performance Targets and Verification

- [G649] Page endpoint p95 must be < 2 s warm on the `large` set, measured on a host with no other workload.
- [G650] The merge request must quote the measured time.

### Data Access and Materialization

- [G651] Use set-based SQL for bulk work, with pinned plans.
- [G652] Materialize only:
  - rule/alert state
  - device projections
  - the optional dashboard 90-day aggregate
- [G653] Refresh materialized data on any input change, including configuration changes, so Settings take effect instantly.
- [G654] Configuration changes enqueue projection refresh and rule evaluation after activation.

### API and Request Handling

- [G655] Fetch dashboard widgets in parallel (seven calls) rather than through one aggregate call.
- [G656] Return `configVersion` alongside quadrant counts.
- [G657] Stream or queue (202) large exports rather than buffering them.

### Observability and Logging

- [G658] Every request carries a `correlationId`, which is surfaced in error responses.
- [G659] Never write email addresses to application logs; log the KBOP user id and the correlation id instead.

### Caching

- [G660] Cache JWKS; refresh only on an unknown `kid`.

## Additional Guidance

### Maintenance Alert Emails

- [G661] **Initial alert**
  - Sent immediately when an assigned device first breaks a preventative maintenance rule.
  - Sent to the rule's recipients.
- [G662] **Recurring reminders**
  - Follow the rule's cadence: daily, weekly, biweekly, or monthly.
  - Sent at the configured time of day (client local time).
  - Recurring alerts are marked as reminders in the email.
- [G663] **Alert checker**
  - Runs on page load and every 4 hours.
  - Rules with no recipient emails are skipped.
- [G664] **Email content**
  - Kinective-branded.
  - Includes device, branch, and rule description.
- [G665] **Resolution**
  - When a device's breach is resolved, its alert tracking is cleared so a future breach re-alerts.

### Design Token Binding Contract

- [G666] Every semantic token is defined in the Figma contract by its Figma name; bind these and nothing else.
- [G667] **Token → CSS custom property mapping:** replace `/` with `-` and prefix `--prism-`.
  - Example: `bg/primary/default` → `var(--prism-bg-primary-default)`.
- [G668] All listed token names resolve in `prism-css`.

### Token Groups (name pattern `group/…`)

- [G669] **Color**
  - `ai/*`, `alpha/*`
  - `badge/{danger,info,neutral,primary,success,violet,warning}/*`
  - `bg/{danger,info,neutral,primary,secondary,success,tertiary,warning}/*`
  - `border/*`, `fg/*`
  - `chart/1`–`chart/8`
  - `logo/*`, `sidebar/bg/*`, `illustration/accent-wash`
- [G670] **Border width:** `border-width/{thin,medium,thick,focus}`
- [G671] **Cursor:** `cursor/{body,outline}`
- [G672] **Motion**
  - `duration/*`
  - `easing/{attention,enter,exit,fade,move,overshoot}`
  - `scale/zoom-from`
- [G673] **Effects/elevation**
  - `effect/*`, `shadow/*`
  - `elevation/*` (blur/offset-y/spread per level: hairline, card, card-hover, raised, overlay, popover, modal, control, focus, inner, glass, backdrop)
- [G674] **Typography**
  - `font/family/{display,mono,sans}`
  - `font/size/*` (incl. `control/{xs,sm,md,lg}`)
  - `font/weight/*` (incl. `display/*`)
  - `line-height/*` (incl. `control/*` and `tight-*`)
  - `letter-spacing/*`
- [G675] **Shape:** `radius/{3xs…3xl,none,full}`
- [G676] **Sizing**
  - `size/*` (control, icon, avatar, badge, checkbox, radio, switch, pin, stepper, table row/header density, spinner, panel, container, etc.)
  - `size/touch-target`
- [G677] **Spacing**
  - `space/*` (scale `0`, `px`, `3xs`–`9xl`)
  - Component-scoped: `space/control/*`, `space/container/*`, `space/badge/*`, `space/tag/*`

### Composite Style Tokens

- [G678] **Text styles (Figma composite styles)**
  - `Body/{L,M,S}` (+ `Strong` variants), `Body/XS`
  - `Caption`
  - `Code/{M,S}`
  - `Control/{L,M,S,XS}`
  - `Display/{L,M,S}`
  - `Heading/{XS,S,M,L,XL}`
  - `Label/{XS,S,M,L,XL,2XL,3XL}`
  - `Overline`
- [G679] **Effect styles**
  - `AI/Glow`, `AI/Hover Glow`
  - `Blur/Backdrop`
  - `Elevation/01 Hairline` → `06 Modal`
  - `Elevation/Card Hover`
  - `Elevation/Control Raised` (and "with depth")
  - `Focus/Ring` (+ `Caution`, `Danger`, `Success`)
  - `Inner/Subtle`

### Scales and Variants

- [G680] **Control sizing:** four-step scale `xs`, `sm`, `md`, `lg` (some tokens extend to `2xs`/`xl`/`2xl`/`3xl`).
- [G681] **Table density:** three variants: `compact`, `comfortable`, `spacious`.
- [G682] **Focus rings:** default, caution, danger, and success variants.

### Generation Flows and Golden Repo Usage

- [G683] **Grounding**
  - Generation flows must be grounded in selected, vectorised Golden Repo files.
  - Verify selection and vectorisation before running a flow.
- [G684] **Citations**
  - Generated artifacts must cite the Golden Repo file path.
  - Where available, also cite the `REQ-…` ID relied upon.
- [G685] **Open Questions:** where the Golden Repo records an Open Question, output must carry it forward, not answer it.
- [G686] **Content governance**
  - Astra provides no conflict resolution across contradictory files; content owners keep active guidance non-contradictory.
  - Review skipped-file and missing-file warnings; re-run chunking when source content changes.
  - Front matter, folder names, manifests, and `astra.yaml` are conventions only; Astra does not execute the governance schema.
  - Admins must explicitly select and vectorise intended files.

### Open Items and Pending Decisions

- [G687] Which screens wait for component wave 1 (OQ-019).
- [G688] Chart library and theme (OQ-018).
- [G689] Home of the adherence checker: Prism repo package vs. Cash Intelligence tool.
- [G690] Prism build-stage pattern is proposed/draft, pending architecture owner and product design owner approval (DEC-018, DEC-020).