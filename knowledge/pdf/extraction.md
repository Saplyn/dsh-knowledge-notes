# Extracting structure, text, tables, and images from PDFs

> Last verified: 2026-12-30 · Applies to: PyMuPDF 1.24.12 (MuPDF 1.24.10), poppler-utils · Status: verified
> Sources: [PyMuPDF page images](https://pymupdf.readthedocs.io/en/latest/classes/page/images.html), [PyMuPDF page text](https://pymupdf.readthedocs.io/en/latest/classes/page/text.html), [PyMuPDF TextPage](https://pymupdf.readthedocs.io/en/latest/classes/textpage.html), [PyMuPDF document conversion](https://pymupdf.readthedocs.io/en/latest/classes/document/conversion.html), [Poppler](https://poppler.freedesktop.org/)

## Pick the right layer

| Need | Use |
|---|---|
| Lines/spans and their coordinates | `page.get_text("dict")` |
| Exact image placements and bboxes | `page.get_image_info(xrefs=True)` |
| Save an image | `doc.extract_image(xref)` |
| Outline / bookmarks | `doc.get_toc()` |
| Vector drawings | `page.get_drawings()` or an SVG conversion |
| Independent text/geometry check | `pdftotext -bbox-layout`, `pdftocairo -svg` |

The text layer and the rendered page are different views. A PDF can contain a line of text, a group of vector glyphs, or an image; do not assume one extraction method sees all three.

## Text and coordinates

`page.get_text("dict")` returns blocks, lines, spans, and each span's `bbox`. A line may be split into several spans at different `x` positions (for example, a question number, a regular-weight stem, and a bold fragment). Reconstruct a visual line by grouping spans at nearly the same `y`, sorting by `x`, and joining them.

Two common traps:

- **Text order is not row order.** `page.get_text()` can return table cells or columns in an order that differs from the visual rows. For tables, group lines by `y` (round to a small tolerance), sort each row by `x`, and only then parse cells.
- **Layout text can merge columns.** `pdftotext -layout` is convenient for ordinary prose, but web-print PDFs with sidebars can merge sidebar labels into an adjacent option line. If the page has a sidebar, reconstruct lines from `get_text("dict")` spans filtered by `x` and `y`.

A question parser usually needs a small state machine rather than a single regex:

```python
Q = re.compile(r"^(\d+)\.\s*(.*)$")
OPT = re.compile(r"^([A-E])\.\s*(.*)$")
```

- A question number can be on the same line as the stem or alone on a line, with the stem on the following line at a different `x`.
- Options are identified by the letter pattern and indentation; a wrapped stem or wrapped option is a continuation of the current block, not a new option.
- A group header (for shared options) can appear before several questions and can continue across a page boundary.
- Normalize placeholders such as "missing figure" into a separate flag. If a naive parser appends the placeholder to the stem and the renderer also emits it separately, the finished PDF repeats the note.

## Images

`page.get_images(full=True)` lists images **referenced** by the page. It may include images that are not actually painted there, and it may list each image once per reference name. In one test, `get_images` returned every image in the document for each page, while `get_image_info` returned only the one or two actual placements on that page.

```python
for info in page.get_image_info(xrefs=True):
    xref = info["xref"]
    bbox = info["bbox"]
    data = doc.extract_image(xref)  # dict with bytes and extension
```

Use `get_image_info` for placement counts and for associating images with the preceding question or group. PyMuPDF's text extraction may report image objects at locations; see the TextPage docs for why the image APIs can disagree. Count both **placements** (one question can have two images) and **questions with images**; a mismatch is an early parsing bug.

## Tables

For ruled tables, `page.find_tables()` is worth a try. For borderless or text-only tables, coordinate grouping is often more reliable:

1. Extract all lines/spans with coordinates.
2. Group by `y` with a tolerance of a fraction of a point.
3. Sort each group by `x`.
4. Decide which cells are on the same row from their `y` ranges, not from text order.

This matters for table cells that the PDF writes as separate positioned blocks. It also applies to a source-index table: the range columns and the source code may be emitted as separate lines at the same `y`, so text-order matching finds zero rows even though the table is visually intact.

## Provenance mapping

When a compiled document already has final numbering, parse its index or range table and build an explicit `final_number -> source_file/source_question` map. Do not infer this mapping from array positions.

Two checks are essential:

- **Range lengths.** A row such as "final A–B = original C–D from source code X" must have equal final and original lengths. Warn on any mismatch.
- **Display order.** A file list is not necessarily in final display order. A final index can use system → type → natural file number while an input directory lists files in a different order. Sort naturally when building a display-order mapping, and verify the code-to-file table against the source paths.

If the mapping is wrong, every downstream answer or citation is wrong even if the parser itself is perfect. Make mapping errors loud.

## Validation that catches drift

Use the document's own stated totals and cross-checks:

- Sequential final numbering; expected counts by section/type; expected option counts; expected number of shared-option groups.
- Image placements and questions with images; missing-image placeholders.
- Outline (`doc.get_toc()`) page numbers compared with the first text line of those pages.
- Grep the final text for one marker per item (for example, one answer marker per question) and count them.
- If the source contains duplicates, normalize the content and check that duplicate occurrences produce the same answer or metadata. A conflict is a signal, not something to silently overwrite.

## Pitfalls

- `get_images` is not a placement list; use `get_image_info`.
- `get_text()` order is not a table row order.
- `pdftotext -layout` merges sidebars into options.
- A question stem can start on the next line, at the same `x` as an option.
- Do not trust `index -> code` mappings without a range-length check and a display-order check.
- Extract images at their native resolution; a compiled intermediate may already contain low-resolution thumbnails.
