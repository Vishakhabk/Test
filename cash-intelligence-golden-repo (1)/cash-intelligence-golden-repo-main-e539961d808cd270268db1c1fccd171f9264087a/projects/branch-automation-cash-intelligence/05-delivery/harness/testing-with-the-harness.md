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

# Testing with the harness — guide for specs and test cases

> **Approved (DEC-024).** How a Cash Intelligence specification or test case says how each acceptance criterion is verified in
> the R1 harness (`harness-intent.md`, built in `cash-intelligence-code-repo`). The code repository's `dev/README.md`
> is the developer's manual for running it; this page is what a spec or test case needs to name. It covers the
> developers' tests only: the harness is for developers (`harness-intent.md` §6, DEC-031). It adds no design: where it
> differs from the architecture or the harness files, they win. Synthetic data only.

## 1. The rule

Every acceptance criterion in a specification maps to at least one **automated test at a named level** (§2), with the
**data it runs on** (§3, §4) and the **file it goes in**. Tests are written **with the feature they test, in the same
merge request**: an endpoint, job or page lands with its tests and their data. Nothing is tested ahead of the code that
ships it (no test-only queries, no shared scenario sets; DEC-030). A criterion that no level can test (for example one that needs
a real bank system) says so and names the open question that blocks it. Specs use the `## Verification` section
(`shared/templates/spec-verification-template.md`); test cases use `shared/templates/test-case-template.md`.

## 2. Test levels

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

## 3. Who signs in: the seeded users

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

## 4. What data: seed sets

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

## 5. Ingestion: the simulators and their manifests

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

## 6. Frontend work

Screens are built against the unit level first (§2). To see a screen against the real API and seeded data, the code
repository's frontend mode serves the bundle from the developer's checkout (`dev/ci.sh frontend-watch`,
`CI_FRONTEND_DEV=1 dev/ci.sh app`, `dev/README.md` "Frontend development"). A UI spec's states table (loading, empty,
error, permission) maps to frontend unit tests; its permission rows to the seeded users of §3.

## 7. What a spec does not do

- It does not invent users or tenants: it names seeded ones, and makes the devices and amounts its criterion needs in its own test.
- It does not describe manual steps where an automated level exists; manual checks are for what no level covers, and
  say why.
- It does not use production, bank or personal data anywhere, including screenshots and logs.
