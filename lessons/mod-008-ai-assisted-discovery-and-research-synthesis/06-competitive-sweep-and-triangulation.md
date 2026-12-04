# Competitive Sweeps and the Triangulation Rule

> **Chapter 6 of 9 · Module 08: AI-Assisted Discovery and Research Synthesis**

Competitive research is the task where an AI research assistant looks most useful and fails most dangerously. The surface — "summarise competitor X's pricing / feature set / positioning" — is exactly the shape the model is trained to produce fluently. The failure mode is confident-sounding, specific-looking, subtly wrong claims that your team repeats to prospects.

This chapter is the workflow for running competitive sweeps fast, and the one rule that keeps the sweep honest: no product-facing claim from a single source.

## Three kinds of competitor

A competitive sweep that only looks at direct competitors misses most of the signal. Use three concentric rings:

### Direct competitors

The named companies in your sales deals and your prospects' consideration set. If your buyer evaluated Competitor X before signing with you, X is a direct competitor.

The purpose of looking at direct competitors is **differentiation and parity**: what do they have that your buyers expect? What do you have that they don't? Where are the shared capabilities table-stakes vs. the differentiators?

### Adjacent products

Not in your sales deals, but in your users' overall workflow. If your buyer uses your tool + three others to do a job end-to-end, the other three are adjacent. They are where you learn about integrations, the shape of the broader workflow, and where users will expect your product to sit.

The purpose of looking at adjacent products is **integration surface and workflow context**: where does your product plug in? What does the user do before and after they use yours?

### Analogues in other categories

Products that solved a *structurally similar* problem in a *different* category. If you're building a research-synthesis tool, Notion templates for research teams are a direct competitor, but a court-reporting transcription platform and an academic qualitative coding tool are analogues. They solved the same underlying problem (turn unstructured observations into structured artifacts) for a different audience.

