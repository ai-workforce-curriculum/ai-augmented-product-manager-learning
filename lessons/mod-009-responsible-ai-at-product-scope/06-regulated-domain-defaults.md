# Regulated-Domain Defaults

> **Chapter 6 of 8 · Module 09: Responsible AI at Product Scope**

The chapters so far developed the responsible-AI primitives, framework vocabulary, and user-facing surfaces at a baseline every AI PM should run. This chapter names what shifts when the product serves a **regulated domain** — fintech, healthcare, higher education, employment, housing, government — where being wrong carries massive, often legally cognizable consequences for the person on the other end, and where AI-PM job postings commonly treat prior experience as a bonus qualification. The shifts are not always subtle; most are structural. The PM who assumes "we'll figure out the compliance later" in these domains is wrong twice — once about the timeline and once about the fix cost.

## What "regulated domain" means for a PM

Three features define a regulated domain for responsible-AI purposes:

- **A specific statute or regulator can sanction the product**, directly or through an operator. Not "we care about ethics" — e.g., "the Consumer Financial Protection Bureau (fintech), the HHS Office for Civil Rights (healthcare), the EEOC (employment), the Department of Education, the state insurance commissioner, or an EU national authority under the AI Act can fine us." The exact list depends on the domain and jurisdiction; the point is that a named enforcer exists.
- **The failure cost lands on a protected class, an individual's livelihood, or a bodily/legal interest**, not on the company's reputation alone. The customer whose loan is wrongly denied, the student whose essay is wrongly flagged, the patient whose prescription is wrongly adjusted.
- **There is a pre-existing body of law and expectation about human oversight** that predates the AI feature. AI has not created a new regulatory regime in these domains; it has entered one.

These three together change the responsible-AI defaults in ways the rest of this chapter names.

## The four shifts

### Shift 1 — Launch gates get stricter and more binary

In an unregulated domain, launch readiness is a judgment call across many signals. In a regulated domain, specific gates are more binary:

- Legal and governance sign-off is required, not advisory.
- Specific documentation artefacts (risk assessment, model card, explainability brief, impact assessment) must exist before launch, not after.
- Measurement thresholds for fairness and accuracy are often numeric and non-negotiable, set by legal counsel or by the regulator's prior guidance rather than by product preference.
- An appeal path is a launch gate, not a nice-to-have.

The practical effect on a PM: your launch date is not a function of eng velocity alone. The compliance artefacts and the governance sign-off have their own critical path. Plan for it.

### Shift 2 — Autonomy tiers 1 and 3 are frequently off the table

For high-consequence decisions in a regulated domain, the default is **tier 2 (AI suggests, human approves)** or sometimes **tier 4 (human only)**. The "AI acts, human audits later" pattern (tier 3) is rarely defensible for an individual-level adverse decision.

This is a spec-level constraint, not a quality improvement. The PM who proposes a tier-3 autonomy for an adverse-action decision in credit has misread the regulatory landscape; the right conversation is which tier is permissible and how to make the human-in-the-loop performant enough to ship.

### Shift 3 — Explainability becomes a surface, not a nice-to-have

In unregulated domains, explainability is a user-trust feature. In regulated domains it is often an obligation:

- **Credit decisions (U.S.).** The adverse-action notice under ECOA Regulation B §1002.9 must state the specific reasons for the decision, in a timeframe set by law.<!-- needs-research: confirm ECOA Regulation B §1002.9 adverse action notice content and 30-day timing -->
- **Employment decisions (various U.S. jurisdictions).** NYC Local Law 144 requires bias audits and candidate notices for automated employment decision tools; similar requirements are emerging elsewhere.<!-- needs-research: confirm NYC Local Law 144 (AEDT) scope, audit requirement, and candidate notice obligations -->
- **High-risk decisions under the EU AI Act.** Article 13 requires providers of high-risk systems to accompany them with instructions enabling deployers to interpret outputs; Article 86 (as of the final text) introduces a right to explanation of individual decision-making.<!-- needs-research: confirm Article 13 instructions-for-use requirement and Article 86 explanation rights in the final EU AI Act text -->
- **Automated decision-making under GDPR.** Article 22 interacts with Articles 13 and 15 to produce a right to "meaningful information about the logic involved."<!-- needs-research: confirm GDPR Articles 13, 15, 22 interaction on meaningful information about automated decision-making -->

