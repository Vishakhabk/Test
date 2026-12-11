---
id: EVID-KIN-CI-001
title: Source Index and Authority Register
artifact_type: source-index
status: draft
content_state: derived
owner_role: Golden Repo Administrator
applies_to:
  - PRJ-KIN-BRAU-CI
source_of_truth: golden-repo
source_refs:
  - "SRC-CONF-CIR-001"
  - "SRC-ASTRA-IMPL-001"
  - "SRC-REF-GR-001"
  - "SRC-XR-TDD-001"
  - "SRC-JIRA-BAP-001"
  - "SRC-CONF-PRD-001"
  - "SRC-CI-RES-001"
  - "SRC-PRISM-UI-001"
  - "SRC-FIGMA-PRISM-001"
  - "SRC-CLAUDE-PRISM-001"
  - "SRC-DOC-PRISM-001"
  - "SRC-MTG-PRISM-001"
last_updated: 2026-11-19
review_due: TBC
---


# Source Index and Authority Register

| Source ID | Source | Authority for Cash Intelligence facts | Usage |
|---|---|---|---|
| `SRC-CONF-CIR-001` | Confluence page *Cash Intelligence Requirements*, space BrAu (Branch Automation), page ID 2473689093, version 30, last modified 2026-10-19, read 2026-10-28 | **Primary and only authoritative source** | All requirements, rules, roles, thresholds |
| `SRC-ASTRA-IMPL-001` | *Astra Golden Repository Guideline — Current Implementation Standard* (uploaded file `Astra_Golden_Repo_Current_Implementation_Guideline.md`) | Not a Cash Intelligence source | Repository structure, content rules, Astra boundaries |
| `SRC-REF-GR-001` | *Northline Grocers Golden Repo v2* (uploaded zip) | **Never authoritative** | Structural pattern reference only |
| `SRC-PROTO-001` | Cash Intelligence prototype `cash-analytics` | Not ingested | Excluded from this draft by instruction |
| `SRC-PRISM-UI-001` | Prism 2.0 design-system repository: GitLab `kinective.io/internal/ux/prism/prism2.0`, branch `monorepo`, commit `8c4c80bb` (2026-11-18), release 3.0.0 (2026-11-13); files read: `ai-resources/AGENTS.md`, `design.md`, `accessibility.md`, `casing.md`, `CHANGELOG.md`, `README.md`, `docs/USING-PRISM.md`, `docs/reference/README.md`, `packages/prism-mcp/README.md`, `docs/DECISIONS.md`; read 2026-11-19 (record: `source-records/prism2.0-monorepo-8c4c80bb.md`) | **Authoritative for the Prism UI layer** (tokens, components and their status, agent rules, accessibility targets, naming, package access); not a source of Cash Intelligence product facts. Wins over `SRC-CLAUDE-PRISM-001` and `SRC-DOC-PRISM-001` where they differ. Ingested from 2026-11-19 (DEC-017); the hold of DEC-003 is lifted | UI-layer rules, the token and component vocabulary, component availability, build-stage wiring; cited `SRC-PRISM-UI-001 <path> §<heading as written>` |
| `SRC-FIGMA-PRISM-001` | Figma file *Prism 2.0*, `Dbh3fLPGHxMLttXZVbpIMs` | Prism's own design source of truth (SRC-PRISM-UI-001 README.md); **not ingested**: not readable by Astra | Referenced only; its values reach this repository through `SRC-PRISM-UI-001` |
| `SRC-CLAUDE-PRISM-001` | Claude Design artifact *Prism Design System*, claude.ai artifact `7i5rg89uGXunHyDUEAzHnY`, version 44, synced from the Prism Figma-matched reference build on 2026-10-22; read 2026-10-27 | Secondary: renders the reference build, which is ahead of the published packages; `SRC-PRISM-UI-001` wins where they differ | The Figma-only component list, the page templates |
| `SRC-DOC-PRISM-001` | *Prism and the Golden Repo*, Word document by the Sr. Product Design Manager, 2026-10-22, shared in Slack (`prism_and_the_golden_repo.docx`) | Secondary: intent and plan for Prism in the Golden Repo; superseded by `SRC-PRISM-UI-001` where they differ | Tier placement of Prism content; the precedence between a product Figma file and Prism |
| `SRC-MTG-PRISM-001` | Meeting *Prism UI Layer — Golden Repo — Cash Intelligence*, 2026-10-29, Teams transcript | Secondary: decisions and instructions only, no product facts | Curate Markdown rather than ingest Figma; validate adherence with a designer |
| `SRC-XR-TDD-001` | Crossroads Foundation *Technical Design Document* v0.5 (Draft, 2026-10-29): GitLab `kinective.io/internal/platform/crossroads/crossroads-foundation`, commit `8c55357`, `docs/architecture/crossroads-technical-design.md` | Authoritative for **Crossroads platform rules**; not a source of Cash Intelligence product facts | Platform obligations, CI's platform fit; cited `TDD:n` (line n at that commit) |
| `SRC-XR-MFE-001` | Crossroads ABS micro-frontend template, GitLab `kinective.io/internal/platform/crossroads/crossroads-abs-mfe-template`, branch `develop` at `029dde3a` (2026-11-17), with its platform libraries `crossroads-commons` (`develop` at `efef8bec`) and `crossroads-dependency-catalog`. Shared by the Crossroads platform engineer on 2026-11-17 as still subject to change; on 2026-11-19 the same engineer confirmed that `crossroads-docker` does not exist yet and that the template's JDK 17 is incidental (direct messages with the Tech Lead) | Authoritative for **how an ABS frontend is hosted and authenticated on Crossroads** (web component, server half, bearer tokens, Config Client); not a source of Cash Intelligence product facts | §2a, §2b, §11, §14.2, §14.3, DEC-021; cited by repository and commit |
| `SRC-JIRA-BAP-001` | Jira feature release *Cash Intelligence R1* (`BAP-14`) and its epics and stories (`BAP-nn`) | Secondary: reference for the initial scope. `SRC-CONF-CIR-001` wins where they differ | Story keys cited in the architecture |
| `SRC-CONF-PRD-001` | Confluence *Cash Intelligence PRD* v0.1, space BrAu, page ID 2604695582 | Secondary: `SRC-CONF-CIR-001` wins where they differ | Cited as `PRD §n` in the architecture |
| `SRC-CI-RES-001` | Cash Intelligence architecture research and verification notes (`research/00`–`research/95`): source-system code checks (Link/S4, S4DataSync, iQ, Cash Optimizer, KBOP) with file:line evidence, MySQL build and reconciliation runs, the draft DDL and page-query tests (`ddl/`, `tests/`), requirement traces, the Crossroads review and its findings for the Crossroads team. Held by the Cash Intelligence architecture owner; **not in this repository** | Evidence behind the architecture; code wins over notes where they differ | Cited as `research/nn`; available from the architecture owner on request |