The purpose of looking at analogues is **pattern transfer**: what shapes did people who solved this problem in another domain converge on? Which conventions are domain-specific and which are generic to the problem class? ([Jobs-to-be-Done interview craft](resources.md#discovery-and-user-research-craft) formalises this move.)

A full sweep pulls from all three rings. The three-ring shape also protects against the common failure of a competitive doc that is really just a direct-competitor doc dressed up.

## Where AI helps and where it hurts

### Where AI helps

- **First-pass summarisation of public pages.** Feeding a competitor's pricing page, docs, homepage, and recent blog posts to a model to produce a one-page summary is a genuine ten-minutes-not-a-day acceleration.
- **Clustering public signal.** Changelogs, release notes, job postings, podcast transcripts, conference talks — fan-in from multiple public artifacts to a structured summary of what the competitor is signalling.
- **Analogue discovery.** Asking the model "what products in other categories solve a structurally similar problem to X" is a search-space expander that's hard to do yourself. The *candidates* are the output; the triangulation is on you.
- **Difference-finding.** Given summaries of two products, ask the model where they differ. The differences are often where the signal is.

### Where AI hurts

- **Pricing claims.** Pricing changes often, is sometimes gated behind a sales call, and is one of the fields models confabulate most confidently. **Do not take a specific pricing number from a model without verifying the source URL and date.**
- **Feature-set claims.** Models confidently assert that a competitor has or doesn't have features based on outdated public docs, old blog posts, or pure confabulation. Every feature claim needs a source URL and a date.
- **Customer-count / revenue / headcount claims.** Numbers in the AI-assisted output are the single highest confabulation risk. The model will cheerfully attach a specific-sounding figure with no source. These are the claims sales will quote to a prospect; they are the claims you lose credibility on.
- **Comparisons between your product and the competitor.** Models trained on general web data know less about your product than you do. Ask them to compare and you get a surface-level "both products offer X" — which is often wrong on specifics and always wrong on what matters.

The pattern across the "where AI hurts" list: anything specific-sounding, numeric, or recent is the risk surface. Those are the claims that get picked up by sales decks and quoted outward. Hold them to a higher bar than the rest of the artifact.

## The triangulation rule

> **No product-facing claim leaves this workflow sourced to only one place.**

A product-facing claim is anything that will be repeated — in a PRD, a sales pitch, a strategy memo, a steering review. Two independent sources is the minimum; three for anything numeric.

What counts as a source:

- **A primary artifact from the competitor itself.** Their pricing page (snapshot it with a date). Their changelog. A product demo you watched with its public URL.
- **A dated public write-up by a third party.** A reputable review, an analyst report, a conference talk transcript.
- **A direct observation from a user or prospect.** A sales call ("prospect said Competitor X doesn't support SSO on the mid-tier"), a user interview ("P4 switched from X because of the export limit"). Cite like any other interview finding.

What does **not** count as an independent source:

- **A different page on the same competitor's site.** Two pages that both inherit from the same marketing copy are one source.
- **Two write-ups that both cite the same primary.** You have one source routed through two reviewers.
- **The model's prior knowledge.** The model's training data is one source, often unverifiable, often stale.

### How the triangulation lives in the artifact

Every product-facing claim in the competitive write-up looks like this:

> *Competitor X's team tier is priced at $N/user/month with a Y-user minimum. (Sources: [pricing page snapshot](url) retrieved 2026-11-14; [independent review](url) published 2026-09-02; prospect call on 2026-10-30 confirmed pricing on a quote. Dated range: pricing stable since Sep 2026.)*

Overkill? No. This is the claim your account exec will cite to a prospect. If it is wrong, your sales process takes the hit. The bar on numeric and feature claims is this high because the downstream reader cannot re-check, and you are speaking for the sweep.

Claims that *cannot* be triangulated don't belong in the product-facing write-up. They can live in an internal "signals we've seen but haven't confirmed" appendix — treat as leads, not facts.

## The sweep workflow

Three stages, 3-5 hours end-to-end for a ten-competitor sweep across the three rings.

### Stage 1 — Scope

Decide the three rings before the model runs. Target counts:

- Direct competitors: 3-5. These are the ones in your deals; you probably have the list already.
- Adjacent products: 3-5. From user-interview mentions ("I also use ...") and sales-call mentions.
- Analogues: 1-3. The model can help surface candidates; you pick.

Write the list down. Pick one dimension you care about first — pricing, a specific feature family, positioning, integration surface. Running a sweep against ten competitors on everything at once produces ten shallow summaries. Running one on a specific question produces useful signal.

### Stage 2 — Gather and summarise

For each competitor:

- Collect the public artifacts you care about — pricing page, product pages for the feature family in question, recent changelog entries, relevant blog posts, job postings in the relevant engineering function. Snapshot URLs and dates; models and sites both change under you.
- Run a per-competitor summary pass against the one dimension you chose. Insist that **every claim in the summary carries a source URL and a retrieval date**. The format is the same provenance discipline from [Chapter 3](03-provenance-per-finding.md), with URLs and dates where transcripts had timestamps and speakers.
- Separately, ask the model to flag any claims it is making that it is **not confident about**. This is a known-failure-mode prompt — it catches some but not all confabulation. Treat the flagged claims as high-priority to verify, and treat the unflagged claims as *maybe* confabulated too.

For the analogue ring, the move is different: ask the model to *propose* candidates given the problem shape, then you verify those candidates exist and look at them. The candidates are not the output; the candidates are the input to the actual research.

### Stage 3 — Triangulate and write up

For each product-facing claim you want in the final artifact:

1. List the sources so far — usually one at this point, from Stage 2.
2. Find a second independent source. The quickest wins: a dated review, a user/prospect mention in your own notes, a conference talk, a public announcement from the competitor.
3. For numeric claims, find a third. This is where pricing, customer counts, and revenue claims live; the bar is higher because the downstream amplification is higher.
4. Record all sources with URLs and dates in the artifact itself, not in a separate file.
5. Any claim that doesn't make the bar goes to the "signals" appendix with an explicit "unverified" tag — or gets dropped.

The output artifact is a one-to-three-page competitive note per ring, with a triangulation table for the numeric claims. It appends to the main problem-statement artifact or feeds the mod-003 brief directly, depending on the surface.

## Common competitive-sweep failures

- **The "we are the only product that does X" claim with a single source.** This is the one that embarrasses you fastest, because prospects find the counter-example in ten seconds of googling. Triangulate before claiming uniqueness.
- **Pricing "from $N"** that has aged out. Snapshot the date. Re-verify quarterly for live sales docs.
- **Analogue over-reach.** Pattern transfer from an analogue product is a *hypothesis*, not a conclusion. "Court reporters solved this with X" does not mean X works for your users; it means X is worth prototyping against.
- **The model's confident retrieval from a stale page.** A public page that hasn't been updated in two years is still "live" from the model's perspective. Dates in the snapshot catch this when you check.
- **Feature-presence claims from model priors.** "Competitor X has SSO" should come from a source URL, not from "the model knew it." If no source exists today, the claim is not sourced today.
- **Soft plagiarism.** The model happily reproduces language from the competitor's own marketing. If a sentence in your sweep sounds like it came from their homepage, it did. Paraphrase or quote-and-cite; do not launder their language as your analysis.

## Deferral to the sideways peer

Engagement-shaped deep competitive research — the kind a consultant runs against a portfolio of acquisition targets, with primary interviews, expert networks, win/loss panels — is sideways-deferred to [`ai-augmented-consultant`](https://github.com/ai-workforce-curriculum/ai-augmented-consultant-learning) (peer, level 30). This module scopes PM-weekly competitive sweeps, not month-long competitive intelligence engagements. If your sweep is starting to look like the second thing, commission it from the peer function or slow down and run it properly — not under the compressed-week assumption this module is built for.

## Summary

- Three rings: direct, adjacent, analogue. A sweep that only hits the direct ring is incomplete.
- AI helps on summary-of-public-pages, clustering, analogue discovery, difference-finding.
- AI hurts on pricing, specific-feature claims, numeric claims, product-vs-product comparison. These are exactly the claims that get repeated outward, so the bar on them is higher.
- **The triangulation rule:** every product-facing claim needs two independent sources; numeric claims need three.
- Snapshot URLs with retrieval dates; pricing and feature sets age out under you.
- The sweep artifact fits the same provenance shape as the interview and ticket artifacts — URLs and dates in place of transcript timestamps.
- Engagement-shaped deep competitive research belongs sideways to [`ai-augmented-consultant`](https://github.com/ai-workforce-curriculum/ai-augmented-consultant-learning); this module is PM-weekly scope.

Next: [Chapter 7 — Shadowing: What AI Cannot Accelerate](07-shadowing-what-ai-cannot-accelerate.md).
