# Why typst, not Chrome? (a debugging case study)

Most Markdown-to-PDF tools render via **headless Chrome** (`--print-to-pdf`):
`markdown → HTML + CSS → Chrome → PDF`. It's convenient — you style with CSS.
But Chrome-printed PDFs have a text-selection defect that is especially painful
for long-form documents. This is the investigation that led this tool to typst.

## The symptom

Open a Chrome-printed PDF in **Preview** or **PDF Expert**, try to select one
line of a paragraph — the selection box is much taller than the text and jumps
across several lines, highlighting a whole block. You cannot cleanly select a
single line. (Reported across readers, not reader-specific.)

## What did *not* fix it

We chased the obvious suspects first. None worked:

| Hypothesis | Test | Result |
|---|---|---|
| CSS `line-height` too large | dropped 1.7 → 1.0 | ❌ still jumps, even at 1.0 |
| Tagged-PDF structure tree confuses the reader | stripped `/StructTreeRoot` + `/MarkInfo` from the catalog | ❌ still jumps in PDF Expert |
| Text lines overlap in the PDF | measured every line's bounding box with PyMuPDF | bbox heights/gaps were **normal, no overlap** |
| Content-stream draw order is scrambled | `pdftotext -raw` (raw draw order) | order was **correct, top-to-bottom** |

So: the layout is fine, the draw order is fine, the tag tree isn't the cause.
The selection box metadata Chrome writes into the PDF is simply broken, and you
can't fix it from the HTML/CSS layer.

## The fix: change the engine

`pandoc -t typst` + `typst compile`. typst is a typesetting system (think a
modern LaTeX), so it emits **proper per-line text runs**. Selection just works —
verified in both Preview and PDF Expert.

Bonus wins from the switch:

- **Exact bookmarks for free.** Chrome doesn't generate a PDF `/Outlines` tree at
  all, so Chrome-based tools post-process with PyMuPDF — scanning page text to
  *guess* each heading's page. That heuristic breaks when heading titles repeat
  (e.g. the same sub-heading in several sections) or appear inside body text.
  typst knows each heading's real position, so bookmarks are always exact.
- **No Chrome dependency.** Two single binaries (pandoc, typst) instead of a
  whole browser.
- **~27× faster than XeLaTeX** for the same job, and no LaTeX install to babysit.

## Takeaway

If your Markdown-to-PDF tool selects text badly, it's almost certainly a
headless-Chrome artifact, and no amount of CSS tuning will fix it. Switching the
render engine to typst is the real fix — and you gain exact native bookmarks and
drop the browser dependency along the way.
