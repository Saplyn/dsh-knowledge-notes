# Extracting and recognizing handwritten annotations from PDFs

> Last verified: 2026-12-30 · Applies to: poppler-utils, Python 3.14; tested on blue filled vector annotations from one writer · Status: verified
> Sources: [PyMuPDF vector graphics](https://pymupdf.readthedocs.io/en/latest/classes/page/drawings.html), [PyMuPDF annotations](https://pymupdf.readthedocs.io/en/latest/classes/page/annotations.html), [pdftocairo man page](https://manpages.debian.org/bookworm/poppler-utils/pdftocairo.1.en.html), [Poppler](https://poppler.freedesktop.org/)

This note is about marks that are **vector ink**, not text and not necessarily PDF annotations. A PDF text extractor or OCR pass over the page text will miss them. The task is to recover one glyph per question in the correct question order, then classify it as a small known alphabet (for example A–E).

## 1. Extract the candidate paths

Convert the page to SVG with poppler and parse the filled paths:

```bash
pdftocairo -f 7 -l 7 -svg source.pdf page7
```

Select paths by:

- **Fill color.** Handwritten marks are often a saturated blue or red. Compare the `fill` color numerically; do not match a single exact string.
- **Vertical range.** Keep paths whose center is near the question block, then reject page headers, footers, and navigation UI.
- **Horizontal range.** An answer is usually in the left margin, but writers also put it immediately before the question number, inside the question area, or beside a shared-option group. Widen the capture enough to include inline answers, then filter the extra marks.

Alternatives worth testing: `Page.get_drawings()` and `Page.get_svg_image()` in PyMuPDF; `Page.annots()` if the marks are actual Ink annotations rather than page-content paths. The important distinction is whether the mark is page content, an annotation, or raster pixels.

## 2. Group strokes into one glyph per question

A handwritten letter can consist of several paths: an `A` can be a slash plus a loop, `D` can be a stem plus a bowl, and `E` can be a main stroke plus two bars. A single letter can also be drawn very tall and touch the next line.

Do not assign each path to the nearest question by mean `y`. In the tested documents, a tall `A` touched the following `B`; mean-y assignment split the A and merged strokes from different questions. A robust order-based method is:

1. Sort paths by `y`.
2. Merge paths whose bounding boxes overlap substantially; these are strokes of one glyph.
3. For `N` questions, compute consecutive `y` gaps and choose the `N-1` largest gaps as separators. This preserves the original order and treats each gap as a boundary only when there is evidence for it.

```python
# paths sorted by cy, N questions
gaps = [paths[i + 1]["cy"] - paths[i]["cy"] for i in range(len(paths) - 1)]
separators = set(sorted(range(len(gaps)), key=lambda i: gaps[i])[-(N - 1):]) if N > 1 else set()
```

Use the bounding-box overlap to avoid splitting a multi-stroke letter, but do not require complete overlap: `D`'s stem and bowl may be close but not overlapping. Check the result by counting groups and viewing rendered samples. A group count other than `N` or a glyph with a suspicious aspect ratio is a signal to inspect the page.

Stray strokes are common. Split a group into components by `x` proximity and drop components that are tiny or thin and far from the main glyph. Do **not** drop a legitimate vertical stem that is near the glyph (a `D` or `A`); use the x-gap and stroke size, not “thinness” alone.

## 3. Recognize the letters

Two strategies worked at different scales:

### Per-file clusters with manual medoids

Extract features (for example HOG), cluster all glyphs from one file, and choose the cluster medoids as examples. Then label the medoids by eye.

- Do **not** force exactly five clusters to mean A, B, C, D, E. A writer can have multiple shapes for one letter, and a cluster can mix two letters (B and D were a common confusion).
- Use extra clusters for style variants. Merge clusters you label with the same letter.
- A per-file catalog is strong for a single writer or a consistent style; a global model may need a larger, multi-writer catalog.

### Bitmap nearest-medoid

For a consistent style, direct pixel templates were more reliable than feature centroids:

1. Crop the ink bounding box.
2. Preserve aspect ratio and resize into a small square (for example 32×32) with a margin.
3. Apply a small Gaussian blur (about 1 px at that size) to reduce stroke-width sensitivity.
4. Center the glyph; compare squared pixel distance to a bank of labeled medoids.

Run several variants (24/32/48 px, blur 1/2, bbox/mass centering) and use the number of agreeing variants as a confidence signal. In one run, 8 variants were unanimous on most glyphs; disagreements concentrated on genuinely ambiguous letters.

## 4. Confidence and human review

A useful confidence signal is **agreement between independent variants** and **margin to the nearest medoid of a different letter**. Low agreement, a tiny margin, or a large distance to the assigned medoid should send the item to review.

Build a review sheet with:

- the final question number (not just an internal source index),
- the source file/original question for traceability,
- the glyph image at a readable size,
- the automatic letter and the agreement count.

Ask the reviewer to read **only the colored handwritten letter**, not to infer from subject knowledge. Record manual overrides in a separate file, keep the automatic prediction for audit, and regenerate the final document by applying the overrides. If an item remains unreadable, keep an explicit “unconfirmed” label; do not silently choose a letter.

## 5. Validate with known samples and duplicates

- Keep a small set of labeled examples across the alphabet and check every recognition pipeline change against them.
- If the same question appears in two source files, compare the two recognized letters. The answer sequences should agree. A disagreement is a signal to inspect both glyphs and the extraction, not to overwrite one with a medical or domain guess.
- Count glyphs, questions, and groups. Confirm every question has one answer or an explicit unconfirmed marker.

## Pitfalls

- A text extractor/OCR text layer does not contain handwritten vector marks.
- Header/navigation UI in the same color as the answers; filter by page region.
- Inline answers and handwritten notes inside the content area; prefer the left-margin component when both exist, and do not treat every blue mark as an answer.
- A tall letter can cross the next line; use order and gaps, not nearest y.
- HOG clusters can mix similar letters and duplicate shapes; label cluster medoids rather than assuming five pure clusters.
- A generic pretrained character model (for example an EMNIST CNN) may perform poorly on large, thin, stylized handwriting. In the tested run it was much worse than a style-specific medoid bank; measure before using it as a vote.
- Low confidence is not the same as low accuracy. Review the low-confidence set and keep a human-readable audit trail.
