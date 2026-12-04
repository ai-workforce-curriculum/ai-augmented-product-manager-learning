# Exercise 01: Map One Product Feature to NIST AI RMF Functions

**Module:** [Module 09: Responsible AI at Product Scope](../README.md) · **Time:** 45–60 minutes · **Output:** a four-section mapping of one feature to the NIST AI RMF functions, plus a one-page route sheet

## Problem statement

The vocabulary from [Chapter 3](../03-governance-frameworks-at-a-vocabulary-level.md) is only useful once you have run one specific product feature through it — because that is when you discover the places you can answer specifically and the places you can only route. Reading the chapter is not the exercise; mapping a real feature is.

You are not trying to produce a compliance document. You are producing the artefact a PM can defend in a thirty-minute review conversation with the `senior-ai-governance-architect` and the `ai-risk-engineer`: *here is where this feature sits under Govern, Map, Measure, and Manage, and here are the specific questions I am handing to each of you.*

## Prerequisites

- You have read [Chapter 1](../01-why-responsible-ai-is-a-pm-competency.md), [Chapter 2](../02-the-six-product-scope-primitives.md), and [Chapter 3](../03-governance-frameworks-at-a-vocabulary-level.md). The six primitives and the four NIST AI RMF functions are the vocabulary this exercise exercises.
- You have a specific feature to work on. Pick one of:
  - A current feature you are shipping, modifying, or inheriting. This is the best case.
  - A project in `projects/` — the project briefs in this track are structured to support this exercise.
  - A public feature you can research in detail (an announced AI feature with enough public material to reason about — pick one where you can read user-facing surfaces, not only marketing copy).
- Access to your org's current responsible-AI policy or trust-center page, if one exists. If not, note the absence; the exercise still works.

## Steps

1. **Name the feature in one sentence.** What does the AI do, for whom, and what action does it enable? "An AI-drafted customer-support reply that an agent sends after a human reviews it" is one sentence. "AI-powered support" is not. Specific wins.

2. **Govern — Who is accountable, and what policies apply?** Fill in:
   - Who is the named product owner for this feature's responsible-AI posture?
   - Which internal policy or standard (if any) governs this feature? If none, note it — a missing policy is a finding, not a failure.
   - Which external framework claims does the product make? (Trust-center page, one-pager, customer-facing material.) If any, is the claim defensible against the Measure and Manage sections you will write below?
   - Who else needs to sign off before this feature launches or changes meaningfully? Legal, governance architect, risk engineer, security?

3. **Map — Scope the feature, the users, and the risks.** Fill in:
   - **Intended use.** What is this feature for? What is it explicitly not for?
   - **User populations.** Who uses it, in what cohorts? (Role, geography, language, device, access tier.) Which cohorts are the ones you most need the feature to work for? Which cohorts are the ones you are least certain about?
   - **Deployment context.** When and where in the user's workflow does it fire? Is the user on a mobile, on a browser, in an enterprise environment, in a regulated environment?
   - **Risks.** Pull the primitives from [Chapter 2](../02-the-six-product-scope-primitives.md) one at a time. For each, write one sentence on the specific risk for this feature. If a primitive is not relevant to the feature, state why — do not skip it.
   - **Assumptions.** What are you assuming the model, the retrieval, the data, or the user will do that is load-bearing for the feature working? Three is enough; write them down because they are where the failures will come from.

4. **Measure — What are you measuring, who owns it, what is the launch gate?** Fill in:
   - For each primitive you flagged in Map, what metric or evidence tells you the feature is meeting it? (Error rates per cohort, retention compliance, disclosure coverage, audit-trail sampling.)
   - Who owns each metric? This is your sideways-defer list; most of these will route to the `ai-risk-engineer` or to the eval team from [mod-002](../../mod-002-team-scale-evaluation-of-ai-features/README.md).
   - What is the launch gate for each metric? A specific threshold, not "we'll look at it."
   - What is the ongoing cadence? Daily, weekly, monthly, per model-version swap?

