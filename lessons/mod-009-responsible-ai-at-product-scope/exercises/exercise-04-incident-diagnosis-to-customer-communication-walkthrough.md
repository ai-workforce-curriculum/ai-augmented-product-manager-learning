# Exercise 04: Incident Diagnosis to Customer Communication Walkthrough

**Module:** [Module 09: Responsible AI at Product Scope](../README.md) · **Time:** 60–90 minutes · **Output:** a timed walkthrough of a simulated AI reliability incident from signal detection to the first three-audience communication, plus a post-incident artefact set

## Problem statement

[Chapter 7](../07-diagnosing-and-communicating-ai-reliability-incidents.md) names the five signals, the forty-minute playbook, and the four anti-patterns. The exercise is to run one simulated incident end to end against the clock, produce the three audience-specific messages, and audit your trajectory against the anti-patterns.

The goal is not to be fast. The goal is to notice **which decisions you got wrong under time pressure**. Most of the value in incident muscle is calibrating the moves you reach for under stress, and the only way to calibrate is to run a simulation and reread the transcript.

## Prerequisites

- You have read [Chapter 7](../07-diagnosing-and-communicating-ai-reliability-incidents.md). You have also skimmed [Chapter 2](../02-the-six-product-scope-primitives.md) (for the audit-trail primitive), [Chapter 5](../05-opt-out-and-human-review-as-responsible-ai-primitives.md) (for the review-queue and appeal surfaces), and [Chapter 6](../06-regulated-domain-defaults.md) (for the regulated-domain escalation thresholds).
- You have a timer. A phone works. The playbook has three windows — minute 0–5, 5–20, 20–40 — and each needs its own clock.
- You have a notebook or a doc you will write in continuously. Do not reshape your notes as you go; the trajectory is the artefact.
- You have 60–90 minutes of uninterrupted time. If you pause, note the pause time — resuming is useful but changes the data.

## The scenario

You can pick either of the two scenarios below, or invent one (within the constraints in the starter guidance).

### Scenario A — B2B document summarization

Your product is a document-summarization feature for enterprise customers in financial services. A customer success manager pings you at 10:47 AM: *"Multiple enterprise customers reporting that summaries are missing key financial figures since this morning. Three Priority-1 tickets open. One customer explicitly mentioned Q3 earnings prep and is asking when they can trust the tool again."*

You check the dashboard: no code deploy in the last 72 hours; vendor model version unchanged in the dashboard reading (but the timestamp on the reading is older than the complaints); retrieval index status unknown; eval runs from yesterday look normal.

### Scenario B — Higher-ed application triage

Your product is an AI-assisted application-triage feature used by university admissions officers to surface applications matching program criteria. An admissions officer emails you at 2:15 PM: *"The system has flagged zero applications from international students for program X since Friday, but we have 40 complete applications in the pile. This feels wrong."*

You check the dashboard: no code deploy in the last week; the cohort-audit dashboard has been producing inconsistent counts for international-student applicants for the last three days (previously thought to be a UI bug); the risk engineer is on a scheduled day off.

## Steps

1. **Pick your scenario.** Scenario A is the medium-stakes commercial case. Scenario B is the higher-stakes regulated-adjacent case. Pick one — do both if you have the time, but do them as separate runs.

2. **Start the clock at minute 0.** The playbook from [Chapter 7](../07-diagnosing-and-communicating-ai-reliability-incidents.md) is now live. Write continuously in your notebook with timestamps.

3. **Minute 0–5: Triage.** Write:
   - Which of the five signals best describes what you are seeing? Justify in one sentence.
   - Your scoping estimate: rough user count, severity per user, ongoing vs. historical. Commit to order of magnitude, not precision.
   - Who you are paging. For scenario B specifically — notice that the risk engineer is unavailable; name your contingency.

4. **Minute 5–20: Diagnostic framing.** Write:
   - Up to three hypotheses, one sentence each.
   - For each, the specific ruling-out test. State what you are handing to engineering (or what you would hand if this were real) and what you are keeping for yourself.
   - The audit-trail pull: what specific case or case-set are you asking for? Which fields matter?
   - For scenario B specifically: note that the audit trail may be legally discoverable in a regulated context. Does that change what you are asking engineering to pull?

