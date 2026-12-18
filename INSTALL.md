# Install Social Science Writing Gate 3.0.0

Choose one active location. Use the project directory .agents/skills/social-science-writing-gate or your personal skills directory. For Codex that is usually ~/.codex/skills/social-science-writing-gate.

1. Inspect any existing installation, including the target of a symbolic link. Back up the complete directory outside the active search path and compare local edits.
2. Download this revision from GitHub into a staging directory. Use the full commit ID for a reproducible installation. The GitHub source ZIP has a generated outer folder.
3. Copy the skill files into a directory named social-science-writing-gate. Place SKILL.md directly inside it and retain references/ next to it. Avoid nested folders, duplicate active copies or deleting other skills.
4. Read the version in SKILL.md and confirm that references/ contains seven Markdown guides, including claim-evidence-alignment.md. If available, run the local skill-creator quick_validate.py against the directory.
5. Start a new session and ask the assistant to identify the active file and version. Test a short excerpt with non-sensitive example data.

For a rollback restore the verified backup after preserving newer changes. The [validation plan](VALIDATION_PLAN.md) describes historical research trials. It is not an installation prerequisite. The actual [dependencies](REFERENCES_AND_SKILLS.md) and independent review services must be checked separately.
