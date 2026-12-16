---
name: academic-clarity-refactor
description: >-
  Refactors and polishes academic papers (Chinese and English) to eliminate
  AI-generated prose, jargon stacking, buried conclusions, and weak logical
  flow while strictly preserving empirical numbers, citations, and external
  formatting or rubric requirements. Use when a manuscript draft reads dense,
  mechanical, or unclear; when the abstract or conclusions bury key findings
  under technical terms; when section headings stack keywords instead of
  signaling takeaways; or when restructuring chapters for clear
  problem-method-finding-implication flow.
---

# Academic Clarity & Logic Refactor

## Overview

This skill provides a structured, low-rework workflow for refactoring academic manuscripts (in Chinese or English) so that they read clearly, flow logically from question to conclusion, and avoid both **AI-style jargon stacking** and **over-corrected colloquial prose**.

It targets prose, structure, framing, and signposting—never altering underlying empirical numbers, statistical significance levels, or factual citations.

## Scope & Hard Constraints

- **External Requirements Override Everything**: Before proposing structural cuts or merges, always check the user's rubric, advisor feedback, journal guidelines, or degree template. Mandatory sections (e.g., structured literature review items, technical roadmap figures, word-count windows) must be preserved via reordering and tightening—never deleted to save space.
- **Zero Fabrication & Zero Silent Numerical Drift**: Never invent citations, alter regression coefficients, change significance stars, or overstate borderline/insignificant results as strictly significant.
- **Protected Statements Lock**: Before editing, list any user-approved statistical boundary statements (e.g., small-sample caveats, insignificant sub-dimensions, weak-IV variance notes) as **protected statements** that must survive refactoring verbatim or near-verbatim—while stripping gratuitous defensive filler (*"should be interpreted with caution"*, *"cannot be ruled out"*) elsewhere.
- **Language Adaptation**:
  - For **Chinese academic papers**, apply the default rules below together with [rules-checklist.md](./references/rules-checklist.md).
  - For **English academic papers**, additionally load and follow [english-adaptation.md](./references/english-adaptation.md) (covering IMRaD/Econ conventions, tense discipline, AI cliché bans, topic-sentence-first paragraphs, and hedging calibration).

## Core Principles

### 1. Single Main Thread & Technical Demotion
- Anchor the entire paper on **one core real-world or scholarly question**, decomposed into 2–4 progressive sub-questions (e.g., *main effect → mechanism/channel → heterogeneity or policy/intervention impact*).
- Demote technical corrections (e.g., measurement-bias fixes, denominator adjustments, data cleaning) from the opening research question or lead conclusion into a **methodological highlight**—mentioned concisely in the abstract's methods sentence and detailed in the data/methods section.

### 2. Objective, Finding-First Abstract
- Follow a clean five-part progression: **Background → Objective → Data & Methods → Numbered/Structured Key Findings → Implications**.
- Keep the tone strictly **objective, concise, and declarative**: avoid rhetorical questions, exclamation marks, editorializing commentary, and colloquial/journalistic verbs.
- Keep the methods block descriptive (what is done and under what constraints), moving lengthy causal or technical explanations into the main text.
- Write each finding as **a clear plain-language takeaway first + 2–3 essential quantitative figures + critical method names only when they carry substantive meaning**. Keep secondary robustness checks in the body.
- Group findings strictly by logical role (do not mix mechanism findings into the main-effect bullet).

### 3. Tiered Terminology, Cross-Asset Sync & Anti-Buzzword Discipline
- **Coined or stacked jargon** (dense compressed noun phrases) → unpack into clear, standard academic clauses explaining *who affects whom* or *what measurement/restriction changes*.
- **Strip bureaucratic buzzwords, absolutist claims & defensive filler**: remove empty policy/corporate clichés (e.g., *抓手/精准/闭环/痛点* or *holistic/leverage/actionable levers*), absolutist exaggerations (*彻底消除/严格恒等* or *completely eliminate/unequivocally prove*), and unprompted defensive hedging that adds no analytical substance.
- **Standard disciplinary terms** → retain them, and on first appearance either add a brief half-clause explaining *what problem the method solves* or introduce the problem first (*"To address [problem], we introduce [method]..."*). Vary phrasing naturally by context.
- **Acronyms (no one-size-fits-all ban)**:
  1. *Non-standard / table-shorthand abbreviations* (e.g., `TWFE`, `IV-2SLS`, `SE`, `FE`, `LATE`, `CV`): write out in full in prose; keep abbreviated in tables to save width.
  2. *Universal disciplinary abbreviations* (e.g., `GDP`, `OLS`, `2SLS`, `Bootstrap`, `Sobel`, $p$-value): introduce as full name + abbreviation on first use, then reuse freely.
  3. *Model variable symbols*: refer to variables primarily by readable domain names in prose; attach variable symbols in parentheses on first definition and whenever mapping prose directly to table columns/equations.
