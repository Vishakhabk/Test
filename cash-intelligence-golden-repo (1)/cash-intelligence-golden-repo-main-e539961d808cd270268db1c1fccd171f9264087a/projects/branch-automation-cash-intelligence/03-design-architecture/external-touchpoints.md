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


# External Touchpoints Stated in Source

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

## Architecture for each touchpoint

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