5. **Manage — How are risks treated, monitored, and responded to?** Fill in:
   - For each risk in Map, name the treatment: accept (with a stated reason), mitigate (how), transfer (to whom), or avoid (by changing scope).
   - What ongoing monitoring surfaces are in place? Dashboards, alerts, review queue, cohort audits.
   - What is the incident response path when a measure threshold is breached? Point to the Chapter 7 playbook.
   - What is the quarterly review commitment — who revisits the Map and Measure sections, with what cadence?

6. **Write the route sheet.** On one page, list the specific questions this mapping surfaced and who you are routing each to:
   - Questions for the `ai-risk-engineer` (sideways): typically Measure design, red-team scope, eval amendments.
   - Questions for the `senior-ai-governance-architect` (up): typically policy gaps, framework alignment claims, formal metric selection.
   - Questions for the `head-of-ai-governance` (up): typically regulated-domain posture questions, public commitments.
   - Questions for legal: typically specific statute applicability, obligation interpretation.
   - Questions for your product leadership: typically scope decisions, launch gates, roadmap trade-offs.

## Starter guidance

- **Use the vocabulary even when you are uncertain.** "This feature probably touches Article 14 (human oversight); I am routing to legal to confirm" is a better artefact than "I don't know." The exercise is about recognition and routing, not resolution.
- **Length-match to the function.** In practice, Map will be the longest section (it is where the product content lives); Govern and Manage will be short; Measure will be a precise table. Do not pad.
- **Name specific partners, not roles.** "Route to the governance architect" is a generic sentence; "route to \[name], copy \[name] from legal" is a usable artefact. If you do not know the names, the first output of this exercise is finding them.
- **Flag the gaps explicitly.** If your org does not have an AI policy, say so — a one-line finding ("no company-wide AI policy exists; feature is operating on default responsible-AI primitives") is more useful than a vague claim of alignment.
- **Stop at thirty minutes if the feature is small.** The acceptance criteria below are the bar. If a smaller feature hits them in less time, use the saved time to make the route sheet sharper.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **Feature specified in one sentence.** The one-sentence description passes the specificity test above.
- **Govern section filled.** Named owner, named policy (or gap), named external claim (or none), named sign-off list.
- **Map section filled.** Intended use, user cohorts (named, not abstract), deployment context, risks per Chapter-2 primitive (with primitives marked "not relevant" where they are, and why), three assumptions.
- **Measure section filled.** Per flagged primitive: a metric, an owner, a launch-gate threshold, a cadence. A table, not prose.
- **Manage section filled.** Per risk: a treatment choice, a monitoring surface, an incident path, and a review cadence.
- **Route sheet complete.** At least one specific question routed to each of: the risk engineer, the governance architect or head of governance, and legal. The questions are specific enough that the partner can answer them without re-reading the feature from scratch.
- **Gaps are named, not papered over.** If a policy is missing, a metric does not exist, or an owner has not been named, the artefact says so. This is the exercise's most load-bearing output.

## Stretch goals

- **Run the mapping against two features that look similar but differ on one responsible-AI primitive** (e.g., an internal-only version vs. an external-facing version of the same AI feature). Observe how the Measure and Manage sections change when the audience changes. The exercise is to feel the sensitivity of the mapping to context, not to produce two full artefacts.
- **Stage a review conversation.** Walk another PM (or a mentor) through your mapping as if you were presenting to the governance architect. Pay attention to the sentences where you catch yourself hedging — those are the sentences where the gap is.
- **Add the EU AI Act layer.** For each risk in Map, tag the article(s) from [Chapter 3](../03-governance-frameworks-at-a-vocabulary-level.md#eu-ai-act--the-articles-pms-meet) most relevant — 4, 9, 10, 14, 15, 50. Note that the tagging is for your own vocabulary practice; it is not a legal interpretation.

## Keep it

Save the filled four-function mapping and the route sheet. The mapping is reusable for this feature's quarterly review. The route sheet is the artefact you bring to the next conversation with the governance architect or risk engineer — it says, in one page, what you have handled and what you need from them. That is the muscle this exercise builds.