- **Cross-asset terminology sync**: whenever a core term or abbreviation is standardized in prose, check **table column headers, figure captions/notes, and in-figure axis/legend labels**. If updating in-figure labels requires re-running plotting scripts, ask user consent first, modify label text only (never calculation logic), and verify via diff that numeric outputs are unchanged.

### 4. Heading Hierarchy Discipline
- **Level 1 (Chapters) & Level 2 (Sections)**: keep conventional, clean academic/workflow labels (e.g., *Introduction*, *Baseline Results*, *Endogeneity*) so the table of contents communicates methodological completeness at a glance.
- **Level 3 (Subsections)**: eliminate keyword-stacking titles; rewrite as concise takeaway/purpose titles—empirical subsections state the **finding**, methodological subsections state **what problem is solved**. Optional `Short Topic: Key Takeaway` format is allowed if kept compact (Chinese ≤ 20 chars; English concise enough not to wrap awkwardly).
- **Do not over-fragment**: only split a Level-2 section into Level-3 subsections when it contains two or more distinct analytical points or substantial length.

### 5. Lean Introduction & Eliminating Internal Redundancy
- Order the introduction as **Phenomenon/Context → Core Research Questions → Literature Gaps → Approach & Paper Structure**.
- Move detailed variable definitions, formulas, and estimation mechanics out of the introduction into the data/methodology section (keep only a one-sentence scope definition in the introduction).
- In literature-review method critiques, structure each point as **Problem → Limitation of Existing Work → This Paper's Approach**, avoiding premature equation dumping that duplicates later chapters.
- Consolidate redundant roadmap elements (e.g., avoid repeating the exact same chapter breakdown across a prose list, a methods table, a roadmap figure, and a separate structure section).

### 6. Chapter Signposting, Anti-Table-Recitation & Anchored Conclusions
- **Chapter openers (2–3 sentences)**: state which research question the chapter answers and the main analytical path, preventing abrupt starts with equations or hypotheses.
- **Result/argument paragraphs (4-beat logic + intuition first)**: organize organically as **Question/Claim → Approach → Key Quantitative Evidence → Substantive Meaning**, breaking the AI habit of reciting coefficients and test statistics before stating what they mean. Vary sentence openings and transitions so the four beats never become a repetitive template. After mathematical derivations or simulation formulas, give a plain intuitive example (e.g., *"if X rises by 1%..."*) before citing exact magnitudes.
- **Stop reciting table numbers in prose**: when coefficients, standard errors, $z$-stats, and $p$-values already appear in a table, keep only the **1–2 most decisive figures** and their economic magnitude in the text. Cutting redundant numerical recitation creates room for clear signposting without bloating word count.
- **Chapter closers (2–3 sentences)**: for multi-chapter Chinese theses/course papers, close core body chapters with a brief untitled transitional paragraph summarizing the takeaway and bridging to the next chapter (avoid standalone "Chapter Summary" subsections in short/medium papers). For English journal articles, prefer concise end-of-section transitions without thesis-style summaries.
- **Evidence-anchored conclusions (& conditional recommendations)**: mirror the abstract's numbered conclusions one-to-one without re-reciting four-decimal test statistics. *Only when the paper includes or requires policy/practical recommendations*, begin each recommendation with a brief clause explicitly anchoring it to the empirical finding that motivates it (do not force recommendations into papers that do not need them).

### 7. Title–Scope Alignment Check
- Verify that the paper title makes the roles of core variables unambiguous (cause, outcome, mediator/moderator, or method) and that its stated scope matches the actual empirical sample (neither narrower nor broader than the main estimation sample).

