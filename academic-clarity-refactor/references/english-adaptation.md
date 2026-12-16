# English Academic Paper Adaptation Guide

Load this reference whenever refactoring or polishing an **English academic manuscript** (IMRaD, Economics/Management/Social Science, Statistics, or STEM empirical papers). It adapts the core principles in `SKILL.md` to English journal conventions rather than literally translating Chinese habits.

---

## 1. Abstract Conventions (English Journals)

- **Structure**: Follow either journal-mandated structured headings (*Background, Objective, Methods, Results, Conclusions*) or an unstructured single-paragraph arc (*Motivation → Research Question/Objective → Data & Identification → Core Findings → Contribution/Implications*).
- **Declarative & Objective**:
  - Do **not** use rhetorical questions in the abstract (replace *"Does X reduce Y?"* with *"We examine whether X reduces Y, how M mediates this effect, and to what extent..."*).
  - Avoid hype, advocacy, or meta-commentary (*"crucially"*, *"remarkably"*, *"our groundbreaking findings"*).
- **Tense Discipline**:
  - Established background facts / general truths: **present simple** (*"Labor mobility reshapes regional innovation."*).
  - What this study does / reports (Economics & Social Sciences convention): **present simple** (*"We construct...", "We find..."*)—keep consistent across the abstract; in STEM/biomedical IMRaD journals, **past simple** (*"We analyzed...", "Results showed..."*) is standard for methods and findings. Never mix tenses arbitrarily within the same clause sequence.
- **Finding Density**: Lead each finding with the substantive takeaway, backed by 2–3 core magnitudes (point estimates, elasticities, or ranges) and only the identification method essential to credibility.

---

## 2. Eliminating English AI-isms & Nominalization Stacking

### 2.1 High-Frequency AI Cliché Watchlist
Replace overused LLM stock phrasing with plain, verb-driven academic English:

| AI-Heavy Phrasing (Avoid / Trim) | Plain, Precise Academic Alternatives |
| :--- | :--- |
| *delve into*, *shed light on*, *unpack* (overused) | *examine*, *analyze*, *investigate*, *test*, *estimate* |
| *underscore*, *highlight* (repeated), *serve as a testament to* | *show*, *indicate*, *demonstrate*, *confirm* |
| *pivotal*, *paramount*, *crucial*, *multifaceted*, *nuanced*, *intricate*, *tapestry*, *landscape* | state the concrete role or mechanism directly (e.g., *primary channel*, *heterogeneous across regions*) |
| *foster*, *bolster*, *spearhead*, *harness*, *leverage* (abstractly) | *increase*, *raise*, *promote*, *use*, *rely on* |
| *It is worth noting that...*, *Importantly, ...*, *Notably, ...* (stacked) | delete the throat-clearing opener and start directly with the subject and verb |
| *In today's rapidly evolving / increasingly digital world...* | open directly with the concrete empirical or theoretical puzzle |
| *Moreover / Furthermore / Additionally* on consecutive sentences | vary logical connectors (*By contrast*, *Consistent with this mechanism*, *Turning to...*) or rely on clean subject-to-subject continuity |
| *completely eliminate*, *unequivocally prove*, *actionable levers*, *holistic framework* | state the exact empirical bound or mechanism plainly (*reduce bias*, *provide evidence consistent with*, *targeted measures*) |

### 2.2 Unpacking Noun Strings & Nominalizations
AI drafts often stack 4–6 nouns or turn strong verbs into weak noun phrases:
- **Dense**: *"The implementation of a sample-reweighting adjustment facilitates the mitigation of selection distortion."*
- **Clear**: *"Reweighting the sample by baseline covariates reduces selection bias."*

### 2.3 Cross-Asset Terminology Sync
When standardizing a term or removing shorthand (e.g., replacing `TWFE` or unifying a key concept), audit **prose, table headers/notes, figure captions, and in-figure axis/legend labels** together. Before re-running any plotting script to update figure labels, obtain user approval, edit label text only, and verify via diff that numeric outputs are untouched.

---

## 3. Terminology, Acronyms & Variable Symbols (English)

1. **Acronym Economy**: Define an abbreviation only if it recurs **at least 3 times** in the main text. Do not introduce one-off acronyms that force the reader to memorize extra labels.
2. **Three-Tier Handling**:
   - *Table/econometric shorthand* (`TWFE`, `IV-2SLS`, `FE`, `SE`, `Obs.`): write out in prose (*"two-way fixed effects"*, *"standard errors"*) unless the target journal routinely uses `2SLS` / `IV` / `DID` / `OLS` after first definition.
   - *Standard disciplinary acronyms* (`GDP`, `OLS`, `2SLS`, `DID`, `RCT`, `CI`, `SD`): spell out on first use—e.g., *"two-stage least squares (2SLS)"*—then use consistently.
   - *Variable names*: avoid dumping raw code names (`ln_tfp_op`, `treat_post_idx`) into prose sentences. Use readable conceptual names in prose, introducing symbols in parentheses on first definition and when linking prose to equations or table columns (e.g., *"total factor productivity ($\mathrm{TFP}$)"*).
