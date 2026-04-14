# 🎯 MCP Servers with Azure API Management
## 50-Minute Demo Guide — Progressive Lab Series

> **Audience:** Cloud architects, developers, AI engineers  
> **Format:** Live demo with talking points and hands-on labs  
> **Theme:** Each lab builds on the last — by the end you have a fully governed, secured, observable MCP gateway running in Azure APIM.

---

## ⏱️ Session Map

| Segment | Topic | Duration |
|---|---|---|
| **Intro** | Scene-setting: Why MCP + APIM? | 5 min |
| **Lab 1** | MCP Concepts & Architecture | 5 min |
| **Lab 2** | Expose a REST API as an MCP Server | 10 min |
| **Lab 3** | Expose an Existing External MCP Server | 8 min |
| **Lab 4** | Govern MCP Servers with Policies | 8 min |
| **Lab 5** | Secure Inbound & Outbound Access | 8 min |
| **Lab 6** | Monitor with Application Insights | 4 min |
| **Wrap-up** | Discover via API Center + Q&A | 2 min |
| **Total** | | **50 min** |

---

## 🎬 Opening — Scene Setting (5 min)

### Talking Points

> *"LLMs are powerful but isolated. They can reason beautifully, but they can't look up your inventory, call your CRM, or query your database — unless you give them tools. MCP is the USB-C standard that makes that plug-in seamless. And APIM is the enterprise switchboard that governs every single tool call."*

**The enterprise problem today:**
- AI agents need secure, governed access to tools and resources
- Developers want to reuse existing REST APIs — not rewrite them as agent tools
- Enterprises need observability, rate limiting, and access control at every tool invocation
- Without a gateway, every MCP server is a new security surface area

**What we're building today:**

```
GitHub Copilot / Claude / ChatGPT
         │  (MCP Protocol)
         ▼
  Azure API Management  ◄─── policies, auth, monitoring
    ┌────────────────┐
    │  MCP Server 1  │──► REST API (Petstore / your own)
    │  MCP Server 2  │──► External MCP Server (Logic App / Functions)
    └────────────────┘
         │
         ▼
  Azure Application Insights + API Center
```

---

## 🧩 Lab 1 — MCP Concepts & Architecture (5 min)

### Learning Objective
Understand MCP's client-server model, transport types, and where APIM fits.

### Key Concepts

**What is MCP?**  
The Model Context Protocol is an open standard (originated by Anthropic) for connecting AI models and agents with external data sources — databases, files, or remote APIs — through a unified JSON-RPC 2.0 interface.

**The 4-component architecture:**

| Component | Role | Example |
|---|---|---|
| **MCP Host** | LLM app that needs external capabilities | GitHub Copilot in VS Code, Claude Desktop |
| **MCP Client** | Protocol client inside the host — maintains 1:1 connection to a server | Built into VS Code / agent framework |
| **MCP Server** | Lightweight program exposing tools, resources, prompts | APIM-managed endpoint |
| **MCP Protocol** | Transport layer (JSON-RPC 2.0) | Streamable HTTP or SSE |

**Two operation modes:**

| Mode | Transport | Use Case |
|---|---|---|
| **Remote MCP Server** | Streamable HTTP (`/mcp`) or SSE (`/sse`, `/messages`) | Cloud-hosted APIs, enterprise tools |
| **Local MCP Server** | stdio (standard input/output) | Developer machine tools |

> 💡 **APIM only supports Remote MCP Server mode** — which is exactly what enterprise workloads need.

**Transport note:** SSE (`/sse` + `/messages`) is deprecated as of protocol version `2024-11-05`. The current standard is **Streamable HTTP** at `/mcp`.

### Demo Checkpoint
- [ ] Draw the architecture on the whiteboard or show the MS Learn diagram
- [ ] Highlight: "APIM sits between the MCP Client and the backend — it IS the MCP Server from the client's perspective"

---

## 🔌 Lab 2 — Expose a REST API as an MCP Server (10 min)

> **Builds on Lab 1:** We now turn a plain REST API into an AI-callable MCP tool server — zero backend code changes.

