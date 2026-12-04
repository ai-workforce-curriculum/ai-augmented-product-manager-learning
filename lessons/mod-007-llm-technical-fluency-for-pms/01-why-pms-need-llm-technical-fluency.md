# Why PMs Need LLM Technical Fluency

> **Chapter 1 of 10 · Module 07: LLM Technical Fluency for PMs**

Your engineer walks you through a diagram. There's a box labeled "embeddings," an arrow to something called "the vector store," another path labeled "tool call," a dotted line marked "MCP," and a number — `128k` — floating next to the biggest box. You nod. Then she asks: *"OK, so should we go RAG, or just stuff it in context?"* and you realise you were nodding because you didn't want to slow the meeting down.

This module exists to make sure the next time she asks, you have a view — a cheap, product-grade view — and the three right trade-off questions to pressure-test her answer. You are not going to out-engineer her. You are going to be fluent enough that she stops waving her hands and names the trade-offs.

## Motivation

Two patterns in recent AI-PM hiring make the technical-fluency bar explicit:

> *"Deep familiarity with the current AI landscape—LLMs, AI agents, embedding models, RAGs, MCPs."*
> — Oxylabs, AI-PM job posting (post-07).<!-- needs-research: confirm the exact quoted wording and posting date -->

> *"Strong technical foundations in software systems, APIs, SDKs, and familiarity with agents, tool-calling, LLM applications, and RAG systems."*
> — Articul8, senior AI-PM posting (post-18).<!-- needs-research: confirm the exact quoted wording and posting date -->

Both bars read as a list of acronyms. What they mean, operationally, is: *we have been burned by PMs who nodded along and shipped specs that didn't survive first contact with the system diagram.* The hire bar is not "you can implement a vector store." It is "you can read a system-design doc for an AI feature, ask three good trade-off questions, and not have the architect humour you."

The gap you're closing in this module is specifically that one — between the vocabulary and the trade-offs it maps to.

## What this module is (and is not) about

This module installs a **product-level working vocabulary** for the modern LLM stack. Nine chapters cover: the LLM API as a primitive, the context window as a constraint, the prompt-engineering surface, embeddings, vector stores, retrieval-augmented generation, tool calling, agent frameworks, MCP, and the safety-relevant capabilities that sit under the big-ticket agent features (tool use, code execution, computer use, long-horizon planning).

What the module **is not**:

- A prompt-engineering course. The product-level prompt surface is in [Chapter 4](04-the-prompt-engineering-surface.md); deep prompt-pattern authoring is the `prompt-engineer` peer track's job.
- An engineering course. Writing an MCP server, choosing an embedding model, operating a vector store, sizing a serving tier, and picking a tokenizer are deferred to [`ai-assisted-software-engineer`](../../../ai-assisted-software-engineer-learning/README.md) and [`applied-ai-engineer`](../../../applied-ai-engineer-learning/README.md).
- An agent-design course. Specifying autonomy tiers, escalation, and human-review surfaces is [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md); this module is the layer underneath — the components you're specifying autonomy *over*.
- An evals course. Measuring whether the stack behaves is [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md); this module is the vocabulary for what you're measuring.

The right mental split: **this module tells you what the boxes on the architect's diagram are**. The rest of the track tells you what to do about them.

## What "fluency" means here

"Fluency without being an engineer" has a specific shape:

- You can **name** each component on a system-design diagram and say what it does in one sentence.
- You can **predict**, roughly, what each component costs — in latency, in dollars per request, in index freshness.
- You can **ask three trade-off questions** of any AI-feature design doc and have the architect take them seriously ([Chapter 9](09-the-three-trade-off-questions.md)).
- You can **decide** between RAG, fine-tuning, and long-context prompts for a roadmap item at the whiteboard, with the shape of each cost model in your head ([Chapter 6](06-the-retrieval-trilemma.md)).
- You can **scope** work to the right peer — the `prompt-engineer`, the `applied-ai-engineer`, the `ai-eval-engineer`, the `ai-assisted-software-engineer` — because you know what each one owns.

You are *not* trying to write the code. You are trying to be the PM the engineer doesn't have to simplify the diagram for.

## Where this sits in the track

The earlier modules in this track treat the model as a capability you delegate to ([mod-001](../mod-001-the-delegation-decision/README.md)), evaluate at team scale ([mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md)), brief as if it were a new hire ([mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md)), prototype with ([mod-004](../mod-004-prototyping-with-ai-as-a-pm/README.md)), strategise around ([mod-005](../mod-005-ai-product-strategy-and-roadmap/README.md)), and specify agent behaviour on top of ([mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md)). All of those assumed you knew, roughly, what the model-on-a-server actually is as a system component.

This module is the one where that assumption gets paid off. After mod-007, the earlier modules get sharper — a brief that names the tool surface (mod-003) is a better brief when you know what a tool call actually is; a strategy memo (mod-005) that budgets the RAG freshness trade-off is a better memo when you've run the numbers on retrieval economics. The remaining modules — [mod-008](../mod-008-ai-assisted-discovery-and-research-synthesis/README.md) through [mod-011](../mod-011-ai-pm-career-ladder-and-positioning/README.md) — assume the fluency is live.

## What you walk out of this module able to do

By the end of these ten chapters and four exercises, you should be able to:

1. **Read an AI-feature system-design doc** and ask three sharp trade-off questions: latency vs. quality, cost per request vs. engagement, retrieval freshness vs. staleness.
2. **Reason about the context window as a product constraint** — budget tokens, predict when long-context prompts degrade, pick when to summarise or split.
3. **Decide between RAG, fine-tuning, and long-context prompts** for a feature at the roadmap level, with the cost model behind each.
4. **Hold a product-level view** of tool calling, agent frameworks, and MCP — enough to brief an engineer and review their design.
5. **Name the safety-relevant capabilities** — tool use, code execution, computer use, long-horizon planning — and what each enables and exposes.
6. **Scope the engineering handoff** cleanly: which questions to bring to `prompt-engineer`, which to `applied-ai-engineer`, which to keep.

Everything else is practice — which is what the four exercises at the end are for.

## Summary

- The hire bar for AI-PMs now includes a vocabulary check — LLMs, embeddings, RAG, agents, tool calling, MCP. Mod-007 is the module that clears it.
- "Fluency without being an engineer" means naming the components, predicting their costs, and asking the three trade-off questions — not writing the code.
- The module leaves prompt-authoring to `prompt-engineer`, implementation to `applied-ai-engineer` and `ai-assisted-software-engineer`, evals to mod-002, and agent-design to mod-006. It covers the components those modules reference.

Next: [Chapter 2 — The LLM API as the Core Primitive](02-the-llm-api-as-the-core-primitive.md).
