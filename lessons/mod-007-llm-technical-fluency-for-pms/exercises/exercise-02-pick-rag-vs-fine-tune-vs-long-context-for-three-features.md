# Exercise 02: Pick RAG vs. Fine-Tune vs. Long Context for Three Features

**Module:** [Module 07: LLM Technical Fluency for PMs](../README.md) · **Time:** ~3 hours · **Output:** a three-feature decision memo, each with path pick, cost sketch, and migration trigger

## Problem statement

[Chapter 6](../06-the-retrieval-trilemma.md) laid out the three paths — **RAG**, **fine-tune**, **long context** — and the rough cost model for each. The chapter installs the vocabulary; this exercise installs the roadmap-ready decision. Picking correctly requires running three variables against the three options for *your actual features*: corpus shape, traffic shape, and the user cost of staleness.

You will take three concrete feature shapes, pick one path for each with a one-paragraph justification, sketch the cost model that would break your pick, and write the migration trigger — the specific condition under which you would revisit.

A PM who can do this at the whiteboard, with the cost math in rough numbers, is the PM the engineer takes seriously when the conversation turns to the roadmap. A PM who cannot ends up following whichever engineer talked last.

## Prerequisites

- You have read Chapters [3](../03-the-context-window-as-a-product-constraint.md), [5](../05-embeddings-and-vector-stores.md), [6](../06-the-retrieval-trilemma.md), and [9](../09-the-three-trade-off-questions.md). In particular, the side-by-side table in [Chapter 6](../06-the-retrieval-trilemma.md#the-cost-model-side-by-side) and the common sequence (long-context → RAG → fine-tune-for-behaviour).
- You have access to current provider pricing — at least one frontier model's input and output per-million-token rate, and one embedding model's rate. The provider's public pricing page is the source of truth.<!-- needs-research: confirm current pricing-page URLs for the major providers; these change, and the exact numbers are not important — the method is -->
- You have scratchpaper or a spreadsheet for the cost sketches.

## The three feature shapes

Use these three. They are deliberately different cost / freshness profiles so each one lands on a different path.

### Feature A — Internal knowledge-base Q&A

A support-team-facing assistant that answers questions over your company's internal help-centre articles and runbooks. Corpus: about 2,000 articles, average 800 tokens each. Content updates roughly weekly (new articles, edits to existing ones). Users: ~50 support agents, each asking ~20 questions a workday. Expected traffic: a few hundred queries per day; low tens of thousands per month. Answers need citations back to source articles.

### Feature B — Customer-facing drafting assistant in your product's voice

A feature that drafts user-facing emails, in-product notifications, and short help-text in your company's established tone of voice. Corpus of reference: ~300 approved example drafts and your brand voice guide (a 20-page PDF). Content is nearly static (updated quarterly at most). Users: thousands of daily actives, drafting ~2–5 pieces each. Expected traffic: hundreds of thousands of calls per month. No citation needed; the output is the product.

### Feature C — Contract-review summariser

A feature that takes a user-uploaded contract (PDF, typically 20–80 pages) and produces a one-page summary + extracted key terms (parties, dates, dollar amounts, termination clauses). Corpus: *the contract itself* — different every call, user-supplied. No persistent corpus. Users: legal operations and procurement teams. Expected traffic: low — tens of contracts per user per week.

## Steps

1. **Size each feature in tokens.** For each of A / B / C, estimate:
   - **Per-request input tokens.** How many tokens does the model see on a typical call? For A, this is a few retrieved chunks plus the prompt. For B, this is the brand voice + a few examples + the user's prompt. For C, this is the contract itself (per-page token estimate × page count).
   - **Per-request output tokens.** How many tokens does the model generate on a typical call? (A short answer? A paragraph? A one-page summary?)
   - **Corpus size in tokens.** The total size of the content the model has to "know about" — not per request, but in total.
2. **Rough per-request cost at today's prices.** For each feature, pick a current frontier model's input and output rates and compute: `(input_tokens × input_rate) + (output_tokens × output_rate)`. Use rough numbers — you want a per-request cost to the nearest cent, not to five decimal places.
3. **Project to expected traffic.** Multiply per-request cost by expected monthly calls. You now have a monthly cost estimate for each feature at today's design.
4. **Pick a path per feature.** For each feature, pick RAG, fine-tune, or long-context. Write **one paragraph** justifying the pick. The paragraph should reference:
   - The **corpus shape** (size, update cadence).
   - The **traffic shape** (calls per month, per-user frequency).
   - The **user cost of staleness** (what happens if the answer is from last week's version).
   - **Why the other two paths are wrong** for this feature.
5. **Name the migration trigger.** For each feature, write one sentence of the form: *"We revisit this path when X,"* where X is a measurable condition (corpus size, traffic, cost per user per month, freshness complaint rate, eval score drop).
6. **Rank the three features by uncertainty.** Of the three picks, which one is most likely to be wrong, and why? What would you measure in the first month of production to validate or invalidate the pick?

## Starter guidance

- **Token estimates are rough.** You don't need to tokenize anything precisely. For prose, "1 token ≈ 0.75 words" is close enough. For PDFs, a dense business page is typically a few thousand tokens.<!-- needs-research: confirm the rule-of-thumb token-per-page numbers for business prose, legal prose, and code — these are in practitioner literature but not canonical -->
- **Lean on the cost table in [Chapter 6](../06-the-retrieval-trilemma.md#the-cost-model-side-by-side).** Your three picks should land in three different cells of that table, and the justifications should reference the row that's dominant for each feature.
- **Watch the "fine-tune for behaviour" clue.** Feature B is about a brand voice — behaviour, not knowledge. That is the signature case where fine-tuning (possibly combined with a short prompt) can be the right pick where RAG is not.
- **Watch the "long context is right" clue.** Feature C has no persistent corpus — the content is the user's upload per call. RAG would be over-engineering; long context is almost always correct here.
- **Watch the "RAG is right" clue.** Feature A has a large, frequently-updated corpus and needs citations. This is the canonical RAG shape.
- **Prompt caching matters.** If you pick long-context for a feature with a stable prefix (brand voice, system prompt), include a one-line note about caching in the cost sketch. The caching rate roughly dominates the economics on stable-prefix long-context features.<!-- needs-research: confirm current prompt-caching pricing is still roughly a 10–25% hit rate across major providers -->
- **Resist "one path for everything."** A roadmap that routes every feature to RAG is a roadmap that has not run this exercise. If your three picks all land on the same path, go back and check your corpus / traffic / staleness reads.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **Three per-feature paragraphs.** Each feature has a single picked path with a paragraph of justification that references corpus shape, traffic shape, and the user cost of staleness, and names why the other two paths are wrong.
- **Three cost sketches.** Each feature has a rough per-request cost and a monthly cost at expected traffic, with the input / output token split visible. The exact numbers don't matter; the method does.
- **Three migration triggers.** Each feature has a one-sentence condition under which the path would be revisited, with the measurable X spelled out.
- **A ranked uncertainty call.** You've named which of the three picks is most likely to be wrong, why, and what you'd measure to find out in the first month of production.
- **The three picks are not identical.** If all three features landed on the same path, you've not yet done the exercise — go back to step 4.

## Stretch goals

- **Sketch the hybrid.** For feature A, what does "RAG now, fine-tune the tone later" look like as a sequenced plan? Write the one-sentence trigger for each stage.
- **Price-shock sensitivity.** Rerun the cost sketches at 10× traffic and at 1/5× the model cost (both plausible 12-month scenarios). Which pick changes? That's the sensitivity of your roadmap.
- **Introduce a fourth feature from your real roadmap.** Run the same four-step pattern on it. If you don't have one, pick a feature from a case study or a vendor blog post and apply the frame.
- **Write the three-pick PRD section.** Draft the paragraph you would paste into a PRD describing how the feature's AI architecture was chosen. The paragraph is a product of this exercise — a concrete, roadmap-grade artefact.

## Keep it

Save the three-feature memo. In three months, re-read it against what your team actually shipped: which picks held up, which migration triggers fired, and which ones you got wrong. The point of the exercise is not to be right the first time — it is to have the rubric next to the decision so you can tell, later, where your calibration was off.

The next exercise, [Exercise 03](exercise-03-walk-one-feature-through-the-llm-stack-end-to-end.md), zooms into one of these features and walks it through every component in the stack.
