# AI-First vs. AI-Theatre

> **Chapter 2 of 7 · Module 05: AI Product Strategy and Roadmap**

Half of the roadmap bets labelled "AI" in the market right now are not AI bets. They are old features with a model somewhere in the pipeline so the launch note can mention it. This chapter installs the lens for telling the difference — before the bet gets on the roadmap, not after it misses its number.

## Motivation

AI-theatre is not only a credibility problem (though it is that; a theatre feature burns the next real bet's trust). It is a sequencing problem. Each theatre bullet on the roadmap takes a slot away from a real one. Each one soaks up engineering time, eval attention, and user patience. The roadmap has a fixed number of slots per quarter. A slot filled with theatre is a slot that did not fund a workflow redesign.

The lens is a diagnostic you run on your *own* roadmap bullets before you review anyone else's. The PMs who get this wrong are not the ones who deliberately ship theatre; they are the ones who did not notice.

## Two definitions

**AI-first.** A feature that could not exist, or could not scale economically, without a model. The user does something new, something an order of magnitude faster, or stops doing something they used to have to do. Removing the model deletes the feature.

**AI-theatre.** A feature where the model is an ingredient but not the point. The user experience would be about as good — sometimes better — with deterministic code, a rules engine, or a well-designed form. The model is there because the surrounding slide required one.

The line is not about model sophistication. A tier-1 copilot that genuinely changes what a user can do is AI-first. A tier-3 autonomous agent plastered onto a workflow nobody struggled with is theatre. The test is about the *user outcome*, not the technical stack.

Theatre is not automatically wrong. Sometimes a modest copilot is the right first step on the roadmap because the eval infrastructure and telemetry it builds enable a real bet later. **The failure is mislabelling theatre as a strategic bet in your own strategy doc.** Shipping a modest assist deliberately is fine. Confusing it with the long-term vision is not.

## Five tests

Run each test on every AI bullet. The bullet does not need to pass all five to stay on the roadmap, but it needs to pass with its eyes open — you should know *which* ones it failed and why you kept it.

### Test 1 — Remove the model

> *If you deleted the model from this feature, what is left?*

If the answer is "roughly the same product, maybe a bit less polished," the model is decoration. A rules engine, a search index, or a well-designed form would carry 85% of the user value. The model is there to justify the launch note.

If the answer is "no feature at all" or "a feature that costs 10x more human time to use," the model is doing the load-bearing work.

**Example that fails.** A form that currently has five common tags as clickable buttons. We add an LLM that "suggests tags based on your input." The user presses one of the five buttons 92% of the time. The model is a very expensive fallback for the remaining 8%.

**Example that passes.** A help-centre search that returns a model-generated answer synthesising three articles, with citations. Removing the model leaves classical search over one article at a time — materially worse for the user, and not fixable with better ranking.

### Test 2 — Fill in "the user can now ___"

> *Write the sentence "The user can now [verb] [object] without [friction]." If you cannot write the sentence without hand-waving, the feature has no user story.*

Theatre features fail this test by producing sentences like "the user can now use AI in their workflow." That is not a user sentence; it is a vendor sentence. The user does not speak in features; they speak in verbs.

**Example that fails.** "Users can now leverage AI to enhance their analytics experience."

**Example that passes.** "Users can now get a one-paragraph answer to a question like 'why did signups drop in Germany last Tuesday' without writing a SQL query or pinging the data team."

If you cannot write the second kind of sentence about your bullet, it does not belong on the roadmap. Not because AI is not involved; because there is no feature yet.

### Test 3 — 10x or nothing

> *Is the improvement order-of-magnitude on at least one axis — time, cost, reach, quality, or capability — or is it a 15% nudge the user will not notice?*

AI features earn their complexity and verification burden on steep wins. A 15% improvement on a task that was not painful to begin with is usually not worth the eval investment, the inference bill, and the vendor-dependency risk.

The axes that qualify:

- **Time** — the task takes a fifth as long.
- **Cost** — the task costs a fifth as much to deliver.
- **Reach** — the user can now do it themselves without specialist help.
- **Quality** — the output is reliably at a level the previous workflow produced only in its best cases.
- **Capability** — the user can do something they genuinely could not before.

A "nicer" experience is not on this list. A "smoother" flow is not on this list. If the win is comfort, run it through a classical UX lens, not an AI lens.

### Test 4 — Verifiability from telemetry

> *After launch, can you tell from the data whether the AI contribution worked?*

If the feature ships and the only metric you can show is "N% of users clicked the AI button," you cannot tell theatre from reality. A click is engagement, not value. The AI contribution is verifiable when you can point at a task completion rate, a deflection rate, a human-reviewer preference rate, a time-to-first-answer, or an escalation rate that would move if the model got worse.

This test is a bridge to [Chapter 7](07-every-bet-needs-an-eval.md): a bullet that fails this test is a bullet without an eval contract, which means it is not a product bet yet. Fix the bullet at this stage, not after launch.

### Test 5 — Sticky value

> *Does the user come back because of the AI, or did we just automate a thing support used to do?*

Automating an internal cost is useful — margin matters. But a bullet labelled "AI" on the *product* roadmap should also move a user-visible needle. If the only measurable effect is that support headcount went down, the bet lives on the operations roadmap, not the product one.

The reverse also matters. A feature that "wows" in demos but does not change retention, task completion, or activation is a demo asset, not a product bet. Theatre loves demo features.

## A worked diagnostic

A short table of plausible roadmap bullets against the five tests. Scores are illustrative; the point is the *reasoning*, not the verdict.

| Bullet | Test 1 (remove model) | Test 2 (user verb) | Test 3 (10x) | Test 4 (telemetry) | Test 5 (sticky) | Verdict |
|---|---|---|---|---|---|---|
| "AI that drafts release notes from the commit log, reviewed by the eng lead before posting" | No feature without model | "Eng lead publishes release notes in 5 min instead of 45" | Time: ~9x | PR-review cycle time | Yes — team actually publishes now | **AI-first copilot** |
| "Chat with your dashboard" | Charts and filters still work fine | Vague — "ask questions in natural language" | Unclear | Clicks on chat widget | Usage spikes in week 1, decays | **Theatre, usually** |
| "AI tag suggestions on a form with five common tag buttons" | Buttons still work | "Users get a suggested tag" | 15% improvement at best | Can you tell suggestions beat defaults? Often not | No retention effect | **Theatre** |
| "Support-ticket deflection: agent answers 40% of tier-1 tickets, escalates the rest" | No feature — this IS the workflow | "Users get an answer in 30s instead of 8 hours" | Time: ~1000x on resolved cases | Resolution rate, CSAT, escalation rate | Users stop opening tickets for recurring issues | **AI-first, tier-2 workflow redesign** |
| "AI-enhanced analytics" | Analytics still works | Cannot write user sentence | Unknown | Impossible — no definition of "enhanced" | Unknown | **Not a feature. Not even on the roadmap.** |
| "Generated product descriptions for the 100,000-item catalogue, reviewed only on exceptions" | No feature without model — manual at this scale is uneconomic | "Catalogue team ships new SKUs same-day instead of two weeks later" | Time: ~10x; Cost: ~20x at scale | Review-exception rate, conversion delta | Yes — new SKUs drive revenue | **AI-first, tier-2 or tier-3** |
| "Smart search ranking" | Search still works, just slightly worse | "Users find things" | Maybe 10-20% on click-through | Click-through, session success | Depends on surface | **Borderline** — pass only if measurement is honest |

Three patterns worth noticing in the table.

- **Chat-with-your-data** is on the theatre side more often than not. The UX pattern is seductive; the user value is often modest; the retention curve looks like a hype wave. Keep it on the roadmap only when you can pass tests 3, 4, and 5 with evidence.
- **Workflow redesigns at tier 2 and 3** tend to clear all five tests comfortably. That is a signal, not a coincidence — the continuum is structured so that the higher tiers are where the real bets live (chapter 3).
- **"AI-enhanced X"** is almost always a tell. If the strongest sentence you can write about the bet is "AI-enhanced," the bet has not been thought through.

## The theatre-is-not-always-wrong caveat

Three legitimate reasons to keep a modest tier-1 copilot on the roadmap even when it fails one or two of the tests:

1. **It builds the telemetry and eval harness for a bigger bet.** A draft-assist feature that collects user edits teaches you what "good" looks like for the tier-3 autonomous version. The tier-1 is *scaffolding* (chapter 4).
2. **It builds user trust before a higher-tier version.** Users who have used the tier-1 assist for a quarter will accept the tier-2 workflow redesign. Users who have not seen the model at all will not.
3. **It reclaims a cost or latency win without a UX risk.** Internal workflows (release notes, quality review, release triage) can take modest tier-1 copilots without burning user trust if they fail.

What makes this *not* theatre is that you wrote the reason down. "This is a scaffolding bet, not a strategic bet — the strategic bet is X in Q3" is a sentence that keeps you honest. Omitting that sentence and letting the modest copilot pose as the AI strategy is where the drift lives.

## The under-appreciated failure: calling AI-first work theatre

There is a symmetric mistake worth naming. Some teams dismiss a capability as theatre because the model's role is "just drafting" or "just summarising" and insist the only real AI strategy is tier-3 autonomy. That is also a form of theatre — the slogan kind. A copilot that saves a team twenty minutes a day for a thousand users is a real bet by any honest reading of the five tests. Do not confuse "modest in scope" with "modest in value."

The lens cuts both ways. The job is to look, not to prefer.

## How this ties back to mod-001

At task scope ([mod-001](../mod-001-the-delegation-decision/README.md)), the failure modes are over-delegate and under-delegate. At roadmap scope, the failure modes rhyme: over-label features as AI-first when they are theatre, and under-label modest-but-real AI bets as "not the strategy" when they are scaffolding real ones. The same two drifts, one level up.

The PM reflex transfers. Where mod-001 asked *did I look at verifiability before I pressed send*, mod-005 asks *did I look at all five tests before this bullet got on the roadmap.*

## Summary

- Theatre is not a credibility problem; it is a sequencing problem. Each theatre bullet costs a slot a real bet could have had.
- The five tests: remove the model, write the user verb, 10x or nothing, telemetry verifiability, sticky value.
- Workflow redesigns at tier 2 and 3 tend to clear all five. "Chat with your X" and "AI-enhanced Y" usually do not.
- Theatre is not always wrong — scaffolding, trust-building, and cost-cutting bets are legitimate — as long as you labelled them that way in your own strategy doc.
- The mirror mistake: dismissing modest but real copilots as "not the strategy." The lens goes both ways.

Next: [Chapter 3 — The Copilot → Agent Continuum](03-the-copilot-to-agent-continuum.md).
