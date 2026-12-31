# Field-guide PDF design playbook (style-agnostic)

> Last verified: 2026-12-31 · Applies to: short/medium designed PDFs (HTML/CSS or other layout tools); style-agnostic · Status: verified
> Sources: [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/), [WCAG 2.2 Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)

A field guide should feel authored, not auto-generated. This playbook covers *how to design and validate* one without prescribing a look: choose the palette, typefaces, cover concept, density, and motifs yourself, then use the invariants and checks here to keep the result coherent, legible, and printable.

The build and rendering mechanics live in [html-to-pdf.md](html-to-pdf.md). This note is deliberately style-agnostic: any visual direction is valid if it passes the checks.

## 1. Style freedom vs invariants

Separate what you may invent from what must hold.

| You choose freely | You must preserve |
|---|---|
| Trim size, grid, margins, page count | A fixed page architecture: margins, header/footer positions, page numbers |
| Palette, surfaces, accent colours, textures | Clear hierarchy and readable contrast; meaning not carried by colour alone |
| Typefaces, sizes, weights, case, tracking | Distinct roles for display, body, and labels/code; legible minimum sizes |
| Cover concept, illustration, motifs, brand marks | One dominant cover gesture; title legible at thumbnail size |
| Density per page, use of whitespace | A deliberate rhythm; no page accidentally crammed or empty |
| Voice, metaphors, section naming | One claim per page; titles and decks that state the point |
| Component shapes, radii, rules, shadows | Consistent styling; repeated elements look repeated |
| Icons, diagrams, tinted surfaces | Text labels for every semantic variant; no decorative labels |

Write your choices down — a token list, a type scale, a component inventory — or they will drift page by page.

## 2. Start with the argument, not the decoration

1. **List the page intents.** For a short guide: cover, orientation, concept pages, practice/code pages, comparison/boundary pages, reference/table pages, cheat sheet, appendix/bonus, sources/colophon. For a report: summary, method, findings, evidence, recommendations, limitations, references.
2. **Write the claim for each page.** A title should be a sentence with a point, not a topic label. If two pages make the same claim, merge them.
3. **Draft the deck in one or two sentences.** It should explain the claim without repeating the title. If it needs five lines, the page is doing too much.
4. **Decide the anchor.** Each page needs one visual or structural anchor: a diagram, code pair, table, or quote. Prose alone is a wall; a page of boxes is a slide deck.
5. **Assign density.** Mark each page as airy, standard, or dense. Alternate rather than alternating by accident.
6. **Only then style.** A strong grid and clear hierarchy survive any palette; decoration cannot rescue an unclear page.

## 3. Choose a visual direction

Pick a direction that fits the subject and reader — e.g. editorial manual, field notebook, technical report, blueprint, zine, terminal, museum catalogue — then define a small system that supports it.

- **Type roles:** choose 2–3 families with distinct jobs (display, body, label/code). If a family cannot be described in one sentence, it is not doing a job.
- **Palette roles:** base surface, text, muted text, rules/hairlines, 2–3 semantic accents, and soft tints for surfaces. Derive tints from accents; avoid a new colour for every component.
- **Density and texture:** decide how much whitespace, how many rules, whether surfaces are tinted, and whether the cover is light or dark. Match the subject's tone.
- **Motifs:** allow yourself two or three repeated devices (a section-number style, a label treatment, a card shape). Repetition is what makes a PDF feel designed; too many devices make it feel assembled.
- **Contrast strategy:** decide where dark weight lives. A dark cover and light interior, or a light editorial layout with dark code cards, both work — but the reader should never wonder which page they are on.
- **Signature move:** one distinctive gesture (an oversized display title, a cover artifact, a recurring margin note, a data diagram) is enough. Everything else supports it.

Do not copy a reference look. Extract its *system* — hierarchy, rhythm, contrast pattern, label system — then choose your own surfaces and typefaces.

## 4. Hierarchy and typography

Build a scale with clear jumps, not many small steps.

