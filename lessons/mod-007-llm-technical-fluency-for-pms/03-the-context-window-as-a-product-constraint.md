# The Context Window as a Product Constraint

> **Chapter 3 of 10 · Module 07: LLM Technical Fluency for PMs**

The context window is the one spec number on an LLM that reads most like a hardware constraint — "128k tokens," "200k tokens," "2M tokens" — and it is also the number most PMs quietly over-rely on. A big window invites the pattern *"just stuff everything in,"* which is usually cheaper than retrieval to ship, usually more expensive to run at scale, and usually subtler than it looks on the model's attention. This chapter installs the three things a PM has to hold about the window: **what it costs**, **what it enables**, and **what degrades inside it**.

## Motivation

"Why can't we just paste the whole handbook in?" is a common question in product reviews, and *sometimes* the answer is "you can." Deciding when is a product trade-off, not a technical one. If you don't know what the window costs, what it unlocks, and where it starts to fail, you will either under-use it (over-engineering a retrieval pipeline for a feature that didn't need one) or over-use it (shipping a long-context feature whose quality quietly degrades at the tail). Either way, you ship the wrong thing.

## What the number is

The **context window** is the maximum number of tokens a single model call can process — input tokens (your prompt, including system + user + any history + any tool-call results + any pasted documents) plus output tokens (what the model generates) combined.

