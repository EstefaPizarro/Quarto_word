# Quarto_word

Plantilla para escribir informes/documentos de trabajo en **Quarto**, con salida a un único archivo **Word (`.docx`)** ya formateado según el estilo institucional.

## ¿Para qué sirve?

En vez de escribir directamente en Word, escribes el contenido en archivos de texto plano (`.qmd`, Markdown) y Quarto arma el documento completo: título, autor, capítulos, numeración de secciones y bibliografía, aplicando automáticamente los estilos de una plantilla Word (`reference-doc`). Ventajas frente a escribir en Word directamente:

- El texto queda en archivos livianos y versionables con git (se puede ver quién cambió qué línea).
- Las citas y la bibliografía se generan solas a partir de un archivo `.bib`, en formato APA, sin copiar/pegar referencias a mano.
- Cambiar el estilo visual (fuente, tamaño de títulos, márgenes) es editar un solo archivo Word plantilla, y se aplica a todo el documento.

## Requisitos

- [Quarto CLI](https://quarto.org/docs/get-started/) instalado (no requiere R para este proyecto, ya que no hay código ejecutable en los `.qmd`).
- Opcional: RStudio, si prefieres usar el botón **Render/Build** en vez de la terminal (abre `Quarto_word.Rproj`).

## Cómo generar el documento

Desde la carpeta `Reporte_Quarto/`:

```bash
quarto render
```

Esto genera `Reporte_Quarto/_book/Title.docx` con todo el libro ya armado. Para ir viendo cambios mientras escribes:

```bash
quarto preview
```

## Cómo editar el contenido

| Qué quiero hacer | Dónde |
|---|---|
| Cambiar título, autor, fecha | `Reporte_Quarto/_quarto.yml` (bloque `book:`) |
| Escribir/editar un capítulo | `Reporte_Quarto/Contenido_Reporte/*.qmd` (cada archivo es un capítulo) |
| Agregar/quitar/reordenar capítulos | Lista `book.chapters` en `_quarto.yml` — agregar el archivo ahí no alcanza si no está en esta lista |
| Agregar una referencia bibliográfica | `Reporte_Quarto/Referencias/references.bib` (formato BibTeX), y citarla en el texto con `@clave` |
| Cambiar el estilo visual del Word (fuentes, márgenes, sangrías) | Editar los estilos de `Reporte_Quarto/Referencias/custom_reference_doc2.docx` en Word |

## Estructura del proyecto

```
Reporte_Quarto/
├── _quarto.yml                  # configuración del libro: capítulos, autor, formato de salida
├── index.qmd                    # portada / agradecimientos / abstract / nota metodológica
├── Contenido_Reporte/
│   ├── 1_Introduccion.qmd
│   ├── 2_Metodologia.qmd
│   ├── 3_Resultados.qmd
│   ├── 4_Discusion.qmd
│   ├── 5_Conclusion.qmd
│   └── Appendix.qmd
├── Referencias/
│   ├── references.bib           # base de datos de citas
│   ├── apa.csl                  # formato de citación (APA)
│   └── custom_reference_doc2.docx  # plantilla Word: define fuentes, títulos, bibliografía, etc.
└── _book/                       # carpeta de salida (se regenera con cada render, no editar a mano)
```

## Citar una referencia

1. Agregar la entrada en `Referencias/references.bib`, por ejemplo:
   ```bibtex
   @article{camara2023, title = {...}, author = {...}, year = {2023}, ...}
   ```
2. Citarla en cualquier capítulo con `@camara2023`.
3. Al renderizar, aparece automáticamente en el capítulo de Referencias con formato APA.
