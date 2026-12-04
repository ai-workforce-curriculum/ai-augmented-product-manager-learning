# The Agent + Runtime Shape at the PM Level

> **Chapter 6 of 9 · Module 06: Agent Design — Autonomy, HITL, and Escalation**

The PM does not build the runtime. The PM has to know enough about the runtime to make trade-offs with engineering — which costs you are agreeing to, which risks you are quietly on the hook for, which decisions you are letting get made somewhere outside your spec. This chapter installs the vocabulary and the decision points. It does not teach you to design the orchestration code; that lives in the peer `applied-ai-engineer` and `agentic-ai-engineer` tracks.

## Motivation

The five-slot spec from Chapter 5 is a statement of intent. To implement it, engineering reaches for three runtime components: an **orchestration** layer that runs the agent's steps, a **model gateway** that fronts the model(s) the agent calls, and a **governed tool invocation** layer that mediates every tool the agent uses. Each of these has policy decisions baked into it that affect your product. You should know what they are.

Databricks's writing on agent and runtime architectures uses this three-component framing.<!-- needs-research: confirm the canonical Databricks engineering-blog post, title, author, URL, publication date for the multi-step orchestration + model gateway + governed tool invocation framing --> It is a useful shape because it factors the mechanism — most frameworks you will see your team adopt sit somewhere in this shape, regardless of which vendor name they are branded under.

## Component 1 — Multi-step orchestration

The orchestration layer is what drives the agent through its steps. **Plan, act, observe, decide what's next.** It is the loop. Most frameworks expose it as some combination of a planner (what to do next), a tool router (which tool to call to do it), and a state machine (what counts as done).

**What the PM must know to review engineering proposals:**

- **Sequential vs. concurrent steps.** Can the agent fan out two independent tool calls at once (parallel), or does it have to wait for each before starting the next (sequential)? Parallel is faster and more expensive; sequential is cheaper and slower. You usually care about the latency cost, not the implementation.
- **Retry and back-off behaviour.** When a tool call fails, what happens? Retry the same call? Re-plan the step? Escalate to a human? The spec's escalation path must line up with the orchestrator's retry behaviour — if the orchestrator retries silently three times, your audit trail will miss the failed attempts unless engineering wires them in.
- **Run-time budget caps.** Total tool calls per run, total elapsed seconds, total dollar cost. The budget is a policy choice the PM owns (this is the second canonical escalation trigger, Chapter 8). The enforcement is engineering's.
- **Partial-failure behaviour.** If step three of five fails, does the agent roll back the first two? Mark the run partial? Escalate with partial state? The spec's escalation path dictates the right answer; engineering implements it.
- **Statefulness.** Is each run independent, or does the agent carry context between runs for the same user? Stateful agents are more capable and much harder to audit; make the choice explicit, don't leave it to be implied by the framework default.

