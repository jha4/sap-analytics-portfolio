# AI Custom Widgets for SAP Analytics Cloud

Ask a question about your data in plain language and get a chart, or a whole dashboard, directly inside an SAP Analytics Cloud (SAC) story.

**Stack:** TypeScript · Express · SAP BTP Cloud Foundry · SAC Custom Widget SDK · ECharts · Claude API · MCP

## Overview

A family of custom SAC widgets built in three generations plus a flagship full-page tool (May–Nov 2026), all served by one shared backend on SAP BTP Cloud Foundry (~6,300 lines of TypeScript serving ~12,100 lines of widget JavaScript). The backend calls Claude, which queries S/4HANA through an MCP server and returns structured chart data to the widgets.

## Architecture

```
SAC Story
  ├─ Chat widget  ──► POST /api/chat ──► Claude (tool use) ──► MCP server ──► S/4HANA
  └─ Chart widget ◄── chart data (JSON) via SAC story script
                 └─► POST /api/refresh ──► re-runs the stored query, no AI call
```

## Generation 1 — Ask-ai + Chart-ai (proof of concept)

- A chat widget sends a question; the AI answers and pushes chart data to a chart widget via SAC scripting.
- The chart keeps its query, so **Refresh re-runs it against S/4HANA without another AI call**.
- IBCS-styled charts and tables.

## Generation 2 — Ask-multi + Chart-multi (five-tile dashboards)

- A complete dashboard built by conversation, **with no SAC model behind it**: the AI queries S/4HANA itself.
- "Build dashboard" proposes one chart per tile; the user picks, and tiles fill in parallel.
- Bar, line, pie, scatter, table, list, KPI and map visuals, IBCS styling, responsive tiles; layouts are saved so colleagues see the same dashboard.
- **Key problem solved:** the model was summing rows itself, sometimes over only the first part of the result set. I built a deterministic aggregation engine that recomputes every chart over all records and tags each tile's refresh mode (exact re-aggregation vs. re-asking the model), so charts always refresh to correct numbers.

## Generation 3 — Talk2Data

- Instead of drawing its own charts, the widget **drives SAC's native charts**: the AI chooses dimensions, measures, top-N, sorting and filters from the model metadata.
- Every field ID is validated against the model before it is applied, and the resulting rows are passed back so the AI comments on real figures and never invents numbers.
- Works against both Datasphere models and live S/4HANA models.

## ARSA Studio — one full-page AI dashboard tool (released, 1.3.0)

- Chat and dashboard in **one widget with no story scripts**, replacing Generation 2's six widgets and 23 story scripts.
- Ask for a new tile, change a selected tile, or ask a question about a tile by name; **Build dashboard** from a topic as a checklist you can untick.
- Per-tile **insights from the real numbers**, Refresh All, Save, **PNG/PDF export**, Present mode; the dashboard is shared across users, the chat stays per browser.
- The backend **recalculates every chart from the full data before display**, so the AI's own sums never reach the screen and Refresh works without the AI.
- Taken from first shell to **1.0 in about 5 weeks** after a full QA pass, then to 1.3.0. Validated a KPI exactly against S/4HANA (9,739,935.10 USD) and traced a mismatch to other document types.

## Table-multi (Datasphere write-back)

- Browse, filter, sort and edit a Datasphere table inside SAC, add rows and save.
- Saves go through a HANA UPSERT into a **staging schema** (never straight into source tables); a scheduled Datasphere Transformation Flow (every 5 minutes, key-based updates) moves them into the target.
- Key cells locked on saved rows and keys upper-cased to prevent duplicates; an allow-list limits which models can be edited. Verified with a 13-step manual test pass.

## Production hardening

- **API key on every route**, AI rate limits per user, and an S/4 lockout circuit breaker that pauses all S/4 calls after one failed sign-in.
- **Request deadlines**; AI runs stop when the browser disconnects, so nothing is billed after a user leaves.
- After an independent production review, I closed every critical finding **the same day** (a crash path, script injection via shared saved data, false "saved" states) and grew automated tests **from 50 to 74**.

## What I did

- Designed and built the backend (Express/TypeScript), the widgets, their manifests and builder panels, and the SAC scripting that wires them together
- Deployed and operated it on SAP BTP Cloud Foundry
- Tested by re-running questions and validating results against source data in S/4HANA

