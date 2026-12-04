# Common Mistakes and What Mod-008 Does Not Cover

> **Chapter 9 of 9 · Module 08: AI-Assisted Discovery and Research Synthesis**

The chapters give you the shapes, the workflows, and the ethics surface. This closing chapter names the specific ways the craft goes wrong anyway — most of them failures of discipline rather than of the technique itself — and marks the explicit hand-offs to adjacent modules and sibling curricula.

## Common mistakes

### Running the matrix before the per-interview summaries

Tempting, because the matrix "is the output." Not actually faster, because the matrix cells end up uncited (or cited to things you haven't produced yet), and a matrix with uncited cells is a matrix you cannot defend. Order the work: summaries first, matrix second. ([Chapter 4](04-synthesizing-interviews.md).)

### Skipping the empty-cell signal

A row that fires with three of five participants and is explicitly absent with the other two is often a **segmentation signal**, not noise. Collapsing the empties into "the theme has 3/5 prevalence" discards the structure that would have told you the two silent participants are a different user. ([Chapter 2](02-the-three-artifacts.md).)

### "Based on the interviews" as a citation

The phrase is a tell. "Based on the interviews, users want a faster export" has zero provenance. A grep for "based on the interviews" / "across the participants" / "users generally" on your own draft is a thirty-second habit that catches the laziest version of this failure. ([Chapter 3](03-provenance-per-finding.md).)

### Spot-checking only the top quotes

The model confabulates more on *minor* quotes, not on dramatic ones. The vivid quotes at the top of the artifact are probably real; the two-liner support quote on a weaker theme in the middle of the matrix is where invented material hides. Spot-check at random, not top-only.

### Over-merging themes to make the matrix look clean

A matrix with three rows looks decisive. It is also almost certainly over-merged. The matrix is a working document; row count in the 8-15 range for five interviews is usually right. ([Chapter 4](04-synthesizing-interviews.md).)

### Treating ticket volume as research

High-volume themes in the ticket queue tell you what *broke*, not what the product should become. If your problem statement is derived entirely from the ticket mine, you have a retrospective product plan. Combine with the interview signal; triangulate. ([Chapter 5](05-mining-tickets-and-threads.md).)

### Single-source competitive claims

A pricing number with one source (especially one the model surfaced from its priors) is the claim your sales team will quote to a prospect who will immediately correct them. Two sources minimum for any product-facing claim; three for anything numeric. ([Chapter 6](06-competitive-sweep-and-triangulation.md).)

### Pretending an interview-only study is a workflow study

Interviews surface what people can describe; shadows surface what they do. If you did not observe the workflow, the problem statement says so — explicitly, in the counter-evidence or scope section — rather than framing the interview sample as a full-workflow study. ([Chapter 7](07-shadowing-what-ai-cannot-accelerate.md).)

### Consent-as-vibes

"We'll record if that's okay with you?" asked thirty seconds into the session is not consent; it is a yes/no that costs the participant social capital to refuse. A specific, written-first, one-page consent artifact — with named vendors, named retention, named training behaviour — is the 2026 bar. ([Chapter 8](08-interview-ethics-and-consent.md).)

### Fluent problem statement, nobody can defend it

The grand failure mode: a well-written problem statement that reads reasonable, that no reviewer stops to challenge, and that nobody could defend if asked where each claim came from. The artifact *reads* like the kind of thing a strong PM would write; it is actually what a model would write given a vague prompt. The three-chain verification pass from [Chapter 3](03-provenance-per-finding.md) is the only thing that reliably catches this.

If you take one habit from the module, take that one: **pick three claims at random; follow each one to a specific quote in a specific transcript.** If any chain breaks, the artifact is suspect.

### Benchmarking the AI-accelerated run against the Platonic version of yourself

Mod-001 named this. It applies here too. The relevant comparison is not "AI-accelerated synthesis vs. what I would have produced with two weeks and no deadline." The relevant comparison is "AI-accelerated synthesis vs. what I would have produced with three days and all the other PM work also on my desk." Measured against the realistic counterfactual, the AI-accelerated pipeline is usually a straightforward win — *if* the provenance discipline is kept.

### Over-structuring the artifacts into un-readability

The templates in this module are long because they're prescribing structure. Your actual artifacts should fit in an editor window. If your per-interview summary is four pages long, you summarised the interview instead of distilling it; compress. If your problem statement is three pages, it is a brief — hand it to [mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md) and write a one-pager.

## What this module does not cover

Mod-008 is deliberately scoped to the *synthesis* work a PM owns personally. The adjacent crafts, and where each one picks up:

### 1. IC analyst craft — SQL, notebooks, funnels, cohorts, A/B

The quantitative version of research synthesis — SQL queries, notebook analyses, cohort decomposition, A/B test design and read-out — is explicit IC analyst work. A PM at this level commissions it, reads it, and challenges it; they do not execute it as IC work.

→ **[`ai-augmented-analyst-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-analyst-learning) (level 20).**

### 2. Engagement-shaped deep research

Multi-week, multi-expert, multi-source research engagements — the kind a consultant runs against a portfolio of acquisition targets, with primary expert interviews, win/loss panels, systematic coding with inter-rater reliability — are explicitly out of scope. This module scopes PM-weekly discovery, not month-long research engagements.

→ **[`ai-augmented-consultant-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-consultant-learning) (peer, level 30).**

### 3. The eval pipeline for AI features

The *eval* discipline — written before the spec, with offline datasets, LLM-as-judge rubrics, production quality gates, and regression dashboards — is a sibling craft to research synthesis. Both are about "did we get the signal right?", one for user research and one for AI-feature behaviour.

→ **[mod-002: Team-Scale Evaluation of AI Features](../mod-002-team-scale-evaluation-of-ai-features/README.md).**

### 4. Writing the brief from the problem statement

The three artifacts this module produces (per-interview summary, cross-interview matrix, problem-statement artifact) are inputs to the brief. *How* to turn a problem statement into a brief an agent can execute against — the five-slot pattern (intent, decision boundaries, tool access, acceptance criteria, escalation path), acceptance criteria that survive a model's interpretation, the shift from spec-then-build to brief-then-prototype — is its own module.

→ **[mod-003: PRDs and Briefs as Agent Context](../mod-003-prds-and-briefs-as-agent-context/README.md).**

### 5. Responsible AI at product scope

The ethics surface in [Chapter 8](08-interview-ethics-and-consent.md) is the *discovery-scope* treatment of consent and data-handling. The *product-scope* treatment — fairness, transparency, AI-disclosure norms, NIST AI RMF literacy, EU AI Act product-level framing, how your built feature handles user-generated content — is a parallel module.

→ **[mod-009: Responsible AI at Product Scope](../mod-009-responsible-ai-at-product-scope/README.md).**

### Also deferred

- **Prototyping against the problem statement.** Once you have a pod-ready problem statement, turning it into a working prototype in hours is the practice of **[mod-004: Prototyping with AI as a PM](../mod-004-prototyping-with-ai-as-a-pm/README.md)**. Discovery and prototyping compose closely; GreenSky's "prototype before you spec" framing shows up here first.
- **Designing the agent that may be the eventual response to the problem.** If the problem statement implies an agent-shaped solution, the agent's autonomy tier, HITL surface, and escalation triggers live in **[mod-006: Agent Design — Autonomy, HITL, and Escalation](../mod-006-agent-design-autonomy-hitl-escalation/README.md)**.

## Before you move on

Do **[Exercise 01: Synthesize Five Interviews With Provenance Preserved](exercises/exercise-01-synthesize-five-interviews-with-provenance-preserved.md)** before the other three. It is the foundational pipeline — the three artifacts, the provenance chain, the verification pass — and the other three exercises (competitive sweep, ticket mining, consent script) are easier once the spine is familiar.

[Mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md) assumes you arrive with a pod-ready problem statement. If yours is still a model's fluent draft that cites no one, go back and chase the chain down — the brief downstream is only as good as the problem statement upstream.

## Summary

- Nine mistakes to watch for: most are failures of discipline (provenance, order of operations, triangulation) rather than of technique.
- The biggest failure is the fluent-but-unsourced problem statement. The three-chain verification pass from [Chapter 3](03-provenance-per-finding.md) is the cheap habit that reliably catches it.
- Mod-008 scopes PM-weekly discovery synthesis. IC analyst craft defers down to `ai-augmented-analyst`; engagement-shaped deep research defers sideways to `ai-augmented-consultant`.
- Downstream, mod-003 picks up the brief-writing; mod-004 picks up prototyping; mod-006 picks up agent design; mod-009 picks up product-scope responsible AI.

Return to the [Module 08 index](README.md).
