# MCP and the Context Interface

> **Chapter 8 of 8 · Module 03: PRDs and Briefs as Agent Context**

The previous seven chapters covered the brief as an *artefact* — what it contains, how to write it, how it iterates. This chapter is the one place in the module where we talk about how the brief *reaches the agent at runtime*. Specifically: the Model Context Protocol (MCP), the open standard Anthropic released in late 2024 for connecting AI assistants to the tools and data they need, and why a PM should know its shape.

The chapter is deliberately short. The implementation details of MCP servers, tool schemas, authentication, and transport are an engineering concern and live in the `applied-ai-engineer` track. The *product* concern is: what does MCP make visible to you as the brief author, and what does the brief now have to say?

## Motivation

For most of the previous chapters, "tool access" (slot 3) has been treated as a list the brief declares. In practice, that list has to match something real: the specific set of tools the agent's runtime actually exposes, with their input schemas, their rate limits, their authentication story, and their failure modes.

Before MCP, that binding happened in bespoke ways — each agent framework defined tools differently, and the brief's tool list was a hopeful description of what engineering would implement. MCP standardises the surface. Which means two things for the PM writing the brief:

1. You can now *reference* tools by their MCP-exposed names and schemas; the brief's slot 3 can point at a concrete, machine-readable description.
2. The cost of adding or restricting a tool has gone down, which means your tool-access decisions matter more — they are no longer "which capability will we be able to build by Q3," they are "which already-available capability do we want the agent to have access to today."

## What MCP is, in one paragraph

The **Model Context Protocol** is an open standard, originally published by Anthropic in November 2024, for how an AI assistant connects to external context — tools (callable functions), resources (readable data), and prompts (reusable prompt templates). An MCP **server** exposes one or more of these; an MCP **client** (an AI assistant, an IDE, an agent runtime) can connect to any server and discover what it offers, with standardised schemas. The protocol is maintained at [modelcontextprotocol.io](https://modelcontextprotocol.io) and has a growing ecosystem of servers (filesystem, GitHub, Postgres, Slack, Linear, etc.) that any MCP-capable client can use. Read the spec there for the authoritative description.

## The PM-relevant shape

For the brief author, the useful mental model of MCP is three concepts:

| MCP concept | What it is | Where it shows up in the brief |
|---|---|---|
| **Tool** | A callable function the agent can invoke, with a typed input schema and a description. | Slot 3 (tool access) — the brief names which tools the agent may call. |
| **Resource** | A readable piece of data (a file, a database row, an API response). The agent can read it; the server controls access. | Slot 1 and slot 3 — the brief names what data the agent is expected to use, and which data sources are in scope. |
| **Prompt** | A reusable prompt template exposed by a server, often parameterised. | Rarely referenced by name in the brief; more an implementation detail. |

Of the three, **tools** are the one a PM writes about every day. A brief's slot 3 is essentially a specification of which tools (by name, by MCP server) the agent is allowed to invoke. When the brief says *"can call `crm.user_lookup(email)` and `billing.subscription_get(sub_id)`,"* those names resolve — at runtime — to specific tools exposed by specific MCP servers. The MCP schema tells the agent exactly how to call them; the brief tells the agent *which* to call, *when*, and under what boundaries.

## What this means for slot 3

With MCP in the picture, slot 3 (tool access) splits into two layers:

- **The product layer** (what the PM writes). The brief names the tools by their MCP tool name, describes the use, and names the explicit deny-list. This is the product decision: which capabilities does the agent exercise in service of this feature?
- **The engineering layer** (what the implementer configures). The agent runtime is configured to connect to exactly the MCP servers that expose the allowed tools; the deny-list is enforced at the runtime level, not the model level. This is what [applied-ai-engineer](../../../applied-ai-engineer-learning/README.md) covers in depth — the server implementation, the tool schemas, the auth, the transport, the rate-limit handling.

A clean way to write slot 3 in the MCP era:

> *Tool access.*
>
> The agent may call the following MCP tools:
>
> | Server | Tool | Use |
> |---|---|---|
> | `crm-mcp` | `user_lookup(email)` | Resolve the customer record from email. |
> | `crm-mcp` | `note_create(customer_id, body)` | Write an audit note. |
> | `billing-mcp` | `subscription_get(subscription_id)` | Fetch the active subscription. |
> | `email-mcp` | `send(to, template_id, params)` | Send from `billing@`; template IDs are restricted to those in Appendix A. |
>
> The agent MUST NOT connect to or call:
> - The `postgres-mcp` server (direct database access).
> - Any `slack-mcp` tool targeting channels other than `#dunning-bot-audit`.
> - The `email-mcp` server's `send` tool with template IDs not in Appendix A.

The brief does not need to describe *how* the deny-list is enforced. That is the engineering layer's job (typically: the agent runtime is simply not configured to connect to the denied servers, or the configured servers' credentials are scoped to a read-only or limited role). The brief's job is to say clearly what should be in and out; the enforcement is downstream.