### Learning Objective
Use APIM's built-in MCP Server feature to expose an existing managed REST API as an MCP tool server that any AI client can discover and call.

### Pre-requisites
- An APIM instance (Developer, Basic, Standard, or Premium tier — classic or v2)
- A REST API already imported into APIM (use the Petstore sample if needed)
- Enrol instance in the **AI Gateway** early update channel (Portal → Instance → Settings → Service update)
- Access the portal with the feature flag:  
  `https://portal.azure.com/?Microsoft_Azure_ApiManagement=mcp`

### Step-by-Step

**Step 1 — Import a sample REST API (if needed)**
```
Portal → APIM Instance → APIs → + Add API
→ OpenAPI → URL: https://petstore3.swagger.io/api/v3/openapi.json
→ API URL suffix: petstore
→ Create
```

**Step 2 — Create the MCP Server**
```
Portal → APIM → APIs → MCP Servers → + Create MCP server
→ Select: "Expose an API as an MCP server"
→ Pick API: Petstore (or your API)
→ Select operations: choose 3-4 operations (e.g. GET /pet/{id}, POST /pet, GET /store/inventory)
→ Name: petstore-mcp
→ Description: "Petstore tools for AI agents"
→ Create
```

**Step 3 — Note the Server URL**
```
MCP Servers list → Server URL column
→ Copy: https://<apim-name>.azure-api.net/petstore-mcp/mcp
```
This is the endpoint your MCP client will connect to.

**Step 4 — Connect VS Code / MCP Inspector**

Option A — VS Code + GitHub Copilot (Agent Mode):
```json
// .vscode/mcp.json  OR  settings.json
{
  "servers": {
    "petstore-mcp": {
      "type": "remote",
      "url": "https://<apim-name>.azure-api.net/petstore-mcp/mcp",
      "transport": "streamable-http"
    }
  }
}
```
Then open GitHub Copilot Chat → Agent mode → tools are auto-discovered.

Option B — MCP Inspector (standalone test tool):
```bash
npx @modelcontextprotocol/inspector \
  --transport streamable-http \
  --url https://<apim-name>.azure-api.net/petstore-mcp/mcp
```

**Step 5 — Test a tool invocation**  
In Copilot Agent mode, type:
```
Find pet with ID 1 using the petstore tools
```
Watch APIM receive the JSON-RPC `tools/call` request and proxy it to the REST backend.

### Key Insight
> No new server code. No MCP SDK. Your existing REST API contract — its operation names, descriptions, and parameters — **automatically become the MCP tool schema**. This is the zero-friction path to AI-enabling every API in your portfolio.

### Lab 2 Summary Diagram
```
VS Code Copilot (MCP Client)
        │  tools/list → tools/call (JSON-RPC over Streamable HTTP)
        ▼
APIM MCP Server: /petstore-mcp/mcp
        │  Translates → REST HTTP call
        ▼
Petstore Backend: GET /pet/{id}
```

---

## 🔗 Lab 3 — Expose an Existing External MCP Server (8 min)

> **Builds on Lab 2:** Now instead of creating an MCP server from a REST API, we proxy an **already-MCP-capable** server through APIM to centralise governance.

### Learning Objective
Register an externally-hosted MCP server (e.g., Azure Functions, Logic Apps, LangServe, or a public MCP server) behind APIM so all tool calls flow through your governance layer.

### Real-world Use Cases
- Proxy a LangChain / LangServe tool server with per-server auth and rate limits
- Securely expose Azure Logic Apps–based tools to Copilot with IP filtering and OAuth
- Centralise Azure Functions tools and open-source runtimes into API Center
- Enable GitHub Copilot, Claude, or ChatGPT to use enterprise tools safely

### Pre-requisites
- An external MCP-compatible server (must conform to **MCP version 2025-06-18 or later**)
- Supports Streamable HTTP or SSE transport
- Supports either: no auth, or OAuth 2.0 / standard authorization

> **Demo shortcut:** Use the public **Microsoft Learn MCP server** as the external server:  
> URL: `https://learn.microsoft.com/api/mcp`