- **Display / title:** the largest element on the page; should dominate without crowding. Aim for roughly 2.5–3× body size, and keep titles to one or two lines.
- **Deck / standfirst:** one step below the title and visually distinct (size, weight, or face). Two to four lines is the useful range.
- **Section headings:** clearly stronger than body, but never competing with the title. One line is better than two.
- **Body:** comfortable reading size. Use ~10–10.5 pt for general documents; dense references may go down to ~9 pt, never below. Keep line length roughly 45–80 characters and line-height around 1.3–1.5.
- **Labels and metadata:** smaller, tracked or uppercase, distinct from body; use only for short text. Never set paragraphs in all caps or tiny type.
- **Code:** its own monospace role, one step smaller than body but still readable; prefer 7.5–9 pt depending on density.

Rules that hold across styles:

- **Titles assert; subtitles explain; body proves.** A reader should get the page's point from the title alone.
- **Italic or accent emphasis is a scalpel.** One phrase per title or heading; not whole paragraphs.
- **If everything is loud, nothing is.** Bold, colour, boxes, and large type compete; assign them different jobs.
- **Test the hierarchy in grayscale.** Convert a page to grayscale or squint at it: the entry point, sections, and body must still be distinguishable.
- **Keep 2–3 families.** More feels unedited; one family can work if weights and widths carry the hierarchy, but display/body/label roles must still separate clearly.
- **Check glyph coverage.** If the chosen typefaces lack arrows, box-drawing characters, or expected scripts, provide explicit fallbacks and inspect the rendered page.
- **Set real weights and italics.** Fake bold or slanted text looks cheap; load actual styles or choose another family.

## 5. Page architecture and cover

- **Lock the page box.** Choose a trim size and write down content margins, header position, footer position, and the content width. Reuse them on every page. If you use fixed page boxes, put margins inside the page so rules and folios align precisely.
- **Header:** a short section marker (number + name) and a quiet publication/version marker. One rule is usually enough.
- **Footer:** publication/edition on one side, page number on the other. Keep it quiet; do not run long chapter titles there.
- **Page numbers:** make them unambiguous (`NN / TT` or `NN`). Verify the count when pages are added or removed.
- **Full bleed is a cover privilege.** Interior pages should feel composed within their margins; letting one dark panel break the margin can be a deliberate accent, but all-over bleed destroys the page frame.

### Cover

A cover is a promise, not a summary of every chapter.

- **One dominant gesture:** oversized title, a strong image/diagram, a bold number, or a single artifact. If two elements fight for "largest", pick one.
- **One proof artifact:** a card, mock-up, comparison table, or specimen that demonstrates the guide's value. Keep it clearly framed; the rest of the cover stays quiet.
- **A map, not a table of contents:** a short deck, a few metadata chips, and 2–3 navigation beats are enough. Save the full contents for the interior.
- **Readable at thumbnail:** shrink the cover to ~150 px wide. The title and subject must still be identifiable; if not, increase contrast or simplify.
- **Continuity:** the cover's type roles and accent logic should predict the interior. Do not use a completely different visual language once the reader turns the page.
- **Production:** a dark, full-bleed cover is heavy on ink and can look muddy on office printers. If the guide may be printed at home, design a light-cover variant or keep darkness inside a framed area.

## 6. Interior patterns (choose shapes; keep semantics)

These are roles, not skins. Shape, radius, rule weight, tint, and type treatment are yours.

### Callouts / asides

- Use callouts for commentary that is useful but interrupts the main argument: analogies, warnings, rules, comparisons, "one sentence to keep".
- Give each semantic variant a clear name and a short text tag. Reuse tags consistently; never use a tag as decoration.
- Start with two per page. A concept or checklist page can carry three or four when one is a strong closing anchor and the rest are short. Tinted boxes everywhere destroy hierarchy.
- Keep callout text a step below body; if it needs a multi-paragraph essay, it is body copy.

### Cards

- Use cards for discrete, parallel facts: stack maps, profiles, checklist tiles, options.
- Do not nest cards; do not turn every paragraph into a card. Prose is for explanation, cards are for retrieval.
- Keep them text-light: a label, a short heading, two or three lines. Cards of wildly different heights look accidental; align or group them.
- Repeated counts matter: three related items read as a set; five cards in a row rarely do.

### Code blocks

- Put code on a distinct surface with a caption naming file and language. Use build-time highlighting; never ship a highlighter that runs at print time.
- Keep lines inside the column. Break argument chains or shorten identifiers instead of shrinking type; verify no hidden clipping.
- A side-by-side pair is a comparison; a vertical stack is a sequence. Avoid multiple code pairs on one page unless it is a reference spread.
- Highlight only what the explanation references; too many token colours read as confetti. Consistent colours for keywords, strings, names, types, and comments help scanning.

