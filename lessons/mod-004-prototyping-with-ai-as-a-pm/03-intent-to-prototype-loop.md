# The Intent-to-Prototype Loop in Under Two Hours

> **Chapter 3 of 8 · Module 04: Prototyping with AI as a PM**

This chapter is the central motion of the module. Everything before it — the cost-curve argument from [Chapter 1](01-why-prototyping-is-now-a-pm-skill.md), the tool stack from [Chapter 2](02-the-modern-prototyping-stack.md) — exists to make the five-step loop below cheap enough to run on a regular feature, not just on a strategic bet.

The claim: a PM should be able to go from **a customer intent captured in one paragraph** to **a working, dogfooded, keep-or-kill decision** in under two hours, at least once a week. The budget, the pre-written kill criterion, and the explicit dogfood step are what prevent the loop from degrading into the slot-machine anti-pattern of [Chapter 7](07-infinite-loop-slot-machine.md).

## The loop

```
   ┌──> 1. Capture intent  ──> 2. Write kill criterion  ──> 3. Build prototype
   │                                                              │
   │                                                              v
   └─ 5. Log learning  <── keep | kill  <── 4. Dogfood, grade against criterion
```

Five steps, one loop. Under two hours end-to-end. The kill criterion is written *before* the build; the dogfood is a step, not an afterthought; the learning is logged before you close the tab. If any of those four properties is missing, the loop is degrading toward [Chapter 7](07-infinite-loop-slot-machine.md).

## Step 1 — Capture the customer intent (10–20 minutes)

The intent is a short, concrete, first-person-or-imperative paragraph that names:

- **Who.** A specific user segment, not "users."
- **What they are trying to do.** The verb matters more than the noun.
- **Why it matters now.** A surface — Slack message, support ticket, call note — that justifies the time cost.
- **What "better" would look like.** Not a solution. A heuristic a human could apply to recognise a better future.

A worked example, in the same domain the mod-003 chapters used:

> "Support agents handling a card-decline dunning escalation need a one-glance view of the customer's last three replies to our dunning emails. Right now they pop between three tabs (CRM, Stripe, mail archive) and miss replies in 1 of 3 cases. 'Better' is a single screen that surfaces the three replies next to the customer's account state, in the time it takes them to say 'hello, this is Jamie from X.'"

The intent is written in prose, not as a user story. A user story ("As a support agent, I want to see…") is a way to express an intent *once you have scoped it*; the first version of the intent is rawer. The rawness is a feature — a scoped user story skips exactly the observations the prototype is going to surface.

If you cannot write this paragraph in 15 minutes, you do not have an intent yet. You have a one-line ask that needs ten minutes of thought or a conversation with the human who sent it. Both of those are good uses of time; both are upstream of the loop.

## Step 2 — Write the kill criterion *before* the build (5 minutes)

The single most-skipped step. The kill criterion is a one-sentence rule that would cause you to **throw the prototype away** when you grade it in step 4. It must be:

- **Pre-written.** After the build, you will rationalise. The pre-written criterion is the commitment device.
- **Observable.** Something you can check in the dogfood step without ambiguity.
- **Sharper than "it should work."** "I should be able to see the three replies on one screen within 1.5 seconds of opening the dashboard, without clicking, on five sampled real-ish customer rows" is a kill criterion. "It should feel right" is not.

A worked kill criterion for the example above:

> "If, on dogfood, I have to click more than once to see a reply, OR if any reply's content is truncated such that I cannot tell whether it says 'cancel' from the visible text, OR if loading the dashboard takes more than three seconds on fake data — kill. Open a brief for engineering instead."

Writing the kill criterion forces a second thing: it forces you to notice when the intent is mushy. If you cannot name what "fail" looks like in a sentence, the intent is not sharp enough. Sharpen the intent; do not build on top of mush.

## Step 3 — Build the first prototype (60–90 minutes)

The tool choice for the first prototype almost always comes from [Chapter 2](02-the-modern-prototyping-stack.md)'s category 2 (from-brief fullstack: Lovable, Replit Agent, Bolt). The signature of a good step-3 prototype:

