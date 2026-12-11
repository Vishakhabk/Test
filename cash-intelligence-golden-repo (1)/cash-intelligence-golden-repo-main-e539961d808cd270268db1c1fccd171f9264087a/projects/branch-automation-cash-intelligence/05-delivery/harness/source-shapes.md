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

# Cash Intelligence — source shapes for the simulators and schema fixtures

> **Approved: R1 harness specification (DEC-014).** The harness is built directly from these files in `cash-intelligence-code-repo`, through reviewed merge requests, with no BRD or Jira backlog. Restates the approved architecture (§14.3, §15, §5.1–§5.4); it adds no design. Where it and the architecture differ, the architecture wins. Synthetic data only.

This lists, for each outside system CI reads, what the local simulator must produce: the source objects, their keys,
the fields CI reads, the fields CI must never read, and the behaviours the ingestion code has to survive. It is a
summary for building simulators and fixtures. The authority is the golden repository: §5.1–§5.4 (feeds, staging,
reconciliation, source changes), §6–§8 and Appendix A (lineage register). Staging column definitions are in
`db/tenant/V1_20__ingest_stg.sql`.

All values in simulators and fixtures are synthetic. Client and institution names are invented.

## 1. General rules for every simulator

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

## 2. iQ — Link/S4 data for TCRs and coin dispensers

Link/S4 runs at the bank; S4DataSync sends its tables to iQ, which keeps per-client copies in Mongo and publishes
changes on Kafka. CI reads iQ, never Link directly.

### 2.1 Mongo copies (database `CFM`)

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

### 2.2 Kafka (`s4-sync-table`)

One message per changed Link row, several partitions. CI processes the message types for the tables above; any other
type is quarantined as `unknown_message` with its identity only (topic, partition, offset, source table, key; no
payload), and the checkpoint advances.

### 2.3 Behaviours the iQ simulator must produce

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

## 3. Cash Optimizer (CO) — ATMs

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

### 3.1 Behaviours the CO simulator must produce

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

## 4. EJ transactions (`SSTRMM.EJ_TRANSACTIONS`)

Read by the CO connector from `EJ_TRANSACTIONS` ∪ `_HISTORY` ∪ `_ARCHIVE` (rows move after about 90 and 180 days).
Key `(TenantId, Id)`. CI reads terminal, local and UTC transaction time, `TxnType`, `TxnName`, `TxnStatus`, result,
amount, currency, EJ file date; a check-deposit flag is computed in the source query (`CheckId IS NOT NULL`).

**Never read:** card, account, check or EMV content (§13). The simulator emits these columns with dummy values.

Behaviours: `TxnType` and `TxnStatus` as free text varying by vendor and language; check deposits (excluded); rows
moving between the three tables; business date from `TransactionTimeLocal`, not the file date.

## 5. Identity and configuration

- **KBOP / Auth0 token (mock issuer).** Claims CI uses: the KBOP user id (`https://kinective.app/user_id`), Auth0
  `sub`, user type (`FINANCIAL_INSTITUTION_USER`, `PARTNER_USER`, `KINECTIVE_EMPLOYEE`, `SYSTEM_ADMINISTRATOR`),
  entity type and id (the FI's 18-character id, or the partner id), roles, email and name. CI's own roles and scope
  (admin, user, service provider; branches; serviced device models) are held in CI's tables for R1 (§11), so the
  seed sets assign them. Bad tokens: wrong signature, expired, wrong institution.
- **Platform Config Service (file-backed Config Client).** One configuration document per tenant: the scalar settings
  of §10.1 and the rule parameters of §10.2, validated against `schemas/config/product.v1.json`, with change
  notifications.

## 6. Open points

- Exact Kafka topic, key, message envelope, retention and consumer-group access need the iQ team (§16 Q3; change notice
  and contract tests: Q51–Q53).
- `vault_coin` value units are unverified (§5.2); fixtures should include both readings until a sample is checked.
- `TCDpsit` role and the `ambiguous` alias set await product sign-off (Q10).
