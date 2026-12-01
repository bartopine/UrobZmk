# UrobZmk

## Agent skills

### Issue tracker

GitHub Issues on `origin`, via `gh`; new work starts there. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default labels (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: root `GLOSSARY.md` + `docs/adr/`, created lazily. See `docs/agents/domain.md`. <!-- ptrcheck:ignore -->

## Editing this file

Root stays a pointer hub plus durable, repo-wide surprises. Every fact lives in exactly one tier:

1. **this file** — cross-cutting invariants and the pointer table.
2. **scoped `CLAUDE.md`** per work unit, auto-loaded with that subtree — or
   **`.claude/rules/<topic>.md`** with `paths:` globs, auto-loaded when Claude reads a matching file.
3. **`docs/`** — deep reference read on demand, pointed to from the table. A doc nothing points
   at cannot be found.

Content rule for tiers 1–2: **WHY + surprise only.** The code is the source of truth for WHAT. No
feature descriptions, no "recently added X" narrative. When a doc disagrees with the code, the code
wins — fix the doc.