- **It has a URL.** You can share it. The URL is the artefact the dogfood step requires.
- **It takes an input.** Even if the input is a dropdown of five seeded customers, the user flow has to be exercisable, not just viewable.
- **It is ugly enough that nobody asks about polish.** Polish invites scope creep ("while we're here, let's…") and burns the hour budget.
- **The brief driving it is saved somewhere.** You will refer back to it in step 5, and future-you will want to know what you asked for.

A reasonable first prompt for the example, pasted into Lovable:

> "Build a single-page support-agent dashboard. Takes a customer ID in the URL. Shows: (1) a top bar with the customer's name, plan, and account status (active | past_due | canceled); (2) a right-hand panel with the three most recent replies to our dunning emails (sender, body, date, 'contains cancel' flag); (3) a left-hand panel with recent card-decline events and the current retry state. Use mock JSON for the data. Do NOT add authentication, email sending, or any CRM write path. Keep the UI minimal; this is a prototype."

Three things are notable:

1. **The data shape is specified.** Not every field — but the shape is clear enough that the model does not invent twelve extra columns.
2. **The non-goals are explicit.** No auth, no email, no writes. The hour budget stays intact because the model has fewer rabbit holes to wander into.
3. **The prompt is prose, not a spec.** Chapter 3 is about speed; [mod-003 Chapter 5](../mod-003-prds-and-briefs-as-agent-context/05-acceptance-criteria-that-survive-a-models-interpretation.md)'s sharp-acceptance-criteria craft is for the *second* version, not the first.

### Handling the first failure

The first prototype will fail in at least one way. Common first failures and the right response:

- **The data shape is wrong.** Edit the prompt, regenerate. 5 minutes.
- **One component looks wrong.** Pop that component out to a single-component tool ([Chapter 2](02-the-modern-prototyping-stack.md) category 3), iterate, paste back. 15 minutes.
- **Nothing runs at all.** Read the first error, paste it back with a one-line instruction. If three rounds of this fail, abandon the tool choice (this feature is in the wrong category — see Chapter 4) and restart in a different tool.
- **The model wandered into the non-goals you listed.** Re-prompt with the non-goals in bold and more specific language. This is often a sign the brief was ambiguous, not that the model misbehaved.

The ninety-minute budget assumes at most two to three of these rounds. If you are at round four, abort. Return to step 1 and sharpen the intent. The time is lost; the learning is not.

## Step 4 — Dogfood and grade against the kill criterion (15–30 minutes)

Open the URL. Act like the user from step 1. Walk through the flow five times with different inputs. Read the output critically, not forgivingly.

Dogfood is a specific set of moves, not a vibe check:

- **Follow the user's actual path.** For the example above, that means picking up the pretend phone call, looking at the dashboard, and acting on what you see. If the fake call is a VIP whose last reply said "cancel," do you see it in one glance? If the call is a non-US customer with a masked card, is the status legible?
- **Hit the edges.** Null fields. Empty lists. Very long reply bodies. Customers whose status should not render ("archived"? not in the enum?). The first prototype rarely handles these; the question is whether they are the kind of edge that *invalidates the intent* or the kind that a second prototype could absorb.
- **Grade against the pre-written kill criterion verbatim.** Not "mostly meets it" — the literal rule you wrote in step 2. If the criterion names 3-second load time and the prototype loads in 4.2 seconds, it misses. The pre-write is the commitment.
- **Write a one-paragraph observation.** Three sentences: what worked, what surprised you, what failed. This is the raw material for step 5.

If the kill criterion is met: **keep**. The prototype is a real learning; proceed to step 5.

If the kill criterion is not met: **kill**. Close the tool. Do not "just try one more prompt." The next move is to edit the intent (step 1) if the failure was about scope, or to open a brief for engineering if the failure was about execution.

## Step 5 — Log the learning (10 minutes)

The learning is the only artefact that survives the loop. Not the prototype (you throw most prototypes away), not the kill-criterion grade (it informed the keep/kill decision and is now stale). The learning is a 3–5 bullet note that captures:

- **What the intent was.** One sentence, copy-pasted from step 1.
- **What the kill criterion was.** One sentence, copy-pasted from step 2.
- **Keep or kill.** One word.
- **The specific thing you now know that you did not know two hours ago.** The actual learning. "Support agents will accept a text-only reply panel; the 'highlight cancel words' feature is nice-to-have, not core." "The dropdown of five customers is not enough; three of them share a surface, so the prototype did not expose the ambiguity we care about." "The intent was really about reply triage speed, not about dashboard layout — need to redesign around the list of unresolved customers, not around an individual customer."
- **The next move.** One sentence. Write another prototype? Brief engineering? Kill the whole feature? Escalate to a stakeholder?

The learning log is the artefact that justifies the two hours. Without it, you cannot explain to a skeptical colleague what you did with the time; with it, the loop is defensible even on the runs that end in a kill.

A worked learning log for a *killed* run:

> - **Intent:** support agents need one-glance reply visibility for dunning callbacks.
> - **Kill criterion:** one click, no truncation, under 3s.
> - **Verdict:** kill.
> - **What I learned:** the one-glance framing does not survive first contact — the support team's actual flow is reply triage across many customers, not deep-dive on one. The dashboard is the wrong unit.
> - **Next move:** rewrite intent around "queue of unresolved replies ranked by recency + cancel-likelihood;" re-run step 1 next week.

A killed prototype that produced that learning is a *win*. Shipping the dashboard would have been a loss.

## The two-hour budget — why

The budget is not arbitrary. It encodes three constraints:

- **Attention.** A PM can give the loop undivided attention for roughly two hours before context switches start eating the time. Blocks longer than two hours usually fragment; blocks shorter than two hours do not reach step 4 honestly.
- **Reversibility.** A two-hour investment is cheap enough that killing the prototype feels fine. A twelve-hour investment creates a sunk-cost gravity well that corrupts the kill decision. The budget is a kill-friendliness mechanism.
- **Interview parity.** The bar GreenSky names — *"demonstrate during interviews"*<!-- needs-research: confirm GreenSky posting URL and quote --> — is assessed on a block of comparable length. If your weekly practice is twelve-hour polished-prototype sessions, you will struggle to show fluency in the sixty minutes an interviewer gives you.

## Common mistakes

- **Skipping step 2.** Without the pre-written kill criterion, every prototype gets rationalised into a "keep." The slot machine ([Chapter 7](07-infinite-loop-slot-machine.md)) is directly downstream of a missing kill criterion.
- **Letting step 3 absorb step 5.** It is tempting to count "I shipped the prototype" as the output. The prototype is the *instrument*; the learning is the output. No learning logged = loop not run.
- **Stretching the budget with "just one more."** The second hour is sacred; the third hour is almost always a slot-machine extension. If you need a third hour, split the work: today's learning is "this needs more scope than one loop," and tomorrow runs a new loop with a tighter intent.
- **Grading lenient in step 4.** The dogfood step rewards honesty. If you cannot tell the truth about whether the prototype met the criterion, the loop stops producing signal. Enlist a colleague for a 10-minute walkthrough when you catch yourself rationalising.
- **Hiding the loop from engineering.** Especially after a kept prototype — the temptation is to present engineering with the "finished" prototype, not the loop and the learning. Engineering needs the *intent*, the *kill criterion*, and the *learning*, in that order. The prototype is supporting evidence.

## Summary

- The five-step loop (intent → kill criterion → build → dogfood → log) in under two hours is the central motion of the module.
- The kill criterion written *before* the build is the commitment device that keeps the loop honest.
- The dogfood step is a specific set of moves — follow the user's path, hit edges, grade literally, write one paragraph — not a vibe check.
- The learning log is the artefact; the prototype is the instrument. No learning logged = the loop did not run.
- The budget is a kill-friendliness mechanism; a twelve-hour prototype corrupts the keep/kill decision.

Next: [Chapter 4 — Prototype-First vs. Spec-First: When the Prototype Replaces the PRD](04-prototype-first-vs-spec-first.md).