### Step-by-Step

**Step 1 — Register the external MCP server in APIM**
```
Portal → APIM → APIs → MCP Servers → + Create MCP server
→ Select: "Expose an existing MCP server"
→ Server URL: https://learn.microsoft.com/api/mcp
→ Transport type: Streamable HTTP (default)
→ Name: learn-docs-mcp
→ Base path: learntools
→ Description: "Microsoft Learn documentation tools"
→ Create
```

**Step 2 — Inspect the Tools list**
```
MCP Servers → learn-docs-mcp → Tools blade
→ Browse auto-discovered tools from the remote server
```
APIM calls the upstream `tools/list` and caches the schema for discoverability.

**Step 3 — Test via VS Code**
```json
{
  "servers": {
    "learn-docs-mcp": {
      "type": "remote",
      "url": "https://<apim-name>.azure-api.net/learntools/mcp",
      "transport": "streamable-http"
    }
  }
}
```

Ask Copilot:
```
Search Microsoft Learn for documentation on Azure API Management MCP server setup
```

### Key Differences vs Lab 2

| | Lab 2 — REST → MCP | Lab 3 — Existing MCP → APIM |
|---|---|---|
| **Backend** | Plain REST API | Already MCP-capable server |
| **Protocol translation** | APIM does REST ↔ MCP | APIM is a transparent MCP proxy |
| **Supported capabilities** | Tools only | Tools **and Resources** |
| **MCP prompts** | ❌ Not supported | ❌ Not supported |

### Lab 3 Summary Diagram
```
MCP Client (any agent)
        │
        ▼
APIM: /learntools/mcp     ← governance, auth, rate limiting here
        │  (MCP passthrough proxy)
        ▼
External MCP Server: https://learn.microsoft.com/api/mcp
```

---

## 📋 Lab 4 — Govern MCP Servers with Policies (8 min)

> **Builds on Labs 2 & 3:** The MCP server exists. Now we govern it — rate limiting, quotas, IP filtering, and caching — all via APIM's policy engine.

### Learning Objective
Apply APIM policies to MCP servers to enforce enterprise governance. Policies apply uniformly to **all tools** exposed by the MCP server.

### Navigating to Policies
```
Portal → APIM → APIs → MCP Servers
→ Select your MCP server (e.g., petstore-mcp)
→ Left menu → MCP → Policies
→ Edit in policy editor (XML)
```

### Policy 1 — Rate Limiting (per MCP session)

Limit each MCP session to 1 tool call per 60 seconds:
```xml
<policies>
  <inbound>
    <base />
    <rate-limit-by-key
      calls="1"
      renewal-period="60"
      counter-key="@(context.Request.Headers.GetValueOrDefault("Mcp-Session-Id", "anonymous"))"
      increment-condition="@(context.Response.StatusCode == 200)" />
  </inbound>
  <backend>
    <base />
  </backend>
  <outbound>
    <base />
  </outbound>
  <on-error>
    <base />
  </on-error>
</policies>
```

### Policy 2 — Quota Enforcement (per subscription)

Allow 1000 tool calls per day per subscription key:
```xml
<inbound>
  <base />
  <quota-by-key
    calls="1000"
    renewal-period="86400"
    counter-key="@(context.Subscription.Id)" />
</inbound>
```

### Policy 3 — IP Filtering

Restrict tool access to known corporate IP ranges:
```xml
<inbound>
  <base />
  <ip-filter action="allow">
    <address-range from="10.0.0.0" to="10.255.255.255" />
    <address>203.0.113.42</address>
  </ip-filter>
</inbound>
```

### Policy 4 — Response Caching

Cache tool responses for 5 minutes to reduce backend load:
```xml
<inbound>
  <base />
  <cache-lookup vary-by-developer="false" vary-by-developer-groups="false">
    <vary-by-header>Accept</vary-by-header>
  </cache-lookup>
</inbound>
<outbound>
  <base />
  <cache-store duration="300" />
</outbound>
```

### Policy 5 — Combining All in Production

