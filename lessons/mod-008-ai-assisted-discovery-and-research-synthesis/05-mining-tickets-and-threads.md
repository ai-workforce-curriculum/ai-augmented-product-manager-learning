# Mining Support Tickets and Operator Threads

> **Chapter 5 of 9 · Module 08: AI-Assisted Discovery and Research Synthesis**

User interviews are the recruited signal — five participants who agreed to spend an hour with you. They are high-signal but small-N. The operational signal most PMs under-use is the fan-in from everyday channels: a quarter of support tickets, two Slack channels of operator chatter, a bag of NPS verbatims. Hundreds of data points, zero recruiting cost, already in your systems.

This chapter is the workflow for turning that signal into findings that live in the three artifacts from [Chapter 2](02-the-three-artifacts.md).

## Why this input stream is undervalued

Three reasons PMs skip it, each worth noticing:

- **It is ugly.** Tickets are short, misspelled, fragmented, and mixed with noise (password resets, duplicates, people confused about the wrong product). The interview transcript feels like real research; the ticket queue feels like janitorial work.
- **The N is overwhelming.** Reading 847 tickets for a quarter is a job you never schedule. But modern context windows comfortably fit a thousand tickets, and AI clustering turns "I will never read this" into "the model will cluster this in ten minutes and surface the top ten categories."
- **The signal is retrospective.** Tickets tell you where the product already broke — not where it should go next. That bias toward "fix what is wrong" is real. But the retrospective bias is mitigated by combining ticket mining with the forward-looking interview synthesis from [Chapter 4](04-synthesizing-interviews.md); use them together rather than instead.

The payoff is high-prevalence signal that the interview sample is too small to surface. A theme that shows up in 200 of 847 tickets is a finding that deserves a row in the matrix.

## What belongs in scope

For this module, the inputs worth mining are:

- **Support tickets** (Zendesk, Intercom, Freshdesk, HubSpot, Jira Service Management, and similar). The free-text description field, the agent's internal notes, the resolution category.
- **Internal operator threads in Slack / Teams.** Channels where frontline staff talk about what is breaking that day — `#support-firefighting`, `#enterprise-escalations`, `#onboarding-blockers`. These capture frustrations that never make it into a ticket.
- **NPS / CSAT verbatim comments.** The free-text "why" field after the score. Noisy but dense.
- **Churn survey responses.** Smaller N, higher signal per response — users who left are telling you why.
- **Sales Gong/Chorus call snippets** on recurring objections. Often the strongest signal on willingness-to-pay for a capability.

Out of scope for this module:

