# The Three Artifacts the Pipeline Consumes

> **Chapter 2 of 9 · Module 08: AI-Assisted Discovery and Research Synthesis**

Discovery is a pipeline, not a single document. The outputs are consumed by other stages — the product brief, the roadmap trade-off, the pod's acceptance criteria — and each consumer has a *shape* it needs. This chapter names the three artifacts this module produces and the shape of each.

Pick these shapes deliberately. You can write anything you want in the margins; the three artifacts are the handoff contract.

## Why these three, and not others

A per-interview summary without a cross-interview matrix is a notes archive — useful to you, invisible to the next PM. A cross-interview matrix without per-interview summaries is a conclusion with no footnotes. A problem statement without either is a story.

The three artifacts are coupled on purpose. Each one points down to the layer below it for verification and up to the layer above it for meaning:

- **Per-interview summary** → is the atomic unit of evidence. Points down to the raw transcript. Points up to the matrix.
- **Cross-interview matrix** → is the pattern surface across participants. Points down to the summaries. Points up to the problem statement.
- **Problem-statement artifact** → is the pod-ready output. Points down to the matrix. Points up to the brief in [mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md).

A finding on the problem statement should always be chaseable through the matrix to a specific line of a specific summary to a specific stretch of a specific transcript. That trail is the point.

## Artifact 1 — The per-interview summary

**Reader.** You, next week. Your colleague who did not attend the session. A future PM onboarding onto this surface.

**Length.** About a page per 45-minute interview. Longer and it stops being a summary; shorter and it is not useful to the next reader.

**Template:**

```markdown
# Interview with [Participant handle] — [YYYY-MM-DD]

**Context.** [Role / segment / company size / use case in one line.]
**Recruiting source.** [How they came in — ensures the segment is interpretable.]
**Session length.** [Minutes.]
**Transcript.** [Path or link to the raw transcript file.]

## Top-of-mind problems (ranked by how often the participant returned to them)
1. [One-line statement] — see T:MM:SS, "quote".
2. [...]

## Workflow description
[A paragraph in the participant's own frame — their words, not product-team vocabulary.
Any term the participant used verbatim goes in quotes.]

## Workarounds in use today
- [workaround] — "quote" (T:MM:SS)
- [...]

## Signals of willingness to pay / adopt / switch
- [signal] — "quote" (T:MM:SS)

## Direct feature or product asks (treat with caution — users ask for solutions)
- [ask] — "quote" (T:MM:SS)

## Counter-evidence to the hypothesis entering the session
- [observation] — "quote" (T:MM:SS)

## Open questions this interview did not answer
- [...]
```

Two features are load-bearing:

- **Every bullet has a timestamp and a quote.** No un-cited bullet is allowed. If the participant said it, prove it. If the participant *implied* it, say "implied" and cite the quote the inference came from. ([Chapter 3](03-provenance-per-finding.md) is the full argument.)
- **Counter-evidence has its own section.** This is non-negotiable. The section's job is to make it structurally impossible to filter out the thing that contradicts your hypothesis. The model will not fill this in unprompted — you have to ask for it, every time, because it is where confabulation lives when the rest of the summary reads well.

**Who writes it.** The model, from the transcript and your interviewer notes. You verify in a 15-minute pass before it joins the matrix.

## Artifact 2 — The cross-interview matrix

**Reader.** You, when drafting the problem statement. Your PM peer reviewing your work. The design partner on the pod.

**Shape.** A table where rows are themes and columns are participants, or rows are participants and columns are themes — pick one and stick to it for the project. Cells contain either a citation (`P3 · T:14:22 · "we gave up and used Excel"`) or an explicit `—` for "theme did not come up with this participant."

**Template:**

| Theme | P1 | P2 | P3 | P4 | P5 | Prevalence | Strength |
|---|---|---|---|---|---|---|---|
| Onboarding stalls at email verification | P1 T:08:30 "..." | — | P3 T:11:00 "..." | P4 T:05:12 "..." | — | 3/5 | Strong — P1 and P4 abandoned the flow; P3 recovered but called it "worst part" |
| Export is the real product boundary | — | P2 T:19:40 "..." | — | — | P5 T:22:10 "..." | 2/5 | Weak — only two participants, both in same segment |
| ... | ... | ... | ... | ... | ... | ... | ... |

Three design rules:

