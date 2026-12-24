# Start installing

Steps for Claude Code running **locally on the user's PC**. The user reads Hindi, so reply in simple Hindi.

If this session is running in the cloud, stop and ask the user to start a **Local** session: skills installed in a cloud session do not reach the PC.

## Install

Target: the personal skills folder, `~/.claude/skills` (Windows: `%USERPROFILE%\.claude\skills`). Create it if missing.

Clone these repositories into a temporary folder (if Git is missing, download their ZIP files from GitHub). Copy each skill's whole folder, the one that holds `SKILL.md`, straight into the target.

| Source | Copy |
|---|---|
| https://github.com/PxPixaro/claude | all 8 folders in `creator-skills/skills` |
| https://github.com/anthropics/skills | `skills/skill-creator` |
| https://github.com/remotion-dev/skills | every skill folder in `skills` |

If a skill with the same name is already there, leave it alone and report it. Do not overwrite.

## Check

1. Confirm that each `~/.claude/skills/<name>/SKILL.md` exists: humanizer, copywriting, social, content-strategy, marketing-psychology, canvas-design, theme-factory, frontend-design, skill-creator, and the Remotion skills.
2. Delete only the temporary clones you made.
3. Tell the user what was installed, what was skipped and what failed, and ask them to open a new session.
