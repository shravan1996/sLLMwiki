# Personal Wiki

> **Bottom line:** A self-running, McKinsey-grade personal knowledge base. Drop files in `raw/`; an auto-ingest pipeline produces executive briefs, entity/topic pages, folder pulses, and a decision log without you asking.

Based on the pattern in [llm-wiki.md](llm-wiki.md). Operates per [CLAUDE.md](CLAUDE.md).

---

## How it works

```
   you drop a file              →  raw/<folder>/foo.docx
   open Claude Code             →  SessionStart hook runs bin/process --report
   Claude sees pending file(s)  →  ingests automatically per CLAUDE.md §3
   output                       →  refreshed pulse + headline summary
```

Every page Claude writes follows [templates/style-guide.md](templates/style-guide.md): bottom line first, MECE findings, quantified, "so what" framed, action-oriented.

---

## What's where

| Path | Purpose | Owner |
|------|---------|-------|
| [raw/](raw/) | Source documents you save | You — drop files here |
| [raw/articles/](raw/articles/) | Web articles, clippings | You |
| [raw/papers/](raw/papers/) | PDFs, reports, papers | You |
| [raw/books/](raw/books/) | Book chapters, excerpts | You |
| [raw/notes/](raw/notes/) | Your own notes, journals | You |
| [raw/meetings/](raw/meetings/) | Meeting transcripts (`.docx`/`.txt`) | You |
| [raw/assets/](raw/assets/) | Images / inline attachments | You |
| [wiki/](wiki/) | Compiled knowledge base | Claude |
| [wiki/index.md](wiki/index.md) | Catalog of every page | Claude |
| [wiki/log.md](wiki/log.md) | Chronological op log | Claude |
| [wiki/decisions.md](wiki/decisions.md) | Cross-source decision register | Claude |
| [wiki/pulses/](wiki/pulses/) | Folder-level rolling dashboards | Claude |
| [wiki/sources/](wiki/sources/) | Executive brief per source | Claude |
| [wiki/entities/](wiki/entities/), [concepts/](wiki/concepts/), [topics/](wiki/topics/) | Reference graph | Claude |
| [templates/](templates/) | Page scaffolds — McKinsey-format | Reference |
| [templates/style-guide.md](templates/style-guide.md) | Voice rules | Reference |
| [bin/process](bin/process) | Detects + extracts pending files | Script |
| [bin/ingest](bin/ingest) | Non-interactive batch ingest | Script |
| [.claude/settings.json](.claude/settings.json) | Hook config | Config |
| [CLAUDE.md](CLAUDE.md) | Operating system for Claude in this repo | Schema |

---

## Three workflows

### A. Drop and walk away — the default
1. Drop a file into the right `raw/` subfolder.
2. Open Claude Code in this directory.
3. The SessionStart hook reports pending files; Claude ingests automatically.
4. You read the refreshed pulse.

### B. Ask a question
> "What does the wiki say about X?"
> "Compare what sources A and B claim about Y."
> "Refresh the meetings pulse."

If the answer is substantive, Claude files it back as a topic page.

### C. Periodic lint
> "Lint the wiki — find contradictions, orphans, decision gaps."

Claude reports findings in McKinsey format. Auto-fixes only trivial cleanups; structural changes require your nod.

---

## Auto-ingest, explained

The auto-ingest is built on three pieces:

1. **`bin/process`** — a shell script that scans `raw/` for files without a corresponding `wiki/sources/<slug>.md`, and extracts text from `.docx` (via `textutil`), `.pdf` (via `pdftotext`), `.md`, and `.txt`.
2. **`.claude/settings.json` SessionStart hook** — runs `bin/process --report` at session start, surfacing pending files into Claude's context.
3. **CLAUDE.md §3** — tells Claude that pending files trigger immediate ingestion, with no confirmation required.

The user does nothing beyond dropping the file.

### Optional: fully unattended (cron)

For hands-off ingestion outside Claude sessions, schedule `bin/ingest` via `cron` or `launchd`:

```
# Every hour at :05
5 * * * * cd "/path/to/LLM Wiki" && ./bin/ingest >> /tmp/llm-wiki-ingest.log 2>&1
```

Requires `claude` (Claude Code CLI) on PATH.

### Optional: filesystem watch (fswatch)

```bash
brew install fswatch
fswatch -o "/path/to/LLM Wiki/raw" | xargs -n1 -I{} bash "/path/to/LLM Wiki/bin/ingest"
```

---

## Companion tools

- **Obsidian** pointed at this folder — read the wiki on one side while Claude updates on the other. The graph view shows the shape of your knowledge.
- **Obsidian Web Clipper** — convert articles to markdown directly into `raw/articles/`.
- **git** — `git init` here for version history. Every Claude edit becomes a reviewable diff.
- **[qmd](https://github.com/tobi/qmd)** — local BM25/vector search once the wiki passes ~100 pages.

---

## Customizing

[CLAUDE.md](CLAUDE.md) is the operating system. [templates/style-guide.md](templates/style-guide.md) is the voice. Edit either as your domain matures — Claude will adopt the new rules on next ingest.

The folder routing table in [CLAUDE.md](CLAUDE.md) §4 is the most common edit point: add a new `raw/<subfolder>/` and tell Claude how to handle it.
