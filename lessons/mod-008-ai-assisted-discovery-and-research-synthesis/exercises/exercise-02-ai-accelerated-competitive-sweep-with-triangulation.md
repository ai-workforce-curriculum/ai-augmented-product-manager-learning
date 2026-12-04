# Exercise 02: AI-Accelerated Competitive Sweep With Triangulation

**Module:** [Module 08: AI-Assisted Discovery and Research Synthesis](../README.md) · **Time:** 3 hours · **Output:** a three-ring competitive sweep for one product surface, a triangulation table, and a short caught-confabulations log

## Problem statement

Competitive research is the shape the model is most likely to confabulate on. The specific-sounding pricing, the "Competitor X supports / does not support" feature claim, the headcount or customer-count number — all of these are the model's house specialty, and all of them are the claims your sales team quotes to a prospect. One wrong claim does more damage than the whole sweep does good.

This exercise runs the [Chapter 6](../06-competitive-sweep-and-triangulation.md) workflow against a real product surface. The point is not the artifact alone; it is to produce the artifact *and* catch at least two model confabulations in the process, so you have the pattern in muscle memory before you run this under sales pressure.

## Prerequisites

- You have read [Chapter 6: Competitive Sweeps and the Triangulation Rule](../06-competitive-sweep-and-triangulation.md). The provenance discipline from [Chapter 3](../03-provenance-per-finding.md) applies here too, with URLs and retrieval dates in place of transcript timestamps.
- You have picked a product surface — your own product, a public SaaS product you can research deeply, or a surface from the project briefs in `projects/`. Avoid surfaces where you already know the competitors cold; the exercise is about the research workflow, not showing off your existing knowledge.
- You have an AI research assistant with web access enabled (Claude with tool use, ChatGPT with browsing, Perplexity, or a similar setup).<!-- needs-research: confirm the current availability of web-access modes in major chat clients; defer specific tool recommendations to the paired solutions repo -->
- You have a browser, a snapshotter (built-in print-to-PDF works), and a text editor for the artifact.

## Steps

### 1. Scope (20 minutes)

- Write down your one-sentence product description — specific enough that "direct competitor" has a clear meaning.
- Pick the **one dimension** you'll sweep against. Candidates: pricing and packaging; a specific feature family (e.g., "export and integrations"); positioning; integration surface. Picking a dimension is the step most PMs skip; running a sweep "against everything" produces ten shallow summaries.
- Write a working list of the three rings:
  - **Direct competitors** — 3-5, from your sales deals or the obvious consideration set.
  - **Adjacent products** — 3-5, from your users' wider workflow (user-interview mentions, sales-call mentions).
  - **Analogues in other categories** — 1-3, picked after you ask the model to propose candidates (Step 2a).
- Note any competitors you already know enough about to skip the sweep for; focus the exercise on competitors where the model's output will actually move your knowledge.

### 2. Gather and run per-competitor summaries (90 minutes)

**(a) Analogue candidate generation (10 min).** Ask the model to propose analogue products — categories that solved a structurally similar problem to your product surface for a different audience. Treat the output as candidates only; verify each one exists and is actively used before adding it to the ring.

**(b) Per-competitor artifact collection (30 min).** For each competitor across the three rings, collect the public artifacts relevant to your chosen dimension: pricing page, relevant product-family pages, recent changelog or release notes, relevant blog posts, job postings in the relevant function. Snapshot URLs with retrieval dates — pricing and features age out under you.

**(c) Per-competitor summary (50 min).** For each competitor, prompt the model to summarise the collected artifacts against your dimension, with the provenance requirements from Chapter 6:

- Every claim carries a source URL and a retrieval date.
- Specific numeric claims (pricing, user caps, limits) are flagged as high-priority to verify.
- The model names claims it is *not* confident about (the known-failure-mode prompt).

### 3. Triangulate (40 minutes)

For each product-facing claim you intend to keep in the final artifact:

- **Two independent sources** for feature-presence / positioning / general-shape claims.
- **Three independent sources** for anything numeric (pricing, user counts, SLAs, revenue).
- Record all sources with URLs and dates in the artifact, not a separate file.
- Build the triangulation table: one row per claim, columns for each source with date and type (primary / third-party / user-observation).
- Any claim that doesn't make the bar goes to a clearly-labelled "unverified signals" appendix — or gets dropped.

### 4. The confabulation log (ongoing throughout steps 2-3)

As you triangulate, you *will* find the model asserting things that turn out to be wrong or unsupportable. Log each instance:

- The specific claim the model made.
- How you caught it (source check / cross-source disagreement / direct contradiction with primary artifact).
- Whether it was a pricing claim, a feature-presence claim, a numeric claim, or something else.
- The corrected version, with sources.