## Why the PM has to care

The hand-off to `applied-ai-engineer` is clean: *you say which tools, they say how*. But the PM does need to understand three things MCP changes:

1. **Tool availability is cheap now.** Before MCP, giving an agent a new capability meant writing a bespoke integration; the long cycle time was often a reason to keep tool lists narrow. With MCP, there is an ecosystem of servers to connect to, and the marginal cost of adding "the agent can also search Linear" has dropped. Which means the brief's deny-list is doing more work than it used to — the question is not "which tools can we afford to build" but "which available tools should we deliberately exclude."
2. **Tool definitions are discoverable.** An MCP server tells the client what tools it exposes, with their schemas, at connection time. This is good — the agent will have an accurate description of each tool's interface — but it means the model may see tools the brief did not list. If slot 3 of your brief says "the agent may call `crm.user_lookup`" but the `crm-mcp` server exposes twelve tools, the agent sees all twelve. The brief's enforcement job is to say "only these," not just "at least these."
3. **The model-level deny is not a security boundary.** Telling the model "do not call `account.suspend`" in the brief is a *first* line of defence, not the only one. The engineering layer must also configure the agent runtime so that the `account.suspend` tool is either not exposed by any connected MCP server, or is exposed but scoped to credentials the agent does not have. The brief's deny-list and the runtime configuration should match; if they diverge, the runtime wins and the brief is misleading.

Those three points are the extent of the PM-relevant depth on MCP. Everything else — writing MCP servers, defining tool schemas in JSON Schema, handling auth with OAuth or API keys, choosing transports — is engineering work.

## What this module does not cover

The deep MCP material is explicitly deferred:

- **How to build an MCP server.** Transport (stdio, HTTP, SSE), lifecycle (initialisation, shutdown), authentication (OAuth, API tokens, local credentials), and tool/resource/prompt implementation are in [`applied-ai-engineer`](../../../applied-ai-engineer-learning/README.md).
- **Writing tool schemas.** JSON Schema shape, parameter descriptions as instructions to the model, return-value structure — same track.
- **Choosing MCP vs. alternatives.** Whether to use MCP, a vendor's native function-calling API (OpenAI functions, Anthropic tool use), or a bespoke tool-registry format is an engineering decision; the product decision is the same regardless.
- **Prompt-injection and tool-abuse risk management.** [mod-009 (Responsible AI at Product Scope)](../mod-009-responsible-ai-at-product-scope/README.md) covers the product-level framing; the technical mitigations are in `applied-ai-engineer`.

Point your engineering counterpart at the `applied-ai-engineer` track; keep your focus on the brief.

## Summary

- MCP is the emerging standard interface between AI assistants and the tools / data they call. It matters to the brief author because slot 3 (tool access) now points at concrete, named, typed tools.
- The PM-relevant mental model is three concepts: **tools** (what the agent can invoke), **resources** (what it can read), **prompts** (reusable templates — rarely the brief's concern).
- Slot 3 in the MCP era is a two-layer specification: the brief names which tools by MCP name and sets the deny-list; the engineering layer enforces the deny-list at runtime.
- The deep technical material — server implementation, schemas, transports, auth — is explicitly in [`applied-ai-engineer`](../../../applied-ai-engineer-learning/README.md). The brief-authoring job stops at *which tools, which deny-list, which escalation on failure.*

The module ends here. The exercises are where you apply the eight chapters to real briefs — the [legacy-PRD rewrite](exercises/exercise-01-rewrite-a-legacy-prd-for-an-agent-executor.md), the [five-slot draft](exercises/exercise-02-draft-the-five-slot-brief-for-one-feature.md), the [acceptance-criteria rewrites](exercises/exercise-03-author-acceptance-criteria-with-worked-examples.md), and the [brief → prototype → brief loop](exercises/exercise-04-ship-the-brief-prototype-brief-iteration-twice.md) — before you continue to [mod-004: Prototyping with AI as a PM](../mod-004-prototyping-with-ai-as-a-pm/README.md).
