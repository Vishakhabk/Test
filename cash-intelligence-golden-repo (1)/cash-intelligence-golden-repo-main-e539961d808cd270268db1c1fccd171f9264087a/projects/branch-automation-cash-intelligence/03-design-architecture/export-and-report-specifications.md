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


# Export and Report Specifications

**Source-backed.** Filenames are reproduced exactly as written in the source, including "Meridian Bank" (see OQ-001).

| Export | Trigger / page | Filename (as stated) | Columns / content stated | Requirement |
|---|---|---|---|---|
| EOD CSV | Historic EOD Inventory, "Export to CSV" | `Meridian Bank End of Day Totals Report.csv` | Date, Region, Branch, Device, Type, End of day total, each denomination $100 → $0.01; coin dispensers merged into linked TCR; covers selected date range | `REQ-CI-HEOD-006` |
| EOD audit report | Historic EOD Inventory, "Download audit report" | Printable, Kinective-branded, titled `{Client} End of Day Totals Report` | Repeating branded header/footer per printed page; Date, Region, Branch/Site, Device, Type, End of day total (no denominations); shows period, generated timestamp, record count, note that coin dispensers are included in linked TCR totals | `REQ-CI-HEOD-007` |
| ATM transactions CSV | ATM Usage, "Download transactions CSV" | `Meridian Bank ATM Deposit-Dispense {date}.csv` | Per day, device and denomination: Deposited, Dispensed, Net; per-device daily total row; denominations with no activity skipped; scope and period metadata | `REQ-CI-AUSE-007` |
| Cash order estimate CSV | Cash Order Management, "Export CSV" (disabled when no results) | `Meridian Bank Cash Order {date}.csv` | Metadata (scope, period); per device: Device, Branch, Current Inventory, Predicted Usage, Recommended Order, $100/$50/$20/$10/$5/$1 bill counts; TOTAL row | `REQ-CI-COM-008` |
| TCR transactions CSV | TCR Usage Health | `Meridian Bank TCR Deposit-Dispense {date}.csv` | Date, Device, Branch, Denomination, Deposited, Dispensed, Net; $100 → $0.01 skipping inactive; per-device daily "Total (all denominations)" row; scope/period metadata | `REQ-CI-TUH-005` |
| TCR usage report CSV | TCR Usage Health | `Meridian Bank TCR-TCD Usage Report {date}.csv` | Device, Type, Model, Connected to Hub, Communication Mode, Branch, Chart Group (quadrant), Transactions, Notes Moved, Downtime %, Left/Right/Access Usage %, L/R Imbalanced, Severity 3 and Severity 2 error counts, most common Severity 3 and Severity 2 error; scope/period metadata | `REQ-CI-TUH-006` |
