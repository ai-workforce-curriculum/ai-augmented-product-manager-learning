# Safety-Relevant Capabilities: Tool Use, Code Execution, Computer Use, Long-Horizon Planning

> **Chapter 8 of 10 · Module 07: LLM Technical Fluency for PMs**

Four capabilities on current frontier models — **tool use**, **code execution**, **computer use**, **long-horizon planning** — each *enable* a step-change in what a product can do, and each *expose* a step-change in what can go wrong. This chapter names what each one is, what product it unlocks, and what risk surface it introduces. It does not try to be a safety curriculum; that is [mod-009](../mod-009-responsible-ai-at-product-scope/README.md). It is the product-level literacy for the four nouns most likely to show up in a design review next to the phrase *"wait, should we be worried about this?"*

## Motivation

In a system-design review the engineer draws a diagram that includes "the agent can execute Python" or "the agent drives a browser," and the question in the room is some version of *"is that a big deal?"* The right answer is not a shrug or a reflexive no. It depends on which of these four capabilities is involved, what it enables for the user, and what it can do if it misbehaves. A PM who can name the trade-off has a seat in that conversation.

## Capability 1 — Tool use

**What it is.** The LLM-API feature from [Chapter 7](07-tool-calling-agents-and-mcp.md): the model emits structured calls to functions the application has declared. The functions can be anything — a database query, an API call, a file read, an email send, an account action.

**What it enables.**

- Reading data outside the model's training set (current prices, your database, the user's account).
- Taking actions on the user's behalf (file a ticket, send an email, update a record).
- Long-horizon workflows through agent loops.

**What it exposes.**

- **Blast radius.** A tool that reads data has a small blast radius; a tool that *writes* has a much larger one; a tool that writes to a system shared with other users is larger still. The brief's deny-list and the runtime's scoped credentials are what contain the blast radius. See [mod-006 Chapter 8](../mod-006-agent-design-autonomy-hitl-escalation/08-agent-triggered-escalation-and-audit-trails.md).
- **Prompt injection.** A tool that returns content from an untrusted source (user-uploaded documents, web pages, email bodies) can inject instructions the model may follow. Mitigation is a defense-in-depth stack: scoped credentials, instruction isolation, dangerous-action confirmation, logging.<!-- needs-research: find a canonical primary reference on prompt injection in tool-using systems — Simon Willison's writing is practitioner-standard, academic references include Greshake et al.'s indirect prompt injection work -->
- **Confusion of authority.** A tool call that succeeds looks the same to downstream systems as a human action. The audit trail ([mod-006 Chapter 8](../mod-006-agent-design-autonomy-hitl-escalation/08-agent-triggered-escalation-and-audit-trails.md)) is the thing that distinguishes.

**PM question in review.** *"If the model misbehaves and calls every tool it can, what's the worst a single misbehaving run can do to a real system?"* If the honest answer is "nothing important, it's read-only," tool use is cheap. If the honest answer is "wipe a customer's data," you have a scoping conversation to have.

## Capability 2 — Code execution

