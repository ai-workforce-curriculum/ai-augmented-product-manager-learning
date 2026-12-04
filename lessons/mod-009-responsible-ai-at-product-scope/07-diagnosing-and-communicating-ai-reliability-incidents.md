# Diagnosing and Communicating AI Reliability Incidents

> **Chapter 7 of 8 · Module 09: Responsible AI at Product Scope**

The AI-PM postings insist on one specific muscle: when an AI feature is misbehaving, the PM is on the critical path. Not the final diagnostician, not the incident commander, but the person who recognizes the pattern, frames it for engineering, and gets the first honest sentence out to users and stakeholders. The Accordion posting makes this explicit as "identify and communicate when an AI system isn't performing reliably."<!-- needs-research: confirm Accordion post-10 language on identifying and communicating AI reliability issues --> This chapter installs the muscle at product scope.

## Why this is a PM job

Three reasons it lands here and not somewhere else:

- **The signal is cross-functional.** A quality drop may show in support tickets, in a sales call, in a dashboard, in a user tweet. No single engineering or support team sees all the signals. The PM is the only role positioned to triangulate.
- **The communication is cross-audience.** The engineer's write-up, the risk engineer's remediation brief, the legal notification, and the user-facing message have different standards and audiences. The PM shapes the user-facing message and times the release of the rest.
- **The urgency is finite.** The first forty minutes of an AI incident are where most reputational damage either happens or is prevented. The PM who can hold the room through those minutes is the PM other teams trust.

This is not a replacement for incident response as an engineering discipline. It is the specific product-scope skills — pattern recognition, diagnostic framing, user-facing communication — the AI-PM owns within that discipline.

## The five signals of an AI reliability problem

Not every bug is an AI reliability problem. The five signals that distinguish AI reliability issues from ordinary product bugs:

### 1. Output quality has drifted without a code change

The model returns worse answers today than last week. No one touched the prompt. No one deployed. The usual explanations don't apply. Common root causes: a vendor model version swap, a retrieval-index corruption, an upstream data change, a slow-drifting input distribution.

### 2. Confidence looks fine; outcomes don't

The agent reports high confidence on its outputs; downstream user actions tell a different story. Rejection rates up, correction rates up, support complaints up. The model's internal signal and the external signal have disconnected. This is the hardest signal to catch and often the most dangerous.

### 3. A specific cohort is suddenly worse-served

Overall metrics look fine; a cohort's error rate has shifted. Often invisible until a customer or a cohort-aware dashboard surfaces it. [Mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md) builds the eval pipeline that catches this; this chapter is about the moment the alert fires.

### 4. Hallucinations with increased plausibility

The model's wrong outputs are now more convincing. Fewer hedges, more specificity, same base-rate of wrongness. Often happens after a model upgrade to a smarter model that is also more fluent on its confabulations.

### 5. Escalation volume is up for a specific trigger

The review queue's signal composition has changed. The confidence-below-threshold queue has doubled; the policy-match queue is spiking on a specific category. Something has shifted upstream and the escalation triggers are catching it before an external signal does — this is the review surface working.

Each signal is a different investigation. Confusing them wastes diagnosis hours.

## The first forty minutes

A compact playbook for the first forty minutes after a signal fires. Not a replacement for your company's incident response process — a layer on top of it for the PM's specific role.

### Minute 0–5: triage

- **Classify the signal.** Which of the five above? If none fit, this might be a conventional bug, not an AI reliability issue.
- **Scope the impact.** Rough estimate of users affected, severity per user, whether the issue is ongoing or historical. Don't aim for precision; aim for order of magnitude.
- **Call for help.** Page the `ai-risk-engineer`, the engineer who owns the surface, and (for user-impacting or regulated-case issues) the incident commander or on-call lead. For regulated-domain features ([Chapter 6](06-regulated-domain-defaults.md)), legal and the governance partner get looped in at this point, not later.

### Minute 5–20: diagnostic framing

