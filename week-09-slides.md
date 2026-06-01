---
marp: true
theme: default
paginate: true
header: 'CSC 394 — Week 9'
footer: 'Building LLM Systems: MCP and A2A'
---

<!-- _class: lead -->

# Week 9: Building LLM Systems
## MCP Servers and A2A

### CSC 394 — Software Projects
#### DePaul University

---

# Today's Agenda

1. **Why protocols?** The M × N integration problem
2. **MCP concepts** — roles, primitives, lifecycle
3. **Implementing an MCP server** — the how-to
4. **MCP best practices**
5. **MCP in Claude Code, Copilot, ChatGPT**
6. **MCP use cases**
7. **A2A concepts** — Agent Cards, tasks, artifacts
8. **Implementing an A2A agent**
9. **A2A best practices and use cases**
10. **MCP vs. A2A** — how they stack
11. **Design exercise** for your capstone

---

# The M × N Problem

> M apps × N systems = too many bespoke integrations.

- M = Claude, Copilot, ChatGPT, Cursor, your chatbot…
- N = GitHub, Jira, your DB, your data warehouse…
- Without a protocol: every host re-implements every connector.
- Same problem **HTTP** solved for browsers, **LSP** for editors, **ODBC** for databases.

Two protocols emerged in 2024–2025 to solve different halves.

---

# Two Complementary Protocols

|  | **MCP** | **A2A** |
|---|---|---|
| Announced | Anthropic, Nov 2024 | Google, Apr 2025 |
| Connects | LLM app ↔ tools & data | Agent ↔ agent |
| Granularity | One tool = one function | Coarse skills, multi-turn |
| Caller | Model (inside a host) | Another agent |

They are **complementary**, not competing.

---

<!-- _class: lead -->

# Part 1: MCP — Model Context Protocol

---

# MCP: The Three Roles

| Role | What it is | Examples |
|---|---|---|
| **Host** | The LLM app the user sees. Owns the model + trust. | Claude Desktop, VS Code Copilot, ChatGPT |
| **Client** | Connector inside the host. 1:1 with a server. | The piece of Claude that talks to "GitHub MCP" |
| **Server** | Process exposing tools/resources/prompts. | Your code |

The **model never speaks MCP** — the host translates.

---

# MCP Reference Architecture

```text
┌──────────────────── Host process ────────────────────┐
│  UI  ◀─▶  Orchestrator  ◀─▶  LLM(s)  ◀─▶ Trust gate │
│                  │                                   │
│        ┌─────────┴──────────┐                        │
│        │  MCP Client A      │ ── stdio ──┐           │
│        │  MCP Client B      │ ── https ─┐│           │
│        └────────────────────┘           ││           │
└─────────────────────────────────────────││───────────┘
                                          ││
                ┌─────────────────────────┘└────────────┐
                ▼                                       ▼
      ┌────────────────────┐                ┌────────────────────┐
      │ Remote MCP server  │                │ Local MCP server   │
      │  • API gateway     │                │  • Subprocess      │
      │  • OAuth 2.1       │                │  • Inherits OS auth│
      │  • Per-tenant DB   │                │  • User env vars   │
      └────────────────────┘                └────────────────────┘
```

- One **client per server**, multiplexed inside the host.
- The **trust gate** decides which tool calls need user confirmation.
- **State** belongs to the server, not the host — that's what makes the same server portable across Claude, Copilot, ChatGPT.

---

# The Five Primitives (+ Roots)

| Primitive | Who invokes | Purpose |
|---|---|---|
| **Tools** | Model (with host approval) | Do things; may have side effects |
| **Resources** | App / user | Provide readable context |
| **Prompts** | User | Reusable templates (slash commands) |
| **Sampling** | Server → host | Server asks host's LLM to generate |
| **Elicitation** | Server → user | Server asks user for structured input |

**Roots**: host tells server which URIs it may touch.
Note: tools/resources/prompts are *server* primitives; sampling/elicitation are *client* capabilities the server may invoke.

---

# Transport and Wire Format

- Wire format: **JSON-RPC 2.0**.
- Two standard transports:
  - **stdio** — host spawns server as subprocess. Local tools. Implicit auth.
  - **Streamable HTTP** — JSON-RPC over HTTP POST/GET to a single endpoint; **SSE optional** for streaming and server-initiated messages. HTTPS for remote. OAuth 2.1 recommended for multi-user.