**What it is.** The model is given access to a sandboxed interpreter — typically Python, sometimes a shell, sometimes JavaScript — where it can write and run code. Providers offer this as a hosted feature (Anthropic's code execution tool, OpenAI's Code Interpreter, Google's code-execution tool); applications can also implement their own.<!-- needs-research: confirm current names and availability of hosted code-execution capabilities across Anthropic, OpenAI, Google -->

**What it enables.**

- **Reliable arithmetic and data processing.** The model doesn't have to simulate arithmetic in natural language; it writes and runs the code. Enables dependable data-analysis, spreadsheet-style, and statistics features.
- **Chart generation.** Produce visualisations as part of the output.
- **File manipulation.** Transform data a user uploaded (CSV reshape, PDF extraction).
- **Multi-step computation.** Chain scripts across an agent loop.

**What it exposes.**

- **The sandbox is your only line of containment.** Code execution runs *real code*, which means the sandbox has to be hardened against both malicious user input and the model itself writing unintended code. Hosted providers run their sandboxes with no network access and ephemeral filesystems; self-hosted sandboxes have to match.
- **Data exfiltration.** If the code can call the network, it can exfiltrate whatever data the sandbox has access to — including the context window. "The code runs in the user's data" is a product decision with privacy implications.
- **Resource abuse.** A model-generated script that uses a lot of CPU or memory is a cost line item and a potential DOS vector.

**PM question in review.** *"What's in the sandbox, what's the sandbox allowed to touch, and what's the resource ceiling?"* These are engineering decisions; the PM's job is to make sure they are *decisions* rather than defaults.

## Capability 3 — Computer use

**What it is.** The model drives a computer — moves the cursor, clicks, types, reads screenshots — to operate applications the way a human would. Anthropic shipped computer use as a research preview capability in October 2024; OpenAI and other providers have shipped related capabilities under names like Operator, browser-use, and similar.<!-- needs-research: confirm Anthropic's October 2024 release and current status of computer use across providers; this is an actively evolving capability space -->

**What it enables.**

- **Operating apps without integrations.** If there is no API, the model drives the UI.
- **End-to-end workflows across many apps.** Fill a form on one site, copy the result into a second, email a summary from a third.
- **Automation of long-tail, API-less tasks** that have historically required human RPA.

**What it exposes.**

- **Everything the user can do, the model can also do.** Unlike a scoped tool, computer use is the full keyboard and mouse. The scoping discipline that works for tools (tight schemas, deny-list) does not apply — the surface is "anything on screen."
- **Mis-click cost.** A click in the wrong place can delete data, send messages, or make purchases.
- **Phishing and attention-hijacking.** The model is "reading" the screen, which means content on the screen — a crafted email, a popup — can prompt-inject it.
- **Hard to audit.** A sequence of clicks is harder to replay and inspect than a sequence of tool calls. The audit trail has to capture screenshots and action logs.

**PM question in review.** *"On which specific applications does the model drive, with which credentials, and what's the reviewable boundary?"* Computer use is the capability most likely to need a strict autonomy tier (AI acts / human audits, at least) in the design.

## Capability 4 — Long-horizon planning

**What it is.** The model does not just answer the current turn; it plans over many turns, sets sub-goals, and executes against them. Current frontier models with large context windows and strong agentic post-training can sustain plans across dozens of steps. "Reasoning model" families (Anthropic's extended thinking, OpenAI's o-series, Google's deep-think) push this capability further.<!-- needs-research: confirm current status of reasoning-model families and their relationship to long-horizon planning capability — this is adjacent to but distinct from pure agent-loop length -->

**What it enables.**

- **Multi-step research** (survey a topic, synthesise findings, write a report).
- **Software engineering tasks** that require decomposing a goal, trying multiple approaches, and recovering from failure.
- **Multi-session workflows** where state persists and the model resumes work across days.

**What it exposes.**

- **Drift.** The further out the plan runs, the more the model's early assumptions compound. By step 15, the agent may be working on a sub-goal that diverged from the user's intent in step 2 and never got checked.
- **Lost grounding.** Instruction forgetting ([Chapter 3](03-the-context-window-as-a-product-constraint.md#instruction-forgetting)) scales with horizon. A 30-step agent is further from the system prompt than a 3-step agent.
- **Autonomy creep.** Long-horizon features tend to be pitched at higher autonomy tiers ("just let the model work on it overnight"), and the per-step review surface that would catch drift gets removed because it's "annoying."
- **Containment is harder.** A short-horizon agent you can watch do its thing; a long-horizon agent needs an audit trail, mid-run checkpoints, and clear escalation triggers.

**PM question in review.** *"How many steps before a human sees the intermediate state, and what's the recovery path if the plan drifted?"* Long-horizon planning without a periodic human checkpoint and a drift-detection mechanism is usually under-designed.

## Mapping the four capabilities to autonomy and review

A quick mapping back to [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md):

| Capability | Default autonomy tier (starting point) | Review surface needs |
|---|---|---|
| Tool use (read-only) | AI decides / performs | Lightweight audit log. |
| Tool use (write, bounded) | AI acts / human audits | Per-action log; summary review. |
| Tool use (write, broad) | AI suggests / human approves | Pre-action approval; detailed log. |
| Code execution (sandboxed, no network) | AI decides / performs | Execution log; output inspection. |
| Code execution (network-enabled) | AI acts / human audits | Network-call log; data-flow review. |
| Computer use | AI acts / human audits (at least) | Screenshot + action log; frequent checkpoint. |
| Long-horizon planning | Depends on sub-steps' tiers | Mid-plan checkpoints; drift-detection triggers. |

These are *defaults to argue against*, not hard rules. The point is a PM in the review should know what the starting point is and be able to articulate why a feature should be more or less autonomous than the default.

## Hand-off boundaries

This chapter is product-level. Each capability has a deep safety practice:

- **Tool-use safety and prompt-injection defences.** [Mod-009 Chapter on technical risk](../mod-009-responsible-ai-at-product-scope/README.md) at the product-scope level; `applied-ai-engineer` at the implementation level.<!-- needs-research: confirm the mod-009 chapter layout once that module's content lands -->
- **Sandbox hardening for code execution.** `applied-ai-engineer`.
- **Computer-use containment.** An active research and product frontier; `applied-ai-engineer` and `agentic-ai-engineer`.
- **Long-horizon planning and alignment.** `ai-safety-researcher` — upstream of product-side mitigations.<!-- needs-research: confirm the `ai-safety-researcher` track exists in the AI Workforce curriculum -->

## Summary

- Four capabilities that change what a product can do and what can go wrong: **tool use**, **code execution**, **computer use**, **long-horizon planning**.
- Each has a one-sentence PM-in-review question: *what's the blast radius?* (tools), *what's in the sandbox?* (code), *what apps, what credentials, what boundary?* (computer use), *what's the human checkpoint cadence and drift-recovery path?* (long horizon).
- The autonomy-tier defaults ([mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md)) start higher for lower-blast-radius capabilities and lower for higher-blast-radius ones. These are arguable defaults, not hard rules.
- The deep safety practice for each capability is scoped to [mod-009](../mod-009-responsible-ai-at-product-scope/README.md) at the product level and `applied-ai-engineer` / `agentic-ai-engineer` / `ai-safety-researcher` at the implementation level.

Next: [Chapter 9 — The Three Trade-Off Questions for Any AI System-Design Doc](09-the-three-trade-off-questions.md).
