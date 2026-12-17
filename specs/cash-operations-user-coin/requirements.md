# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a cash operations user, I want Coin Dispensers never listed as separate entries in device inventory so that I only see cash-handling devices as whole units (Feature 10717; User Story AF-104)

## Functional Acceptance Criteria

- [ ] [R1] No Coin Dispenser is returned or rendered as a separate entry in the Current Device Inventory (AF-104 AC1)
- [ ] [R2] No Coin Dispenser is returned or rendered as a separate entry in the device inventory (AF-104 AC2)
- [ ] [R3] The exclusion applies at every drill level where devices are listed (AF-104 AC3)
- [ ] [R4] Searching or filtering the device list never brings a Coin Dispenser back as its own entry (AF-104 AC4)
- [ ] [R5] No user-selectable option, filter, setting, or request parameter makes a Coin Dispenser appear as a standalone entry (AF-104 AC5)
- [ ] [R6] The exclusion is unconditional and cannot be disabled by any setting, role, or configuration
- [ ] [R7] Device Type filter values (Both, ATMs Only, TCRs Only) never surface Coin Dispensers as standalone rows
- [ ] [R8] Devices that remain listed (ATMs and TCRs) are unaffected by the exclusion

## UI Acceptance Criteria

- [ ] [R9] Device lists, tables, and breadcrumb-level counts in the inventory views contain no Coin Dispenser rows
- [ ] [R10] Any count chip or total shown at a drill level reflects the list after the exclusion is applied, not a count that includes Coin Dispensers
- [ ] [R11] The UI offers no control (toggle, filter option, setting) that reveals Coin Dispensers as standalone entries
- [ ] [R12] Empty states are shown correctly when a scope contains only Coin Dispensers and therefore no listable devices
- [ ] [R13] New or changed UI text follows Prism sentence-case conventions and uses only fictional sample data

## API and Integration Acceptance Criteria

- [ ] [R14] The server-side query behind the Current Device Inventory excludes Coin Dispenser devices rather than relying on client-side hiding
- [ ] [R15] The server-side query behind the device inventory excludes Coin Dispenser devices
- [ ] [R16] Any `locationId` and `deviceType` filters on the inventory summary endpoint do not re-admit Coin Dispensers
- [ ] [R17] Existing endpoint contracts in `ci-service-api.openapi.yaml` remain backward-compatible; any contract change is made in the contract first
- [ ] [R18] The exclusion is applied inside the user's existing scope (scope views bound to `:user_id`) and does not weaken fail-closed scoping
- [ ] [R19] Exact endpoint paths, response fields, or schema changes not stated in the Golden Repo excerpts are marked Validate and not invented

## Business Logic and Data Acceptance Criteria

- [ ] [R20] Coin Dispensers are identified by the existing device-type classification (`COIN_DISPENSER`, `ref.device_type`), not by name matching or hard-coded device ids
- [ ] [R21] The exclusion rule is implemented in one shared place (query or view) that every inventory listing reuses
- [ ] [R22] The Coin Dispenser to TCR link data (`ref_device_link`) is neither deleted nor altered by this change
- [ ] [R23] Devices of types ATM and TCR remain visible with unchanged values
- [ ] [R24] Out of scope and not implemented here: how a Coin Dispenser's cash is shown against its linked TCR, and the TCR "(+ coins)" label change (covered by separate stories)
- [ ] [R25] The exclusion cannot be bypassed by sort, pagination, search text, or direct URL or query parameters

## Non-Functional Acceptance Criteria

- [ ] [R26] Access scoping remains fail-closed: users with no scope rows still see no data
- [ ] [R27] Golden Repo terminology is used: Coin Dispenser, TCR, Current Device Inventory, device inventory
- [ ] [R28] The implementation does not introduce an unrelated domain or new device types
- [ ] [R29] The change adds no unnecessary cost to the inventory query beyond the existing performance expectations
- [ ] [R30] Unit tests verify Coin Dispensers are absent for each listing path, and integration tests against a seeded database verify absence across scopes, drill levels, filters, and search
- [ ] [R31] A negative test confirms no request parameter or setting restores Coin Dispensers as standalone entries
- [ ] [R32] Tests use only synthetic data and the existing local harness tooling

## Traceability

- [ ] [R33] Every implemented change maps back to AF-104 acceptance criteria or the Golden Repo references `page-and-widget-catalog.md` and `ci-service-api.openapi.yaml`
- [ ] [R34] Every non-blocking Open Question that was implemented has a recorded decision and one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R35] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Assumptions

### ASM-1
- [R36] Statement: "Device inventory" in AC2 refers to the same inventory listing surface family as the Current Device Inventory (the `/inventory` route and its device lists), not a separate page
- [R37] Source: AF-104 acceptance criteria (AC1 and AC2); `page-and-widget-catalog.md` lists only the Current device inventory (`/inventory`) and the Historical EOD inventory
- [R38] Rationale: The story names "Current Device Inventory" and "device inventory" separately without defining the second; no other device-list page is named for it
- [R39] Potential impact: If a distinct "device inventory" view exists, it would need its own exclusion check
- [R40] Confidence: medium
- [R41] Recommended resolution: Product owner confirms which pages and endpoints count as "device inventory"

### ASM-2
- [R42] Statement: "Every drill level where devices are listed" means region, branch/site, and device levels in the inventory views
- [R43] Source: AF-104 AC3; Region → Branch/Site → Device hierarchy in `personas-and-roles.md` and the product overview
- [R44] Rationale: The drill levels are not enumerated in the story; the product hierarchy is the nearest source
- [R45] Potential impact: A level or view missed by this interpretation would still list Coin Dispensers
- [R46] Confidence: medium
- [R47] Recommended resolution: Product owner confirms the list of levels and views covered

### ASM-3
- [R48] Statement: The exclusion is enforced in the server-side inventory query or view layer rather than only in the frontend
- [R49] Source: AF-104 AC5 ("no user-selectable option"); `ci-service-api.openapi.yaml` summary endpoint; architecture principle that scope is applied by the service
- [R50] Rationale: Server-side enforcement is the only way to guarantee that no filter, search, or direct request can restore Coin Dispensers
- [R51] Potential impact: Changes to shared views or queries may affect other consumers if they reuse the same query
- [R52] Confidence: high
- [R53] Recommended resolution: Architecture owner confirms the shared query or view location and review consumers

## Notes

- [R54] Never resolve an Open Question silently. In an unattended run, record the chosen assumption and rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R55] Mark an item complete only after verifying actual implementation code and behavior.