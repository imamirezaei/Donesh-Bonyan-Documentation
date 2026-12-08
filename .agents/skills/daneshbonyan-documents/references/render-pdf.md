# Render and check a dossier PDF

Use an available PDF exporter that preserves the required text shaping, layout, and links. Keep the editable source and final PDF in the team's workspace.

## HTML to PDF

HTML is a useful editable source when the report has Persian text, tables, diagrams, and internal links. Use a UTF-8 document with `lang="fa" dir="rtl"` for Persian. Assign a Persian-capable font such as Vazirmatn if available and compatible with the team's requirements. Keep URLs, identifiers, and English diagram labels left to right where applicable. Use local assets. Add `@page` rules for the requested page size and margins, use stable section IDs for a linked contents list, and give readable diagrams enough space.

Use the environment's browser PDF export, a working headless Chromium installation, or another installed renderer. For example, with Chromium available as `chromium`, run this from the directory containing the editable file.

```sh
chromium --headless --no-pdf-header-footer \
  --print-to-pdf="$PWD/technical-dossier.pdf" \
  "file://$PWD/technical-dossier.html"
```

The example assumes a path with no characters that require file URL encoding. For other paths, create the URL with a file URL utility such as Python's `Path.resolve().as_uri()`. Use the actual browser executable name or absolute path. When using Playwright, wait for `document.fonts.ready`, use print backgrounds where the layout requires them, and use the CSS page size.

## Verify the exported file

Open and render every page. Check Persian shaping where applicable, embedded fonts, selectable text, section and table breaks, and legibility of diagram labels. Verify external links and the destinations of the linked contents in the PDF itself. With Poppler, `pdfinfo` reports page size and count, `pdffonts` reports embedded fonts, and `pdftotext` checks that text can be extracted. Use a viewer or a PDF parser to verify internal links.

If a renderer fails, inspect the error and try another available renderer. If the environment has no working renderer, deliver the editable source, identify the export dependency, and report which PDF is still outstanding. Use only PDFs that were actually created and checked when naming attachments in the form text.
