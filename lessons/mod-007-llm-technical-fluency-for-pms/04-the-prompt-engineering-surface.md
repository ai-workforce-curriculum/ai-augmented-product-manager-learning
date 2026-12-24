# The Prompt-Engineering Surface at a Product Level

> **Chapter 4 of 10 · Module 07: LLM Technical Fluency for PMs**

Prompt engineering has two depths. There's the craft layer — specific patterns, chain-of-thought elicitation, technique selection against the current model's quirks — which is a full-time job and belongs to the `prompt-engineer` peer role at level 30. And there's the product layer — the four or five load-bearing decisions that **shape** the prompt and that only a PM has the business context to get right. This chapter is about the second one.

A PM who conflates the two either over-reaches (tries to do the prompt-engineer's job, usually badly) or under-reaches (hands over a feature with no prompt-level decisions made, and is surprised by the result). The product layer is small and learnable.

## Motivation

Imagine a PM-authored brief that says: *"The agent should read the ticket and route it to the right team."* The engineer writes a prompt, ships a prototype, and now 40% of billing tickets land in the engineering queue. In the retro, the engineer says *"the prompt didn't tell it that billing tickets usually mention 'invoice' or 'charge'."* The PM says *"I didn't know I had to write that in the prompt."*

Nobody is wrong. There is a set of product-level decisions that **have to come from the PM** — what persona the model takes, which examples are canonical, what the output format is, which failure modes are policy-level (refuse) versus taste-level (soften). This chapter names them. The actual phrasing is `prompt-engineer`'s job.

## The three product-owned decisions

Three things about a prompt are **product decisions**, not engineering ones:

### 1. System prompt vs. user prompt — the contract vs. the input

The distinction from [Chapter 2](02-the-llm-api-as-the-core-primitive.md): the **system prompt** is the standing contract (persona, guardrails, output format), the **user prompt** is the per-turn input. The PM owns the system prompt's *shape*:

- What role does the model take? ("You are a drafting assistant for a product manager" vs. "You are a customer-service agent for a SaaS billing system.")
- What is the model allowed to decide, and what must it escalate? (This mirrors the [autonomy tiers](../mod-006-agent-design-autonomy-hitl-escalation/02-the-four-autonomy-tiers.md) from mod-006.)
- What is the hard refusal set? (PII extraction, legal advice, confirmed-bad outputs from your [evals](../mod-002-team-scale-evaluation-of-ai-features/02-the-offline-eval-set.md).)
- What is the output format contract? (See below.)

The PM does not have to **write** the system prompt. The PM has to know what goes in it. The engineer or `prompt-engineer` turns the list into actual text.

### 2. Few-shot examples as spec

**Few-shot prompting** means including, in the prompt, a small number of worked examples of the task — input and the desired output — so the model picks up the pattern.

```
<example>
Ticket: "My invoice says $250 but I thought it was $200."
Route: billing
</example>

<example>
Ticket: "The app crashes when I upload a 5MB image."
Route: engineering
</example>

Ticket: "{{incoming_ticket}}"
Route:
```

Three product consequences:

- **Few-shot examples are the specification the model actually reads.** The acceptance criteria on the ticket and the examples in the prompt are the same artefact wearing two hats. A PM who writes acceptance criteria that don't match the few-shot examples has shipped two incompatible specs.
- **Choosing the examples is a judgment call.** The "typical ticket" the examples embody is a product decision — it reflects what the team thinks the feature is *for*. Engineers can source candidate examples; the PM decides which are canonical.
- **Few-shot examples live in the system prompt.** They are part of the standing contract, not a per-user input.

Mod-003 ([acceptance criteria that survive a model's interpretation](../mod-003-prds-and-briefs-as-agent-context/05-acceptance-criteria-that-survive-a-models-interpretation.md)) covers the craft of writing examples that survive variation. This chapter just establishes that **the examples are the PM's job to curate**, not the engineer's.

### 3. Output format as contract

The model can produce free-form text or a specific structure (JSON, XML tags, markdown, a specific delimiter format). The output format is a **contract** with the rest of the application:

- **Free-form text.** Fine for chat UIs, drafts, anything a human reads. Bad for anything an application parses.
- **Structured output (JSON).** The application can parse and act on the output. Current frontier providers constrain the model to valid JSON against a schema you specify — OpenAI's [Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs) (strict JSON Schema), Anthropic's [JSON outputs and strict tool use](https://docs.anthropic.com/en/docs/build-with-claude/structured-outputs), and Google's [controlled generation / structured output](https://ai.google.dev/gemini-api/docs/structured-output). Much more reliable than asking in the prompt.
- **Tool call.** The model doesn't return text at all; it returns a structured tool invocation ([Chapter 7](07-tool-calling-agents-and-mcp.md)). For actions, this is cleaner than parsing JSON out of text.
- **Hybrid.** Model returns a brief free-form answer plus structured metadata (confidence, citations). Common in RAG and classification features.

The PM owns the choice: *what does the downstream application need?* The engineer implements it.

**Trap to watch.** Free-form text that the application then regexes for "approved" / "rejected" is brittle. If the feature has a downstream action, use structured output. If the feature is a draft for a human, free-form text is fine.

## What the PM does *not* own

The `prompt-engineer` peer role at level 30 owns:

- **Choosing the specific prompting pattern** — zero-shot, few-shot, chain-of-thought, tree-of-thought, self-consistency, reflexion. These are craft; what matters is the engineer picks one that passes evals. The `prompt-engineer` sibling track is positioned as a peer at level 30 (AI Workforce family); see [CURRICULUM.md](../../CURRICULUM.md) for the scope boundary.
- **Prompt-pattern versioning and evaluation.** When the prompt changes, which eval set does it have to clear? This is `prompt-engineer`'s craft and mod-002's discipline, run together.
- **Model-specific tuning.** The same prompt can produce different results across providers and model versions; a `prompt-engineer` knows the current model's specific quirks.
- **Defense-in-depth against prompt injection.** The product-level refusal set is the PM's; the specific prompt-level defences (instruction placement, delimiters, parsing-side sanitisation) are the engineer's.
- **Output-format phrasing.** The PM says "I need valid JSON matching this schema." The engineer writes the phrasing that makes the model produce it reliably.

Two trap PMs fall into:

1. **Pasting a specific prompt the PM found on Twitter into the brief as the required prompt.** The PM has specified the *mechanism* instead of the *outcome*. The engineer has to both honour the mechanism and get the outcome; when they conflict, the engineer wins and the PM's prompt gets quietly rewritten. Specify the outcome, let the engineer author the prompt.
2. **Not writing acceptance criteria because "the prompt will handle it."** The prompt handles the typical case; the eval set ([mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md)) handles the long tail. The brief needs both.

## The product-prompt checklist

When reviewing an AI feature's spec, run through five questions:

| # | Question | Who answers |
|---|---|---|
| 1 | What role / persona does the model take? | **PM** |
| 2 | What is in the hard refusal set? | **PM** (with legal / compliance where relevant) |
| 3 | What are the three to five canonical few-shot examples? | **PM** (sourced by engineer; chosen by PM) |
| 4 | What is the output format contract? | **PM**, matched to the downstream application |
| 5 | What specific prompting pattern and phrasing? | **`prompt-engineer`** or the implementing engineer |

Rows 1–4 are the product-prompt surface. Row 5 is the craft layer.

## When the model doesn't do what you want

If you're in a review and the output is wrong, the useful frame is **which of the five rows is the gap in**:

- Wrong tone? Row 1 (persona) or row 4 (format spec).
- Shipping outputs it shouldn't? Row 2 (refusal set).
- Right content, wrong shape or coverage? Row 3 (examples) or row 4 (format).
- Technical-looking issues (hallucinated fields, inconsistent formatting, prompt injection, chain-of-thought going off): row 5 — hand to the `prompt-engineer`.

A PM who can place the failure on this grid is a PM who gets a useful next action out of the retro.

## Summary

- The prompt has a **product surface** (what role, what refusals, which examples, what format) that only the PM can resolve. It has a **craft layer** (specific pattern, phrasing, model tuning) that belongs to the `prompt-engineer`.
- Three decisions the PM owns: **system vs. user** (the contract vs. input), **few-shot examples as spec** (the acceptance criteria the model actually reads), **output format as contract** (free-form vs. JSON vs. tool call).
- Few-shot examples should match the acceptance criteria in the brief. They are the same specification.
- When output is wrong, place the failure on the five-row checklist. Rows 1–4 come back to the PM; row 5 goes to the engineer.
- Deep prompt-pattern authoring — chain-of-thought, self-consistency, reflexion, injection defences — is deferred to `prompt-engineer`.

Next: [Chapter 5 — Embeddings and Vector Stores](05-embeddings-and-vector-stores.md).