- **Product analytics events, funnel data, cohort analyses.** This is IC analyst craft. It defers to [`ai-augmented-analyst`](https://github.com/ai-workforce-curriculum/ai-augmented-analyst-learning) (level 20), which you commission and consume rather than run yourself.
- **Full-session replay (Heap, FullStory, LogRocket).** Same deferral. Point an analyst at it; consume their summary with the same provenance expectations you apply to anything else.

## PII scrub before anything leaves the room

Before you ship any of this raw text to an external model API, strip the personally identifiable fields. This is both a legal obligation in many jurisdictions and a durable team norm.

### What to strip

- **Email addresses, phone numbers, physical addresses.** Trivially regex-able; your DLP or data-platform team may already have a scrubber.
- **Names of individual customers** mentioned in ticket bodies ("I spoke to Sarah from acme.com"). Replace with placeholders (`[CUSTOMER_NAME]`, `[CONTACT_EMAIL]`).
- **Account-level identifiers** that trace to a specific company — account IDs, company names in B2B contexts where the customer list is confidential.
- **Payment data** (card numbers, bank details, order totals that could map to a specific customer). Even partial PANs are regulated.
- **Health data** in any product that touches it. HIPAA and its international equivalents extend to processing for research.
- **Credentials or secrets** that got pasted into tickets. Scrub and, separately, flag the security incident.

### What you keep

- The **anonymised customer segment** (enterprise / SMB / consumer; region; plan tier). This is the signal that makes segmentation possible.
- The **account age and lifecycle stage** at the time of the ticket. Trial users and three-year customers report different problems.
- The **ticket metadata** (opened date, resolution category, agent escalation flag, re-open count). These are facts about the ticket, not about the person.
- The **free-text description, scrubbed.** This is the signal you came for.

### How to do it honestly

- **Deterministic scrubber first.** Regex-based for structured PII (emails, phones, card patterns). A quick Python script, or your platform's built-in function. This catches 80% of the cases at near-zero cost.
- **LLM-based scrubber second**, for the long tail (names in free prose, references to specific customers). Run a pass that explicitly asks the model to flag any remaining PII and replace it with a placeholder. Review the diff.
- **Sampled human spot-check.** Pick 20-30 scrubbed tickets at random before the batch moves anywhere. If any PII is still in there, the scrubbers aren't done.
- **Vendor data-handling check.** Which model API you call matters. "No training on your inputs" and "zero-day data retention" are not defaults everywhere; check the terms before this batch of data reaches the API. For sensitive data, use a provider with a zero-retention commitment or run through a provider route that's inside your boundary (enterprise plans with Anthropic, Azure OpenAI, AWS Bedrock, and similar offer this).<!-- needs-research: confirm current data-retention defaults across major providers before citing specific products in the solutions repo -->
- **Document it.** Keep the scrubbing script, the prompt used, and the sample check in the project folder. Six months from now you will not remember what the scrubber did. [mod-009's responsible-AI framing](../mod-009-responsible-ai-at-product-scope/README.md) picks this up at product-wide policy scope.

## The ticket-mining workflow

Three stages, same spine as [Chapter 4](04-synthesizing-interviews.md): cluster, summarise, synthesize.

### Stage 1 — Cluster

Feed the scrubbed ticket bodies to the model and ask for 8-15 clusters, each described by (a) a one-line theme and (b) a set of representative ticket IDs that belong to it. Insist on:

- **Themes in the customers' own words**, not product-team vocabulary. "The password reset email never arrives" is a theme; "authentication flow friction" is not — it is a model-smoothed version of the theme.
- **Per-cluster count and representative IDs.** "This cluster contains 73 tickets; representative IDs: TKT-1821, TKT-2004, TKT-2317, ..." — so you can spot-check ten random tickets per cluster and judge cluster coherence.
- **A residual bucket.** Not everything clusters. A good clustering pass will return 10-20% of tickets as "doesn't fit a cluster"; that residual is often where the next wave of issues is hiding.
- **No meta-clusters.** Reject clusters like "miscellaneous UX issues" — split them. The whole point of this exercise is specificity.

Spot-check: open five random tickets from each of the three largest clusters. Do they genuinely fit the theme? If one cluster has a 30% error rate, it needs to be re-clustered or split.

### Stage 2 — Per-cluster summary

For each cluster, produce a per-cluster artifact analogous to the per-interview summary from Chapter 2. Fields:

- Cluster theme in one line.
- Cluster size (N tickets; % of total).
- Representative verbatim quotes with ticket IDs — 3-5 of them, picked for range.
- Workarounds the customers describe themselves.
- Workarounds the support team is using today (from internal notes, if you included them).
- Resolution category distribution — "47% resolved by a config change; 32% escalated to engineering; 21% closed with no reply."
- Trend over the quarter — rising, flat, falling. This is the one signal tickets add that interviews don't.
- Segments represented — which plan tiers, regions, lifecycle stages.

### Stage 3 — Fold into the matrix and problem statement

Each cluster becomes a potential row in the cross-interview matrix (or a row in a parallel ticket-cluster matrix, if the two signals should stay visually distinct in your project). The provenance format is the same discipline from [Chapter 3](03-provenance-per-finding.md), just with ticket IDs and URLs instead of transcript timestamps:

> *Theme: "The password reset email never arrives" — 73 tickets this quarter (8.6% of volume); representative: TKT-1821, TKT-2004, TKT-2317; verbatim: "Tried three times, nothing in inbox, nothing in spam, had to open a support ticket." (TKT-1821); trend: rising over the quarter; segment: 61 of 73 on free plan.*

A ticket-sourced theme that triangulates with an interview-sourced theme is a strong signal — two different populations, two different sampling methods, same finding. A ticket-sourced theme that contradicts the interview sample is not noise; it is often a segmentation signal (the ticket volume is coming from a user you did not interview).

## Slack-thread mining

Operator chatter has a shape worth treating separately from ticket bodies. Two things are different:

- **The author is an internal operator, not the customer.** You are getting the support engineer's phrasing of what the customer said. Useful but second-hand. Cite accordingly: *"Internal-operator paraphrase (Author-SupportEng-2, 2026-10-18)"* rather than attributing to the customer directly.
- **The signal is faster-moving.** A Slack thread on "we're getting a lot of complaints this week about X" is more reactive than a ticket queue; useful for surfacing acute issues, less useful for long-tail prevalence.

Mining approach: pull the last quarter from the relevant channels, scrub PII (customer names in prose), ask the model to summarise by thread and then cluster the thread-summaries. The output is a smaller and noisier matrix than the ticket one; use it to calibrate prevalence trends on the ticket themes, not to generate new themes from scratch.

## NPS / churn / sales-call verbatims

Each of these input streams has a wrinkle:

- **NPS verbatims.** Keep the score next to the comment. "This is frustrating" from a 9 is a different signal than from a 2. The score is the segmentation column.
- **Churn survey responses.** Smaller N, higher signal, highly motivated respondents. Treat each response like a mini-interview; the per-interview template from Chapter 2 is often overkill but the provenance discipline is the same.
- **Sales-call snippets.** The signal is strong for objections and competitive positioning, and these calls are often where you learn the willingness-to-pay story. They do *not* give you workflow detail; do not try to build a workflow description from sales calls.

## What the ticket mine is bad at

Honest limits. Tickets tell you what *broke*, not what the user wishes existed. Opportunities that don't produce complaints (because users don't know the thing they're missing) will not show up. Novel-product discovery needs interviews and shadowing, not ticket mining.

Tickets also under-represent the quiet users. If a user is too polite to complain, hits the limit of their tolerance, and churns silently, their signal is in the churn survey (if they answer it) or the retention funnel — not in the ticket queue. Ticket mining skews toward the vocal segments.

Use the ticket signal for prevalence on known problems. Use the interviews and shadowing for the problems nobody has reported yet.

## The matrix with multiple sources

Once you have interview themes and ticket clusters and (optionally) Slack signals, the cross-interview matrix becomes a cross-*source* matrix. Columns: `Interview sample · Ticket volume · Slack chatter · Churn surveys · Sales-call objections`. Rows: themes. Cells: citations.

A row that fires across all five sources is a problem that has outlived any sampling method you tried. That is what you want the problem statement built on.

## Summary

- Tickets, Slack, NPS, churn, and sales-call verbatims are the operational signal most PMs under-use because the inputs are ugly and large-N. AI makes them tractable.
- Scrub PII with a deterministic pass + an LLM pass + a sampled human spot-check *before* anything leaves the room; check vendor data-retention terms.
- Workflow: cluster → per-cluster summary → fold into the matrix. Same provenance discipline, ticket IDs in place of transcript timestamps.
- Tickets tell you where the product broke, not where it should go. Combine with interviews and shadowing, not instead of them.
- Triangulation across interview + ticket + Slack is what turns a theme into a defensible problem statement.
- IC-level analytics work (funnels, cohorts, A/B) defers down to [`ai-augmented-analyst`](https://github.com/ai-workforce-curriculum/ai-augmented-analyst-learning).

Next: [Chapter 6 — Competitive Sweeps and the Triangulation Rule](06-competitive-sweep-and-triangulation.md).
