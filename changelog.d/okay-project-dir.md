## okay-project-dir — the project history in .okay/project, the global okay

`.okay-project/` moved to `.okay/project/` with `git mv` (okay 0.12 reads stored document paths relative to the
metadata directory, so the history needs no new events). Hooks and the MCP entry call the global `okay`
(`~/.local/bin/okay`) directly; the project launcher and the project copies of the okay skills are gone (the skills
are the global ones in `~/.claude/skills`).