1. **Every non-empty cell is a citation**, not a paraphrase. If the cell says *"user frustrated"*, it is wrong — if the cell says `P3 T:14:22 "I honestly just gave up"`, it is right.
2. **The empty cells matter as much as the full ones.** A theme that fires for 3/5 participants and silences for 2/5 is often a segment signal (the 2/5 are a different user), not a noise signal. The matrix is what surfaces the segmentation — do not collapse empties into noise.
3. **Prevalence and strength are distinct columns.** Prevalence is the count. Strength is the intensity of the evidence — did the participant abandon the product over it, or merely mention it? A 5/5 theme that was mentioned mildly is often less actionable than a 2/5 theme two participants lost a day of work to.

The matrix is the artifact the problem statement is *distilled from*. If you cannot defend a claim in the problem statement against a row of the matrix, do not make the claim.

## Artifact 3 — The problem-statement artifact

**Reader.** The PM writing the brief in [mod-003](../mod-003-prds-and-briefs-as-agent-context/README.md). The pod lead. The exec sponsor skimming for the decision ask. A new engineer on the team in six months.

**Length.** One page. If it is longer, you are writing the brief, not the problem statement.

**Template:**

```markdown
# Problem statement — [Surface] — [Date, YYYY-MM-DD]

## The problem in one sentence
[A single sentence — subject = user segment; verb = what they can't do today / do painfully;
object = the capability they need.]

## Who it is for (and who it is not for)
- **For:** [Segment], specifically [sharper description — the 2-3 traits that distinguish
  this group from adjacent users].
- **Not for:** [Adjacent segments the artifact deliberately excludes, with the one-line
  reason each is out of scope for this problem.]

## Evidence (every bullet cites the matrix)
- [Finding] — Matrix row: [Theme name]; prevalence [N/M]; strongest quote: P[x] T:MM:SS "quote".
- [...]

## Counter-evidence we considered
- [Finding that pulls against the problem statement] — Matrix row: [Theme name];
  prevalence [N/M]; quote.
- [Why we are proceeding anyway, or where this changes the scope.]

## What this problem statement is NOT claiming
- [Common misread 1 — the specific adjacent claim this artifact does not justify.]
- [Common misread 2.]

## What would change this problem statement
- [Observation / data / interview that, if it came in next, would invalidate or sharpen this.]

## Open questions for the brief
- [Question to defer to the brief author rather than resolve here.]
```

Four of those sections are the ones model drafts routinely drop. Keep them:

- **Not for** is where scope discipline lives. A problem statement that is "for everyone who ever touched our product" is not pod-ready — it is a vision statement.
- **Counter-evidence we considered** is where the module's central discipline shows up on the final artifact. If this section is empty, you did not run the matrix honestly.
- **What this is NOT claiming** blocks the common misread downstream. The engineer who reads this in two weeks will try to generalise; this section prevents the generalisation from happening silently.
- **What would change this** is the Popperian section — the condition under which you'd throw the artifact out. It is the thing that keeps the problem statement from becoming a shrine.

## How the shapes compose

A test: pick any sentence in the problem statement, follow it to a row in the matrix, follow that cell to a bullet in a per-interview summary, follow that bullet to a stretch of the transcript. If any link breaks, you have a traceability failure — and in this craft, traceability *is* validity. The next chapter is the full argument for why.

## Variations

The three-artifact spine is the minimum. Depending on the sources, you may add:

- **A support-ticket cluster artifact** when tickets are an input ([Chapter 5](05-mining-tickets-and-threads.md)). Treat it as a per-source analogue to the per-interview summary — one cluster per ticket group, with provenance back to individual tickets.
- **A competitive-landscape note** when a competitive sweep fed the problem statement ([Chapter 6](06-competitive-sweep-and-triangulation.md)). Attach it as an appendix with its own triangulation table — product-facing claims there are held to a higher evidentiary bar than inline mentions.

The spine stays the same. Problem statement → cites the matrix → cites the summaries → cites the transcripts. Everything else is an appendix.

## Summary

- Three artifacts: **per-interview summary**, **cross-interview matrix**, **problem-statement artifact**.
- Each layer cites the layer below it; the chain is what makes the output pod-ready.
- Load-bearing sections the model will drop if you don't ask: counter-evidence, scope exclusions, falsification criteria.
- Prevalence ≠ strength. Count participants separately from how hard the evidence hits.
- If the trail breaks anywhere, the claim at the top is unsupported — and in this craft, unsupported *is* wrong.

Next: [Chapter 3 — Provenance: Raw-Quote Fidelity Per Finding](03-provenance-per-finding.md).
