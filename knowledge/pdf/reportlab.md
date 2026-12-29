# Long Chinese PDFs with ReportLab

> Last verified: 2026-12-30 · Applies to: reportlab 5.1.3, Python 3.14, fontTools 4.69.1 · Status: verified
> Sources: [ReportLab User Guide](https://www.reportlab.com/docs/reportlab-userguide.pdf), [Other Useful Flowables / TableOfContents](https://docs.reportlab.com/reportlab/userguide/ch9_other_useful_flowables/), [ReportLab Reference](https://www.reportlab.com/docs/reportlab-reference.pdf), [fontTools instancer](https://fonttools.readthedocs.io/en/latest/varLib/instancer.html), [Noto Sans SC](https://github.com/google/fonts/tree/main/ofl/notosanssc)

This note covers a reliable setup for long, single-column Chinese PDFs: font selection, CJK line wrapping, a generated table of contents, absolute page numbers, repeated table headers, and image placement. See [PDF extraction](extraction.md) for image/text extraction and TOC verification with PyMuPDF.

## 1. Choose a TrueType (glyf) CJK font

ReportLab's `TTFont` supports TrueType outlines. It rejects CFF/PostScript outlines with:

```text
TTFError: TTF file "...": postscript outlines are not supported
```

Verified with reportlab 5.1.3: the Debian/Google `NotoSansCJK-*.ttc` collection (CFF outlines) is rejected. A TrueType CJK font such as **Noto Sans SC** (`NotoSansSC[wght].ttf`) works.

If the font is a variable font, instantiate static weights before registering:

```python
from fontTools.ttLib import TTFont
from fontTools.varLib.instancer import instantiateVariableFont

for wght, name in ((400, "Regular"), (700, "Bold")):
    vf = TTFont("NotoSansSC[wght].ttf")
    static = instantiateVariableFont(vf, {"wght": wght})
    static.save(f"NotoSansSC-{name}.ttf")
```

Register both faces and, importantly, register the **font family** so `<b>` inside a `Paragraph` uses the CJK bold face instead of a Latin fallback:

```python
from reportlab.pdfbase import pdfmetrics
from reportlab.pdfbase.ttfonts import TTFont

pdfmetrics.registerFont(TTFont("NotoSC", "NotoSansSC-Regular.ttf"))
pdfmetrics.registerFont(TTFont("NotoSC-Bold", "NotoSansSC-Bold.ttf"))
pdfmetrics.registerFontFamily(
    "NotoSC",
    normal="NotoSC",
    bold="NotoSC-Bold",
    italic="NotoSC",
    boldItalic="NotoSC-Bold",
)
```

Set `wordWrap="CJK"` on every paragraph style that contains Chinese; without it lines break at spaces instead of between Han characters:

```python
style = ParagraphStyle("body", fontName="NotoSC", fontSize=9.2,
                       leading=12.2, wordWrap="CJK")
```

## 2. Build the document with page templates

Use `BaseDocTemplate` when you need a cover page, custom headers/footers, and TOC callbacks. A minimal shape:

```python
from reportlab.platypus import BaseDocTemplate, PageTemplate, Frame, NextPageTemplate, PageBreak

class Doc(BaseDocTemplate):
    def __init__(self, filename, **kw):
        super().__init__(filename, pagesize=A4, **kw)
        cover = Frame(0, 0, A4[0], A4[1], id="cover")
        body = Frame(48.3, 55, A4[0] - 96.6, A4[1] - 110, id="body")
        self.addPageTemplates([
            PageTemplate(id="Cover", frames=[cover], onPage=draw_cover),
            PageTemplate(id="Content", frames=[body], onPage=draw_header_footer),
        ])

story = [NextPageTemplate("Content"), PageBreak(), ...]
```

`draw_header_footer(canv, doc)` can use `canv.getPageNumber()` for the page number. Draw the cover in `onPage`; the story can start with the zero-height `NextPageTemplate` / `PageBreak` pair so page 1 is the cover and page 2 begins the body.

## 3. Table of contents with correct page numbers

Use `TableOfContents` plus `doc.multiBuild()`. `multiBuild` makes repeated passes until the page numbers and TOC agree.

```python
from reportlab.platypus.tableofcontents import TableOfContents
from reportlab.lib.styles import ParagraphStyle

toc = TableOfContents()
toc.levelStyles = [
    ParagraphStyle("TOC0", fontName="NotoSC-Bold", fontSize=10.2,
                   leading=15.5, wordWrap="CJK"),
    ParagraphStyle("TOC1", fontName="NotoSC", fontSize=9.2,
                   leading=13.5, leftIndent=18, wordWrap="CJK"),
]
toc.dotsMinLevel = 0
```

Mark headings with a `Paragraph` subclass that carries TOC metadata, and notify the document in `afterFlowable`:

```python
class Heading(Paragraph):
    def __init__(self, text, style, toc_level=None, toc_text=None, toc_key=None):
        super().__init__(text, style)
        self.toc_level = toc_level
        self.toc_text = toc_text or text
        self.toc_key = toc_key

class Doc(BaseDocTemplate):
    def afterFlowable(self, flowable):
        if getattr(flowable, "toc_level", None) is not None:
            self.notify("TOCEntry", (flowable.toc_level,
                                     flowable.toc_text,
                                     self.page))
            self.canv.bookmarkPage(flowable.toc_key)
            self.canv.addOutlineEntry(flowable.toc_text,
                                      flowable.toc_key,
                                      level=flowable.toc_level)
```

Then call `doc.multiBuild(story)`, not `doc.build(story)`. The TOC paragraph styles need the CJK font and `wordWrap="CJK"`. A visual check is better than text-extraction order: PDF text extraction may emit the dot leaders/page numbers before the entry text even when the rendered TOC looks correct.

## 4. Total page count

A two-pass build is simple and predictable:

1. Build with a placeholder total (or `0`) in the footer.
2. Open the result with PyMuPDF and read `page_count`.
3. Rebuild the story with the real total in the footer.

Keep the story construction in a function so it can be recreated. `multiBuild` recalculates the TOC on each build. If the footer's text width could change the layout, loop until the page count stabilizes. In a long test document, the total page count was stable after the second pass.

Do not use the TOC page numbers from the first pass as authoritative; always verify the final PDF's outline with `doc.get_toc()` and the actual page text.

## 5. Tables, images, and long blocks

- Use `Table` / `LongTable` with `repeatRows=1` for long tables. For CJK cells that need wrapping, use a `Paragraph` cell with `wordWrap="CJK"`. For plain cells, set `FONTNAME` in `TableStyle`.
- `LongTable` splits by row and repeats the header; `Table` is fine for short tables.
- Use `Image(path, width=w, height=h)` with dimensions computed to preserve the native aspect ratio; set `hAlign="CENTER"`.
- Wrap a question plus its options/answer in `KeepTogether` to avoid a question splitting across pages. This can introduce page breaks; use it for atomic blocks, not for an entire section.
- For B1-style shared-option groups, keep the group header and its options with the first question/answer. Subsequent questions in the same group can flow independently.
- Keep body text and options as separate `Paragraph`s if you need different indentation. For example, options use `leftIndent=22`, while stems use `leftIndent=0`.
- Color only semantic markers (for example red confirmed answers, orange unconfirmed answers); use a separate red/orange `<font color="#...">` run inside the paragraph.

## 6. Verification checklist

- `doc.get_toc()` gives the outline; compare each entry's page against the first content line of that page.
- Count text markers by extracting the final PDF text (for example, count one answer marker per question). This catches missing or duplicated answer lines.
- Count image placements with PyMuPDF (`page.get_image_info()`), not `page.get_images()`; see [PDF extraction](extraction.md).
- Check the total page count in the footer matches the opened PDF page count.
- Verify the exact disclaimer/notice text appears on the cover, usage page, and appendix if it is a delivery requirement.
- Re-open the finished PDF and render a few pages: TOC visual, a page with an image, a B1 shared-option page, and an unconfirmed-item page. Text counts do not catch layout collisions.

## Pitfalls

- `TTFont` + Noto CJK `.ttc` fails with `postscript outlines are not supported`; use a `glyf` font or a TrueType variable font.
- Registering a bold font but not `registerFontFamily` makes `<b>` use a fallback font, often breaking CJK.
- Forgetting `wordWrap="CJK"` produces bad Chinese line breaks.
- Using `doc.build()` with a `TableOfContents` leaves page numbers stale; use `multiBuild`.
- A TOC can look right while extracted text order looks scrambled; rely on visual inspection plus `get_toc()`.
- `KeepTogether` on very tall blocks can cause large blank gaps. Check the resulting page count and output.