```xml
<policies>
  <inbound>
    <base />
    <!-- 1. IP Allowlist -->
    <ip-filter action="allow">
      <address-range from="10.0.0.0" to="10.255.255.255" />
    </ip-filter>
    <!-- 2. Daily quota per subscription -->
    <quota-by-key calls="1000" renewal-period="86400"
      counter-key="@(context.Subscription.Id)" />
    <!-- 3. Per-session rate limit -->
    <rate-limit-by-key calls="10" renewal-period="60"
      counter-key="@(context.Request.Headers.GetValueOrDefault("Mcp-Session-Id","anon"))" />
    <!-- 4. Cache lookup -->
    <cache-lookup vary-by-developer="false" vary-by-developer-groups="false" />
  </inbound>
  <backend>
    <base />
  </backend>
  <outbound>
    <base />
    <cache-store duration="300" />
  </outbound>
  <on-error>
    <base />
  </on-error>
</policies>
```

### Lab 4 Key Insight
> Policies apply to **every tool in the MCP server** — there is no per-tool policy scoping yet. Design your MCP server boundaries around your governance boundaries: one server per sensitivity level, per team, or per rate class.

---

## 🔐 Lab 5 — Secure Inbound & Outbound Access (8 min)

> **Builds on Labs 2–4:** The server is governed. Now we lock down both directions — who can call in, and how APIM authenticates to the backend.

### Learning Objective
Implement both **inbound security** (MCP client → APIM) and **outbound security** (APIM → MCP backend) using subscription keys, JWT validation, and OAuth 2.0 credential manager.

### Security Architecture

```
MCP Client
    │  [Inbound] Subscription Key / JWT / mTLS
    ▼
Azure APIM (MCP Gateway)
    │  [Outbound] Subscription Key / OAuth Token / Managed Identity
    ▼
MCP Backend / REST API
```

---

### Inbound Security — Option A: Subscription Key

The simplest enterprise control. APIM validates the key before forwarding any tool call.

**Configure VS Code client to pass the key:**
```json
{
  "servers": {
    "petstore-mcp": {
      "type": "remote",
      "url": "https://<apim-name>.azure-api.net/petstore-mcp/mcp",
      "transport": "streamable-http",
      "headers": {
        "Ocp-Apim-Subscription-Key": "${input:subscriptionKey}"
      }
    }
  }
}
```
VS Code will prompt for the key on first use. The key is validated by APIM before any tool call reaches the backend.

---

### Inbound Security — Option B: JWT / Entra ID Validation

Require a valid Microsoft Entra ID bearer token on every MCP tool call:
```xml
<inbound>
  <base />
  <validate-jwt header-name="Authorization" failed-validation-httpcode="401"
    failed-validation-error-message="Unauthorized: valid Entra token required">
    <openid-config url="https://login.microsoftonline.com/<tenant-id>/v2.0/.well-known/openid-configuration" />
    <audiences>
      <audience>api://<your-app-id></audience>
    </audiences>
    <issuers>
      <issuer>https://sts.windows.net/<tenant-id>/</issuer>
    </issuers>
  </validate-jwt>
</inbound>
```

**VS Code client configuration:**
```json
{
  "headers": {
    "Authorization": "Bearer ${input:entraToken}"
  }
}
```

---

### Outbound Security — Option A: Static Backend Key

Inject a static backend API key for calls to the upstream service:
```xml
<inbound>
  <base />
  <set-header name="X-Backend-Api-Key" exists-action="override">
    <value>{{named-value-backend-key}}</value>
  </set-header>
</inbound>
```
Store the key as an APIM Named Value (optionally backed by Key Vault).

---

### Outbound Security — Option B: OAuth 2.0 via Credential Manager

For backends requiring OAuth tokens — the enterprise-grade approach:

**Step 1 — Register app in Entra ID**
```
Entra ID → App registrations → New registration
→ Name: apim-mcp-backend-client
→ Note: Client ID, Tenant ID
→ Certificates & secrets → New secret → copy value
```

