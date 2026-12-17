# Feature: As an analyst, I want average discrepancy values in the Overstock analysis widget shown in the warning colour so that I can spot discrepancies at a glance
Status: NEW
Owner: Astra
Last Updated: 2026-12-17

## Summary

The Overstock analysis widget presents average discrepancy values for flagged devices. Today these values are not visually differentiated, so analysts cannot quickly pick out discrepancies. This feature renders every average discrepancy value shown in the Overstock analysis widget in the warning colour, so an analyst can spot discrepancies at a glance.

Expected outcome: an analyst viewing the Overstock analysis widget sees all average discrepancy values in the warning colour, and sees them in no other colour.

## Scope

**In scope**
- Rendering each average discrepancy value displayed in the Overstock analysis widget in the warning colour (US AF-77).
- Cases where the widget shows several average discrepancy values; each one uses the warning colour.

**Out of scope**
- Changing how average discrepancy values are calculated, flagged or thresholded.
- Colouring of any other value in the widget, or of any other widget or page.
- The Overstock Analysis detail page (`/overstock`), unless it displays the widget's average discrepancy values (see Open Questions).
- New data, endpoints, settings or thresholds.
- Product delivery timelines and TDD test artifacts (per generation constraints).

## Application Type & Platform Context

- User-selected architecture style: monolith.
- User-selected application types / admitted job-settings classification: not provided in the job settings. The Golden Repo describes the Cash Intelligence UI as a React web component (`kbop-cash-intelligence`) built on the Prism design system (`cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`); whether further platforms apply is an Open Question.
- Delivery order: not stated.

## Actors and Permissions

| Actor | Source | Access |
|---|---|---|
| Analyst | US AF-77 | Views the Overstock analysis widget and its average discrepancy values. |

- Per `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`, "analyst" is a descriptive actor label; whether it maps to Admin or User is not stated (OQ-012 in the Golden Repo). Admin and User roles can access all analytics pages, scoped to assigned branches/sites for User.
- No new permissions are introduced by this feature. The colour treatment applies identically to every viewer who can see the widget.

## Feature Development Intent

This is feature-development work on an existing widget. The behavior to build is a presentation change: each average discrepancy value in the Overstock analysis widget must be rendered in the warning colour. The delivered outcome is a consistent, at-a-glance visual signal for discrepancies, with no change to the underlying data or calculations.

## UI Design & Interaction Contract

**Widget context**
- The Overstock analysis widget is one of the Dashboard widgets (route `/overstock`, device scope: ATMs and TCRs, Coin Dispensers excluded) per `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`.

**Colour behavior**
- Every average discrepancy value displayed in the widget is rendered in the warning colour.
- When the widget shows several average discrepancy values, each one uses the warning colour.
- Average discrepancy values do not appear in any colour other than the warning colour within the widget.

**Design-system conventions (non-normative guidance)**
- The warning colour must be applied through the Prism semantic colour tokens rather than a hard-coded value. Prism token naming follows `{bg|fg|border}/{family}/{role}[-{state}]` (`cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`). The specific warning token (for example, a `fg/…` warning role) is not stated in the source and is an Open Question.
- Any visible text or label copy touched by this change follows sentence case, with no trailing colons on labels and numerals for countable values (same Prism guidance file).

**Not specified by source** (see Open Questions): hover/focus/selected states, text vs background application of the colour, accessibility contrast handling, and treatment of empty or null values.

## API Contract

No API changes. The source describes only a presentation change; no new or modified endpoints, inputs, outputs, errors or integration behavior are specified. Existing data supplying average discrepancy values to the widget is unchanged.

## Business Logic & Rules

- All average discrepancy values in the Overstock analysis widget are rendered in the warning colour; the colour does not vary by value, magnitude, sign, device or any threshold.
- The colour rule is unconditional within the widget: no value of this type may render in a non-warning colour.
- Calculation, flagging and threshold logic for discrepancies and overstock (see `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/business-rules.md` and `02-requirements/default-threshold-settings.md`) is not modified by this feature.

## Data Model & Validation

- No new entities, fields, reference data or retention changes.
- No new validation rules. The feature consumes existing average discrepancy values as already provided to the widget.
- No end-customer personal data is involved (consistent with principle P10 in `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`).

## Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | Every average discrepancy value displayed in the Overstock analysis widget SHALL be rendered in the warning colour. |
| FR-2 | When the widget displays more than one average discrepancy value, each value SHALL be rendered in the warning colour. |
| FR-3 | Average discrepancy values SHALL NOT be rendered in any colour other than the warning colour within the Overstock analysis widget. |
| FR-4 | The warning colour SHALL be applied via the design system's warning colour (Prism semantic token) rather than an ad hoc colour value; the exact token is subject to Open Question OQ-2. |

