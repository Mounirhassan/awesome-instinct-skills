# 🧠 Awesome Instinct Skills

![Awesome](https://awesome.re/badge.svg)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

A curated collection of modular skills, structured system instructions, and multi-agent workflows designed for Instinct AI agents.

---

## 🎯 Overview
As autonomous AI agents move into daily workflows, raw prompting is no longer enough. This repository provides structured, constraint-driven Skills that help Instinct agents execute tasks reliably, prevent hallucinations, and collaborate safely across messaging channels like Telegram.

---

## 📂 Skill Categories

### 🤖 1. Multi-Agent & Telegram Orchestration
Skills designed for connecting two or more agents (e.g., Maker & Reviewer setups) without causing infinite reply loops.
* [Peer Reviewer & Loop Breaker](skills/peer-reviewer-loop-breaker.md) — Audits another agent's output in shared channels and enforces a strict max-turn termination rule.
* [Task Router & Planner](skills/task-router-planner.md) — Breaks complex requests into atomic subtasks with clear stop conditions.

### 🛡️ 2. Quality Assurance & Hallucination Auditing
Strict evaluation protocols inspired by RLHF standards.
* [Fact-Check & Constraint Auditor](skills/fact-check-constraint-auditor.md) — Verifies outputs against negative constraints and flags unsupported claims.
* [Rubric Grader](skills/rubric-grader.md) — Scores generated drafts using a structured 0–2 severity rubric before final delivery.

### 🔬 3. Scientific & Clinical Research Support
Domain-specific skills built with strict safety and non-diagnostic guardrails.
* [Medical Literature Summarizer](skills/medical-literature-summarizer.md) — Extracts key findings, methodology, and limitations from clinical papers without extrapolating medical advice.
* [Drug & Terminology Verifier](skills/drug-terminology-verifier.md) — Cross-checks pharmaceutical terminology, LASA risks, and ISMP formatting precision.

### 🌐 4. Bilingual Localization & Content (AR / EN)
Context-aware linguistic workflows beyond literal translation.
* [Technical & Medical Localizer (EN ↔ AR)](skills/technical-medical-localizer.md) — Preserves domain nuance, terminology accuracy, and clean formatting across Arabic and English.

---

## 🚀 How to Use These Skills
1. Browse the skill files inside the /skills directory.
2. Copy the structured Skill Prompt / Instructions block from the desired .md file.
3. Paste or load the skill into your Instinct agent configuration or workspace instructions.
4. *(Security Tip)* Never hardcode private API keys, bot tokens, or sensitive personal/patient data inside shared skill files, and review your agent's data-training privacy settings before deployment.

---

## 🤝 Contributing
Contributions, new skill templates, and workflow optimizations are welcome! Feel free to open an Issue or submit a Pull Request following clean, constraint-driven prompt formatting.

---
*Curated and maintained by Mounir S. Hassan — Clinical Pharmacist, AI Quality Evaluator, and Author of Prescriptive AI.*
