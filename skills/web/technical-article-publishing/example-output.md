# Example output

## 1. Layout decisions

- **Column:** widen the article column from 720 to 960 px so text, the table and the 960-wide diagrams share one edge.
- **Diagram swap point:** the smallest label is 14 px on a 960 canvas. It falls below 11 px when the column is under 960 × 11 / 14 ≈ 754 px, so swap to phone diagrams at `max-width: 760px`.
- **Phone diagrams:** recompose each diagram on a 384-wide canvas with labels of at least 12 px. Do not scale the desktop versions down.
- **Hero:** `height: auto`, no `object-fit: cover`, because the logo in the bottom-right would be cropped at some widths.

## 2. Image spec table

| Image | Size | Rules | Format, cap |
|---|---|---|---|
| Desktop diagram | 960 wide | Labels ≥ 14 px | SVG, < 200 KB |
| Phone diagram | 384 wide | Labels ≥ 12 px, recomposed | SVG, < 150 KB |
| Hero (per part) | 1600×900 | Logo ≥ 64 px from edges; subject in central 80% | JPG, < 400 KB |
| Social (per part) | 1200×630 | Content in central 1080×560; solid background | JPG, < 600 KB |

Parts 2–4 each get a distinct hero and social image, so the series does not repeat itself.

## 3. Page structure

- Each figure is `<a href="fig-N.svg">` around a `<picture>` (phone source at `max-width: 760px`), opening a native `<dialog>` lightbox with Close focused, Esc and backdrop close, and focus returned to the figure.
- The comparison table gets `data-label` on every `td` and `scope="row"` on the option column. At 640 px and below it renders as one card per option, with the `thead` visually hidden.
- New article rules are written as `.prose.article-body > *` so the legacy `.prose p` margin cannot pull the column off-centre.
- `tools/build_series.py` (committed) generates all four pages from one list: part 1 live, parts 2–4 as coming-soon pages at their final URLs with series cards and previous/next links.

## 4. Editorial change log (for sign-off)

1. Added figure numbers ("Figure 1–3") to the captions.
2. Added a link from the "streaming vs batch" paragraph to part 3's coming-soon page.
3. Wrote the coming-soon page descriptions for parts 2–4 (my own copy).

All other wording is verbatim from the approved draft.

## 5. Pre-commit scan result

Stripped 11 HTML comments from the draft, including the placeholder date; the real publish date is added at sign-off. A scan of all four generated pages for `<!--`, "private", "handover", "draft" and "2026?" came back clean.

## 6. Verification

- The hero was copied byte-identical, and the SHA-256 of the live URL matches the photographer's file. The hash record is kept outside the public folders.
- Lightbox tested from the keyboard: Tab to a figure, Enter opens it, focus lands on Close, Esc closes it and returns focus to the figure.
- At 360 px the table shows five labelled cards with no horizontal scroll, and the diagrams swap to the phone versions below 760 px.
- Header review: two mock-ups (title over the hero vs title above the hero), compared as 1440×900 and 390×844 first-screen captures; the owner chose title-above and asked for a tighter byline.
