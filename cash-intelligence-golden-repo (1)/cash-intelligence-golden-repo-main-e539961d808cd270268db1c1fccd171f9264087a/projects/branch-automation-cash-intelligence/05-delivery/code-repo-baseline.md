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

# Code repository baseline — what is already built

> **For generated backlogs and specs.** Astra does not read the code repository when it generates a backlog. This
> page tells it what `cash-intelligence-code-repo` already holds, so generated work extends that code instead of
> planning it again. It describes `main` at commit `1e663714` (2026-11-27) and adds no design: the architecture
> (`products/cash-intelligence/`) and the requirements (`02-requirements/`) win where they differ. Update this page
> when a merge request to the code repository builds or changes an item below.

States: **Built** — it works and has its tests. **Partial** — some of it is built; the gap is named. **Not started** —
nothing is built yet (at most a folder with a README). Paths are relative to the code repository's root.

## 1. Services and units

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

## 2. CO connector

| Item | What it does | Path | State |
|---|---|---|---|
| CO connector | Runs at the bank: checks CO's catalogue fingerprint (fails closed on an unknown version), reads the allowlisted tables and columns over a 7-day window or whole, keeps runs in a durable outbox, sends them to ci-ingest with an OAuth client-credentials token, retries and parks as §5.5 says | `connectors/co-connector/` | Partial: no packaging, installer, updates or scheduler at the bank (Q43, Q52) |

## 3. Frontend

| Item | What it does | Path | State |
|---|---|---|---|
| Micro-frontend | React 19 web component `kbop-cash-intelligence` from the Crossroads template, served by the api unit at `/mfe/ci/`, on the vendored Prism copy (TM-07) | `frontend/` | Built (skeleton) |
| Home view | Shows the signed-in user's institution, CI role and access, and the current cash summary card for admin and user roles | `frontend/src/app/views/HomeView.tsx` | Partial: the dashboard replaces it. No other page is built |
| Routes | One index route (Home) and a not-found route | `frontend/src/app/routes.tsx` | Partial |
| Partner tenant switcher | Lets a partner user choose an institution | — | Not started (TM-13) |

## 4. Database (Flyway, MySQL 8.4)

| Item | What it does | Path | State |
|---|---|---|---|
| Tenant tables by area | `ref_`, `ingest_`/`stg_`, `cash_`, `health_`, `fcst_`, `cfg_`/`ops_`, `acc_` | `db/tenant/V1_10` … `V1_70` | Built (the R1 baseline; edited in place until the first release) |
| History tables and triggers | Generated by `db/tools/gen_history_ddl.py` | `db/tenant/V1_75__history_triggers.sql` | Built |
| Scope views and read views | `acc_v_user_device_scope`, `acc_v_user_location_scope`, `acc_v_user_rollup_scope`; device rollup, effective rule and cash order views | `db/tenant/V1_80__views.sql` | Built |
| Audit log | `audit_audit_log` and `audit_chain_head`, with triggers for id, time, hash chain and append-only guards | `db/tenant/V1_60__cfg_ops.sql`, `V1_81__audit.sql` | Built |
| Grants | Every unit role's grants, table by table, matching `tests/db/expected_grants.txt` | `db/tenant/V1_85__grants.sql` | Built |
| Catalogue and audit archive | `ci_catalog` (tenants, partner grants, source instances, connector registration, job leases, security events, change signal) and the audit-archive stand-in | `db/catalog/`, `db/audit-archive/` | Built (the archive is a stand-in, TM-10) |

## 5. Configuration schema

| Item | What it does | Path | State |
|---|---|---|---|
| Config schema (Contract 9) | JSON Schema of one tenant's configuration: every §10.1 setting with type, range and default, and the §10.2 rule parameters | `schemas/config/product.v1.json` | Built. Registration with the Platform Config Service waits for the services SDK (Q62) |
| Local tenant configurations | One document per seeded tenant | `dev/config/tenant-<id>.json` | Built |

## 6. Development harness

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

## 7. Test lanes

| Lane | What it runs | Command | State |
|---|---|---|---|
| Unit | Untagged JUnit and ktlint, no database, including `PageScopeTest` (every registered page query names a scope view bound to `:user_id`); Vitest for the frontend | `dev/ci.sh test-unit`, `test-frontend` | Built |
| Integration | `@Tag("integration")` tests against a seeded database (keys, grants, tenancy, scope views, staging and recompute, audit chain, offboarding); `test-db` also runs the seed, reconciliation and lineage checks | `dev/ci.sh test-quick`, `test-db` | Built |
| End to end (API) | Cucumber features `session`, `partner`, `inventory`, each response checked against the API contract | `services/ci-service/src/test/resources/features/` | Built |
| End to end (browser) | Playwright: dev sign-in and Home | `frontend/e2e/`, `dev/ci.sh e2e` | Built |
| End to end (sources) | Simulators, contract tests, the CO connector sending a run to ci-ingest | `dev/ci.sh stack quick sources`, `test-contracts`, `test-connector` | Built |
| Page examples | Hand-worked cases for seven pages not built yet, to be turned into each page's tests | `services/ci-service/src/test/resources/acceptance-examples/` | Material only, not run (TM-15) |

## 8. Not started

Helm chart, Harness pipelines and OpenTofu modules (`deploy/`); the ingress route declaration (`config/ingress/`); the
ABS brief (`docs/brief.md`); every page, and every API endpoint of the contract except `/session`, `/session/tenants` and
`/inventory/summary`; the iQ feed readers; CO staging and the items under "Designed, not yet built" in the code
repository's `TEMPORARY-MEASURES.md`.

## 9. Rule for generated work

- **Extend what is listed here; do not plan it again.** A Built item gets no epic or story to create it. A Partial
  item gets stories only for its named gap.
- **A story that touches a listed item names the existing module or path** (for example "add the user-administration
  endpoints over `access/UserAdmin`", not "build user administration").
- **The harness is built** (DEC-014). A story uses `dev/ci.sh`, the seed sets, the simulators and their manifests, the
  mock issuer and the dev sign-in; it does not plan them.
- A temporary measure (`TM-nn`) ends by its exit condition in the code repository's `TEMPORARY-MEASURES.md`; a story
  that removes one names it.
