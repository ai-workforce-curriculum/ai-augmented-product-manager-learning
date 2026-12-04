# Exercise 03: Support-Ticket Mining to Problem Statement

**Module:** [Module 08: AI-Assisted Discovery and Research Synthesis](../README.md) · **Time:** 2 hours · **Output:** a scrubbed ticket dataset, a cluster artifact with per-cluster summaries, and a one-page problem statement derived from the ticket signal

## Problem statement

Support-ticket queues are the operational signal most PMs under-use. The input is ugly and large-N; the signal is dense; the AI accelerates the clustering move that used to require a day of manual coding. By the end of this exercise you have turned a quarter's worth of raw tickets (or a realistic simulated equivalent) into a clustered artifact and a one-page problem statement — with PII scrubbed before anything left the room and provenance preserved all the way through.

The exercise is not just "cluster some tickets with AI." It is the full [Chapter 5](../05-mining-tickets-and-threads.md) pipeline: scrub, cluster, per-cluster summarise, fold into a matrix row, and distil to a problem statement — in a shape [mod-003](../../mod-003-prds-and-briefs-as-agent-context/README.md) could act on.

## Prerequisites

- You have read [Chapter 5: Mining Support Tickets and Operator Threads](../05-mining-tickets-and-threads.md). The PII-scrub and vendor-data-handling expectations are not optional.
- The three-artifact spine from [Chapter 2](../02-the-three-artifacts.md) and the provenance discipline from [Chapter 3](../03-provenance-per-finding.md) apply here; ticket IDs replace transcript timestamps as the provenance anchor.
- You have access to a ticket dataset. Options in rough order of preference:
  - A real export from your organisation's support platform, **approved by whoever owns data access**. The PII scrub is mandatory before anything leaves the local environment.
  - A dataset you generate from a public product's forum/Discord/GitHub-issues queue — treat it as "tickets" with the same discipline.
  - A simulated dataset of 200-500 synthetic tickets you generate for a real public product. State the simulation explicitly in the final problem statement's scope section.
- You have a model with sufficient context window to handle batches of 50-200 tickets at once (modern frontier models all qualify).
- You have a Python/JS environment or a spreadsheet tool for the scrubbing scripts.

## Steps

### 1. Scope and dataset prep (15 minutes)

- Decide the surface: one product area, one time window (one quarter), one segmentation axis (plan tier, geography, lifecycle stage) you care about.
- Export the ticket data into a flat file. Minimum fields per ticket: ticket ID, opened-date, status, resolution-category, free-text body, agent internal notes (if available), customer segment / plan tier.
- Keep the row count in the 200-1000 range for this exercise. Fewer than 200 and the clustering is anecdotal; more than 1000 and the exercise bloats beyond its time budget.

### 2. PII scrub (20 minutes)

