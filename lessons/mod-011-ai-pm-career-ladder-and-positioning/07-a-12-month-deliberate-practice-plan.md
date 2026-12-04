# A 12-Month Deliberate-Practice Plan

> **Chapter 7 of 9 · Module 11: AI PM Career Ladder and Positioning**

The gap between where you are and where you want to be is a plan, not a hope. This chapter is the structure for that plan: specific feature counts to ship, prototypes to publish, communities to join, and a credential spend that fits the budget from [Chapter 6](06-credentials-useful-vs-theatrical.md). The plan is deliberately opinionated — you will modify it to your constraints — but the shape is the generalisable part.

## Why a 12-month frame

Shorter than six months is noise. Longer than 18 months is fantasy. The hiring market updates every quarter; your evidence surface updates every feature ship; the four hire-bar checks in [Chapter 5](05-the-ai-pm-interview-surface.md) are each 90-day projects to close a one-point gap on. Twelve months is roughly four such projects run in sequence, with the honest understanding that quarters 3 and 4 will look different from the plan you make in quarter 1.

## The plan has five tracks

| Track | What it produces | Cadence |
|---|---|---|
| **A. Ship track** | AI features in production with evidence attached | 3-5 features / 12 months |
| **B. Prototype track** | Published prototypes outside of work | 6-10 prototypes / 12 months |
| **C. Writing track** | Written craft reflection, public or internal | One piece / month |
| **D. Community track** | Peer network and feedback loops | 2-4 communities, ongoing |
| **E. Credential track** | Deliberate course / cohort spend | 1-2 credentials / 12 months, inside the budget from [Chapter 6](06-credentials-useful-vs-theatrical.md) |

A plan that touches four or five of the tracks will produce a different candidate in 12 months than a plan that touches one or two. The tracks compound: the prototype feeds the writing, the writing feeds the community visibility, the community feeds the referrals, the referrals open the loops where the shipped features become the hire signal.

## Track A — Ship track (the dominant track)

**Target: 3-5 features shipped with the evidence surface from [Chapter 6](06-credentials-useful-vs-theatrical.md) (writeup, demo, eval evidence, regression story) attached.**

Feature-type diversity matters more than count. A portfolio of five near-identical features is weaker than a portfolio of three different ones. A target mix:

- **One summarisation / synthesis feature.** The classical "LLM reads something, LLM writes a shorter thing" shape. Covers the eval craft in [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md) cleanly because the quality axis is narrow.
- **One classification / routing feature.** The "LLM decides which bucket" shape. Covers the autonomy-tier call from [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md) because the HITL vs. fully automatic call is sharp.
- **One open-ended generation feature.** The "LLM produces a long open answer" shape. The hardest eval surface and the one that most PMs underprepare for.
- **One agent-shaped feature.** A feature where the model is choosing its own tools and multi-step actions. Covers [mod-006](../mod-006-agent-design-autonomy-hitl-escalation/README.md) in depth. This one is optional if your organisation does not yet have the stack; it is a priority if you are targeting AI-provider or agentic-platform roles.

If you are not currently in a role that lets you ship 3-5 AI features in 12 months, the deliberate-practice plan's first job is to surface that constraint. Options: (a) initiate an AI-feature project where none existed, (b) rotate within the firm to an AI-adjacent pod, (c) ship side projects that count under Track B instead, (d) treat the lack of ship-track access as the signal that the current role is not the right pre-rotation position.

## Track B — Prototype track

**Target: 6-10 published prototypes outside of work, in the 2-8 hour range each, with a short writeup.**

The purpose is not to accumulate side projects. It is to:

1. Keep tool fluency ([mod-004](../mod-004-prototyping-with-ai-as-a-pm/README.md)) continuously current. Tools change quickly; a six-month gap in hands-on use is visible in a loop.
2. Build a public portfolio URL that you can hand a hiring manager.
3. Give the writing track material to work from.

A workable rhythm is one prototype every 4-6 weeks. Pick workflows you actually want to exist — a tool for your spouse's business, a utility for your running club, an improvement to a workflow at work that the firm has not prioritised. A prototype that solves a real problem for one specific person is a stronger signal than a generic demo.

**Publishing is the point.** An unpublished prototype is practice; a published one is evidence. GitHub repo, short Loom, one-page writeup, link on the portfolio index. The publishing step is the forcing function that keeps the work usable.

## Track C — Writing track

**Target: one piece of written craft reflection per month.**

The writing need not be public. An internal post-mortem on a feature you shipped, a half-page memo on a tool evaluation you ran, a note to your team's engineering lead on an autonomy-tier call — these all count. The target is one piece a month because that cadence is what forces the craft to be legible to someone else.

Public writing is not the goal; it is one option. If you are in a role where public writing has career-adjacency risk, internal writing is fine. If you are in a role where public writing is encouraged, consider a quarterly post on a specific technical topic — eval design lessons learned, prototype-tool comparison, PRD-for-agent templates you have iterated on. One strong technical post a quarter outperforms monthly generic posts on nothing in particular.

