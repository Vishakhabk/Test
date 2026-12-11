---
id: REQ-CI-OQ
title: Assumptions, Dependencies and Open Questions
artifact_type: open-questions-register
status: draft
content_state: derived
owner_role: TBC
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-XR-TDD-001"
  - "SRC-JIRA-BAP-001"
  - "SRC-CI-RES-001"
  - "SRC-PRISM-UI-001"
  - "SRC-CLAUDE-PRISM-001"
last_updated: 2026-11-19
review_due: TBC
---


# Assumptions, Dependencies and Open Questions

Astra flows must carry these forward, not resolve them. Each item names the source gap that raised it.

## Open questions

| ID | Question | Where it arises |
|---|---|---|
| OQ-001 | Four CSV export filenames begin with "Meridian Bank" while the audit report title uses the placeholder "{Client}". Is "Meridian Bank" a sample/placeholder client name, and should filenames use the signed-in institution's name? | `REQ-CI-HEOD-006`, `REQ-CI-AUSE-007`, `REQ-CI-COM-008`, `REQ-CI-TUH-005/006` vs `REQ-CI-HEOD-007` |
| OQ-002 | Which "host system" provides a Service Provider's serviced device models, and how are roles and assigned branches/sites provisioned? | `REQ-CI-ROLE-004`, `REQ-CI-PROF-001` |
| OQ-003 | Naming consistency: section "TCR Device Health" vs page title "TCR/TCD Maintenance Status"; "TCR Usage Health" vs "TCR/TCD Usage and Health"; Dashboard widget "Device usage" (non-coin-dispenser devices) routes to `/usage` while the detail page "ATM Usage" is ATM-only. "TCD" is never defined. | `REQ-CI-ROLE-003`, `REQ-CI-DASH-002/009`, `REQ-CI-TDH-001`, `REQ-CI-AUSE-001`, `REQ-CI-TUH-006` |
| OQ-004 | Routes are stated only for the seven widget pages. What are the routes for Branch Cash Positioning, TCR Usage Health, Settings and Profile? | `REQ-CI-DASH-002` |
| OQ-005 | No non-functional requirements (performance, availability, security beyond RBAC, audit logging, accessibility, browser support, data retention) are stated. | Whole source |
| OQ-006 | Technology stack, hosting, data sources and ingestion for device, transaction, order, error and user data are not stated. | Whole source |
| OQ-007 | What is "enterprise access" on the Profile page, and how does it relate to the Admin role? | `REQ-CI-PROF-001` |
| OQ-008 | What is the "minimum working balance floor" used in the rebalancing target? No value or rule is given. | `REQ-CI-BCP-006` |
| OQ-009 | How are "predicted usage", "days until empty", "days until full" and "projected to run empty" computed? No forecasting method is stated. | `REQ-CI-COM-003/004/005/006`, `REQ-CI-BCP-002` |
| OQ-010 | How are alert emails sent, and how is "client local time" determined? | `REQ-CI-TDH-006`, `REQ-CI-SET-002` |
| OQ-011 | Order recommendation results show a $100/$20/$10 breakdown, but the CSV export lists $100/$50/$20/$10/$5/$1 bill counts. Is the difference intended? | `REQ-CI-COM-007` vs `REQ-CI-COM-008` |
| OQ-012 | Are "analyst", "service coordinator" and "cash operations user" distinct roles, or labels for Admin/User? | User-story actors |
| OQ-013 | The Dashboard has seven widgets, but Branch Cash Positioning and TCR Usage Health have no widget. Is that intended? | `REQ-CI-DASH-001` |
| OQ-014 | Every "Work Items" cell in the source is empty. Jira R1 stories exist (`SRC-JIRA-BAP-001`, project `BAP`), while the delivery model places the generated backlog in project `ACI`. Which project holds the R1 backlog, and how do the existing stories relate to the `REQ-CI-*` rows? | All requirement tables; `05-delivery/delivery-model-and-gates.md` |
| OQ-015 | Owner roles, sponsor, timeline and success measures are not stated anywhere. | Project charter |
| OQ-016 | Do the Current Device Inventory summary cards (Total devices, Total cash in fleet) follow the Device Type filter? `REQ-CI-CDI-005` says the filter applies at all drill levels; the cards are not a drill level, and `REQ-CI-CDI-001` says "all devices". Raised by Astra's backlog generation, 2026-11-12. | `REQ-CI-CDI-001`, `REQ-CI-CDI-005` |
| OQ-017 | Which Prism page template and components does each Cash Intelligence screen use? The source states routes, widgets and common page patterns but no design-system mapping; `03-design-architecture/prism-ui-layer-map.md` is a proposal awaiting the Lead Product Owner and the product design owner. | `REQ-CI-DASH-001/002`, every page area; `ARC-KIN-CI-004` |
| OQ-018 | Charts: the source states chart behaviour (thousands abbreviation, currency tooltips) on every report page. Prism supplies eight series colour tokens (`chart/1`–`chart/8`) and rules against decorative chart styling, but names no chart library and ships no chart theme. Which chart library and theme does Cash Intelligence use, and who owns the theme? | Every chart in the source; SRC-PRISM-UI-001 ai-resources/design.md §Reject generated-UI reflexes |
| OQ-019 | Proposed baseline: R1 specifies against the components of Prism 3.0.0 and builds on the template's vendored Prism copy until the DEC-023 switch, then on the first qualifying release, with every `@kinective` package on the same version. 85 of the 95 published components are *legacy* (original API, not yet matched to Figma), and 18 reference-build components, including Table bar, Table cell, Table footer, Table header cell, Table row, Sticky action bar, Login, Multi-factor challenge and Password reset, are not published. Which screens wait for component wave 1, and is the Dialog update (!33) expected before R1? | Every page area; SRC-PRISM-UI-001 docs/reference/README.md §What is still to come; `global/03-engineering-architecture/prism-availability.md` |
| OQ-020 | Does R1 require any component that exists only in Figma (the six AI organisms, the seven Workflow organisms, Quick action, Preview header, Detail line, Description item, Choice tile, Choice card, Promo card)? If so, which composition of shipped components stands in, and who decides? | `SRC-CLAUDE-PRISM-001 §Figma-only`; `ARC-KIN-CI-004` |
| OQ-021 | Accessibility is not stated as a requirement (OQ-005). Prism builds to WCAG 2.2 Level AA as an authoring target, not a conformance claim. Is WCAG 2.2 AA the Cash Intelligence requirement, who tests the assembled product, and what may be stated to customers? Kinective Legal review applies. | OQ-005; SRC-PRISM-UI-001 ai-resources/accessibility.md |
| OQ-022 | R1 business scope: the PRD proposes an MVP / fast-follow / later split, while this repository treats all 84 requirement rows as R1. Which rows are in R1, and who decides? | `SRC-CONF-PRD-001`; `05-delivery/delivery-model-and-gates.md` §3 |
| OQ-023 | User administration: Jira rejected the Users and Login epics and the PRD places user administration in the host system, yet granting a CI role, assigned branches and serviced device models needs a home. The architecture's API has user-administration operations (`GET /users`, `PUT /users/{userId}/access`) that no requirement row asks for. Does CI own these screens in R1, or the host (see OQ-002)? | `REQ-CI-ROLE-001`, `-002`, `-004`; `SRC-JIRA-BAP-001`; `SRC-CONF-PRD-001`; architecture §2b |
| OQ-024 | The source says every threshold is configurable in Settings, but no Settings requirement row covers the *branch cash variance threshold* (20%) or the *branch rebalance target days* (14). Are they configurable in R1, and on which Settings section? | `default-threshold-settings.md`; `req-settings.md`; `REQ-CI-BCP-004`, `-006` |
| OQ-025 | Overstock: is a device flagged over the page's Period pill or over the configurable lookback (90 days)? Neither Overstock Analysis nor TCR Usage Health states a default period. (The architecture's Q40 asks the same from the design side.) | `REQ-CI-OSA-002`, `-005`; `REQ-CI-TUH-002`; `default-threshold-settings.md` |
| OQ-026 | `REQ-CI-TDH-006` says the alert checker "runs on page load and every 4 hours", while reminders go "at the configured time of day". A page-load checker is a prototype mechanism; the architecture uses a background sweep. Is the requirement the outcome (first alert promptly, reminders at the configured time) rather than the mechanism, and how promptly is "immediately"? | `REQ-CI-TDH-006`; architecture §10.3 |
| OQ-027 | Profile is for any signed-in user (`REQ-CI-PROF-001`), but Service Providers are limited to two pages (`REQ-CI-ROLE-003`). May a Service Provider open Profile? The architecture's API excludes them. | `REQ-CI-PROF-001`; `REQ-CI-ROLE-003` |

