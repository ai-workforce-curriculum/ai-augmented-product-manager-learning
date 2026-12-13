# Why Prototyping Is Now a PM Skill, Not an Occasional Set Piece

> **Chapter 1 of 8 · Module 04: Prototyping with AI as a PM**

[Mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md) ended on the **brief → prototype → brief** loop and treated the prototype step as an instrument — the thing that exercises the brief. This module opens the instrument and turns it into a daily motion. The claim that frames every chapter: **the cost of turning a brief into a running UI has fallen roughly 20×** in the last two years, and the PM role has reorganised around that new cost curve. What used to be an occasional set piece — a Figma mock for a leadership review, a Marvel click-through for user testing — is now closer to what a spreadsheet is for a finance manager: the thing you reach for several times a week without ceremony.

## What changed, concretely

A rough cost-shape comparison for the "take a one-paragraph intent, produce a running UI you can click" journey, measured in PM hours:

- **2020.** Figma mock (~4h) + Invision wire-up (~1h) + stakeholder walkthrough (~1h) = ~6 PM hours for a non-interactive click-through. Any actual interaction — a working form, a working list, a working search — required an engineer.
- **2022.** Figma mock (~3h) + Framer or ProtoPie interactive polish (~2h) = ~5 PM hours for a *looking*-interactive prototype. Still not a running UI; still can't be dogfooded end-to-end by a user who doesn't know it's a prototype.
- **2024–26.** v0 (launched Oct 2023), Replit Agent (Sep 2024), Bolt.new (Oct 2024), or Lovable (Nov 2024) from the brief (~30–60 min) → working, deployed UI with state, forms, API calls, and a URL you can hand around. The 20× is an order-of-magnitude comparison across workflows rather than a single vendor benchmark; the closest primary number is Vercel's Code and Theory case study on v0, which documents a ~75% reduction in time-to-prototype ([vercel.com/customers/how-code-and-theory-cut-time-to-prototype-75-with-v0](https://vercel.com/customers/how-code-and-theory-cut-time-to-prototype-75-with-v0)).

The factor-of-20 number is approximate and the tools keep moving — the point is the order of magnitude, not the precision. When the cost of the first working artefact drops by that much, two things reshape: **what gets prototyped** (small features, individual flows, UX hypotheses that previously were not worth the mock) and **who prototypes** (the PM, not just a designer or engineer). You do not need to believe every prototype is better than a mock; you need to accept that the fence between "worth prototyping" and "not worth prototyping" has moved so far that the old rules about when to bother no longer map.

## The hire bar moved with the cost curve

The hire bar for AI-augmented PM roles now treats this as a weekly motion, not a one-time demonstration. The role posting that framed the module is explicit: GreenSky's "Agentic (AI) Native Product Manager" posting required "firsthand, daily fluency" with tools such as Claude, Cursor, Figma, and Lovable, and named the move directly — *"This is not theoretical, and you can demonstrate it during the interview process."* (The posting has since closed.)

Read that twice. The hire bar is not "has heard of Cursor." It is not "has used Lovable once." It is *demonstrate during interviews* — meaning the interviewer expects to watch you prototype something, in front of them, and judge the fluency the way a code interview judges data-structures fluency. The muscle only shows up on the day if it was used the week before.

Faros AI's "Product Manager, AI Native Initiatives" posting ([jobs.ashbyhq.com/faros-ai/11413be9-77d0-40e7-957a-687c347146d6](https://jobs.ashbyhq.com/faros-ai/11413be9-77d0-40e7-957a-687c347146d6)) extends the bar in a direction the career ladder cares about: *"You have seriously experimented with modern AI-native tools (Cursor, Claude Code, Codex, Devin, v0, Replit Agent, or equivalents) and have opinions on where each of them wins and loses."* The opinion is the artefact. "I have used Claude Code and Cursor and Lovable" is table stakes; "I use Claude Code for repo-aware changes, v0 for one-file UI iterations, Lovable for full-stack prototypes I want to share, and I avoid tool X for reason Y" is the opinion a hiring panel will trust. Chapter 2 is the lab that produces that opinion.

A phrase that recurs across AI-PM postings in 2025–26 adds a third facet to the same bar: *shipping PRs when it's faster than writing them up.* That one is more surgical and more easily misread; [Chapter 5](05-shipping-prs-as-a-pm-responsibly.md) is the whole treatment of where it is responsible and where it is not. The fact that the quote appears in a hiring post at all is the move: the role expects PMs to be able to open a small PR without a ritual escalation.

## Why "set piece" prototyping is not what the role wants

The set-piece mental model — "I will produce a polished prototype for the quarterly review" — is still legitimate. But it is a once-a-quarter output of a weekly practice. If the only time you reach for the tooling is for the quarterly review, three things happen:

