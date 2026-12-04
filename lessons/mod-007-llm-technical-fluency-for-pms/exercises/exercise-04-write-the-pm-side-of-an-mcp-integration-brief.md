# Exercise 04: Write the PM Side of an MCP Integration Brief

**Module:** [Module 07: LLM Technical Fluency for PMs](../README.md) · **Time:** ~2 hours · **Output:** slot 3 of a five-slot agent brief, against a real MCP server's tool surface

## Problem statement

[Chapter 7](../07-tool-calling-agents-and-mcp.md) covers tool calling and MCP as capabilities a PM reasons about; [mod-003 Chapter 8](../../mod-003-prds-and-briefs-as-agent-context/08-mcp-and-the-context-interface.md) covers the briefing-side treatment; [mod-006 Chapter 5](../../mod-006-agent-design-autonomy-hitl-escalation/05-the-five-slot-agent-spec.md) covers the five-slot agent spec the brief sits inside. This exercise is where those three threads hit the page. Pick a real MCP server, read its actual tool surface, and write **slot 3** — tool access — of a five-slot brief against it.

This is the shipping-adjacent artefact. Done well, slot 3 is handed to the engineer and the engineer can configure the agent runtime. Done badly, slot 3 is *"the agent can use CRM tools"* and the agent ships with twelve tools nobody authorised.

## Prerequisites

