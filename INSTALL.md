# Install and controlled pilot — v2.5.0-rc6

The local rc6 extends [claim–evidence alignment](references/claim-evidence-alignment.md) from judging support to explaining the strongest defensible economic finding. It preserves the rc5 verdicts and earlier source, contribution and comparison rules. Older release notes document the inherited package.

**Unreleased candidate.** Test in isolation first. Local use requires the author’s explicit update request and an intact rollback copy. Publication or stable promotion is a separate decision.

## Inspect and load safely

1. Keep the original `social-science-writing-gate-v2.4.0-rc2.zip` intact and record the currently installed `SKILL.md` path, version and SHA-256 hashes.
2. Extract this archive into an isolated testing directory (e.g., `skill_candidate_v2.5.0-rc6/social-science-writing-gate/`). The archive intentionally uses the same **root directory name** as prior Skills; never extract both candidates to the same parent folder.
3. Ask Codex explicitly to read `skill_candidate_v2.5.0-rc6/social-science-writing-gate/SKILL.md`. For full-paper work also read `references/manuscript-architecture-and-section-boundaries.md`. For single-section tasks, only load the relevant one-section guide. The test cannot rely on automatic discovery of an uninstalled Skill.
4. Check that the seven upstream Skills and two JMU references remain unchanged; this archive does not include/install any upstream dependency.
5. Run the controlled A/B described in `VALIDATION_PLAN.md` using a frozen historical manuscript and separate write directories, without exposing the final approved manuscript to either writer.
6. Use genuine Cursor ACP only if the existing local connection succeeds. Record actual independent session evidence and final limitations; do not claim ACP PASS otherwise.

## Expected files and rollback

Expected: `SKILL.md`, the six existing reference guides and the new claim–evidence alignment guide, `README.md`, `CHANGELOG.md`, `REFERENCES_AND_SKILLS.md`, `INSTALL.md`, `VALIDATION_PLAN.md`. For a pilot, discard only its isolated directory. For an authorized local update, verify the archived hashes before restoring the original files and retire only the files introduced by this update.

## Release policy

A/B and one non-carbon transfer test must pass factual integrity, appropriate explanatory depth, section boundaries, paper-level closure, and citation/source gates before **recommending** stable release. Do not install, open PRs, merge, publish or tag a release without the author's separate explicit approval.