**Step 2 — Create Credential Provider in APIM**
```
APIM → Security → Credential manager → + Create
→ Provider name: backend-oauth-provider
→ Identity provider: Azure Active Directory / custom OAuth 2.0
→ Client ID / Secret from Step 1
→ Scopes: <your-backend-scope>
```

**Step 3 — Apply policy to fetch token dynamically**
```xml
<inbound>
  <base />
  <!-- Fetch OAuth token from credential manager -->
  <get-authorization-context
    provider-id="backend-oauth-provider"
    authorization-id="backend-connection"
    context-variable-name="auth-context" />
  <!-- Inject as Bearer token on outbound call -->
  <set-header name="Authorization" exists-action="override">
    <value>@("Bearer " + ((Authorization)context.Variables["auth-context"]).AccessToken)</value>
  </set-header>
</inbound>
```

### Lab 5 Summary: Security Matrix

| Scenario | Inbound | Outbound |
|---|---|---|
| Internal dev tooling | Subscription key | Named value / static key |
| Enterprise Copilot | Entra ID JWT | OAuth via Credential Manager |
| Partner-facing tools | Subscription key + IP filter | OAuth via Credential Manager |
| Fully locked-down | Entra JWT + IP filter + quota | OAuth + Managed Identity |

### Lab 5 Key Insight
> APIM decouples the MCP client's identity from the backend's security model. Your MCP clients authenticate once to APIM using familiar enterprise auth; APIM then handles all downstream credential management transparently.

---

## 📊 Lab 6 — Monitor MCP Servers (4 min)

> **Builds on Labs 1–5:** Everything is running and secured. Now we observe it.

### Learning Objective
Configure Application Insights and Azure Monitor to capture MCP tool call telemetry, trace requests, and build dashboards.

### Step 1 — Enable Application Insights

```
APIM → Monitoring → Application Insights → + Add
→ Select or create Application Insights resource
→ Sampling: 100% (for demo)
→ Log additional settings:
    - Headers: checked
    - Payload bytes (Frontend Response): SET TO 0
      ⚠️ Critical: non-zero payload logging breaks MCP server SSE streaming
→ Save
```

### Step 2 — Enable per-MCP-Server Diagnostics

```
APIM → MCP Servers → petstore-mcp
→ Diagnostic logs (API scope, not global)
→ Number of payload bytes to log: your chosen value (e.g. 1024)
→ Save
```
This gives you targeted payload logging without breaking other MCP servers.

### Step 3 — Add Correlation ID Tracking

Add a policy to propagate correlation IDs for distributed tracing:
```xml
<inbound>
  <base />
  <set-header name="x-correlation-id" exists-action="skip">
    <value>@(Guid.NewGuid().ToString())</value>
  </set-header>
</inbound>
<outbound>
  <base />
  <set-header name="x-correlation-id" exists-action="override">
    <value>@((string)context.Variables["correlationId"])</value>
  </set-header>
</outbound>
```

### Step 4 — Add Custom Trace for Debugging

```xml
<inbound>
  <base />
  <trace source="mcp-petstore" severity="information">
    <message>@($"MCP tool call: {context.Request.Method} {context.Request.Url.Path} from session {context.Request.Headers.GetValueOrDefault("Mcp-Session-Id","unknown")}")</message>
  </trace>
</inbound>
```
Traces appear in:
- APIM Test console (trace output)
- Application Insights → Search → Traces
- Azure Monitor resource logs

### Step 5 — Useful KQL Queries in App Insights

**MCP tool call volume by operation:**
```kql
requests
| where name contains "mcp"
| summarize count() by name, bin(timestamp, 5m)
| render timechart
```

**Failed tool calls:**
```kql
requests
| where name contains "mcp" and success == false
| project timestamp, name, resultCode, duration, customDimensions
| order by timestamp desc
```

**Latency percentiles:**
```kql
requests
| where name contains "mcp"
| summarize
    p50 = percentile(duration, 50),
    p95 = percentile(duration, 95),
    p99 = percentile(duration, 99)
  by bin(timestamp, 10m)
| render timechart
```

