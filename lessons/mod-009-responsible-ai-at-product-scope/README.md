# Module 09: Responsible AI at Product Scope

> **Role:** AI-Augmented Product Manager · **Level:** L30 · **Prerequisites:** [Module 00](../00-your-relationship-to-the-model/README.md), [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md), [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md)

The question this module answers is: **what does an AI-Augmented Product Manager actually own on the responsible-AI surface, and what do they route to a specialist?** The answer is a bounded working-literacy — enough to make the right product calls on fairness, transparency, privacy, bias, audit trails, and explainability, and enough to recognize the framework vocabulary (NIST AI RMF, EU AI Act, ISO/IEC 42001) when it appears in enterprise deal conversations. Not full governance craft — that is deferred to `senior-ai-governance-architect` (L50), `head-of-ai-governance` (L60), and sideways to `ai-risk-engineer` (your peer at L25).

This is a load-bearing module for the role. The AI-PM job postings that mention regulated domains (fintech, higher education, healthcare, enterprise) make responsible-AI literacy a baseline, not a bonus. A PM who freezes at an EU AI Act Article number or a NIST AI RMF function name is slow in the enterprise deal cycle and a liability on the review call.

**Estimated effort:** 12 hours (eight chapters + four exercises)

## Learning objectives

By the end of this module you will be able to:

1. Name and apply the six product-scope responsible-AI primitives — fairness, transparency, privacy, bias detection, audit trails, explainability — at paragraph-per-primitive depth in a PRD.
2. Recognize the governance framework vocabulary PMs meet in enterprise deals: NIST AI RMF 1.0 (Govern / Map / Measure / Manage), the GenAI Profile (AI 600-1), EU AI Act (Articles 4, 9, 10, 14, 15, 50), and ISO/IEC 42001 — and route interpretation to the right partner.
3. Install an AI-disclosure norm at the product surface — pre-interaction, in-interaction, post-interaction, and invisible-but-consequential — with specific copy, not vague marketing.
4. Design opt-out and human-review surfaces as responsible-AI primitives, not UX nice-to-haves, including when autonomy tiers 1 and 3 are off the table.
5. Shift defaults appropriately for regulated domains (fintech, higher ed, healthcare, enterprise) — launch gates become binary, autonomy constrains, explainability becomes obligation, audit trails become discoverable.
6. Run the first forty minutes of an AI reliability incident: triage, diagnostic framing, first communication to three audiences, and the four post-incident artefacts.
7. Hold a defensible responsible-AI position through three recurring roadmap trade-offs — ship date vs. eval maturity, feature expansion vs. provenance coverage, autonomy expansion vs. audit-trail readiness.
8. Route governance questions correctly on first contact — up to `senior-ai-governance-architect`, up to `head-of-ai-governance`, or sideways to `ai-risk-engineer`.

## Chapters

| # | Chapter | What it covers |
|---|---|---|
| 1 | [Why Responsible AI Is a PM Competency](01-why-responsible-ai-is-a-pm-competency.md) | The bounded scope of the PM's responsibility; three deferral directions; what this module installs and does not install. |
| 2 | [The Six Product-Scope Primitives](02-the-six-product-scope-primitives.md) | Fairness, transparency, privacy, bias detection, audit trails, explainability — each with a product-scope manifestation and a route question. |
| 3 | [Governance Frameworks at a Vocabulary Level](03-governance-frameworks-at-a-vocabulary-level.md) | NIST AI RMF 1.0 and GenAI Profile, EU AI Act Articles 4/9/10/14/15/50, ISO/IEC 42001 — recognition, not interpretation. |
| 4 | [AI Disclosure at the Product Surface](04-ai-disclosure-at-the-product-surface.md) | The three questions, four surfaces, four anti-patterns, and the reusable PRD brief. |
| 5 | [Opt-Out and Human Review as Responsible-AI Primitives](05-opt-out-and-human-review-as-responsible-ai-primitives.md) | When review is load-bearing; four categories where tier 1 and tier 3 are off the table; cohort audit, appeal path, reviewer explainability. |
| 6 | [Regulated-Domain Defaults](06-regulated-domain-defaults.md) | The four shifts (gates, autonomy, explainability, audit trails) and quick-references for fintech, higher ed, healthcare, enterprise. |
| 7 | [Diagnosing and Communicating AI Reliability Incidents](07-diagnosing-and-communicating-ai-reliability-incidents.md) | Five signals, a forty-minute playbook, three-audience first communication, four anti-patterns, four post-incident artefacts. |
| 8 | [Carrying Responsible AI Through Roadmap Trade-offs — and What This Module Does Not Cover](08-carrying-responsible-ai-through-roadmap-trade-offs-and-whats-next.md) | Three recurring trade-offs, the defense pattern, the full routing map, explicit deferrals. |

## Exercises

- **[Exercise 01: Map one product feature to NIST AI RMF functions](exercises/exercise-01-map-one-product-feature-to-nist-ai-rmf-functions.md)** — take a real or simulated product feature and map it to the four NIST AI RMF functions with specific artefacts under each. *45–60 minutes.*
- **[Exercise 02: Write the AI disclosure copy for one user surface](exercises/exercise-02-write-the-ai-disclosure-copy-for-one-user-surface.md)** — fill the Chapter 4 disclosure brief end to end for a specific user surface and get it reviewed. *45–60 minutes.*
- **[Exercise 03: Design the opt-out flow for one AI feature](exercises/exercise-03-design-the-opt-out-flow-for-one-ai-feature.md)** — spec the opt-out path, prove it is non-degraded, and run the persistence test. *45–60 minutes.*
- **[Exercise 04: Incident diagnosis to customer communication walkthrough](exercises/exercise-04-incident-diagnosis-to-customer-communication-walkthrough.md)** — a timed, simulated incident from signal detection through the first user-facing message. *60–90 minutes.*

## Resources

See **[resources.md](resources.md)** for citable references used across the chapters — framework documents, standards, and the primary sources behind each cited claim.

## Before you move on

The module is designed to be revisited as a reference: the framework vocabulary in Chapter 3 is the one PMs forget between enterprise deal conversations, and the trade-off and routing map in Chapter 8 is the one that gets tested whenever the quarter tightens. Do the four exercises once; keep the chapters at hand for the next procurement questionnaire.

Next in the track: [mod-010: Cross-Functional Partnership with AI Builders](../mod-010-cross-functional-partnership-with-ai-builders/README.md), which picks up the "work well with the risk engineer and the governance partner" thread as a general partnership skill.
