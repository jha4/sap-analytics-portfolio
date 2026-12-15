# ARSA Intelligence Portal

A web interface for working with SAP BW/4HANA in natural language, powered by Claude and the Model Context Protocol (MCP).

**Stack:** React · TypeScript · Vite · Tailwind CSS · Django · Django REST Framework · Claude API · MCP (Node.js/TypeScript)

## What it does

Users ask questions in a chat, for example *"Show me the structure of table SFLIGHT"*, *"List all ABAP classes starting with ZCL_"* or *"What are the most important BW InfoObjects?"*, and Claude selects and calls the right MCP tools to answer from the live SAP system.

## Architecture

### Single-agent

```
React frontend
   ↓ HTTP/JSON
Django REST backend
   ↓ Claude API (tool use)
MCP servers (ABAP ADT, BW, S/4HANA, SAP docs, Azure DevOps)
   ↓
SAP BW/4HANA
```

### Multi-agent

```
React frontend
   ↓
Django orchestrator
   ↓
MasterAgent (coordination, agent-to-agent messages)
   ↓
┌──────────────┬──────────────┬───────────────┬──────────────────┐
│ MetadataAgent│ FinanceAgent │ ReportingAgent│ DevelopmentAgent │
└──────────────┴──────────────┴───────────────┴──────────────────┘
   ↓ domain-specific subsets of MCP tools
SAP BW/4HANA
```

- **Specialisation:** each agent has its own domain knowledge (system metadata and DDIC; finance analysis; BW reporting; ABAP development and testing)
- **Tool subsetting:** each agent only sees the tools relevant to its domain, which improves tool choice
- **Agent-to-agent communication:** agents can hand work to each other
- **Transparency:** the API returns which agent handled the request, the tools used and the delegation log

## API

| Endpoint | Purpose |
|---|---|
| `POST /api/mcp/chat/` | Chat with Claude + MCP tools |
| `POST /api/mcp/agent/chat/` | Chat with the master agent (delegation) |
| `POST /api/mcp/agent/chat/stream/` | Streaming chat with live events (SSE) |
| `GET /api/mcp/agent/info/` | Available agents |
| `GET /api/mcp/status/`, `/health/` | Server status and health |

## What I did

Built the Django backend and its Claude/MCP integration, the React frontend, and the multi-agent orchestration layer, and connected the MCP servers to the SAP system.

## Use cases I built and contributed to

The portal grew into a platform of AI use cases on top of a shared **System Analysis** catalog (metadata harvested from SAP and Microsoft systems).

- **Data Explanation — built by me end to end** ([details](data-explanation.md))
- **SAP Analytics Cloud metadata harvest & knowledge base — production hardening** ([details](sac-migration-agent-and-system-analysis.md))
- **Contributed** code, requirements, documentation and help texts to: Data Quality (rule-based checks and scorecards), Datasphere Optimization (cost and performance rules with AI rework proposals), Data Analytics (AI dashboard builder on S/4HANA, Datasphere and Azure SQL), Power BI Visualizer and Power BI Creator
- **Tested** all 11 use cases end to end
