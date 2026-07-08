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

## Fixed: reference-doc was missing styles Pandoc needs

`custom_reference_doc2/3/4.docx` were missing two Word paragraph styles that Pandoc applies automatically, so the rendered `.docx` fell back to Word's generic defaults instead of the template's formatting in those spots — the source of most manual touch-up after `quarto render`:

- **`Bibliography`** — applied to every reference-list entry (from `::: {#refs} :::` in `references.qmd`).
- **`First Paragraph`** — applied to the first paragraph right after *every* heading in the book.

Fixed directly in the `.docx` XML (`word/styles.xml`) by adding both styles, `basedOn` the existing body-text style (`Textoindependiente`/Body Text) so they inherit its font/color/justification: `Bibliography` adds a 0.5" hanging indent + left alignment (APA reference-list format), `First Paragraph` just zeroes `spacing before`. Verified end-to-end by installing Quarto CLI locally and running a real `quarto render`: the merged output docx now defines both styles and no `w:pStyle`/`w:rStyle` referenced anywhere in the rendered document is left undefined.

If further tweaks to these two styles are needed (e.g. different indent), edit them in Word directly (Home > Styles) rather than hand-editing the XML again — Word can now find them by name.

## Notes

- `book.lang` is `es` but chapter headings/content are currently in English — check with the user which language a given edit should be in rather than assuming.
- All prose in the chapter files is Lorem-Ipsum-style placeholder text; don't treat it as real content to preserve when editing structure.
- `.Rproj.user/` (RStudio's local state cache) is currently tracked in git and changes on every RStudio session; it's noise in diffs and not project content.
- Pandoc's `docx` writer always writes section numbers (`number-sections: true`) as literal text prepended to the heading, not as Word-native multilevel-list numbering — if someone reorders sections by hand in Word afterward, the numbers won't auto-update. This is a Pandoc limitation, not a template bug.
- Quarto isn't installed system-wide in every environment; the portable Linux tarball (`quarto-cli` GitHub releases, `*-linux-amd64.tar.gz`) needs no root and is enough to run `quarto render`/`quarto preview` for verification.
