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


# Conceptual Data Dictionary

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
