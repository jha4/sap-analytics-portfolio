# Giorgi Basiladze — SAP BI × AI Portfolio

Consultant BI & Data Analytics (SAP BW/4HANA, SAP Analytics Cloud, Datasphere) building AI-powered products and automation on top of SAP: MCP servers, Claude-based agents and custom SAC widgets, taken from idea to working product with Claude and Claude Code.

> The projects below were built during my work at ARSA Infotech GmbH, Bremen. The source code is proprietary; these pages describe what I built and how, and are shared with my employer's permission. No client data, credentials or system addresses are included.

## Projects

| Project | What it is | Stack |
|---|---|---|
| [AI Custom Widgets for SAP Analytics Cloud](projects/sac-ai-widgets.md) | Ask questions about S/4HANA or Datasphere data in plain language and get charts and dashboards inside SAC; flagship ARSA Studio released (1.3.0) | TypeScript, Express, SAP BTP Cloud Foundry, ECharts, Claude API, MCP |
| [SAP MCP Servers](projects/sap-mcp-servers.md) | Three Model Context Protocol servers connecting AI assistants to SAP Datasphere, S/4HANA and the ABAP development tools | TypeScript, Node.js, MCP SDK, OData V2/V4, SOAP RFC, SAP Cloud SDK |
| [ARSA Intelligence Portal](projects/intelligence-portal.md) | Multi-agent AI platform for SAP and Microsoft data; I built the Data Explanation use case and contributed to five others | React, TypeScript, Django REST, Claude API, MCP |
| [SAC Migration Agent & AI Knowledge Base](projects/sac-migration-agent-and-system-analysis.md) | A Claude Code agent that replaced a manual SAP Analytics Cloud tenant migration, plus production hardening of a metadata harvest and RAG knowledge base | TypeScript CLI, Claude Code, SAC Content Network API, OAuth 2.0, Playwright, ChromaDB |
| [Data Explanation](projects/data-explanation.md) | AI use case that explains what data a system holds in business language and turns chosen questions into an AI-built dashboard; built in one week with Controlling users | Django, React, Claude API, Azure SQL, SAP metadata |
| [Datasphere → Snowflake Integration](projects/datasphere-snowflake-integration.md) | Open-brief integration pushing data from SAP Datasphere to Snowflake: options evaluated, iFlow built, handed over | SAP Integration Suite, JDBC, Groovy, Snowflake |
| [Internal CRM](projects/internal-crm.md) | Full CRM from lead to contract, with time tracking, leave management and invoicing | Django 6, DRF, React 19, PostgreSQL, Redis, Celery |

## Data analysis projects

Personal projects on public data, with full code included.

| Project | What it is | Stack |
|---|---|---|
| [A/B Test: Cookie Cats Gate Position](projects/ab-test-cookie-cats/) | End-to-end analysis of a randomized experiment on 90k players: experiment design, SRM check, power analysis, z-test, bootstrap, Holm correction and a ship / don't-ship recommendation | Python, pandas, SciPy, statsmodels, Jupyter |
| [A/B Test: Revenue per User with CUPED](projects/ab-test-revenue-cuped/) | 40,000-user revenue experiment on simulated data: power analysis, Welch t-test, bootstrap and CUPED variance reduction (−33% variance) turning an inconclusive result into a clear rollout decision | Python, pandas, SciPy, statsmodels, Jupyter |

## Skills shown here

- **SAP:** BW/4HANA, S/4HANA (OData, CDS views, extractors), SAP Analytics Cloud custom widgets, Datasphere, SAP BTP Cloud Foundry
- **AI:** Claude API and Claude Code, tool use, Model Context Protocol (MCP), multi-agent orchestration, agent skills, RAG knowledge bases
- **Automation:** CLI agents with dry runs and safety gates, API integrations, headless-browser automation (Playwright)
- **Engineering:** TypeScript/Node.js, Python/Django, React, REST APIs, OAuth 2.0, CI checks, automated testing
- **Statistics & experimentation:** A/B testing, hypothesis testing, power analysis, bootstrapping, multiple-testing correction

## Contact

[LinkedIn](https://www.linkedin.com/in/giorgibasiladze/)
