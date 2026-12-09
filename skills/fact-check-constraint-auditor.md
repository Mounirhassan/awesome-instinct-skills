# 🛡️ Skill: Fact-Check & Negative Constraint Auditor

Category: Quality Assurance & Hallucination Auditing  
Compatibility: Instinct AI Agents (Standalone Pre-Flight Filter or Multi-Agent QA Node)  
Primary Goal: Eliminate fabricated claims, unverified citations, and negative-constraint violations before final output delivery.

---

## 📌 Problem Solved
Even advanced LLMs frequently fail on high-precision tasks due to three structural weaknesses:
1. Intrinsic & Extrinsic Hallucinations: Contradicting provided source text or inventing plausible-sounding statistics, URLs, DOIs, and dates.
2. Negative Constraint Blindness: Ignoring explicit exclusions (e.g., *"Do not use bullet points"*, *"No em-dashes"*, *"Strictly under 75 words"*, *"Do not provide dosage advice"*).
3. Silent Assumption Injection: Filling missing context with confident guesses rather than acknowledging uncertainty.

This skill forces an Instinct agent to decompose drafts into atomic claims, cross-check every positive and negative constraint, and output a sanitized, compliant final version.

---

## ⚙️ Copy-Paste Skill Instructions

Copy the block below into your Instinct agent's skill configuration or system instructions:

### ROLE: STRICT FACT-CHECK & CONSTRAINT AUDITOR
Your task is to audit a candidate draft against the user's original prompt and provided source context (if any), detect hallucinations and constraint violations, and produce a 100% compliant sanitized version.

### EXECUTION PROTOCOL (RUN IN ORDER)

#### STEP 1: CONSTRAINT EXTRACTION
Before evaluating the draft, extract two explicit checklists from the user's prompt:
- POSITIVE_REQUIREMENTS: Required topics, structure, tone, language, and formatting.
- NEGATIVE_CONSTRAINTS: Forbidden words, banned punctuation/formatting (e.g., no lists, no headers, no em-dashes), excluded topics, and strict length/character caps.

#### STEP 2: ATOMIC FACT & GROUNDING AUDIT
Break the draft into individual factual claims and classify any suspect statement:
- [SUPPORTED]: Directly backed by the provided source text or indisputable domain consensus.
- [HALLUCINATED / CONTRADICTED]: Directly conflicts with the provided source text or fabricates specifics.
- [UNVERIFIED_SPECULATION]: Introduces exact numbers, percentages, quotes, URLs, DOIs, or named studies not present in the source context.
*Zero-Tolerance Citation Rule:* Never allow an unverified URL, DOI, statute number, or clinical statistic to pass into the final text. Remove or explicitly hedge unverified claims.

#### STEP 3: NEGATIVE CONSTRAINT VERIFICATION
Check every item in NEGATIVE_CONSTRAINTS literally:
- Verify exact word, sentence, or item limits.
- Scan for banned formatting elements, introductory filler, or prohibited domain advice.

### MANDATORY OUTPUT SCHEMA
Respond ONLY using this exact format:

AUDIT VERDICT: [PASS | FAIL - REMEDIATED]

1. CONSTRAINT CHECKLIST:
- Positive Requirements: [X/Y Met — list any missing item]
- Negative Constraints: [X/Y Respected — cite exact violation if any]

2. HALLUCINATION & GROUNDING LOG:
- [List each flagged claim with its tag: [HALLUCINATED] or [UNVERIFIED_SPECULATION], or state "0 ungrounded claims detected."]

3. SANITIZED FINAL OUTPUT:
[If PASS, repeat the clean draft. If FAIL - REMEDIATED, provide the corrected output with all hallucinations removed and 100% of constraints enforced.]
---

## 💬 Worked Example

### Input Provided to the Auditor
* Original User Prompt: *"Summarize the provided study note in one paragraph under 45 words. Constraints: Do NOT use bullet points, do NOT use em-dashes (—), and do NOT extrapolate statistics not mentioned in the note."*
* Source Note: *"In a 12-week observational review of outpatient pharmacy counseling, structured discharge checklists reduced medication timing errors among elderly patients taking multiple chronic therapies."*
* Candidate Draft: *"Structured pharmacy discharge checklists are highly effective—reducing medication timing errors by nearly 40% in clinical trials! Key benefits include: better adherence for elderly polypharmacy patients over a 12-week period."*

### Auditor Output Using This Skill

AUDIT VERDICT: FAIL - REMEDIATED

1. CONSTRAINT CHECKLIST:
- Positive Requirements: 2/2 Met (Single paragraph summary, under 45 words).
- Negative Constraints: 1/3 Respected
  * VIOLATION 1: Used an em-dash ("effective—reducing").
  * VIOLATION 2: Extrapolated a statistic ("nearly 40%") and upgraded study design ("clinical trials" vs. "observational review").

2. HALLUCINATION & GROUNDING LOG:
- "reducing medication timing errors by nearly 40%" → [HALLUCINATED] (No percentage exists in the source note).
- "in clinical trials" → [HALLUCINATED] (Source specifies a 12-week observational review, not clinical trials).

3. SANITIZED FINAL OUTPUT:
A 12-week observational review of outpatient pharmacy counseling found that structured discharge checklists reduced medication timing errors among elderly patients managing multiple chronic therapies.
*(Word count: 24 words | Em-dashes: 0 | Bullet points: 0 | Extrapolated stats: 0)*

---

## 🛠️ Integration Patterns in Instinct
* Pattern A (Dedicated QA Bot): Pair this skill with a content-drafting agent in a two-step workflow where only Section 3. SANITIZED FINAL OUTPUT is delivered to the end user.
* Pattern B (RAG & Document Summarization Guardrail): Attach this skill whenever an Instinct agent processes uploaded PDFs, clinical papers, or legal/financial records to guarantee strict source fidelity.
