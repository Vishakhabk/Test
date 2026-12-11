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

# Cash Intelligence — seed data for development and tests

> **Approved: R1 harness specification (DEC-014).** The harness is built directly from these files in `cash-intelligence-code-repo`, through reviewed merge requests, with no BRD or Jira backlog. Restates the approved architecture (§14.3, §15, §5.1–§5.4); it adds no design. Where it and the architecture differ, the architecture wins. Synthetic data only.

The business-feature track builds the `ci-service` read APIs and the frontend against seeded tenant databases, before
any connector exists. The seed sets below are that stand-in. When the data platform delivers, real ingested data
replaces the seed in the same tables, so nothing above the database changes. The schema is the contract: tables and
columns are those of the Flyway changesets in `db/`.

## 1. Rules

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

## 2. Seed sets

| Set | Purpose | Shape |
|---|---|---|
| `small` | Daily development, unit and API tests | 2 tenants on one catalogue; per tenant 2 regions, a few branches, a mix of ATMs, TCRs/TCDs and linked coin dispensers; about 200 days of history ending on the set's reference date, the last 45 days also staged |
| `roles` | Access and scoping tests | `small` plus users per role: admin, user with assigned branches, user with enterprise access, service provider with assigned device models, service provider with none (no device or location rows; the global catalogues stay readable, §11); a partner serving both tenants |
| `large` | Page timings | One tenant with 5,000 devices, 180 days, 14 staged (as the existing timing runs) |
| `offboard` | Tenancy tests | A third tenant to offboard and re-onboard |

Feature behaviour (a rule on each side of its threshold) is not a seed set: each feature's tests make their own data
on top of these sets (`testing-with-the-harness.md` §4).

## 3. What each set fills

- **Catalogue:** tenants, routing keys, source instances and feeds, run headers, service providers and their tenant
  grants.
- **Reference:** locations (region → branch), devices, device models and bin profiles, denominations, error catalogue.
- **Facts:** current inventory, EOD and SOD snapshots, daily activity, location rollups, cash orders and loads,
  device health and downtime, forecasts and projections.
- **Configuration:** the tenant's configuration document (settings and rule parameters) with the defaults of
  `02-requirements/default-threshold-settings.md`, plus a non-default variant for the settings tests.
- **Access:** CI users, roles, branch assignments, service-provider model grants.
- **Operational:** rule state, breaches, alerts and service records from the seed's jobs.

## 4. Acceptance

- Given the `roles` set, when each role signs in, then it sees exactly its scope; the service provider with no models
  gets no device or location rows and only the global catalogues (§11).
- Given a seed set, when it is loaded, then its counts, dates and totals match `dev/seed/sets.json` and no row crosses
  tenants.
- Given the seed is loaded twice, then the data is unchanged; given a reset, then the seeded state returns.

## 5. Open points

- Whether the generator stays SQL (as today) or moves into the Kotlin test tooling with the services.
- None on dates: every set has a fixed reference date (§1).
