# Social-science-writing-gate v2.5.0-rc6 — coordinated Skills and reference inventory

The local rc6 extends [claim–evidence alignment](references/claim-evidence-alignment.md) from judging support to explaining the strongest defensible economic finding. It preserves the rc5 verdicts and earlier source, contribution and comparison rules. Older release notes document the inherited package.

Unreleased local v2.5.0-rc6 candidate for controlled validation, derived from the archived local v2.5.0-rc5 candidate. Earlier headings document retained provenance, not the current package release status.

This is an inventory **of dependencies and ideas cited in this Skill package**, not a claim that each upstream project is installed on the user's computer. The package includes only this coordinating Skill and original synthesis documents; it does **not** bundle the external Skills or books.

## A. Seven original underlying Skills (required to check locally and apply when available)

| # | Skill | Upstream source | Role |
|---|---|---|---|
| 1 | Econ Writing | https://github.com/hanlulong/econ-writing-skill | Economics research question, magnitude, mechanisms, contribution, argument |
| 2 | Scientific Writing | https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/scientific-writing | Scientific claims, clear structure, evidence and reproducibility |
| 3 | Literature Review | https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/literature-review | Research synthesis, competing accounts and positioning |
| 4 | Citation Management | https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/citation-management | Citation and DOI integrity; evidence-to-claim match |
| 5 | Anti-Defensive Writing | https://github.com/Kiterlin/anti-defensive-writing | Two genuine prose editing passes without removing necessary limits |
| 6 | Token Optimization | https://github.com/bm629/agent-skills/tree/main/skills/token-optimization | Targeted retrieval and concise agent handoffs |
| 7 | Ponytail | https://github.com/DietrichGebert/ponytail | Token-efficient reuse and compact workflow |

**Availability:** the authoring assistant cannot inspect the user’s Mac installations. Codex and Cursor must locate the real local `SKILL.md` files and log any unavailable components; naming a Skill does not prove execution.

## B. Two James Madison University empirical-writing guides (original mandatory references)

1. *Empirical Research Papers: An Overview* — https://www.jmu.edu/learning/writing-center/_files/link-library/empirical/empirical_research_article_overview.pdf?jmu_redir=r_uwc
2. *Introductions for Empirical Research Papers: An Overview* — https://www.jmu.edu/learning/writing-center/_files/link-library/empirical/introduction_and_lit_review_overview.pdf?jmu_redir=r_uwc

These are structural writing references, not economics mechanism data sources or automatic causal identification rules.

## C. Additional sources distilled into v2.0 and retained in v2.1

1. **franklee16/academic-research-skills** — https://github.com/franklee16/academic-research-skills — specifically `paper-taste`, `good-story-main`, `paper-taste/references/narrative.md`, `paper-taste/references/evidence.md`. Contribution: important problems, coherent narrative, evidence hierarchy, a few defensible claims. The `ft50-empirical-writing` guidance was considered **selectively**, not applied as a universal causal specification requirement.
2. **iik1/academic_writing_skills** — https://github.com/iik1/academic_writing_skills — specifically `econ-field-writing-style_SKILL.md` and `energy-economics_SKILL.md` as identified in the v2.0 provenance. Contribution: Results versus Discussion roles, economic interpretation and journal-specific style layering. Treat repository-derived journal patterns as non-authoritative until checked with official journal instructions.
3. **hanlulong/econ-writing-skill** — https://github.com/hanlulong/econ-writing-skill — also listed under A1, **not an eighth Skill**; source for mechanism predictions and economic significance.
4. **Keith Head, *The Introduction Formula*** — https://blogs.ubc.ca/khead/research/research-advice/formula — question/antecedents/value-added and Introduction-to-Conclusions closure.
5. **Marc Bellemare, *How to Write Applied Papers in Economics* (2020)** — https://marcfbellemare.com/wordpress/wp-content/uploads/2020/09/BellemareHowToPaperSeptember2020.pdf — practical mechanism interpretation, descriptive evidence, scope and economic relevance (especially discussion of mechanisms in §6.4).

