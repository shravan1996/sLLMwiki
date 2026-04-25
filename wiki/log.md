# Log

Append-only chronological record of wiki operations. Newest at the bottom.

Each entry is prefixed `## [YYYY-MM-DD] <op> | <subject>` so it's grep-able:

```
grep "^## \[" wiki/log.md | tail -10
```

`<op>` ∈ `init`, `ingest`, `query`, `lint`, `refactor`.

---

## [2026-04-25] init | wiki initialized
- Created directory layout (`raw/`, `wiki/`, `templates/`).
- Wrote schema [CLAUDE.md](../CLAUDE.md) defining page conventions and operations.
- Seeded [index.md](index.md), this log, and templates for source/entity/concept/topic pages.
- Ready to ingest sources.

## [2026-04-25] refactor | added raw/meetings/
- New subfolder for meeting notes and transcripts.
- Filename convention: `YYYY-MM-DD-topic-or-attendees.md`.
- Updated [CLAUDE.md](../CLAUDE.md) and [README.md](../README.md).

## [2026-04-25] refactor | upgrade to wiki operating system
- Rewrote [CLAUDE.md](../CLAUDE.md) as a 11-section OS spec: operating principles, layout, auto-ingest protocol, folder-specific routing, pulses, decision log, conventions, ops, index format, log format, hard rules.
- Added [templates/style-guide.md](../templates/style-guide.md) — Pyramid Principle, SCQA, quantification, confidence labels, "so what" requirement.
- Added [templates/meeting.md](../templates/meeting.md) and [templates/pulse.md](../templates/pulse.md); rewrote source/entity/concept/topic templates to McKinsey format.
- Added [bin/process](../bin/process) (extraction) and [bin/ingest](../bin/ingest) (non-interactive batch).
- Added [.claude/settings.json](../.claude/settings.json) — SessionStart and UserPromptSubmit hooks running `bin/process --report`.
- Added [wiki/decisions.md](decisions.md) — append-only decision register.
- Created [wiki/pulses/](pulses/) for folder-level rolling dashboards.
- Updated [README.md](../README.md) and [index.md](index.md) for the new layout.
