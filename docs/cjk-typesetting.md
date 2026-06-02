# CJK / Traditional-Chinese typesetting recipe

typst's built-in Chinese support is still maturing, and `pandoc -t typst`
produces a style-less document. Getting clean Traditional-Chinese output takes a
handful of fixes that this tool applies automatically (in
[`lib/inject_style.py`](../lib/inject_style.py) and the
[`presets/`](../presets/)). This page documents each one so you can reuse them
in your own typst projects.

## 1. Fonts — a cross-platform CJK stack

typst falls back through a font list left-to-right. Latin first (for nice
English), then CJK fonts covering macOS / Linux / Windows:

```typst
#set text(
  font: ("Helvetica Neue", "PingFang TC", "Noto Sans CJK TC",
         "Source Han Sans TC", "Microsoft JhengHei", "Apple Color Emoji"),
  lang: "zh", region: "tw",
)
```

- `region: "tw"` matters beyond glyph choice — it localizes typst's auto-generated
  outline title to Traditional **「目錄」** instead of Simplified **「目录」**.
- `Apple Color Emoji` at the end keeps 🔴🟠🟢 in colour instead of black-and-white.

## 2. `lang: "zh"` enables CJK line-breaking — but does NOT remove stray spaces

This is the subtle one. `lang: "zh"` lets typst break lines *between* CJK
characters (Chinese has no spaces between words). What it does **not** do is
remove spaces that already exist in the source.

When a Markdown CJK paragraph is hard-wrapped:

```markdown
這是一段測試文字看看中文在硬換行
之後會不會產生多餘的空格。
```

pandoc turns the line break into a literal space, and pandoc's default
`--wrap=auto` *also* re-wraps long lines mid-paragraph. typst then renders that
space verbatim → `硬換行 之後` with a visible gap. **`lang: "zh"` will not clean
it up.**

The fix is a regex pass over the generated `.typ`, removing whitespace (spaces
*and* single newlines) **between two CJK characters**, while leaving
CJK–Latin spacing and paragraph breaks (`\n\n`) intact:

```python
CJK = r"一-鿿㐀-䶿　-〿＀-￯"
s = re.sub(rf"(?<=[{CJK}])[ \t]*\n[ \t]*(?=[{CJK}])", "", s)
s = re.sub(rf"(?<=[{CJK}])[ \t]+(?=[{CJK}])", "", s)
```

This is safe because typst syntax (show-rules, function calls) is ASCII — a
CJK-space-CJK run only occurs in body text.

## 3. Tables — pandoc centres them and CJK cells overflow

Two table fixes:

- pandoc wraps every table in `align(center)[#table(...)]`, leaving narrow tables
  floating in the middle of the page. We rewrite it to `align(left)[`.
- Cell content defaults can look off; we pin `#show table.cell: set align(left + top)`
  and give the header row a fill. CJK text in cells wraps correctly **only because
  of `lang: "zh"`** (fix #2) — without it, long Chinese cells overflow.

## 4. Bookmark depth bound to `--toc-depth`

typst bookmarks every heading by default. To keep the side panel to two levels
(e.g. section + sub-section) we mark deeper headings `outlined: false`:

```typst
#show heading.where(level: 3): set heading(outlined: false)
```

generated dynamically for every level beyond `--toc-depth`.

## 5. Heading styling lives in the presets

Each [`presets/*.typ`](../presets/) is just `#show heading.where(level: N)` rules
— a coloured block, a rule line, a left bar. Edit them directly; they're plain
typst, what-you-see-is-what-you-get. No build-script changes needed.

---

### Summary

| Problem | Fix |
|---|---|
| Chinese glyphs missing / Simplified TOC title | font stack + `region: "tw"` |
| CJK cells / lines won't wrap | `lang: "zh"` |
| Stray spaces in hard-wrapped CJK paragraphs | regex strip between CJK chars (#2) |
| Tables floating centre | `align(center)` → `align(left)` |
| Too many bookmark levels | `outlined: false` beyond toc-depth |
| Black-and-white emoji | append `Apple Color Emoji` to font list |