### Lab 6 Key Insight
> The single most important monitoring config: set **Frontend Response payload bytes = 0 at global scope**, and use API-scoped logging for selective payload capture. Getting this wrong breaks SSE streaming for all MCP clients.

---

## 🗺️ Wrap-Up — Discover with API Center (2 min)

### The Enterprise Registry Problem

As MCP servers proliferate:
- Teams don't know what tools exist across the organisation
- Duplicate MCP server implementations appear
- No central governed discovery surface

### Azure API Center Solution

```
Portal → Azure API Center → MCP Servers (preview)
→ Register: APIM-managed MCP servers are auto-syncable
→ Register: External MCP servers hosted anywhere
→ Deploy API Center Portal for your org
    → Private, enterprise-grade MCP registry
    → Users discover and connect to approved servers
```

**Public example:** Visit [https://mcp.azure.com](https://mcp.azure.com) — this is a live APIM + API Center MCP registry.

**Connect API Center discovery to VS Code:**
- Install Azure API Center VS Code extension
- Browse all registered MCP servers from the sidebar
- One-click add to `mcp.json` configuration

---

## 🏁 End-to-End Architecture — What We Built

```
┌─────────────────────────────────────────────────────────┐
│          MCP Clients (AI Agents)                        │
│  GitHub Copilot │ Claude │ ChatGPT │ Custom Agent       │
└────────────┬────────────────────────┬───────────────────┘
             │ Subscription Key / JWT │
             ▼                        ▼
┌─────────────────────────────────────────────────────────┐
│           Azure API Management (AI Gateway)             │
│                                                         │
│  ┌──────────────────┐    ┌──────────────────────────┐   │
│  │ petstore-mcp     │    │ learn-docs-mcp           │   │
│  │ (REST → MCP)     │    │ (External MCP Proxy)     │   │
│  └──────────────────┘    └──────────────────────────┘   │
│                                                         │
│  Policies: Rate Limit │ Quota │ IP Filter │ Cache       │
│  Auth: JWT Validate │ Credential Manager │ Sub Keys     │
│  Observe: App Insights │ Traces │ Correlation IDs      │
└──────────┬──────────────────────────┬───────────────────┘
           │ OAuth / API Key          │ MCP Passthrough
           ▼                          ▼
┌──────────────────┐        ┌──────────────────────────┐
│  Petstore REST   │        │  External MCP Server     │
│  Backend API     │        │  (Functions / LangServe) │
└──────────────────┘        └──────────────────────────┘
           │                          │
           └────────────┬─────────────┘
                        ▼
             Azure API Center
          (MCP Server Registry)
```

---

## 📋 Quick Reference: Key URLs & Commands

| Resource | Value |
|---|---|
| Portal with MCP feature flag | `https://portal.azure.com/?Microsoft_Azure_ApiManagement=mcp` |
| MCP Inspector | `npx @modelcontextprotocol/inspector` |
| MS Learn MCP server (demo) | `https://learn.microsoft.com/api/mcp` |
| Public MCP registry example | `https://mcp.azure.com` |
| MCP spec (latest) | `https://modelcontextprotocol.io/specification/2025-06-18` |
| APIM MCP docs | `https://learn.microsoft.com/azure/api-management/mcp-server-overview` |

---

## 📋 Supported APIM Tiers

| Tier | MCP Support |
|---|---|
| Developer | ✅ |
| Basic / Basic v2 | ✅ |
| Standard / Standard v2 | ✅ |
| Premium / Premium v2 | ✅ |
| Self-hosted gateway | ✅ |
| Consumption | ❌ |
| Workspaces | ❌ (not supported) |

---

## ⚠️ Current Limitations (as of April 2026)

- Policies apply to **all tools** in an MCP server — no per-tool policy scoping
- MCP **Resources** supported for external MCP servers only (not REST → MCP)
- MCP **Prompts** not supported in either mode
- MCP server capabilities not supported within APIM **Workspaces**
- External servers must conform to **MCP spec 2025-06-18 or later**

---

*Demo guide prepared for a 50-minute session. For deeper dives, explore the AI Gateway early update channel in your APIM instance settings.*
