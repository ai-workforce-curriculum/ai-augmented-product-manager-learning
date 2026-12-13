# Exercise 03: Ship a PM-Authored PR Responsibly

**Module:** [Module 04: Prototyping with AI as a PM](../README.md) · **Time:** ~3 hours · **Output:** one shipped PR plus a short reflection on when you'd do this again and when you would not

## Problem statement

Wisdom's AI-PM posting is the hire bar for this one: *"shipping PRs when it's faster than writing them up."*<!-- needs-research: confirm Wisdom/Convrs posting URL and quote --> [Chapter 5](../05-shipping-prs-as-a-pm-responsibly.md) names the responsibility checklist that makes the practice sustainable rather than a trust-draining drive-by. This exercise is the first instance, done deliberately: you identify a candidate change, verify it passes the checklist, author the PR yourself (with your AI tooling of choice), ship it through normal review, and write the reflection that shapes your next judgement call.

The exercise is not about the PR landing. It is about the *scope decision* and the review etiquette — the two things that keep the practice responsible when you repeat it next month without this exercise's structure. A shipped PR with a bad scope decision is a trust loss; a never-shipped PR because you avoided the practice is a career-ladder gap. The exercise aims for the middle: one PR, deliberately chosen, deliberately executed.

## Prerequisites

- You have read [Chapter 5](../05-shipping-prs-as-a-pm-responsibly.md) in full, especially the responsibility checklist and the three starter patterns.
- You have write access (or branch-creation access + PR-open permission) on a real repo at your organisation. If you do not, this exercise is blocked on an access conversation that is itself a worthwhile outcome — have that conversation first; it is upstream of the practice.
- You have a tooling setup that can actually open the PR: Claude Code, Cursor, or equivalent connected to the repo; local git configured; CI accessible.
- You have at least one **candidate change** in mind that you suspect passes the Chapter 5 checklist. If you do not have one, the first 30 minutes of the exercise is finding one (see step 1 below).
- You have a reviewer (an engineer teammate) who has agreed to review your PR — not ambushed with it. The exercise is partly about etiquette; starting with a surprise PR undermines that.

## Steps

### 1. Identify the candidate change (30 min)

If you already have a candidate, skip to step 2. Otherwise:

Scan your current repo and open tickets for small changes that might fit. Likely hunting grounds:

- Copy changes in emails, empty states, error messages, documentation strings.
- Column additions to admin tables where the data already exists in the API response.
- Feature-flag wiring (where the flag already exists and defaults off).
- Small bug fixes in a single file where the fix is obvious from reading the code.
- Config changes in a single file (adding a new entry to an existing enum, adding a new entry to a feature list).

Shortlist 2–3 candidates. Note which specific change each is and what file(s) it touches.

### 2. Run the responsibility checklist (10 min)

For your top candidate, walk through the checklist from [Chapter 5](../05-shipping-prs-as-a-pm-responsibly.md) explicitly. Write yes or no next to each item:

- Single file (or test file + source file)?
- No data migrations?
- No auth / authorisation paths?
- No payment, money-moving, or credential-handling code?
- No shared infrastructure (CI, Terraform, dependencies)?
- Has a test or is trivially testable by a reviewer?
- Covered by existing CI?
- You understand what you're shipping (you can explain each change and revert it by hand)?
- Authoring the PR is strictly faster than drafting the ticket that would produce the same PR?