Current frontier models offer context windows from roughly 200k tokens on the small end (e.g., [Claude Haiku 4.5](https://platform.claude.com/docs/en/about-claude/models/overview)) to 1M+ tokens at the high end ([Gemini 3 Pro](https://ai.google.dev/gemini-api/docs/models), current flagship Claude and GPT variants), with new sizes shipping regularly. Numbers drift quarterly; always check the provider's current model page.

For rough intuition:

- 128k tokens ≈ 90,000–100,000 words ≈ 300 pages of typical prose.
- 1M tokens ≈ 700,000–750,000 words ≈ a long novel plus a shelf of supporting documents.
- A typical business PDF is 2k–10k tokens per page depending on density.

These are **not** engineering-precise numbers. They are the mental yardsticks a PM uses to answer *"does this fit?"* at the whiteboard.

## What it costs

Three costs scale with the amount of context you put in the window:

### 1. Dollars

Input tokens are billed. A long prompt costs more per call than a short one. At current frontier pricing, a 100k-token input prompt is roughly two orders of magnitude more expensive than a 1k-token prompt — same call, same output, 100× the input cost. Output tokens are more expensive than input tokens — typically around 5× on Anthropic ([Claude pricing](https://platform.claude.com/docs/en/about-claude/pricing)) and up to 8× on OpenAI ([OpenAI pricing](https://developers.openai.com/api/docs/pricing)) — so a feature that produces long outputs costs much more per call than one producing short outputs on the same input.

Two offsets exist:

- **Prompt caching.** Providers offer a mechanism to cache a prompt prefix on their side for subsequent calls. The cached portion is billed at a steep discount — [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing) prices cache reads at around 10% of the base input rate (with 5-minute or 1-hour TTL options), [OpenAI](https://developers.openai.com/api/docs/pricing) and [Google Gemini](https://aistudio.google.com/docs/pricing) apply automatic cache discounts in the 50–95% range — making repeated-system-prompt features much cheaper.
- **Batch APIs.** Submitting many prompts at once (not latency-sensitive) is discounted by 50% across Anthropic ([Message Batches](https://platform.claude.com/docs/en/about-claude/pricing)), OpenAI ([Batch API](https://developers.openai.com/api/docs/pricing)), and Google Gemini ([Batch mode](https://aistudio.google.com/docs/pricing)).

For a product-level view: **a big system prompt or pasted document that is reused across many calls is usually cheap-enough with caching**. A long user-specific context that is new every call is not.

### 2. Latency

Longer input prompts take longer to process before the first output token arrives. This is the **time-to-first-token** (TTFT), and it scales roughly linearly with input length for most serving stacks; prefill-side optimisations (chunked prefill, disaggregated prefill/decode) have flattened the slope and improved tail latency, but attention compute still dominates TTFT at long context.

Output latency depends on the number of output tokens and the model's throughput, usually measured in **tokens per second** (TPS). A long output takes a long time even on a short input.

Rough product consequences:

- A long-context prompt feature (ingest a 200-page document, answer a question about it) usually has a **slow first-token latency** — the user waits before anything appears.
- A streaming chat feature on a short input has a **fast first-token latency** but the response takes however long it takes to generate.

The latency chapter ties this to the first trade-off question in [Chapter 9](09-the-three-trade-off-questions.md): *latency vs. quality*.

### 3. Attention budget — the hidden cost

This is the cost most engineers will mention and most PMs will skip. The model can **physically** consume 1M tokens of input, but it does not **equally attend** to all of them. Even frontier models exhibit measurable quality degradation on inputs that are big and have the important information in the middle. This is discussed later in the chapter under [degradation modes](#what-degrades-inside-the-window).

A full context window is not a free lunch. You pay in dollars, latency, and quality.

## What it enables

Three product capabilities become feasible as the window grows:

### Long-document reasoning

Whole-document summarisation, long-PDF question-answering, codebase-wide refactoring, multi-hour transcript analysis — tasks that *used* to require chunking-plus-retrieval can, inside a big enough window, be done in a single call. The quality-per-dollar trade-off vs. RAG is the subject of [Chapter 6](06-the-retrieval-trilemma.md).

### Tool-call chains

An agent that calls a tool, reads the response, calls another tool, reads that response, and so on, builds up a growing transcript of `(tool call, tool result, tool call, tool result, …)` inside its own context. Every tool call eats input tokens on the next turn. A 128k-token window gives the agent a lot of room to chain; a 32k-token window runs out fast on multi-step reasoning. See [Chapter 7](07-tool-calling-agents-and-mcp.md).

### Persistent in-conversation memory

A long window lets a chat application replay a lot of prior conversation back to the model, so the user can refer to things said 50 messages ago. This is the cheap form of "memory" — distinct from persistent user memory, which is an application concern ([mod-003 Chapter 6](../mod-003-prds-and-briefs-as-agent-context/06-capturing-tribal-knowledge-as-structured-context.md)).

## What degrades inside the window

A PM has to know three documented ways large-context inputs degrade quality:

### Lost-in-the-middle

The seminal study — [Liu et al., *"Lost in the Middle: How Language Models Use Long Contexts"*, TACL vol. 12, 2024](https://aclanthology.org/2024.tacl-1.9/) — showed that retrieval-augmented QA accuracy was significantly lower when the answer-bearing document was placed in the middle of the context compared to the beginning or the end. The pattern is a U-shaped attention curve: the model attends well to what it saw first and last, less well to what is in the middle. The effect has been replicated on newer frontier models in follow-up long-context benchmarks such as [HELMET (Yen et al., ICLR 2025)](https://arxiv.org/abs/2410.02694).

Product consequence: **where you put important information in a long prompt matters.** The brief, the user's question, and the output format spec should bracket the long document (at the start or at the end), not be buried inside it.

### Instruction forgetting

On very long inputs, the model can "forget" instructions given early in the prompt — especially when a lot of distracting content has been added in between. The model's behaviour drifts toward responding to the most recent content rather than following the original system instructions. [Levy, Jacoby, and Goldberg, *"Same Task, More Tokens: the Impact of Input Length on the Reasoning Performance of Large Language Models"*, ACL 2024](https://aclanthology.org/2024.acl-long.818/) documents the broader reasoning degradation (reasoning accuracy dropping from 0.92 to 0.68 by only ~3,000 tokens, with instruction-following breakdowns a named failure mode) that this maps to.

Mitigation at the product level: restate critical constraints near the end of the prompt, or use a structured output format the model has to fill in (which pins the task shape).

### Needle-in-a-haystack ≠ reasoning-in-a-haystack

Model providers often publish "needle in a haystack" benchmarks that show near-perfect retrieval of a single fact from a long input. **A good NIAH score does not mean the model reasons well across the full input.** Multi-document synthesis, cross-reference, and consistency-checking across a full 1M-token prompt are measurably weaker than NIAH suggests — [Hsieh et al., *"RULER: What's the Real Context Size of Your Long-Context Language Models?"*, COLM 2024](https://arxiv.org/abs/2404.06654) is the canonical source showing that models with near-perfect NIAH scores collapse on multi-hop tracing, aggregation, and multi-key retrieval tasks, so the "effective" context is far shorter than the advertised window once reasoning is required.

Product consequence: if the feature is "find the one line that says X in this document," long context works well. If the feature is "read these 200 documents and find the pattern across them," long context alone is riskier than you think.

## When "just stuff it in context" is the right call

A reasonable rule of thumb for PM-level decisions:

- **Fits comfortably in context** (your prompt is <25% of the window), **content is stable across calls** (can be cached), and **the task is retrieval-shaped** (the answer is directly in the document): long-context prompt is usually the cheapest-to-ship, cheapest-to-maintain option. Prefer it.
- **Content is user-specific, large, and changes often** (knowledge-base question-answering over a fast-changing corpus): RAG is usually the right move. See [Chapter 6](06-the-retrieval-trilemma.md).
- **Content is huge but you only need a few pages per call** (legal documents, support tickets, 10-Ks): retrieval is usually cheaper and often *more* accurate, because you avoid the lost-in-the-middle penalty.
- **The task is reasoning across many documents** (not just retrieval): the trade-off is open; evals ([mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md)) decide.

## Summary

- The context window is measured in **tokens**, is shared between input and output, and currently ranges from ~128k to ~1M+ depending on the model.
- It costs you three things: **dollars** (input billing, offset by prompt caching), **latency** (time-to-first-token grows with input length), and **attention budget** (the model doesn't attend equally to everything).
- It enables **long-document reasoning**, **tool-call chains**, and **persistent in-conversation memory** — real product unlocks.
- It degrades in known ways: **lost-in-the-middle**, **instruction forgetting**, and the **NIAH ≠ reasoning** gap. Critical information should bracket the long content, not be buried in it.
- "Stuff it in context" is often cheaper to ship than RAG and sometimes more accurate. Evals decide.

Next: [Chapter 4 — The Prompt-Engineering Surface at a Product Level](04-the-prompt-engineering-surface.md).
