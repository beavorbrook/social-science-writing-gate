# Install and controlled pilot — v2.5.0-rc4

Current rc4 delta: see Contribution scope in the Introduction guide; the rc3 table-comparison guidance is retained. Prior release notes below describe inherited material.

**Unreleased candidate.** This is an isolated, explicitly invoked Skill. It must not overwrite the published stable version or current installed Skill, and does not touch the v3.1 manuscript, existing empirical scripts, GitHub or ACP configuration.

## Inspect and load safely

1. Keep the original `social-science-writing-gate-v2.4.0-rc2.zip` intact and record the currently installed `SKILL.md` path, version and SHA-256 hashes.
2. Extract this archive into an isolated testing directory (e.g., `skill_candidate_v2.5.0-rc4/social-science-writing-gate/`). The archive intentionally uses the same **root directory name** as prior Skills; never extract both candidates to the same parent folder.
3. Ask Codex explicitly to read `skill_candidate_v2.5.0-rc4/social-science-writing-gate/SKILL.md`. For full-paper work also read `references/manuscript-architecture-and-section-boundaries.md`. For single-section tasks, only load the relevant one-section guide. The test cannot rely on automatic discovery of an uninstalled Skill.
4. Check that the seven upstream Skills and two JMU references remain unchanged; this archive does not include/install any upstream dependency.
5. Run the controlled A/B described in `VALIDATION_PLAN.md` using a frozen historical manuscript and separate write directories, without exposing the final approved manuscript to either writer.
6. Use genuine Cursor ACP only if the existing local connection succeeds. Record actual independent session evidence and final limitations; do not claim ACP PASS otherwise.

## Expected files and rollback

Expected: `SKILL.md`, five preexisting reference guides, one **new** cross-section reference guide, `README.md`, `CHANGELOG.md`, `REFERENCES_AND_SKILLS.md`, `INSTALL.md`, `VALIDATION_PLAN.md`. Rollback is simply to remove the isolated test folder. No installed Skill should have been changed.

## Release policy

A/B and one non-carbon transfer test must pass factual integrity, appropriate explanatory depth, section boundaries, paper-level closure, and citation/source gates before **recommending** stable release. Do not install, open PRs, merge, publish or tag a release without the author's separate explicit approval.