### Tables

- Use no more than necessary: a header rule, light row separators, and alignment. Vertical grids and zebra stripes are rarely needed; add them only if the data demands it.
- Keep tables to a digestible number of rows per page (roughly eight or nine); move the full dataset to an appendix or another page.
- Mono or tight type can work for the first column, but body cells should use the body face. Inline code should be sparing.
- Comparison tables read fastest with short phrases and arrows, not paragraphs.
- Align numbers on their digits; left-align prose. Do not centre long text.

### Diagrams

- One idea per diagram. If it needs a legend longer than the diagram, split it.
- Label nodes directly; arrows should mean sequence, flow, or dependency — use them consistently.
- Keep node styling consistent (same corners, padding, line weight). A single tinted "trigger" or "boundary" node can carry emphasis.
- Make the diagram survive grayscale: shape, line style, and labels should carry meaning without colour.
- Allow the diagram to occupy the page's visual peak; do not crowd it with a second competing figure.

### Functional blocks

- **Contents / map:** rows with section numbers and page numbers; it should also work as an orientation checklist.
- **Checklists:** use a real box glyph or outline; bold lead-ins; keep each item to one or two lines; use only for pre-flight or decision lists.
- **Commands / quickstart strips:** one per guide, with a clear prompt and a short note. Keep lines short.
- **Pull quotes:** short, attributable, and in the display face; do not use them to pad a thin page.
- **Footnotes/captions:** visually subordinate; never put essential instructions only in a caption.

## 7. Rhythm and page recipes

A guide is a sequence of experiences, not a repeating template. A useful rhythm for a 12–20 page field guide:

1. **Cover** — atmospheric, one dominant gesture, one proof artifact.
2. **Orientation** — stack map, core shifts, contents, a few rules, a quickstart strip. Dense but scannable.
3. **Concept pages** — claim + diagram/table + a couple of asides; airy to standard.
4. **Practice pages** — claim + code pair + rules + traps; dense.
5. **Boundary / comparison page** — the visual peak: a strong diagram or before/after table.
6. **Reference pages** — data/commands + tables + traps; dense but clearly indexed.
7. **Analogies / synthesis page** — a large comparison table plus a small concrete example; generous whitespace.
8. **Cheat sheet** — vocabulary, commands, rules, and a short path; designed as a tear-out.
9. **Appendix / bonus** — optional material on one page; separate from the core path.
10. **Sources / colophon** — versions, caveats, next steps, links, build note.

Useful checks:

- **Alternate density.** After a 90% full page, give the next one room. If a page is airy, anchor it with a strong visual rather than adding filler prose.
- **Vary the entry point.** Most pages start with a title; a page can open with a diagram or quote if that is the point. Do not vary the furniture.
- **Cut, split, or merge.** If a page needs three title lines, tiny body copy, or a second competing visual, it is two pages or one page of less content.
- **Check the turn.** A reader flipping from an airy page to a dense page should feel a change of mode, not a layout accident.

## 8. Consistency system

Before you lay out page 2, define a minimal style inventory and use it everywhere:

- **Tokens:** base/text/muted/rule, 2–3 accents and their tints, success/warning/trap roles (if used), 2–3 radii, one hairline scale, one shadow allowance.
- **Type scale:** display, title, deck, section, body, label, caption, code; each with a role and a maximum line count.
- **Spacing:** page margins, header/footer offsets, content gaps, card padding, component gaps.
- **Components:** callout variants, card variants, code block, table, diagram frame, checklist, TOC, quote.
- **Motifs:** section numbering, label treatment, one repeating accent shape. Stop at three.

Guard against drift: search for one-off hex values, mismatched radii, odd line weights, and component variants that exist once. If a one-off is needed, add it to the inventory or change the design.

## 9. Validation rubric

Validate against invariants, not against a favourite reference PDF. Run this before publication; it works for any style.

