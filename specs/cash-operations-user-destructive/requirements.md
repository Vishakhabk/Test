# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: As a cash operations user, I want destructive actions, irreversible submissions and money movement identified before any layout is composed so that risky actions are designed deliberately (Feature 10778; User Story AF-165)

## Functional Acceptance Criteria

- [ ] [R1] Each screen design records a list of its destructive actions, irreversible submissions and money movements as the first design artifact, before any layout is composed
- [ ] [R2] A screen design with no such actions states explicitly that none were found (an empty list is not accepted as "none")
- [ ] [R3] The recorded actions are made available to the layout step so that action placement and treatment follow from them
- [ ] [R4] A screen design whose layout is composed without this list is rejected at design review
- [ ] [R5] The design-review rejection is observable (a defined review check or gate fails when the list is absent)
- [ ] [R6] Choosing the overall screen composition is not implemented here (out of scope; covered separately)
- [ ] [R7] Primary path (screen with risky actions), alternate path (screen with none, stated explicitly) and failure path (layout without the list, rejected) are each covered

## UI Acceptance Criteria

- [ ] [R8] The recorded risk list is exposed in a form the layout step can read and reference per screen
- [ ] [R9] Each screen in the existing Cash Intelligence page catalog (Dashboard, Current Device Inventory, Historic EOD Inventory, ATM Cash Replenish History, Cash Order Management, Overstock Analysis, TCR Device Health, ATM Usage, Branch Cash Positioning, TCR Usage Health, Settings, Profile) has either a recorded risk list or an explicit "none found" statement, per `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
- [ ] [R10] Settings screens and service-record, vault-balance and attachment-upload interactions are assessed for destructive or irreversible actions where source-supported (for example attachment deletion, role or access changes, and user-administration changes that can leave no administrator)
- [ ] [R11] Money-movement assessment covers cash order and replenishment actions on Cash Order Management; any source-supported action there is recorded, and no action is invented
- [ ] [R12] Label and message wording used in the risk list and any resulting UI treatment follows Prism naming and casing: sentence case for labels, buttons and messages, Title Case for names, no trailing colons, no terminal period on labels, per `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
- [ ] [R13] Existing Prism design-system and local UI conventions are followed; no new visual pattern is introduced by this feature
- [ ] [R14] The specific visual treatment of risky actions is not invented; it is deferred to the layout step and to Open Questions (see Notes)

## API and Integration Acceptance Criteria

- [ ] [R15] No new `ci-service` endpoint is required by the source; none is added without a source-supported need (endpoint, host and schema details are Validate, not assumed)
- [ ] [R16] If any recorded action is backed by an existing write use case (user administration, rules, recipients, service records, vault entries, export audit), the list references it and the existing contract remains backward-compatible per `cash-intelligence-golden-repo/cash-intelligence/architecture/ci-service-api.openapi.yaml`
- [ ] [R17] Source-supported write behavior is respected as stated: user administration returns 409 `last_admin` when no administrator would remain; downloads of service-record attachments return 409 `scan_pending` until the file is `clean`
- [ ] [R18] Source-supported exports (EOD CSV, audit report, ATM transactions CSV, cash order estimate CSV, TCR CSVs) are assessed for irreversibility and money-movement relevance per `cash-intelligence-golden-repo/automation-cash-intelligence/03-design-architecture/export-and-report-specifications.md`; none is reclassified without source support
- [ ] [R19] No source-system, Crossroads or Platform Config Service call is added for this feature

## Business Logic and Data Acceptance Criteria

