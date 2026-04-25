# Decision Log

> **Bottom line:** Append-only register of decisions captured across all sources. One source of truth for what's been decided, by whom, and what it overrules.

**Why this matters:** Decisions reverse. Topics span sources. Without a register, the team relitigates. This file is the contract.

**Conventions** — see [CLAUDE.md](../CLAUDE.md) §6.
- Append only. Never delete a row; supersede with a new row that links back.
- `Reverses` column: `—` if novel, otherwise `#N` linking the row this overrules.
- Decisions reversed within 7 days are flagged in the next folder pulse.

---

## Register

| # | Date | Decision | Owner | Source | Reverses |
|---|------|----------|-------|--------|----------|
| _(empty — populated on ingest)_ | | | | | |