- You have read Chapters [1](../01-why-pms-need-llm-technical-fluency.md), [7](../07-tool-calling-agents-and-mcp.md), and [8](../08-safety-relevant-capabilities.md). For the brief shape, [mod-003 Chapter 8 (MCP and the context interface)](../../mod-003-prds-and-briefs-as-agent-context/08-mcp-and-the-context-interface.md) and [mod-006 Chapter 5 (the five-slot agent spec)](../../mod-006-agent-design-autonomy-hitl-escalation/05-the-five-slot-agent-spec.md).
- You have picked **a real MCP server** with a documented tool surface. Options:
  - The official reference servers maintained by the MCP project at [modelcontextprotocol.io](https://modelcontextprotocol.io) — filesystem, Git, Fetch, Postgres, SQLite, Puppeteer, memory, time, etc.<!-- needs-research: confirm which reference servers are currently available in the official MCP servers repo and their canonical names -->
  - A vendor-published MCP server — GitHub, Linear, Slack, Notion, Figma, Sentry all have (or have had) MCP servers shipped by vendors or the community.<!-- needs-research: confirm current vendor-published MCP servers and their canonical repos; the ecosystem has grown rapidly -->
  - A real server your team uses. If so, redact names appropriately.
- You have a feature in mind that an MCP-using agent would serve. If you don't, pick one of the shapes from [Exercise 02](exercise-02-pick-rag-vs-fine-tune-vs-long-context-for-three-features.md).

## Steps

1. **State the feature in one sentence.** Who uses it, what they get, what triggers the agent. "A support agent types a customer question into our console; the assistant looks up the customer in our CRM, reads their recent tickets, and drafts a response with the three most relevant prior resolutions."
2. **Enumerate the MCP server's tool surface.** Open the server's documentation or tool list and write down **every** tool it exposes, with the tool name and a one-sentence description. If the server exposes twelve tools, you have twelve rows. Don't filter yet.
3. **Decide which tools the agent needs.** For each tool, mark it as:
   - **Allow.** The agent may call this tool for this feature.
   - **Deny.** The agent must not call this tool.
   - **Allow with constraints.** The agent may call this tool only under specific conditions (specific input values, specific user permissions).
4. **Write slot 3.** The product-layer brief. Follow the shape from [mod-003 Chapter 8](../../mod-003-prds-and-briefs-as-agent-context/08-mcp-and-the-context-interface.md):
   - A short statement of the agent's job as it relates to this tool surface.
   - A table: `MCP server | Tool | Use | Constraints (if any)` for every allowed tool.
   - A **deny-list** section: *"The agent MUST NOT …"* enumerating the specific tools and conditions. Include denies on tools that look allow-able but aren't for *this* feature.
   - A **failure-path** section: what the agent should do if a tool call fails or returns an unexpected shape.
5. **Attach the autonomy and escalation note.** Cross-reference [mod-006 Chapter 5](../../mod-006-agent-design-autonomy-hitl-escalation/05-the-five-slot-agent-spec.md): for each tool that writes or changes state (as opposed to read-only), note the autonomy tier default and the escalation condition. You are not writing slot 4 (decision boundaries) or slot 5 (escalation path) in full — just the pointers each write-capable tool triggers.
6. **Pressure-test with the safety questions.** For each allowed tool, ask the [Chapter 8](../08-safety-relevant-capabilities.md) question that applies:
   - Tool is read-only: *"What does the agent see that it shouldn't?"*
   - Tool writes: *"What's the blast radius of a misbehaving call?"*
   - Tool executes code: *"What's in the sandbox and what can it touch?"*
   - Tool drives a UI: *"Which app, which credentials, which reviewable boundary?"*

   Include a one-line answer next to each allow row. If the answer is "unsafe for this feature at this autonomy tier," move the tool to the deny list.

## Starter guidance

- **The deny-list is doing the work.** [Chapter 7](../07-tool-calling-agents-and-mcp.md) and [mod-003 Chapter 8](../../mod-003-prds-and-briefs-as-agent-context/08-mcp-and-the-context-interface.md) are both explicit: *"the brief's deny-list is doing more work than it used to"* because MCP exposes the full surface. The exercise is about writing deny lines that would otherwise have been implicit allows.
- **The tool description is a prompt.** The model reads it. If the MCP tool description is vague ("*gets information about the user*"), that's a hint the engineer may need to constrain or re-describe for your use case. Flag it; don't rewrite the server's docs yourself.
- **Ownership stays clean.** You are writing the *product* layer. You are not writing JSON Schema, auth configuration, or transport settings — those are engineering. If you catch yourself specifying HTTP headers, you've drifted scope.
- **Stay specific to the feature.** Slot 3 is written against one feature at a time. The same MCP server might get slot 3 written differently for a different feature on the same team. That's correct — the deny-list is per-feature, not per-server.
- **"The agent must not call …" is a sentence.** Write it as a sentence, not a shrug. "The agent MUST NOT call `account.suspend`" is enforceable; "the agent should be careful about suspending accounts" is not.
- **Name the user-permission dependency.** If the agent operates on the user's behalf, the tool's authority should inherit from the user — the agent cannot read records the user couldn't. Say so.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **A specific, real MCP server named.** Not a hypothetical; a server with a documented tool surface you can link or cite.
- **A full tool enumeration.** Every tool the server exposes is in your working list, allow/deny marked. The deny list is not empty (or if it is, you've documented why every tool is legitimately in scope for this feature).
- **A slot-3 draft that stands on its own.** The feature statement, the allowed-tools table, the deny-list, and the failure path are all on one page and readable without context. An engineer could act on it.
- **An autonomy-tier note on every write-capable tool.** Not a full slot 4, but the tier default and escalation condition are flagged per tool.
- **Safety questions answered per allow row.** The relevant question from [Chapter 8](../08-safety-relevant-capabilities.md) has a one-line answer per allowed tool. If any answer is "unsafe," the tool has been moved to deny.
- **Clean scope.** The brief does not drift into engineering territory (no schemas, no HTTP, no auth config).

## Stretch goals

- **Pair with a real engineer.** The acid test is handing slot 3 to the engineer who would implement it and asking them where the allow/deny would be ambiguous in the runtime config. Where the engineer asks follow-up questions, your spec had gaps.
- **Write the full five-slot brief.** Add slot 1 (job description), slot 2 (context inputs), slot 4 (decision boundaries), and slot 5 (escalation path) using the frames from [mod-006 Chapter 5](../../mod-006-agent-design-autonomy-hitl-escalation/05-the-five-slot-agent-spec.md). You now have a ship-ready agent brief.
- **Compare two MCP servers for the same feature.** If your feature could be served by two overlapping MCP servers (e.g., "search tickets" might be exposed by both a Linear MCP and a Jira MCP), write slot 3 twice and compare. The divergence tells you about product-vs-engineering coupling.
- **Red-team the deny-list.** Ask a peer (or a model) to find a sentence in your allow list that would, under a specific user prompt, permit something the deny list was meant to prevent. Add a new deny line to close it.

## Keep it

Save the slot-3 draft. It's the deliverable artefact of this module — the one piece of concrete, shipping-adjacent work that proves the vocabulary turned into a brief. The next feature's brief reuses the shape.

This is the last exercise in mod-007. Next: **[mod-008 — AI-Assisted Discovery and Research Synthesis](../../mod-008-ai-assisted-discovery-and-research-synthesis/README.md).**