If any item is "no" — pick the next candidate. Be honest. If all your candidates fail the checklist, that is itself a learning (your current work's eligible surface is small), and the exercise becomes a reflection on why — document that and stop.

### 3. Agree the change with the reviewer (10 min)

Before writing any code, send the reviewer a one-paragraph note: here is the change I want to make, here is the file, here is the responsibility-checklist walkthrough, is this one you're OK reviewing from me rather than from engineering? This is etiquette, not formality; it keeps the surprise factor down.

If the reviewer pushes back with "I'd rather this come as a ticket" — accept the push-back. Write the ticket instead; the practice is cooperative, not adversarial. Document the reviewer's reasoning in your reflection; it is a useful calibration point for future scope decisions.

### 4. Author the PR (30–60 min)

Open the repo in your coding-agent tool of choice. Follow one of the three starter patterns from [Chapter 5](../05-shipping-prs-as-a-pm-responsibly.md):

- Pattern 1: single-file copy or config change.
- Pattern 2: exposing existing data in an existing view.
- Pattern 3: wiring a UI toggle to an existing flag.

Specifics to honour:

- **Read the diff line by line.** Do not merge a diff you cannot explain. If the model proposed changes outside what you asked for, reject those changes and re-prompt.
- **Add or update the test.** Even for a copy change, the lightweight test is often "snapshot matches." The point is *that the CI change surface is complete*, not that the test is elaborate.
- **Run the local checks.** Lint, type-check, test — green locally before opening the PR.
- **Write the PR description the way an engineer would.** What changed, why, how it was tested, what could break. Three or four short sections, not a wall of text.

### 5. Open the PR, respond to review, ship or revise (30–60 min)

Open the PR. Tag the reviewer. Respond to comments promptly and with diff-level changes; if you disagree with a comment, discuss in the thread and defer to the reviewer unless you have a specific technical reason not to.

If the PR is approved and merged: watch the deploy. If anything breaks in the first hour, you are the first responder — be present, be ready to revert, do not externalise to engineering.

If the PR is rejected or asked for a rewrite: do not argue. Either apply the feedback and continue, or close the PR and write the ticket instead. Both are honest outcomes.

### 6. Reflection (30 min)

Write a one-page reflection in `pr-exercise-reflection.md`:

- **What the change was and why it passed the checklist.** One paragraph.
- **The time-to-ship vs. ticket-time estimate.** How long did authoring take? How long would the ticket + context-handoff + queue wait have taken? What was the actual speed-up?
- **The reviewer's feedback.** Specific comments, how you handled them, any disagreements and how they resolved.
- **Where you felt scope-creep pressure.** The "while we're here, let's also…" moments — did they happen, did you resist them, which ones were justified?
- **When you would do this again.** Name two or three change shapes you expect to see this quarter that pass the checklist.
- **When you would not do this again.** Name two or three change shapes you specifically expect to *not* reach for the PR move on, even if you could.
- **The trust-bank entry.** Did this PR add to or subtract from your reviewer's trust in PM-authored PRs? Be honest.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **One PR was opened.** It either merged, got rejected with the reflection documenting the rejection, or was closed with the ticket written instead (which is a valid outcome).
- **The responsibility checklist was walked through explicitly**, with your yes/no per item, before authoring started. (A screenshot or file in the exercise folder is sufficient evidence.)
- **The reviewer was told about the PR before it appeared.** No surprise reviews.
- **The PR description names what changed, why, how it was tested, and what could break.** Four short sections minimum.
- **You read every line of the diff and can explain each change.** The reflection names any model-proposed changes you rejected.
- **The reflection names when you would and would not repeat this**, with concrete change shapes rather than abstractions.
- **The time-to-ship vs. ticket-time estimate is in the reflection.** If the authoring time was longer than the ticket would have been, that is a valid finding — it changes your future calibration.
- **If the PR was rejected or redirected to a ticket**, the reflection explains the reviewer's reasoning and what you now know about your scope judgement.

## Starter guidance

- **The first PR is calibration, not performance.** You are learning where the line is. A first PR that gets politely redirected to a ticket is still a valid outcome — the calibration is more valuable than the merge.
- **Resist "while we're here."** Every PR has a moment where the model proposes a tangential change. The responsibility checklist is non-negotiable; resist. If the tangent is genuinely worthwhile, open a *second* PR after this one lands.
- **Do not reach for the PR to avoid the ticket.** If writing the ticket is hard because the thinking is hard, write the ticket. The PR is faster-than-the-ticket for *small, defined* changes, not for changes that are complex enough that you are using the code as thinking.
- **Keep the reviewer's time cost in mind.** If the review takes the reviewer 30 minutes and the ticket would have taken them 10, the practice netted negative. The time saving has to be *shared*, not just yours.
- **Save the trace of the AI-tool session.** If the review flags a concern about something the AI generated, having the conversation history helps the reviewer debug (and helps you learn where your prompt was ambiguous).

## Stretch goals

- **Repeat the exercise on a different change shape.** If the first PR was pattern 1 (copy change), try pattern 2 (expose existing data) next. Over time, the shape of your eligible-PR surface will be legible to you.
- **Run the exercise against a repo you did not write.** Open-source contributions are a valid stretch: find a repo with "good first issue" labels that match the checklist, author a PR, run through the normal review process. The calibration transfers.
- **Co-author a retrospective with your reviewer.** Ask them, 2 weeks after the merge, whether the PR was net positive for their time cost. Their answer is a strong signal for whether the practice scales in your team.
- **Build a "PR eligibility" checklist specific to your repo.** The generic Chapter 5 checklist is the baseline; your repo likely has specifics (e.g., "no changes to the pricing config file; no changes to the i18n keys without copy-review"). Codify them.

## Keep it

Save the responsibility-checklist walkthrough, the PR URL, the reviewer conversation, and the reflection. On the next PR-sized decision, the reflection file is the shortcut for the scope judgement. If your team's culture around PM-authored PRs ever becomes a conversation topic (it will), this artefact is the evidence that you treated the practice responsibly from the start.

Next up: [Exercise 04 — Dogfood Log Triage for One Failed Agent Run](exercise-04-dogfood-log-triage-for-one-failed-agent-run.md).
