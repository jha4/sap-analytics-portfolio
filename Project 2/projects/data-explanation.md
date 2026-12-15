# Data Explanation — from "what data do we have?" to a finished dashboard

A use case in the ARSA Intelligence Portal that explains, in business language, what data sits in a connected system, and turns the user's chosen questions into an AI-built dashboard. Built by me in one intensive week (19–25 Oct 2026) for a Controlling audience.

**Stack:** Django · React/TypeScript · Claude API · Azure SQL (service principal) · SAP Datasphere / S/4HANA / BW/4HANA metadata · Data Analytics dashboard builder

## The problem

Business users (here: Controlling) don't know what data a system holds, or which questions it can answer. They needed a guided path from "what's in there?" to a dashboard, without reading table names.

## What it does

1. **Pick a system** (Azure SQL, Datasphere, S/4HANA, BW/4HANA, HANA, Fabric). Only **metadata** is read, never data values.
2. **Understand it** in a 6-tab explanation: at a glance, technical overview, relationships (derived from key fields, not guessed by the AI), KPIs and data, data quality notes, and recommendations phrased as business questions with a **"data available ✓" check**.
3. **Plan a dashboard:** the AI drafts a dashboard plan from a recommendation; the user edits it by drag and drop and approves it.
4. **Get the dashboard:** approval creates datasets and a draft dashboard in the Data Analytics use case (KPI row, paired charts, shared filter, IBCS design).

## Product decisions

- **Guided UX** for non-technical users: home tiles, breadcrumb and step bar, an adaptive guided tour.
- **Trust over magic:** a fixed check removes any object name the AI invented; relationships come from real keys; recommendations whose data is missing are flagged before anyone builds on them.
- **Built with users:** six feedback rounds with Controlling during the week, and a synthetic "Musterbank" demo dataset for the presentation to management.

## Azure SQL as a new source

To demo it on Microsoft data, I added Azure SQL to the platform (with a colleague): connected through a service principal and harvested tables, views, procedures and functions, keys, row counts, in-database lineage (table → view → procedure), masked columns, sensitivity labels, row-level policies and Data Lake containers. Lineage cut "orphan" objects from 36 to 9.

## Delivery

- Full German/English UI texts, ~128 backend and 39 frontend tests.
- Co-wrote the retrospective follow-up afterwards: ten concrete actions and a planning process (align first, then build in daily cycles with stand-ups and end-of-day demos).

## What I did

Owned the use case from idea to working product: requirements with Controlling, UX, backend and frontend (AI-assisted with Claude Code), the Azure SQL integration, tests, and the demo.
