# Social Science Writing Gate — Whole-Manuscript Economics v2.5.0-rc4

Current rc4 delta: see Contribution scope in the Introduction guide; the rc3 table-comparison guidance is retained. Prior release notes below describe inherited material.

An orchestration **Codex Skill** for empirical economics, environmental/energy economics, regional economics, and social-science writing. It coordinates established research Skills instead of copying all their code or documentation.

## What v2.5.0-rc2 changes (unreleased, not yet revalidated)

- **Whole-Paper Argument Map:** Check every central research question from the motivating economic phenomenon and closest literature through method, Results, Discussion and Conclusions.
- **Section Role Contract:** Make writing boundaries explicit without forcing a six-section template, fixed hypothesis count, or a causal design.
- **Global terminology ledger:** Inspect real/nominal variables, equations, table notes, embedded plot text and actual rendered PDF.
- **Evidence-sensitive argumentation:** Separate descriptive/accounting results, external explanatory studies and identified causal mechanisms; learn *rhetorical logic* from user-provided examples, not copied prose or models.
- **Targeted revisions:** For small edits use a lightweight local role check; do not require a full manuscript rewrite or extra validator.
- **Source-table fidelity:** Pivotal empirical claims require verification against the relevant Results table, model/interaction, and significance—not only an abstract summary; unresolved internal source conflicts remain bounded.
- **Drafting checkpoints:** A verified finding inventory precedes source-sensitive prose; section handoffs are enforced during writing; final review does not substitute for earlier execution.
- **Findings-first Discussion, tighter Conclusions:** Anchor interpretation in the study's observed contrasts, then compare independently verified external literature; remove technical re-audit from the conclusion.

The current package is **a local candidate for controlled revalidation**. Its predecessor rc1 underwent a controlled trial that did **not** establish superiority over v2.4; rc2 has not been independently tested. Do not state that the rc1 experiment validates rc2. v2.4.0-rc2 is its archive baseline; v2.3.0 remains the published stable version until the user authorizes a release. No project manuscript, installation, GitHub repository or analytical script has been modified.

See [VALIDATION_PLAN.md](VALIDATION_PLAN.md) and [INSTALL.md](INSTALL.md) for isolated A/B testing and rollback.

## Retained v2.4.0-rc2 Data/Methods improvements



- Separate journal Methods, a locatable replication companion and author-facing QA logs.
- Display central formulas without needless equation renumbering.
- Distinguish exact, analogous and framework-level source support at its actual verification depth.
- Apply the same principles to a non-carbon econometric brief without importing accounting formulas or cutoffs.

No installation or publication is represented by this candidate.

- **Data/Empirical Framework Exposition Check:** Put data provenance, essential equations, valid classification rules and clear economic meaning before implementation minutiae.
- **New original guide:** [data-empirical-framework-guide.md](references/data-empirical-framework-guide.md) covers variables and units, concise data sources, Figure/Table 1 placement, source-method matching, LMDI and author-specified identities, decoupling interpretation and reproducibility boundaries.
- **Independent Cursor review:** `DATA_METHODS_EXPOSITION: PASS/HOLD` is a writing-quality sub-check only, not an executable formal literature validator.
- **Transferability:** Do not impose the pilot paper's Section 3 numbering, Kaya/LMDI/Tapio choices, two-reference preference or figure moves on unrelated empirical papers.

## Retained v2.3.0 Introduction/Literature/Hypothesis improvements

- Concrete answerable economic research questions and contribution positioning; synthesis of verified literature findings.
- No H4 or other numbered hypothesis for sensitivity, robustness or software diagnostics.
- Concrete Introduction opening and proportionate results preview.

## Retained v2.2 Results improvements

- **Results Economic Magnitude and Comparison Gate:** Begin results with an economic phenomenon, select an informative *verified* comparison, explain its size and significance, and distinguish representative evidence from extreme cases.
- **Results exposition check:** Independent Codex–Cursor review reports `RESULTS_EXPOSITION: PASS/HOLD`, with numerical traceability and protection against cherry-picked contrasts.
- **Results guide:** [results-economic-comparison-guide.md](references/results-economic-comparison-guide.md) covers regional disparities, LMDI decompositions, decoupling, and measurement sensitivity.

## Retained from v2.1 and v2.2

- **Economic Interpretation Gate:** Connect results to economic puzzles, candidate mechanisms, evidence levels, competing explanations, and bounded policy implications.
- **Mechanism citations:** Usually one or two directly supporting papers per important claim, or one to three complementary sources for a mechanism cluster. These are not citation quotas.
- **Independent reviewing:** Scientific integrity, economic interpretation, and mechanism citation support are separate final acceptance gates. Cursor's ACP review must be real, not simulated.
- **Seven original Skills, two JMU guides, and two Anti-Defensive-Writing passes**, with token-efficient, selective source loading. Upstream Skills are not bundled.

## Install

**Pilot only:** Install this archive in an isolated, explicitly addressed directory; the active stable v2.3.0 installation and GitHub `main` must remain unchanged. See [INSTALL.md](INSTALL.md) for the reversible test. Do not create duplicate active installations.

## Files

- [SKILL.md](SKILL.md): Coordinating Skill and quality gates
- [references/manuscript-architecture-and-section-boundaries.md](references/manuscript-architecture-and-section-boundaries.md): v2.5 cross-section guide
- [VALIDATION_PLAN.md](VALIDATION_PLAN.md): isolated A/B protocol and release gate
- [REFERENCES_AND_SKILLS.md](REFERENCES_AND_SKILLS.md): Seven original Skills and economic-writing sources
- [references/data-empirical-framework-guide.md](references/data-empirical-framework-guide.md): v2.4 Data/Empirical Framework guide
- [references/introduction-literature-argument-guide.md](references/introduction-literature-argument-guide.md): v2.3 Introduction/Literature/Hypotheses guide
- [references/results-economic-comparison-guide.md](references/results-economic-comparison-guide.md): v2.2 Results drafting and reviewer checklist
- [references/economic-argument-guide.md](references/economic-argument-guide.md): Economic argument guidance
- [references/referee-and-source-checklist.md](references/referee-and-source-checklist.md): Independent referee and citation audit
- [INSTALL.md](INSTALL.md), [CHANGELOG.md](CHANGELOG.md): Installation and version history

## Attribution

Writing guidance is synthesized and adapted from sources acknowledged in [`REFERENCES_AND_SKILLS.md`](REFERENCES_AND_SKILLS.md). This repository does **not** bundle upstream Skills or copyrighted books. Scientific claims and references should be independently verified.

**Version: 2.5.0-rc1 (unreleased local candidate; requires controlled validation; active published stable remains v2.3.0 unless independently changed)**