These are **sources of adapted writing rules**, not extra dependencies that the package automatically installs, and their content is synthesized rather than copied wholesale.

## D. Coordinating Skill and bundled original reference files

- `SKILL.md` — authoritative coordinating instructions, now v2.5.0-rc6 (unreleased); retains the v2.1 mechanism-citation and v2.2 Results gates, adds Introduction/Literature/hypothesis checks.
- `references/economic-argument-guide.md` — applied argument patterns, evidence levels S1–S5 and new v2.1 citation examples.
- `references/referee-and-source-checklist.md` — source provenance, independent referee rubric and new v2.1 source-by-claim audit.
- `REFERENCES_AND_SKILLS.md` — this inventory.

Additional maintenance files: `INSTALL.md` and `CHANGELOG.md`.

## E. v2.1 principle (new)

**One distinct important economics mechanism or judgment: normally 1–2 directly relevant, verified studies. One coherent mechanism cluster: usually 1–3 complementary studies.** These are practical evidence standards, **not bibliometric quotas**. Source fit, verified findings, proximity to the supported claim, counterevidence, and honest distinction between external evidence and local evidence determine PASS/HOLD. Cite original computed Results with internal figures/tables, not artificial literature padding.


## v2.2 in-repository Results writing guide

`references/results-economic-comparison-guide.md` is an **original additional reference file** for the existing Skill. It is not an eighth external Skill and imposes no new download dependency. It operationalizes `econ-write`'s existing emphasis on substantive economic magnitude, empirical narrative and non-misleading heterogeneity reporting using verified results already available to the researcher.


## v2.3.0 — Introduction/Literature/Hypothesis reference

`references/introduction-literature-argument-guide.md` is a new **original synthesized** guide. It adapts general economics writing logic and closest-literature-positioning principles already cited in Section C; it does not copy the upstream `franklee16` or other Skill files. It adds a cross-paper editorial rule: sensitivity and robustness checks are supporting analyses, not numbered H4/Hn research hypotheses. The v2.3.0 refinement also emphasizes concrete economic openings and selective Results previews. This is the published stable version.


## v2.4.0-rc2 — Data and Empirical Framework guide (local pilot)

`references/data-empirical-framework-guide.md` is an **original synthesis** of manuscript-writing principles and the user's provided Zhejiang v2.9 Section 3.1–3.5 sample, not an additional third-party Skill or externally verified methods paper. It introduces the Source–Formula–Economic Meaning editorial check and the Cursor `DATA_METHODS_EXPOSITION` sub-review. The worked Zhejiang example is illustrative, not a prescribed model set. Data/method citations must be verified separately for the manuscript; this guide does not certify the papers cited in the user's draft.

## v2.5.0-rc2 — Manuscript architecture guide and local evidence only

`references/manuscript-architecture-and-section-boundaries.md` is a **new original cross-section synthesis**, not an eighth external dependency, a claim to have downloaded new literature, or a source-certification program. It adapts observed recurrent writing problems: a paper-level economic promise, the relationship of near-neighbor research, role boundaries, Hn–methods–evidence–interpretation–conclusion closure, and global terminology including text embedded in graphics. The author-provided three example papers and diagnostic report informed the proposed *rhetorical principles*, but are **not bundled**, quoted extensively, or treated as universal templates. Independent controlled A/B and transfer tests remain to be performed. See `VALIDATION_PLAN.md`.

## v2.4.0-rc2 refinement

The Methods guide separates manuscript/replication/audit layers, improves display-equation selection, distinguishes exact/analogous/framework support, and uses conditional accounting and non-carbon econometric examples. No additional dependency, validator or permanent quality gate. The four earlier reference guides retain their scope; the Introduction, Results and economic-argument guide files are unchanged.