1. **The tool choice is wrong.** Set-piece prototypes reward polish; weekly prototypes reward speed-to-first-signal. You will reach for Figma Make or v0 for the quarterly polish and never build the muscle for the thirty-minute intent-to-prototype loop ([Chapter 3](03-intent-to-prototype-loop.md)) that catches the brief's gaps the same afternoon.
2. **The craft is not there when the interview asks.** Interviewers testing "demonstrate during interviews" are not looking for polish — they are looking for the fluency moves: how you stage a prompt, how you handle the first failure, how you decide to abandon vs. iterate, how you read the output critically. Those moves only exist in the muscle memory of someone who prototypes weekly.
3. **The spec-vs-prototype decision gets made on cost, not fit.** When prototyping is a set piece, a PM defaults to the spec because it is "cheaper" (which it no longer is). The spec-first vs. prototype-first distinction in [Chapter 4](04-prototype-first-vs-spec-first.md) only works if both paths are inside your daily toolbelt.

## What "prototyping craft" actually names

Across this module, the craft decomposes into six moves:

- **A stack you use daily** — Chapter 2 names the honest shape of each tool's sweet spot. The daily stack is usually 2–3 tools, not all 7+. The habit is reaching for one of them without thinking.
- **An intent-to-prototype loop in under two hours** — Chapter 3's five-step loop, with the kill criterion written *before* the build, not after.
- **A spec-first vs. prototype-first judgement** — Chapter 4 draws the line between features where the prototype replaces the PRD and features where it does not. The judgement is where the hour cost actually stays low.
- **PM-authored PRs when they are faster** — Chapter 5 is the responsible scope for Wisdom's quote. Narrow, concrete, non-load-bearing changes; everything else goes to engineering as a brief.
- **Dogfood and log-triage** — Chapter 6 is the move Faros AI's posting names: the PM reads the logs when the agent fails. This is what turns the prototype from a toy into an instrument.
- **An anti-pattern detector** — Chapter 7 names the "infinite loop with a slot machine" failure mode. Prototyping fluency, like most fluency, is also a way to spend hours on busywork. Knowing when to stop is part of the craft.

The arc is: [Chapter 2](02-the-modern-prototyping-stack.md) → tools; [Chapter 3](03-intent-to-prototype-loop.md) → loop; [Chapter 4](04-prototype-first-vs-spec-first.md) → decision; [Chapter 5](05-shipping-prs-as-a-pm-responsibly.md) → PRs; [Chapter 6](06-dogfood-and-log-triage.md) → diagnosis; [Chapter 7](07-infinite-loop-slot-machine.md) → anti-pattern; [Chapter 8](08-common-mistakes-and-whats-next.md) → hand-off.

## What this module is not

Two explicit hand-offs so you know what to *expect from a different source*, not from these eight chapters.

- **IC-level AI-assisted engineering depth.** Repo-aware Cursor patterns, large-refactor workflows, long-running agent harnesses, the taste of when to split a task across a planner and an executor agent — all of that is the job of the `ai-assisted-software-engineer` track, not this module. A PM should know enough to commission that work and review its output, not enough to do it. [Chapter 8](08-common-mistakes-and-whats-next.md) is explicit about where the fence sits.
- **Prompt engineering as its own discipline.** The craft of the prompt is downstream of the brief and the intent; this module stays at the intent-to-prototype loop. [Mod-007](../mod-007-llm-technical-fluency-for-pms/README.md) is the inner-loop prompting fluency and model-behaviour depth.

## A note on the cost-curve claim

The 20× number deserves scrutiny. It is a rough comparison across workflow types rather than a single benchmark; vendors move fast, and the real number varies a lot by feature complexity and by how much polish the PM demands. The claim this module needs is weaker and more durable: *the cost of a first running prototype has dropped far enough that the PM-level decision "is this worth prototyping?" has flipped for a large class of features that used to live only in specs.* That weaker claim is what changes the role, and it is what the hire bar is tracking.

## Summary

- The cost of a first working prototype has fallen roughly 20× in two years; the fence between "worth prototyping" and "not worth prototyping" has moved far enough that the old rules no longer apply.
- The hire bar for AI-augmented PM roles treats prototyping as a daily motion, with the interview explicitly expecting a demonstration (GreenSky), opinions on where each tool wins and loses (Faros AI), and the ability to ship a small PR when it is faster than writing it up (Wisdom).
- The craft decomposes into six moves across the next seven chapters: stack, loop, decision, PRs, diagnosis, anti-pattern, hand-off.
- The IC-level engineering depth and the inner-loop prompting depth are explicit hand-offs to the `ai-assisted-software-engineer` and [mod-007](../mod-007-llm-technical-fluency-for-pms/README.md) tracks, respectively.

Next: [Chapter 2 — The Modern Prototyping Stack and What Each Tool Is Actually Good At](02-the-modern-prototyping-stack.md).