- Older two-endpoint "HTTP+SSE" transport exists; new servers should target Streamable HTTP.

---

# Deployment Topologies

| Pattern | When to use | Notes |
|---|---|---|
| **stdio subprocess** | Local dev tools, IDE plugins | Cheapest. Inherits user env. No network surface. |
| **Sidecar HTTP** | One server next to one app | Same pod/host as the workload it wraps. Internal-only auth. |
| **Containerized HTTP** | Multi-tenant SaaS connector | Behind your API gateway. OAuth 2.1. Horizontal scale. |
| **Edge function** | Read-mostly remote MCP | Cloudflare Workers, Lambda@Edge. Low latency, cold-start risk. |
| **Gateway aggregator** | Many backends, one MCP URL | One server fans out to N internal services. Centralized policy. |

> **Rule:** start with the simplest topology that satisfies your trust model, then move outward only when you need to.

---

# MCP Session Lifecycle

1. **Initialize** — exchange protocol version + capabilities.
2. **List** — `tools/list`, `resources/list`, `prompts/list`.
3. **Invoke** — `tools/call`, `resources/read`, …
4. **Notify** — change notifications, progress updates.
5. **Shutdown** — clean close.

The same shape for every server, every host.

---

<!-- _class: lead -->

# Implementing an MCP Server

---

# Step 0: Design Before You Code

Write a **one-page server design** that answers:

1. **Who is the user?** Developer in an IDE? End user?
2. **What system are you wrapping?** One bounded context per server.
3. **Which primitives?** Tools, resources, prompts — pick what fits.
4. **Local or remote?** stdio for personal/dev; HTTP for SaaS.
5. **Trust boundary?** Auth, scopes, destructive ops, secrets.

---

# Pick an SDK

Official SDKs: **TypeScript, Python, Go, C#/.NET, Java, Kotlin, Swift, Ruby, Rust**.

The pattern is the same across all of them — declare tools, resources, prompts; connect a transport. Tier and feature parity vary; check protocol version per SDK.

```ts
const server = new McpServer({ name: "weather", version: "1.0.0" });

server.tool("get_forecast",
  { city: z.string(), days: z.number().int().min(1).max(7) },
  async ({ city, days }) => fetchForecast(city, days)
);

await server.connect(new StdioServerTransport());
```

---

# Designing a Tool — Three Surfaces

| Part | Why it matters |
|---|---|
| **Name** | Model reads this to decide whether to call. Verb+noun. Stable. |
| **Description** | The model's only docs. Write **for an LLM** — when to call, what it returns, what it doesn't do. |
| **Input schema** | JSON Schema. Validates *before* your code runs. Be strict. |

Plus: read vs. write, idempotency, output shape, error contract.

---

# Tool Anti-Patterns (Seen in the Wild)

| Anti-pattern | What goes wrong | Fix |
|---|---|---|
| **God tool** — `do_action(verb, target, …)` | Model guesses verbs; schema can't validate; logs are useless | Split into ≤ 7 verb+noun tools |
| **Whole-DB dump** — returns 10 K rows by default | Blows context window; expensive every call | Paginate; return summary + cursor |
| **Free-text IDs** | Model fabricates plausible-looking IDs | Opaque, validated IDs; offer a lookup tool |
| **Sync wait** for a 30-second job | User stares at a spinner; host times out | Return `job_id` + `get_status`; emit progress notifications |
| **Tenant in args** — `org_id` parameter | Model can be tricked into cross-tenant reads | Derive tenant from token, never from arguments |
| **Re-implementing OAuth** | Token leakage, scope drift | Let the host broker; validate audience server-side |

---

# Resources vs. Tools

- **Tool** = the model can call it. Side effects OK.
- **Resource** = the *host* can attach it to context. Read-only data with a URI.
- **Prompt** = a *user*-triggered template (slash command).

> Rule of thumb: "let the model search my DB" → **tool**.
> "let the user pin a database table into chat" → **resource**.

---

# Auth, Secrets, Multi-Tenancy