## Non-Functional Requirements

- **Consistency:** the warning colour used must match the product's defined warning colour so it is recognised consistently across the application (source-supported by the "warning colour" term in US AF-77).
- **Design-system alignment:** colour is applied using Prism naming/token conventions (non-normative guidance, see Applicable Engineering Guidance).
- **Accessibility, performance, security, observability:** no specific requirements are stated in the source for this feature; accessibility contrast expectations are an Open Question (OQ-3). No security or data-handling impact.

## Applicable Engineering Guidance

Non-normative engineering guidance; not promoted to requirements.

- `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md` — Prism token naming (`{bg|fg|border}/{family}/{role}[-{state}]`) and sentence-case copy conventions for any touched UI text.
- `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md` — the frontend is a React web component on a vendored Prism copy; changes extend the existing frontend rather than creating new infrastructure.
- `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md` — identifies the Overstock analysis widget, its route and device scope.

## Acceptance Scenarios

**Scenario 1: Single average discrepancy value in warning colour**
- Given an analyst is viewing the Overstock analysis widget and it displays one average discrepancy value
- When the widget renders
- Then that average discrepancy value is displayed in the warning colour

**Scenario 2: Multiple average discrepancy values all in warning colour**
- Given the widget displays several average discrepancy values (for example, for several flagged devices)
- When the widget renders
- Then each average discrepancy value is displayed in the warning colour

**Scenario 3: No other colour for average discrepancy values**
- Given the widget is rendered with any set of average discrepancy values
- When an analyst inspects the displayed values
- Then no average discrepancy value appears in any colour other than the warning colour

**Scenario 4: Colour does not depend on value (alternate path)**
- Given average discrepancy values of differing magnitudes in the widget
- When the widget renders
- Then all of them are in the warning colour regardless of magnitude

**Scenario 5: Widget with no average discrepancy values (edge, behavior unspecified)**
- Given the widget has no average discrepancy values to display
- When the widget renders
- Then no average discrepancy value is shown and no colour treatment is applied; empty-state presentation is governed by existing behavior (see OQ-4)

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| US AF-77 | FR-1: each average discrepancy value in warning colour | "Every average discrepancy value displayed in the Overstock analysis widget is rendered in the warning colour" | Scenario 1, Scenario 4 |
| US AF-77 | FR-2: multiple values each use warning colour | "When the widget shows several average discrepancy values, each one uses the warning colour" | Scenario 2 |
| US AF-77 | FR-3: no other colour used | "Average discrepancy values do not appear in any colour other than the warning colour within the widget" | Scenario 3 |
| US AF-77 / Prism guidance | FR-4: use design-system warning colour | Derived from "warning colour" term; token pending OQ-2 | Scenario 1–3 (visual verification against the design-system token) |

## Open Questions

- **OQ-1:** Which values count as "average discrepancy values" in the widget, and where exactly in the widget are they displayed (summary figures, per-device rows, chart labels, tooltips)?
- **OQ-2:** Which Prism semantic token represents "the warning colour" (for example, which `fg/…` or `bg/…` role), and is it applied to text only or also to background/badge?
- **OQ-3:** Are there accessibility expectations (minimum contrast ratio, non-colour cues such as an icon or text) for warning-coloured values?
- **OQ-4:** How should zero, null or "not available" average discrepancy values be presented — warning colour or default?
- **OQ-5:** Does the same colour treatment apply to average discrepancy values on the Overstock Analysis detail page (`/overstock`), or only to the dashboard widget?
- **OQ-6:** Should the warning colour change under interaction states (hover, focus, selected, disabled) or in any print/export output?
- **OQ-7:** Which application types and platforms (web, other) apply, since job settings were not provided?
- **OQ-8:** Does "analyst" map to the Admin or User role, or is access to the widget identical to the existing Overstock analysis widget access (Golden Repo OQ-012)?

## Source References

- **Feature:** 10690 — "As an analyst, I want average discrepancy values in the Overstock analysis widget shown in the warning colour so that I can spot discrepancies at a glance"
- **User story:** AF-77 (and its three acceptance criteria)
- **BRD references:** none provided
- **Golden Repo files used:**
  - `cash-intelligence-golden-repo/cash-intelligence/domain/page-and-widget-catalog.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/01-business-product/personas-and-roles.md`
  - `cash-intelligence-golden-repo/global/03-engineering-architecture/prism-naming-and-casing.md`
  - `cash-intelligence-golden-repo/automation-cash-intelligence/05-delivery/code-repo-baseline.md`
  - `cash-intelligence-golden-repo/cash-intelligence/architecture/architecture-overview.md`