- [ ] [R20] The classification vocabulary is exactly the source's three categories: destructive action, irreversible submission, money movement
- [ ] [R21] The "none found" statement is recorded as an explicit value per screen, distinct from a missing or unreviewed list
- [ ] [R22] Entity, field and persistence details for the risk list are not invented; where storage or format is unspecified they are marked Validate or left as Open Questions
- [ ] [R23] Money movement is assessed against Golden Repo terminology and rules (cash orders, replenishment, vault balances, thresholds) in `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` and `glossary.md`, using the source's own terms
- [ ] [R24] Where a source-supported audit rule applies to a recorded action (admin writes record before/after JSON in their own transaction; the append-only audit log), the action is flagged accordingly per `cash-intelligence-golden-repo/cash-intelligence/architecture/audit-and-security.md`
- [ ] [R25] Edge cases are covered: a screen that gains an action later must update its list; a screen with a mix of read-only and risky actions lists only the risky ones

## Non-Functional Acceptance Criteria

- [ ] [R26] Security and permission expectations are respected: actions limited to Admin remain recorded as such, and Service Provider fail-closed scoping (no serviced models, no devices) is not weakened, per `personas-and-roles.md` and `audit-and-security.md`
- [ ] [R27] No staff personal data, credentials, check images or card data are introduced into the risk list or any design artifact (P10, attachment rule)
- [ ] [R28] Golden Repo terminology (Region, Branch/Site, Device, TCR, TCD, Coin Dispenser, EOD) is used consistently where the list references pages or devices
- [ ] [R29] The implementation does not introduce an unrelated domain, and the monolith architecture style is respected (no new service or deployment unit)
- [ ] [R30] Design review verification (checklist, gate or documented procedure) covers the highest-risk behavior: a layout composed without the list is rejected
- [ ] [R31] Verification steps exist for the three acceptance scenarios: list present with actions, list present stating "none found", and list absent leading to rejection

## Traceability

- [ ] [R32] Every implemented change maps back to the AF-165 acceptance criteria (list before layout; "none found" statement; rejection at design review)
- [ ] [R33] Every Golden Repo file actually used is cited in Source References, and unrelated Golden Repo concepts are left out
- [ ] [R34] Every non-blocking Open Question that was implemented has a recorded decision plus one-line rationale in `specs/<slug>/assumptions.md` (no Open Question is silently assumed)
- [ ] [R35] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Assumptions

### ASM-1
- [R36] Statement: The risk list is a first, mandatory design artifact per screen, and the design-review rejection is a review gate rather than an automated build or runtime check.
- [R37] Source: AF-165 acceptance criteria ("rejected at design review"); the source does not define the enforcement mechanism.
- [R38] Rationale: The criteria describe a review outcome, not an automated validator, so the checklist verifies a review check without prescribing tooling.
- [R39] Potential impact: If an automated gate is intended, additional tooling work is needed.
- [R40] Confidence: medium
- [R41] Recommended resolution: Confirm with the design and architecture owners whether review is manual, template-based, or tool-enforced.

### ASM-2
- [R42] Statement: The in-scope screens for the one-time risk assessment are the pages and sections named in the page and widget catalog.
- [R43] Source: `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`; the feature text says "each screen design" without naming screens.
- [R44] Rationale: The catalog is the only enumerated screen inventory in the Golden Repo.
- [R45] Potential impact: Screens outside the catalog (for example future pages) would need their own lists.
- [R46] Confidence: medium
- [R47] Recommended resolution: Confirm the screen inventory with the Product Owner.

## Notes

- [R48] Never resolve an Open Question silently. In an unattended run, record the chosen assumption and rationale in `specs/<slug>/assumptions.md`; blocking questions must instead hold the feature at needs-clarification.
- [R49] Open Question (do not implement as an assumption): the storage location, format and ownership of the per-screen risk list (design document, spec section, or other) is not stated in the source.
- [R50] Open Question (do not implement as an assumption): the specific layout treatment of risky actions (confirmation, separation, emphasis) is not defined; the source says only that placement and treatment follow from the list.
- [R51] Open Question (do not implement as an assumption): which Golden Repo-defined actions count as "money movement" in a product described as read-mostly analytics over cash records is not stated; only source-supported actions may be recorded.
- [R52] Mark an item complete only after verifying actual implementation code and behavior.