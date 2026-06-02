---
name: typst-md-pdf
description: "Merge one or more Markdown files into a polished, selection-friendly PDF via pandoc + typst, with built-in Traditional Chinese / CJK support, 3 presets (report / handoff / textbook), in-document TOC AND clickable PDF outline (sidebar bookmarks). Use when the user wants: markdown to pdf, merge md files, export notes to pdf, pdf with bookmarks, CJK / Chinese pdf, 合併 md 成 pdf, md 轉 pdf, 把筆記做成 pdf."
---

# typst-md-pdf (Claude Code skill)

Drives the `typst-md-pdf` CLI (in the repository root, one level up from this
file) to convert Markdown to a polished PDF. Engine is **pandoc → typst**, which
gives clean text selection (unlike headless-Chrome tools) and native, exact PDF
bookmarks. Traditional Chinese / CJK works out of the box.

The CLI lives at `<this-skill-dir>/../typst-md-pdf`.

## When to use

- One or more `.md` files → a single PDF for sharing / printing
- Needs correct Chinese rendering **and** selectable text
- Needs a clickable TOC + side-panel bookmarks

Not for: HTML slide decks, LaTeX journal templates, or PDF surgery (split/merge
existing PDFs).

## Workflow

### Step 1 — gather inputs (ask if missing)

1. **Input** — `--files "a.md b.md"` (explicit) or `--dir <path>` (a folder)
2. **Title** — cover title + filename (CJK ok)
3. **Style** — `report` (default, navy academic) / `handoff` (compact B/W) / `textbook` (large study notes)
4. **Output** — optional, defaults to `<dir>/<title>.pdf`
5. **Order** (only for `--dir`) — `readme` (default) / `alpha` / `manual`

Don't silently pick defaults — state the plan (input, style, title, output) and
confirm before running.

### Step 2 — validate

- `.md` files exist and are readable
- `pandoc` and `typst` are installed (`brew install pandoc typst` if not — ask first)

### Step 3 — build

```bash
"<skill-dir>/../typst-md-pdf" \
  --files "<files>" \
  --title "<title>" \
  --style "<report|handoff|textbook>" \
  [--dir <path>] [--order <readme|alpha|manual>] \
  [--toc-depth N] [--output <path>]
```

### Step 4 — verify

The CLI prints `pages:` and `outline: N entries`. Confirm pages look reasonable
and **outline > 0** (unless `--toc-depth 0`). Report the path as a clickable link.

## Presets

| Preset | Look | Good for |
|---|---|---|
| `report` | navy headings, striped tables, 10.5pt | reports, analyses |
| `handoff` | black & white, compact, 10pt | meeting notes, handoffs |
| `textbook` | cream background, double-rule H1, 12pt | study notes, lecture handouts |

Style lives in `presets/*.typ` (plain typst show-rules). Edit colours/sizes there.

## Notes

- CJK handling (font stack, `lang:zh` line-breaking, hard-wrap space cleanup) is
  automatic — see `docs/cjk-typesetting.md`.
- Bookmarks come from headings; `--toc-depth` bounds both the in-document TOC and
  the sidebar depth.
- Intermediate `_merged.md` / `_merged.typ` are left next to the input for debug.
