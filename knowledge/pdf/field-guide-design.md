# Field-guide PDF design system (HTML/CSS)

> Last verified: 2026-12-31 · Applies to: Field-guide template (A4 HTML/CSS, Chrome 159, Fontsource WOFF2, Pygments 2.21) · Status: verified
> Sources: [Inter](https://rsms.me/inter/), [Newsreader](https://fonts.google.com/specimen/Newsreader), [JetBrains Mono](https://www.jetbrains.com/lp/mono/), [Fontsource](https://fontsource.org/), [Pygments](https://pygments.org/), [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)

A reusable visual system for a short, designed PDF: a **warm editorial field guide**. It pairs a dark, atmospheric cover with cream interior pages, an oversized serif display face, a calm sans-serif body, and mono labels. Accent colour is semantic (rust for emphasis/links, cyan for "Vue/React" contrasts, green for rules, red for traps), not decorative. The reading experience should feel like a well-printed manual: dense enough to be useful, airy enough to scan.

This note covers the *look and layout*. For the rendering pipeline, fonts, overflow checks, and PDF verification, see [html-to-pdf.md](html-to-pdf.md).

## 1. Design thesis

1. **One page, one claim.** The title states the idea as an editorial sentence; the deck explains it; code, diagrams, and tables support it; a closing callout or rule anchors it.
2. **Stationery, not "tech deck".** Warm paper (`#F6F1E7`), near-black ink (`#1D1A16`), hairlines, small caps mono labels, numbered sections. The only large dark areas are the cover, code cards, and the occasional dark closing callout.
3. **Asymmetry inside a strict grid.** The cover uses an oversized flush-left title against a cream artifact card; interior pages use 55/45 or 60/40 grids. Margins, headers, and footers never move.
4. **Colour is a code.** Rust = attention/links; cyan = Vue/React or client/server contrast; green = rule/positive; red = trap. Every coloured element also has a text label, so meaning never depends on colour alone.
5. **Mono is wayfinding.** Section numbers, labels, file names, chips, page footers, and table headers are mono uppercase at 6–7 pt with wide tracking. Body text is never mono.
6. **Rhythm matters more than decoration.** Alternate dense code/reference spreads with airy concept pages. Negative space is part of the design; do not fill it just because a page has room.

## 2. Palette and semantic roles

| Token | Hex | Role |
|---|---|---|
| `--paper` | `#F6F1E7` | Interior page background (warm off-white) |
| `--paper-soft` | `#F0EADD` | Cards, alternating surfaces |
| `--paper-deep` | `#EEE7DA` | Deeper tint, if needed |
| `--ink` | `#1D1A16` | Body text, rules, cover |
| `--ink-soft` | `#3D3830` | Strong secondary text |
| `--muted` | `#746C61` | Captions, labels, footers |
| `--rule` | `#D8CFBF` | Table and card hairlines |
| `--rust` | `#C25A2C` | Primary accent: links, kicker numbers, emphasis |
| `--rust-bright` | `#E1763F` | Cover accent, dark-background emphasis |
| `--react` | `#0B7E9C` | Secondary accent: comparison/"other framework" |
| `--green` | `#3D674B` | Positive rules, success callouts |
| `--red` | `#B23E2E` | Traps, warnings, "don't" callouts |
| `--rust-soft` | `#F4E8DC` | Rust callout tint |
| `--react-soft` | `#E5F1F4` | Cyan callout/card tint |
| `--green-soft` | `#EAF0E7` | Green callout tint |
| `--red-soft` | `#F8EAE3` | Red callout tint |
| `--cover` | `#171513` | Cover background |
| `--cover-soft` | `#F3ECDF` | Cream cover card |

```css
:root {
  --paper: #F6F1E7; --paper-soft: #F0EADD; --ink: #1D1A16;
  --muted: #746C61; --rule: #D8CFBF;
  --rust: #C25A2C; --rust-bright: #E1763F;
  --react: #0B7E9C; --green: #3D674B; --red: #B23E2E;
  --rust-soft: #F4E8DC; --react-soft: #E5F1F4;
  --green-soft: #EAF0E7; --red-soft: #F8EAE3;
  --cover: #171513; --cover-soft: #F3ECDF;
}
```

Rules of thumb:

- Never use pure white or pure black. The paper/ink pair makes screenshots and print feel warmer and lowers glare.
- Keep large areas neutral. Accent surfaces are tints (8–12% colour), not saturated blocks.
- On dark backgrounds (cover, code cards), use the *bright* accents and cream text; never put `--ink` on `--cover`.
- If the document is likely to be printed at home or on a budget press, drop the page tint and use white paper; keep the ink, rules, and accents. The cover may become a light title page with a rust rule rather than a full-bleed dark page.

## 3. Typography

Three families, each with one job:

| Family | Source | Weights | Job |
|---|---|---|---|
| **Newsreader** | Google Fonts / Fontsource | 400, 500, 600; italic 400 | Titles, decks, pull quotes, cover display, large numerals |
| **Inter** | rsms.me / Fontsource | 400, 500, 600, 700, 800 | Body copy, bullets, labels, UI-ish text |
| **JetBrains Mono** | JetBrains / Fontsource | 400, 500, 600 | Code, file names, meta labels, chips, table headers, footers |

Use local WOFF2 files (Latin subsets) and `@font-face`; verify embedding with `pdffonts`. If a Latin subset lacks arrows, box-drawing characters, or CJK, add an explicit fallback and inspect the rendered page.

### Scale (A4 field-guide reference)

| Element | Font | Size / line-height | Notes |
|---|---|---|---|
| Cover title | Newsreader 500 | 85 pt / 0.83 | Tight tracking (-0.045em); italic rust "plus" |
| Cover subtitle | Newsreader 400 | 25 pt / 1.07 | One italic accent phrase in rust |
| Cover deck | Inter 400 | 10.2 pt / 1.42 | Max ~119 mm; 65% cream opacity |
| Page title | Newsreader 500 | 29 pt / 0.99 | Max 158 mm; italic rust emphasis |
| Page deck | Newsreader 400 | 11.6 pt / 1.3 | Max 160 mm; warm gray |
| Section heading (h2) | Newsreader 600 | 15.2 pt / 1.08 | 1–2 lines only |
| Small heading (h3) | Inter 700 | 7.4 pt uppercase | Tracking 0.08em; labels a block |
| Body | Inter 400 | 9.2 pt / 1.42 | Dense reference; use ~10 pt for general docs |
| Eyebrow | JetBrains Mono 600 | 6.8 pt uppercase | Rust; labels section |
| Caption/source | Inter 400 | 6.9–7.6 pt | Muted; never essential body |
| Code | JetBrains Mono 400 | 7.7 pt / 1.5 | Small 7.15 pt, xsmall 6.75 pt in pairs |
| Footer | JetBrains Mono 500 | 6.2 pt uppercase | Tracking 0.065em |

Typography rules:

- **Italic serif is the signature accent.** Use it once per title on the key phrase; do not italicise whole paragraphs. Keep the accent colour (rust) for the italic phrase.
- **Two-line titles are fine; three-line titles are not.** If the title needs three lines, shorten it. The deck should fit in 2–4 lines.
- **Body copy stays at 9.2 pt or larger.** Tiny labels are fine for metadata; never shrink paragraphs to make content fit.
- Use old-style editorial contrast: serif display + neutral sans body. Avoid two serif families or two mono families.
- Don't use all-caps Inter for long text; use mono uppercase only for short labels.
- Set `font-feature-settings: 'kern' 1, 'liga' 1`; avoid fake bold/italic; load real weights.

## 4. Page architecture

A4, 210 × 297 mm, with page margins *inside* a fixed page box:

```css
@page { size: A4; margin: 0; }
.page {
  position: relative;
  width: 210mm; height: 297mm;
  padding: 13.5mm 16mm 12.5mm;
  background: var(--paper);
  overflow: hidden;
  break-after: page;
}
.page:last-child { break-after: auto; }
```

- **Header:** 0.38 mm ink rule across the content width; mono 6.6 pt text above it. Left: rust section number + uppercase section label. Right: version stamp. Margin below: 5 mm.
- **Footer:** absolute at `bottom: 6mm`, left/right `16mm`; 0.22 mm rule; mono 6.2 pt; left = document title/edition; right = `NN / TT` with the page number in ink bold. Do not let flow touch it.
- **Content width:** 178 mm. Use a 55/45 or 60/40 grid for prose + sidebars; full width for code, tables, and diagrams. Use 5 mm column gaps (3 mm in tight rows).
- **Page numbers:** manual per page (simple and reliable). Keep the total in sync when adding pages.
- **No running chapter titles in the footer**; the header already orients. Two systems are enough.
- **Full-bleed elements** only on the cover; interior pages keep the paper margin.

### Cover anatomy (top to bottom)

1. **Dark field:** `#171513` base with a 12 mm grid at ~7% cream, a rust radial glow top-right, and a cyan glow bottom-left. A 1.5 mm vertical gradient rule (rust → cyan) sits on the far left.
2. **Top strip:** brand/no. on the left; date and version on the right; 0.22 mm cream hairline below. Mono 6.5 pt, wide tracking.
3. **Kicker:** short rust rule + uppercase mono sentence ("A field guide for developers who…").
4. **Display title:** flush-left, 85 pt, two lines; rust italic `+`; tight leading. This is the single largest element.
5. **Subtitle:** 25 pt serif, one rust italic phrase.
6. **Deck + chips:** 10.2 pt cream-muted deck; pill chips in transparent cream outlines, one rust-hot chip for the key fact (page count/time).
7. **Nav strip:** three columns with rust mono kickers, small serif titles, muted descriptions; top hairline. Gives the cover a map before the contents.
8. **Cream conversion card:** anchored bottom; radius 2.6 mm; top 0.9 mm split accent bar (rust 45%, cyan 55%); centered "artifact" with title 20 pt, rotated 2° stamp, 4-row two-column table, and a mono footer line. The card is the visual proof of the guide's promise.

Keep the cover **quiet except for the title and card**. No stock art, no gradients on text, no more than two accent colours.

## 5. Interior components

### Callouts

Four semantic variants, each with a 1.05 mm left border and a mono uppercase tag:

```css
.callout { padding: 3mm 3.4mm; border-radius: 1.9mm; background: var(--paper-soft);
           border-left: 1.05mm solid var(--rule); font-size: 8.3pt; line-height: 1.38; }
.callout .tag { font: 600 6.2pt/1 'JetBrains Mono'; letter-spacing: .09em;
                text-transform: uppercase; display: block; margin-bottom: 1.25mm; }
.callout.rust  { background: var(--rust-soft);  border-left-color: var(--rust);  }
.callout.vue   { background: var(--react-soft); border-left-color: var(--react); }
.callout.trap  { background: var(--red-soft);   border-left-color: var(--red);   }
.callout.rule  { background: var(--green-soft); border-left-color: var(--green); }
.callout.dark  { background: #211E1B; color: #EFE8DA; border-left-color: var(--rust-bright); }
```

- Use **rust** for analogies/insight, **cyan** for "coming from Vue" or comparative notes, **red** for traps, **green** for rules/contracts, **dark** for a closing "one sentence to keep".
- Default to **two** callouts per page. A concept or checklist page can carry three or four if one is a dark closing anchor and the others are short asides. When every paragraph has a tinted box, the page loses hierarchy.
- Tags are short: `Rust brain`, `Trap · component identity`, `The action contract`, `One sentence to keep`.
- Callout text is 8.3 pt, slightly smaller than body; keep each to 2–4 lines.

### Cards and grids

- `.card` = light surface with 0.22 mm hairline and 2.2 mm radius; variants cream, react, rust, green, ink.
- Three-card rows for "stack map" facts; two-card rows for paired comparisons; one full-width callout to close a page.
- Keep cards text-light: a mono tag, a 7.4 pt uppercase heading, 2–3 lines of 7.5–8 pt copy.
- Use a 3-column day strip only for a short 7-step path; otherwise use cards as reference tiles.

### Code cards

Dark cards (`#1E1B18`) are the visual counterweight to cream paper. They hold the eye and make code feel like an exhibit.

```css
.code { background: #1E1B18; border-radius: 2.1mm; overflow: hidden;
        box-shadow: 0 .5mm 1.6mm rgba(40,31,20,.1); }
.code-cap { background: #282420; border-bottom: .18mm solid #39322B;
            padding: 1.75mm 3.2mm; font: 400 6.35pt 'JetBrains Mono'; color: #B9AFA0; }
.code pre { margin: 0; padding: 2.9mm 3.6mm; font: 400 7.72pt/1.5 'JetBrains Mono';
            color: #EDE5D7; white-space: pre; overflow: hidden; }
```

Syntax palette on the dark card:

| Token | Hex | Role |
|---|---|---|
| Keyword | `#F0A36F` | `const`, `import`, `function`, JSX tags |
| String | `#B9CE8E` | Strings, `'use cache'` |
| Function / name | `#9AD4E3` | Functions, attributes |
| Type / class | `#EAC27D` | Types, classes, numbers |
| Comment | `#8C8275` | Italic comments |
| Text | `#EDE5D7` | Identifiers, punctuation |

- Use Pygments (or equivalent) at build time; never run a highlighter in the browser for print.
- Show a filename + language in the caption. Use `small` (7.15 pt) in side-by-side pairs and `xsmall` (6.75 pt) only when lines cannot be shortened.
- Keep code lines within the column: ~50 chars at 7.7 pt in an 80 mm card. Break chains rather than shrinking type.
- Two code cards side by side are a comparison; stack them only for a sequence. Equal-height cards look better; avoid leaving a large empty dark area under a short snippet.
- A side-by-side code pair is one visual unit. Avoid a second code pair on the same page unless it is an explicit reference spread; too many dark blocks fragment the cream surface.
- One dark card per page is usually enough; two make a code spread.

### Tables

- 8.05 pt Inter; mono 6.15 pt uppercase headers; 0.32 mm ink header rule; 0.2 mm row hairlines; 1.35 mm vertical padding.
- No vertical grid lines, no zebra stripes, no heavy boxes. Let columns breathe.
- Use inline code sparingly; column one can be mono, but body cells should be Inter.
- Keep tables to 8–9 rows unless the page is explicitly a reference table. If rows wrap to three lines, reduce copy or widen the table.
- For comparisons, use arrows and short phrases rather than paragraphs; `Vue/Nuxt → React/Next` or `Old → New` tables read fastest.

### Diagrams and special blocks

- **Flow:** 4–5 bordered nodes with mono step labels, a serif title, and a 7.3 pt description; connected by rust arrows. Use one tinted node for the trigger.
- **Boundary diagram (server/client):** dark server panel + cream payload column + cyan client panel; arrow and payload chip in the middle. Capability lists as 7.35 pt bullets.
- **Tree:** dark rounded block, 7.1 pt mono, comment/annotation colours; keep under ~20 lines. Do not fill the page width with a narrow tree unless you add a second column.
- **Checklist:** 2.35 mm rust/green outline squares, bold lead-in, 8.3 pt body. Use for "before you deploy" or pre-flight checks.
- **TOC:** 15–18 rows, mono rust numbers, right-aligned page numbers, hairlines. It doubles as a map, so it should fit a half-column.
- **Commands strip:** dark horizontal bar with mono prompt + command lines + a muted note on the right. Use once per guide, on the orientation page.
- **Mini code:** dark inline card for 4–6 line type unions or function signatures; smaller radius and no caption.

## 6. Page rhythm

A good 16-page field guide is not 16 identical pages. A working sequence:

1. **Cover** — dark, atmospheric, artifact card.
2. **Orientation** — stack cards, three shifts, contents, two callouts, a command strip; full but scannable.
3. **Concept pages** — title + deck + diagram/table + 2 callouts; airy.
4. **Practice pages** — title + deck + code pair + rules + trap/rust callout; dense.
5. **Boundary page** — a three-panel diagram, code pair, rules; the visual peak of the interior.
6. **Reference pages** — data/commands + tables + traps; dense but with clear tables.
7. **Analogies page** — a 9-row bridge table, then a callout + mini code; generous whitespace.
8. **Cheat sheet** — vocabulary table + commands + ten rules + 7-day strip; the "tear-out" page.
9. **Bonus/appendix** — one-page quickstart with code, five concepts, commands, license; clearly optional.
10. **Sources/colophon** — versions, caveats, next steps, source links, build note.

Density rule: if a page is 90% full, the next should be ~65%; if a page is airy, give it a strong visual (diagram/code) rather than filling with prose. Pages with too much white space feel unfinished only when the grid is not anchored by header/footer/section structure.

## 7. Reuse and rebrand

- **Swap the accent pair, not the structure.** Keep paper/ink/rule; replace rust with the brand primary and cyan with a contrasting secondary; green/red can become success/warning. Derive tints at ~8–12% saturation.
- **Keep three families.** If the brand has a display serif, use it; pair with a neutral sans and a mono. Three families is the ceiling, four feels unedited.
- **Reduce for internal docs.** Remove the dark cover, the artifact card, and the sidebars; keep the type scale, rules, tables, and callout semantics. A light cover/one-page title block saves ink and time.
- **Lengthen for long docs.** For 40+ pages, fixed page boxes become tedious; consider a flowing layout with Paged.js/Chrome, keep running headers/footers, and add a real outline/TOC. For very long CJK docs, ReportLab may be the better engine (see [reportlab.md](reportlab.md)).
- **Don't over-template.** The cover card, section numbers, and callout tags are enough repeated motifs. Repeating a dozen badges or icons will look like a slide deck, not a field guide.
- **Assets:** avoid stock photography. If a logo is required, place it in the top strip as a monochrome cream mark on cover and ink mark on interior; do not let it compete with the title.

## 8. Print and accessibility

- **Contrast:** body ink on paper is high contrast. Muted text (`#746C61` on `#F6F1E7`) is for captions/labels; verify with a contrast checker and do not use it for essential instructions. On dark cards, cream on near-black is strong; avoid mid-gray body text.
- **Type size:** this system uses 9.2 pt body and 7.7 pt code for a dense reference. For general/older audiences, raise body to 10–10.5 pt and code to 8.5–9 pt by cutting content or splitting pages.
- **Colour independence:** every accent-coded block has a text tag (RUST BRAIN, TRAP, RULE) and a position; never encode meaning by hue alone.
- **Reading order and tags:** fixed page boxes are visually clean but can confuse reflow; Chrome PDFs are tagged, yet a design with sidebars may have a reading order that differs from the visual order. Check with an accessibility tool if the PDF must be accessible; keep the main flow in DOM order and use `aria-hidden` for decorative numbers/grid overlays.
- **Links:** `<a href>` is preserved; for print, links are not clickable; show the URL text in source lists (as this guide does).
- **Ink coverage:** cream pages and dark full-bleed covers are heavy on ink. For print-on-demand, use white paper and a light cover, or keep the dark cover only for the digital edition.
- **Fonts:** embed subsets; confirm `pdffonts` shows `emb: yes`; avoid fallback glyphs for arrows/box drawing (they may come from Liberation/Noto and look off-system).
- **Small details that matter:** 0.2–0.4 mm hairlines, consistent radii, a single rotation on the stamp, no drop shadows except the cover card and code cards. Restraint is the style.

## 9. Pitfalls that break the look

- **Too many accents.** Rust + cyan + green + red + extra brand colours on one page becomes confetti. One accent per page should dominate; others are small semantic tags.
- **Every page a poster.** A cover-style layout on an interior page kills hierarchy. Interior pages are functional; only the cover is theatrical.
- **Tiny body copy to fit content.** A 16-page guide should not need 8 pt prose. Cut or split.
- **Code clipped by a hidden overflow.** Check `scrollWidth` vs `clientWidth`; see [html-to-pdf.md](html-to-pdf.md).
- **Inconsistent margins or footers.** Once the header/footer grid moves, the book feels amateur. Lock mm values.
- **Cards on cards on cards.** Use cards for discrete reference facts; use prose for explanation. A page of nested cards has no reading path.
- **Decorative labels without meaning.** Mono tags should name the semantic (TRAP, RULE, RUST BRAIN), not "NOTE 01".
- **Stock gradients/photos.** The cover's restraint (grid, glow, type, one cream artifact) is the brand. Don't add generic blobs or stock hero images.
- **Cover title too small or too wide.** If the title cannot be read at thumbnail size, it is not a cover.
- **Printing the dark cover on office paper.** It will look muddy; use the light-cover adaptation.

## 10. Design QA checklist

- [ ] Cover reads at thumbnail size; title is the largest element; no more than two accent colours.
- [ ] Every interior page has the same margins, header rule, footer baseline; page numbers correct.
- [ ] Titles are 1–2 lines; decks are 2–4; body is at least 9 pt.
- [ ] Every page has one clear entry point; code/tables do not touch the footer.
- [ ] Callout semantics are consistent (rust/cyan/green/red/dark) and tagged.
- [ ] Code cards: no overflow, readable font size, captions name files.
- [ ] Tables: no overflow, 8–9 rows max, mono headers aligned.
- [ ] Palette tokens are used consistently; no one-off hex values.
- [ ] Render all pages at 100–120 DPI and inspect for orphans, unbalanced whitespace, and awkward hyphenation.
- [ ] `pdffonts` shows embedded fonts only; `pdfinfo` shows expected pages; `pdftotext` extracts key headings.
- [ ] Contrast and reading order checked if the PDF is published accessibly.

## Sources

- [Inter](https://rsms.me/inter/) — neutral UI/body sans
- [Newsreader](https://fonts.google.com/specimen/Newsreader) — editorial display serif
- [JetBrains Mono](https://www.jetbrains.com/lp/mono/) — code and labels
- [Fontsource](https://fontsource.org/) — local WOFF2 packages
- [Pygments](https://pygments.org/) — build-time syntax highlighting
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) — contrast checks
- [HTML/CSS to print PDF](html-to-pdf.md) — build, overflow checks, and PDF verification
