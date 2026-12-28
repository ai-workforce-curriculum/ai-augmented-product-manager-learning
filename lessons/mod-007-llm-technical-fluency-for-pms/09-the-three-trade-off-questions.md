# The Three Trade-Off Questions for Any AI System-Design Doc

> **Chapter 9 of 10 · Module 07: LLM Technical Fluency for PMs**

This chapter is the synthesis. Everything in the first eight chapters — API shape, context window, prompt surface, embeddings, retrieval, agents, safety-relevant capabilities — reduces, in any AI-feature system-design review, to **three load-bearing trade-offs**. A PM who can voice all three in the review is the PM the architect takes seriously. A PM who can voice none is a PM the architect has to teach in meetings.

The three questions are:

1. **Latency vs. quality.** What are we trading off to ship faster responses?
2. **Cost per request vs. engagement.** What does each additional interaction cost us, and does the value grow with it?
3. **Retrieval freshness vs. staleness.** How quickly does new content become reachable, and what's the user cost of a stale answer?

These are not the only questions worth asking. They are the three that, once asked, surface most of the hidden trade-offs engineers tend not to volunteer in the review.

## Why these three

Every AI-feature decision is bounded by at least one of three resources:

- **Time** (the user's patience, measured in latency).
- **Money** (the per-request serving cost, which compounds with traffic).
- **Correctness** (which decays as the world moves and the system doesn't).

A design that is cheap and fast is often less accurate. A design that is accurate and fast is often expensive. A design that is accurate and cheap is often slow. The three questions below point at the three canonical cuts of that cube, so you don't walk out of the review with two of the three validated and the third one unexamined.

## Question 1 — Latency vs. quality

**Ask it as.** *"What's our user-perceived latency budget end-to-end, and which component in this design is the one that will blow it under load?"*

What's in play:

- **Model choice.** Larger frontier models are slower; smaller ones are faster. A feature that routes "easy" queries to a small model and "hard" ones to a large one is a common pattern — the research literature splits it into *model routing* (a classifier picks before inference, e.g. [RouteLLM](https://arxiv.org/abs/2406.18665)) and *cascading* (try cheap first, escalate on low confidence, e.g. [FrugalGPT](https://arxiv.org/abs/2305.05176)).
- **Context length.** Longer input prompts have longer time-to-first-token ([Chapter 3](03-the-context-window-as-a-product-constraint.md)).
- **Reasoning / extended thinking.** "Reasoning model" families — Anthropic's extended / adaptive thinking on Claude, OpenAI's o-series, and Google's Gemini Deep Think — trade latency for quality explicitly, with a controllable thinking budget per request.
- **Agent step count.** Each tool-calling turn adds a round-trip to the budget ([Chapter 7](07-tool-calling-agents-and-mcp.md)).
- **Retrieval latency.** RAG adds the retrieval round-trip before generation ([Chapter 5](05-embeddings-and-vector-stores.md)).
- **Streaming.** Reduces *perceived* latency without changing *actual* latency. Good product lever.

What to listen for in the answer:

- A specific number for the user-perceived budget (e.g., "we need the first token within 1.5 seconds and the full response within 6"). *No specific number* usually means nobody has run the numbers yet.
- A specific component that's on the hot path. "Retrieval takes 400ms, the model is 2 seconds streaming, we're over budget on prompts above 20k tokens."
- A stated quality floor. "We're willing to drop to the small model for 30% of traffic as long as judge scores stay above X." *No floor* means a future regression will slip through as a speed win.

Red flags:

- *"We'll use streaming so latency isn't a concern."* Streaming helps perceived latency only. If the task is structured output (tool call, JSON for an action), streaming gives no user-visible benefit.
- *"We'll just use the big model everywhere."* Possibly right, but the cost side of question 2 needs to be examined.
- *"We'll use the small model for speed."* Possibly right, but what's the quality drop and is it inside the floor the evals set?

## Question 2 — Cost per request vs. engagement

**Ask it as.** *"What does a typical interaction cost us at the model layer, and at what traffic level does the unit economics fail?"*

What's in play:

- **Input tokens.** Long prompts, long contexts, long retrieved chunks, long tool-call results all cost money per call ([Chapter 2](02-the-llm-api-as-the-core-primitive.md)).
- **Output tokens.** Longer responses cost more.
- **Model tier.** Frontier models are typically an order of magnitude more expensive per token than small ones.
- **Agent step count.** An N-step agent is roughly N× the cost of a single-shot call.
- **Prompt caching.** Big offset for features that reuse a stable prompt prefix.
- **Batch APIs.** Big offset for non-latency-sensitive workloads — OpenAI, Anthropic, and Google each offer a flat 50% discount on batched requests in exchange for an asynchronous (typically 24-hour) completion window.

The question hides a scale conversation. An AI feature at 100 users / day is cost-irrelevant. The same feature at 100,000 users / day may fail its unit economics. Ask:

- *"What's the expected per-user-per-month cost at the current design?"*
- *"What's the upper bound if the heaviest users each do 10× the median load?"*
- *"At what point does the cost math require changing the architecture (smaller model, RAG instead of long context, caching, batch)?"*

What to listen for:

- A specific number for both median and p95 per-user cost. *No number* means the architecture isn't yet cost-aware.
- An awareness of the ratio between **cost per request** and **value per request**. For a $0.50/query feature on a $10/month product, the math works iff the user does <20 queries / month. If the feature *drives* engagement (so users do 50 queries / month), the math breaks precisely because the feature worked.
- A migration trigger. "We stay on long-context until a corpus exceeds 500k tokens or traffic exceeds X queries / day; then we migrate to RAG" is the kind of answer that shows the cost side has been thought through ([Chapter 6](06-the-retrieval-trilemma.md)).

Red flags:

- *"Model costs are falling, this will be cheap by next year."* Possibly true for frontier commodity pricing; the shape of the architecture still matters, and "wait it out" is not a plan.
- *"We'll just cache everything."* Prompt caching only works on stable prefixes. User-specific prompts are not cacheable in the same way.
- Cost line missing from the design entirely. A PM asking the question is often the first time the cost line gets into writing.

## Question 3 — Retrieval freshness vs. staleness

**Ask it as.** *"How fast does new content become reachable to users, and what's the user-visible cost of serving a stale answer?"*

What's in play:

- **Index refresh rate.** How often is new content embedded and added to the vector store? Streaming (seconds), batch (minutes to hours), scheduled (daily)?
- **Training-data cutoff.** The base model's training cutoff is a form of staleness too — the model may contradict today's reality. RAG is one fix; this question covers both.
- **Content-source latency.** How quickly does the source-of-truth system notify the index? A content-management system that fires a webhook on publish vs. a nightly crawl.
- **Cache staleness.** Any cached generations (a cheaper pattern than regenerating) risk serving yesterday's answer. Production semantic-cache tooling — Portkey's gateway-level semantic cache, the open-source [GPTCache](https://github.com/zilliztech/GPTCache), Redis / RedisVL, Cloudflare's AI Gateway — makes this trade-off easy to ship and easy to forget to invalidate.
- **Fine-tune cadence.** If the feature uses a fine-tuned model ([Chapter 6](06-the-retrieval-trilemma.md)), retraining is slow. The model sees the world through its last fine-tune.

User cost of staleness depends on the feature:

- **Customer support Q&A.** A user told "feature X doesn't exist" when it shipped yesterday is a trust failure.
- **Internal search.** A document indexed tomorrow isn't catastrophic; it's annoying.
- **Pricing or legal content.** Stale pricing / terms can be a legal or compliance issue, not just a UX one.

What to listen for:

- A specific freshness SLO. "New help-centre articles are retrievable within 15 minutes." *No SLO* means staleness isn't being measured.
- A story for the base model's training cutoff. "The model may say things that contradict the current docs; we handle this by X." Ignoring the cutoff is a common gap.
- A content-source → index → user pipeline that has a measurable end-to-end lag, not just intermediate steps.

Red flags:

- *"We re-index nightly."* Fine for many features; a problem for anything time-sensitive.
- *"The model is from this year, it should know."* Training cutoffs are measured in months, often more; "should know" is not a guarantee. Ground with retrieval or an explicit "as of" disclosure.
- No freshness dimension on the dashboard. The latency-and-quality panel in [mod-002 Chapter 4](../mod-002-team-scale-evaluation-of-ai-features/04-ai-product-metrics.md) should include a freshness metric.

## How to use the three questions in a review

A pattern:

1. **Let the architect present.** Don't interrupt. You're listening for which of the three they've already thought about.
2. **Fill in the gaps.** Ask the question for the dimension(s) they didn't cover. *"We've heard the quality story and the cost story. I didn't catch the latency budget — what's the p95 user-perceived latency target, and which component gates it?"*
3. **Ask for the migration trigger.** For whichever dimension is the shipped trade-off (e.g., "we accept 2× the cost because quality is a non-negotiable"), ask what the trigger is for revisiting. "At what traffic level does this architecture break?" "What's the point at which we re-examine the model choice?"
4. **Write the three answers into the PRD.** The three trade-offs become explicit lines in the spec, next to the feature's acceptance criteria. This is what carries the design decision into the ship review and the next quarter's planning.

The three questions are a reflex, not a script. Any one of them is often enough to turn a design review from a presentation into a conversation.

## What this chapter does not try to cover

- **Safety trade-offs** (over-refusal vs. harm, confidentiality vs. helpfulness). Related but distinct — [mod-009](../mod-009-responsible-ai-at-product-scope/README.md).
- **Build-vs-buy** (hosted provider vs. self-hosted). A real question but outside this module's scope; typically product-strategy-level ([mod-005](../mod-005-ai-product-strategy-and-roadmap/README.md)) or vendor-selection-level.
- **Data residency and privacy**. [Mod-009](../mod-009-responsible-ai-at-product-scope/README.md) and the regulated-industry framings.

## Summary

- Every AI-feature system-design doc reduces to three load-bearing trade-offs: **latency vs. quality**, **cost per request vs. engagement**, **retrieval freshness vs. staleness**.
- Each has a one-sentence PM question, a list of components in play, and a set of red flags.
- A good review has specific numbers (latency budget, per-user cost, freshness SLO) and a migration trigger for the dominant trade-off.
- The three answers belong in the PRD alongside the acceptance criteria.

Next: [Chapter 10 — Common Mistakes and What Mod-007 Does Not Cover](10-common-mistakes-and-whats-next.md).