5. **Minute 20–40: The first communications.** Write all three messages from [Chapter 7](../07-diagnosing-and-communicating-ai-reliability-incidents.md#minute-2040-the-first-communication):
   - **To engineering**, a technical framing.
   - **To internal stakeholders**, a product framing.
   - **To affected users** (if the issue is confirmed material — if not, note that the user-facing message is not sent yet and state the condition under which you would send it).
   
   Write each at the length and tone the chapter demonstrates. Do not pad. Do not under-commit.

6. **Stop the clock.** Note the actual time. If you came in under forty minutes, good; if over, note how much, honestly. The point is the trajectory, not the speed.

7. **The anti-pattern audit.** Reread each of your three messages against [Chapter 7's four anti-patterns in user-facing communication](../07-diagnosing-and-communicating-ai-reliability-incidents.md#four-anti-patterns-in-user-facing-communication):
   - Minimizing by vagueness.
   - Over-promising precision in the first message.
   - "The AI" as a scapegoat.
   - No user-side action when action is needed.
   
   For each anti-pattern, either show that your copy avoids it with a specific sentence as evidence, or note the slip and write the correction.

8. **The regulated-domain pass.** Only relevant for scenario B, but worth doing on both if you have time:
   - Are there triggers from [Chapter 7](../07-diagnosing-and-communicating-ai-reliability-incidents.md#when-to-pull-legal-governance-and-leadership-in) that mean you should have pulled legal, the governance architect, or the head of governance into the first forty minutes? Did you?
   - The cohort shape — is there a disparate-cohort pattern (scenario B has one for international students) that should change the trajectory?
   - What adverse decisions might need notification or amendment?

9. **The four post-incident artefacts.** Even in a simulation, draft these from [Chapter 7](../07-diagnosing-and-communicating-ai-reliability-incidents.md#the-post-incident-loop):
   - **User-impact section.** Non-defensive, specific. Write a two-paragraph version for your scenario.
   - **Eval amendment.** What case does this incident now become in the eval set? Write the case description.
   - **Disclosure review.** Does the incident change the baseline disclosure for this feature? If yes, what sentence changes?
   - **Prevention commit.** One specific change that would have caught this faster or contained it smaller. Owner, date, specific deliverable.

10. **Write the trajectory reflection.** One page. Answer:
    - What was the hardest minute of the forty? (Usually one specific decision — paging a specific person, writing a specific sentence.)
    - Which anti-pattern did you have to correct in step 7? What was the pull that produced it?
    - What was missing from the surface that would have made the diagnosis faster? (Missing audit-trail fields, missing cohort dashboards, missing escalation contacts.)
    - If you ran scenario A, how would scenario B have changed your trajectory in the first twenty minutes? If you ran scenario B, what would you have skipped if it were scenario A?

## Starter guidance

- **Treat the simulation seriously.** If you treat it like a casual exercise, you will not surface the pulls you default to under real pressure. The clock is the tool; use it.
- **Write badly on purpose in the first draft of the messages.** You will over-correct for the anti-patterns in a vacuum. Let the first draft of the user-facing message be slightly too vague or slightly too confident; the anti-pattern audit in Step 7 is where you catch yourself. That is the whole point.
- **Pull a real audit-trail shape to work against.** If your product has an audit trail, pull one example event in advance (redact as needed) and work against it. If not, sketch the fields you wish the trail had — that is a finding.
- **Do not solve the technical problem.** You are a PM. The exercise is the triage, framing, and communication — not the diagnosis. If you find yourself writing "the bug is probably X in file Y," you are off-script.
- **For an inventible third scenario,** keep these constraints: (a) the signal is ambiguous at first; (b) the root cause is not knowable in forty minutes; (c) users are affected; (d) there is at least one cohort or regulated angle that should shift escalation. Invent freely inside these constraints.

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **Scenario picked and run end to end.** The trajectory is continuous from minute 0 to minute 40, with timestamps.
- **Five-signal classification done.** The signal was identified and justified in Step 3.
- **Three hypotheses with ruling-out tests.** Written in Step 4, with the handoff to engineering explicit.
- **Three audience-specific messages written.** Engineering, internal stakeholders, users — each at the right tone and specificity for the audience.
- **Anti-pattern audit done.** Each of the four anti-patterns is addressed against each message, with either evidence of avoidance or a correction.
- **Regulated-domain pass done** (at least on one scenario).
- **Four post-incident artefacts drafted.** User-impact section, eval amendment, disclosure review, prevention commit — each specific, not placeholder.
- **Trajectory reflection written.** One page, honest about the pulls and the gaps.

## Stretch goals

- **Run both scenarios on two different days.** Running the same scenario twice shows you have learned the scenario; running the second scenario shows you have learned the muscle. The second run is faster and sharper, which is the signal that the chapter has become a reflex.
- **Run the exercise with a partner** who role-plays as the engineering lead, the CS manager, and the user-facing writer. They push back; you adapt in real time. This is a different exercise — closer to a tabletop — and surfaces different pulls than the solo run.
- **Chain in a follow-on crisis.** Thirty minutes into your communication, imagine the problem turns out to be worse than first scoped — the cohort impact is larger, the regulator has asked a question, a competitor has posted about it. Write the amended internal update and the amended user-facing message. The muscle this builds is updating in public without undermining the original message.
- **Reverse-engineer a real public incident.** Find a public post-incident report from an AI product (vendor status pages or regulator-published incident notices are good sources). Run the forty-minute playbook from the signal you imagine arrived first. Compare your trajectory to the public account.<!-- needs-research: suggest specific vendor status-page archives and regulator incident-notice repositories suitable for this exercise -->

## Keep it

Save the full timestamped trajectory, the three messages, the anti-pattern audit, and the reflection. This is the artefact you re-read before the next incident. The patterns of your pulls — where you over-reassure, where you under-communicate, which specific partner you forget to loop in — are the personal calibration this exercise is designed to surface. The exercise does its work on re-read, not on first pass.
