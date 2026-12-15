# SAP MCP Servers

Three [Model Context Protocol](https://modelcontextprotocol.io) servers that let AI assistants such as Claude work directly with SAP systems: Datasphere, S/4HANA and the ABAP development environment. They power the SAC widgets and the Intelligence Portal, and can be used from Claude Desktop, claude.ai or Cursor.

**Stack:** TypeScript · Node.js · MCP SDK (stdio + Streamable HTTP) · OData V2/V4 · SOAP RFC · SAP Cloud SDK · Zod · SAP BTP Cloud Foundry

## 1. SAP Datasphere MCP Server — 79 tools

Data exploration, querying and administration of SAP Datasphere from an AI assistant.

- **Catalog & discovery:** spaces, assets, schemas, search
- **Querying:** views and analytic models with full OData V4 support (`$select`, `$filter`, `$orderby`, `$top`, `$skip`, `$count`)
- **Modeling:** full create/read/update/delete for 14 object types (tables, views, analytic models, data flows, task chains, …) with save-now-deploy-later
- **Administration:** spaces, connections, SCIM 2.0 users, database users, global and scoped roles
- **Operations:** task chains, replication flows, view persistence, content transport, audit log export, monitoring
- **Lineage:** BW/4HANA-style metadata harvest and where-used analysis
- **Data profiling:** column distributions, cardinality, null rates

**Architecture:** 19 handler classes (shared `BaseHandler`) → Zod input validation → 14 API clients with TTL caching → OAuth 2.0 (authorization code + refresh token, SSO identity-provider routing) and CSRF handling. Runs locally over stdio or deployed on BTP over Streamable HTTP with bearer-token protection.

**Operational detail:** I documented a full tenant-migration runbook covering OAuth client setup, identity-provider routing, token caching and Cloud Foundry environment handling, including how to tell an expired refresh token apart from an expired tenant (both surface as the same error).

## 2. S/4HANA MCP Server — 34 tools

Bridges AI assistants to SAP S/4HANA; deployed on BTP Cloud Foundry and reaching the on-premise system through the Cloud Connector.

- **22 OData V2 tools:** sales orders, billing, deliveries, business partners, products, stock, pricing and more, each supporting list / get / count / create / update / delete / actions
- **OData V4:** billing documents with bound actions
- **Extractor & lineage tools (SOAP RFC on custom ABAP function modules):** list SAPI and CDS extractors, field catalogs, field-to-source-table lineage (including parsing ABAP extraction code), deep and bulk CDS view analysis with LLM-generated business summaries
- **Embedded analytics:** list, describe and execute CDS analytical queries with server-side aggregation (OData V4 `$apply`), plus dimension value help
- Dual connectivity (BTP destinations or direct auth for local development), multi-session MCP, metadata caching, soft error results, unit tests

## 3. ABAP Development Tools MCP Server — 129 tools

Exposes ABAP Development Tools (ADT) operations to AI assistants, built on the `abap-adt-api` library and packaged for BTP.

- Objects, classes, source code, syntax check, code completion, activation
- Transports, locking, unit tests, ATC checks, debugger, traces
- Refactoring (rename, extract method), abapGit, DDIC, service bindings
- **Extension I wrote:** creating OData **V4** and UI service bindings, which the underlying library cannot produce, by building the ADT request directly; plus a combined CDS-view create + syntax check + save tool

## What I did

Designed and implemented the servers, their tool schemas and handler architecture, authentication flows and BTP deployments, and wrote the operational documentation.

The Datasphere server was inspired by an open-source Python implementation (48 tools); mine is a separate TypeScript implementation with a handler-based architecture and 79 tools.
