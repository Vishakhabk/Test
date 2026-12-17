# Feature: As a user, I want customer- and product-specific facts to trace to a source registered in the project source index so that generated content can be verified
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

Generated project content (specs, BRDs, requirement registers and similar artifacts) must not rely on unsupported customer- or product-specific facts. Each project keeps a source index (`source-index.md`) that registers the sources its facts come from. This feature requires that every customer-specific fact and every product-specific fact in project content traces to a source registered in that project's `source-index.md`, and that any such fact whose source is **not** registered is **flagged as untraceable** and **not accepted as established**.

The expected outcome is that a reviewer can verify any customer- or product-specific statement in generated content by following it to a registered source, and that unsupported statements are visibly distinguished from established facts instead of being silently accepted.

This feature implements and enforces Golden Repo Charter principle 1 ("Customer- and product-specific facts must trace to a registered source in the project's `source-index.md`") and the related principle 2 (unknowns remain Open Questions and are never silently promoted to requirements) — see `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md`.

## Scope

**In scope**
- Each customer-specific fact in project content traces to a source registered in the project's `source-index.md` (AC-1).
- Each product-specific fact in project content traces to a source registered in the project's `source-index.md` (AC-2).
- A customer- or product-specific fact whose source is not registered is flagged as untraceable and is not accepted as established (AC-3).

**Out of scope**
- Archiving deprecated documents and labelling document bodies by status (covered by separate items, per the user story).
- Authoring or approving the content of `source-index.md` entries themselves beyond the registration requirement (no source-supported rule for source approval workflow is stated; see Open Questions).
- Product delivery timelines or sprint calendars, and TDD test artifacts (generation non-goals).

## Application Type & Platform Context

- User-selected architecture style: **monolith** (configuration only).
- User-selected / admitted application types: not provided in the job settings. The heuristic application-type hint is "unknown" and is not used as evidence. Whether this traceability check runs in a UI, an API, a document-generation pipeline, or a repository check is not stated; see Open Questions.
- Delivery order and platform specifics: not stated in the backlog; see Open Questions.

## Actors and Permissions

| Actor | Source support | Notes |
|---|---|---|
| User | User story ("As a user…") | Consumes generated content and verifies it by following facts to registered sources. |
| System / generation process | Golden Repo Charter and user story intent | Produces content and must trace/flag facts. |

Permissions (who may register a source in `source-index.md`, who may clear an "untraceable" flag) are not stated in the source. See Open Questions.

## Feature Development Intent

This is feature-development work: build the behavior by which project content links each customer- and product-specific fact to a registered entry in the project's `source-index.md`, and by which facts lacking a registered source are flagged as untraceable rather than accepted. The delivered outcome is verifiable generated content, consistent with the Golden Repo Charter (principles 1 and 2).

## UI Design & Interaction Contract

The source does not define any screens, layouts, navigation, or interaction patterns for this feature. No UI contract is invented.

