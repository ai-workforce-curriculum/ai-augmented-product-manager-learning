# Exercise 04: Interview Ethics and Consent Script for One Session

**Module:** [Module 08: AI-Assisted Discovery and Research Synthesis](../README.md) · **Time:** 2 hours · **Output:** a spoken consent script, a written consent note, and an internal data-handling note — all three tuned to a specific real session your stack could actually run

## Problem statement

You need the three consent artifacts from [Chapter 8](../08-interview-ethics-and-consent.md) ready *before* the first session you run, not after a participant catches you off-guard. By the end of this exercise you have produced:

- A 60-90-second spoken consent script, tuned to the specific tool stack you would use.
- A one-page written consent note that could be emailed before the session.
- An internal data-handling note capturing where the data goes, who sees it, and when it is deleted.

The exercise is specifically against *your real stack* (or a stack you intend to use). Generic consent templates fail in the moment because they can't answer the participant's follow-up question. The purpose of this exercise is to force you to settle every concrete answer in writing, once, so you can run the artifact as-is for the next session.

## Prerequisites

- You have read [Chapter 8: Interview Ethics and Consent for AI-Assisted Capture](../08-interview-ethics-and-consent.md).
- You have picked **one concrete scenario** you'd actually run:
  - Who is the participant? (A real recruiting candidate, or a specific archetype from your target segment.)
  - What is the session? (A 45-minute discovery interview; a workflow shadow; an internal operator diary debrief.)
  - What tools would you use? (Zoom cloud / local recorder / AI notetaker; which specific transcription service; which specific LLM for summarisation.)
  - Where would the data live? (Google Drive folder with specific access; research-tool project; team shared drive.)
- You have access to the terms of service, privacy policy, and data-handling tier for each tool in your stack. You are allowed to use publicly available terms; the point is that you check them, not that you have insider information.
- If your organisation has a legal, privacy, or compliance function, you have confirmed you can publish a draft consent for internal review (regulated domains — healthcare, finance, education — require this).

## Steps

### 1. Settle the ten questions (30 minutes)

Before drafting any artifact, answer these specifically in writing. Vague answers here produce vague consent downstream.

1. Which tool records the audio? Where does the audio live after the call?
2. Which tool produces the transcript? Where does the transcript live?
3. Is either of those tools training models on your inputs by default? What does the plan you'd actually use say?
4. Is either tool retaining the data, and for how long?
5. Which model do you summarise with? What is its retention and training policy on your plan?
6. How long do the raw and derived artifacts live before deletion?
7. Who at your organisation can read the raw and derived artifacts? How do they authenticate?
8. For a participant in another country (EU, UK, US, APAC), is there a cross-border transfer involved? If yes, what covers it?
9. If a participant withdraws consent after the session, what is the specific process by which their data is removed from every artifact?
10. How do you want to handle moments where the participant says something and wants it off-the-record — in-session mechanic, post-session mechanic, both?

Write the answers as a short Q&A doc. This doc is not shown to the participant; it is the source of truth you'll draw the three artifacts from.

### 2. Draft the spoken consent script (20 minutes)

Produce a 60-90-second script following the Chapter 8 template. Key requirements:

- Every blank in the template is filled with a specific answer from step 1, not a placeholder.
- Training behaviour is named explicitly. "This tool does not train models on the content of our session on the plan we use" — specific, not vague.
- Right to withdraw is named with a specific contact method.
- The script ends with "Any questions before we get into it?" — a non-formality invitation.
- Read it aloud, timed. If it's over 90 seconds, trim; over 2 minutes and participants tune out.

### 3. Draft the written consent note (30 minutes)

Produce the one-page note following the Chapter 8 template. Specific requirements:

- "Where the captured material is stored" names specific locations (specific drive paths, specific research-tool projects), not generic phrases.
- "Whether the captured material is used for AI training" has a direct yes/no for each tool in the pipeline.
- The "Your rights" section includes a working contact method for withdrawal — and the process you'd actually run to honour it.
- Formatting is one page, readable in two minutes.

### 4. Draft the internal data-handling note (20 minutes)

Produce the internal note following the Chapter 8 template. This artifact is for your records; it is not shared with the participant. Specific requirements:

- Study identifier, participant handle(s), date.
- Specific capture-tool and processing-tool names and versions.
- Specific storage paths and the access list (which colleagues can read what).
- Specific retention schedule (when each artifact is deleted).
- Space for "known deviations" that will be filled in after the session — if the participant asks for something off the record, if a recording fails, if anything deviates from the consent artifact.

### 5. Pressure-test the artifacts (15 minutes)

Hand the written consent note to a colleague who has no context on the study. Ask:

- Where does my audio go?
- Will my words be used to train an AI model?
- Can I ask you to delete this later? What happens if I do?
- If I'm in Germany and you're in the US, what rules apply?

If they can't find the answers in the artifact in under a minute, the artifact is too vague. Iterate.

### 6. Reflection (5 minutes)

Half a page:

- Which of the ten questions did you not know the answer to before this exercise? That is the gap your prior practice was hiding.
- Which tool in your stack has the weakest data-handling terms for research use? Is it worth switching, or worth constraining the session type (no recording; notes only)?
- Where would your written consent note fail a legal review today? Note the specific sentence; that's where the legal partnership starts.

## Starter guidance

- **Settle the ten questions before you draft.** The instinct is to start writing the artifact; the artifact gets re-written every time you realise you don't know an answer to one of the ten. Answering first is faster.
- **Specifics over reassurance.** "Audio is stored on our Zoom tenant for 60 days before auto-deletion; Zoom's enterprise agreement with us states no training on recorded content" beats "your data is handled securely." The first version answers the follow-up question; the second one invites it.
- **If you don't know the answer, that's the signal.** If you cannot say with certainty whether a given tool trains on your inputs, you cannot run the session responsibly with that tool. Either find out, switch tools, or skip the recording.
- **Regulated domains require a legal review.** For healthcare, finance, education, children's-product work: the written consent note is a draft for your legal/privacy function to review, not a shippable artifact. Mark it as such.
- **Build the artifacts once, reuse widely.** The cost of this exercise is paid once per stack. Future sessions use the same artifacts with per-session substitutions (participant, date, study name).

## Acceptance criteria

You have completed the exercise if all of the following are true:

- **The ten-question Q&A doc exists** with specific answers to all ten (not "TBD" or "generally"). If you had to defer any to a legal function, the deferral is explicitly marked and the question has a working answer for the scenarios you'd actually run while the legal review is pending.
- **The spoken consent script is 60-90 seconds read aloud**, filled in for your specific stack, with no `[placeholder]` strings remaining.
- **The written consent note is one page**, with every section filled in specifically for your stack. Training behaviour is named with a yes/no per tool. Withdrawal contact and process are specific and runnable.
- **The internal data-handling note is complete** with specific storage paths, specific access list, specific retention schedule, and a template section for post-session deviations.
- **A peer passed the pressure-test.** Someone who hasn't seen the artifacts could answer all four pressure-test questions from the written consent note in under a minute.
- **The reflection names at least one specific gap.** "I didn't know what my Zoom enterprise plan says about training" is a specific gap; "I need to think about privacy more" is not.

## Stretch goals

- **Produce a second set for a different session type.** A workflow shadow carries more risk than a one-hour interview (more PII, more incidental exposure). Re-draft the three artifacts for a shadow scenario and note what changes. The data-handling note typically expands the most.
- **Run the regulated-domain variant.** Pick healthcare or finance. Re-draft the artifacts under HIPAA (or equivalent) assumptions. What does your current stack actually support under those rules? If the answer is "not much," that's the research gap for a legal partnership conversation.
- **Localise for a non-US participant.** Draft the written consent note and the data-handling note for an EU participant. GDPR adds specific language (lawful basis, data controller, right to erasure). Reach a draft; then have a GDPR-literate colleague or your privacy function review. Note the translations and clauses they added.
- **Add an AI-disclosure sentence.** If the model summarisation of the session will feed an AI feature the participant could later interact with as a user, the consent should name that loop. Draft the extension sentence; see where the product-scope responsible-AI framing from [mod-009](../../mod-009-responsible-ai-at-product-scope/README.md) will pick this up.

## Keep it

The three artifacts are templates for the next 50 sessions you run. The Q&A doc is the source of truth; when a vendor changes terms or you switch tools, you re-answer the affected questions and regenerate the three artifacts from the Q&A rather than editing each artifact in isolation.

If your organisation has a research ops function, this artifact set is the kind of thing they'd want in a shared library — the compound value of a single PM doing this exercise once and the whole PM team inheriting the result is the point.