## Track D — Community track

**Target: 2-4 communities you are actively present in, not passively subscribed to.**

Three distinct community shapes carry weight:

1. **A practitioner cohort.** Reforge / Lenny alumni group, a local AI PM meetup, a Slack community of practising PMs. The purpose is peer calibration on craft. Target: one you contribute to weekly.
2. **A technical community.** Latent Space listener group, an open-source project's Discord, an AI engineering meetup. The purpose is to stay close to the builder side of the craft. Target: one you lurk in daily and occasionally contribute to.
3. **A local / cross-firm group.** A PM breakfast, an in-person AI PM meetup, a cross-firm book group. The purpose is the relationships that produce referrals and job leads over 1-3 years. Target: monthly cadence.

The fourth community shape, optional, is a **public-identity community** — Twitter / X, LinkedIn, Bluesky — where you post consistently and reply thoughtfully. This one has a higher noise-to-signal ratio and is worth a deliberate opt-in / opt-out call. If you post, do so specifically and evidenced; see [Chapter 6](06-credentials-useful-vs-theatrical.md) on theatre.

## Track E — Credential track

**Budget: one or two credentials in 12 months, inside the hours / dollars from [Chapter 6](06-credentials-useful-vs-theatrical.md).**

A workable 12-month shape:

- **Q1 or Q2** — one Reforge-scale AI PM course, with the ship-track feature running concurrently so the material lands in real work.
- **Q3 or Q4** — one conference or one short-focus course on a gap identified mid-year (e.g., deeper technical fluency if [mod-007](../mod-007-llm-technical-fluency-for-pms/README.md) is your weak axis, deeper eval craft if [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md) was the gap in your last loop).

Everything above two credentials in 12 months should be force-justified by evidence. Evidence is not "I have another role in sight"; it is "the last course produced this change in my practice."

## The 90-day cadence underneath

Twelve months is the container; 90 days is the operating unit. A workable quarter-shape:

- **Month 1** — pick a target feature (Track A) or a prototype batch (Track B), author the mini-plan.
- **Month 2** — build and ship. Writing (Track C) is a weekly discipline inside the month.
- **Month 3** — writeup, retrospective, publish. Re-score yourself against the four hire-bar checks from [Chapter 5](05-the-ai-pm-interview-surface.md).

Three such cycles plus a lighter Q4 for integration and interview prep (if targeting a move) is the 12-month arc.

## Three plan shapes for three starting points

**Shape 1 — You are an L30 PM at a firm with AI features in production and want to move to Senior AI-PM.** Ship track dominant (3-5 features, pushing for variety in feature type), prototype track moderate (6 prototypes for tool fluency), writing track internal + one quarterly public post, community track 2 communities, credential track one Reforge or Lenny cohort.

**Shape 2 — You are an L30 PM at a firm with no AI features in production and want to rotate into an AI role.** Prototype track dominant (10 prototypes for visible portfolio), ship track one or two features where you initiate the project yourself, writing track 1 piece a month with heavier public presence, community track 3-4 communities for referral pipeline, credential track one cohort and one conference.

**Shape 3 — You are a Senior PM targeting Staff AI-PM or an AI-provider role.** Ship track dominant with deep features and public writeups, open-source contributions (eval libraries, agent libraries, MCP tooling) replacing part of the prototype track, writing track 1 strong technical post per quarter, community track 2 communities with cross-firm reach, credential track a technical / engineering-adjacent course to fill the fluency gap, not another PM-shaped course.

Pick the closest shape, modify to your constraints, and commit. The plan in a drawer is a plan that will not run.

## Mistakes specific to the deliberate-practice plan

- **Skipping the writing track.** Writing is the lowest-time, highest-return track for a PM who already ships. Skipping it is the most common failure mode.
- **Overweighting credentials.** Three courses in 12 months with one feature shipped is a theatre plan. Flip the ratio.
- **Treating prototypes as unpublished experiments.** An unpublished prototype is practice, not evidence. The publishing step is the forcing function.
- **Picking the plan and never reviewing it.** Re-check against the four hire-bar checks at the quarter boundary. If you scored a 2 in eval design in Q1 and have done no eval-heavy work by end of Q2, the plan did not survive the quarter.
- **Confusing community membership for participation.** Subscribing to Lenny's newsletter is not community participation; replying in the Slack with a specific question or contribution is.

## Summary

- Twelve months is the container; five tracks (ship, prototype, write, community, credential) compose the plan.
- The ship track dominates: 3-5 shipped AI features with evidence attached is the single highest-weight 12-month outcome.
- Three shapes for three starting points: mid-level moving to Senior, rotating into AI from a non-AI role, Senior moving to Staff or to AI-provider.
- The 90-day cadence underneath is month-1 plan / month-2 build / month-3 writeup; repeat four times.
- The plan not reviewed at quarter boundary is a plan that quietly died.

Next: [Chapter 8 — Reading Industry Signal Without Becoming It](08-reading-industry-signal-without-becoming-it.md).
