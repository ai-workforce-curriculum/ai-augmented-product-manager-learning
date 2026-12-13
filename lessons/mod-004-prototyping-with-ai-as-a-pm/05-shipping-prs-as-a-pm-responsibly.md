# Shipping PRs as a PM — Responsibly

> **Chapter 5 of 8 · Module 04: Prototyping with AI as a PM**

Wisdom's AI-PM posting named it more directly than most: *"shipping PRs when it's faster than writing them up."*<!-- needs-research: confirm Wisdom/Convrs posting URL and exact quote; this quote drives the whole chapter --> That sentence is easy to misread in both directions. On one side, "ship PRs as a PM" reads to an engineering team like a declaration that process no longer matters — the PM will land code without review, bypassing CI, drive-by'ing the repo. On the other side, "only when faster than writing it up" reads to a cautious PM as "never, in practice" — writing a ticket is always safer and so no PRs ever ship.

Neither reading is the one the hire bar is asking about. The practice is narrow, specific, and genuinely responsible — and it is a significant time-saver on a specific class of change. This chapter is the honest scope.

## What the move actually is

The move is: a PM identifies a change small enough that **opening the PR is strictly faster than drafting the ticket that an engineer would use to open the same PR**, verifies the change passes the responsibility checklist, opens the PR against the real repo, runs it through normal review (not around it), and ships it. The PM owns the change end-to-end — the review, the merge, any revert, any follow-up.

Three things about this definition worth underscoring:

1. **Normal review.** The PR goes through the same code review and CI any other PR goes through. The PM is not bypassing engineering — the PM is doing the *authoring* step of the PR process. Review is not the part being skipped; the writing is.
2. **Ownership.** If the PR causes a regression, the PM is the first responder. "Oh, engineering will catch that in review" is not a scope — it's the normal pattern, which is the floor, not an abdication.
3. **Faster than writing it up.** The commitment device. If the PR would take the PM four hours and the ticket would take fifteen minutes, this is not the pattern. Ticket. Always.

## Where this is the right move — the responsibility checklist

A change passes the checklist for a PM-authored PR only when **all** of the below are true:

- **Single file, or two tightly coupled files.** The test file for a touched source file counts as one scope; a change touching three files is usually a case where engineering context matters more than ticket-writing time.
- **No data migrations.** Any change involving a schema change, a backfill, or a data move is engineering's; the risk of a wrong migration is in a different category from the rest of this checklist.
- **No auth or authorisation paths.** Adding a flag check to an unrelated feature is fine; editing the login flow, the session middleware, the permission tables, or anything that gates "can this user see this thing" is not.
- **No payment, money-moving, or credential-handling code.** Same reasoning as auth. If the PR touches Stripe, a tax calculation, a refund flow, a credit check, or any secret-management path — no.
- **No shared infrastructure.** Changes to CI configuration, deployment scripts, Terraform, Dockerfiles, dependency versions at the repo level, or any file that affects *everyone's* workflow — no.
- **Has a test, or is trivially testable by a reviewer.** A copy change in an email template is trivially testable by eye. A behaviour change needs a test. "I will add the test later" is the failure mode, not the scope.
- **Is covered by the repo's existing CI.** The CI runs lint, type-check, and tests on the PR. If the change touches a surface the CI does not reach, you are back to engineering ownership.
- **You understand what you shipped.** Not "the model wrote it, so it's fine." You read the diff; you can explain each change; you can revert each change by hand if needed. The PM is the author on record — authorship implies comprehension.

If **any** item is false, the PR is not the right scope. Write the brief and hand it to engineering.

## Worked examples — where it's a yes

- **A copy change in the dunning email template.** One file, no behaviour change, trivially testable by eye, covered by CI's template linter. PM opens the PR with the new copy, tags the email-ops engineer and the copywriter, ships after review. Faster than writing a ticket *and* three Slack back-and-forths.
- **Adding a column to an internal admin-only table view.** One file (the React component), one test file. No migration — the column already exists in the API response, it just was not surfaced. CI covers it. PM opens the PR, tags the engineer who owns the admin surface, ships after review.
- **Fixing a copy typo across the empty-state illustrations.** Multiple files, but each file is a one-string change. Trivially reviewable. PM opens the PR, tags design and the surface owner, ships.
- **Wiring an existing feature flag to a new UI toggle.** One component file, one test file; the flag already exists in the flag service with the default off. PM opens the PR, tags the surface owner, the toggle ships off by default, the PM owns the gradual rollout.

In each of these, the PM is saving the organisation 2–4 hours of ticket-writing + prioritisation + context-handoff time by doing 20 minutes of authoring. The maths is good.

## Worked examples — where it's a no (even if you could)

- **"The AI wrote this schema migration for me and the tests pass."** Data migrations are the no. Even if the generated SQL is correct, the risk profile (production data, difficult rollback) sits outside PM ownership. Brief engineering.
- **"I made the login button handle a new OAuth provider."** Auth path. No. The failure mode (misconfigured scope, leaked token, broken existing login) is in the category this checklist exists to protect against.
- **"I added a small Stripe webhook handler."** Money + credential handling. No.
- **"I bumped the react-router version because the AI suggested it."** Shared dependency. No. Affects everyone on the team, and dependency bumps have subtle breakage patterns that only engineering is set up to catch.
- **"The AI refactored five files to clean up the duplication I spotted."** Multi-file refactor. No, even if the refactor is "obviously right." The context for whether the duplication was intentional (sometimes it is — different consumers, different cadences) lives with the engineer who wrote it.

