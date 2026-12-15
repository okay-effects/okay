## okay-project-commit — all project state in git

`.okay-project/` is committed whole (the snapshot too; only `journal.lock` and `bin/okay-local` stay ignored), and
the Claude Code hooks and okay skills under `.claude/` are tracked (`.claude/settings.json`, `.claude/skills/`; the
rest of `.claude/` stays ignored). The session hooks commit `.okay-project/` at session start and end (`okay commit`).
