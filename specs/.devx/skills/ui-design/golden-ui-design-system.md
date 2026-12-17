# Golden Repository UI/UX Design System

Generated for: awsqa111226Large FRS
Repository: Selected Golden Repositories
Generated at: 2026-12-14T11:06:42.647Z

## Warnings

- None

## How To Use

- Read this file before UI implementation to align with the Golden Repository design language.
- Apply these design tokens, component rules, and accessibility requirements when building UI.
- Use `golden-ui-design-sources.md` for the exact UI/design source excerpts and file-path attribution.
- Existing UI conventions in the target workspace override generic guidance when they conflict.
- Do not invent tokens, components, screens, or flows that are not defined here.
- Do not require live Golden Repository access inside the implementation workspace.

## Design System

## Design Principles & Brand

### Authority, Sources & Change Order
- `SRC-PRISM-UI-001` (Prism 2.0 design system, release 3.0.0) is the authority for all UI-layer rules: tokens, components, agent rules, accessibility targets, naming, and package access. It wins over the Claude Design artifact and the Prism/Golden Repo doc where they differ.
- The Figma file (`Dbh3fLPGHxMLttXZVbpIMs`, contract 1.0.0) is the source of truth; the repo is brought to it one component at a time.
- Change order: Figma → tokens → components → Claude Design kit → docs. Figma wins on drift.
- Prism docs are copied verbatim and refreshed on each Prism release; where they differ from the Prism repository, the repository wins.
- Prism agent docs are carried verbatim in `global/03-engineering-architecture/prism-*.md` (`AGENTS.md`, `design.md`, `accessibility.md`, `casing.md`); never edit them in this repo (DEC-018).
- Prism UI guidance docs: `prism-ui-layer`, `prism-agent-instructions`, `prism-design-rules`, `prism-accessibility`, `prism-naming-and-casing`, `prism-availability`, `prism-build-stage-pattern`, `spec-ui-layer-template`, `prism-ui-layer-map` (proposal).
- Excluded from any UI ingestion (DEC-019): the legacy Prism v0.1 steering file (ESP repo) and the Cash Intelligence prototype (`cash-analytics`) styling.

### UI Layer Decisions (Decision Log, Binding on Every Cash Intelligence Screen)
- Prism 2.0 is the UI layer for every screen specified or built for Cash Intelligence (DEC-017/018, proposed); it is the only UI source, and styling outside Prism is a defect.
- Pinned release: Prism 3.0.0 (DEC-017), superseded by the first published release that meets the DEC-023 conditions (React 19 support, rail-panel Sidebar, and a matching `@kinective/crcommons-mfe-web`).
- Until those conditions are met, use the Prism copy vendored in the Crossroads ABS micro-frontend template (`web-app/vendor/prism`) (DEC-023).
  - Every further local change to the vendored copy is recorded in its `PATCHES.md`.
- After the switch, use the JFrog packages `@kinective/prism-react` and `@kinective/prism-css` (`kux-npm-dev-local`) at one pinned version, read with a service-account token (`JFROG_NPM_TOKEN`).
- Expected risk at the switch: appearance changes (the vendored copy lacks Inter/Figma token values; Ark UI 5.39 vs 5.40).
- All `@kinective` Prism packages must be on the same version.
- Prism adherence check (`prism-audit`) runs advisory only: it reports on every agent edit and merge request and blocks nothing until its rules are rebuilt from `SRC-PRISM-UI-001` and severities are set by the product design owner (DEC-020).

### Prism Toolchain Stamp (2026-11-06)
- `@kinective/prism-css`, `-react`, `-vue`, `-contract`, `-mcp`: all 3.0.0.
- Ark UI (`@ark-ui/react`, `@ark-ui/vue`): 5.40.0.
- Figma contract: 1.0.0; file `Dbh3fLPGHxMLttXZVbpIMs`.

### Core Design Principles & Hard Rules
- Priority order: correctness of data, accessibility, token/component contract, consistency, refinement.
- Bind the semantic token layer, never a primitive.
- Never invent a token or component name. If it is not in `design.md`, stop and ask (a missing token is a design-system decision).
- Do not imitate a missing component with custom styling; record the gap and the composition chosen instead.
- Prism rules against decorative chart styling and "generated-UI reflexes".
- One primary action per view; button labels are verb phrases.
- Status meaning is carried by the label, never by colour alone (Badge with tone).
- Strict "over" semantics: thresholds compare with `>` (e.g., notes moved > threshold).
- No silent precedence: the Settings UI must explain why a second exclusive-rule assignment to the same target fails (no silent "first rule wins").

### Component Availability & Drift
- Components are either:
  - **Legacy**: original API/look; build with current props and never copy Figma properties onto them as props.
  - **Figma contract**: matches Figma properties and visuals.
- Of 95 published components, 85 are legacy (original API, not yet matched to Figma).
- Disagreement between Figma, tokens, components, and docs is drift: build from the shipped token/component and report it in handover.
- 18 reference-build components are unpublished, including Table bar, Table cell, Table footer, Table header cell, Table row, Sticky action bar, Login, Multi-factor challenge, and Password reset.
- Figma-only (not shipped): six AI organisms, seven Workflow organisms, Quick action, Preview header, Detail line, Description item, Choice tile, Choice card, Promo card.
  - Use a composition of shipped components as a stand-in; decision owner TBC.
- Open items:
  - Which Prism page template and components each CI screen uses (OQ-017).
  - Screens waiting on component wave 1 (OQ-019).
  - Whether Dialog update (!33) lands before R1.

### Naming & Casing
- Core rule: names are Title Case; everything a person reads as ordinary language is sentence case.
- A "name" is a component, page, style, or defined term you could point at in a library.
- Labels, headings, buttons, messages, tooltips, and descriptions use sentence case (capitalise only the first word and proper nouns).

### Cash Intelligence Interaction & Data-Display Principles
- Cash Intelligence is a read-heavy analytics UI.
- Drill-down is always scope-first: region → branch → device.
- Every view has a default scope/interval; all panels on a page react to the selected scope, interval, and search.
- Every list/table has an explicit empty-state message (never a blank area).
- Quadrant slices and legend chips are clickable and show counts.
- Page labels must reflect applied filters (`appliedFilters` echoed so summary cards can be labeled).
- The Rankings page must show what it ranked by (`rankedBy`: `transactions` | `amount`).
- Current values carry `asOf` + `basis` (e.g. `last_eod` for ATM values); figures computed from settings carry `configVersion`. Surface these in labels.
- Flags are computed at request time, so Settings changes take effect on next page load.
- Business constants are settings, not code; page inputs (cost of funds, insurance) are what-ifs and are not saved (Users cannot write Settings).

### Data Conventions (Display Contracts)
- Money: decimal string, USD, up to 4 decimals; summary totals are shown as USD with no decimals.
- Counts: integers.
- Business dates: `YYYY-MM-DD` in the branch-local business day.
- Instants: UTC RFC 3339.

### Branded Outputs (Audit Report & Emails)
- Audit report is Kinective-branded and print-ready, titled "{Client} End of Day Totals Report", with a repeating branded header and footer on every printed page.
- Alert emails are Kinective-branded: they include the device, branch, and rule description; recurring alerts are explicitly marked as reminders.
- Maintenance alert emails are Kinective-branded.
- Alert email template wording needs Legal review (CMP-3, TDD:101).

### Access, Scope & Privacy Rules
- Admin-only Settings: Users and Service Providers must not be able to reach Settings or any Config write.
- Scope is never a client parameter; out-of-scope items show as not found (404), identical to nonexistent.
- Sample/illustrative data must be fictional (e.g. "Meridian Credit Union", "Cascade Trust", ref 8842); use synthetic data only in examples.
- Never include real member names, account numbers, SSNs, or other end-customer PII in code, fixtures, stories, screenshots, design files, token names, component descriptions, or docs. Flag and request removal if received.

## Color & Theming

### Theming Foundation

- Theming comes from the Prism 2.0 design system React library `@kinective/prism-react` (DEC-017); no CI-specific color values are defined in this excerpt.
- The semantic layer carries both themes; theming is one attribute.
- Theme is set via `data-theme="light"` (default) or `"dark"` on any element; the nearest ancestor wins.
  - There is no automatic `prefers-color-scheme` switch; set `dark` explicitly.
  - Page-level theme goes on `<html>`; in the app it is set via `data-theme` on `<html>` from the account menu.
- Shadows don't separate surfaces on a dark canvas: raised surfaces also carry a border.
- The scrim is deeper in dark theme (`bg/neutral/overlay`).

### Token Loading & Binding Rules

- Load tokens once, at or above the app root, in this order:
  1. `tokens/prismPrimitive.css`
  2. `tokens/prismTheme.css`
  3. `tokens/prismToken.css`
  4. `tokens/prismSize.css`
  5. `tokens/prismTypography.css`
  6. `tokens/prismFigma.css` (load last; Figma values override older ones)
- `prismFigma.css` defines Figma code-syntax token names (e.g. `--prism-bg-primary-default`), `--prism-effect-*` composites, and alpha tokens.
- Bind to the semantic layer, never primitives: `bg/primary/default`, not `color/blue/600`. `prismPrimitive.css` exists only so semantic tokens resolve.
- Never hardcode colours; use `var(--prism-…)` tokens. Colours that ignore dark mode are flagged by the adherence check.
  - No hex/rgb literals where a token exists.
  - No literal fallbacks inside `var()`.
- Every `var(--prism-…)` must exist in the `design.md` vocabulary and not in its "Not yet defined" list.
- Token names in `raw/` are outdated (e.g. `bg/primary`, pre-rename); current vocabulary is in `design.md`.

### Token Naming Conventions