## Workflow

Execute full-paper refactoring in **four gated phases** to prevent costly full-manuscript style rework.

### Phase 1: Manuscript Audit & Constraint Alignment
1. Read the manuscript (or its abstract, outline, and representative chapters) alongside any external guidelines/rubrics provided by the user.
2. Diagnose concrete issues across five dimensions: main thread, abstract clarity, terminology/AI prose, heading structure, and chapter/paragraph flow.
3. Align with the user on key preferences in a brief, focused set of decisions (typically 4–6 items):
   - Writing language (Chinese vs. English) and target venue/rubric constraints;
   - Core research question decomposition and what belongs in methods vs. conclusions;
   - Abstract conclusion density (number of key figures and method names);
   - Terminology/acronym threshold and heading style;
   - Target word count and execution cadence.

### Phase 2: Pilot Rewrite (Abstract + Chapter 1 / Introduction)
1. Rewrite **only the Abstract and Introduction (Chapter 1)** first as a style pilot, applying [rules-checklist.md](./references/rules-checklist.md) (and [english-adaptation.md](./references/english-adaptation.md) for English manuscripts).
2. Present a concise changelog explaining structural moves, de-jargonizing choices, and any wording trade-offs.
3. Pause for user approval to calibrate the balance between **readability** and **formal academic objectivity** before touching the rest of the paper.

### Phase 3: Section-by-Section Plan & Batch Refactoring
1. Once the pilot style is approved, produce a **section-by-section refactoring plan** for the remaining chapters listing:
   - Proposed new headings (preserving Level 1/2 clarity and Level 3 takeaways);
   - Key rewrite points per subsection (what moves, what gets unpacked, where chapter openers/closers go);
   - Explicit confirmation that all external mandatory items remain intact.
2. Wait for plan approval, then execute the batch rewrite cleanly across all remaining chapters.

### Phase 4: Verification & Final Quality Audit
Before finalizing or compiling, run automated checks wherever possible and verify every item:
1. **Numerical provenance audit**: extract all numbers from the refactored prose and confirm each traces back to the original draft, tables, or estimation outputs; for any newly introduced derived conversions (e.g., percentage shares or economic magnitudes), document the exact calculation.
2. **Protected statements check**: run exact/substring searches to verify every user-approved statistical boundary statement survived intact without distortion or over-claiming.
3. **Regex sweep for banned terms & leftover acronyms**: scan prose (excluding table environments) for leftover non-standard abbreviations, replaced terms, bureaucratic buzzwords, absolutist claims, and unprompted defensive filler. Also confirm cross-asset consistency across tables and figures.
4. **Reference, build & TOC readability check**: verify all citations and cross-references compile with zero errors/overflows; perform a **TOC Test**—reading only the table of contents should reveal the full storyline and main takeaways.
5. **External rubric & consistent word-count report**: measure word count using one explicit, reproducible definition (e.g., body prose excluding abstract, tables, figures, equations, and headings) before and after refactoring, and confirm all rubric items are met.

## Common Mistakes

1. **Over-correcting into colloquial or journalistic prose**: Replacing dense academic jargon with slang or rhetorical questions (*"拖累/补上来/能不能挽回？"* or *"unlocks / game-changing / begs the question"*) makes the paper read like a blog post rather than scholarship. Aim for **plain, exact, formal academic prose**.
2. **Deleting mandatory rubric items for brevity**: Cutting a required literature-review sub-item or roadmap figure because it feels redundant causes immediate rubric penalties. Tighten and deduplicate content without deleting mandated sections.
3. **Turning the four-beat paragraph logic into a new AI template**: Starting every empirical paragraph with the exact same mechanical transitions creates a second-order AI tone. Keep the underlying logic consistent while varying syntax naturally.
4. **Banning all acronyms blindly**: Removing variable symbols or universal abbreviations (`2SLS`, `Bootstrap`, `GDP`) from prose breaks the visual bridge to equations and regression tables. Follow the three-tier acronym rule instead.
5. **Refactoring the entire paper in one pass without a pilot**: Style mismatches in tone, heading length, or detail density are cheap to fix on the Abstract + Chapter 1 and expensive to fix across 10,000+ words. Always gate on Phase 2.
