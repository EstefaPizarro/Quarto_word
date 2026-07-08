# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Quarto **book** project (`Reporte_Quarto/`) that renders to a single Word (`.docx`) deliverable — a template for INE (Instituto Nacional de Estadísticas) working papers/reports. There is no application code; the "build" is a document render.

## Commands

Run from `Reporte_Quarto/` (the Quarto project root, defined by `_quarto.yml`):

```bash
quarto render        # renders the whole book to Reporte_Quarto/_book/Title.docx
quarto preview        # live preview while editing
```

There is no per-chapter render — Quarto book projects always render the full `chapters:`/`appendices:` list defined in `_quarto.yml` in one pass. To check a single chapter's prose without a full render, just edit the `.qmd` file directly (it's plain Pandoc Markdown).

## Architecture

- `Reporte_Quarto/_quarto.yml` — the book's single source of truth: chapter order (`book.chapters`), appendices, bibliography/CSL, and output format. Adding/removing/reordering a chapter means editing the `chapters:`/`appendices:` list here, not just adding a file to `Contenido_Reporte/`.
- `Reporte_Quarto/index.qmd` — front matter chapters (Acknowledgements, Abstract, Nota metodológica, Abreviations), all marked `{.unnumbered .unlisted}`.
- `Reporte_Quarto/Contenido_Reporte/*.qmd` — numbered body chapters, one file per section (`1_Introduccion.qmd` … `5_Conclusion.qmd`, `Appendix.qmd`). Filenames are prefixed with their intended order, but actual render order comes from `_quarto.yml`.
- `Reporte_Quarto/Referencias/` — bibliography and Word styling:
  - `references.bib` / `apa.csl` — citation data (cite with `@key`, e.g. `@camara2023`) and the APA citation style.
  - `references.qmd` — renders the bibliography via a `::: {#refs} :::` div, wrapped in raw-LaTeX `\begingroup\raggedright` (has no effect on the `docx` output format actually configured — leftover from a LaTeX/PDF variant).
  - `custom_reference_doc2/3/4.docx` — Word style templates; only `custom_reference_doc2.docx` is wired up as `reference-doc` in `_quarto.yml`. To restyle the output (fonts, heading styles, margins), edit the styles inside that `.docx` in Word and re-render — don't hand-edit generated output.
- `Reporte_Quarto/_book/` and `Reporte_Quarto/.quarto/` — Quarto's render output and cache. Treat as build artifacts, not source; regenerate rather than hand-edit.

## Git

No hagas commits ni push por tu cuenta en este repo. Cuando haya cambios listos, entrega los comandos para que el usuario los ejecute él mismo, por ejemplo:

```bash
git add <archivos>
git commit -m "mensaje del commit"
git push
```

## Known issue: reference-doc needs manual fixing after every render

`custom_reference_doc2/3/4.docx` (all three) are missing two Word paragraph styles that Pandoc applies automatically, so the rendered `.docx` doesn't inherit the template's formatting in those two spots — the source of most manual touch-up after `quarto render`:

- **`Bibliography`** — applied to every reference-list entry (from `::: {#refs} :::` in `references.qmd`).
- **`First Paragraph`** — applied to the first paragraph right after *every* heading in the book.

Since these style names aren't defined in the template, Word falls back to its own generic defaults instead of the document's fonts/spacing. Confirmed via `word/styles.xml` inside each `.docx` vs. the styles actually referenced in a rendered `_book/Title.docx`.

**Fix (do this in Word, not by hand-editing XML):** open each reference-doc, Home > Styles > New Style, create styles named exactly `Bibliography` and `First Paragraph` (English names — Pandoc matches on the internal `w:name`, regardless of Word's UI language), based on the existing body-text style (`Textoindependiente`/Body Text). Give `Bibliography` a hanging indent (APA-style reference list); give `First Paragraph` no space-before/first-line indent. Save and re-render.

## Notes

- `book.lang` is `es` but chapter headings/content are currently in English — check with the user which language a given edit should be in rather than assuming.
- All prose in the chapter files is Lorem-Ipsum-style placeholder text; don't treat it as real content to preserve when editing structure.
- `.Rproj.user/` (RStudio's local state cache) is currently tracked in git and changes on every RStudio session; it's noise in diffs and not project content.
- `Reporte_Quarto/Contenido_Reporte/Appendix.qmd` has a typo: `## Classes definition## ` (stray trailing `##`).
- Pandoc's `docx` writer always writes section numbers (`number-sections: true`) as literal text prepended to the heading, not as Word-native multilevel-list numbering — if someone reorders sections by hand in Word afterward, the numbers won't auto-update. This is a Pandoc limitation, not a template bug.
