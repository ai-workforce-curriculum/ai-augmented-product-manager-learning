# Tool Calling, Agents, and MCP

> **Chapter 7 of 10 · Module 07: LLM Technical Fluency for PMs**

Everything so far in this module has treated the model as a generator — text in, text out. This chapter covers the stack on top of that primitive that lets the model **take actions in the world**: call a function, hit an API, read a file, update a record. The three terms you will hear in every system-design review — **tool calling**, **agents**, **MCP** — are three layers of the same concept at different levels of abstraction.

A PM who can place a feature on this stack can hand off a clean brief. A PM who cannot either over-specs (brief an agent for a feature that is one tool call) or under-specs (brief "an agent" with no tool list and watches the engineer invent one).

## Motivation

Mod-006 ([agent design](../mod-006-agent-design-autonomy-hitl-escalation/README.md)) tells you how to spec autonomy tiers, escalation, and human review for an agent. This chapter is the layer underneath: what the agent *physically is* as a system component, and what the five product-relevant pieces are. If you've already done mod-006, this is the technical anatomy; if you haven't, this is the setup for it.

## The three layers, from bottom to top

### Layer 1 — Tool calling

**Tool calling** (also called **function calling**) is a feature of the LLM API that lets the model, instead of returning text, return a **structured invocation** of a function the application has declared.

The application declares, at the start of a call, a list of tools:

```
tools = [
  {
    "name": "get_weather",
    "description": "Return the current weather for a city.",
    "input_schema": {
      "type": "object",
      "properties": {
        "city": {"type": "string", "description": "City name"}
      },
      "required": ["city"]
    }
  }
]
```

The model, given a user prompt like *"what's the weather in Lisbon?"*, can respond with either a normal text message or a tool call:

```
{"tool_use": {"name": "get_weather", "input": {"city": "Lisbon"}}}
```

The application then runs the function, gets a result (`{"temperature_c": 17, "condition": "sunny"}`), and sends the result back to the model as a new message. The model incorporates the result into its next generation and replies to the user.

Three product-relevant facts:

1. **The model decides when to call the tool.** It reads the description and the input schema and infers from the user's request. This is why the tool description and the input schema's parameter descriptions are *prompt engineering surface* — they are instructions to the model about when to use the tool.
2. **The tool list is a capability contract.** The brief's slot 3 ([mod-003 Chapter 2](../mod-003-prds-and-briefs-as-agent-context/02-the-five-slots-of-an-agent-ready-brief.md), [mod-006 Chapter 5](../mod-006-agent-design-autonomy-hitl-escalation/05-the-five-slot-agent-spec.md)) is literally the tool list.
3. **Tool calling is just a structured output format.** Underneath, it's the model emitting structured JSON. Which means it inherits the reliability characteristics of structured outputs — much more reliable than "ask the model nicely to produce JSON in free text," but still fallible on edge cases. Evals cover the gap.

All current frontier providers — Anthropic, OpenAI, Google — support tool / function calling with roughly compatible JSON-Schema semantics. Field names and envelope shapes differ (Anthropic uses `tools` with `tool_use` / `tool_result` blocks and an `input_schema`; OpenAI uses `tools` with `tool_calls` and a `parameters` schema; Google Gemini uses `tools` with `functionCall` / `functionResponse` parts), but a tool declared for one provider is straightforward to port to another.

### Layer 2 — Agents

An **agent** is an application that chains tool calls across multiple turns toward a goal. The loop:

```
1. Give the model a goal and a tool list.
2. Model emits a tool call.
3. Application executes the tool, returns the result.
4. Model emits another tool call (or finishes).
5. Repeat until the model decides it's done, or a stop condition fires.
```

That's it. An agent is not a new kind of model; it is a **loop pattern** around a model that supports tool calling. A crowded set of agent frameworks — LangChain / LangGraph, LlamaIndex Workflows, CrewAI, Microsoft Agent Framework (the successor to AutoGen, which entered maintenance mode in late 2025), the Vercel AI SDK, OpenAI's Agents SDK, and the provider SDKs' own agentic primitives — are different ways of writing that loop with varying degrees of built-in machinery (planning primitives, state management, multi-agent orchestration, observability). The lineup shifts every few months.

Three product-relevant facts:

1. **Context grows every turn.** Each `(tool call, tool result)` pair accumulates in the model's input on the next turn. A 20-step agent can exhaust a 128k context window if the tool results are large. This is the main reason agents on big windows outperform agents on small windows.
2. **Latency grows every turn.** An agent that takes 10 steps to answer a question has 10× the latency of a single-turn call. Streaming helps the perceived latency for the final response but not the overall wall clock.
3. **Cost grows every turn.** Each step is a full generation call with a growing prompt. A 20-step agent can be an order of magnitude more expensive than a single-shot generation.

Agent *design* — autonomy tiers, escalation, review surface — is [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md). This chapter is just about the runtime shape.

### Layer 3 — MCP (Model Context Protocol)