The pattern across all five: the PM's fluency with the tooling makes the change *generatable*, but the responsibility surface is engineering's. The hire bar does not expect you to ship these. It expects you to notice that you *could* and to say no.

## Review etiquette — how engineering experiences the move

The practice is sustainable only if engineering teammates experience PM-authored PRs as a time-saver for them too. The failure mode is the opposite: engineering ends up reviewing hastily-generated code for changes they could have written in less time than the review took. Observable from inside engineering, this reads as *"the PM is offloading their ticket-writing onto my review queue."* That is the trust bank the practice has to build; it is easy to overdraw.

Specific moves that keep engineering on side:

- **Tag the right reviewer.** Not "whoever is online" — the engineer who *owns* the surface. If you do not know who owns the surface, you do not yet have enough context to open the PR; find out, then open.
- **Write the PR description the way an engineer would.** What changed, why, how it was tested, what could break. The description is the brief for the review; a short one is fine, an absent one is not.
- **Respond to review comments promptly, and with the diff change (not an argument).** If the reviewer suggests a change, make it. If you disagree, discuss in the comment and defer to the reviewer unless you have a specific reason not to; this is their surface.
- **Do not force-push over review comments.** Normal etiquette; worth saying because the temptation to "clean up the history" after a review round is real.
- **Watch the merge and the first deploy.** You own the change. If it causes a regression, you are the first responder. Know how to revert; be present for the rollout window.
- **Keep a running count of your PM-authored PRs vs. your "ticket-to-engineer" ratio.** If you are authoring more PRs than you are briefing, the practice has probably exceeded its scope. If you have not authored a single one this quarter, you are probably skipping the move on cases where it fits.

## Starter patterns — the "yes" shape, concretely

Three concrete templates for a PM-authored PR, with the fluency moves that save time.

### Pattern 1 — single-file copy or config change

1. Open the repo in Claude Code or Cursor, point the agent at the file (e.g., `src/emails/templates/dunning-first-attempt.tsx`).
2. Describe the change in a sentence. "Replace the current CTA copy 'Update your card' with 'Add a payment method' to match the new taxonomy we agreed in the content review."
3. The agent proposes the diff. Read it line by line. Confirm nothing else changed.
4. Run the local test or linter, confirm green.
5. Open the PR with a description linking to the content-review decision.

Time: 15 minutes. Ticket-equivalent: 2+ hours (ticket + context + queue wait).

### Pattern 2 — exposing existing data in an existing view

1. Confirm the data is already in the API response your frontend sees (browser DevTools, or ask the backend engineer in one line).
2. Open the component file in Cursor. Describe the change: "Add a 'last reply' column to the admin customer table, bound to `customer.lastReply.date` and `customer.lastReply.excerpt` from the existing API response."
3. Review the diff. Add or update the component test.
4. Open the PR, tag the admin-surface owner.

Time: 30–45 minutes.

### Pattern 3 — wiring a new UI toggle to an existing flag

1. Confirm the flag already exists in the flag service (`growthbook` / `launchdarkly` / `unleash`; grep the repo for the flag name).
2. Open the surface component in Cursor. Describe the change: "Gate the new comment-sort dropdown on the `commentSortV2` flag, defaulted off, with the existing hook pattern from `src/hooks/useFlag.ts`."
3. Review the diff. Confirm no data loads are gated incorrectly; confirm the default is off.
4. Open the PR.

Time: 30 minutes. The gradual rollout is the PM's job post-merge; [mod-002](../mod-002-team-scale-evaluation-of-ai-features/README.md) covers the metrics side.

## Common mistakes

- **Treating passing tests as sufficient.** "The AI wrote the code and the tests pass" is not the acceptance criterion. The responsibility checklist is. A passing test on a migration is still a migration.
- **Underestimating the review burden.** A fast-to-write PR can be a slow-to-review PR if the reviewer has to reconstruct the intent. Spend the time on the description; do not externalise that cost.
- **Escalating the pattern after the first success.** The first small PR goes well; the PM tries a slightly bigger one; it goes well; then a cross-cutting refactor; it does not go well. Hold the responsibility checklist steady; scope creep here is expensive specifically because the pattern feels like it is working.
- **Making the PM-PR the identity move.** The hire bar is "when it's faster." Shipping a PR to prove you can is the wrong motive — it drains the trust the practice runs on. The honest move is: *default to the brief*; take the PR when the maths genuinely favours it.
- **Shipping a PR to avoid writing the hard thinking down.** Sometimes the "ticket" is harder to write than the code because the thinking is hard. In those cases, writing the ticket is the work the organisation needs — a shipped PR without the thinking captured is a loss, not a win.

## Summary

- The Wisdom quote names a real practice: a PM authors a PR when authoring the PR is strictly faster than writing the ticket an engineer would use to open the same PR.
- The responsibility checklist (single file, no migrations, no auth, no money, no shared infrastructure, has a test, in CI, PM comprehends the diff) is non-negotiable. All items must be true.
- Review etiquette keeps the practice sustainable — right reviewer, honest description, prompt diff-level response, present during rollout.
- Three templates (copy change, expose existing data, wire a toggle) cover the vast majority of eligible changes; their cost is 15–45 minutes each and their ticket-equivalent is hours.
- The anti-patterns are scope creep, test-as-acceptance, identity-move PRs, and PR-as-thinking-avoidance. Each is a specific trust drain.

Next: [Chapter 6 — Dogfood Aggressively; Diagnose From Logs](06-dogfood-and-log-triage.md).
