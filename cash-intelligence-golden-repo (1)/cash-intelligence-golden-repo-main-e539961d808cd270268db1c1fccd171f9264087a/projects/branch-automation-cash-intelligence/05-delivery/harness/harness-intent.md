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

# Cash Intelligence — technical intent: development and test harness

> **Approved: R1 harness specification (DEC-014).** The harness is built directly from these files in `cash-intelligence-code-repo`, through reviewed merge requests, with no BRD or Jira backlog. Restates the approved architecture (§14.3, §15, §5.1–§5.4); it adds no design. Where it and the architecture differ, the architecture wins. Synthetic data only.

**Project:** Cash Intelligence · **Code:** `cash-intelligence-code-repo`

## 1. Why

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

## 2. What exists already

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

## 3. Outcome

One command starts a working local CI, and the same environment runs in the GitLab pipeline on every merge request.

## 4. Scope

Two increments. H1 unblocks the business-feature track and the data-platform work inside CI (staging to core
transforms, jobs, reconciliation, from seeded staging rows). H2 unblocks the data-platform work that reads a source
(connectors, reader adapters, per-run schema checks). Business features start once H1 is done; they do not wait for
H2.

### H1 — core harness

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

### H2 — source stand-ins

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

## 5. Out of scope

- Helm charts, Harness pipelines and OpenTofu modules (a later intent, once Crossroads publishes the ABS template or
  the Astra Harness adapter is ready).
- Any business feature, any ingestion logic beyond what the simulators need, any production or bank connectivity.

## 6. Rules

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

## 7. Acceptance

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

## 8. Open items

- §16 Q50: who runs the tenant changesets when several units share one database; `V1_00` (definer and roles) is
  server-wide and may move to a cluster bootstrap step.
- §16 Q49: which Crossroads test doubles exist and when.
- §16 Q51–Q53: notice and contract-test agreements with the iQ, Link/S4 and Cash Optimizer teams (H2 contract tests
  against real development instances depend on them).

The Tech Lead approves this intent and reviews the harness merge requests, unless the Lead Product Owner decides
otherwise (`05-delivery/delivery-model-and-gates.md` §6).
