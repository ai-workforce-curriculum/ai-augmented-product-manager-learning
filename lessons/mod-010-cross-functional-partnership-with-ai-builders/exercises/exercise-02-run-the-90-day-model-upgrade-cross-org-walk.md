# Exercise 02: Run the 90-Day Model-Upgrade Cross-Org Walk

**Module:** [Module 10: Cross-Functional Partnership with AI Builders](../README.md) · **Time:** ~3 hours · **Output:** a feature-inventory table, four handoff artefacts (AI Engineering, AI Infrastructure, AI Governance, Business), a 90-day timeline, and a sample weekly-meeting agenda with surfaced interactions

## Problem statement

[Chapter 8](../08-the-90-day-model-upgrade-cross-org-walk.md) walks through the Module 00 scenario: your vendor deprecates the production model in 90 days, and six orgs each own a line. The scenario is easy to nod along with. Doing it is the point — the exercise forces you to commit to the inventory shape, the handoff artefacts, and the per-feature go/no-go that the live version would demand of you.

You will do the walk end-to-end on a *realistic feature inventory* (not a theoretical one), produce the four handoff packets, and then stress-test the walk against the three failure modes in [Chapter 8](../08-the-90-day-model-upgrade-cross-org-walk.md#common-failure-modes-during-the-walk).

The deliverable is a walk you could run on a Monday. Do not over-engineer the artefacts; the real skill is deciding what goes on each one.

## Prerequisites

- You have read [Chapters 1–8](../README.md#chapters) of this module. In particular, Chapter 2 (role map), Chapter 3 (two-way translation), Chapter 7 (forward-deployed shape, for the customer-comms piece), and all of Chapter 8.
- You have at least chapter-summary familiarity with [mod-002](../../mod-002-team-scale-evaluation-of-ai-features/README.md) (so eval readings make sense), [mod-006](../../mod-006-agent-design-autonomy-hitl-escalation/README.md) (autonomy-tier spec is the governance handoff artefact), and [mod-009](../../mod-009-responsible-ai-at-product-scope/README.md) (so the AI-disclosure piece is not a surprise).
- You have revisited the Module 00 scenario in the [root README](../../00-your-relationship-to-the-model/README.md#scenario-one-model-upgrade-six-orgs) so each of the six org lines is fresh in your head.
- You have a feature inventory to work against. Three good sources:
  - A real product you own or have worked on recently (strongly preferred).
  - A public product with a published AI feature set (Zendesk's AI agent surface, Notion AI, Linear's auto-triage, GitHub Copilot features, whatever you have primary docs on).
  - A fictional but specified B2B product — use `projects/project-003-ai-product-strategy-memo-and-roadmap/` seed material or the project-001 scenario.

## Steps

1. **Define the context.** One paragraph. What's the product? Who is the vendor? What is the model being deprecated and what is the replacement (named frontier model version or a plausible stand-in)? What is the deprecation date? Write this before you start the walk; the context frames the handoff artefacts.
2. **Build the feature inventory.** Table with one row per production AI feature or workflow on the deprecated model. Columns: feature name, user surface, autonomy tier (per [mod-006](../../mod-006-agent-design-autonomy-hitl-escalation/README.md)), paired eval set, current latency P95, current cost per request, named sensitive slices, and model-swap sensitivity (low / medium / high). Aim for 6–12 rows. If you have fewer than 6, extend the product you picked; if you have more than 12, slice to the business-critical ones.
3. **Author the four handoff packets.** Produce the following, each 1–2 pages:
   - **AI Engineering packet.** The prioritised inventory with eval sets, hallucination budgets, and autonomy-tier calls. What you want them to run, in what order.
   - **AI Infrastructure packet.** Per-feature latency and cost envelopes, traffic shapes, fallback behaviour on infrastructure degradation.
   - **AI Governance packet.** Per-feature autonomy-tier spec and audit-trail references, hallucination-budget commitments and the slices where they must hold, AI-disclosure obligations, named-account specifics.
   - **Business/AI-Startup packet.** Expected cost and quality delta per feature (your working estimate — you'll refine as data arrives), customer-commitment exposure, timing recommendation.
4. **Draft the 90-day timeline.** Use the Chapter 8 structure (inventory → eval readings → mitigations → shadow/staged → cutover → retro) as the skeleton, but commit to real week numbers against your deprecation date. For each phase, list the two or three events that must happen and who owns each.
5. **Write one week's cross-org meeting agenda — and the interactions it should surface.** Pick week 4 or 5 (when readings are landing and mitigations are starting). Write the agenda. Then write the two or three *interactions between org lines* you expect to surface that week (not the status items — the surfaces). Example: "Infrastructure reads 2.1x cost on Feature B; Engineering's eval assumes current cost; we need a decision this week on whether cost is a slice we optimise or a slice we accept."
6. **Author the named-account comms draft.** For one of your features with forward-deployed exposure (invent a named account if you don't have one; "Account Northwind, regulated-healthcare, eval-sensitive on PHI handling"), write the pre-cutover comms draft: what you're doing, why, when, what they can expect to see, what the rollback is, what they should tell you if they see.
7. **Stress-test against the three failure modes.** From [Chapter 8](../08-the-90-day-model-upgrade-cross-org-walk.md#common-failure-modes-during-the-walk):
   - *Silent regression.* Which row in your inventory is most at risk of shipping a regression nobody evaluates? What would catch it?
   - *Missed deprecation.* Which row is most at risk of blowing past the deprecation date without a cutover? What is the fallback?
   - *Vendor slips the deadline.* If the deprecation gets pushed 30 days, how does your plan change? (Spoiler from Chapter 8: it mostly shouldn't.)

## Starter guidance

- **Keep the inventory honest.** If you don't know a feature's current eval reading, write "unknown — need to establish baseline in week 1." That's an action item, not a deliverable gap. Inventing a reading corrupts the rest of the walk.
- **Score sensitivity against specific design details, not vibes.** A feature's sensitivity to a model swap is highest when: (a) prompts were tuned to the deprecated model's instruction-following quirks, (b) agent tool-use calibrated to that model's reliability, (c) eval set written with that model's failure modes in mind. If none of those apply, sensitivity is low regardless of the feature's business importance.
- **The business packet is where PMs over-reach.** You are not writing the final commercial decision — you're writing the input to it. "Cost is expected +40% at current volumes; quality is expected +2 points on evals" is enough. "Recommend we eat the cost" is a different conversation that belongs with your CPO, not in the handoff.
- **Named-account comms land better pre-cutover than post-.** The draft is low-effort and high-trust. If writing one feels awkward for a fictional account, that is a signal — forward-deployed PMs who wait for the comfort of a "cleaner story" never send the pre-comms and lose every disclosure deposit.
- **The weekly agenda should surface interactions, not status.** If your agenda is "each attendee reports their line," you have reverted to a status report. The agenda is in Chapter 8 (standing items 1–6); the *interactions* are what step 5 of this exercise asks you to author.
- **Week-by-week realism beats precision.** You don't need day-level granularity. You need "mitigation sprints land in weeks 3–6, named-account comms land in weeks 2–5, shadow traffic starts week 6."

## Acceptance criteria

You have completed this exercise if all of the following hold:

- **Inventory with ≥6 rows.** Every row names a production AI feature with autonomy tier, paired eval set (or "unknown — baseline needed"), and a sensitivity score backed by at least one specific reason (prompt tuning, agent calibration, eval shape).
- **Four handoff packets, 1–2 pages each.** Each packet is specific enough that the counterpart could pick it up and begin work without asking you for clarification on the shape. Vague packets fail acceptance.
- **Each handoff names what you want back.** Not just what you're sending. The AI Engineering packet names the per-feature eval readings you expect by when; the governance packet names the go/no-go signoffs you expect per feature; etc.
- **90-day timeline keyed to a real deprecation date.** Each phase has week numbers and 2–3 events per phase with named owners. No "early sprints" or "later weeks" — commit to the dates.
- **Week-4-or-5 agenda with 2–3 interaction surfaces.** Not just a standing-item list. The surfaces name which org lines are colliding and what decision the meeting must produce.
- **Named-account comms draft 150–300 words.** Addresses what, why, when, expected changes, rollback, feedback channel. Readable by a non-technical operator at the customer.
- **Three failure-mode responses.** One sentence each on silent regression, missed deprecation, vendor slips the deadline — each tied to a specific row or event in your plan.

## Stretch goals

- **Run the exercise against two different vendor replacements.** How does the handoff shape change if the replacement is a frontier upgrade (better at everything) vs. a cheaper/smaller model (better at some things, worse at others)? The role-map handoffs (Chapter 2) should shift in content; the shape should not.
- **Write the retrospective template.** What do you want the day-85 retro to capture? Anchor it to the four kinds of miss from [Chapter 4](../04-sprint-planning-and-delivery-coordination-in-an-ai-pod.md#when-the-sprint-delivers-less-than-planned) scaled to the walk.
- **Factor in a parallel QBR.** One of your named accounts has a QBR in week 7 of the walk. Add the QBR to the timeline. What does the QBR deck look like given the walk is mid-stream? This is where the [Chapter 7](../07-the-forward-deployed-pm-shape.md) cadences collide with the walk's cadence.
- **Compare against the orientation-scenario split.** Walk through the Module 00 scenario split one more time: write one sentence on what each of the six orgs (including AI Startup and ML Engineering) does in each of your 90-day phases. Where did you leave a line unowned? Fix.

## Keep it

Save the inventory, the four packets, the timeline, and the agenda. They are the shape you want in a drawer the day your vendor announces the next deprecation. The second time you run this walk at work, having a worked artefact from this exercise is worth more than the chapter it was built on.

When you reach the real walk, update this artefact rather than rebuilding from scratch — the three or four slots you got wrong the first time are where the second run gets sharper.