You want **at least two logged confabulations** by the end of the run. If you have zero, your triangulation pass isn't rigorous enough — you are not catching the misses you should be.

### 5. Write up the sweep (30 minutes)

Produce a one-to-three-page-per-ring competitive note:

- **Direct ring.** Table or short write-up per competitor: positioning, pricing (triangulated), relevant features (triangulated). Highlight parity vs. differentiation against your surface.
- **Adjacent ring.** Shorter write-up per product: where it sits in the user's workflow, what it integrates with, implications for your product's own integration surface.
- **Analogues.** One paragraph per analogue: the structural problem shape, what convention they converged on, what's worth prototyping against.
- **Triangulation table.** All product-facing claims with their source table.
- **Unverified signals appendix.** Claims that came up but couldn't be triangulated, explicitly tagged as leads not facts.
- **Confabulation log.** The specific cases caught during the run.

## Starter guidance

- **Snapshot everything with dates.** Pricing pages change. Features ship. The URL you cite today may say different things in two weeks. A snapshot (PDF print, archive.today, Wayback save) with a retrieval date is the record of what the page said *when you cited it*.
- **Treat the first draft as a rough cut.** The model's per-competitor summary is a Stage-1 artifact — useful starting point, not a sweep output. Everything moves into the sweep only after triangulation.
- **Watch the "only product that does X" claim.** If your draft says it, the universe is testing you. Triangulate before claiming uniqueness; the counter-example is almost always findable.
- **Prefer prospect-mentioned competitors in the direct ring.** "A prospect said they also looked at X" is one of the strongest signals in the sweep — it tells you the consideration set as it exists in buyers' heads, which may differ from the set you assumed.
- **For analogues, the candidates are not the output.** The model is good at proposing "products that solved this shape of problem in other categories"; it is not good at judging which analogues actually transfer. The transfer judgment is yours after you've looked at each one.
- **Keep the confabulation log honest.** If you have zero entries, you aren't looking hard enough. The model is producing plenty of content; some of it is wrong; the log is where you catch it.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **A written sweep artifact exists** covering all three rings for your chosen dimension, with the counts (3-5 direct, 3-5 adjacent, 1-3 analogues) — or a specific note for why one ring was pruned.
- **A triangulation table exists** listing every product-facing claim in the sweep with at least two sources (three for numeric claims), each with a URL and a retrieval date.
- **The confabulation log has at least two entries.** Each entry names the specific wrong claim, the specific catch mechanism, and the corrected version with sources.
- **The "unverified signals" appendix exists and is non-empty.** This is the test that you were actually triangulating rather than letting weak claims into the main sweep. An empty appendix usually means weak claims made it through.
- **At least one analogue has a specific "worth prototyping against" note.** The analogue ring's value is pattern transfer; if nothing in your analogue ring produced a transferable idea, either the analogues were poorly chosen or you're not pushing hard enough on the transfer move.
- **No claim in the main body is sourced to the model's prior knowledge alone.** Grep your draft for "the model suggests", "it is believed", "we've heard" — each hit is either a triangulation gap or a thing that belongs in the appendix.

## Stretch goals

- **Run the same sweep twice, at a one-week interval.** Compare. Any numeric claim that changed is a lesson in how fast this signal ages; any new entry in the changelog ring is a signal about competitor velocity.
- **Produce a one-page sales-ready battle card** from the sweep. The exercise is to stress-test the triangulation — anything that can't meet the sales-facing bar gets struck. Note what fell off.
- **Add prospect / user quotes.** If you have user-interview or sales-call data from [Exercise 01](exercise-01-synthesize-five-interviews-with-provenance-preserved.md), weave in the first-party quotes as a third source type in the triangulation table. User-observed competitive signal is often stronger than public-page signal.
- **Catch the model's biases in your own category.** Many categories have one well-known player the model over-privileges because it's over-represented in training data. Ask the model to summarise your category and watch whether it centres that player disproportionately. Note the bias in the reflection.

## Keep it

The sweep artifact and the confabulation log both compound in value. The confabulation log is especially useful on the second and third sweep you run — you will notice the same categories of confabulation (pricing numbers, "only one that does X" claims, specific-sounding stats) across different surfaces, and the muscle for catching them lives in the log. Keep the file.

If you did [Exercise 01](exercise-01-synthesize-five-interviews-with-provenance-preserved.md), the competitive sweep attaches to the same problem statement — triangulated competitive observations become one of the source columns in the matrix, and the artifact pack compounds into a pre-brief for [mod-003](../../mod-003-prds-and-briefs-as-agent-context/README.md).