**MCP** is a protocol — an open standard — for how an AI application discovers and connects to tools, resources, and prompt templates provided by external servers. Anthropic [announced MCP on 25 November 2024](https://www.anthropic.com/news/model-context-protocol) and the specification is maintained at [modelcontextprotocol.io](https://modelcontextprotocol.io); stewardship of the protocol moved to the Linux Foundation in late 2025.

Before MCP, every agent framework defined tools differently. Each team wrote its own wrappers around GitHub, Slack, Postgres, Linear, the filesystem. MCP standardises the surface. An **MCP server** exposes a set of tools (and optionally resources and prompts); an **MCP client** — an agent application, an IDE, a chat UI — can connect to any MCP server and discover what it offers, with standardised schemas.

Three product-relevant facts:

1. **MCP lowers the cost of adding or removing a tool.** Before, adding "the agent can also search Linear" was bespoke integration work. With MCP, if someone has already published a Linear MCP server, it's a configuration change. Which means the roadmap conversation shifts from "which tools can we afford to build?" to "which of the available tools should we deliberately include or exclude?"
2. **The MCP tool list is the capability contract.** This is the same observation as under tool calling — the agent's capabilities are the configured MCP servers' exposed tools. The spec's slot 3 points at MCP tool names; the engineering layer configures which MCP servers the runtime connects to. See [mod-003 Chapter 8](../mod-003-prds-and-briefs-as-agent-context/08-mcp-and-the-context-interface.md) for the briefing-side treatment.
3. **MCP is not a security boundary by itself.** Giving the agent access to an MCP server that exposes a dangerous tool is dangerous. The brief says *"the agent must not call `account.suspend`,"* and the engineering layer enforces that — typically by not configuring the server, by using credentials that can't call the tool, or by a runtime-level deny-list. The brief's deny-list and the runtime configuration should match.

MCP is the dominant tool-exposure standard at the time of writing: OpenAI adopted it across its API and ChatGPT surface in 2025, Google shipped it in the Gemini API and Vertex AI in 2026, and governance of the protocol now sits with the Linux Foundation. Alternatives and predecessors — provider-native function calling (Anthropic's native tool use, OpenAI's native functions, Google's), OpenAPI-based tool registries, bespoke JSON schemas — still exist and get used.

## The PM-relevant mental model

The agent architect's diagram usually has these pieces. The vocabulary to use:

| Diagram box | What it is | Who owns it |
|---|---|---|
| **LLM API** | The generation call ([Chapter 2](02-the-llm-api-as-the-core-primitive.md)). | Provider / engineering. |
| **Tool / function call** | A structured invocation the model emits. | PM names which; engineer implements. |
| **Agent loop** | The application-level loop that executes tools and re-prompts. | Engineering. |
| **MCP server** | An external process exposing tools / resources to any MCP client. | Engineering (and the PM names which servers to connect to). |
| **Tool list / deny-list** | The product contract: capabilities in / out. | **PM**. |
| **Autonomy tier / escalation** | How much the agent is allowed to act without a human. | **PM** (see [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md)). |

A PM who can read this table off the architect's diagram has the fluency the module is building.

## When you don't need an agent

The default reflex for many engineers is "wrap it in an agent." The default reflex for a PM should be *"do we actually need one?"* — because agents are more expensive, slower, harder to evaluate, and harder to audit than deterministic workflows. [Mod-006 Chapter 3](../mod-006-agent-design-autonomy-hitl-escalation/03-deterministic-workflows-vs-agentic-approaches.md) covers the heuristic.

Short version: **if you can draw the control flow as a flowchart, write the flowchart as code and call the model at each step. If the sequence of steps is itself a decision the model has to make, you probably need an agent.**

## The three agent-era costs to name in reviews

When reviewing an agent design doc, three sentences the PM should be able to ask:

1. **"What's the expected step count, and what's the context budget per step?"** This is the shape of the latency and cost model. A 3-step agent on a 10k-token context is cheap. A 30-step agent on 100k-tokens-per-step is not.
2. **"What happens when a tool call fails or returns something unexpected?"** This is the most common agent failure mode. The brief must specify the retry policy, the escalation path, and the default when the tool is unavailable.
3. **"Which tools in the MCP server list are we *excluding*, and what's the enforcement?"** This is the security and scope conversation — the deny-list is the PM's job, the enforcement is the engineer's.

These questions are a subset of the three trade-off questions in [Chapter 9](09-the-three-trade-off-questions.md), specialised for agent-shaped features.

## What this chapter does not cover

- **Writing an MCP server.** Transport, auth, schemas, lifecycle. [`applied-ai-engineer`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning), whose tool-calling-and-orchestration modules cover MCP server implementation.
- **Agent-framework selection.** LangChain vs. CrewAI vs. Autogen vs. OpenAI's Agents SDK vs. rolling-your-own. Engineering decision; the right answer changes quarterly.
- **Multi-agent orchestration.** Agents that spawn sub-agents. Early-stage pattern; mod-006 covers the product framing, implementation lives in [`agentic-ai-engineer`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning), whose scope explicitly includes multi-agent orchestration.
- **Prompt injection via tools.** A tool that returns attacker-controlled content can inject prompt instructions into the agent's next generation. [Mod-009](../mod-009-responsible-ai-at-product-scope/README.md) covers the product-level response; the technical defences live in `applied-ai-engineer`.

## Summary

- **Tool calling** is an LLM-API feature: the model returns a structured function invocation instead of (or alongside) text. The tool list is a capability contract with per-tool description and input schema.
- **An agent** is an application-level loop that chains tool calls across many turns toward a goal. It inherits linear growth in context, latency, and cost per step.
- **MCP** is an open protocol (Anthropic, Nov 2024) for exposing tools, resources, and prompt templates to any AI client. It lowers the cost of adding or removing a tool; it is not a security boundary by itself.
- The PM owns the tool list, the deny-list, and the autonomy spec. The engineer owns the loop, the servers, the auth, and the runtime.
- The three cost-review questions for any agent design: *expected step count × context per step*, *what happens on tool failure*, *which tools are excluded and how is that enforced*.

Next: [Chapter 8 — Safety-Relevant Capabilities](08-safety-relevant-capabilities.md).