## Citation scheme

Citations use the Confluence section headings as written, e.g. `SRC-CONF-CIR-001 §Cash Order Management`, and the repository requirement IDs `REQ-CI-<AREA>-<nnn>`. No page or paragraph numbers are fabricated. The architecture cites `TDD:n` for line n of `SRC-XR-TDD-001`, `BAP-nn` for Jira stories and `research/nn` for `SRC-CI-RES-001`. Prism is cited by file path and section heading, e.g. `SRC-PRISM-UI-001 ai-resources/design.md §Components`.

## Prism UI layer

Prism's own agent documents are carried verbatim in `global/03-engineering-architecture/prism-*.md` (DEC-018) and refreshed from `SRC-PRISM-UI-001` on each Prism release. The legacy Prism v0.1 steering file in the ESP repository and the prototype's styling are excluded (DEC-019).

## Architecture

The architecture files (content state *approved-design*, DEC-006) are authored in this repository by the Cash Intelligence architecture owner. They are not a registered source: they are a design grounded in the sources above, approved by its owner on 2026-11-05 as the R1 baseline.

## Source record

The verbatim page body is retained at `source-records/cash-intelligence-requirements-confluence-v30.md`. The record for `SRC-PRISM-UI-001` is the Git commit itself, with the files and blob IDs listed in `source-records/prism2.0-monorepo-8c4c80bb.md`. Source records are immutable evidence; edit the derived files, not the record.
