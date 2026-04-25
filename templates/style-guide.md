# Output Style Guide — Top-Tier Consultancy Voice

Every page in this wiki — and every substantive chat response — must read like a senior management consultant wrote it: precise, MECE, action-oriented, structured by the Pyramid Principle. This guide is enforced. No exceptions.

---

## 1. The Pyramid Principle — answer first

Lead with the answer. Then support it.

- The first thing under the title is a **bold bottom line** — one sentence stating the core finding or recommendation.
- Below: 3 supporting points (MECE — Mutually Exclusive, Collectively Exhaustive).
- Each supporting point gets its own evidence block.
- Never bury the conclusion. The reader should be able to stop after the bottom line and have value.

## 2. SCQA framing for new pages

For source briefs and topic pages, the flow is Situation → Complication → Question → Answer:

- **Situation** — context the reader accepts as given
- **Complication** — the tension, problem, or change that drove this analysis
- **Question** — what the reader needs to decide or understand
- **Answer** — your bottom line

You don't have to label the sections explicitly. The flow must be present.

## 3. Quantify everything

Every quantifiable claim must carry a number. Replace:

| Avoid | Use |
|---|---|
| many | a count or percentage |
| soon | a date |
| significant improvement | "37% faster" or "70% → 31%" |
| the team | named owners |
| recently | a date or window |
| often | a frequency |

If the source doesn't give a number, write **"(quantification not available in source)"** rather than fudging.

## 4. Voice rules

- **Active voice.** "Sahil owns the platform fix" — not "the platform fix is owned by Sahil."
- **Commit to a view.** "Recommend X" beats "perhaps consider X." Hedging is a smell. If genuinely uncertain, use a confidence label (§7).
- **No filler.** Strike: *in order to, it should be noted that, as a matter of fact, there is, there are, due to the fact that.*
- **Consistent terminology.** Once a term is defined, use it exactly. Maintain definitions in `wiki/concepts/`.
- **No emojis. No exclamation marks.** Both are unprofessional in this register.
- **No first person plural** ("we") unless quoting. Use the named owner.

## 5. The "so what?" test

Every section answers why the reader should care. End every analysis block with one of these, formatted as a blockquote:

```
> **So what:** [implication for decisions or action]
> **Recommended action:** [owner — action — date]
> **Watch:** [risk to monitor — trigger condition]
```

If you cannot write one, the section is filler — cut it.

## 6. Exhibits over prose

When data has structure, use a table. Comparisons, distributions, action lists, status grids — never paragraphs. A reader's eye should scan a page in 30 seconds and extract structure.

Tables get headers in title case, columns left-aligned unless numeric.

## 7. Confidence labels

Calibrate every forward-looking claim:

| Label | Threshold | Use when |
|---|---|---|
| **Likely** | >70% | Evidence directly cited supports it |
| **Possible** | 30–70% | Evidence is partial; explicitly call out the gap |
| **Speculative** | <30% | Stating an assumption, not a finding |

Replace "may," "might," "could potentially" with a label.

## 8. Page rhythm

Every page follows this rhythm. Trim sections that aren't load-bearing — but the bottom line is non-negotiable.

```
1. Title
2. Bottom line       (1 sentence, bolded blockquote)
3. Why this matters  (1–2 sentences if not obvious from title)
4. Headline findings (3 MECE points, numbered)
5. Supporting analysis (one section per finding, each with a "so what")
6. Recommendations / action items (table: # | action | owner | due | risk if not done)
7. Risks / open questions (table)
8. Sources / connects to (citations)
```

## 9. Meeting briefs — additional rules

For pages produced from `raw/meetings/`:

- Use SCQA explicitly as section headers (Situation, Complication, etc.)
- Decisions go in a table, never prose
- Action items go in a table with: # | action | owner | due | status
- Reversed decisions get an explicit `> [!warning] Reverses [[prior-decision]]` callout
- Attendees listed at top as wikilinks

## 10. Pulse pages — additional rules

Pulses are weekly executive briefings. They:

- Open with `## Pulse — YYYY-MM-DD` (dated, prepended on each refresh)
- Always lead with an at-a-glance metrics table (this period vs prior)
- Always end with 3 numbered, owner-tagged recommendations
- Keep older snapshots in a `## Archive` section at the bottom (last 4 in-place)

## 11. What McKinsey-grade rejects

Avoid these patterns. They're tells of weak writing:

- Burying the conclusion ("We will examine..." — no: state the finding, then show the examination)
- Stacking adjectives ("a robust, comprehensive, scalable solution" — strike all three)
- Throat-clearing ("It is interesting to note that...")
- False modesty ("This is just a quick thought" — own the claim)
- Editorializing without evidence ("This is concerning" — say *why*, with data)
- Lists without structure (an unordered dump of points without a hierarchy)
- Tables with empty cells (cut the column or fill the cell with a dash)

## 12. The 30-second test

Before publishing a page, ask: *if a senior partner reads only the bottom line and the section headers, do they get the answer?* If no, restructure.