| Criterion | Question | How to check |
|---|---|---|
| Claim | Does each page make one point, visible in the title? | Read only titles + decks in order; does the argument hold? |
| Entry point | Can a reader find the main message in ~3 seconds? | Thumbnail/squint test; grayscale test; cover at ~150 px |
| Hierarchy | Are title, deck, section, body, labels clearly different? | Grayscale conversion; check title is the largest element; no three-line titles |
| Legibility | Is body comfortable, code readable, contrast adequate? | Body ≥ 9 pt (≥ 10 for general), code ≥ 7.5 pt, contrast checked with WCAG/WebAIM; print a sample |
| Semantics | Does every colour/tag/icon have a consistent meaning? | Inventory variants; confirm every semantic block has a text label; grayscale test |
| Consistency | Do margins, headers, footers, radii, and components repeat exactly? | Overlay or compare pages; search for one-off tokens |
| Fit | Is any text or code clipped, hidden, or touching the footer? | Browser geometry check; `scrollWidth` vs `clientWidth`; inspect every page at 100–120 DPI |
| Tables/diagrams | Can they be read without zooming; do they fit the page? | Check row counts, wrapped cells, arrow labels, legend length |
| Rhythm | Does density alternate deliberately; does any page feel accidental? | Page-by-page thumbnail review; mark airy/dense; fix outliers |
| Integrity | Are page numbers, TOC references, links, and source citations correct? | Count pages; check each TOC target; click or extract links; verify versions |
| Accessibility | Reading order, tags, alt text, contrast, no colour-only meaning? | Tagged-PDF check where required; logical DOM order; alt text for meaningful images; WCAG contrast |
| Print | Ink coverage, fallbacks, page count, bleed/trim if applicable? | Print sample or simulate; dark-cover ink check; inspect `pdffonts`; light-cover variant if needed |

### Critique questions (after the mechanical checks)

- If I saw only the cover and the title, would I know what this is for?
- Does every page earn its space? If I removed any page, would the argument lose something?
- Does the visual direction come from the subject, or is it a generic template?
- Is the "signature" limited to one or two moves, or is every page shouting?
- Would a stranger know what to read first, second, and last?
- Is this a document I would be proud to print, or only to scroll?

## 10. Pitfalls that break the look

- **Style before argument.** A beautiful palette cannot rescue a page without a claim.
- **Too many accents and typefaces.** More than 2–3 accents or 3 families starts to look assembled from parts.
- **Every page a poster.** Interior pages are functional; reserve theatrical composition for the cover or one visual peak.
- **Tiny body copy to fit content.** Shrink the content, not the reader's patience. Split the page.
- **Clipped code or tables.** Hidden overflow passes a screenshot and fails the reader; check geometry.
- **Inconsistent margins or page furniture.** Moving headers/footers by a few millimetres makes the PDF feel amateur.
- **Cards on cards on cards.** Use cards for discrete reference facts; use prose for explanation.
- **Decorative labels.** Tags should name a semantic, not "Note 01".
- **Stock gradients, blobs, or hero photos.** If they do not carry meaning, cut them.
- **A cover title too small or too wide.** If it fails at thumbnail size, it is not a cover.
- **Dark-cover ink blindness.** A full-bleed dark cover may print badly; test or offer a light variant.
- **Accessibility as an afterthought.** Colour-only meaning, non-logical reading order, and text baked into images are hard to fix late.
- **Imitation without a system.** Copying a reference's surfaces without its hierarchy and rhythm produces a costume, not a design.

## 11. Reuse and adaptation

- **Keep the invariants; swap style dimensions.** For a new subject, change palette, typefaces, cover concept, density, and motifs if the argument calls for it; keep page architecture, semantic system, and validation.
- **Lighten for internal use.** Internal docs rarely need a dark cover or artifact card. Keep the hierarchy, tables, and callout semantics; simplify surfaces.
- **Lengthen thoughtfully.** At 40+ pages, fixed page boxes become laborious and reading fatigue matters; use a flowing layout with running headers/footers and a real outline/TOC. For very long CJK documents, a typesetting-oriented engine may be more reliable than a browser.
- **Print-first vs screen-first.** Screen readers tolerate dark covers and tinted pages; ink does not. Choose a variant deliberately, not by accident.
- **Reuse the rubric, not a template.** A style-agnostic checklist helps another agent judge its own design; a fixed CSS kit encourages them to skip the argument.

## Sources

- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) — contrast validation
- [WCAG 2.2 Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) — contrast thresholds
- [HTML/CSS to print PDF](html-to-pdf.md) — build, overflow checks, and PDF verification
