# Exercise 03: Author Engineer-Agent Collaboration Norms for Your Pod

**Module:** [Module 10: Cross-Functional Partnership with AI Builders](../README.md) · **Time:** ~2 hours · **Output:** a one-page pod agent-use norms doc, two reply drafts to anticipated pushbacks, and three past-or-plausible incidents tying each norm to a specific failure

## Problem statement

[Chapter 6](../06-engineer-agent-collaboration-norms.md) names four slots a pod needs explicit norms on — context given to coding agents, review tiers, evidence of correctness, disclosure — and argues the PM is the right role to run the pen on them. This exercise asks you to write that one-pager for *your* pod (or a realistic pod if you are learning the role without a live one), defend it against two pushbacks you should expect, and tie each norm to a specific incident that argues for its existence.

The deliverable is a document you could print and pin in your pod's Slack #engineering channel tomorrow morning. If you are learning without a live pod, the deliverable is still usable at your next employer with a one-sentence adaptation.

The goal of the exercise is less the one-pager and more the realisation that *every* norm on it is a trade-off between velocity and risk, and the trade-off is yours to defend in retro.

## Prerequisites

- You have read Chapters [1](../01-what-this-module-adds-to-generic-cross-functional-craft.md)–[6](../06-engineer-agent-collaboration-norms.md) of this module. Chapter 6 is the primary source; Chapters 2 and 4 provide the role and sprint context.
- You have run [mod-001 Exercise 01](../../mod-001-the-delegation-decision/exercises/exercise-01-run-the-delegation-rubric.md) at least once. The engineer-agent norms are a scale-up of the per-task delegation habit to the pod; the rubric instinct will show up here.
- You have at least chapter-summary familiarity with [mod-003](../../mod-003-prds-and-briefs-as-agent-context/README.md) (five-slot brief is the context norm's canonical shape) and [mod-009](../../mod-009-responsible-ai-at-product-scope/README.md) (the disclosure norm's upstream).
- You have a pod to write for. If live: use it. If not: specify a plausible pod in two sentences (size, roles, product). *"Five-person pod building a support-ticket triage agent for a B2B SaaS. One ML engineer, two applied AI engineers, one data scientist, one designer. PM (me) and tech lead co-leading."*

## Steps