- Primitive variables: `color/{hue}/{step}` (e.g. `color/blue/600`).
- Semantic colour pattern: `{bg|fg|border}/{family}/{role}[-{state}]` (e.g. `bg/primary/hover`, `bg/primary/subtle-hover`, `fg/neutral/default`).
- `chart`, `shadow`, and `cursor` stay flat: `{group}/{role}`.

### Color Roles

- Primary colour role is `primary`. No `brand` token exists; any `brand` reference is a leftover to correct to `primary`.
- Secondary (teal, `bg/secondary/default`) and tertiary (navy, `bg/tertiary/default`) colour roles are for accents, tags, charts, and marketing surfaces.
- Button and Icon Button variants:
  - `Variant=Secondary` / `Variant=Tertiary` = emphasis level on the primary blue ramp.
  - `Secondary neutral` / `Tertiary neutral` = the same emphasis levels on the neutral ramp.
  - A "secondary button" is not teal.

### Foreground & Border Token Roles

- `fg/neutral/disabled`: disabled only.
- `fg/neutral/subtle`: de-emphasised text.
- `border/neutral/{subtle,default}`: decorative.
- `border/neutral/{strong,interactive}` and tone borders: load-bearing.
- `border/neutral/control`: control boundary; fails 3:1 contrast.

### Focus Ring Colors

- Focus-ring token per tone: `Focus/Ring`, `Focus/Ring Danger`, `Focus/Ring Caution`, `Focus/Ring Success`.

### Status & Severity Color Semantics

- "Days Until Empty" / "Days until full" severity:
  - error: ≤ 3 days
  - warning: ≤ 7 days
  - info: otherwise
- "Critical" = projected empty within 3 days.
- 0 days shows the label "Empty now" (ATM empty) / "Full now" (acceptor).
- Badge tones in use: warning (flagged count), danger (status cell, load-failure Alert).

### Data Visualization Colors

- Chart series tokens: Prism supplies 8 tokens `chart/1`–`chart/8`.
  - `chart/1` = replenished, `chart/2` = cash order; legend below the chart.
- The chart library and chart theme are not named or shipped (OQ-018, owner TBC).
- Denomination chart segments are color-coded per denomination; tooltip entries are color-matched to the chart segments.
- Usage map marker categories, with legend: Low = navy, Medium = teal, High = purple.
- Bottom 5% usage totals render in the error color; Top 5% in the success color.

### Table & Dashboard Emphasis

- Imbalanced table rows are highlighted.
- The Unscheduled column in the flagged table is emphasized.
- Dashboard widget lists: flagged over-ordering ATMs shown in alert (error) color; overstock average discrepancy shown in warning color.

### Value Formatting

- Currency values are shown in USD, currency-formatted.

## Typography

### Typefaces and Font Loading
- Typefaces: Inter (UI) and Haffer.
- Packages do not ship font files; the consuming app must load the fonts itself.
- `--prism-font-family-sans` resolves to Inter (the Figma value). Without `prismFigma.css` loaded last, it wrongly resolves to Haffer.
- Never hardcode fonts; always use the typography tokens.

### Token Sources and Naming
- Typography tokens come from `prismTypography.css`.
- UI copy rules are defined in `casing.md`.
- Variables: `font/{family|weight|size}/{t-shirt}` (e.g. `font/size/md`); primitive `font-size/{px}`.
- Text styles: `{Group}/{Step}` (e.g. `Body/S Strong`, `Heading/XL`).
- Tracking tokens use safe slugs because Figma rejects `.` and `-` in numeric segments:
  - `tracking/n1-5` = −1.5
  - `tracking/p0-4` = +0.4

### Text Case and Overline/Eyebrow Style
- The overline/eyebrow style is small and letter-spaced but not forced uppercase.
- `textCase` is left as `ORIGINAL`, because Figma syncs text case across same-named layers in a component set.
- Write overline/eyebrow copy in sentence case (e.g. `Foundations`, not `FOUNDATIONS`).

### Headings and Captions
- The Dashboard page has a "Dashboard" heading with descriptive subtext.
- Cards carry a caption line under the headline value, for example:
  - 'Need immediate attention' on the Critical (≤ 3 days) count.
  - The flagging-rule caption on 'Flagged branches'.

### Value and Label Formatting
- Labels are formatted via the Prism Format component.
- Currency values are currency-formatted in tooltips.
- Chart Y-axis values are abbreviated in thousands ("k").
- Duration labels are formatted as hours/minutes (e.g., `30m`, `4h`).

## Spacing, Sizing & Layout

### Dimension Tokens & Sizing

- Dimension tokens follow `{space|radius|size|border-width|container}/{t-shirt}` (e.g. `space/2xl`); primitive form is `dimension/{px}`.
- Size tokens come from `prismSize.css`.
- `size/touch-target` = 44px.
  - Sub-44px controls (small Button/Icon Button, Close Button, Switch, Checkbox, Radio, Tag remove) must be padded to the target via hit area.
- Never hardcode lengths or radii; no px or millisecond literals where a token exists.
- Sizes that ignore density are flagged.

### Density

- Set `data-density="touch"`, `"kiosk"`, or `"mobile"` on any element; the nearest ancestor wins.
- Desktop is the default and needs no attribute.
- Density is a device class, not a breakpoint.

### Token Load Order

- Load once, at or above the app root, in this order:
  1. `prismPrimitive.css`
  2. `prismTheme.css`
  3. `prismToken.css`
  4. `prismSize.css`
  5. `prismTypography.css`
  6. `prismFigma.css` (last)

### Layout Foundations

- Layout glue is bound to `space/*` tokens; Prism has no grid component.
- Eight modes are supported; on Mobile, filters stack and the chart/table scroll in their own regions.
- Frontend is mounted as a child micro-frontend inside the KBOP shell.
- Rail-panel Sidebar comes from the Prism React library (vendored template copy); Crossroads' web half is written against it.
- Top bar contains the KBOP App Launcher widget (FI users only); it needs a browser-side access token for audience `https://kbop-api` (§16 Q33).

### Page Templates

- Available templates: Dashboard, Catalog, Operations console (filtered report: stat row, titled chart, flagged list), Catalog with Object detail, Activity log, Settings, Login (signed-out).
- Common report-page pattern: breadcrumb scope → period selector → summary cards → chart → table.

### Dashboard Layout

- At-a-glance landing page with seven widgets, each linking to its detail page.
  - Widget routes are stated for seven pages only; routes for Branch Cash Positioning, TCR Usage Health, Settings, and Profile are TBC.
- Responsive widget grid (`REQ-CI-DASH-001`): 1 column on xs (mobile), 2 on md, 3 on lg.
- Each widget: icon + title, with a divider above the content.
- Widgets list the "top 3" items (top 5 for the Device usage least-used list).
- Loads one request per widget, run in parallel (seven widgets).

### Charts

- TCR Usage quadrant chart: each quadrant spans a fixed 90°; its size scales with device count.

### Tables & Pagination

- Table pagination options: 10, 25, 50, 100 rows (default 25 for the EOD denomination table).
- Lists use keyset paging: opaque `cursor`, `limit` default 50 (max 500); `sort` names a field, `-field` for descending.
- Row click behavior:
  - Overstock: drills to that device.
  - TCR Device Health: opens a service record dialog.

### Navigation & Drill-Down

- Breadcrumb navigation drills region → branch → device; the default view level is regions.
- Region and branch are selected via breadcrumb dropdown picker menus, each showing a count chip.
- Location filtering hierarchy: `level` = `region` → `branch` (branches and sites) → `device`, with `locationId` as the parent of the current level (absent = all regions in scope).
- Device Type filter values: `both`, `atm`, `tcr`; coin dispensers always roll into their linked TCR.
- Navigation is role-based: Admin and User see the "My institution" analytics nav; Admin also sees the Admin section, including Settings.

### Numeric Input Ranges & Steps

- Percentage-rate inputs: default 5%, minimum 0, step 0.25.
- Settings ranges:
  - `downtime_threshold_minutes`: 30–4320, step 30
  - `overstock_dispense_exceeds_count`: 1–30
  - `overstock_lookback_days`: 14–180
  - `days_until_empty_threshold`: 1–10
  - `acceptor_days_until_full_threshold`: 1–10
  - `unscheduled_order_threshold`: 0–15
  - `unscheduled_order_cost`: 0–1000, step 25
  - `cost_of_funds_pct` / `insurance_pct`: min 0, step 0.25
- Numeric-field ranges for other settings are open (Q47).

### Performance Target

- Endpoint p95 under 2 s warm on the `large` seed set, on a host with no other workload.

## Components & Patterns

