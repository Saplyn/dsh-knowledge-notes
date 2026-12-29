# HTML/CSS to print PDF with headless Chrome

> Last verified: 2026-12-30 · Applies to: Headless Chrome 159, Puppeteer 26.x (Playwright's Chromium is equivalent), `@fontsource` WOFF2 packages, Pygments 2.21, poppler-utils · Status: verified
> Sources: [Puppeteer Page.pdf()](https://pptr.dev/api/puppeteer.page.pdf), [Chrome headless mode](https://developer.chrome.com/docs/automation-and-testing/headless), [Chrome headless CLI reference](https://developer.chrome.com/docs/automation-and-testing/headless-cli), [@fontsource](https://fontsource.org/), [Pygments](https://pygments.org/), [Poppler](https://poppler.freedesktop.org/)

Use HTML/CSS plus headless Chrome when the document is **design-heavy and medium-length** — a field guide, report, zine, or handbook with code blocks, tables, callouts, sidebars, and a strong visual identity. Chrome gives you flexbox/grid, web fonts, syntax-highlighted code, and fast visual iteration; the trade-off is that pagination, headers/footers, and bookmarks are your responsibility instead of the engine's.

| Need | Best fit |
|---|---|
| Design-heavy short/medium PDF with web layout | HTML/CSS + headless Chrome or Playwright/Puppeteer |
| Long CJK document with generated TOC, bookmarks, repeated table headers | ReportLab (see [reportlab.md](reportlab.md)) or LaTeX |
| Math-heavy typesetting | LaTeX or Typst |
| Simple text/markdown to PDF | Pandoc + LaTeX or a dedicated PDF library |
| Extracting or verifying an existing PDF | See [extraction.md](extraction.md) |

Chrome PDFs are tagged (`pdfinfo` reports `Tagged: yes`) and preserve `<a href>` links, but Chrome does **not** generate a PDF outline/bookmarks or a table of contents from headings. Add a contents page and links yourself if readers need navigation.

## 1. Choose fixed pages for exact control

For a design where every page is composed deliberately, author one HTML section per physical page and size it in millimetres:

```css
@page { size: A4; margin: 0; }
html { -webkit-print-color-adjust: exact; print-color-adjust: exact; }
.page {
  position: relative;
  width: 210mm;
  height: 297mm;
  padding: 14mm 16mm 13mm;
  overflow: hidden;
  break-after: page;
  background: #f6f1e7;
}
.page:last-child { break-after: auto; }
```

- Set `@page { margin: 0 }` and put margins inside `.page` so your header, rules, and footer align exactly to the trim box.
- Use `position: absolute` for the footer (`bottom: 6mm; left/right: 16mm`) and leave room for it in the content flow. Do not let normal flow reach the footer.
- Put `overflow: hidden` on `.page` so print output cannot silently spill into a new page; this makes automated overflow checks essential (see §5).
- Use `break-after: page` on every page except the last. A trailing forced break can create a blank final page.
- Chrome's automatic pagination works for flowing documents, but `break-inside: avoid` support for complex flex/grid layouts is uneven. Fixed page sections are more predictable for designed booklets.
- Prefer `mm`/`pt` for dimensions and type; avoid `100vh` and viewport units, which do not map reliably to print.

## 2. Print backgrounds and disable Chrome chrome

With Puppeteer/Playwright:

```js
await page.pdf({
  path: 'guide.pdf',
  format: 'A4',
  printBackground: true,
  preferCSSPageSize: true,
  margin: { top: '0', right: '0', bottom: '0', left: '0' },
});
```

- `printBackground: true` is required for page backgrounds, code-block fills, and rules.
- `preferCSSPageSize: true` lets `@page { size: A4 }` win over the `format` option.
- With the CLI, pass `--no-pdf-header-footer` (or `--print-to-pdf-no-header`) so Chrome does not add its own date/title/page-number furniture. `--headless=new` uses the unified Chrome headless; `chrome-headless-shell` is the old standalone mode.
- `--allow-file-access-from-files` is useful for local `file://` pages that load local fonts; `--no-sandbox` is only for trusted CI containers, not for untrusted content.
- Create the PDF from a print-emulated page (`page.emulateMediaType('print')`) so your layout checks and print use the same media query state.

## 3. Embed fonts locally

- Do **not** rely on remote fonts at render time. Network failures produce silent fallbacks and different metrics. Install `@fontsource/*` packages (or download WOFF2 files) and copy the needed Latin subsets into a local `fonts/` directory.
- Declare each weight/style with `@font-face` and relative URLs; load the HTML from `file://` or serve it locally so relative URLs resolve. Include the fonts directory in the build inputs.
- Use a serif for display/body contrasts and a monospace for code, but keep the number of families small. Fontsource packages are OFL-licensed; verify any other font's embedding license.
- After PDF generation, run `pdffonts guide.pdf`: every font should show `emb: yes` and `sub: yes`. Watch for unexpected fallback fonts (Liberation, Noto, DejaVu): arrows, box-drawing characters, and emoji often fall back when a Latin subset lacks the glyph. Either pick a font that covers them, add an explicit fallback family, or avoid those glyphs.
- Wait for `document.fonts.ready` before measuring or printing; otherwise layout checks run against fallback metrics.

## 4. Code blocks and syntax highlighting

Highlight code **before** handing HTML to the browser; do not ship a highlighter that runs at print time. Pygments can emit `nowrap` HTML with token classes that your stylesheet colours:

```python
from pygments import highlight
from pygments.formatters import HtmlFormatter
from pygments.lexers import get_lexer_by_name

body = highlight(code, get_lexer_by_name('tsx'), HtmlFormatter(nowrap=True))
```

Wrap the output in `<pre><code>` inside a dark card with a filename/language caption. Keep lines short enough to fit the column: a monospace character is roughly `0.6em` wide, so at `7pt` in an 80 mm column you have about 50 characters. Break long call chains manually rather than shrinking the font.

- Use `white-space: pre` and `overflow: hidden` on the `<pre>`; syntax highlighting spans must not introduce line breaks.
- Set a fixed line-height (e.g. `1.45–1.55`) so code cards align with adjacent text.
- *Do not* use `white-space: pre-wrap` in a designed guide unless you want unpredictable hanging indents; wrap the source instead.
- If a code block is clipped, the rendered PDF looks fine at a glance. Detect `scrollWidth > clientWidth` in the browser and fail the build.

## 5. Fail the build on overflow

Because each page has a fixed height and `overflow: hidden`, visual inspection alone misses clipped text. Emulate print media, wait for fonts, then measure:

```js
const report = await page.evaluate(() => {
  const mm = 96 / 25.4;
  return [...document.querySelectorAll('.page')].map((p) => {
    const page = p.getBoundingClientRect();
    const footer = p.querySelector('.page-footer')?.getBoundingClientRect();
    let maxBottom = 0, maxRight = 0;
    const codeOverflows = [];
    for (const el of p.querySelectorAll('*')) {
      if (el.closest('.page-footer')) continue;
      const r = el.getBoundingClientRect();
      maxBottom = Math.max(maxBottom, r.bottom);
      maxRight = Math.max(maxRight, r.right);
    }
    for (const pre of p.querySelectorAll('.code pre')) {
      if (pre.scrollWidth > pre.clientWidth + 1) {
        codeOverflows.push((pre.scrollWidth - pre.clientWidth) / mm);
      }
    }
    return {
      scrollOverflowMm: (p.scrollHeight - p.clientHeight) / mm,
      footerGapMm: footer ? (footer.top - maxBottom) / mm : null,
      rightOverflowMm: Math.max(0, (maxRight - page.right) / mm),
      codeOverflows,
    };
  });
});
```

Fail when any page's footer gap is below ~1 mm, a right edge exceeds the page, `scrollHeight` exceeds `clientHeight`, or a code block overflows. Write the report to JSON so layout regressions are visible across builds. This caught two classes of bugs in a 16-page A4 field guide: a 2 mm footer collision from one extra table row, and code blocks clipped by 1–2 mm rather than the page.

Also check the **page count** against the number of sections; an off-by-one is usually a trailing page break, an oversized section, or a page box rounding over 297 mm.

## 6. Verify the PDF, not just the HTML

Use independent tools after rendering:

```bash
pdfinfo guide.pdf            # page count, Page size A4, Title, Tagged
pdffonts guide.pdf           # every font embedded/subset
pdftotext -layout guide.pdf - # text extraction, searchable text
pdftoppm -png -r 110 guide.pdf out/page  # render pages for visual review
```

- `pdfinfo` confirms pages, trim size, and metadata (set `<title>` in HTML for the PDF title).
- `pdffonts` confirms embedding and reveals fallback fonts.
- `pdftotext -layout` proves the text layer is searchable, but remember [extraction.md](extraction.md): layout extraction can merge sidebars, and text order is not visual row order. For column-heavy pages, render to images or extract spans with coordinates for validation.
- Render a few pages (including any page whose height changed last) and inspect them at 100–120 DPI. Automated checks do not catch bad hierarchy, awkward line breaks, or unbalanced whitespace.
- Links are preserved from `<a href>`; verify a sample in a viewer if they matter. There is no automatic outline; do not promise bookmarks.

## 7. Practical pitfalls

- **A trailing page break creates a blank page.** Set `.page:last-child { break-after: auto; }` and compare page count.
- **`overflow: hidden` hides overflow.** Always run geometric checks; never trust a clean screenshot alone.
- **Fallback fonts change metrics.** Remote or unloaded fonts silently reflow the page; self-host and wait for `document.fonts.ready`.
- **Header/footer duplication.** Disable Chrome's own header/footer; also make sure @page margins are zero where your page footer lives.
- **Grid/flex and page breaks.** Chrome handles fixed page boxes well; flowing multi-column layouts are less predictable. Test the final engine version; PDF layout can shift across Chrome majors.
- **Font subsetting quirks.** Latin subsets may omit arrows, box drawing, Greek, or CJK; either use a broader subset or an explicit fallback stack and inspect `pdffonts`.
- **Too-small code or type.** 7 pt code and 9 pt body work in a dense field guide; below ~7 pt code or ~8.5 pt body becomes unpleasant in print. Prefer cutting content or splitting a page.
- **PDF size.** Embedding multiple font weights plus large SVG/PNG backgrounds grows the file; subset WOFF2 and avoid raster hero art when possible.
- **Accessibility claims.** A tagged Chrome PDF is a start, not an accessibility guarantee; check reading order and alt text if accessibility is a requirement.
- **Version sensitivity.** Pin/record the Chrome and Puppeteer versions used for a release; headless rendering is stable but not byte-identical across versions.

## 8. What was verified

A 16-page A4 field guide was composed from a single HTML document with fixed `.page` boxes, local Inter/Newsreader/JetBrains Mono WOFF2 files, Pygments-rendered TS/TSX/Bash/Vue blocks, and a Puppeteer print pass. The build-time geometry check reported zero page overflow and zero code-block overflow; `pdfinfo` reported 16 A4 pages; `pdffonts` confirmed all fonts embedded; `pdftotext -layout` extracted ~7,300 words; and rendered page images were reviewed for layout. The same method works for shorter briefs by reducing the page count and skipping fixed-page boxes when automatic flow is acceptable.

## Sources

- [Puppeteer Page.pdf()](https://pptr.dev/api/puppeteer.page.pdf)
- [Chrome headless mode](https://developer.chrome.com/docs/automation-and-testing/headless)
- [Chrome headless CLI reference](https://developer.chrome.com/docs/automation-and-testing/headless-cli)
- [@fontsource](https://fontsource.org/)
- [Pygments](https://pygments.org/)
- [Poppler](https://poppler.freedesktop.org/)
- [PDF extraction notes](extraction.md)
- [ReportLab notes](reportlab.md)
