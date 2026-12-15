---
name: okay-context
description: Run a work session in an okay-project with its two-layer context - read the compact canonical context, keep a raw per-session chat log, and rewrite the context as the session's end result. Use when a project has .okay-project/context.md, when logging a session, or when asked what the project's current state is.
---

# okay-context

An okay-project keeps context in two layers:

| layer | where | nature |
|-------|-------|--------|
| raw session log | `.okay-project/chats/<session>.md` | one per session, append-only, unfiltered |
| canonical context | `.okay-project/context.md` | exactly one, compact, always the latest correct state |

The chat log records **what happened**. The context records **what is true now**.
Never mix them: the context is rewritten, the chat is appended.

## Start of a session

In a project wired with `okay install`, the Claude Code SessionStart hook does
this for you: it records the session, opens its chat log (the id is printed,
`cc-<8 hex>`) and prints the context, sprint, claims and fact store. The Stop
hook imports edited markdown and asks you once to rewrite the context when the
session changed the history but not the context.

Without the hooks:

```bash
okay context            # the compact current state: read this first
okay status             # live state: repos, worktrees, docs, tasks
okay sprint             # what is being worked on
okay log --limit 30     # recent history, if you need more
okay chat new --id <session-id> --title "<what this session is>"
```

Use a stable session id (the harness session id, or a date and slug). One chat
document per session.

## During the session

Append to your own chat log as you go - commands run, files read, dead ends,
decisions:

```bash
okay chat append <session-id> "read SPEC.md; the fold is strict"
okay chat append <session-id> "tried a snapshot cache; rejected for now: no event type yet"
```

The log is raw: it may be long, repetitive or wrong. That is fine. It is the
evidence behind the context, not the context.

Record stable decisions in the project history too:

```bash
okay note "documents are views; the body lives in the journal" --tag design
```

## End of the session

The end result is **a new context**, not a chat entry. Rewrite the context so
it describes the project as it now is:

```bash
# write the new compact state (from a file is easiest for anything long)
okay context set --file /tmp/context.md

# or inline
okay context set "Current state: ..."
```

Rules for the context:

- Present tense, no narrative: what the project is, decisions that still hold,
  current state, open questions.
- Keep it about a page. Move detail into specs and link them by id.
- Delete what is no longer true. Do not append corrections - rewrite.
- Every statement must be true at the end of the session.
- Never paste the chat log into it; compress it.

## Check and inspect

```bash
okay context                 # current context
okay context history         # every version, with +/- line counts
okay context diff            # what changed in the last update
okay context diff --from 12 --to 30
okay context show --at 12    # the context as it was at event 12
okay chat list               # all session logs
okay chat show <session-id>  # one log
okay doc sync --check        # are the files on disk in sync with history?
```

Every previous context is kept as a full body in the journal, so a diff is
computed, never lost: nothing is pruned.

## Rules

- Only write through the `okay` CLI; the journal is the source of truth.
- One context per project. If one already exists, update it - do not create a
  second.
- A chat log is per session and append-only. Do not edit old entries; if you
  must correct one, append the correction.
- If the context and the chat disagree, the context wins for "what is true",
  the chat wins for "what happened".
- If `okay` is not installed, read the files read-only and do not write.