3. **Self-Contained Tables & Figures**: Define every abbreviated column header, model label, and significance threshold in the table notes so readers can interpret tables without scanning back through the text.

---

## 4. Headings & Section Structure (English)

- **Match Disciplinary Style First**:
  - **Economics / Finance / Management / Statistics**: keep Level-1 and Level-2 headings concise and topical (*2. Data and Empirical Strategy*, *3.1 Baseline Results*, *3.2 Endogeneity*). Use Level-3 headings sparingly for distinct analytical blocks; either short topical labels or concise declarative takeaways (*3.2.1 Instrumental Variable Estimates* or *3.2.1 Effects Persist Under Historical Instruments*).
  - **Nature / Science / Applied STEM**: declarative takeaway subheadings are widely preferred at Level 2/3, kept concise (typically ≤ 12 words), without stacked colons.
- **Title Case vs. Sentence Case**: Enforce one consistent capitalization rule across the entire manuscript (per target journal style).

---

## 5. Topic-Sentence-First Paragraphs & Hedging Calibration

### 5.1 Break "Table-Narration" Openers & Stop Reciting Table Numbers
AI-generated empirical sections frequently open every paragraph with *"Table 3 presents the regression results of..."*, recite every coefficient, $t$-stat, and $p$-value already printed in the table, and bury the actual finding in the last sentence.
- **Avoid**: *"Table 3 presents the results of estimating Equation (1) using two-way fixed effects. Column (1) shows a coefficient of 0.045 (SE = 0.012, t = 3.75, p = 0.0002)..."*
- **Prefer (Topic Sentence First + Decisive Numbers Only)**: *"Policy exposure significantly raises firm productivity in treated regions (Table 3, Column 2). Estimating Equation (1) with two-way fixed effects yields a coefficient of 0.045 (p < 0.01), implying an average productivity gain of roughly 4.5% relative to the control group."*
- **Intuition After Formulas**: After any algebraic derivation or counterfactual formula, add one brief intuitive example (e.g., *"holding other factors constant, a 1-percentage-point rise implies..."*) before reporting exact magnitudes.
- **Anchor Policy/Practical Implications (When Applicable)**: *Only when the manuscript includes or requires policy or practical recommendations*, open each recommendation by explicitly linking it to the specific empirical result that motivates it (do not force a policy section into purely theoretical or methodological papers).

### 5.2 Calibrate Causal Language, Hedging & Protected Statements
Distinguish precisely between identification tiers—never let polishing silently inflate associative evidence into causal proof, and never pad prose with empty defensive filler:
- **Strong causal design (validated IV / RCT / clean DiD)**: *reduces, increases, drives, causes, lowers*.
- **Conditional / observational / partial-equilibrium simulation**: *is associated with, predicts, corresponds to, would offset under the baseline parameter estimates*.
- **Protected boundary statements**: lock user-approved caveats (e.g., *"yields a negative point estimate that is statistically imprecise due to larger 2SLS standard errors"*) so they are preserved verbatim, while stripping gratuitous filler (*"results should be interpreted with caution"*, *"further research is warranted"*).

### 5.3 Transitions (No Redundant Thesis Summaries)
- In **English journal articles**, omit standalone *"Summary of Section X"* subsections. Use 1–2 orienting sentences at the start of major sections (*"Having established the baseline effect, we next test whether..."*) and brief bridging sentences where sections hand off to one another.
- Reserve explicit short chapter-end transition paragraphs for **multi-chapter dissertations/theses**.

---

## 6. English-Specific Final Audit Checks

- [ ] No rhetorical questions, hype adjectives, or absolutist claims in the Abstract or Conclusion.
- [ ] Consistent verb tense within the Abstract, Methods, and Results sections.
- [ ] AI cliché & buzzword scan passed (no clustered *delve / underscore / tapestry / pivotal / multifaceted / notably / holistic / actionable levers*).
- [ ] Every empirical paragraph opens with a substantive topic sentence and cites only decisive numbers rather than reciting whole tables.
- [ ] Causal verbs match identification strength; user-approved protected boundary statements are intact; gratuitous defensive filler is removed.
- [ ] Cross-asset sync verified across prose, table notes, figure captions, and figure labels; TOC Test passes.
- [ ] No raw code variable names left naked in prose; every acronym defined at first use (and dropped if used fewer than 3 times).