- **Breadcrumb drill-down:** Region → Branch/Site → Device.
- Default scope "All regions" (or regions view).
- Region and branch chosen via breadcrumb dropdown picker menus, each with a count chip.
- Device selected by clicking a table row; device level does not drill further.
- All panels (summary cards, chart, table, map) react to selected scope.
- **Period selector:** presets 30, 60, 90, 120, 180 days, default 90; custom Start/End date pickers override the preset and add a "Custom" option.
- **Summary cards:**
- Flagged ATMs: count, warning icon, caption "> N unscheduled orders".
- Total Unscheduled Orders: caption "across X ATMs in [scope]".
- Total Cost of Unscheduled Orders: caption "N orders x $cost".
- Dashboard/Current Device Inventory cards: Total devices, Total cash in fleet.
- **Area chart:** "Amount Replenished" (actual) vs "Cash Order Amount" (planned); title reflects current scope; Y-axis in k; currency tooltips.
- **Line chart / Heat map toggle** (ATM Usage): daily transaction counts per region/branch/device by drill level.
- **Chart point dialog:** opens for a date; shows Deposits, Dispenses, Total per item; includes summed Total row when more than one item is shown.
- **Geographic map:** circle marker per branch; size and color scale with transaction volume; auto-fits bounds to visible markers; popup shows branch name, region, transaction count, device count.
- **Flagged table:** columns ATM, Branch/Site, Region, Scheduled Day (with schedule name), Total Orders, Scheduled, Unscheduled (emphasized), Status (Flagged chip).
- Sortable: ATM name, Branch, Region, Total Orders, Scheduled, Unscheduled.
- Default sort Unscheduled descending; click toggles asc/desc.
- Row click sets scope to that device.
- Empty state message when no ATMs are flagged.
- **Outlier tables** (ATM Usage): Bottom 5% and Top 5%; columns Device, Type, Branch/Site, Total Txns.
- **Chips:** count chips on breadcrumb levels; Flagged status chip; shortfall chip in rebalancing; "Covered by vault" label.
- **Order recommendation results:** $100/$20/$10 bill breakdown on screen (CSV differs, OQ-011).
- **CSV export actions:** e.g. "Download transactions CSV" (per day/device/denomination Deposited, Dispensed, Net; per-device daily total row; skips no-activity denominations; includes scope and period metadata).
- **Quadrant (TCR Usage Health):** Health (uptime ≥ 97%) × utilisation (transactions ≥ median); "Imbalanced" when left/right usage differ by more than 30.
- **Coin Dispenser display:** never standalone; merged into linked TCR; label suffixed "(+ coins)" across charts, denomination tables, CSV, audit report.
- Dashboard Device Usage widget shows the 5 least-used devices over the last 90 days.
- **Dashboard widgets** (7): Current device inventory, Historical EOD inventory, ATM cash replenish history, Cash order management, Overstock analysis, TCR device health, Device usage.
- Each widget is a single clickable action area.
- Routes: /inventory, /historical, /replenish-history, /forecasting, /overstock, /health, /usage.
- Empty strings: 'None flagged', 'None urgent', 'No devices in extended downtime'.
- Cash order widget has sections 'Need loading' and 'Acceptor emptying'; the latter shows days until full or 'Full now'.
- TCR health widget shows summary chips for Downtime, Maintenance, Proactive; longest downtime formatted in hours and minutes.
- **Summary stat cards**
- Fleet: Total devices; Total cash in fleet (USD, no decimals).
- Cash orders: Devices at risk (unique flagged count out of total ATM/TCR count), Critical (≤ 3 days), Bill acceptors filling soon.
- Branch positioning: Flagged branches, Overstocked TCRs, Low-share devices at risk.
- **Breadcrumb drill navigation**
- Path: 'All regions > Region > Branch'; each level has a count chip.
- Clicking a breadcrumb link or its down-arrow opens a picker menu (dropdown) for region/branch; supports jumping directly to any region/branch and navigating back up.
- Device level is terminal (no further drill).
- Default level: regions ('All regions').
- **Pill selector** — Device Type: Both (default), ATMs Only, TCRs Only; applies at all drill levels.
- **Interval/period selectors**
- Branch Cash Positioning interval presets: 30, 60, 90 (default), 120, 180 days.
- Historic EOD presets: 7, 14, 30 (default), 60, 90 days.
- Custom Start/End date pickers override the preset and add a 'Custom' option to the selector.
- **Search box**: case-insensitive filter by name (device, branch, region); in Current Inventory it clears automatically when drilling to a different level.
- **Tables**
- Sortable columns and pagination where specified; branch-positioning flagged table default sort is Cash share discrepancy descending.
- Flagged branch table: Branch, Region, Cash share discrepancy (percentage + bar), Flags (chips).
- Flag chips: 'Uneven distribution', 'N overstocked TCR(s)', 'N running empty'.
- Row click drills into the branch.
- Drill-down device table: Device, Type, Average inventory, Avg share of branch cash (with bar), Average overstocked by; low-share devices (below branch average share) are highlighted.
- EOD denomination table: only at device level, collapsible; columns Date, Device, EOD Total, each denomination ($100 → $0.01).
- Audit report table columns: Date, Region, Branch/Site, Device, Type, End of day total (no denomination columns).
- **Charts**
- Stacked bar (inventory): one segment per denomination in dollar value; notes $100/$50/$20/$10/$5/$1, coins $0.25/$0.10/$0.05/$0.01; Y-axis abbreviated in thousands (k); legend shows only denominations present in current data; bars are display-only (no click drill).
- Chart captions: 'Use the navigation above to drill down' (region/branch level); 'Each bar shows denomination breakdown for a device' (device level).
- Tooltip on hover: per-denomination dollar values, color-matched, plus summed Total.
- Multi-line (EOD): one line per region/branch/device by drill level; Y-axis in k; currency-formatted tooltips; hidden when range is a single day.
- Dashboard EOD line chart: last 10 days, one line per region.
- **Order recommendation dialog**
- Multi-select of branches/sites (only those with forecasts).
- Per-branch current vault total input (seeded default $50,000) with branch vault minimum displayed.
- Future start/end date pickers; default range tomorrow → +14 days; shows period length.
- Generate action disabled unless ≥ 1 branch is selected and period ≥ 1 day.
- Trigger: 'New Order Recommendation' action on the unscheduled-device table.
- **Recommendation results dialog**: shows covered period and per-branch vault-deduction summary when applicable; per device: Current Inventory, Predicted Usage, Gross Need, Order (After Vault), Distribution %, $100/$20/$10 bill breakdown; fully vault-covered devices show 'Covered by vault'; totals row appears when more than one device is shown.
- **Recommended cash moves** list: Move from, Move to, Amount; a chip indicates vault cash drawn; a shortfall chip indicates external cash order needed; 'Current vault total' input; message when no moves needed (every device already holds enough cash for target days).
- **Export actions**
- 'Export CSV' (cash order): file 'Meridian Bank Cash Order {date}.csv'; disabled when no results; includes metadata (scope, period), per-device rows with $100/$50/$20/$10/$5/$1 counts, and a TOTAL row.
- 'Export to CSV' (EOD): file 'Meridian Bank End of Day Totals Report.csv'.
- 'Download audit report': opens printable report showing period, generated timestamp, record count, and a note that coin dispensers are included in linked TCR totals.
- **Pills:**
- Device Type: Both, ATMs Only, TCRs Only.
- Period: 30/60/90/120/180 days + Custom (reveals Start and End date pickers).
- Overstock: "Flagged Devices", "Total Avg Discrepancy (Flagged)", "Annual Cost of Excess Cash" (updates live with rate inputs).
- TCR health category cards: Needs attention now, Needs preventative maintenance, Proactive service; selecting a card highlights it and drives table contents.
- **Percentage inputs** (cost of funds, insurance): default 5%, min 0, step 0.25, "%" adornment.
- **Area chart:** Start of Day and Dispensed series, aggregated per date; title reflects current scope; Y-axis abbreviated in thousands ("k"); tooltip values currency-formatted.
- **Data tables:**
- Sortable, paginated; page sizes 10, 25, 50, 100.
- Overstock columns: Device, Type, Region, Branch/Site, # Dispensed > SOD (with days analyzed), Avg Discrepancy, Lowest Discrepancy, Highest Discrepancy; all sortable; default sort Avg Discrepancy descending.
- TCR columns: Device, Region, Branch/Site + per-tab value column (Downtime / Notes Moved / Errors (7d)); Maintenance tab adds "Last Service"; Proactive tab adds "Errors (30d)".
- TCR sortable columns: Device, Region, Branch, active value column; default sort value column descending; click header toggles asc/desc.
- Empty-state message when no rows flagged.
- **Search box:** filters by device, branch, or region name; table reacts to scope and search.
- **Service record dialog** (opens on row click):
- Maintenance Type: read-only, auto-set from active tab (Device down / Preventative / Proactive service).
- Service Date: required, defaults to today.
- Technician Name, Service Notes.
- Upload Service Record file field: pdf, doc, docx, jpg, png.
- On submit, device is removed from flagged lists.
- **Settings controls:**
- Downtime threshold slider: 30–4320 min, step 30; marks at 30m, 4h, 12h, 24h, 48h, 72h.
- Dispense-exceeds count slider: 1–30.
- Overstock lookback slider: 14–180 days.
- Average discrepancy threshold: currency input.
- Days-until-empty slider: 1–10; bill acceptor days-until-full slider: 1–10.
- Unscheduled order threshold slider: 0–15; unscheduled order cost slider: $0–$1000, step $25.
- Proactive service frequency (over 7 days): numeric, min 1.
- **Rule management (add/edit/delete list pattern)** for: preventative maintenance, proactive service, acceptable discrepancy, vault minimum, ATM replenish schedules.
- Preventative maintenance rule fields: name, notes moved (number), assigned devices, recipient emails as chips (validated, de-duplicated), alert frequency (Every day / Once a week / Every 2 weeks / Once a month), alert time (HH:mm, client local time).
- Proactive service rule fields: name, rule type (Severity | Error Code), severity (Low/Medium/High), frequency, assigned devices; Error Code type reveals multi-select trigger error codes grouped by assigned devices' models.
- Acceptable discrepancy rule: name, acceptable dollar amount, assigned devices.
- Vault minimum rule: name, minimum dollar amount, assigned branches.
- ATM replenish schedule: name, frequency (Daily/Weekly/Every 2 weeks/Monthly), day of week (disabled when Daily), per-denomination note counts with computed values and totals, assigned ATMs.
- **Shell:** Sidebar with groups "My institution" and "Admin" (legacy); Topbar with breadcrumb, search, account (legacy). Admin section (Settings) is Admin-only. Service Provider navigation is restricted in navigation data, not in Prism.
- **Breadcrumb drill-down:** Region → Branch → Device via Breadcrumb/Crumb; picker menus via Menu from a Crumb; count chips via Badge; the device level does not drill further.
- **Period control:** Select for preset; Date input/Date picker for Custom start/end.
- TCR Usage Health: Period pill 7/30/60/90/180 days + Custom with Start/End date pickers.
- **Device Type pill:** Segment Group — Both (default), ATMs Only, TCRs Only (Current Device Inventory, Historic EOD, Overstock).
- **Tables:** Data table with sortable header cells; Pagination 10/25/50/100; Empty state when nothing is flagged.
- Status cells use Badge; Overstock uses Progress ring cells.
- Row actions via Icon Button opening a Menu.
- **Stat cards:** Card (stat layout); Card (header layout) wrapping charts.
- **Dialogs/overlays:** Dialog (approve/cancel), Drawer or Object detail, Toolbar on selection, Steps for sequences.
- **Settings forms:** Fieldset, Field, Number input (thresholds), Switch, Checkbox Group, Input; action bar built as a Button row (sticky action bar not published).
- **Operations console region order:** Shell → Heading (Page heading + Breadcrumb) → Filters → Stat row (×3) → Chart → Flagged list.
- No primary action on the Replenish History view.
- Custom date inputs appear only when the preset is Custom.
- **TCR Usage Health page:**
- Four-quadrant gauge chart: health (uptime ≥ 97%) × utilization (transactions ≥ median vs below).
- Slices and legend chips are clickable and show counts; selecting one reveals the detail table.
- Detail table columns: Device (with 'Imbalanced' warning chip when left/right usage differ by >30), Branch, Transactions, Errors (clickable when >0), Uptime %, Downtime (Min), Left Side Usage, Right Side Usage, Access Usage.
- All columns sortable, default Transactions descending; imbalanced rows highlighted.
- Empty state when no TCRs in the group for the current scope and period.
- Error dialog opens from the error badge; errors are grouped by message with Occurrences, Total Downtime (Min), Error Descriptions.
- 'View Details' expands to individual occurrences (index, formatted date & time, per-occurrence downtime).
- Empty-state message when the device has no errors.
- Page includes TCR devices only; gauge, table, and exports respect current scope and period.
- Service Providers see only the device models they service; other roles see all devices.
- Service-record dialog accepts pdf, doc, docx, jpg, png.
- Geographic heat map: circle markers per branch, auto-fit bounds.
- Status vocabulary: flagged, scheduled, unscheduled, healthy, degraded (Badge with tone).
- Export CSV control disabled when there are no results.
- Page/screen inventory (API-backed): Dashboard (7 widgets), Current Device Inventory (summary cards, items, denominations), Historic EOD Inventory, ATM Cash Replenish History, ATM Usage (heatmap, trend, rankings), Cash Order Management, Overstock Analysis, Branch Cash Positioning, TCR Device Health, TCR Usage Health (quadrants), Settings (settings, rules, assignments), User administration, Profile.
- Filters: Device Type filter, name filter `q` (case-insensitive), date range `from`/`to`, quadrant and flagged tabs (`?tab=`).
- A UI spec must include a **states table** (loading, empty, error, permission); the states map to frontend unit tests, and permission rows map to seeded users.
- Data display rules:
- Money is a decimal string in USD, up to 4 decimals (`DECIMAL(19,4)`); the page formats it.
- Counts are integers; instants are UTC RFC 3339.
- Current values carry `asOf` with `basis` (`live` or `last_eod`); show this freshness.
- Figures computed from settings carry the `configVersion` used.
- ATM Usage ranks by transaction count where EJ counts exist, otherwise by amount, and must say which (`rankedBy`).
- ATM `daysUntilFull` is null (display accordingly).
- Null values mean "exclude", never "rank as zero" (quality/source flag).
- Page-level behaviors:
- Role-based navigation: Service Providers see only TCR Device Health and TCR Usage Health pages; other nav is hidden and routes redirect (REQ-CI-ROLE-003).
- A device/location outside the caller's scope displays as not found (404), identical to a nonexistent one.
- A frozen tenant is read-only; writes return 403 `tenant_read_only`.
- Stale settings/rule edit returns 409 `config_version_conflict`.
- Exclusive rule assignment conflict returns 409 `exclusive_assignment` and names the holder.
- Service-record attachments: types pdf, doc, docx, jpg, png; upload page tells the user not to attach check images or card data; downloads return 409 `scan_pending` until the file is scanned clean; `scanStatus` values include `pending`, `clean`, `rejected`.
- Exports: CSV only, server-named files (names open, OQ-001), denominations pivoted; large exports run as a background job (202, then short-lived link); staff free text is never exported.
- Error display: server errors are RFC 9457 problem details with stable `code` and `correlationId`; codes include `invalid_<parameter>`, `role_not_permitted`, `no_ci_role`, `tenant_not_granted`, `tenant_read_only`, `scan_pending`.
- **Summary cards** atop pages:
- Current Inventory: total devices, total cash in fleet.
- Replenish History: flagged ATMs ("across X ATMs"), total orders, scheduled, unscheduled, unscheduled cost.
- Cash Order Mgmt: devices at risk ("out of" total), critical (projected empty within 3 days), acceptors filling soon (null in R1 → no data state).
- Overstock: overstocked devices, excess cash, annual cost of excess cash, incomplete days.
- Branch Positioning: branches, flagged branches, overstocked TCRs, low-share at risk.
- TCR Health: tab counts (Device Down, Preventative Maintenance, Proactive Service).
- **Dashboard**: seven widgets (current-inventory, historical-eod, replenish-history, cash-orders, overstock, tcr-health, device-usage), each with totals + top-3 list, loaded in parallel.
- **Breadcrumb pickers** and labels for location hierarchy (regions → branches/sites → devices); **count chips** for device counts by type.
- **Drill-down lists**: region → branch/site → device (device level does not drill further). Coin dispenser rolled into linked TCR shown as "(+ coins)"; unlinked coin dispenser shown as flagged "Unlinked coin" line of its branch.
- **Charts**:
- Denomination breakdown chart + tooltip (current inventory).
- EOD trend: one line per region/branch/device of current drill level; days with `reportingDevices < devices` are marked.
- EOD denomination breakdown table by date.
- Replenishments vs cash orders per day, with planned series from schedule lines.
- ATM Usage: geographic heat map (deposits/dispenses per location, lat/long may be null); daily deposits/dispenses line chart, click date → per-item breakdown for that day; Bottom 5% / Top 5% rankings.
- Overstock: SOD vs dispensed per day.
- **Tables**:
- Flagged ATMs: atm, branch, region, scheduleName/Scheduled Day (null when none), totalOrders, scheduled, unscheduled; default sort `-unscheduled`.
- Cash level panels: `atm-cash` (device, branch, cash, daysUntilEmpty, nextScheduledOrder), `branch-cash` (device, type, branch, cash, daysUntilEmpty), `atm-acceptor` (device, region, branch, notes, daysUntilFull); default most urgent first.
- Overstock flagged devices: device, type, region, branch, daysDispenseExceeded, daysAnalyzed, avgDiscrepancy, lowest/highest discrepancy; all columns sortable; default `-avgDiscrepancy`.
- Branches table: branch, region, shareSpreadPct, flagged; default `-shareSpreadPct`; flag chips: unevenDistribution, overstockedTcrs (count), runningEmpty (count).
- Branch detail: per-device cash, sharePct, lowShare flag (below branch average share), avgOverstockedBy (null when not overstocked), avgDailyUsage; plus rebalance moves list (from device → to device, amount).
- TCR flagged list: columns device, region, branch, value (downtime / notes moved / errors in 7 days per tab); default `-value`.
- Inventory items sortable by name, cash; default `name`.
- **Tabs** (TCR Health): Device Down, Preventative Maintenance, Proactive Service.
- **Order recommendation**: multi-branch + period selection (only branches with forecasts selectable); per-device rows, TOTAL row; denomination split; days beyond forecast horizon (ATM 40, TCR 60) refused with reason.
- **Overstock inputs**: `costOfFundsPct`, `insurancePct` numeric, min 0, step 0.25; default from settings.
- **Service record form**: log record for device; attachments (PDF, DOC, DOCX, JPEG, PNG) with `scanStatus` (starts `pending`); error states for 413 too large and 415 unsupported type.
- **Exports**: CSV (denomination columns $100…$0.01; one row per date and device), printable branded audit report (no denomination columns; rendered/printed by the micro-frontend), ATM transactions CSV, order estimate CSV (with TOTAL row + scope/period metadata). Async export may return 202 (queued state).
- **Pagination/lists**: cursor + limit, search, sort params (`-field` = descending).
- **Settings, User administration, Profile, Live updates** areas exist (tags only; no detail).
- **TCR Usage quadrant gauge** (`/tcr-usage/quadrants`): "Uptime vs utilization" gauge showing device counts per quadrant; TCRs only.
- Response: `configVersion` + `quadrants[]` of `{quadrant, devices}`.
- Uptime is clipped to branch business hours; show **"n/a"** when a branch has no hours.
- 97% uptime cutoff and business-hours vs wall-clock are open (§16 Q19).
- **Quadrant detail table** (`/tcr-usage/devices`):
- Columns: device, branch, transactions, errors, uptimePct, downtimeMinutes, leftSideUsagePct, rightSideUsagePct, accessUsagePct.
- All columns sortable (REQ-CI-TUH-003); default sort `-transactions`.
- Cursor pagination (`Cursor`, `Limit`, `PageInfo`).
- Row flag `imbalanced` when left/right usage differ by more than `side_imbalance_pct`.
- **Error details dialog** (`/devices/{deviceId}/errors`) per device + period:
- Columns: occurredAt (date-time), errorCode, downtimeMinutes, description, severity.
- `downtimeMinutes` is per-occurrence; `null` when there is no matching episode.
- `description` and `severity` nullable.
- **Export actions**: TCR deposit-dispense CSV (`report=transactions`) and TCR-TCD usage CSV (`report=usage`).
- Small exports return 200 with file; large exports return 202 (queued) → background job.
- Export job status via `/exports/{exportId}`; when done, shows a short-lived download link; only the requesting user can read the job.
- **Settings page**:
- Shows active configuration with published ranges and defaults.
- **Preview** action (no activation) shows per-key `currentlyFlagged` vs `wouldBeFlagged` device counts (e.g., "how many devices a new threshold would flag").
- Activate = new config version; no approval step in R1.
- Out-of-range values refused (422); most ranges are open.
- Concurrent edit guard: `baseVersion` must equal active version, else 409 `config_version_conflict`.
- **Rules management** (list by `type`, create, edit, delete):
- List shows parameters, assignment counts, and recipients.
- Rule detail shows parameters, assignments, recipients, schedule.
- Editable: name, parameters, alert settings, recipients, schedule.
- Delete semantics: rules with breach history are deactivated (logical delete); others are removed with their state, assignments, recipients, and schedule.
- **Rule assignment**: replace device/location targets.
- Exclusive rule types (acceptable discrepancy, vault minimum, replenish schedule): one active rule per target.
- Conflict returns 409 `exclusive_assignment` naming the holder; the page must display why.
- Vault-minimum rules target **locations**; other types target **devices**.
- **Tenant default**: exclusive types only; one active default per type.
- **User administration**:
- List shows users with role, location access, and enterprise access; supports search + cursor pagination.
- Set access: CI role + branch/site access.
- Enterprise access is Admin-only; bootstrap user admin may set role and locations only.
- 409 `last_admin` when removing or demoting the tenant's last administrator.
- No role row = no access.
- **Service provider serviced models**: view and replace the device-model list per provider (Admin only).
- **Profile page**: read-only account details of the signed-in user.
- Fields include optional CI-owned `phone`.
- Looked up by KBOP user id, never by email.
- **Drill-down table pattern**: `level` enum `region` (default) | `branch` (covers branches and sites) | `device` (no further drilling). `locationId` = parent of current level; absent = all regions in scope.
- **Device Type pill filter**: values `both` (default) | `atm` | `tcr`. Coin dispensers never standalone; roll into linked TCR. TCR row name carries suffix "(+ coins)" when it has linked coin dispensers.
- **Unlinked coin dispensers**: shown as own item (`kind: unlinked_coin`) with `dataQualityFlag: unlinked_coin`.
- **Search**: `q`, case-insensitive name filter over devices, branches, regions at current level; max 100 chars.
- **Sorting**: `sort=field` ascending, `-field` descending; each table defines its sortable fields and default. Max 40 chars.
- **Pagination**: keyset, opaque `cursor`/`nextCursor`; `limit` 1–500, default 50; `total` count only when cheap, else null.
- **Date range**: `from`/`to` required, inclusive business days; presets/default per page (e.g. 30 or 90 days).
- **Dashboard widgets**: headline totals plus top rows (3 for most widgets, 5 for Device Usage; max 5); each carries `asOf` and `configVersion`.
- **Inventory row**: kind (`region`/`branch`/`site`/`device`/`unlinked_coin`), name, cash, devices count, `asOf`.
- **Denomination breakdown**: lines with label (e.g. `$100`), count, amount; count null for unsorted rows (no counts shown).
- **Daily series / breakdown charts**: named series (replenishments, orders, planned, deposits, dispenses, sod, dispensed); points = date + value (+ count); breakdown per region/branch/site or per device; single-day breakdown when `date` set.
- **Usage ranking**: device + value (transaction count or amount per `rankedBy`).
- **Cash level rows**: cash, days until empty, days until full (null for ATMs), notes in bill acceptor (acceptor panel), next scheduled order with date, schedule name, flagged state (ATM cash panel).
- **Order recommendation**: per branch (vault total, vault minimum, vault available) with per-device rows (current inventory, predicted usage, gross need, order, distribution %, covered by vault, split basis `forecast`|`schedule`|`default`, per-denomination note counts); header shows forecast run date and config version.
- **TCR health tabs**: Device-down and Proactive tabs. Row: down since, downtime minutes, notes moved since service, errors 7d (errors 30d on Proactive tab only), last service date. Flag when last service is a date-only seeded record.
- **Maintenance types**: `device_down`, `preventative`, `proactive`.
- **TCR usage quadrants**: `high_uptime_high_use`, `high_uptime_low_use`, `low_uptime_high_use`, `low_uptime_low_use`. Row: transactions, errors, uptime % (n/a without branch hours), downtime minutes, left-side / right-side / access usage %, `imbalanced` flag.
- **Service record form**: maintenance type, service date, technician name (max 100), notes (max 2000); attachments listed with file name, type, size, scan status (`pending`|`clean`|`rejected`).
- **Attachment types allowed**: PDF, DOC, DOCX, JPEG, PNG; oversize → 413, disallowed type → unsupported-type error.
- **Rules UI**: rule types `preventative_maintenance`, `proactive_service`, `acceptable_discrepancy`, `vault_minimum`, `replenish_schedule`. Fields: name (max 100), active toggle, tenant-default flag, origin (`ci`|`seeded_cm`|`seeded_iq`), assignment count, targets (device or location). Assignments replaced as a whole list.
- **Alert config on rules**: cadence `daily`|`weekly`|`biweekly`|`monthly`, local time `HH:MM`, timezone, enabled toggle, email recipients.
- **Replenish schedule editor**: frequency (`daily`|`weekly`|`biweekly`|`monthly`), days of week (`sun`–`sat`), anchor date, lines of denomination + note count (≥ 0).
- **Configuration form**: fields rendered from metadata (key, type, default, min, max, step); max may be null (range open).
- **User admin**: user rows (name, email, user type, CI role, enterprise access, locations, last seen); access edit: role `admin`|`user`|`service_provider` or null (removes access), location list, enterprise access (admin only). Serviced device models per service provider.
- **Profile view**: display name, email, phone, role, branches; shows "All branches / sites" when `allBranches` true.
### UI Stack & Packaging
- Cash Intelligence (CI) is a React child micro-frontend (web component) of the KBOP shell, built on `@kinective/prism-react`.
- Packaging: web-component bundle built from the Crossroads ABS micro-frontend template (SRC-XR-MFE-001), served by ci-service `api` via `crcommons-mfe-server` under `/mfe/ci/` and mounted by the KBOP shell.
- One server serves the bundle, `config.json`, `nav.json` and `/api/v1`.
- Local dev: the template harness page (`@kinective/crcommons-mfe-web`) mounts the MFE and passes a token.
### Prism Dependency & Versions
- `@kinective/prism-react` 3.0.0 declares React ^18; the KBOP shell and template use React 19.2.
- Interim: until a published Prism supports React 19 with the rail-panel Sidebar, use the template's vendored Prism copy (DEC-023).
- Then: release-pinned packages from JFrog (DEC-023).
- The web half is written against the vendored copy's API (§16 Q60).
- Two bindings render identical markup against the same `@kinective/prism-css` component stylesheets:
- React 18 (`@kinective/prism-react`): named exports; per-component CSS (`@kinective/prism-react/Button.css`) or all (`@kinective/prism-react/index.css`).
- Vue 3.5 (`@kinective/prism-vue`): named exports, `createPrism()` plugin; per-component CSS (`@kinective/prism-vue/styles/button.css`) or all (`@kinective/prism-vue/styles`).
- Built on Ark UI (`@ark-ui/react` / `@ark-ui/vue`), pinned to 5.40.0; machine mapping in `raw/ark-mapping.psv`.
- Component docs: properties, variant axes and usage in `components.md`; component list and status in `design.md`.
### Component Inventory & Status
- Prism ships 95 components in React and Vue.
- 9 match the Figma contract (updated): Badge, Button, Close Button, Divider, Helper text, Icon Button, Kbd, Label, Tooltip.
- 85 are legacy: build with the props the package exports today, not Figma-frame properties.
- Dialog Figma update pending (MR !33, not in 3.0.0).
- Legacy components used heavily by Cash Intelligence: Data table, Sidebar, Topbar, Page heading, Select, Date input, Date picker, Field, Input, Number input, Card, Tabs, Pagination, Breadcrumb, Empty state, Skeleton, Spinner, Progress, Progress ring, Switch, Checkbox, Radio Group, Menu, Drawer, Toast.
- Reference-only (not yet shipped): Color swatch, Command item, Customize sidebar, Field group, Level header, Login, Multi-factor challenge, Nav group header, Nav item, Password reset, Rail tile, Reorder row, Sticky action bar, Table bar, Table cell, Table footer, Table header cell, Table row.
- Figma-only:
- General: Quick action, Preview header, Detail line, Description item, Choice tile, Choice card, Promo card.
- Workflow organisms: Workflow node, Node icon, Connector, Step panel, Workflow canvas, Canvas controls, Panel section.
- AI organisms: AI summary, Prompt input, Tool call card, Confirmation card, Question card, AI edge.
- Page templates (compositions to copy, not exports): App shell, Dashboard, Operations console, Workspace home, Settings, Catalog, Activity log, Object detail, Workflow builder, Login (signed-out), plus empty/loading variants; buildable only once their components ship.
- Build order: Wave 1 components (39, up to Sidebar, Topbar, Data table) before wave 2.
### Implementation Rules
- Always mount real Prism components (`@kinective/prism-react`); never use styled `<button>`, `<input>`, `<select>`, `<textarea>`, `<table>`; never hand-write `data-scope`/`data-part` attributes.
- Import the component stylesheet per component (e.g. `@kinective/prism-react/Button.css`) or `index.css`.
- Specs must name components from the shipped list with their status; naming a reference-only or Figma-only component is recorded as a gap.
- Do not use the prototype `cash-analytics` styling (unprefixed tokens, resolved colour values) or the legacy Prism v0.1 steering file.
### Naming & Figma Conventions
- Component names: Title Case, singular (`Button`, `Icon Button`, `Field`).
- Variant properties: `Property=Value` (`Variant=Primary`, `Size=Md`, `State=Hover`).
- Doc section frame: `section/{Component}` (e.g. `section/Table of Contents`).
- Page naming: `{Level} · {Group}` (e.g. `Molecules · Fields`).
- Effect styles: `{Group}/{Number} {Name}` (e.g. `Elevation/02 Card`).
- Structural layer names: `Rail`, `Cell`, `Items`, `Spacer`, `Content`, `Header` (not `Frame 427`).
- The layer name is the property anchor; renaming `Label` breaks the bound text property.
- Create text nodes with `autoRename = false`.
### Status & Error Patterns
- Second-signal status/error patterns follow the table under Accessibility, covering: Helper text, Alert, Toast, Input/Textarea, Option item, Listbox (multiple), Steps, Badge, Link.
- Listbox (multiple): real Checkbox per row.
- Steps: check glyph on completed steps.
- Inline Link: underlined at rest.
- Option item selected: trailing check plus tint.
### Navigation & Tenant Selection
- Tenant switcher (partner/Service Provider users): in-app switcher populated from session tenants, each shown with name and status `active` | `frozen`.
- One tenant per session.
- Users may only select among granted tenants.
### Role-Conditional UI & Error Handling
- Pages use scoped data; scope is applied server-side per user.
- The session exposes `ciRole` and `canAdministerUsers`.
- Role views:
- Bootstrap user admin: `ciRole` null, `canAdministerUsers` true; sees no cash data.
- Admin: Settings, user/role/location access, enterprise access, service providers.
- User: assigned branches/sites, or all with enterprise access.
- Service Provider: devices of serviced models only; no location rollups.
- Error handling in the UI contract:
- 403 `no_ci_role`: user with neither role nor admin capability.
- 409 `last_admin`: removing or changing the last admin.
- Frozen tenant: UI is read-only.
- Tenant-scoped page data shows an "as of" label:
- ATM pages show the EOD time.
- TCR pages show a product-defined freshness number.
- Breach states: opened, alerting/reminding, closed. Outcomes: `serviced`, `recovered`, `rule_changed`.
### Pages
- Dashboard (top-N widgets, top 3s, EOD trend).
- Current Device Inventory (drill-down totals, coin roll-up, branch "Unlinked coin" line).
- Historic EOD Inventory (per-level trend, CSV, audit report).
- ATM Cash Replenish History (flagged ATMs, unscheduled cost, planned vs replenished series).
- ATM Usage (heat map, line chart, top/bottom 5%, date dialog with deposit/dispense split).
- Cash Order Management.
- TCR Device Health (tabs with counts, flagged lists).
- TCR Usage Health (uptime %, utilization quadrant, imbalance).
- Overstock Analysis.
- Page period control: "Period pill" (open Q40: whether it or `overstock_lookback_days` drives the flag).
- Branch Cash Positioning (rebalance moves).
- Settings.
- Profile.
### Order Dialog
- Vault total is seeded from `default_vault_total` ($50,000).
- Range is selectable.
- No recommendation is given for days beyond the forecast horizon (ATM 40 days, TCR 60 days); the reason is shown.
- Result rows expose `split_basis` (`forecast` | `schedule` | `default`) and the current run date.
- "Covered by vault" is shown when a device is fully covered by vault funds.
- Order amounts are never negative; note counts are whole notes.
### Charts & Data Display
- Planned series on the replenished-vs-ordered chart = configured schedule order value on `schedule_calendar` dates.
- Trend charts mark days where `reporting_device_count < device_count`.
- Incomplete device-days are excluded from overstock/branch positioning and counted separately ("n days incomplete").
- ATM usage maps and line charts read `atm` rollups; rankings read device facts with `txn_count_source` ≠ `none`.
### Settings UI
- Supports multi-day weekly schedules (e.g., Mon+Thu), pending confirmation (Q20).
- Rule types: `preventative_maintenance`, `proactive_service`, `acceptable_discrepancy`, `vault_minimum`, `replenish_schedule`.
- Exclusive rule types allow one assignment per target.
### Service Record & Attachments
- Attachments: PDF, DOC, DOCX, JPEG, PNG (DOC under review, Q59).
- Files are stored in tenant S3 with malware scan status.
### Export
- Formats: CSV or JSON.
- Large exports run as a background job (`queued` → `running` → `done` | `failed`), polled via export ID, with a short-lived download link and expiry.
- Audit-report JSON is rendered and printed by the micro-frontend.
- Staff free text (technician names, notes) is never exported.

