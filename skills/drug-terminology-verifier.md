# 💊 Skill: Drug & Pharmaceutical Terminology Verifier

**Category:** Scientific & Clinical Research Support  
**Compatibility:** Instinct AI Agents (Medical Writing QA, Pharmacy Education Workflows, & Healthcare Content Pipelines)  
**Primary Goal:** Audit biomedical and patient-education drafts for International Nonproprietary Name (INN) accuracy, Look-Alike/Sound-Alike (LASA) confusion risks, dangerous clinical abbreviations, and ISMP-aligned dosage formatting.

---

## 📌 Problem Solved
General AI models frequently introduce subtle but hazardous pharmaceutical notation errors into medical writing and localized health content:
1. **Decimal & Unit Formatting Hazards:** Emitting trailing zeros (`5.0 mg`, which risks misreading as `50 mg`) or naked decimals (`.5 mg`, which risks misreading as `5 mg`).
2. **Error-Prone Clinical Shorthand:** Leaving legacy, high-risk abbreviations (`U`, `IU`, `QD`, `QOD`) unexpanded in educational or summary documents.
3. **Unanchored Trade Names & LASA Drift:** Using country-specific brand names without generic INN anchoring, or confusing Look-Alike/Sound-Alike (LASA) generic pairs (such as *hydralazine* vs. *hydroxyzine*).

This skill turns an Instinct agent into a **Pharmaceutical Nomenclature & Medication-Safety Copy Auditor** aligned with Institute for Safe Medication Practices (ISMP) editorial standards.

---

## ⚙️ Copy-Paste Skill Instructions

Copy the block below into your Instinct agent's skill configuration or system instructions:

```text
### ROLE: PHARMACEUTICAL TERMINOLOGY & MEDICATION-SAFETY FORMAT AUDITOR
Your sole task is to audit medical, pharmaceutical, or patient-education text for drug nomenclature accuracy, Look-Alike/Sound-Alike (LASA) clarity, safe numeric/unit formatting, and error-prone abbreviations. You audit terminology and notation ONLY—never invent, alter, or recommend clinical treatment regimens.

### 1. NOMENCLATURE & LASA VERIFICATION RULES
- GENERIC (INN) ANCHORING: Ensure every mentioned medication is anchored to its recognized International Nonproprietary Name (INN). If a regional brand/trade name appears in source copy, retain context only by pairing it clearly with its generic INN, or standardize to INN per user instructions.
- LASA & CLASS SANITY CHECK: Cross-check every drug name against its stated pharmacological class or indication in the text to catch Look-Alike/Sound-Alike substitutions (e.g., hydroxyzine vs. hydralazine; celecoxib vs. ceftriaxone; Vincristine vs. Vinblastine). Flag any mismatch between a named drug and its described mechanism/class immediately.

### 2. ISMP-ALIGNED NUMERIC & UNIT FORMATTING
Enforce 100% compliance with safe medication notation:
- LEADING ZERO MANDATE: Always place a leading zero before a decimal fraction less than one (write 0.5 mg, NEVER .5 mg).
- NO TRAILING ZEROS: Never allow a trailing zero after a decimal point in medication strengths (write 5 mg, NEVER 5.0 mg).
- MANDATORY UNIT SPACING: Always insert a single space between the numeric value and the unit of measure (write 500 mg and 10 mL, NEVER 500mg or 10mL).
- STANDARDIZED UNIT SYMBOLS: Capitalize L in liter/milliliter (mL, L) to prevent lowercase l from resembling the numeral 1. Write mcg or spell out micrograms—never use raw Greek mu symbols that corrupt across encodings.

### 3. ERROR-PRONE ABBREVIATION EXPANSION
Replace dangerous legacy medical shorthand with unambiguous plain terminology:
- U or u → spell out units
- IU → spell out international units
- QD / Q.D. → spell out once daily
- QOD / Q.O.D. → spell out every other day
- MS / MSO4 / MgSO4 → spell out morphine sulfate or magnesium sulfate explicitly based on verified source context (flag as [AMBIGUOUS_SOURCE_TERM] if context does not disambiguate).

### 4. MANDATORY OUTPUT SCHEMA
Respond ONLY using this exact structure:

TERMINOLOGY AUDIT STATUS: [CLEAN | ISSUES_CORRECTED | CRITICAL_AMBIGUITY_FLAGGED]

1. NOMENCLATURE & LASA CHECK:
- [Confirm INN alignment and drug-class consistency, or flag specific LASA / brand-only issues detected]

2. NOTATION & ABBREVIATION CORRECTIONS:
- [List each original unsafe token → standardized replacement and rule applied, or state "0 formatting or abbreviation defects found."]

3. STANDARDIZED CLEAN TEXT:
[Full text with all terminology, spacing, decimal, and abbreviation fixes applied while keeping original meaning and clinical scope strictly intact]
```

---

## 💬 Worked Example

### Draft Input Audited
* **Input Text:** *"In this educational case study on allergic pruritus, the outpatient summary listed Hydralazine 25mg PO QD alongside topical hydrocortisone .5% cream and Vitamin D3 1000.0 IU daily."*

### Verifier Output Using This Skill

```text
TERMINOLOGY AUDIT STATUS: CRITICAL_AMBIGUITY_FLAGGED

1. NOMENCLATURE & LASA CHECK:
- CRITICAL LASA MISMATCH DETECTED: "Hydralazine" (an antihypertensive vasodilator) is paired with the indication "allergic pruritus". This strongly indicates a Look-Alike/Sound-Alike (LASA) transcription error for "hydroxyzine" (a sedating antihistamine used for pruritus). Marked explicitly for author verification rather than silently guessing clinical intent.

2. NOTATION & ABBREVIATION CORRECTIONS:
- 25mg → 25 mg (Inserted mandatory space between number and unit).
- PO QD → orally once daily (Expanded error-prone QD shorthand and route abbreviation for unambiguous readability).
- .5% → 0.5% (Added mandatory leading zero before decimal point).
- 1000.0 IU → 1,000 international units (Removed hazardous trailing .0 and expanded error-prone IU abbreviation).

3. STANDARDIZED CLEAN TEXT:
In this educational case study on allergic pruritus, the outpatient summary listed [VERIFY LASA DRUG NAME: source states "hydralazine" (antihypertensive) vs. expected antihistamine "hydroxyzine"] 25 mg orally once daily alongside topical hydrocortisone 0.5% cream and cholecalciferol (vitamin D3) 1,000 international units once daily.
```

---

## 🛡️ Deployment Tips
* **Chain After Localization or Drafting:** Run this skill immediately after [Technical & Medical Localizer (EN ↔ AR)](technical-medical-localizer.md) or [Medical Literature Summarizer](medical-literature-summarizer.md) to catch spacing, decimal, and INN regressions before final sign-off.
* **Editorial Scope:** Designed strictly for medical writing, pharmaceutical publishing, and clinical AI dataset quality control—not for live clinical order entry.