- **stdio**: inherit user env. Read keys from env vars or OS keychain.
- **HTTP**: OAuth 2.1 is the recommended path. Validate bearer tokens, **check the audience**, use **PKCE**.
- **Local HTTP**: validate `Origin` and bind to loopback — defends against DNS rebinding.
- **Never accept secrets as tool args** — they'd land in chat logs.
- **Derive tenant from the token**, never from arguments. The model can be tricked.

---

<!-- _class: lead -->

# Compute & Cost Limitations

What you pay for, in tokens, latency, and concurrency.

---

# Limit #1: The Context Window Tax

Every tool description **and** every tool result lives in the model's context — for the rest of the turn, sometimes the rest of the conversation.

- A server with **40 tools × ~200-token descriptions ≈ 8 K tokens** burned before the user types anything.
- A `search_orders` that returns **500 rows** can burn **~30 K tokens per call** — and the model still has to *read* them.
- At GPT-class input pricing, that's pennies per call, **dollars per session at scale**.

**Mitigations**

- Keep tool descriptions tight; push detail into the structured schema, not prose.
- Paginate. Return cursors, not full lists.
- Let the host **prune** tools per turn (use `listChanged` + scoped exposure).
- Return **structured summaries** ("top 5 of 312") instead of raw dumps.

---

# Limit #2: The Latency Budget

The model is **idle** while your tool runs. The user sees the spinner.

```
turn_time ≈ network_rtt + tool_work + result_reingest + model_gen
```

| Phase | Healthy | Pathological |
|---|---|---|
| Network RTT (HTTP MCP) | 30–80 ms | > 500 ms (cross-region) |
| Tool work | 50–300 ms | > 5 s (sync long jobs) |
| Result re-ingest | proportional to bytes | 30 K tokens ≈ 1–2 s |
| Model generation | 0.5–4 s | unbounded |

**Tactics**

- Emit **progress notifications** for anything > ~1 s — hosts render them.
- For > 5 s work, return immediately with a `job_id` and a status tool.
- **Co-locate** the MCP server with its backend; cross-region RTT compounds.

---

# Limit #3: Concurrency & Scaling

Hosts call tools in **parallel**. Agent loops call them in **bursts**. Your server is now a SaaS.

- Copilot agent mode regularly fires **3–8 concurrent tool calls per turn**.
- A coding agent may run **dozens of file reads** in one task.
- Multi-tenant servers see **N users × M concurrent calls** — one runaway loop can DDoS you.

**Engineering practices**

- Per-tenant **rate limits** (token bucket / leaky bucket).
- **Connection pools** to upstream APIs — one tenant shouldn't starve another.
- **Idempotency keys** for writes (the model *will* retry).
- **Circuit breakers** on flaky upstreams — fail fast, fail informative.
- **Backpressure** — return `429 + Retry-After`; well-behaved hosts respect it.

---

# Versioning Your Server

- Advertise a server version at handshake.
- Treat tool schemas as a **public API**.

| Change | OK? |
|---|---|
| Add new tool | ✅ Free |
| Add optional parameter | ✅ Free |
| Add required parameter | ⚠️ Major bump |
| Rename / remove tool | ⚠️ Major bump + deprecation |

User prompts and host configs pin to tool names.

---

# Observability

**Log every call:**
- Tool name, caller identity, request ID, duration, success/error.
- Input *size* (not necessarily content — PII).
- Whether it was a retry.