## Interaction & Motion

### Table & Chart Interactions
- **Sorting**
  - Clicking a sortable column header toggles ascending/descending; sorting is user-driven.
  - The Replenish History flagged table is sortable on Unscheduled.
  - API sorting uses the `sort` param; descending is prefixed with `-`.
- **Drill-down and re-scoping**
  - Table row click re-scopes the view to the device.
  - Row click on the flagged-branch table drills into the branch.
  - Chart point click opens the date breakdown dialog.
  - Hover on a chart bar shows the tooltip.
- **Filtering**
  - Selecting a health card highlights it and filters the table.
  - Chart and table respect the current scope, device type, and date range.
  - Search input resets on level change (Current Inventory).
- **Date and scope controls**
  - Selecting custom dates overrides the preset period.
  - Breadcrumb link or down-arrow click opens the picker menu.
- **Live calculation**
  - Changing rate inputs updates the Annual Cost card live (no submit).

### Loading, Empty & Error States
- **Loading**: Skeleton for stat cards, chart area, and five table rows on first load.
- **Filter change**: content stays visible with a Spinner.
- **Empty**: Empty state with no action, e.g. "No ATMs flagged in this window".
- **Error**: Alert (danger) above the stat row stating what happened and what to do next.
- **Dashboard widgets** fetch in parallel, with independent loading per widget.
- **Page performance target**: every page under 2 s warm (median).

