# TenantFlow – Connector Model

> Fictional product for a portfolio. Based on public standards: OAuth 2.0 for user consent, and the Model Context Protocol (MCP) for connecting AI assistants to tools.

## Why a model is needed

Customers want the AI assistant to work with their own tools (CRM, files, calendar). Without a standard model, every integration becomes a custom project, and nobody is sure who approved what access. The connector model answers three questions: **is this connector allowed at all, is it allowed in this company, and has this person agreed?**

## Three layers of control

| Layer | Who | Decides | Example |
|---|---|---|---|
| 1. Enable | Platform Admin (Nimbus AI) | Which connectors exist on the platform at all, after security review | CRM connector is enabled platform-wide |
| 2. Configure | Tenant Admin (customer) | Whether their company uses it, and the maximum permissions allowed | Logistics Co turns CRM on, read-only |
| 3. Consent | End user | Whether to connect their own account | Lena connects her CRM account via the CRM's consent screen |

**Rule:** a user can connect only if all three layers say yes, and never with more permissions than layer 2 allows (business rules BRL-04 and BRL-05).

## Connector states

| State | Meaning | What the user sees |
|---|---|---|
| Not available | Disabled at layer 1 or 2 | Not shown in catalogue |
| Available | Enabled and configured, user not connected | "Connect" button |
| Active | User has consented, token valid | "Connected", with Disconnect |
| Needs reconnecting | Token expired or consent revoked in the external tool | "Reconnect" button; assistant explains it can't access the tool |
| Paused | Tenant Admin turned the connector off | "Turned off by your admin" |

## Release 1 connectors

| Connector | Type | What the assistant can do | Permissions offered |
|---|---|---|---|
| Generic CRM | REST API + OAuth 2.0 | Look up accounts, contacts and open deals | Read-only (R1) |
| Generic file storage | MCP server + OAuth 2.0 | Search and read documents the user can access | Read-only (R1) |

## Token handling (summary)

- Tokens are stored encrypted, per user and per tenant, and never shown in the interface.
- Disconnecting or removing a user deletes their tokens immediately.
- Expired tokens are refreshed automatically where the external tool allows; otherwise the state becomes "Needs reconnecting".

## Out of scope for R1

Write permissions, admin-level (company-wide) connections, and connectors for guests.