Where any user-visible text is later produced for this feature (flag labels, messages), the following non-normative Golden Repo guidance applies (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`): labels, messages and descriptions use sentence case; error messages say how to fix the problem; no trailing colons on labels; no terminal period on single-phrase labels/badges; numerals for countable items. Whether and how the "untraceable" flag is presented in a UI is an Open Question.

## API Contract

The source does not define any API operations, inputs, outputs, errors or integrations for this feature. No endpoints are invented. See Open Questions.

## Business Logic & Rules

- **BR-1 (customer facts):** A customer-specific fact in project content is valid as an established fact only if it references a source registered in the project's `source-index.md`.
- **BR-2 (product facts):** A product-specific fact in project content is valid as an established fact only if it references a source registered in the project's `source-index.md`.
- **BR-3 (untraceable facts):** A customer- or product-specific fact whose source is not registered in the source index is flagged as untraceable and is not accepted as established.
- **BR-4 (unknowns):** Facts that cannot be traced remain open questions and are not silently promoted to requirements (Golden Repo Charter principle 2).
- **BR-5 (registry scope):** The source registry for a project is that project's own `source-index.md` (Golden Repo `repo-manifest.yaml` identifies the project's source registry as `projects/branch-automation-cash-intelligence/08-evidence-decisions/source-index.md` for the Cash Intelligence project).

Out-of-scope logic: document status labelling and archiving of deprecated documents.

## Data Model & Validation

Source-supported entities only:
- **Source index (`source-index.md`)** — per-project register of sources. Individual field definitions (e.g., source ID format, authority, status) are not specified in this feature's source; they are not invented here. See Open Questions.
- **Fact (customer-specific or product-specific)** — a statement in project content that must reference a registered source.
- **Traceability status** — at minimum two outcomes follow from the acceptance criteria: *traced to a registered source* and *untraceable (flagged, not accepted as established)*.

Validation rules:
- V-1: A customer-specific fact must resolve to a source registered in the project's `source-index.md`.
- V-2: A product-specific fact must resolve to a source registered in the project's `source-index.md`.
- V-3: A fact that does not resolve is flagged as untraceable and not accepted as established.

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | Every customer-specific fact in project content shall reference a source registered in the project's `source-index.md`. (AC-1) |
| FR-2 | Every product-specific fact in project content shall reference a source registered in the project's `source-index.md`. (AC-2) |
| FR-3 | A customer- or product-specific fact whose source is not registered in the source index shall be flagged as untraceable. (AC-3) |
| FR-4 | A fact flagged as untraceable shall not be accepted as established. (AC-3) |
| FR-5 | Facts that cannot be traced shall be carried as open questions rather than silently promoted to requirements. (Golden Repo Charter principle 2) |

## Non-Functional Requirements

No performance, accessibility, reliability, security, compliance, or observability targets are stated for this feature in the source. None are invented. Applicable cross-cutting Golden Repo constraints (non-normative; see next section) concern not placing secrets, credentials or personal data in content.

## Applicable Engineering Guidance

Non-normative engineering guidance (not requirements):

- `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md` — Charter principles on traceability to `source-index.md`, unknowns remaining Open Questions, content staying `draft` until an owner approves it, and prohibition of secrets, credentials, uncontrolled production data and personal data.
- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — Sentence-case and error-message conventions for any user-visible text produced for flags or messages.
- `cash-intelligence-golden-repo/repo-manifest.yaml` — Identifies the project's source registry location (`source_registry_ref`).

## Acceptance Scenarios

**Scenario 1 — Customer-specific fact with registered source (happy path)**
- Given project content contains a customer-specific fact
- And the fact references a source registered in the project's `source-index.md`
- When the content is checked for traceability
- Then the fact is recognised as traceable to that registered source

**Scenario 2 — Product-specific fact with registered source (happy path)**
- Given project content contains a product-specific fact
- And the fact references a source registered in the project's `source-index.md`
- When the content is checked for traceability
- Then the fact is recognised as traceable to that registered source

**Scenario 3 — Customer-specific fact without registered source (failure path)**
- Given project content contains a customer-specific fact
- And its source is not registered in the project's `source-index.md`
- When the content is checked for traceability
- Then the fact is flagged as untraceable
- And the fact is not accepted as established

**Scenario 4 — Product-specific fact without registered source (failure path)**
- Given project content contains a product-specific fact
- And its source is not registered in the project's `source-index.md`
- When the content is checked for traceability
- Then the fact is flagged as untraceable
- And the fact is not accepted as established

**Scenario 5 — Fact with no source reference at all (failure path)**
- Given project content contains a customer- or product-specific fact with no source reference
- When the content is checked for traceability
- Then the fact is flagged as untraceable
- And the fact is not accepted as established

**Scenario 6 — Source later registered (alternate path)**
- Given a fact was flagged as untraceable because its source was not registered
- When the source is subsequently registered in the project's `source-index.md` and the fact references it
- Then the fact is recognised as traceable to that registered source
- *(Behavior of re-evaluation timing is not stated in the source; see Open Questions.)*

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| US AF-145 | FR-1: Customer-specific facts trace to a registered source | AC-1: Each customer-specific fact traces to a source registered in `source-index.md` | Scenarios 1, 3, 5 |
| US AF-145 | FR-2: Product-specific facts trace to a registered source | AC-2: Each product-specific fact traces to a source registered in `source-index.md` | Scenarios 2, 4, 5 |
| US AF-145 | FR-3: Unregistered-source facts are flagged untraceable | AC-3: Fact with unregistered source is flagged as untraceable | Scenarios 3, 4, 5 |
| US AF-145 | FR-4: Untraceable facts are not accepted as established | AC-3: Fact is not accepted as established | Scenarios 3, 4, 5 |
| GR-GOV-001 (Charter principles 1–2) | FR-5: Untraceable facts carried as open questions | Charter principle 2 | Scenarios 3, 4, 5 (flag outcome) |
| Feature 10758 | FR-1 – FR-5 | AC-1 – AC-3 | Scenarios 1–6 |

## Open Questions

1. **Where does the check run and in what form?** (UI, API, generation pipeline, repository/CI check) — not stated; no screens, endpoints or jobs are defined.
2. **How is a fact "referenced" to a source?** Citation format, identifier format and where the reference lives in the content are not defined.
3. **How are customer-specific vs product-specific facts identified?** No classification rule is stated.
4. **What does the "untraceable" flag look like and where does it appear?** Presentation, wording, and any user-facing message are not defined.
5. **What are the required fields of a `source-index.md` entry** (e.g., ID, title, type, authority, status), and what makes a source "registered"? Not defined in this feature's source.
6. **Who may register a source, and who may clear or override an untraceable flag?** Permissions and approvals are not stated.
7. **Is the check blocking or advisory?** AC-3 says untraceable facts are "not accepted as established", but whether content generation or publication is blocked is not stated.
8. **When is traceability re-evaluated** after a source is registered or removed (Scenario 6)?
9. **Is an auditable record of flagged facts required** (and where would it be stored)? Not stated.
10. **Scope of "project content":** which artifact types (specs, BRDs, requirement registers, code comments, etc.) are covered is not stated.
11. **Application type and delivery order** for this feature are not provided in job settings.

## Source References

- Feature ID / Reference: 10758 — "As a user, I want customer- and product-specific facts to trace to a source registered in the project source index so that generated content can be verified"
- User Story: US AF-145 (including its three acceptance criteria and its out-of-scope statement)
- Golden Repo (applied): `cash-intelligence-golden-repo/global/00-control-plane/golden-repo-charter.md` (GR-GOV-001) — principles 1 and 2
- Golden Repo (applied, non-normative guidance): `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — sentence-case and message conventions for any user-visible text
- Golden Repo (applied, context): `cash-intelligence-golden-repo/repo-manifest.yaml` — `source_registry_ref` identifying the project's source index location
- Golden Repo files reviewed and not applicable to this feature (not used to derive requirements): architecture, data, integration, requirement-register and delivery files supplied in SOURCE CONTEXT (e.g., `audit-and-security.md`, `ddl-deviations.md`, `freshness-options.md`, `req-historic-eod-inventory.md`, `req-tcr-usage-health.md`, `harness-intent.md`, `code-repo-baseline.md`).