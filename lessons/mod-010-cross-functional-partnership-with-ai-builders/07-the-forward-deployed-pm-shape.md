# The Forward-Deployed PM Shape

> **Chapter 7 of 9 · Module 10: Cross-Functional Partnership with AI Builders**

Some AI products are sold and deployed per named account rather than as a horizontal SaaS. A PM on one of those products is the **primary point of contact for the AI feature with that account** — jointly on the hook with the forward-deployed engineer for the deployment going well, the customer being heard, and the product being reshaped when the customer's reality disagrees with the roadmap.

This shape appeared in postings well before it had a stable title. It is close to a technical account manager with product ownership, close to a solutions engineer with deeper product influence, and distinct from both. This chapter is about what changes when you are the one holding it.

## What makes it different from standard PM

Three differences carry most of the weight.

### 1. The user is a specific person you know by name

You are not building for a persona. You are building for the ops director at Account A, the compliance officer at Account B, the operations manager at Account C. You know their names, their constraints, their last escalation, and the thing their last QBR promised them.

The shift: generic prioritisation reasoning — "this feature affects 23% of users" — breaks down. The reasoning is replaced with "this feature affects Account A's primary workflow; Account B does not need it; Account C has asked about it twice." Decisions are made in that language.

### 2. The deployment is the product

The horizontal-SaaS mental model is "the product is the product; a deployment is a rollout detail." The forward-deployed mental model is the opposite: the deployment at Account A *is* the product-as-it-exists-for-that-customer. The integration to their systems, the eval set on their data, the autonomy-tier call tuned to their regulatory posture, the UX tuned to their operators — these are not customisations on top of a core product; they *are* the product at that account.

The shift: the roadmap is partly a plan for the account, not only a plan for the product. Changes to the product that don't land well at the named accounts don't count as having shipped.

### 3. The feedback loop is immediate and consequential

A standard PM hears from users through dashboards, support tickets, interviews, and research syntheses — filtered, aggregated, slow. A forward-deployed PM hears from the customer today, on the deployment that is live today, with a decision that needs an answer by Friday.

The shift: synthesis capacity ([mod-008](../mod-008-ai-assisted-discovery-and-research-synthesis/README.md)) matters less than response-under-pressure. Discovery depth matters less than discovery speed on a specific operational question.

## What stays the same (and must)

Three things do not change, and forward-deployed PMs who let them slip burn credibility fast.

