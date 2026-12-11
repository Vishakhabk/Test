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

# Default Threshold Settings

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

## Notes

- The source does not state a default for the *branch rebalance minimum working balance floor* referenced in `REQ-CI-BCP-006`, nor for the cost-of-funds/insurance inputs beyond the 5% screen default in `REQ-CI-OSA-003`. See open questions.
- Threshold ranges and step sizes (where the source specifies them) are captured in `req-settings.md`, not here.