**Metrics to expose:**
- p50/p95/p99 latency per tool.
- Error rate per tool, per host.
- Bytes/tokens returned (host's cost driver).

---

<!-- _class: lead -->

# MCP Best Practices

---

# Tool Design Best Practices

- **Fewer, sharper tools** beat many overlapping ones.
- **Self-documenting names**: `cancel_subscription_with_refund` > `cancel(flag=true)`.
- **Default to read-only**; add writes only with confirmation UX.
- **Return *just enough* data** — paginate big lists.
- **Prefer structured output** — JSON the model can index into.

---

# Security Best Practices

- Tool arguments are **untrusted input**. The model is a confused deputy.
- No path traversal, SQL concat, or shell `exec` inside a tool.
- Mark destructive tools clearly — hosts will gate them.
- Honor `roots`. Refuse paths outside.
- Never echo secrets back. Redact in resources.

---

# Performance & Reliability

- **Use progress + partial results** — MCP supports progress notifications and server-streamed messages. Don't assume token-level streaming uniformly.
- **Implement cancellation** so users can stop runaway calls.
- **Set timeouts** — per call and per session.
- **Cache** resource reads where appropriate.

Long, blocking tool calls are the #1 source of bad LLM UX.

---

# Testing Your Server

- **MCP Inspector** — official click-every-tool debugger. Use it *before* wiring to a real host.
- **Golden tests** — store (input → expected output) pairs per tool, run in CI.
- **Schema tests** — confirm bad input is rejected.
- **Host integration smoke test** — at minimum in one real host before each release.

---

# Documentation Has Two Audiences

1. **The LLM** — tool & parameter descriptions. Assume the model has never seen your product.
2. **Humans** — README with install, host config snippet, required scopes/secrets.

Tool descriptions are **product surface**, not afterthoughts.

---

<!-- _class: lead -->

# MCP in Claude Code, Copilot, ChatGPT

---

# Claude Desktop & Claude Code

- **Config**: `claude_desktop_config.json`, or per-project `.mcp.json`.
- **Transports**: stdio first-class; remote Streamable HTTP w/ OAuth.
- **Scopes** (Claude Code): user / project / local.
- **UX**: tools → model-callable; resources → attachment menu; prompts → slash commands.
- Destructive tools prompt the user.

---

# GitHub Copilot (VS Code, JetBrains, CLI)

- **Config**: workspace or user `mcp.json`; curated registry.
- **Transports**: stdio + Streamable HTTP with OAuth brokered by the host.
- **Where**: tools show up in **agent mode**; user can toggle per-chat.
- Workspace-trust gating + per-tool confirmation prompts.
- Copilot coding agent and Copilot CLI can reuse the same MCP server *configurations*, but supported transports and capabilities differ per surface — confirm in each.

---

# ChatGPT

- MCP via **connectors** — registered against a remote MCP server URL with OAuth.
- **Streamable HTTP only** — no stdio in a hosted product.
- Surfaces as connectors users enable per conversation, and as Deep Research data sources.
- **Implication**: ChatGPT-compatible servers must be hosted + OAuth-capable.

---

# Portability Promise — and Caveats

The same MCP server *can* work everywhere. In practice:

- **Auth** is the hardest portability problem.
- **Tool UX** varies — confirmation, streaming, resource rendering.
- **Capability support** varies — sampling, elicitation are not universal.

> Design for the lowest-common-denominator host you care about, then progressively enhance.

---

# MCP Use Cases

| Category | Examples |
|---|---|
| Developer tooling | git, GitHub, filesystem, language servers |
| Data access | Postgres, Snowflake, S3, vector DBs |
| SaaS connectors | Jira, Linear, Slack, Notion, Salesforce |
| Browser & web | Playwright, fetchers, search APIs |
| Internal platforms | deploy systems, feature flags, observability |
| Personal automation | calendar, email, home assistant |

Pattern: any LLM ↔ X integration is a candidate for an MCP server.

---

# Three Worked Examples

| Server | Tools | Best practice on display |
|---|---|---|
| **Acme Bank — fraud review** (fictional) | `flag_transaction`, `get_account_history`, `request_human_review`, `freeze_card` *(destructive)* | Every write annotated destructive; tenant from token; full audit log; `request_human_review` returns a job_id for SOC follow-up |
| **Postgres MCP** (real) | `list_tables`, `describe_table`, `run_select`, `explain_plan` | Read-only by default; SQL parsed & rejected if it mutates; row cap; tenant = DB role; resource for ER diagram |
| **Atlassian Jira MCP** (real) | `search_issues`, `create_issue`, `transition_issue`, `comment` | OAuth-brokered identity; `reporter` pre-filled from token; structured output (key, status, URL) |

The common thread: **tight scope, structured output, defensive defaults.**

---

<!-- _class: lead -->

# Interlude: MCP Apps

When tools need a UI

---

# What Are MCP Apps?

An MCP server can attach an **interactive HTML/JS component** to a tool result. A supporting host renders it inline alongside chat — sandboxed and scoped.

- **ChatGPT Apps (Apps SDK)** — Oct 2025, first widely-shipped implementation. Built directly on MCP.
- **MCP UI / "Apps"** — community effort to standardize the same pattern across hosts.
- The model still drives. The component is what the *user* sees and clicks.

---

# How an MCP App Is Wired Up

Reuse all of MCP, add three things:

1. **A UI resource** — HTML at e.g. `ui://component/dashboard.html` with MIME `text/html;profile=mcp-app`.
2. **A tool descriptor that references it** — the *tool's descriptor* carries `_meta.ui.resourceUri` pointing at the resource. (ChatGPT also accepts the legacy alias `_meta["openai/outputTemplate"]`.) The tool's *result* carries the data (`content`, `structuredContent`).
3. **A host ↔ component bridge** — sandboxed iframe gets a standardized `ui/*` JSON-RPC API over `postMessage` (plus `window.openai` shims in ChatGPT) to read structured content, call MCP tools, request follow-up turns, persist UI state.

---

# Inside the Sandbox

Every MCP App component runs in a host-managed **sandboxed iframe**:

- `sandbox="allow-scripts allow-forms"` — **no** `allow-same-origin` by default.
- A Content Security Policy restricts `connect-src` to declared domains; inline `eval` is forbidden.
- The component **cannot** read host cookies, `localStorage`, or the chat transcript.
- All cross-frame communication is `postMessage` to a **versioned JSON-RPC API**.

> Treat the iframe like a third-party widget on a stranger's website.
> Auth never lives here. Tokens never live here. The user's chat never lives here.

---

# The Host ↔ Component Bridge

The cross-host standard is `ui/*` JSON-RPC over `postMessage`. ChatGPT layers `window.openai` shims on top. Roughly:

| Capability | Standard `ui/*` | `window.openai` shim |
|---|---|---|
| Read tool's `structuredContent` | `ui/notifications/tool-result` | `window.openai.toolOutput` (property) |
| Invoke a server tool | `tools/call` | `window.openai.callTool(name, args)` |
| Persist UI state across renders | `ui/update-model-context` | `window.openai.setWidgetState(json)` |
| Push a follow-up message into chat | `ui/message` | `window.openai.sendFollowUpMessage({ prompt })` |
| Read theme / locale | host-provided context | `window.openai.theme`, `.locale` |
| Resize the iframe | `ui/notify-intrinsic-size` | `window.openai.notifyIntrinsicHeight(px)` |

The bridge is the **only** way out of the sandbox. Keep its surface small and audit-able.

---

# State Persistence Model

Three storage layers — each with different rules:

| Layer | Lives in | Use for | Don't store |
|---|---|---|---|
| **`structuredContent`** | Tool result, every render | Data the component renders (also seen by the model) | Secrets, PII the model shouldn't see |
| **`widgetState`** | Host cache, this turn + future renders | UI state (filters, expanded rows, draft input) | Anything authoritative |
| **Server-side store** | Your DB, behind auth | Anything the user/tenant owns | Anything that fits in `widgetState` |

> A component crash should be a **re-render**, not data loss. Re-fetch authoritative data via `callTool`.

---

# Worked Example: Approve-Refund Card

User: *"Issue a refund for order 7821."*

1. Model calls `prepare_refund(order_id=7821)` (read-only).
2. The tool's **descriptor** declares `_meta.ui.resourceUri = ui://component/refund-card.html`. Its **result** returns `structuredContent` (amount, customer, reason, last 3 refunds).
3. Host renders the card inline using the descriptor's UI resource, hydrated with the result's `structuredContent` — amount, customer, **warning** if recent refunds exist, and three buttons: **Approve** (destructive), **Modify**, **Cancel**.
4. User clicks Approve → component calls `callTool("execute_refund", { idempotency_key })`.
5. Tool runs, returns the receipt; component swaps to a success state.
6. Component calls `sendFollowUpMessage({ prompt: "Refund issued. Anything else?" })` to return control to chat.

**Why this beats plain tools:** confirmation, context, and one-click action — all auditable on the server.

---

# Worked Example: Flight Comparison Widget

User: *"Find me Chicago → SFO next Friday, return Sunday."*

- `search_flights` returns **18 options** as `structuredContent`.
- Host renders a sortable, filterable table widget (price, stops, departure).
- The user filters to "nonstop, before 9 AM" — **entirely client-side**: no extra tool calls, no extra tokens.
- They click "Book" → `callTool("hold_flight", { offer_id })` → confirmation chip.

**The trade-off you just made:**

- ✅ Zero extra tokens for filtering — fast and cheap.
- ✅ Better UX than 18 chat bubbles.
- ❌ Hosts that don't render MCP Apps see only the JSON — but the model can still summarize it, so the chat answer still works.

---

# Theming & Accessibility

Widgets render **inside someone else's UI**. Behave accordingly.

**Theming**

- Read `theme` from the bridge — `light` / `dark` / `auto`.
- Inherit host CSS custom properties (`--mcp-bg`, `--mcp-fg`, `--mcp-accent`).
- Never hard-code black-on-white; you'll look broken in dark mode.

**Accessibility**

- Full keyboard navigation; `tabindex` on every interactive element.
- ARIA roles on tables, dialogs, buttons; ESC dismisses; never trap focus.
- Color contrast ≥ 4.5:1.

**Performance budget**

- < 50 KB JS gzip, < 100 KB total — components load on every render.
- No third-party trackers, no off-host fonts. Prefer vanilla JS or Preact.

---

# Designing MCP Apps Well

- **Pick the right surface.** Add UI when output (chart, map, dashboard) or input (form, picker, confirmation) is clunky as text.
- **Degrade gracefully.** Always return useful `structuredContent` too — non-Apps hosts still get a sensible answer.
- **Thin client.** No business logic in the iframe — call back to MCP tools for data and writes.
- **Mind the network boundary.** Outbound calls governed by CSP + declared domains.
- **Version your UI URIs.** Cache-bust on each release.

---

# MCP Apps vs. Plain Tools

| Question | Plain tool | MCP App |
|---|---|---|
| User has to *do* something? | Awkward | Natural |
| Model can chain the output? | Yes | Yes (via `structuredContent`) |
| Portable across all MCP hosts? | Yes | Only on hosts that render Apps |
| Right for charts / maps / forms? | No | Yes |

---

# Trade-offs to Be Honest About

- **Portability today is uneven** — host support is moving fast; check current docs.
- **You're now also a front-end engineer.** Components need design, accessibility, CSP, dep hygiene.
- **Auth & tenancy stay on the server.** Model and component are both *clients* — never trust either to enforce permissions.

> If your value is data the model reasons over → plain tool.
> If your value is something the user sees or interacts with → MCP App.

---

<!-- _class: lead -->

# Part 3: A2A — Agent-to-Agent

---

# Why A2A?

You run:
- A travel agent on LangChain
- An expense agent on Copilot Studio
- A calendar agent from a vendor

You want a fourth agent to **coordinate** them.

Without a protocol → 3 custom integrations. With **A2A** → each advertises an **Agent Card**; any A2A client can discover and delegate.

Introduced by **Google (Apr 2025)**, governed by the **Linux Foundation** since mid-2025.

---

# A2A Is Opaque About Internals

The calling agent does **not** see the called agent's:

- Prompts
- Model
- Tools
- Memory

It sees only the contract: **skills, inputs, outputs, lifecycle**.

This is what makes cross-vendor delegation safe.

---

# A2A Core Concepts

| Concept | Meaning |
|---|---|
| **Agent Card** | JSON at `/.well-known/agent-card.json`. Name, skills, endpoints, auth. The "menu". |
| **Skill** | Named capability — coarse-grained, often multi-turn. |
| **Task** | Unit of work. Lifecycle: `submitted → working → input-required → completed/failed/canceled`. Also: `auth-required`, `rejected`. |
| **Message / Part** | A turn; carries text, file, or structured data parts. |
| **Artifact** | Durable output of a task (PDF, patch, dataset). |
| **Push notification** | Webhook for async progress. |

---

# A2A Transport — Multiple Bindings

- **Transport-agnostic** by design: choose one binding
  - **JSON-RPC 2.0** over HTTP(S)
  - **gRPC** binding
  - **HTTP+JSON / REST** binding
- **SSE** layered for streaming responses
- **Webhooks** for push notifications on long tasks
- **Auth**: whatever HTTP supports — OAuth, API keys, mTLS — **declared in the Agent Card**.

> This lecture uses the JSON-RPC binding for examples.

---

# A2A Collaboration Lifecycle

1. **Discover** — fetch Agent Card.
2. **Authenticate** — per scheme in the card.
3. **Send task** — `message/send` or `message/stream`.
4. **Iterate** — agent may go `input-required`; respond.
5. **Receive artifacts** — durable outputs.
6. **Close** — `completed` / `failed` / `canceled`.

---

<!-- _class: lead -->

# Implementing an A2A Agent

---

# Server Side: Expose Your Agent

1. **Write the Agent Card.** Choose which skills to expose — not every internal capability.
2. **Pick modes.** Text only? Files? Structured JSON? Streaming?
3. **Implement endpoints** for your binding — JSON-RPC `message/send`, `message/stream`, `tasks/get`, `tasks/cancel`; REST `POST /message:send`, `GET /tasks/{id}`; or the gRPC equivalents. Use an SDK.
4. **Choose auth.** API keys (internal) or OAuth / JWT (cross-org).
5. **Push notifications** for long tasks.
6. **Serve the card** at `/.well-known/agent-card.json`.

---

# Client Side: Call Other Agents

1. **Registry of known agents** — list, catalog, or discovery service.
2. **Fetch & cache Agent Cards.** Refresh periodically.
3. **Treat remote agents as a tool type** in your planner — often surfaced as an MCP tool.
4. **Handle `input-required`** — bubble up or answer from context.
5. **Propagate user identity carefully** — OBO tokens when acting as the user.

---

# Design Decisions That Matter

- **Coarse vs. fine skills.** A2A skill = "plan a trip", not "look up an airport code".
- **Sync vs. async.** Long task? Streaming + push notifications from day one.
- **State boundary.** What lives in the remote agent vs. what the client passes every call.

---

<!-- _class: lead -->

# A2A Best Practices

---

# Agent Card Hygiene

- **Write skills for an LLM reader.** Like MCP tool descriptions, the card is documentation a delegating LLM reads.
- **Don't lie.** If you can't really do X, don't list X — real requests will be routed to you.
- **Version the card.** Bump on breaking changes; clients can pin.

---

# Safety and Trust

- **Authenticate every request** — never trust a caller's identity claim alone.
- **Re-authorize on the user's behalf** — check the *human* can do this, not just the calling agent.
- **End-to-end task correlation IDs** — cross-agent debugging is impossible without them.
- **Treat agent responses as untrusted input** — prompt-injection crosses agent boundaries.

---

# Operational Concerns

- **Per-skill quotas and rate limits.** A misbehaving caller can DDoS via task creation.
- **Cancellation must actually cancel.** Don't keep burning tokens.
- **Surface cost.** Return cost metadata in artifacts so callers can budget.

---

# A2A Use Cases

| Use case | Why A2A fits |
|---|---|
| Vendor-built specialist agents | Collaborate without sharing source. |
| Cross-team agents inside a company | Each team owns its stack. |
| Marketplaces of agents | Agent Card = marketplace listing. |
| Long-running, human-in-the-loop | Native lifecycle for `input-required` and async. |
| Multi-modal hand-offs | Pass image → vision agent → structured artifact. |

---

# A2A: Cost & Cross-Agent Observability

When agents call agents, **two budgets compound**: yours and theirs.

- Every delegated task may spin up **its own** agent loop with its own MCP tools.
- A 5-step plan that delegates twice can be **5–20× the cost** of a direct prompt.

**Surface cost in `task.metadata` (or an artifact's `metadata`) — not inside payload data**

```json
{
  "id": "task-9f3...",
  "status": { "state": "completed" },
  "metadata": {
    "traceId": "req-7c2...",
    "cost": { "model_tokens_in": 12450, "model_tokens_out": 980, "tool_calls": 7 }
  },
  "artifacts": [ { "artifactId": "...", "parts": [ ... ] } ]
}
```

**Cross-agent tracing**

- Generate a **correlation ID** on the outermost task; pass it as `task.metadata.traceId`.
- Every downstream A2A call and MCP call carries it forward.
- Use the spec's metadata fields (or a named extension URI) rather than ad-hoc top-level keys — interoperable tooling can then read them.
- Without this, debugging "why did this take 30 s and cost $0.40?" is impossible.

---

# MCP vs. A2A at a Glance

| Aspect | MCP | A2A |
|---|---|---|
| Connects | LLM app ↔ tools | Agent ↔ agent |
| Granularity | Fine: 1 tool = 1 function | Coarse: skills span turns |
| Caller | Model in a host | An agent client |
| State | Mostly stateless | Stateful tasks |
| Discovery | List APIs at session start | Agent Card at well-known URL |
| Transport | stdio or Streamable HTTP | HTTP with JSON-RPC, REST, or gRPC bindings |

---

# How They Stack

```
[ User ]
   │
[ Host application + LLM ]
   │  speaks MCP to tools
   ├──► [ MCP server: filesystem ]
   ├──► [ MCP server: postgres  ]
   └──► [ MCP server: "delegate to agent" ]
            │  speaks A2A
            ├──► [ Remote agent: travel ]
            └──► [ Remote agent: expenses ]
                    └── uses MCP internally
```

**MCP**: how an agent uses tools.
**A2A**: how an agent uses another agent.

---

<!-- _class: lead -->

# Putting It Together

---

# Which Protocol Do I Build?

Ask, in order:

1. Tool/data source for hosts you don't own? → **MCP server**.
2. Self-contained agent for other agents to call? → **A2A agent**.
3. Building the host? → **Consume both**.
4. One-shot internal feature for one app? → **Maybe neither** yet.

Use protocols when you need **portability, decoupling, or third-party reach**.

---

# Capstone Design Exercise

Sketch for your project:

1. One **MCP server** exposing your app's data + actions to an LLM (3–5 tools, 0–3 resources).
2. *(Optional)* One **A2A skill** other agents could delegate to you.
3. The **trust model**: who authenticates, what scopes, what is destructive.

Bring it to next class.

---

<!-- _class: lead -->

# Live Demo

DePaul Library — MCP + MCP App + A2A

---

# What the Demo Contains

`demo-library-mcp/` in the lectures repo — all three layers, one fake catalog.

- **MCP server** (stdio): `search_books`, `get_student_account`, `list_overdue`, `check_out_book` + 4 resources.
- **MCP App**: student dashboard at `ui://component/student-dashboard.html`, referenced by `_meta.ui.resourceUri`.
- **A2A agent**: Agent Card at `/.well-known/agent-card.json`; skill `build_reading_list` over JSON-RPC.
- Shared **fake data layer** — same domain, two interfaces.
- Smoke test + MCP Inspector launcher included.

---

# Connecting the Demo to Copilot

Drop this in `.vscode/mcp.json`, reload, switch Copilot Chat to **Agent** mode:

```json
{
  "servers": {
    "depaul-library": {
      "type": "stdio",
      "command": "node",
      "args": ["${workspaceFolder}/demo-library-mcp/mcp-server.js"]
    }
  }
}
```

Then try: *"What's on the featured shelf?"* · *"Who has overdue books?"* · *"Check out DDD for S-1003."*

---

# Key Takeaways

- LLM apps are **orchestrators** of tools and agents — not monoliths.
- **MCP** = LLM ↔ tools/data. Small set of well-defined primitives.
- **A2A** = agent ↔ agent. Coarse skills, explicit task lifecycle.
- The hard parts are **auth, safety, confirmation UX**.
- Treat tool descriptions and Agent Cards as **product surface**.
- **Pin the protocol version** — both specs evolved rapidly in 2024–2025.
- Use SDKs. Use the Inspector. Test before shipping.

---

# Further Reading

- **MCP** — `modelcontextprotocol.io`, official spec + SDKs.
- **MCP Inspector** — `github.com/modelcontextprotocol/inspector`.
- **A2A** — `a2a-protocol.org`, Linux Foundation A2A project.
- Anthropic / GitHub / OpenAI engineering blogs on host-side MCP.

---

<!-- _class: lead -->

# Questions?

### Reflection
*Pick one host (Claude Code / Copilot / ChatGPT) and one external system you actually use. If you had a week to build the MCP server, what would the first three tools be — and which would be destructive vs. read-only?*
