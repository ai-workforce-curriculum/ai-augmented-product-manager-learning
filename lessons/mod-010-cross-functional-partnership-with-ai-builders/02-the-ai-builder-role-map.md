# The AI-Builder Role Map

> **Chapter 2 of 9 · Module 10: Cross-Functional Partnership with AI Builders**

Before you can translate for AI builders you have to know who they are. "Work closely with the engineers" fails as a prompt the moment the pod contains four roles who think about the problem in four different vocabularies. This chapter is a working map of the roles you partner with, what each one is trying to minimise, and what a good brief from you looks like to them.

## Why the map matters

The generic PM mistake is to treat the pod as one audience. The ML engineer wants to know the eval set and the deployment constraints; the applied AI engineer wants the tool surface and the escalation path; the data scientist wants the raw signal and the labelling plan; the forward-deployed engineer wants the customer environment and the integration shape. Hand all four of them the same PRD and three of them will be rightly frustrated that the artefact does not address their decision.

You do not need to produce four PRDs. You need to know which slot in one PRD each role is reading, and you need to be able to meet each of them in their vocabulary when they walk to your desk with a question.

The six roles below cover the pod shape at firms large enough to specialise. Smaller shops collapse several into one engineer — but the *decisions* still exist, and the builder playing two roles is still trading them off against each other. Your job is to see the trade-off even when the org chart has flattened it.

## The six roles you partner with

### ML engineer

**What they build.** Training pipelines, fine-tunes, distillations, in-house models, and the data flywheel that feeds them.

**What they are trying to minimise.** Loss on held-out evaluation sets, variance across slices, drift after deployment, cost of a training run.

**How they think about your ask.** "Can you give me a target metric, a held-out eval I can score against, and the slices I need to not regress on?"

**What a good brief from you looks like.** A target metric with a floor, not a ceiling. A held-out eval set (or a plan for one — see [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md)). Slice definitions where regression is unacceptable (regulated verticals, high-paying customers, high-stakes queries). Deployment constraints: latency, cost per request, infrastructure limits.

**Where the partnership breaks.** You bring a vibes-based success criterion ("make it better at reasoning") instead of a scorable one. Or you bring the eval only at the end and discover the model has been optimising for the wrong thing for two sprints.

### Data scientist

**What they build.** The analytical layer under a product — causal reads of behaviour, A/B test design for probabilistic systems, the dashboards that separate "model drifted" from "user population drifted."

**What they are trying to minimise.** Noise in the signal, bias in the measurement, false-positive and false-negative rates on the thing you are about to launch on.

**How they think about your ask.** "What is the decision this analysis is going to be used for, and what level of confidence does that decision actually need?"

**What a good brief from you looks like.** The downstream decision in one sentence. The time-to-decision constraint. The baseline you are comparing against. The known confounders you can name off the top of your head.

**Where the partnership breaks.** You ask for a number without the decision context and get a number you cannot act on. Or you ask for a number too fast and get one with confidence intervals wide enough to say nothing.

### Forward-deployed engineer (FDE)

**What they build.** The last-mile integration layer between the AI product and a named customer's environment. Custom connectors, bespoke evals on the customer's own data, in-flight bug fixes during a deployment.

**What they are trying to minimise.** The gap between the demo and the production-at-this-customer behaviour. Time-to-value on a named deployment.

**How they think about your ask.** "Which customer, what's their environment, and what does success look like for *them*, not for us in aggregate?"

**What a good brief from you looks like.** A named account or a tight segment, not "enterprise customers." A read on their current workflow, their data, their decision-makers. A definition of win that is customer-specific and time-bound.

**Where the partnership breaks.** You brief in aggregate language when the FDE is operating on one named customer. The FDE ends up building generic scaffolding that wins nothing on the actual account.

(This role is where the primary-point-of-contact pattern in [Chapter 7](07-the-forward-deployed-pm-shape.md) lives. The FDE and the forward-deployed PM are a pair.)

### Applied AI engineer / agentic engineer

**What they build.** The product-layer AI — RAG systems, tool-calling flows, agent runtimes, model gateways, the orchestration between a model and the rest of the stack. The code peer-track for this role is [`applied-ai-engineer`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning) and [`agentic-ai-engineer`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning).

**What they are trying to minimise.** Latency, cost-per-request, hallucination rate, tool-call failure rate, agent step count, the blast radius of a bad action.

**How they think about your ask.** "Is this a deterministic workflow with an LLM call inside it, or is it a true agent? What tools, what budget, what escalation surface?"

**What a good brief from you looks like.** The five-slot shape from [mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md): user intent, decision boundaries, tool access, acceptance criteria, escalation path. An explicit autonomy-tier call from [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md): AI decides and performs? AI suggests, human approves? AI acts, human audits? The daily-standup version of that call is in [Chapter 5](05-the-deterministic-vs-agentic-conversation-in-flight.md).

**Where the partnership breaks.** You brief a workflow as agentic when it is deterministic, or vice versa. The engineer builds the wrong runtime and the sprint ships a thing that reads like it works and fails in ways neither of you expected.