## Dependencies

| ID | Dependency | Status |
|---|---|---|
| DEP-001 | Cash Intelligence prototype (`cash-analytics`) as a possible future source | Excluded from this draft by instruction |
| DEP-002 | Prism 2.0 (`SRC-PRISM-UI-001`): until the switch, the Prism copy vendored in the Crossroads micro-frontend template; then, from JFrog Artifactory (`kux-npm-dev-local`, access token required), the first published release that supports React 19 and has the rail-panel Sidebar, with a matching `crcommons-mfe-web` (DEC-023); and the component waves tracked in Jira PDS | Ingested 2026-11-19 (DEC-017); screens waiting on wave 1 open (OQ-019) |
| DEP-003 | Host system providing roles, assigned branches/sites and serviced device models | Unidentified (OQ-002) |
| DEP-004 | Confluence page owner to confirm v30 as the approved baseline and resolve open questions | Pending |
| DEP-005 | Crossroads platform team: the services SDK and its Config Client (Q62), publishing of the Crossroads libraries (Q61), the Ingress Gateway route and batch interface for the CO connector (Q43), the browser route and token audience (Q48), email egress (Q13, Q35b), database hosting (Q21), the migration runner (Q50), go-live gates (Q35a), test doubles (Q49) | Open; accountable role and needed-by date TBC. The code repository's temporary measures TM-01, TM-02, TM-03, TM-06 and TM-08 wait on it |
| DEP-006 | KBOP identity: registration prerequisites, claims and partner sign-in (Q1, Q33) | Open; accountable role and needed-by date TBC |
| DEP-007 | iQ team: the feed agreement (Kafka topic, key, deletes, reference tables; Q3) and contract tests against a development instance (Q51, Q53) | Open; accountable role and needed-by date TBC |
| DEP-008 | Link/S4 and Cash Optimizer teams: notice of schema changes, CO versions in the field and contract tests against development instances (Q52, Q53, Q63); the ATM bill-acceptor fill source (Q16) | Open; accountable role and needed-by date TBC |
| DEP-009 | Prism design system: a release that supports React 19 and has the rail-panel Sidebar, with a matching `crcommons-mfe-web` (DEC-023, Q60); component wave 1 (OQ-019) | Open; accountable role and needed-by date TBC. Code repository TM-07 waits on it |
| DEP-010 | Kinective Legal: review of the architecture files marked "Legal review required" and of the compliance questions (Q11 retention, Q26 staff access, Q39, Q46, Q54, Q56; OQ-021 accessibility) | Not started; accountable role and needed-by date TBC. A gate for selecting the Architecture Context Pack (`docs/architecture-context-pack.md`) |
| DEP-011 | Lead Product Owner: agreement to DEC-006, DEC-007 and DEC-012, the R1 scope (OQ-022) and the product-owned open questions | Pending; needed-by date TBC |

## Assumptions (planning only — not requirements)

| ID | Assumption | Basis |
|---|---|---|
| A-001 | Confluence page version 30 (2026-10-19) is the current working baseline for Cash Intelligence requirements. | It is the only version available; approval status is not recorded on the page. |

## Architecture questions

The architecture's own open questions (`Q1`–`Q63`) and how the architecture answers the OQs above are in `products/cash-intelligence/architecture/open-questions.md`. They are part of the architecture context, not of the business requirements.
