# SAC Tenant-Migration Agent & AI Knowledge-Base Hardening

Two pieces of automation work from November 2026: an agent that replaced a manual SAP Analytics Cloud tenant migration, and the production hardening of the metadata harvest and AI knowledge base behind ARSA's analytics portal. Both were built with Claude Code, with me as planner and reviewer.

**Stack:** TypeScript · Node.js CLI · Claude Code skill · SAP Analytics Cloud Content Network API · OAuth 2.0 (client credentials) · Python/Django · React/TypeScript · Playwright · ChromaDB (RAG)

## 1. `sacm` — SAC tenant-migration agent

**Problem:** SAP Analytics Cloud trial tenants expire. Moving reports, models and custom widgets to a new tenant meant a manual export → download → upload process in the browser, with no check that everything arrived.

**What I built:** a TypeScript CLI plus a Claude Code skill that runs the migration through SAP's documented Content Network API.

- **Allow-list of documented API routes** with doc references, so the agent can't call anything undocumented
- **Dry run** first; every import needs an explicit confirmation
- Reports selected **by ID**, so duplicate names can't cause the wrong object to move
- **Safety gate** that refuses any import containing connection credentials
- Job polling with real SAP job states, a share-wait with timeout, and stop on first error
- **Source-vs-target report** with counts per object type, plus a manual checklist for the steps SAP's API can't do
- ~67 tests against a fake tenant

**Result:** export command → one manual share in SAC → import command. The first real run moved 23 reports, a live model and custom widgets (45 objects) in about 2 minutes; a second run moved 13 more reports after sign-off.

## 2. Metadata harvest & AI knowledge base

**Problem:** the portal's SAP Analytics Cloud metadata harvest, which other features depend on, was broken, and the AI knowledge base (RAG) behind the portal had grown stale.

**What I did:**
- **Root-caused the harvest failure:** the tenant only accepts technical-user tokens, so I switched the harvest to an OAuth client-credentials flow.
- **Hardened a headless-browser scanner** (Playwright) by measuring each failure before fixing it: render-stability waits instead of fixed delays, page navigation, duplicate handling and guards so incomplete scans never overwrite good data. Final full scan: 438 components from 27 reports with 0 timeouts on a shared, memory-constrained server.
- **Privacy by design:** changed the scanner so the knowledge base stores report structure only, never data values, and verified it across ~86,000 documents.
- **Safe knowledge-base maintenance:** prune with preview, archive and ID filter; targeted refresh per system; history marking of 1,472 documents from replaced systems. Every destructive step ran as dry run → backup → apply.
- **Data quality:** removed stale lineage edges with a preview-then-apply switch, merged duplicate models, and rebuilt the system test plan (928 rows) so earlier test results carried over.

**Way of working:** I wrote the plan, approved every change and enforced the team's rules (single test files on the shared server, memory checks before heavy jobs, no secrets in code or chat, no push without the team lead). On the final day this added up to ~45 reviewed commits across backend and frontend, each with targeted tests and a live check.

## What I did

Planned both projects, made every design and safety decision, reviewed and tested each change, ran the live migrations and maintenance steps myself, and documented them for the team.