- **State the hypothesis.** One sentence per candidate root cause. "Vendor swapped model version last night" / "Retrieval index is stale" / "Input distribution has shifted after the new user segment launched." Three hypotheses is enough.
- **Define the ruling-out tests.** For each hypothesis, the one check that would rule it in or out. Hand the tests to the engineer; your job is the framing, not the running.
- **Pull the audit trail.** A specific case from the window the issue started — the input, the output, the model version, the policy context. [Chapter 2](02-the-six-product-scope-primitives.md#5-audit-trails)'s audit trail earns its keep here. Having one concrete case in hand transforms the diagnostic conversation.

### Minute 20–40: the first communication

Three audiences; three different messages; same underlying facts:

**To the engineering team**, a technical framing:

> *"Users on the enterprise tier are reporting accuracy drops on invoice summarization starting around 02:00 UTC. We have 12 example tickets, model version per ticket in the audit log. First hypothesis is a vendor model swap at 01:50 UTC; checking prompt stability. Need eyes on retrieval index too."*

**To internal stakeholders**, a product framing:

> *"We are investigating an accuracy regression in invoice summarization affecting enterprise-tier customers, starting last night. Scoped so far: ~200 users, no evidence of PII or policy breach. Engineering is investigating; I will post an update in 60 minutes or sooner if the picture changes."*

**To affected users** (if the issue is confirmed and material), a user-facing framing:

> *"We've identified a regression in the AI-generated invoice summaries since \[time]. Summaries generated during this window may contain inaccuracies and should be reviewed against the original invoice. We are fixing it and will mark affected summaries once remediation ships. If you acted on a summary from this window, here is the appeal path: \[link]."*

The three sentences vary in audience; what does not vary is honesty about the error class, the window, and the user-side action. [The anti-patterns at the end of the chapter](#four-anti-patterns-in-user-facing-communication) are what you get when any of those three slip.

## Diagnostic framings that are productive

A PM is not the one running the diagnosis. The PM is the one framing it so the person running it does not go down the wrong path. Five framings that reliably help:

1. **"What was different in the system at the time the signal started?"** The timestamp is the single most useful datum. Vendor model versions, retrieval indexes, feature flags, cron jobs — compare the state before and after the signal.
2. **"Is this a change in the model's behavior or in the input distribution it sees?"** These have different fixes. Model-side changes get rolled back or re-prompted; input-side changes get re-cohorted, re-filtered, or re-communicated to users.
3. **"Has this failure mode been in our eval set? If not, why not?"** Every incident is a gap in evals that is now visible. The remediation should include the eval case. See [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md).
4. **"Who owns the fix, who owns the comms, who owns the eval amendment?"** Three different people most of the time. Name them in the first incident thread, not the post-mortem.
5. **"What is the user-side action we are asking for now versus post-fix?"** Not every issue requires immediate user action. Sometimes the right posture is "we are investigating; no action needed yet." Say that when it is true.

## Four anti-patterns in user-facing communication

### 1. Minimizing by vagueness

> *"We are aware of an issue affecting a small number of users. We are investigating."*

Small, which users, what issue, what should they do? The vagueness protects nobody and signals that the team does not know what is going on. Specific beats vague even when the specifics are embarrassing.

### 2. Over-promising precision in the first message

> *"The root cause is a retrieval index staleness at 02:00 UTC caused by a cron job failure. Fully resolved by 09:15 UTC."*

If any of that is wrong or changes later, the next message undermines the first. First-message precision should match certainty. The right posture: specific where confirmed, candid where uncertain.

### 3. "The AI" as a scapegoat

> *"The AI made some mistakes. We apologize."*

The AI is a product your team shipped. The failure mode is yours. Users notice when a company treats the AI as a weather system. The right posture is specific about what the system did, not anthropomorphizing it or distancing from it.

### 4. No user-side action when action is needed

> *"We have resolved an accuracy issue in invoice summaries from 02:00–09:15 UTC. No further action needed."*

If a user acted on a summary during that window, they probably do need to re-check. Say so. The embarrassment of asking the user to re-check is lower than the cost of the user discovering the error on their own three weeks later.

## When to pull legal, governance, and leadership in

Not every incident is a cross-functional convening. Three triggers that mean "pull them in now":

- **PII or data-boundary breach, confirmed or suspected.** Immediate legal and security loop.
- **An adverse decision made in a regulated category** that may need a regulator notification or an adverse-action-notice amendment. Legal and governance architect, immediately.
- **The incident has a disparate-cohort shape.** A specific cohort was systematically disadvantaged by the failure. Governance architect and the risk engineer at minimum; legal if the cohort is a protected class.

For all three, the escalation is not optional. "I'll loop them in after I understand what happened" is the wrong move; the right move is to loop them in with "I don't fully understand yet, and this is the shape of what I think might be true."

## The post-incident loop

Four artefacts a responsible-AI PM owns after the smoke clears:

1. **The post-mortem's user-impact section.** A clear, non-defensive accounting of who was affected, how, and what remediation was offered. Written for an external audience who will read it (customers who ask, trust-center page, regulator inquiry) even if first drafted internally.
2. **The eval amendment.** The failure mode now exists as an eval case. Not "we will add tests"; the specific test, the cohort, the threshold.
3. **The disclosure review.** If the incident changed what users should know about the system, the disclosure copy from [Chapter 4](04-ai-disclosure-at-the-product-surface.md) is updated. Not permanently (incidents happen); durably where the surface was misleading users about what the system does well.
4. **The commit to the next incident.** One change that would have caught this faster or contained it smaller. Tracked as a specific item with an owner and a date; otherwise the commit is theatre.

## Putting the chapter together

Incidents are the moment the primitives from Chapters 2–5 and the frameworks from Chapter 3 and the regulated-domain defaults from Chapter 6 all show whether they were real or decorative. A product that specified disclosure, audit trails, cohort monitoring, review surfaces, and appeal paths before the first incident handles the incident better. A product that specified none of them is doing all of them for the first time under pressure, usually badly.

[Exercise 04](exercises/exercise-04-incident-diagnosis-to-customer-communication-walkthrough.md) is the practice: a simulated incident walkthrough end to end.

## Summary

- The PM owns pattern recognition, diagnostic framing, and user-facing communication during AI reliability incidents. Not root-cause analysis, not fix implementation, not legal interpretation.
- Five signals distinguish AI reliability issues from ordinary bugs: quality drift without code change, confidence disconnected from outcomes, cohort regression, more-plausible hallucinations, escalation-queue composition shifts.
- A forty-minute playbook: triage (0–5), diagnostic framing (5–20), first communication to three audiences (20–40).
- Four anti-patterns in user-facing communication: vague minimization, over-precision early, AI-as-scapegoat, no user-side action when action is needed.
- Four post-incident artefacts the PM owns: user-impact section of the post-mortem, eval amendment, disclosure review, one specific prevention commit.

Next: [Chapter 8 — Carrying Responsible AI Through Roadmap Trade-offs — and What This Module Does Not Cover](08-carrying-responsible-ai-through-roadmap-trade-offs-and-whats-next.md).