1. **Capture the pod's current unstated norms.** Before you write new ones, write down the ones that already exist. What do engineers on your pod actually do today when they use Claude Code / Cursor / Devin / the agent they use? How much context do they paste? How much review do PRs get? When has an agent-authored PR been treated differently from a human-authored one? If you do not know, this is itself the first finding — write that.
2. **Author the one-page norms document.** Use the template in [Chapter 6](../06-engineer-agent-collaboration-norms.md#the-one-pager) as a starting shape, but rewrite it so every line is specific to your pod. Names of agents in use, specific file paths that count as sensitive, specific eval sets that are "paired," the reviewer roles by title not by concept. Vague norms fail acceptance; specific norms are the point.
3. **Tie three norms to three incidents.** Pick three specific norms from your one-pager. For each, write a two-to-four-sentence incident — real if you have one, plausible if you do not — that the norm would catch. The incident is the pod's answer when the norm feels like overhead. Examples: *"A prompt change to the escalation router shipped as 'standard tier' and quietly disabled the high-severity escalation on billing disputes for a week — caught by a customer, not by us. The paired-eval-run norm would have caught this at merge."*
4. **Write the first two anticipated pushbacks.** In the first retro on these norms, two engineers will push back. Write the two most likely pushbacks (e.g. *"high-scrutiny tier is slowing us down"*, *"the context norm is overkill for simple refactors"*, *"disclosure in commits feels like finger-pointing"*), and write your reply to each — not as a boss, as a co-author. Use the Chapter 6 move: loosen with eval evidence, not with fatigue. Scope the norm rather than deleting it where possible.
5. **Author the "when wrong ships" plan.** From [Chapter 6](../06-engineer-agent-collaboration-norms.md#when-an-engineer-ships-something-wrong-that-an-agent-wrote): write the pod's response plan for the first time an agent-authored PR ships a bug. Four sentences: (a) treat it as an engineer-error-not-an-agent-error, (b) identify which norm failed, (c) adjust the norm with evidence, (d) do not retreat from agent use. This paragraph goes on the norms doc below the four slots.
6. **Dry-run with a co-author.** Share the doc with the pod's tech lead (real or imagined). What is the first line they push back on? Write the pushback and your revised line. This step is where the doc stops being a solo artefact and becomes a pod-owned one.

## Starter guidance

- **Resist the generic version.** A norms doc that could apply to any pod is unlikely to get defended in retro. Your doc should mention the agents your pod actually uses, the eval sets your pod actually runs, the file paths that are actually sensitive in your repo (or the fictional pod's equivalent). Specificity is defensibility.
- **The context norm is where most incidents hide.** The "we didn't give the agent the paired eval set before the prompt change" miss is an easy one to write a norm against. The "we didn't give the agent the full acceptance criteria" miss is harder to write a norm against but produces more trouble. Err on the side of specifying context slots the pod sometimes forgets.
- **The review tiers should be few and readable.** Chapter 6 uses three (high-trust / standard / high-scrutiny). Don't invent a fourth; do not reduce to two. The three-tier shape is where the trade-off is readable without a flowchart.
- **The evidence-of-correctness norm is the one engineers find most frustrating and the one PMs find most load-bearing.** The "can the engineer explain the change end-to-end without reading it" test is specifically designed to be awkward. Keep it; the awkwardness is doing the work.
- **For step 4, write the pushback as sincerely as you would make it yourself.** The straw-man version ("engineers want to skip review") is not the pushback that will actually show up in retro. The real pushback is usually a specific, well-reasoned local win being blocked by a norm whose incident the engineer has not seen.
- **For step 5, make sure the "do not retreat from agent use" line survives the first draft.** PMs reading this after a bad PR often cut that line and make the norms doc read like a ban. The leverage is real; the norm gaps are fixable; keep both.

## Acceptance criteria

You have completed this exercise if all of the following hold:

- **Current-state captured.** Step 1 is a specific one-paragraph read of what the pod does today, with at least one named gap or confusion point.
- **Specific one-pager.** The doc names the agents the pod uses, the eval sets that are "paired," the file paths that are sensitive, and the reviewer roles by title. No line reads like it could have been written for a different pod with a find-and-replace.
- **Three norm-to-incident ties.** Each norm (from the three you picked) is attached to a real or plausible incident, in 2–4 sentences, that the norm would have caught. The incident names the slice, the shape of the miss, and the mechanism by which the norm catches it.
- **Two pushbacks with replies.** The pushbacks are plausible (not straw-man); the replies loosen or scope the norm with evidence rather than reasserting authority. At least one pushback results in a norm adjustment, not a flat "no."
- **"When wrong ships" paragraph.** Present on the doc. Names all four moves from Chapter 6. The "do not retreat from agent use" line is explicit.
- **One co-author pushback captured.** Step 6 produces at least one concrete line edit or scope change from the tech-lead dry-run (real or imagined-well). If your dry-run produced zero changes, you either have an extraordinarily well-aligned tech lead or you skipped the step.
- **Readable in under five minutes.** The one-pager is actually a page. If it is two pages, cut to one.

## Stretch goals

- **Instrument the norms.** Pick one norm (say, the paired-eval-run requirement). Design a lightweight measurement — is every AI-feature PR actually running the paired eval? Add a PR template checkbox, a CI check, or a weekly audit. Make the norm's observance visible without the PM having to spot-check.
- **Run the norms past the governance partner.** If your org has AI Governance ([mod-009](../../mod-009-responsible-ai-at-product-scope/README.md)), share the one-pager and ask: does any slot concern you? This is the "AI-use policy for governance/legal" surface the norms disclosure line points at. Their first concern is usually the audit trail.
- **Write the retro version.** Imagine three months in. The norms have been in force; two have been loosened; one has been tightened. Write the retro paragraph: what happened, what evidence drove the change, what is next. This forces you to build the norms as something that evolves, not a one-shot artefact.
- **Compare with the mod-001 delegation rubric.** The engineer-agent norms are a team-scale version of the personal delegation habit. Where do they agree? Where do they diverge? One norm that is often different at team scale than personal: the "trust-norm" axis is less about personal calibration and more about peer-review surfaces.

## Keep it

Save the one-pager. If you have a pod, bring it to standup next week — not as a decree, as a draft the pod will edit. If you are learning without a pod, keep the one-pager in your portfolio; it is a specific, defensible artefact that answers the interview question *"how do you manage AI-augmented engineering on a team?"* better than most answers you will give in the moment.

After three months of the norms being in force (real or imagined), re-run the exercise. Which norms got loosened? Which got tightened? Which got dropped because they never caught anything? The second-run artefact is closer to a mature pod's actual working agreement than the first — which is how you know the exercise is doing its job.
