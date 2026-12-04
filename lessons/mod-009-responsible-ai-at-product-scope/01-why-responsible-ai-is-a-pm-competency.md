# Why Responsible AI Is a PM Competency

> **Chapter 1 of 8 · Module 09: Responsible AI at Product Scope**

The question this module answers is: **what does an AI-Augmented Product Manager actually own on the responsible-AI surface, and what do they route to a specialist?** The answer is not "everything" and it is not "nothing." It is a specific, bounded working-literacy — enough to make the right product calls, recognize the right governance language in an enterprise RFP, and know which partner's inbox the hard question belongs in.

## Motivation

Three signals from the field define the scope of this module:

- **Regulated-domain postings insist on it.** GreenSky (fintech), Harvard (higher education), and Anthropic (enterprise) list responsible-AI literacy as a baseline, not a bonus. Wisdom's PM listing calls out healthcare and fintech explicitly: *"Bonus if you've done this in healthcare, fintech, or another regulated space."* The common language across those postings is not "you must write policy" — it is "you must make product decisions without getting it wrong in the ways that matter."<!-- needs-research: confirm exact posting language from Harvard post-09, GreenSky post-06, Anthropic post-14, Wisdom post-05 as cited in the role-planning source material -->
- **Enterprise deals surface governance frameworks before signature.** NIST AI RMF, EU AI Act Article numbers, ISO/IEC 42001 clauses all now show up in RFPs, procurement questionnaires, and the security-and-compliance review for any serious B2B AI feature. A PM who cannot read the vocabulary is slow in the deal cycle and a liability on the review call.
- **Incidents are cross-functional.** When an AI feature misbehaves, the diagnosis is technical, the fix is usually engineering, and the communication is product. The PM sits at the hinge. A PM who can neither recognize the problem class nor shape the user-facing message is the bottleneck.

Responsible AI is not a sidecar craft. It is the discipline that lets the AI-PM keep shipping confidently in the exact domains where the role is paid the most.

## What this module is — and isn't

This module teaches **product-level working literacy**. Specifically, it installs four things:

1. The six product-scope primitives (fairness, transparency, privacy, bias detection, audit trails, explainability) at a depth where you can write them into a PRD, debate a trade-off, and recognize them in a vendor diligence questionnaire.
2. The three governance frameworks you will meet in enterprise deals (NIST AI RMF 1.0 and the GenAI Profile, EU AI Act, ISO/IEC 42001) at a vocabulary level — enough to recognize the clauses, not to interpret them unilaterally.
3. The two user-facing surfaces that are entirely a PM's call (AI disclosure copy and opt-out flows) and the one that is shared with the agent designer (the human-review surface, which `mod-006` already builds).
4. The routing map — what you hand to `ai-risk-engineer` (your peer, at level 25), what you escalate to `senior-ai-governance-architect` (at level 50), what goes up to `head-of-ai-governance` (at level 60).

This module is **not**:

- A governance-architect's textbook. The deep policy design, model-risk management program, red-team program, and fairness-audit toolchain live with specialists.
- A legal interpretation. The EU AI Act article references are vocabulary, not legal advice; the ISO/IEC 42001 clauses are vocabulary, not compliance certification.
- A replacement for your company's AI policy. Your org has (or will have) a policy document owned by a governance function. This module teaches you how to read it fluently and work with the team that maintains it.

Put plainly: at the end of this module, you can make product calls that don't require a specialist and can recognize the ones that do.

## The three scope lines

Three deferral patterns, each up or sideways, that the module returns to in [Chapter 8](08-carrying-responsible-ai-through-roadmap-trade-offs-and-whats-next.md):

- **Up to `senior-ai-governance-architect` (level 50).** The deep architecture — the program structure, the model-risk management framework, cross-portfolio policy, the long-running fairness audit — belongs here. You bring the product context; they bring the architecture.
- **Up to `head-of-ai-governance` (level 60).** The leadership-level calls — whether a product crosses a regulatory boundary the company is willing to defend, what the board sees, how the company responds to a regulator inquiry — belong here. You brief them with facts; they decide the posture.
- **Sideways to `ai-risk-engineer` (your peer, level 25).** Engineered-risk work — red-team design, adversarial evals, the detailed implementation of safeguards, incident forensics — belongs to the risk engineer. You scope the product harm; they build the technical check.

The common error is to collapse these three into one person. In a mature AI org they are distinct partners, and the PM who treats them as one blurs the signals they need in order to help you.

## What you should walk out of this module able to do

By the end of these eight chapters and the four exercises, you should be able to:

1. Name the six product-scope responsible-AI primitives from memory and write each into a PRD section at the right altitude.
2. Recognize NIST AI RMF function names (Govern, Map, Measure, Manage) and the EU AI Act articles PMs most often meet (4, 9, 10, 14, 15, 50) when they appear in a procurement questionnaire, and route interpretation questions to the right partner.
3. Install an AI-disclosure norm at the product surface — what the user sees before, during, and after they interact with an AI system — and defend the copy choices.
4. Design an opt-out flow that is genuinely available, not theatrically available, and a human-review handoff for cases the agent must not complete alone.
5. Run the first forty minutes of an AI-reliability incident — triage, diagnosis framing, and the first user-facing communication — before handing off to the risk engineer and incident commander.
6. Make the three recurring roadmap trade-offs (ship-date vs. eval maturity, feature expansion vs. provenance coverage, autonomy expansion vs. audit-trail readiness) with a stated position rather than a vibe.
7. Route a governance question to the right partner — up to the architect, up to the head, or sideways to the risk engineer — in the first message, not the third.

Everything else is practice, which is what the four exercises at the end of the chapter sequence are for.

## How to read this module

The module is ordered so that each chapter's output is reusable in the next. Chapter 2 names the primitives; Chapter 3 names the frameworks that organize them for enterprise review; Chapters 4 and 5 install the two user-facing surfaces (disclosure and opt-out / human review); Chapter 6 shifts the defaults for regulated domains; Chapter 7 is the incident muscle; Chapter 8 lands the roadmap and routing discipline.

Read it in order the first time. Skim it as a reference the next time you meet a procurement questionnaire that cites a clause you haven't seen for six months — the deliberate goal is that the vocabulary is close enough at hand to use without re-reading the whole module.

## Summary

- Responsible AI at product scope is a bounded working-literacy, not the full governance craft. The PM contributes product decisions and routes specialist questions.
- The regulated-domain job postings make it baseline, not a bonus. Enterprise deals surface framework language in the review cycle. Incidents sit at the PM's hinge between technical diagnosis and user-facing comms.
- Three deferral directions — up to `senior-ai-governance-architect` for architecture, up to `head-of-ai-governance` for program leadership, sideways to `ai-risk-engineer` for engineered risk. Collapsing them is the common error.
- The module installs six product primitives, three framework vocabularies, two user-facing surfaces, and an incident muscle. Eight chapters, four exercises.

Next: [Chapter 2 — The Six Product-Scope Primitives](02-the-six-product-scope-primitives.md).