- **The product-shape discipline.** Named-account PMs who agree to everything the customer asks for ship a bespoke tangle that the next account cannot run on. The job is still product shape; the input is just narrower.
- **The eval discipline.** Named accounts often have higher-stakes outputs (the ops director will see every miss) but softer eval infrastructure (the customer's data is not ready-labelled). Investing in the eval surface for the deployment is the forward-deployed version of the mod-002 discipline.
- **The autonomy-tier call.** Customers under deployment pressure often ask for a higher autonomy tier than the pod signed up for. "Can we just have the AI do it, not route to a human?" Keep the tier call where [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md) says it should be, unless the eval evidence says the shift is safe at this customer.

## The four cadences

A forward-deployed PM typically runs four cadences at once. Keep them distinct; they have different audiences and different time horizons.

### Cadence 1: daily (incident-shaped)

Something the AI produced embarrassed the customer, blocked the customer's workflow, or raised a compliance flag at the customer. Frequency: aim for zero; plan for a few per week on an active deployment.

Shape: see "the live-incident shape" below. Minutes-to-hours response.

### Cadence 2: weekly (deployment-progress)

A standing sync with the FDE and the customer's technical and operational leads. Status on in-flight integration work, eval readings on the customer's own data, changes to the autonomy tier or review surface, decisions needed.

Shape: 30 minutes. Dashboard on screen. Decisions flagged not in a doc but in the meeting.

### Cadence 3: monthly (product-shape)

A standing sync with the customer's executive sponsor (ops VP, data officer, CIO depending on the product). Review of what the customer got vs. what the deal promised. Preview of what the next 30-60-90 days look like. Push-back surface for the customer on roadmap decisions that affect them.

Shape: 45-60 minutes. Walk-the-roadmap deck. Anchored on commitments, not features.

### Cadence 4: quarterly (strategy)

The QBR. For named-account AI deployments, this is where the deployment's scope, success definition, and renewal/expansion trajectory get negotiated. The forward-deployed PM is in the room with Sales/CS, not in a back channel.

Shape: QBR-standard, with two product-specific additions — current eval readings on the customer's own data, and the roadmap changes that affect them.

## The live-incident shape

The hardest moment in the role. The customer calls (or escalates, or files a priority ticket) because the AI produced an output that cost them time, money, or reputation. Three failure patterns and a response shape.

### Failure pattern A: visible wrong output

The AI said something factually wrong, miscategorised a critical input, or routed a high-stakes decision to the wrong queue. The customer is already looking at the wrong output.

**Response shape.**

1. **Acknowledge the specific output within minutes.** Not "we're investigating" — "The ticket that got routed to the standard queue instead of urgent at 14:03 is the one you're calling about; I see it."
2. **Name the shape of the error with a number if you can get one.** "This category of miss is about X% of our outputs on this slice; we track it at [link]; this specific miss is unusual because [reason]."
3. **Confirm the containment.** What happens to similar outputs in the next hour. Not "we'll figure it out" — "while we investigate, we've routed all tickets matching this pattern to human review."
4. **Commit to a written post-incident note in 48 hours.** The customer wants the loop closed on paper, not just on a call.
5. **Do the engineering work that actually changes the probability of recurrence** — update the eval, tighten the escalation trigger, re-run the autonomy-tier call if the slice has drifted.

Do not promise "it won't happen again." Promise "we will catch it faster next time, here's how, here's the evidence."

### Failure pattern B: silent drift

The customer did not call. The customer's eval or the pod's eval shows that on a slice the customer cares about, the model is drifting. Nothing has shipped wrong yet, but the trend is pointing at an incident next month.

**Response shape.**

1. **Brief the customer before they discover it.** The disclosure is the deposit — they will remember next quarter that you told them about a regression before they caught one.
2. **Give the shape and the plan.** "On the billing-dispute slice, the eval dropped from 94 to 91 over the last four weeks. We think the cause is [X]. Here's the plan to get back to 94."
3. **Tune the deployment to the drift if the fix is slow.** Add a human-review step on the affected slice while the engineering fix lands.

### Failure pattern C: scope mismatch

Nothing drifted and nothing broke. The customer has started using the AI for something the autonomy tier does not cover — "I noticed if I ask it to do X it tries to do it, is that okay?" The answer is often no.

**Response shape.**

1. **Thank them for raising it.** The alternative is them finding out at their own compliance review.
2. **Walk them through the autonomy-tier rationale.** Why the tier is where it is; what would need to change for that use case to be in scope.
3. **Put the use case on the roadmap conversation,** not on the deployment. "If this is material, we'd want to run it through the governance review ([mod-009](../mod-009-responsible-ai-at-product-scope/README.md)) before moving it in-scope. Let's talk about it in the monthly."

## The boundary with Sales/CS/AE

Forward-deployed PMs work in a zone the Sales account team also lives in. Keep the boundary sharp or you will be in all the wrong meetings.

| Decision | Owner |
|---|---|
| What the deployment does functionally | Forward-deployed PM (with FDE on technical reality) |
| What the eval target is, what the autonomy tier is, what happens on failure | Forward-deployed PM |
| What the commercial terms are | Account Executive |
| What the renewal conversation looks like | AE + CSM, with PM on the product-shape slice of it |
| Incident comms on an AI-behaviour issue | Forward-deployed PM, with CSM on logistics |
| Operational enablement, training, support | CSM |
| Roadmap commitments to this customer | Forward-deployed PM (not AE) |

The most common place this boundary gets fuzzy: AE promising a feature to close a deal. The forward-deployed PM is the person who has to catch this before it is signed, and the person who has to deliver it (or walk it back) if it wasn't caught. Install a pre-signature review with the PM for any AI-feature commitment on a deal.

## Scaling: how many accounts can one forward-deployed PM hold?

Rule of thumb (varies by product complexity, customer intensity, and deployment maturity):

- **1–2 named accounts, active deployment phase.** All four cadences, live incidents, deep integration work. Scale ceiling.
- **3–6 named accounts, steady state.** Weekly cadences can drop to biweekly; monthly cadences stay. Reasonable load.
- **7+ named accounts.** The role shifts from forward-deployed PM to PM of a named-account programme; direct customer contact is through CSMs and FDEs.

Past the ceiling, incident response quality collapses first. The PM becomes a conduit instead of a decision-maker; the customer learns to route around them.

## Where this role scales up to

Multi-account coordination, pod leadership, and people-manager scope defer up to [`ai-augmented-team-manager`](https://github.com/ai-workforce-curriculum/ai-augmented-team-manager-learning) (L40). A PM running one or two named-account AI deployments is doing L30 work; a PM running a programme of named-account deployments across multiple pods is doing L40 work.

If you find yourself owning a programme shape rather than a deployment shape, the career-ladder thread in [mod-011](../mod-011-ai-pm-career-ladder-and-positioning/README.md) is where the step-up is scoped.

## Summary

- The forward-deployed PM shape is primary-point-of-contact for a named-account AI deployment. The user is a specific person; the deployment is the product; the feedback loop is immediate.
- Product-shape discipline, eval discipline, and the autonomy-tier call do not loosen in this shape — they tighten, because the consequences are visible per account.
- Four cadences: daily (incident), weekly (deployment), monthly (product-shape), quarterly (strategy / QBR).
- Three live-incident failure patterns (visible wrong output, silent drift, scope mismatch) with a response shape per pattern. Do not promise what cannot be delivered; do promise faster detection and recovery.
- Scale ceiling is a handful of active named accounts per PM; past that, the role becomes a programme-level L40 role.

Next: [Chapter 8 — The 90-Day Model-Upgrade Cross-Org Walk](08-the-90-day-model-upgrade-cross-org-walk.md).