### Reduced Motion & Motion Tokens
- Honour `prefers-reduced-motion`:
  - Drop Marquee scroll, Carousel auto-advance, and Skeleton pulse to static.
  - Collapse exit transitions to none.
  - Keep state-change feedback (e.g., tone change on hover) under reduced motion.
- Skeleton is a slow opacity pulse, never a fast shimmer.
- Never hardcode motion values; use tokens.

### Form & Control Conventions
- Switch labels describe the ON state ("Email notifications", not "Disable email notifications").
- Settings: preview before activation (`POST /settings/preview`); activation takes effect immediately (no approval step in R1).
- Theme helpers: `applyPrismTheme` and `usePrismTheme` set the theme/density attributes.

### Live Updates (Server-Sent Events)
- `GET /events` carries SSE with event names `data-changed`, `config-changed`, `session-ending`.
- Events carry no data (only change kind and run time); on an event the page re-reads through its scoped endpoints.
- After reconnecting (e.g., to another replica), the page re-reads.
- Consume the stream with fetch (template's `useEventStream`), not `EventSource`, because `EventSource` cannot send headers; fetch allows the bearer token and the `CI-Tenant` header for partner users.
- Live updates are change notifications pushed after feed runs; the replica change signal is polled every 2 s (adds at most 2 s latency).
- The change signal is a hint only; pages re-read through scoped queries.

### Data Freshness
- **Freshness indicator**: current values show the `asOf` time with basis `live` or `last_eod`; ATMs show the last approved EOD with its time.
- **Freshness tiers**: Tier B (5–15 min) for TCRs; last approved EOD for ATMs; page freshness targets pending (Q5).

### Auth, Roles & Tenancy
- **Auth**
  - The access token is sent on every `/api/v1` call (no server-side session).
  - KBOP access tokens last 30 min; sign-in session is 30 min idle / 8 h max.
- **Role-based routing**
  - A Service Provider navigating to any other route is redirected to TCR/TCD Maintenance Status.
  - Service Provider nav hides all other analytics pages and the Admin section.
  - No serviced models → no devices shown (fail-closed).
- **Tenant selection (partner users)**
  - Tenants come from `GET /session/tenants`; one tenant per session, sent as the `CI-Tenant` header.
  - If none is chosen, the API returns 409 `tenant_selection_required` → show the tenant picker.
- **Frozen tenant**
  - The session `readOnly` flag is true; the UI is read-only and writes are disabled (403 `tenant_read_only`).

### Writes, Concurrency & Errors
- **Idempotent writes**
  - Every write sends a client-generated UUID as `Idempotency-Key`; a retry writes once and returns the first result.
  - Service-record writes are idempotent via the client `request_key` (UUID, CHAR(36)); vault entries likewise.
- **Optimistic concurrency**
  - Edits carry `baseVersion`; a stale version returns the conflict `config_version_conflict`.
  - An exclusive-assignment conflict returns `exclusive_assignment`.
- **Error states mapped to responses**: 400 BadRequest, 401 Unauthenticated, 403 Forbidden, 404 NotFound, 409 Conflict, 422 Unprocessable.
- **Exports**
  - Exports stream; the server sets the filename via Content-Disposition.
  - Background export flow: 202 queued → poll the job status → download link when done.

### Alerts & Service Records
- **Alert checker**
  - The maintenance alert checker runs on page load and every 4 hours (mechanism under review, OQ-026).
  - The 4-hour sweep re-evaluates assigned devices.
- **Reminders**
  - A reminders job runs hourly.
  - Cadence is daily/weekly/biweekly/monthly at `alert_local_time` in the rule's IANA zone, else the tenant zone.
  - Send one reminder after an outage, not one per missed period.
  - Alerts continue until resolved (no expiry).
- **DST handling**
  - Local time in a gap moves to the first valid instant after it.
  - In an overlap, the earlier instant is used.
- **Service records**
  - Logging a service record clears the open flags of its type for the device.
  - It removes the device from flagged lists for everyone, persistently.
  - A device-down record acknowledges the open downtime episode.

## Accessibility

### Conformance Target and Governance

- Prism's **authoring target is WCAG 2.2 Level AA**. This is a build target, **not a conformance claim**.
  - Conformance requires testing with assistive technology plus expert review.
  - Kinective Legal must review any accessibility/conformance statement before customer use.
- Open decisions (OQ-021, Q5/OQ-005):
  - Whether WCAG 2.2 AA is the CI requirement, who tests the assembled product, and what may be stated to customers.
  - Accessibility, performance, availability and browser targets are not stated anywhere; no WCAG level is formally specified.
- Level AAA criteria (e.g., 2.3.3 Animation from Interactions) are extra goals; never use them to inflate an AA claim.
- Sources:
  - Accessibility targets come from `SRC-PRISM-UI-001` (`accessibility.md`); the excerpt itself states no accessibility values or requirements.
  - Rules to build to: `accessibility.md`.
  - Per-component a11y facts (role, name, keys, focus, announcements): `raw/a11y.psv` and the contract `a11y` key (2026-10-01 export; `components.md` is newer for state changes).
  - `prism.contract.json` exposes a11y facts and contrast results; queryable via MCP `get_a11y_by_criterion` (`@kinective/prism-mcp`), which lists components owing a given success criterion.

### Colour, Contrast and Non-Colour Signals

- Contrast is recorded pair-by-pair on Figma token values (`get_tokens` / `check_drift`, or `contrast` in `prism.contract.json`).
- **Known failure:** `border/neutral/control` fails 1.4.11 non-text contrast in both themes on both surfaces (1.87:1–2.14:1 vs 3:1 required).
  - It is the default boundary of input, checkbox and radio.
  - The fix is an open design decision. Do not substitute another border token to pass an audit; do not claim "no contrast failures".
- Deliberate exemptions:
  - `fg/neutral/disabled` is intentionally low (disabled controls are exempt from 1.4.3). Never use it for de-emphasised text; use `fg/neutral/subtle`.
  - `border/neutral/subtle` and `border/neutral/default` are decorative only; never the sole signal of a boundary, control or error.
  - Load-bearing boundaries use `border/neutral/strong`, `border/neutral/interactive`, or a tone border.
- Status is never conveyed by colour alone; the Badge label carries the meaning.
- Every status needs a second (non-colour) signal:

| Component | Second signal |
|---|---|
| Helper text (error) | Warning glyph + message text |
| Alert, Toast | Leading tone icon |
| Input, Textarea (focus, error) | Border weight change |
| Option item (selected) | Trailing check, not just tint |
| Listbox (multiple) | Real Checkbox per row |
| Steps | Check glyph on completed steps |
| Badge | Label states the status |
| Link (inline) | Underline at rest |

### Focus

- Focus is additive, never a variant: the ring (`Focus/Ring`, `--prism-effect-focus-ring`) layers on whatever state exists.
- Tone variants share the same geometry: `Focus/Ring Danger`, `Focus/Ring Caution`, `Focus/Ring Success`.
- Never remove the ring without an equally visible replacement.
- The ring must clear 3:1 against the adjacent background; the dark-theme ring is deliberately bright.
- In menus and option lists, keyboard focus and hover share one visual state (only one active row).

### Touch Targets

- `size/touch-target` is **44px**.
- Controls that render smaller by design: small Button, small Icon Button, Close Button, Switch, Checkbox, Radio, Tag remove control.
  - Close the gap with padding or a wrapping hit area, never by enlarging the glyph.
  - For Checkbox, Radio and Switch, the label is part of the target.
  - The Tag remove control needs its own accessible name.

### Component Accessibility Requirements

- **Field:** associate label (`for`/`id`); helper text in `aria-describedby`; `aria-invalid` on error. A red border is never the only error signal.
- **Fieldset:** real `<fieldset>` with `<legend>`; Radio Group and Checkbox Group always need one.
- **Label:** must be associated (clicking it focuses the field).
- **Icon Button / icon-only controls:** always have an accessible name (`aria-label`).
- **Tooltip:** never the sole source of information (unavailable on touch and some screen readers); nothing focusable inside.
- **Menu section header:** ARIA group label, not a list item.
- **Option item (disabled):** stays in the DOM and is announced; skipped by arrow keys.
- **Spinner:** announces nothing; pair with a text status (e.g., "Saving…").
- **Avatar:** the person's name is the alt text; never decorative.
- **Scrim, Dialog, Drawer:** trap focus above the scrim, return focus to the trigger on close, close on Escape. Don't dismiss on scrim click when there is unsaved input.
- **Password input:** the reveal toggle's accessible name switches between "Show password" / "Hide password". Never block paste.

### Error Messaging and Error States

- Error messages say how to fix the problem ("Enter a date in DD / MM / YYYY format", not "Invalid date").
- Errors are RFC 9457 problem details with stable `code`, `title`, `detail`, `correlationId`, and per-field `errors[{field, message}]` for inline form errors.
  - Surface the code and correlation ID in error UI.
- Error states to design:
  - 400 BadRequest
  - 401 Unauthenticated
  - 403 Forbidden (`no_ci_role`, `tenant_not_granted`, `tenant_read_only`)
  - 404 NotFound
  - 409 Conflict
  - 413 TooLarge
  - 415 UnsupportedType
  - 422 Unprocessable
- Error codes to map to UI messages: `no_ci_role`, `role_not_permitted`, `tenant_not_granted`, `invalid_device_type`, `tenant_read_only`, `tenant_selection_required`, `exclusive_assignment`, `config_version_conflict`, `forecast_horizon`.
- Not-found semantics: out-of-scope and nonexistent resources look identical (404).

### Role and Permission States

- Role/permission states must be reflected in the UI.
  - No CI role → refused with 403 `no_ci_role`; the page must handle it.
  - A Service Provider with no serviced models sees nothing (fail-closed).
- Roles: `admin`, `user`, `service_provider`, `bootstrap_user_admin`.
- Role-gated page visibility:
  - Service Providers reach only the two TCR/TCD pages (REQ-CI-ROLE-003).
  - Settings, rules and service-provider models are Admin-only.
  - Profile is Admin/User.

## Iconography & Imagery

### Icon Set & Naming
- Icon library: **Lucide** icon set.
- Naming convention: `Icon / {lucide-name}` (e.g. `Icon / chevron-down`), where `{lucide-name}` is the Lucide icon's own name.

### Map Imagery (ATM Usage)
- The ATM Usage map view sources geographic data from `ref.location`.
- Usage density is visualized as a heat map using buckets.

## UI Naming & Structure

### Page Titles & Navigation Labels
- **Canonical page titles:**
  - "TCR/TCD Maintenance Status"
  - "TCR/TCD Usage and Health"
  - "ATM Usage"
  - "ATM Cash Replenish History"
  - "Overstock Analysis"
  - "Branch Cash Positioning"
- **Section headings** also use "TCR Device Health" and "TCR Usage Health"; both naming variants are retained as written (OQ-003):
  - TCR Device Health / TCR/TCD Maintenance Status
  - TCR Usage Health / TCR/TCD Usage and Health
  - Device usage / ATM Usage
- **Naming inconsistencies flagged (OQ-003):**
  - "TCR Device Health" vs "TCR/TCD Maintenance Status"
  - "TCR Usage Health" vs "TCR/TCD Usage and Health"
  - Dashboard "Device usage" widget routes to `/usage`, while the detail page is ATM-only
- **Navigation structure:**
  - The "My institution" group holds the analytics pages.
  - The Admin section (Settings) is Admin-only.
- **API page groups / tags:** Session, Reference, Dashboard, Current Device Inventory, Historic EOD Inventory, ATM Cash Replenish History, ATM Usage, Cash Order Management, Overstock Analysis, Branch Cash Positioning, TCR Device Health, TCR Usage Health, Settings, User administration, Profile, Exports, Live updates.
- **Routes:** `/inventory`, `/historical`, `/replenish-history`, `/forecasting`, `/overstock`, `/health`, `/usage`; others unstated (OQ-004).

### Role-Based Navigation & Visibility
- **Roles:** `admin`, `user`, `service_provider`; capability `administer_users`.
- **Admin:** all pages plus Admin/Settings.
- **User:** all analytics pages; no Admin/Settings.
- **Service Provider:**
  - Only "TCR/TCD Maintenance Status" and "TCR/TCD Usage and Health" are visible (TCR Device Health only, plus reference/session).
  - Any other route redirects to "TCR/TCD Maintenance Status".
  - No serviced models means no devices (fail-closed).
  - Service providers hold no tenant data.
- **Bootstrap user administrator:** `ciRole` null, `canAdministerUsers` true.
- **User types:** `FINANCIAL_INSTITUTION_USER`, `PARTNER_USER`, `KINECTIVE_EMPLOYEE`, `SYSTEM_ADMINISTRATOR`.
  - Kinective staff get no FI data by default; optional support access is an open question (§16 Q26).
- **Session-driven UI flags:** `canAdministerUsers`, `hasEnterpriseAccess`, `ciRole` (null = bootstrap user admin with no CI role), `readOnly`, `configVersion`.
- **Tenant context:** `TenantSelect` parameter and `CI-Tenant` header for partner users.
- **Profile:** shows email, name, avatar initials, phone, role, and Branches/Sites ("All branches / sites" for enterprise access, otherwise a list with region).
  - Display name is sourced from the access token's `full_name` claim.
  - Email is an attribute, never a key, and is never logged.

### Canonical Labels & Terminology
- **Terms:** "Branch" and "Branch/Site" are used interchangeably.
- **Canonical labels:** 'Devices at risk', 'Critical (<= 3 days)', 'Bill acceptors filling soon', 'Flagged branches', 'Overstocked TCRs', 'Low-share devices at risk', 'Days Until Empty', 'Next Scheduled Order', 'Current vault total', 'Covered by vault', 'Custom', 'All regions'.
- **Card labels:** "Flagged Devices", "Total Avg Discrepancy (Flagged)", "Annual Cost of Excess Cash".
- **Tab labels:** Maintenance, Proactive.
- **Health categories:** "Needs attention now", "Needs preventative maintenance", "Proactive service".
- **Column label formats:** "# Dispensed > SOD", "Errors (7d)", "Errors (30d)", "Last Service".
- **Column/label terms:** "Scheduled Day", "Unlinked coin", "(+ coins)", "Days until empty/full", "SOD" (start of day), "EOD" (end of day).
- **Breach terminology:**
  - *Preventative*: notes moved since last service over a threshold.
  - *Proactive*: N errors at or above a severity in a window.
  - Device-down episodes do not alert in R1.
- **Device types:** `atm`, `tcr`, `tcd` (coin dispenser); location kinds: `region`, `branch`, `site`.
- **Rule types (`RuleType`):** categorize rules; exclusive types are acceptable discrepancy, vault minimum, replenish schedule.
- **Shared enum:** `Quadrant` is a shared enum schema used by the gauge and the detail table.

### Coin Dispenser Naming Rules
- TCR device labels are suffixed with '(+ coins)' when a Coin Dispenser is merged.
- Coin Dispensers never appear as standalone rows; they are rolled into the linked TCR in chart, table, CSV, and audit report.
- Coin Dispensers are excluded from overstock analysis.

### Status & Label Vocabularies
- **Breach outcome:** `serviced | recovered | rule_changed`.
- **Maintenance type:** `device_down | preventative | proactive`.
- **Alert dispatch status:** `queued | sending | sent | failed | skipped | skipped_no_recipients`.
- **Order status:** `unapproved | approved | dispatched | pending_replenishment | in_transit | partially_replenished | replenished | vault_report_uploaded | rejected | revised`.
- **`split_basis`:** `forecast | schedule | default`.
- **Severity:** Low / Medium / High (mapping 1/2/3 pending, Q9).

### Display Strings & Conventions
- **Money:** USD decimal string, up to 4 decimals (`DECIMAL(19,4)`), pattern `^-?[0-9]{1,15}(\.[0-9]{1,4})?$`; the page formats it (e.g. `14880860.9000`).
- **Denomination labels:** `$100` style.
- **Deposits:** shown as "$x + n notes of unknown value" for Bill_Count unvalued hoppers.
- **Unsorted deposits:** exported as an "Unsorted" denomination row with a metadata note.
- **Uptime:** shows "n/a" when branch hours are unknown.
- **"Unlinked coin"** branch row is used for unlinked coin dispensers.
- **ATM Usage:** states it ranks by amount when `txn_count_source = 'none'`.
- **ATM current inventory:** shows its EOD date.
- **ATM days-until-full:** not shown (NULL) until an acceptor source exists.
- **Date-only seeded service records** are flagged.

### UI-Visible Defaults
- **Vault & discrepancy:**
  - Vault minimum: $25,000 (tenant default).
  - Acceptable discrepancy: $5,000 (tenant default).
  - `default_vault_total`: 50,000.
  - `rebalance_min_working_balance`: 2,000 (provisional).
- **Device health & thresholds:**
  - `downtime_threshold_minutes`: 240.
  - `days_until_empty_threshold`: 5.
  - `acceptor_days_until_full_threshold`: 3.
  - `default_notes_moved_threshold`: 400,000.
  - `default_error_frequency_7d`: 5.
  - `uptime_healthy_pct`: 97.
  - `side_imbalance_pct`: 30.
- **Overstock:**
  - `overstock_dispense_exceeds_count`: 10.
  - `overstock_avg_discrepancy_amount`: 20,000.
  - `overstock_lookback_days`: 90.
- **Orders & branch cash:**
  - `unscheduled_order_threshold`: 2.
  - `unscheduled_order_cost`: 350.
  - `branch_cash_variance_pct`: 20.
  - `branch_rebalance_target_days`: 14.
- **Cost & forecast:**
  - `cost_of_funds_pct` / `insurance_pct`: 5 / 5.
  - `forecast_stale_days`: 4.
- **Time & alerts:**
  - `eod_cutoff_local_time`: 09:00 (exclusive).
  - Default alert cadence: weekly at 23:00.

### Export & File Naming
- **CSV filenames:**
  - `Meridian Bank TCR Deposit-Dispense {date}.csv`
  - `Meridian Bank TCR-TCD Usage Report {date}.csv`
  - `Meridian Bank End of Day Totals Report.csv`
  - `Meridian Bank ATM Deposit-Dispense {date}.csv` (client-name placeholder status open, OQ-001)
  - `Meridian Bank Cash Order {date}.csv`
- **Printable / audit report title:** `{Client} End of Day Totals Report`.
- **CSV conventions:**
  - Denominations run $100 → $0.01, skipping those with no activity.
  - A per-device daily "Total (all denominations)" row is included.
  - Scope/period metadata is included.
- **Default exclusions:** CSV/audit exports exclude technician name and notes by default.
- **Open question:** the EOD CSV/audit may include an "Unlinked coin" row (Q40).

### Component & Package Structure
- **Web component:** `kbop-cash-intelligence`, served at `/mfe/ci/` (nav/MFE served under the same path).
- **Architecture:**
  - CI is a micro-frontend mounted by the KBOP shell.
  - Built on the Crossroads ABS micro-frontend template (DEC-021).
  - Frontend lives in `frontend/` (React MFE on Prism React).
- **Server endpoints:**
  - Bundle under `/mfe/ci/`.
  - API at `{baseUrl}/api/v1`, where `{baseUrl}` ends in `/mfe/ci`.
  - The server also serves `config.json` and `nav.json`.
- **Common filters:** tenant select, location (`LocationId`), device type, level (region/branch/device), search, date range `From`/`To`.
- **Shared query parameters:** `LocationId`, `From`, `To`, `Sort`, `Cursor`, `Limit`, `Search`.
- **Drill parameter names:** `level`, `locationId`, `deviceType`, `from`, `to`, `q`, `sort`, `cursor`, `limit`.

### Dev Workflow & Testing
- **Test file locations:**
  - Unit tests: `frontend/src/**/*.test.tsx` (Vitest).
  - Browser e2e: `frontend/e2e/*.spec.ts` (Playwright).
- **Dev commands:** `dev/ci.sh frontend-watch`, `CI_FRONTEND_DEV=1 dev/ci.sh app`; screens are built against the unit level first.
- **Dev sign-in page:** via `dev/ci.sh ui-open <user>`.
- **Seeded test users for UI permission states:**
  - `t1-admin` (whole tenant)
  - `t1-scoped` (assigned branches only)
  - `t1-enterprise`
  - `t1-sp` (service provider with two device models; no inventory)
  - `t1-sp-none` (sees nothing)
  - `t1-norole` (403 `no_ci_role`)
  - `t2-admin` (tenant isolation)
- **Page-timing fixture:** `large` seed set.
- **UI spec template:** `shared/templates/spec-verification-template.md` (`## Verification` section).

### Prism Design-System Naming
- **Token prefix:** `--prism-*`.
- **Token path forms:**
  - Semantic token path: `bg/primary/default`.
  - CSS form: `--prism-bg-primary-default`.
  - Effect composites: `--prism-effect-*`.
- **Variable segments:** slashes make hierarchy, hyphens join words within a segment; lowercase (`bg/primary/hover`, never `bg/Primary-Hover`).
- **Primitives:** `color/{hue}/{step}`, `dimension/{px}`, `font-size/{px}`.
- **Typography:** `font/{family|weight|size}/{t-shirt}`.
- **Casing rules:** Prism naming follows `casing.md` of `SRC-PRISM-UI-001` (rules not reproduced in this excerpt).
- **Packages (all 3.0.0, versioned together):**
  - `@kinective/prism-css`
  - `prism-react` (React 18)
  - `prism-vue` (Vue 3.5)
  - `prism-contract`
  - `prism-mcp`
- **MCP tools:** `get_tokens`, `get_component_contract` (alias `get_component`), `get_component_parts`, `get_a11y_by_criterion`, `check_drift`.
- **Verification checklist (manual):**
  - All `var(--prism-…)` references are in the vocabulary.
  - No hex/rgb/px/ms literals where a token exists.
  - No literal `var()` fallbacks.
- **Adherence fixes:** fix findings by role (semantic token or Prism component), never by matching a value or suppressing.

### UI Copy Casing & Style
- **Sentence case for UI copy:**
  - Button: `Save changes` (not `Save Changes`)
  - Form label: `Account number`
  - Section heading: `Rules of the road`
  - Menu item: `Download statement`
  - Badge: `Pending review`
  - Empty state: `No transfers yet`
  - Tab: `Overview`
  - Overline: `Foundations`
- **Copy rules:**
  - No trailing colons on form labels.
  - No terminal period on labels, buttons, badges, or single-phrase helper text; full sentences in descriptions and error messages take one.
  - Proper nouns keep capitals (e.g. "Export to Meridian Credit Union").
  - Use numerals for all countable items, including under ten (e.g. "3 accounts").