### AI evaluation engineer

**What they build.** The eval harness, the scoring rubric, the LLM-as-judge pipeline, the production quality dashboards. The IC peer track is [`ai-eval-engineer`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning).

**What they are trying to minimise.** Judge noise, judge self-preference, judge-length bias, false confidence in a passing offline score that fails in production.

**How they think about your ask.** "What is the behaviour you want, what is the behaviour you don't want, and which failure modes am I supposed to catch *before* production?"

**What a good brief from you looks like.** A list of behaviours you want, paired with a list of behaviours you don't. Named failure modes with examples. The known-wrong-but-subtle cases from last month's postmortems. The adversarial cases a competitor would file a ticket about.

**Where the partnership breaks.** You brief evals as "make sure it's good" and get back a rubric that scores fluency, not correctness. Or you brief after the feature ships and the eval becomes a retrospective instead of a gate.

### Designer

**What they build.** The UX of an uncertain system — confidence displays, model-output framing, correction affordances, the way a user is told "the AI drafted this" without reading it as a disclaimer.

**What they are trying to minimise.** User-side confusion about what the model did and did not do, miscalibrated trust, dead ends when a model fails.

**How they think about your ask.** "What does the user see when it works, when it's unsure, when it's wrong, when it refuses, when it's slow?"

**What a good brief from you looks like.** All five of those states, not just the first. A statement of who the user is (operator? end customer? regulated reviewer?) and what their mental model of "the AI" probably is. An AI-disclosure norm from [mod-009](../mod-009-responsible-ai-at-product-scope/README.md) so the designer is not inventing legal copy on the fly.

**Where the partnership breaks.** You brief only the happy-path screen. The designer invents the error and uncertainty states under pressure the week before launch, and they end up inconsistent with the rest of the product.

### Research (user research, applied AI research)

**What they build.** Depending on the shop: user research (interviews, diary studies, observational work with operators) or applied AI research (prompt-level exploration, model capability probing, pre-production experimentation).

**What they are trying to minimise.** The distance between what the team *thinks* users or models will do and what they *actually* do.

**How they think about your ask.** User researcher: "What decision is this study going to inform, and what is the smallest sample that answers it?" Applied AI researcher: "What is the capability claim, and what probe would falsify it?"

**What a good brief from you looks like.** A falsifiable question. A decision the output of the research will support. A time-and-sample budget.

**Where the partnership breaks.** You commission research as "learn about the user" or "see what the model can do" and get back a report that touches many questions and answers none of them. The AI-assisted discovery practice in [mod-008](../mod-008-ai-assisted-discovery-and-research-synthesis/README.md) is the fuller version of this partnership.

## The role-level cheat sheet

Keep this near your weekly notes.

| Role | They are minimising | You give them |
|---|---|---|
| ML engineer | Loss, drift, training cost | Eval set, target metric with floor, slice-regression constraints, latency/cost envelope |
| Data scientist | Noise, bias, false positives/negatives | The downstream decision, time-to-decision, baseline, known confounders |
| Forward-deployed engineer | Demo-to-production gap | Named account, their environment, customer-specific win condition |
| Applied / agentic AI engineer | Latency, cost, hallucination, blast radius | Five-slot brief, autonomy-tier call, tool budget, escalation path |
| Eval engineer | Judge noise, judge bias, production regression | Wanted/not-wanted behaviours, named failure modes, adversarial cases |
| Designer | User confusion, miscalibrated trust | All five output states (working/unsure/wrong/refused/slow), disclosure norm |
| Research (user / applied AI) | The reality–assumption gap | Falsifiable question, decision it supports, sample/time budget |

## Reading this map at different team sizes

- **Small team (one or two engineers).** The ML / applied-AI / eval roles are the same person. You are still responsible for naming the three different decisions. If the one engineer doesn't hear "eval" as a separate line item from "feature code," the eval won't exist.
- **Standard pod (five to ten builders).** Most of the roles are represented; a few collapse (data scientist + eval engineer, or designer + researcher). The two collapses to watch: eval responsibility ending up unowned, and the UX of uncertain output ending up as an afterthought.
- **Large pod (ten-plus, named accounts).** Every role above is a person. The risk shifts to coordination overhead — too many handoffs, each one losing fidelity. The 90-day cross-org walk in [Chapter 8](08-the-90-day-model-upgrade-cross-org-walk.md) is where this shape shows up most starkly.

## Summary

- An AI pod contains at least six functionally distinct roles even when fewer people are in the room. Each one is minimising a different variable and needs a different slot in your brief.
- Hand all of them the same PRD, but know which slot in that PRD each one is reading, and know the vocabulary each role uses for their slot.
- Where a role is collapsed into another person, the *decision* is still present; your job is to name it so it doesn't get absorbed into "feature work" and quietly disappear.

Next: [Chapter 3 — Two-Way Translation Between Business Asks and Technical Specs](03-two-way-translation-between-business-asks-and-technical-specs.md).