The PM is not the one writing the adverse-action notice or the right-to-explanation response. The PM is the one making sure the product produces a decision for which such a notice can be written — reason-codes that map to the factors, a record of the inputs, a stable identifier that lets the operator retrieve it months later.

### Shift 4 — Audit trails are discoverable, not internal

In unregulated domains, the audit trail serves your team. In regulated domains, it also serves:

- **The affected person**, who may have a data-subject access right.
- **The regulator**, during an inquiry or inspection.
- **The operator's internal auditors and the external auditor** signing the compliance opinion.
- **Opposing counsel**, during litigation.

The design implications: longer retention, stricter access control, immutable write patterns, chain-of-custody-grade metadata (model version, policy version, reviewer identity, timestamps). The audit trail is a product feature with legal-review grade acceptance criteria.<!-- needs-research: confirm typical regulatory retention windows for financial and healthcare AI systems; these vary by domain and jurisdiction -->

## Domain quick-references

Four domains the AI-PM postings explicitly flag. Each gets a short — not comprehensive — list of what shifts, with pointers for where to go deeper.

### Fintech

Primary concerns: adverse action under credit laws, fair-lending analysis, suitability of advice, consumer-protection rules.

- **ECOA / Regulation B.** The adverse-action notice and the prohibition on using protected-class attributes in credit decisions. A model that uses proxies for a protected attribute (zip code, name, device) can create liability even if the protected attribute itself isn't an input.<!-- needs-research: confirm ECOA and Regulation B prohibitions on proxy variables -->
- **CFPB interpretive guidance on AI.** The Consumer Financial Protection Bureau has issued guidance on the adverse-action notice requirements for AI-based credit models. Expect to brief counsel on your model's reason-code approach.<!-- needs-research: confirm specific CFPB AI-related interpretive guidance and its current status -->
- **State insurance rules.** For insurance product features, state-level requirements on actuarial soundness and non-discrimination are the other binding regime.<!-- needs-research: confirm whether a specific NAIC AI model bulletin exists and is cited in product-review conversations -->

The GreenSky job posting cited in the role-planning material maps here.

### Higher education

Primary concerns: admissions, academic-integrity, student privacy, disability accommodation, federal financial aid eligibility.

- **FERPA.** Student education records have privacy protections that constrain data flows and retention for AI features operating on student data.<!-- needs-research: confirm FERPA education-record scope and consent requirements -->
- **Title VI and Title IX.** Disparate-impact analysis of admissions and academic-decision features; constraint on sex-based or race-based decisions.
- **Department of Education guidance on AI.** The U.S. Department of Education has issued guidance on AI in education; the practical effect for product teams is that admissions and student-decision features are treated as higher-stakes than a general-audience equivalent.<!-- needs-research: confirm the current Department of Education AI guidance document and status -->
- **Academic integrity.** AI-detection and AI-assistance features are a specific hot zone. False positives (students wrongly flagged as using AI) have well-documented harms.<!-- needs-research: cite recent reporting or academic studies on false positives from AI-text detectors in education -->

The Harvard posting cited in the role-planning material maps here.

### Healthcare

Primary concerns: FDA regulation of software as a medical device (SaMD), HIPAA privacy, clinical safety, professional-liability interactions.

