# SAP Datasphere → Snowflake Integration

An open-brief task: get data from SAP Datasphere into Snowflake. No approach was given, so I evaluated the options and built the one that worked.

**Stack:** SAP Integration Suite (Cloud Integration iFlow) · JDBC · Groovy · Snowflake (key-pair authentication) · SAP Datasphere

## Options I evaluated

| Option | Result |
|---|---|
| Native Datasphere ↔ Snowflake connection | Inbound only (Snowflake → Datasphere), so it can't push |
| Replication flow via cloud storage / Azure Data Factory | Possible, but adds storage and another tool to run |
| **SAP Integration Suite iFlow** | Chosen: direct, schedulable, no extra storage |

## What I built

- **Datasphere side:** a database user and a consumption view as the source.
- **Integration Suite:** JDBC data source; an iFlow with timer → JDBC request-reply → Groovy mapping → Snowflake insert.
- **Snowflake side:** warehouse, role, user and schema; **key-pair authentication** (RSA keys, PKCS#12 keystore) instead of passwords.
- First load succeeded on 30 Oct 2026.

## Handover

Documented the architecture, its limits (no delta load yet; reruns create duplicates) and next steps, walked a colleague through the setup, and gave him a Snowflake user so he could automate the load.