Your job is not to pick the orchestrator (LangGraph, Semantic Kernel, Bedrock Agents, Vercel AI SDK, OpenAI Assistants, Anthropic's agent patterns, Databricks Mosaic AI, a bespoke engineering build — the landscape shifts constantly). Your job is to tell engineering which of the five points above you need, and listen when they tell you the trade-offs the framework they prefer imposes on those needs.

## Component 2 — Model gateway

The model gateway sits between the agent and the model(s) it calls. Every request goes through it; everything the model returns comes back through it. It is where the production discipline lives.

**What the PM must know:**

- **Which models are available, and which the agent is allowed to use.** The spec names the model class (frontier, fine-tuned, small-and-fast); the gateway enforces which specific endpoint fires. Model-version pinning matters for audit-trail reconstruction — if the gateway silently upgrades you from one model version to the next, your eval set may stop matching reality (mod-002's silent-regression problem).
- **Rate limits and cost caps.** The gateway enforces both. Ask how the system behaves at the cap: does it queue, fail loud, fall back to a smaller model? A silent fallback to a smaller model is a quality regression the user sees; make sure your reviewer can tell it is happening.
- **Redaction and PII handling.** What does the gateway redact on the way out to the model? What does it log on the way back? Legal and security probably already have an opinion; if they don't, you are the one surfacing the question.
- **Caching.** Repeated inputs can be cached to save cost and latency. For some workflows this is free money; for some, cache hits across different users is a privacy violation. Ask.
- **Failure behaviour.** What does the gateway do when the model is down? Fail fast to the escalation path? Fall back to a different provider? Queue and retry? The spec's escalation path should name the behaviour you want; the gateway enforces it.

Three places you are likely to encounter the gateway: your cloud's native layer (AWS Bedrock, Vertex AI, Azure AI Foundry), your vendor's enterprise control plane (Anthropic Console, OpenAI Platform admin), and a home-grown thin layer the team wraps around either. Any of the three is fine; what matters is that the five points above have decided answers, not default answers.

## Component 3 — Governed tool invocation

Every tool the agent uses — a KB lookup, a refund API, a calendar write, a database read — flows through this layer. Its job is to enforce the agent's tool-access slot from Chapter 5 at run time.

**What the PM must know:**

- **The tool registry.** Which tools does this agent have access to right now? Who maintains the registry? When a new tool is added, what's the review process? The registry is the operational form of the tool-access slot in the spec. Drift between the spec's list and the registry's list is a silent scope-creep channel.
- **Read-only vs. mutating.** Every tool is one or the other. Mutating tools need stronger controls — approval gates, audit entries, idempotency, retry safety. Read-only tools need weaker controls but still log every call.
- **Human-approval gates.** Which mutating tools fire immediately (tier 1 or 3) and which require approval (tier 2) before firing? The gate is implemented at the tool-invocation layer, not at the agent. If the agent is running on an autonomy tier that doesn't match what the tool allows, the design is incoherent — fix the spec, not the runtime.
- **Rate limits per tool.** The agent's overall budget (orchestration) is one thing; per-tool rate limits are another. A refund API that limits to 10 calls per hour will become the dominant failure mode of a Tier-3 implementation stage; know it before you specify.
- **Audit log shape per tool.** What gets logged on every tool invocation? At a minimum: timestamp, caller (agent and run id), tool and parameters, result (or error), latency, cost. More for mutating tools (before/after state, idempotency key). Chapter 8's audit-trail design hinges on this logging being complete.

## Where this intersects with your spec

Each of the three runtime components maps to parts of the five-slot spec from Chapter 5:

| Runtime component | Spec slots it enforces | Spec slots it depends on |
|---|---|---|
| Multi-step orchestration | Tool access (sequencing), escalation path (retry/failure) | Job description (what counts as done), success measures (latency and cost) |
| Model gateway | Decision boundaries (which model, per policy) | Audit requirements (what gets logged), success measures (cost, model-version pinning) |
| Governed tool invocation | Tool access, decision boundaries (approval gates) | Escalation path (what fires when a tool is denied), audit requirements |

Trace each spec slot into the runtime components that will enforce it. If a slot doesn't trace cleanly into a runtime component, either the slot is under-specified or the runtime is being asked to do something it doesn't natively do — both are things to surface with engineering before build starts.

## The hand-off

Keep the boundary clean. The PM specifies the policy; the engineer implements the mechanism. Phrased for conversation:

- *"The agent must stop and escalate when it has called tools 15 times without converging."* — PM specifies the policy.
- *"The orchestrator should enforce the budget with a per-step counter, trigger a hand-off through the standard escalation channel, and persist the partial state to the review surface."* — Engineer owns the mechanism.

Trying to flip either side of this is where friction accumulates. PMs who prescribe the mechanism get told they don't understand the framework (and are usually right). Engineers who improvise the policy ship agents whose behaviour nobody signed off on. The division from Chapter 1 is not a rule of etiquette; it is the division that keeps the system reviewable.

Deeper implementation — the orchestration code, the tool-router internals, the model-gateway design — lives in the peer tracks: `applied-ai-engineer` for serving, retrieval, and gateway work, and `agentic-ai-engineer` for the orchestration frameworks, planner design, and tool-registry maintenance.<!-- needs-research: confirm the public URLs for the applied-ai-engineer and agentic-ai-engineer sibling curricula once they are published -->

## Summary

- Three runtime components: **multi-step orchestration**, **model gateway**, **governed tool invocation**.
- For each, the PM needs five decision points' worth of literacy — not implementation knowledge.
- Each runtime component enforces specific slots of the five-slot spec; the trace from spec to runtime should be legible in both directions.
- Hand-off discipline: PM specifies the policy, engineer implements the mechanism. Deeper framework work lives in the `applied-ai-engineer` and `agentic-ai-engineer` peer tracks.

Next: [Chapter 7 — The Human Review Surface as a Product](07-the-human-review-surface-as-a-product.md).