- **FDA SaMD framework.** If the product makes clinical decisions, it may be a medical device subject to FDA review. The categorization is specialist territory; do not guess.<!-- needs-research: confirm current FDA Software as a Medical Device (SaMD) framework and the pre-market pathway for AI features -->
- **HIPAA.** PHI (protected health information) has strict retention, access, and transit rules that constrain where an AI feature can process data and with what third parties.
- **Clinical oversight norms.** Human-clinician-in-the-loop is the default in most clinical decision-support contexts.
- **Liability allocation.** The relationship between the product's recommendation and the clinician's decision has implications for professional liability. Do not design a product that implicitly transfers liability without legal sign-off.<!-- needs-research: confirm the current state of discussion on AI product liability vs. clinician liability in clinical decision support -->

Although healthcare is not in the primary AI-PM postings cited in the role-planning material, it is explicitly flagged in Wisdom post-05 as a regulated domain to be prepared for.

### Enterprise (B2B) and compliance-heavy verticals

Primary concerns: contractual obligations to enterprise customers, SOC 2 and ISO alignment, cross-tenant isolation, exportability of audit data.

- **Contractual over regulatory.** The binding constraints often come from the enterprise customer's own compliance posture: "our auditors require documentation of X." You are reading your customer's compliance regime, not a statute.
- **The Anthropic posting cited in the role-planning material maps to this category** — the responsible-AI literacy requirement comes from being the vendor that enterprise customers hand their compliance paperwork to.
- **Common asks in the review:** cross-tenant isolation guarantees, training-use certifications, audit-log exportability, incident-notification SLAs, data-residency controls.
- **Where this bites:** if an enterprise buyer's security team cites a NIST AI RMF function or an ISO 42001 clause, you need to answer with specificity. Chapter 3 is the vocabulary for this.

## Routing in regulated domains

The three-way deferral map from [Chapter 1](01-why-responsible-ai-is-a-pm-competency.md#the-three-scope-lines) shifts in regulated domains:

- **More questions route up** to the `senior-ai-governance-architect` and to the `head-of-ai-governance`, because the stakes are higher and the interpretations are binding.
- **Legal is a named partner on the PRD, not a reviewer at the end.** You are briefing counsel through the PRD process, not asking for approval of a finished artefact.
- **Compliance has its own timeline.** The compliance artefacts (risk assessment, model card, impact assessment, bias audit) have owners and critical paths; coordinate from day one.
- **The `ai-risk-engineer` sideways deferral happens earlier.** The eval and red-team work must begin before launch in regulated domains, not after.

The practical effect: a regulated-domain feature launch is a cross-functional production with four or five named owners. A PM used to running feature launches with product, eng, and design will find this count slow at first. It is slow on purpose.

## What this chapter is deliberately not

- A legal textbook. Every statute reference above is a pointer to a conversation with counsel, not a statement of your obligations. The citations in this chapter include `needs-research` markers because legal detail is exactly the place guessing is unsafe.
- A per-jurisdiction compliance guide. Regulated-domain rules differ meaningfully across the U.S., EU, UK, and other jurisdictions. Your governance partner will localize; your job is to know the shape of the obligation well enough to brief.
- A substitute for your company's domain-specific policies. If your company already has a fintech AI policy, a higher-ed AI policy, or a healthcare AI policy, read it and build to it; this chapter is background reading.

## Summary

- Regulated domains change four things: launch gates become binary, autonomy tiers 1 and 3 are frequently off the table, explainability becomes an obligation, audit trails become discoverable.
- Each of fintech, higher ed, healthcare, and enterprise B2B has a specific vocabulary and a specific set of named partners. Know the shape of the obligation; route interpretation to counsel.
- The three-way deferral map shifts: more questions route up, legal is a named partner from day one, the risk engineer joins earlier.
- Regulated-domain launches are cross-functional productions on a slower, less eng-velocity-constrained timeline. Plan for it.

Next: [Chapter 7 — Diagnosing and Communicating AI Reliability Incidents](07-diagnosing-and-communicating-ai-reliability-incidents.md).