Run the three-pass scrub from [Chapter 5](../05-mining-tickets-and-threads.md#how-to-do-it-honestly):

- **Pass A — deterministic.** Regex-based pass for emails, phone numbers, card-number patterns, physical addresses. Replace with placeholders (`[EMAIL]`, `[PHONE]`, `[PAN]`).
- **Pass B — LLM.** Feed the scrubbed-so-far dataset in batches to the model, asking it to flag and replace any remaining PII (names in free prose, references to specific customers, confidential identifiers). Review the diff before accepting.
- **Pass C — sampled human spot-check.** Pick 20-30 scrubbed tickets at random and read them in full. If any PII survived, iterate on Pass A/B.
- Document the scrubbing: script versions, prompts used, sample-check findings. This is the data-handling note from [Chapter 8](../08-interview-ethics-and-consent.md) in an operational form.
- Confirm your model vendor's retention terms before Pass B runs. Zero-retention and no-training-on-input are not defaults everywhere.<!-- needs-research: confirm current retention defaults for major providers before citing specific products in the solutions repo -->

### 3. Cluster (30 minutes)

- Feed the scrubbed ticket bodies to the model in batches, asking for 8-15 clusters.
- Each cluster: one-line theme in the customers' own words (not product-team vocabulary), count, representative ticket IDs.
- Explicitly ask for a residual bucket of tickets that don't fit a cluster. A healthy clustering pass puts 10-20% of tickets in residual; zero residual means the model over-merged; 50%+ residual means the clustering is too narrow.
- Reject meta-clusters ("miscellaneous UX issues"). Split or drop.

**Spot-check (10 minutes):** For each of the three largest clusters, open five random tickets by ID and read them. Does the theme fit? If a cluster has >30% misfit, re-cluster.

### 4. Per-cluster summaries (30 minutes)

For each cluster, produce an artifact with:

- Cluster theme in one line.
- Cluster size (N tickets; % of total queue).
- 3-5 representative verbatim quotes with ticket IDs. Pick for range, not vividness.
- Workarounds described by customers themselves.
- Resolution-category distribution — what % resolved by config change vs. escalated to engineering vs. closed with no reply.
- Trend across the quarter — rising, flat, falling. Model can compute by month.
- Segment skew — which plan tiers / regions / lifecycle stages the cluster over-indexes to.

### 5. Draft the problem statement (20 minutes)

Pick **one cluster** (not all of them) that you believe represents the strongest problem candidate. Draft a one-page problem statement using the Chapter 2 template:

- One-sentence problem statement, specific about segment and pain.
- For / Not for.
- Evidence citing the chosen cluster and the ticket IDs.
- Counter-evidence — other clusters that pull against this problem statement, or segment skews that complicate it.
- What this is NOT claiming.
- What would change this.

### 6. Short reflection (5 minutes)

Half a page:

- Which ticket-cluster failures from [Chapter 5](../05-mining-tickets-and-threads.md) did you actually hit? (Over-merging, meta-cluster, model-smoothed theme language, missed residual, etc.)
- Did the ticket-mine problem statement surface anything you didn't see from interviews or didn't expect? If yes, name it specifically.
- What is the single thing a parallel interview sample would need to confirm before this problem statement is pod-ready?

## Starter guidance

- **Treat Pass A as cheap insurance.** The deterministic scrubber takes 10 minutes to write and catches most of what matters. Running Pass B without Pass A is wasteful (the model is doing regex at LLM prices); running Pass A alone leaves the long-tail PII through.
- **Keep the ticket ID index intact.** Every quote in every cluster needs to trace back to a specific ticket. Your file layout should make this a one-click lookup.
- **Themes in customers' own words.** The model will phrase themes as "authentication flow friction." The customer phrased it as "I can't log in." The second one is the theme; the first is model smoothing. Prefer verbatim framing where possible.
- **Trend direction matters more than absolute volume.** A cluster of 30 tickets that doubled over the quarter is often more actionable than a cluster of 200 that's been flat for years. The flat 200 is likely table-stakes dissatisfaction you've already decided not to prioritise; the rising 30 is new signal.
- **Don't force a problem statement from a weak cluster.** If none of your clusters support a defensible problem statement — the evidence is thin, the segmentation is too wide — say so. "Ticket mine did not surface a pod-ready problem; here is what I'd triangulate with next" is a valid output.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **A scrubbed dataset exists** with PII replaced by placeholders, and a short data-handling note documenting what was scrubbed, with which tools, and the spot-check findings.
- **A clustered artifact exists** with 8-15 clusters, each with a one-line theme in customers' own words, a count, and representative ticket IDs. A residual bucket is explicitly named with its size.
- **Per-cluster summaries exist** for at least the top 3 clusters, each with verbatim quotes (with ticket IDs), workarounds observed, resolution-category distribution, trend direction, and segment skew.
- **A one-page problem statement exists** derived from one cluster, following the Chapter 2 template with all sections populated including counter-evidence, scope exclusions, and "what would change this."
- **Every claim in the problem statement cites a specific ticket ID or a specific cluster-summary row.** Grepping for "tickets suggest" / "a lot of users said" / unspecified plural references returns zero hits.
- **At least one spot-check caught a miscluster** during step 3. If zero misclusters were caught, your spot-check was superficial.
- **The reflection names one specific insight the ticket mine surfaced** that the interview-only approach from Exercise 01 would likely have missed.

## Stretch goals

- **Join with the interview matrix from Exercise 01.** Add a "ticket volume" source column to the cross-interview matrix. Which interview themes triangulate with ticket-queue themes? Which fire in one source and not the other? Document the segmentation-signal rows that emerge.
- **Add Slack chatter.** If you have access to internal operator channels, pull one quarter from the relevant Slack channels, scrub, cluster, and compare to the ticket clusters. Note where the operator chatter leads the ticket volume (operators often see problems before customers open tickets).
- **Build the tiny provenance-check script.** Write a 30-line script that, given a problem-statement artifact and the ticket dataset, verifies every cited ticket ID exists and the quoted text is a literal substring of the ticket body. This makes the provenance check mechanical and catches invented ticket IDs the way a transcript check catches invented timestamps.
- **Run the ticket mine twice with different cluster counts.** Once with "8-10 clusters", once with "15-20 clusters". Compare. The coarser pass is more actionable for the problem statement; the finer pass sometimes reveals sub-themes that are the actual actionable unit. Note what each pass surfaced that the other missed.
- **Draft the next discovery move.** The ticket mine often points to exactly the interview you need to run next. From the clusters, name one specific type of participant to recruit and three specific questions to ask them. That's the brief for the follow-up round.

## Keep it

The clustered artifact and the scrubbed dataset are reusable. The clustering may stay stable for weeks or shift materially as the next quarter's tickets come in; re-running the pipeline on a recurring schedule (quarterly for low-velocity surfaces, monthly for high-velocity ones) is where the compound value lives.

The data-handling note is the artifact an auditor or privacy officer will ask for. Keep it tidy — six months from now when a customer emails to withdraw consent for research use of their tickets, this is the file that lets you find and redact every artifact derived from their data.
